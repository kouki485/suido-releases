# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.18.1

版番号は、リリース日（JST）の YYYY.MM.DD と同日の連番 N（1から）を合わせた YYYY.MM.DD.N です。例 2026.12.18.1。

水道局架電が「不要」の案件も「完了」と同様に完了扱いで手動集計・自動送信から除外するようにしました。また、kintone アプリ99の「契約者の同意」欄廃止に伴い、同意取得済み前提で処理するよう更新しました（旧版で作成済みの千葉県営未送信バッチは承認・送信前に再作成します）。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
