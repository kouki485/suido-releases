# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.17.1

版番号は、リリース日（JST）の YYYY.MM.DD と同日の連番 N（1から）を合わせた YYYY.MM.DD.N です。例 2026.12.17.1。

開始・停止のFAXのまとめ方と到着連絡の希望時間を見直し、承認者の追加や宛名を指定した再作成に対応しました。さいたま市・所沢市・上尾市の開始申込は、人の承認後にWebで送信できます。対応ブラウザが必要です。Slack承認は署名付きの中継を設定するまで無効です。引き続き承認画面をお使いください。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
