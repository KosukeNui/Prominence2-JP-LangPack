---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: パターン
  icon: crafting_pattern
  position: 410
categories:
- tools
item_ids:
- ae2:blank_pattern
- ae2:crafting_pattern
- ae2:processing_pattern
- ae2:smithing_table_pattern
- ae2:stonecutting_pattern
---

# パターン

<ItemImage id="crafting_pattern" scale="4" />

パターンは<ItemLink id="pattern_encoding_terminal" />で空のパターンから作成し、<ItemLink id="pattern_provider" />や
<ItemLink id="molecular_assembler" />に挿入して使います。

用途ごとに、いくつかの異なる種類のパターンがあります。

*   <ItemLink id="crafting_pattern" />は、クラフトテーブルで作るレシピをエンコードします。<ItemLink id="molecular_assembler" />に
    直接入れることで、材料が与えられるたびに結果をクラフトさせることができますが、主な用途は分子組立機の隣に置いた
    <ItemLink id="pattern_provider" />に入れることです。この場合パターンプロバイダーは特別な挙動をし、材料と共に該当パターンを
    隣接する組立機へ送信します。組立機はクラフト結果を自動で隣接インベントリへ排出するため、パターンプロバイダーの上に
    組立機を置くだけで、クラフトパターンの自動化に必要な作業は完了します。

***

*   <ItemLink id="smithing_table_pattern" />はクラフトパターンによく似ていますが、鍛冶台のレシピをエンコードします。
    こちらもパターンプロバイダーと分子組立機によって自動化され、全く同じように機能します。実際、クラフト・鍛冶・石切りの
    各パターンは同じ設備の中で併用できます。

***

*   <ItemLink id="stonecutting_pattern" />はクラフトパターンによく似ていますが、石切台のレシピをエンコードします。
    こちらもパターンプロバイダーと分子組立機によって自動化され、全く同じように機能します。実際、クラフト・鍛冶・石切りの
    各パターンは同じ設備の中で併用できます。

***

*   <ItemLink id="processing_pattern" />は、オートクラフトの柔軟性の多くの部分を担うものです。最も汎用的な種類で、単に
    「パターンプロバイダーがこれらの材料を隣接インベントリへ押し出したら、MEシステムは近い将来か遠い将来のいつかに
    これらのアイテムを受け取る」と言っているに過ぎません。これは、ほとんどあらゆるMOD機械や、かまどなどをオートクラフトする
    手段になります。用途が非常に汎用的で、材料を押し出してから結果を受け取るまでの間に何が起きるかを一切気にしないため、
    材料を巨大で複雑な工場の生産チェーンに投入して仕分けさせ、無限に生産する農場から他の材料を取り込ませ、ミツバチ映画の
    脚本を丸ごと印刷させる、といった相当奇妙なこともできます。パターンが指定する結果さえ得られれば、MEシステムは気にしません。
    実のところ、材料が結果と何らかの形で関連しているかどうかすら気にしません。「桜の板材1個 = ネザースター1個」と設定して、
    桜の板材を受け取ったウィザー農場がウィザーを倒すようにすることも可能で、それでちゃんと動作します。

同一のパターンを持つ複数の<ItemLink id="pattern_provider" />がサポートされており、並行して動作します。さらに、例えば
「丸石1個 = 石1個」ではなく「丸石8個 = 石8個」というパターンを設定することもでき、その場合パターンプロバイダーは1回の操作ごとに
1個ずつではなく、丸石8個をまとめて精錬設備に挿入します。

## レシピ

<RecipeFor id="blank_pattern" />
