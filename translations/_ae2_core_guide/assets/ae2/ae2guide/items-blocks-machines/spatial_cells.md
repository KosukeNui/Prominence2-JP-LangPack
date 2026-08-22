---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 空間ストレージセル
  icon: spatial_storage_cell_128
  position: 410
categories:
- tools
item_ids:
- ae2:spatial_storage_cell_2
- ae2:spatial_storage_cell_16
- ae2:spatial_storage_cell_128
- ae2:spatial_cell_component_2
- ae2:spatial_cell_component_16
- ae2:spatial_cell_component_128
---

# 空間ストレージセル

  <Row>
    <ItemImage id="spatial_storage_cell_2" scale="4" />

    <ItemImage id="spatial_storage_cell_16" scale="4" />

    <ItemImage id="spatial_storage_cell_128" scale="4" />
  </Row>

空間ストレージセルは[物理的な空間の体積を保存する](../ae2-mechanics/spatial-io.md)ために使います。
<ItemLink id="spatial_io_port" />で使用します。

[ストレージセル](../items-blocks-machines/storage_cells.md)とは異なり、空間セルは再フォーマットできません。

繰り返しますが、**一度使用した空間セルはリセット・再フォーマット・サイズ変更できません。** 異なる寸法を使いたい場合は
新しいセルを作成してください。


## レシピ

  <Row>
    <Recipe id="network/cells/spatial_storage_cell_2_cubed_storage" />

    <Recipe id="network/cells/spatial_storage_cell_16_cubed_storage" />

    <Recipe id="network/cells/spatial_storage_cell_128_cubed_storage" />
  </Row>

# 筐体

セルは空間コンポーネントと筐体を使って作るか、空間コンポーネントを囲む筐体のレシピで作ることができます。

<Row>
  <Recipe id="network/cells/spatial_storage_cell_2_cubed" />

  <Recipe id="network/cells/spatial_storage_cell_2_cubed_storage" />
</Row>

筐体単体は次のようにクラフトします。

  <RecipeFor id="item_cell_housing" />

# 空間コンポーネント

空間コンポーネントは空間ストレージセルの中核です。各ティアごとに、保存できる体積の寸法が8倍に増加します。

  <Row>
    <RecipeFor id="spatial_cell_component_2" />

    <RecipeFor id="spatial_cell_component_16" />

    <RecipeFor id="spatial_cell_component_128" />
  </Row>
