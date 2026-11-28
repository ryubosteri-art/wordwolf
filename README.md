# みんなのワードウルフ

友達はURLを開いて名前を入れるだけで遊べる。アカウント登録はいらない。

## ファイル
| ファイル | 中身 |
|---|---|
| index.html | アプリ本体 |
| firebase-config.js | Firebase の接続設定(プロジェクト `wordwolf-1f533` で設定済み) |
| topics.js | お題リスト(275組。自由に追加OK) |

## 公開のしかた(GitHub Pages)
Firebase の準備(データベース作成・ルール設定・接続設定)はもう終わっているので、あとは公開するだけ。

1. GitHub で新しいリポジトリを作る(例: `wordwolf`、**Public**)。
2. 「Add file」→「Upload files」で `index.html` `firebase-config.js` `topics.js` の3つをアップロードして Commit。
3. リポジトリの「Settings」→「Pages」→ Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save。
4. 1〜2分待つと `https://<ユーザー名>.github.io/wordwolf/` で開けるようになる。

## 遊び方
1. 誰か1人が「新しい部屋を作る」→「招待リンクをコピー」してLINEなどで送る。
2. 全員が名前を入れて参加(3人以上)。通話は Discord や LINE で別につなぐ。
3. 「ゲーム開始」→ お題カードをタップして確認 → トーク → 投票 → 結果(スコアは自動で記録)→「次のラウンドへ」。
4. 画面を進めるのはホスト(部屋を作った人)。投票は全員が入れる。ホストの交代は、ホストが参加者リストの「ホストを渡す」で行う。ホストが部屋を出たり接続が切れたりしたら、数秒で自動的にほかの人に移る。

## メモ
- Firebase のルール(設定済み)は、4文字の部屋コード(今は数字4桁)の下だけ読み書きできるようにしている。
  ```json
  { "rules": { "rooms": { "$room": { ".read": true, ".write": true, ".validate": "$room.matches(/^[A-Z0-9]{4}$/)" } } } }
  ```
- `firebase-config.js` の中身を `export const firebaseConfig = null;` にすると **テストモード** になる。同じブラウザのタブ同士でだけ遊べるので、改造したときの動作確認に使える。ローカルで開くときは `python -m http.server` を実行して http://localhost:8000 にアクセスする(ファイルを直接ダブルクリックだと動かない)。
- Firebase の apiKey は公開されても問題ない種類の値。ただしURLを知っている人なら誰でも部屋のデータを書き換えられるので、友達同士で遊ぶ前提の作りになっている。
- お題は軽く暗号化しているだけなので、開発者ツールを使えば見えてしまう。
