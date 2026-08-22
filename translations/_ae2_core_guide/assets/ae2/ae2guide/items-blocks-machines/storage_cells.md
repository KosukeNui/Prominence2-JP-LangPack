---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ストレージセル
  icon: item_storage_cell_1k
  position: 410
categories:
- tools
item_ids:
- ae2:item_cell_housing
- ae2:fluid_cell_housing
- ae2:cell_component_1k
- ae2:cell_component_4k
- ae2:cell_component_16k
- ae2:cell_component_64k
- ae2:cell_component_256k
- ae2:item_storage_cell_1k
- ae2:item_storage_cell_4k
- ae2:item_storage_cell_16k
- ae2:item_storage_cell_64k
- ae2:item_storage_cell_256k
- ae2:fluid_storage_cell_1k
- ae2:fluid_storage_cell_4k
- ae2:fluid_storage_cell_16k
- ae2:fluid_storage_cell_64k
- ae2:fluid_storage_cell_256k
---

# ストレージセル

<Column>
  <Row>
    <ItemImage id="item_storage_cell_1k" scale="4" />

    <ItemImage id="item_storage_cell_4k" scale="4" />

    <ItemImage id="item_storage_cell_16k" scale="4" />

    <ItemImage id="item_storage_cell_64k" scale="4" />

    <ItemImage id="item_storage_cell_256k" scale="4" />
  </Row>

  <Row>
    <ItemImage id="fluid_storage_cell_1k" scale="4" />

    <ItemImage id="fluid_storage_cell_4k" scale="4" />

    <ItemImage id="fluid_storage_cell_16k" scale="4" />

    <ItemImage id="fluid_storage_cell_64k" scale="4" />

    <ItemImage id="fluid_storage_cell_256k" scale="4" />
  </Row>
</Column>

ストレージセルは、Applied Energisticsにおける主要なストレージ手段の1つです。<ItemLink id="drive" />や
<ItemLink id="chest" />に入れて使用します。

バイト数とタイプ数による容量の説明は、[バイト数とタイプ数](../ae2-mechanics/bytes-and-types.md)を参照してください。

セルが空であれば、セルを持ってShift+右クリックすることでストレージコンポーネントを筐体から取り外せます。

## タイプ数の違いによるストレージ容量

[タイプ数の先行コスト](../ae2-mechanics/bytes-and-types.md)の仕組みにより、1タイプのみを保持するセルは、63タイプ全てを
使用しているセルの約2倍の容量を保持できます。

| セル                                     | 1タイプ使用時のセルの総容量 | 63タイプ使用時のセルの総容量 |
| ---------------------------------------- | ----------------------------------------: | ------------------------------------------: |
| <ItemLink id="item_storage_cell_1k" />   |                                     8,128 |                                       4,160 |
| <ItemLink id="item_storage_cell_4k" />   |                                    32,512 |                                      16,640 |
| <ItemLink id="item_storage_cell_16k" />  |                                   130,048 |                                      66,560 |
| <ItemLink id="item_storage_cell_64k" />  |                                   520,192 |                                     266,240 |
| <ItemLink id="item_storage_cell_256k" /> |                                 2,080,768 |                                   1,064,960 |


## 区分け

<ItemLink id="storage_bus" />をフィルタリングするのと同様に、セルも特定のアイテムのみを受け付けるようフィルタリングできます。
これは<ItemLink id="cell_workbench" />で行います。

アイテムを実際に所持していなくても、JEI/REIからスロットへドラッグ&ドロップして設定できます。

## アップグレード

ストレージセルは、<ItemLink id="cell_workbench" />を通じて挿入する以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="fuzzy_card" />(液体セルでは使用不可): セルをダメージレベルで区分けしたり、アイテムNBTを無視したりできるようになります
*   <ItemLink id="inverter_card" />: フィルターをホワイトリストからブラックリストに切り替えます
*   <ItemLink id="equal_distribution_card" />: セル内のバイト容量を各タイプに均等に割り当て、1つのタイプがセル全体を
    埋め尽くしてしまうことを防ぎます
*   <ItemLink id="void_card" />: セルが満杯のとき(均等分配カードを使用している場合はその特定タイプに割り当てられた領域が
    満杯のとき)、挿入されたアイテムを破棄します。農場が詰まるのを防ぐのに便利です。区分け設定には注意してください!
*   ポータブルセルは<ItemLink id="energy_card" />を受け付け、バッテリー容量を増加させられます

## 着色

ポータブルアイテムセルとポータブル液体セルは、革防具と同様に染料と一緒にクラフトすることで着色できます。

# 筐体

セルはストレージコンポーネントと筐体を使って作るか、ストレージコンポーネントを囲む筐体のレシピで作ることができます。

<Row>
  <Recipe id="network/cells/item_storage_cell_1k" />

  <Recipe id="network/cells/item_storage_cell_1k_storage" />
</Row>

筐体単体は次のようにクラフトします。

<Row>
  <RecipeFor id="item_cell_housing" />

  <RecipeFor id="fluid_cell_housing" />
</Row>

# ストレージコンポーネント

ストレージコンポーネントは、全てのAE2セルの中核であり、セルの容量を決定します。各ティアごとに容量が4倍になり、
前段階のコンポーネントを3個消費します。

<Column>
  <Row>
    <RecipeFor id="cell_component_1k" />

    <RecipeFor id="cell_component_4k" />

    <RecipeFor id="cell_component_16k" />
  </Row>

  <Row>
    <RecipeFor id="cell_component_64k" />

    <RecipeFor id="cell_component_256k" />
  </Row>
</Column>

# MEアイテムストレージセル

MEアイテムストレージセルは、最大63種類の異なるアイテムタイプを保持でき、標準の全容量が用意されています。

<Column>
  <Row>
    <Recipe id="network/cells/item_storage_cell_1k_storage" />

    <Recipe id="network/cells/item_storage_cell_4k_storage" />

    <Recipe id="network/cells/item_storage_cell_16k_storage" />
  </Row>

  <Row>
    <Recipe id="network/cells/item_storage_cell_64k_storage" />

    <Recipe id="network/cells/item_storage_cell_256k_storage" />
  </Row>
</Column>

## ポータブルアイテムストレージ

これらは、ポケットに入る小さな<ItemLink id="chest" />や、バックパックの一種のように機能します。<ItemLink id="charger" />で充電できます。

標準のストレージセルとは異なり、これらはバイト容量が増加するにつれてタイプ容量が*減少*し、総バイト容量も半分になります。

全てのセルが受け付けるアップグレードカードに加えて、これらは内部バッテリーをアップグレードする<ItemLink id="energy_card" />も
受け付けます。

<Column>
  <Row>
    <RecipeFor id="portable_item_cell_1k" />

    <RecipeFor id="portable_item_cell_4k" />

    <RecipeFor id="portable_item_cell_16k" />
  </Row>

  <Row>
    <RecipeFor id="portable_item_cell_64k" />

    <RecipeFor id="portable_item_cell_256k" />
  </Row>
</Column>

# ME液体ストレージセル

ME液体ストレージセルは、最大5種類の異なる液体タイプを保持でき、標準の全容量が用意されています。

<Column>
  <Row>
    <Recipe id="network/cells/fluid_storage_cell_1k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_4k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_16k_storage" />
  </Row>

  <Row>
    <Recipe id="network/cells/fluid_storage_cell_64k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_256k_storage" />
  </Row>
</Column>

## ポータブル液体ストレージ

これらは、ポケットに入る小さな<ItemLink id="chest" />や、バックパックの一種のように機能します。<ItemLink id="charger" />で充電できます。

標準のストレージセルとは異なり、これらはバイト容量が増加するにつれてタイプ容量が*減少*し、総バイト容量も半分になります。

全てのセルが受け付けるアップグレードカードに加えて、これらは内部バッテリーをアップグレードする<ItemLink id="energy_card" />も
受け付けます。

<Column>
  <Row>
    <RecipeFor id="portable_fluid_cell_1k" />

    <RecipeFor id="portable_fluid_cell_4k" />

    <RecipeFor id="portable_fluid_cell_16k" />
  </Row>

  <Row>
    <RecipeFor id="portable_fluid_cell_64k" />

    <RecipeFor id="portable_fluid_cell_256k" />
  </Row>
</Column>

# クリエイティブアイテムセルとクリエイティブ液体セル

<Row>
  <ItemImage id="creative_item_cell" scale="2" />

  <ItemImage id="creative_fluid_cell" scale="2" />
</Row>

クリエイティブアイテムセルとクリエイティブ液体セルは**無限のストレージを提供するわけではありません**。代わりに、
[区分け](cell_workbench.md)したアイテムまたは液体の、無限の供給源および吸収先として機能します。
