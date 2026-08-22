---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: ケルタスの成長
  icon: quartz_cluster
---

# ケルタスの成長

## （基本的にはじめかたページからのコピペです）

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/budding_certus_1.snbt" />
</GameScene>

ケルタスクォーツの芽は、アメジストと同様に[芽生えたケルタスブロック](../items-blocks-machines/budding_certus.md)から生えてきます。成長し切っていない芽を壊すと、
フォーチュンの影響を受けずに<ItemLink id="certus_quartz_dust" />を1個ドロップします。完全に成長した塊を壊すと、
<ItemLink id="certus_quartz_crystal" />を4個ドロップし、フォーチュンによってこの数は増加します。

芽生えたケルタスブロックには「完璧・傷ついた・欠けた・壊れかけ」の4段階のティアがあります。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_blocks.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

芽が1段階成長するたびに、芽生えたブロックは一定確率で1段階劣化し、最終的にはただのケルタスクォーツブロックになります。
芽生えたブロック（またはケルタスクォーツブロック）を1個以上の<ItemLink id="charged_certus_quartz_crystal" />と共に水に投げ込むことで、
修復（および新たな芽生えたブロックの作成）ができます。

<RecipeFor id="damaged_budding_quartz" />

完璧な芽生えたケルタスブロックは劣化せず、無限にケルタスを生成し続けます。ただし、ピッケルでは（シルクタッチを使っても）
クラフトも移動もできません。（ただし[空間ストレージ](../ae2-mechanics/spatial-io.md)を使えば移動*できます*）

芽生えたケルタスクォーツの芽は、放っておくと非常にゆっくりとしか成長しません。幸い、<ItemLink id="growth_accelerator" />を
芽生えたブロックに隣接して設置すると、この過程が大幅に加速します。まず最優先でこれをいくつか作るべきです。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_certus_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="energy_acceptor" />や<ItemLink id="vibration_chamber" />を作るクォーツもまだ足りない場合は、
<ItemLink id="crank" />を作って加速器の端に取り付けることもできます。

ケルタスの自動採取については[こちら](../example-setups/simple-certus-farm.md)で解説しています。
