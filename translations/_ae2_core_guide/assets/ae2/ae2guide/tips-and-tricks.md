---
navigation:
  title: ヒントとコツ
  position: 20
---

# ヒントとコツ

ちょっとしたおすすめをいろいろまとめました

* Optifineは削除しましょう
* ズームとアノテーションの表示切り替えボタンがあるガイドブックのシーンは、回転・ズームできます
* ネットワークは木状に保ち、ループを避けましょう
* [チャンネル](ae2-mechanics/channels.md)がネットワーク内をどう経由するかを深く理解していない限り、フルブロックの
  [デバイス](ae2-mechanics/devices.md)は8個以下のグループにまとめましょう
* [パターン](items-blocks-machines/patterns.md)に使う木材は1種類に決めて統一しましょう。確かにパターンの代替材料機能が
  うまく働くこともありますが、どこでも同じ木材を使うことで手間が大幅に減ります。
* [パターン](items-blocks-machines/patterns.md)は<ItemLink id="pattern_access_terminal" />内で縦に並べる、
  あるいは[プロバイダー](items-blocks-machines/pattern_provider.md)間でパターンを分散させることで、レシピを並列実行できるようにしましょう。
* [エネルギーセル](items-blocks-machines/energy_cells.md)を追加して、ネットワークが電力サージに対応できるようにしましょう。
* <ItemLink id="condenser" />には水を使うこともできます
* ネットワークをきれいに保つ最良の方法は、剣や防具のようなランダムなモブドロップを投入しないことです。エンチャントと
  耐久値のユニークな組み合わせはそれぞれ別の[タイプ](ae2-mechanics/bytes-and-types.md)になります。
* [処理パターン](items-blocks-machines/patterns.md)の結果を返却する際は、<ItemLink id="import_bus" />・<ItemLink id="interface" />・
  <ItemLink id="pattern_provider" />の返却スロットなどを通じて「アイテムがシステムに入る」というイベントが発生する必要があります。
  <ItemLink id="storage_bus" />を付けたチェストに結果をただパイプで流し込むだけでは機能しません。
* ズームとアノテーションの表示切り替えボタンがあるガイドブックのシーンは、回転・ズームできることを忘れずに
* <ItemLink id="pattern_provider" />は完全なレシピバッチのみを、しかも単一の面からしか押し出しません。これは機械が
  中途半端なバッチを受け取らないようにするのに便利ですが、時には複数の場所へ素材を送りたい場合もあります。
  これは<ItemLink id="interface" />を使うことで実現できます。["パイプ"サブネット](example-setups/pipe-subnet.md)として使うか、
  複数の異なるアイテムスタック・液体・化学物質などを同時に保持できる機能を使い、一種の中間チェスト・タンクとして使うことができます。
* ズームとアノテーションの表示切り替えボタンがあるガイドブックのシーンは、ズーム・回転できます
