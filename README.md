# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.03.1

水道局の公開情報の変更チェック（`./suido change_check`）の誤検知を減らし、言い回しだけの変化や一時的な取得失敗では自動送信が止まらないようにしました。FAX の1枚目に「到着連絡希望」の送付状（送信元の連絡先つき）を付けるようにしました（`config/decisions.yaml` の `arrival_notice`。既定で有効。設定ファイルの書き換えは不要）。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
