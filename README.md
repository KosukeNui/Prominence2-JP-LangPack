# Prominence II: Hasturian Era 日本語化パック

Minecraft 1.20.1 (Fabric) 用の大型モッドパック **[Prominence II: Hasturian Era](https://www.curseforge.com/minecraft/modpacks/prominence-2-hasturian-era)**（バージョン v4.0.1対応、MOD数443）の日本語化パックです。

- 導入MOD 252 namespace分・約52,400キーのアイテム名・GUI・エンチャント・呪文・スキル等のMOD翻訳（リソースパック）
- FTBQuestsの全クエスト本文を完全翻訳（31チャプター・3784文字列、章タイトル・クエスト説明・報酬文言・アーティファクト鍛造ロア等すべて含む）
- Applied Energistics 2本体のガイドブック（AE2Guide、120ファイル）
- Applied Energistics 2アドオン（ae2wtlib / megacells / merequester / ExtendedAE）のガイドブック（41ファイル）
- ローディング画面のTips（豆知識、全17件）
- タレント取得画面（Puffish Skills）の全タレント名・説明文（14カテゴリ・109ノード）

シングルプレイでの実機動作確認済みです。

## ダウンロード

最新版は [Releases](../../releases) からダウンロードしてください。

## 導入方法

1. [Releases](../../releases) から以下2つのzipをダウンロード
   - `Prominence-II-Hasturian-Era-LangPack-JP-1.0.5.zip`（MOD本体・リソースパック）
   - `Prominence-II-Hasturian-Era-LangPack-JP-Config-1.0.2.zip`（FTBQuests・Tips）
2. リソースパックのzipは解凍せず、そのまま自分のインスタンスの `resourcepacks/` フォルダにコピー
3. Configのzipはインスタンスのルートフォルダ（`config/` と同じ階層）に展開し、既存の `config/ftbquests/quests/` と `config/fancymenu/assets/tips.txt` を上書き
4. ゲームを起動し、オプション → リソースパック で、追加したパックを「選択中」リストの**一番上（最優先）**にして「完了」
5. オプション → 言語 で「日本語」を選択

詳細は同梱の [インストール手順.txt](./インストール手順.txt) を参照してください。

## 既知の制限事項

- **クエスト画面背景の一部に残る英語テキスト（6箇所）**: パック独自MOD「Prominent」が提供するタイトルロゴ画像（`assets/prominent/textures/text/*.png`）に、"DIMENSIONAL THREATS" 等の英語テキストがピクセルアートとして直接描画されているため、通常の翻訳（lang key編集）では対応できません。対応するには同解像度・同透過設定の日本語版画像を新たに描き起こす必要があり、本パックでは未対応としています。

## フォルダ構成

```
├── resourcepack/     … 導入用リソースパック（zip、MOD本体の翻訳）
├── config/           … 導入用config上書きデータ（zip、FTBQuests・Tips）
├── translations/     … 翻訳データ原本（namespaceごとのen/ja対訳、編集・貢献用）
├── glossary/         … 固有名詞・造語の訳語方針をまとめた語彙集（yaml）
└── インストール手順.txt
```

## 貢献・誤訳報告

誤訳や未翻訳箇所を見つけた場合は、[Issues](../../issues) または [Pull Request](../../pulls) でお知らせください。`translations/<namespace>/ja_jp.json` の該当キー、または `config/` 内のクエストSNBTファイルを修正の上、Pull Requestを送っていただけると助かります。

## ライセンス・注意事項

このリポジトリには翻訳テキストのみを含み、Prominence II: Hasturian Eraおよび収録MOD本体のファイルは含まれていません。導入には別途、正規の手段でProminence II: Hasturian Era本体を入手してください。
