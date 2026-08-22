---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEエクスポートバス
  icon: export_bus
  position: 220
categories:
- devices
item_ids:
- ae2:export_bus
---

# エクスポートバス

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/export_bus.snbt" />
</GameScene>

エクスポートバスは、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)からアイテムや液体（アドオン次第でその他のものも）を引き出し、接している先のインベントリへ押し込みます。

ラグ軽減のため、エクスポートバスがしばらく何もエクスポートしていない場合は一種の「スリープモード」に入って動作が遅くなり、何かのエクスポートに成功すると目覚めて全速力（毎秒4操作）まで加速します。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

## フィルタリング

デフォルトでは、バスは何もエクスポートしません。フィルタースロットに挿入されたアイテムはホワイトリストとして機能し、その特定のアイテムのみがエクスポートされるようになります。

アイテムや液体は、実際に持っていなくてもJEI/REIからスロットにドラッグ&ドロップできます。

液体コンテナ（バケツや液体タンクなど）を右クリックすると、バケツやタンクそのものではなく、その液体をフィルタとして設定できます。

## アップグレード

インポートバスは、以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="capacity_card" />はフィルタースロットの数を増やし、フィルタリングされたものをどの順番でエクスポートするかの設定を追加します。
*   <ItemLink id="speed_card" />は1操作あたりに移動する量を増やします
*   <ItemLink id="fuzzy_card" />はダメージ値でフィルタリングしたり、アイテムのNBTを無視したりできるようにします
*   <ItemLink id="crafting_card" />は、欲しいアイテムを得るためにバスから[オートクラフト](../ae2-mechanics/autocrafting.md)システムへクラフトリクエストを送れるようにします。可能であればストレージからアイテムを引き出す設定、または常に新しいアイテムのクラフトをリクエストする設定にできます。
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
