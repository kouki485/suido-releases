# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.04.3

エラーの再発を減らし、先方の手間を減らす版です。`./suido paste-lint`（手順書・貼り付け文の `./suido` コマンドが実在するかの照合）と `./suido bureau-health`（水道局の公式ページ・様式の URL の事前点検。読み取りのみ・送信は止めない）を追加し、エラー・停止の表示に「対応:」の行を付けました。`./suido wf services` で承認画面と取込が動いているかを確認できます（読み取りのみ）。`config/applicant.yaml` の電話番号などが変わったとき、古い送信元のまま作られた未送信（承認待ち・承認済）のバッチは、承認も送信もされないまま作り直され、承認待ちに戻ります（kintone の状態と履歴を確かめられたものだけ。送信中・送信済みは作り直しません）。ルーティンの本文は1文に固定され、版が上がっても貼り替えは要りません。設定ファイルの書き換えは不要です。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
