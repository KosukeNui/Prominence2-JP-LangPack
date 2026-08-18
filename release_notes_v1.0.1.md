## Prominence II: Hasturian Era 日本語化パック v1.0.1

タレントツリー画面の未翻訳を修正するバグ修正リリースです。

### 修正内容

- **タレント取得画面（Nキー）の未翻訳を修正**: 各タレントの名前・説明文が日本語化されていませんでした。原因は、Puffish Skills MODがタレント名・説明文を`config/puffish_skills/categories/<category>/`配下のJSONファイルにリテラル文字列として直接埋め込んでいたためです（MOD本体のlang keyとは別のデータソース）。14カテゴリ・109ノード（タイトル109件・説明文76件）+ カテゴリタブ名14件をすべて翻訳しました。

### 導入方法

`config/`内のzip（`Prominence-II-Hasturian-Era-LangPack-JP-Config-1.0.1.zip`）を再度インスタンスのルートに展開してください。リソースパック（`resourcepack/`）は前回配布時から内容の変更はありません（バージョン表記のみ揃えています）。
