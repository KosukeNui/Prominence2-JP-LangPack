---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 成長加速器
  icon: growth_accelerator
  position: 310
categories:
- machines
item_ids:
- ae2:growth_accelerator
---

# 成長加速器

<BlockImage id="growth_accelerator" p:powered="true" scale="8"/>

成長加速器は、芽生えたブロックに隣接して設置すると、[ケルタスクォーツやアメジストの成長](../ae2-mechanics/certus-growth.md)を大幅に加速します。

不思議なことに、様々な植物の成長も*同様に*加速できます。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/growth_accelerator.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

手動で電力を供給するには、上面または底面に<ItemLink id="crank" />を設置して右クリックします。

ケーブルとは、ピンク色のフルーシュのグリーブル（装飾部品）がある端でのみ接続します。

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/accelerator_connections.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## レシピ

<RecipeFor id="growth_accelerator" />
