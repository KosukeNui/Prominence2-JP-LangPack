---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: エネルギーセル
  icon: energy_cell
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:energy_cell
- ae2:dense_energy_cell
- ae2:creative_energy_cell
---

# エネルギーセル

<Row gap="20">
  <BlockImage id="energy_cell" scale="8" p:fullness="4" />

  <BlockImage id="dense_energy_cell" scale="8" p:fullness="4" />

  <BlockImage id="creative_energy_cell" scale="8" />
</Row>

エネルギーセルは、ネットワークに[エネルギー](../ae2-mechanics/energy.md)の貯蔵容量を追加します。ある程度のエネルギーバッファがあると、大量のアイテムが挿入・取り出しされた際のエネルギー消費のスパイクを緩和でき、また貯蔵容量が大きいほど、エネルギーが生成されていない間（ソーラーパネルの夜間など）でもネットワークを稼働させたり、[空間ストレージ](../ae2-mechanics/spatial-io.md)の膨大な瞬間的エネルギー消費に対応したりできます。

## 残量バー

<Row>
<BlockImage id="energy_cell" scale="4" p:fullness="0" />
<BlockImage id="energy_cell" scale="4" p:fullness="1" />
<BlockImage id="energy_cell" scale="4" p:fullness="2" />
<BlockImage id="energy_cell" scale="4" p:fullness="3" />
<BlockImage id="energy_cell" scale="4" p:fullness="4" />
</Row>

セルの側面にあるバーは、蓄えられているエネルギー量に対応します。

*   充電率25%未満で0
*   充電率25%〜50%で1
*   充電率50%〜75%で2
*   充電率75%〜99%で3
*   充電率99%超で4

## セルの種類

*   <ItemLink id="energy_cell" />は20万AEを蓄えられ、通常の使用に伴う電力の急な変動に難なく対応できるため、ほとんどの用途にはこれ1つで十分です。
*   <ItemLink id="dense_energy_cell" />は160万AEを蓄えられ、蓄えた電力でネットワークを稼働させたい場合や、大規模な[空間ストレージ](../ae2-mechanics/spatial-io.md)構成の膨大な瞬間的エネルギー消費に対応したい場合に向いています。
*   <ItemLink id="creative_energy_cell" />はテスト用のクリエイティブアイテムで、無限のパワァァァ、その他もろもろを提供します。

## レシピ

<Row>
  <RecipeFor id="energy_cell" />

  <RecipeFor id="dense_energy_cell" />
</Row>
