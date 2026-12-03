# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.03.3

kintone への書き戻しが、kintone で入力中の担当者の保存を邪魔しにくくなりました。書く値が今の値と同じなら書かず、担当者が直近（既定10分以内）に保存したレコードへの書き戻しは次の回へ回します（出力に「【保留】kintone で担当者が更新中のため書き戻しを見送り…」。エラーではありません）。FAX を送る前の書き戻しを見送っている間、そのレコードの FAX は送りません（次回以降に自動で書き戻して送信します）。担当者の保存の失敗を完全には防げません（読んでから書くまでの間に編集を始めた場合など）。`config/decisions.yaml` の `kintone_write_guard`（既定で有効）。設定ファイルの書き換えは不要です。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
