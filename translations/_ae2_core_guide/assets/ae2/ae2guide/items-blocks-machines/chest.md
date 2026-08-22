---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEチェスト
  icon: chest
  position: 210
categories:
- devices
item_ids:
- ae2:chest
---

# MEチェスト

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/chest.snbt" />
</GameScene>

MEチェストは、<ItemLink id="terminal" />、<ItemLink id="drive" />、<ItemLink id="energy_acceptor" />を備えた小規模なネットワークのように振る舞います。小さなストレージネットワークとしても使えますが、[ストレージセル](../items-blocks-machines/storage_cells.md)を1つしか搭載できないため、その用途では活用の幅が限られます。

代わりに、その内部に搭載されたストレージセルと個別にやり取りするのに便利です。内蔵されたターミナルは、搭載されたドライブ内のアイテムしか見ることも操作することもできませんが、一般ネットワーク上の[デバイス](../ae2-mechanics/devices.md)はMEチェストを含む、あらゆる[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)内のアイテムにアクセスできます。

GUIは2種類あり、アイテム輸送に対応した面が決まっています。上面のターミナルを操作すると内蔵ターミナルが開きます。この面からは搭載されたストレージセルにアイテムを挿入できますが、取り出すことはできません。それ以外のどの面を操作しても、ストレージセル用のスロットと優先度設定を持つGUIが開きます。セルの挿入・取り出しは、セル用スロットのある面からのアイテム物流でのみ可能です。

<ItemLink id="certus_quartz_wrench" />で回転させることができます。

小さなAEエネルギー貯蔵バッファを持っているため、[エネルギーセル](../items-blocks-machines/energy_cells.md)のあるネットワークに接続していない場合、一度に大量のアイテムを挿入・取り出しするとブラウンアウト（電力不足）を起こすことがあります。

ターミナルは<ItemLink id="color_applicator" />で色を付けられます。

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/chest_color.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

MEチェストは、<ItemLink id="terminal" /> や <ItemLink id="crafting_terminal" /> と同じ設定項目をすべて備えています。
ただし、<ItemLink id="view_cell" />には対応していません。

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

優先度は、セルスロットGUI右上のレンチをクリックすることで設定できます。ネットワークに入ってくるアイテムは、まず優先度が最も高いストレージを最初の格納先とします。2つのストレージまたはセルが同じ優先度の場合、すでにそのアイテムを含んでいる方が優先されます。[パーティション設定された](cell_workbench.md)セルは、同じ優先度グループ内では既にそのアイテムを含んでいるものとして扱われます。ストレージから取り出されるアイテムは、優先度が最も低いストレージから取り出されます。この優先度システムにより、アイテムがネットワークストレージへ出し入れされるにつれて、優先度の高いストレージが満たされ、優先度の低いストレージが空になっていきます。

## レシピ

<RecipeFor id="chest" />
