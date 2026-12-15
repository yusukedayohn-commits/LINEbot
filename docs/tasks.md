# 作業分担

5人で並行して進める。名前が決まり次第、下表だけ埋める。役割の境界は [requirements.md](requirements.md) に合わせる。

| 役割 | 名前 | ブランチ | 主に触るファイル |
|---|---|---|---|
| 対話 |  | `feature/dialogue` | `app.py`, `conversation.py`, `assets/richmenu.png` |
| 履歴 |  | `feature/db` | `db.py`, `tests/test_db.py` |
| 献立生成 |  | `feature/gemini` | `gemini_client.py`, `menu_service.py` |
| レシピ台帳 |  | `feature/recipes` | `recipes.json`, `recipes.py`, `tests/test_recipes.py` |
| 結合 |  | `feature/docs` | `README.md`, `.env.example`, `.gitignore`, `requirements.txt` |

## ブランチのルール

- `main` へは直接 push しない。自分のブランチからプルリクエストを出す。
- プルリクエストは1役割のファイルに限る。他の人のファイルの整形や書き換えを混ぜない。
- 関数の引数、戻り値、postback data、状態名を変えるときは、コードより先に `docs/requirements.md` の更新を出す。
- 作業前に `main` を取り込み、自分の担当ファイル以外の差分が残っていないことを確認する。
- レビューは、自分以外の1人が行う。

マージする順番は次のとおり。先の担当が終わるまで後の担当はブランチで作業を始めてよい。`main` へ入れる順だけ守る。

1. 結合担当の土台（`.gitignore`、`.env.example`、`requirements.txt`、README の起動手順の骨組み）
2. 履歴
3. レシピ台帳
4. 献立生成
5. 対話
6. 結合担当の通し確認と README の更新

## 結合担当

最初のプルリクエストで、他の人が秘密情報とデータベースファイルを誤って入れない状態を作る。

- `.gitignore` に `.env` と `data/` を入れる。
- `.env.example` に `LINE_CHANNEL_ACCESS_TOKEN`、`LINE_CHANNEL_SECRET`、`GEMINI_API_KEY`、`GEMINI_MODEL` の項目名を書く。値は空にする。
- `requirements.txt` に Flask、`line-bot-sdk`、`python-dotenv`、`google-genai` を書く。版はインストールして動いたものを記録する。
- README に、仮想環境の作り方、`.env` の置き方、`python app.py` での起動、ngrok などで LINE の Webhook に `/callback` を向けること、を書く。
- リッチメニューを管理画面へ登録する手順を書く。画像、3つの領域、postback data、表示文字は要件定義の表をそのまま使う。
- 全員のマージ後に、下の「通し確認」を実行し、結果を README に残す。

完了は、新しい参加者が README だけで起動手順をたどれること。トークンや API キーの実値は README に書かない。

## 履歴担当

`db.py` に要件定義の関数を実装する。データベースファイルが無いときは `init_db()` で `data/meals.db` と2つの表を作る。

`tests/test_db.py` は Python 標準の `unittest` で書き、LINE も Gemini も使わずに次を確認する。

- ユーザーAの決定は、ユーザーBの履歴と直近6件に出ない。
- 7件保存すると、`recent_dish_names` は新しい6件だけを返す。
- `list_history` は新しい順で最大10件を返す。
- `set_favorite` を外しても行は残り、直近6件の名前にも残る。
- `get_history_item` は、別ユーザーの id を渡すと `None` を返す。
- `set_session` した payload を `get_session` で同じ内容として読める。

完了は、`python -m unittest tests/test_db.py` が成功すること。

## レシピ台帳担当

`recipes.json` に、和食・洋食・中華をそれぞれ8品以上入れる。各品は料理名、種類、食材、足りないものになり得る調味料、手順3つを持つ。

`recipes.py` の `pick_local_menu(cuisine, ingredients, exclude_names)` は、要件定義の選択規則で1品を返す。返す辞書は Gemini と同じ項目にし、`source` は付けない。呼び出し側の `menu_service.py` が `local` を付ける。

`tests/test_recipes.py` で次を確認する。

- 和食を指定すると和食だけが返る。
- 除外名は返らない。
- 食材が一部一致する候補が、一致しない候補より先になる。
- 「おまかせ」は3種類のどれでも返し得る。
- 全部除外すると `None` になる。

完了は、`python -m unittest tests/test_recipes.py` が成功し、各種類が8品以上あること。

## 献立生成担当

`gemini_client.py` は `.env` のキーとモデル名を読み、種類・食材・除外名を渡して JSON を1件受け取る。JSONとして読めない応答、必須項目の不足、和食・洋食・中華以外の種類、除外名と同じ料理名は失敗として例外にする。手順が4つ以上なら先頭の3つを使う。

`menu_service.py` の `suggest_menu(user_id, cuisine, ingredients)` は次の順で動く。

1. `recent_dish_names(user_id, limit=6)` を取る。
2. `generate_menu` を呼ぶ。
3. 成功したら `source` を `gemini` にして返す。
4. 例外が出たら `pick_local_menu` を呼び、結果に `source=local` を付けて返す。
5. 手元にも候補が無ければ、対話側が文面を出せるように失敗を伝える。失敗の伝え方は例外 `MenuNotFound` に揃える。

対話担当が先に結合できるよう、Gemini より先に、ローカル選択へ落ちる経路を動かす。Gemini の確認は、自分の `.env` にキーを入れた状態で1回、JSONの1品が返るところまで見る。キーそのものはプルリクエストに入れない。

完了は、Gemini が失敗したときに手元のレシピが返ることと、成功時の辞書が要件の項目を満たすこと。

## 対話担当

授業サンプル `linebot-sample-v2.py` の署名検証を `app.py` に移し、テキストのオウム返しは残さない。メッセージの組み立ては `conversation.py` に置く。

受け取るものは次の2つ。

- テキストメッセージ
- リッチメニューとクイックリプライの postback

実装する流れは要件定義の「献立提案」「レシピ履歴」「お気に入り」に従う。献立の中身は `suggest_menu` だけを呼び、Gemini のクライアントは呼ばない。履歴の読み書きは `db.py` の関数だけを使う。

リッチメニュー画像 `assets/richmenu.png` は 2500×843 で、左から「献立提案」「レシピ履歴」「お気に入りレシピ」の3分割にする。登録作業そのものは結合担当の README に従う。

他の担当がまだ `main` に入っていない間は、自分のブランチに限って仮の戻り値で表示を確認してよい。`main` へ入れる時点では仮の戻り値を残さない。

完了は、通し確認の1から6が、この担当のメッセージとボタンだけで再現できること。

## 通し確認

結合担当が、個人トークで次を行う。

1. 「献立提案」から和食を選び、食材を送ると、1品と「これに決める / 別の案」が出る。
2. 「別の案」を押した料理は、レシピ履歴に出ない。
3. 「これに決める」のあと履歴に出る。続けて「お気に入りに追加」を押すと、お気に入り一覧にも出る。
4. 履歴を開き `お気に入り 1` を送るとお気に入りが反転する。外したあとも履歴には残る。
5. 同じユーザーで決定を7件まで重ねると、8件目の提案は直近6件の料理名を避ける。
6. 別の LINE ユーザーには、その履歴とお気に入りが出ない。
7. Gemini のキーを無効にして1回提案し、手元のレシピから1品返る。確認後、キーは有効なものに戻す。

6の別ユーザーが当日いない場合は、`tests/test_db.py` のユーザー分離で代用し、README にその旨を書く。
