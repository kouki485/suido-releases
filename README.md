# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.02.2

千葉県営水道の1件からのFAX送信、提出期限超過の案件の送信、専用様式のない局への共通様式の代用、「手動対応」の案件を戻す `./suido wf requeue-manual` を追加しました。取込候補が少ないときは、`./suido kintone-check` で取得結果を診断できます。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
