---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 芽生えたケルタスクォーツ
  icon: flawless_budding_quartz
  position: 010
categories:
- misc ingredients blocks
item_ids:
- ae2:flawless_budding_quartz
- ae2:flawed_budding_quartz
- ae2:chipped_budding_quartz
- ae2:damaged_budding_quartz
- ae2:small_quartz_bud
- ae2:medium_quartz_bud
- ae2:large_quartz_bud
- ae2:quartz_cluster
---

# 芽生えたケルタスクォーツ

（[ケルタスクォーツの成長](../ae2-mechanics/certus-growth.md)も参照）

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_blocks.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

ケルタスクォーツの芽は、アメジストと同様に芽生えたケルタスブロックから発芽します。これらは[隕石](../ae2-mechanics/meteorites.md)の中で見つかります。芽生えたケルタスブロックには「完璧」「傷ついた」「欠けた」「壊れかけ」の4段階のティアがあります。HWYLA、Jade、The One Probeなどのmod（もしくはF3画面）を使うと最も簡単に見分けられます。

傷ついた・欠けた・壊れかけの芽生えたケルタスは、芽が1段階成長するたびに、芽生えたブロックが1ティア劣化する可能性があり、最終的にはただの<ItemLink id="quartz_block" />になります。

完璧な芽生えたケルタスは芽の成長によって劣化することがなく、無限の供給源として機能します。

通常のピッケルで破壊すると、芽生えたケルタスブロックは1ティア劣化します。シルクタッチ付きのピッケルで破壊した場合は、完璧でない限り劣化しません。**つまり、完璧な芽生えたケルタスブロックはピッケルで回収して移動させることができません**。代わりに、[空間ストレージ](../ae2-mechanics/spatial-io.md)を使えば、完璧な芽生えたブロックを切り取って別の場所に貼り付けることができます。

## レシピ

傷ついた・欠けた・壊れかけの芽生えたケルタスは、前段階の芽生えたブロック（または<ItemLink id="quartz_block" />）を1つ以上の<ItemLink id="charged_certus_quartz_crystal" />とともに水に投げ込むことでクラフトできます。

完璧な芽生えたケルタスはクラフトできず、ワールド内で見つけるしかありません。

<Row>
  <RecipeFor id="damaged_budding_quartz" />

  <RecipeFor id="chipped_budding_quartz" />

  <RecipeFor id="flawed_budding_quartz" />
</Row>
