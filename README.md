# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.03

FAXが話し中・応答なし・送信エラーで戻ったときの自動再送（確認は `./suido wf retry-fax`）、エラーになった案件を様式・FAX番号・水道局・項目を指定して送り直す `./suido wf retry`（現状の確認は `./suido wf case`）、faximo のアカウント停止を検知して送信を保留する機能（単独の確認は `./suido wf faximo-check`）を追加しました。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
