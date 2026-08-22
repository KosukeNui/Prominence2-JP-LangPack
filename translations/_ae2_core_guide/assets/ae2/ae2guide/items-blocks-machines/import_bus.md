---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEインポートバス
  icon: import_bus
  position: 220
categories:
- devices
item_ids:
- ae2:import_bus
---

# インポートバス

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/import_bus.snbt" />
</GameScene>

インポートバスは、接している先のインベントリからアイテムや液体（アドオン次第でその他のものも）を引き出し、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)へ押し込みます。

ラグ軽減のため、インポートバスがしばらく何もインポートしていない場合は一種の「スリープモード」に入って動作が遅くなり、何かのインポートに成功すると目覚めて全速力（毎秒4操作）まで加速します。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

## フィルタリング

デフォルトでは、バスはアクセスできるものは何でもインポートします。フィルタースロットに挿入されたアイテムはホワイトリストとして機能し、その特定のアイテムのみがインポートされるようになります。

アイテムや液体は、実際に持っていなくてもJEI/REIからスロットにドラッグ&ドロップできます。

液体コンテナ（バケツや液体タンクなど）を右クリックすると、バケツやタンクそのものではなく、その液体をフィルタとして設定できます。

## アップグレード

インポートバスは、以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="capacity_card" />はフィルタースロットの数を増やします
*   <ItemLink id="speed_card" />は1操作あたりに移動する量を増やします
*   <ItemLink id="fuzzy_card" />はダメージ値でフィルタリングしたり、アイテムのNBTを無視したりできるようにします
*   <ItemLink id="inverter_card" />はフィルタをホワイトリストからブラックリストに切り替えます
*   <ItemLink id="redstone_card" />はレッドストーン制御を追加し、ハイ信号時・ロー信号時・パルス毎に1回動作、のいずれかで有効化できるようにします

## 速度

| 加速カードの枚数 | 1操作あたりの移動アイテム数 |
|:-------------------|:--------------------------|
| 0                  | 1                         |
| 1                  | 8                         |
| 2                  | 32                        |
| 3                  | 64                        |
| 4                  | 96                        |

## レシピ

<RecipeFor id="import_bus" />
