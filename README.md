# suido-releases

水道使用開始申込みプログラムの、署名済み Linux 配布物を置くための公開リポジトリです。ソースコードは公開しません。

運用手順は [BOT_INSTRUCTIONS.md](BOT_INSTRUCTIONS.md) または配布版の `./suido bot-instructions` で確認できます。

## 最新版 v2026.12.04.13

毎朝の変更チェックで取得失敗の警告が出ていたURLを整理しました。確定版一覧から、根拠に使っていない第三者サイトの記載62件と、伊那市・米子市のリンク切れまたはIPアドレス直指定の3件を削除しました。相馬地方広域水道企業団には公式ページを2件登録しました。申込方法、FAX送付先、自動・手動の区分に変更はありません。

- マニフェスト: https://github.com/kouki485/suido-releases/releases/latest/download/manifest.json
- 配布アーカイブは、各 Release の Assets にあります。

プログラムの `./suido update` は、マニフェストの Ed25519 署名とアーカイブの SHA-256 を検証してから更新します。

## 注意

このリポジトリには、ソースコード、設定ファイル、認証情報、顧客データを置きません。
