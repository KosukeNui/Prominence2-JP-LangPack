---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEドライブ
  icon: drive
  position: 210
categories:
- devices
item_ids:
- ae2:drive
---

# MEドライブ

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/drive.snbt" />
</GameScene>

ドライブは、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)として使用するために[ストレージセル](storage_cells.md)を差し込む[デバイス](../ae2-mechanics/devices.md)です。セルを受け入れるスロットが10個あります。

何らかの理由でそうしたい場合、ホッパーやAE2のバスなどのアイテム物流を使って、そのインベントリからセルを出し入れすることもできます。

<ItemLink id="certus_quartz_wrench" />で回転させることができます。

## セルのステータスLED

ドライブ内のセルには、そのステータスを示すLEDが付いています。

| 色     | ステータス                                                                         |
| :----- | :--------------------------------------------------------------------------------- |
| 緑     | 空                                                                                  |
| 青     | 中身がある                                                                          |
| オレンジ | [タイプ](../ae2-mechanics/bytes-and-types.md)が満杯で、新しいタイプを追加できない  |
| 赤     | [バイト](../ae2-mechanics/bytes-and-types.md)が満杯で、これ以上アイテムを挿入できない |
| 黒     | 電力が無い、またはドライブに[チャンネル](../ae2-mechanics/channels.md)が無い       |

## 優先度

優先度は、GUI右上のレンチをクリックすることで設定できます。ネットワークに入ってくるアイテムは、まず優先度が最も高いストレージを最初の格納先とします。2つのストレージまたはセルが同じ優先度の場合、すでにそのアイテムを含んでいる方が優先されます。[パーティション設定された](cell_workbench.md)セルは、同じ優先度グループ内では既にそのアイテムを含んでいるものとして扱われます。ストレージから取り出されるアイテムは、優先度が最も低いストレージから取り出されます。この優先度システムにより、アイテムがネットワークストレージへ出し入れされるにつれて、優先度の高いストレージが満たされ、優先度の低いストレージが空になっていきます。

## レシピ

<RecipeFor id="drive" />
