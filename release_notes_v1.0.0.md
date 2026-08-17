## Prominence II: Hasturian Era 日本語化パック v1.0.0（初回リリース）

Prominence II: Hasturian Era（Minecraft 1.20.1 / Fabric / モッドパックバージョン v4.0.1、MOD数443）向けの日本語化パック、初回公開版です。

シングルプレイでの実機動作確認を完了しています。

### 翻訳範囲

- MOD 252 namespace分・約52,400キーのアイテム名・GUI・エンチャント・呪文・スキル・アーティファクト等の翻訳
- FTBQuestsの全クエスト本文（31チャプター・3784文字列）を完全翻訳
- Applied Energistics 2アドオン（ae2wtlib / megacells / merequester）のガイドブック（14ファイル）
- ローディング画面のTips（豆知識、全17件）

### 導入方法

同梱の `インストール手順.txt` を参照してください。概要は以下の通りです。

1. `resourcepack/` 内のzipを自分のインスタンスの `resourcepacks/` に導入
2. `config/` 内のzipをインスタンスのルートに展開し、`config/ftbquests/quests/` と `config/fancymenu/assets/tips.txt` を上書き
3. オプション → リソースパックで最優先に設定
4. オプション → 言語で「日本語」を選択

### 既知の制限事項

- クエスト画面背景の一部（6箇所）に、画像へ直接焼き込まれた英語テキストが残っています（パック独自MOD「Prominent」提供のタイトルロゴ画像のため、通常の翻訳では対応不可）。
