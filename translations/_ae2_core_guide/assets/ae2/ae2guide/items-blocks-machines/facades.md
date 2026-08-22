---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 外装ケーブル
  icon: facade
  icon_nbt: '{item: "minecraft:stone"}'
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:facade
---

# 外装ケーブル

外装ケーブルを使うと、拠点の見た目をよりすっきりさせられます。どちらのサイズのケーブルにも被せることができ、様々な種類のブロックで作れます。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/facades_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

ケーブルのすべての面を覆えますが、[サブパーツ](../ae2-mechanics/cable-subparts.md)やケーブル接続部は突き出た状態のままになります。

<GameScene zoom="6"  interactive={true}>
  <ImportStructure src="../assets/assemblies/facades_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

工夫して使えば、拠点の見た目を良くしたり、面ごとに異なるテクスチャを持つブロックを作ったりできます。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/facades_3.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 外装ケーブルを隠す

外装ケーブルは、<a href="network_tool.md">ネットワークツール</a>をどちらかの手に持っている間は非表示になります。

隠れた外装ケーブルの奥にあるブロックとは、外装ケーブルを取り外さなくても相互作用できます。

## レシピ

作りたいテクスチャのブロックを、4つの<ItemLink id="cable_anchor" />で囲んで中央に置きます。

![Facade Recipe](../assets/diagrams/facade_recipe.png)
