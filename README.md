# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.04.4

先方の手間を減らす版です。承認画面で差し戻した申込書のうち、送付状の電話番号が `config/applicant.yaml` と違うもの（古い番号のまま止まっているもの）は、本番の取込（`./suido wf cycle`）のたびに自動で取込待ちへ戻され、新しい番号で作り直されて必ず承認待ちになります（承認・送信は自動では行いません。送信の記録がある・差し戻しのあとに kintone が更新されたなど、判断できないものは差し戻しのまま残ります）。手動で行う場合は `./suido wf requeue-manual --reason rejected-phone`（ドライラン。適用は `--production`）。`./suido wf services` は、承認画面が止まっていて go-live の設定がない環境で、人が実行する起動コマンドを表示します。`./suido wf status` は台帳を読むだけの確認になり、本番の台帳は `--production` を付けて見ます（指示書・通知の案内も `./suido wf status --production` に変更）。設定ファイルの書き換えやルーティンの貼り替えは要りません。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
