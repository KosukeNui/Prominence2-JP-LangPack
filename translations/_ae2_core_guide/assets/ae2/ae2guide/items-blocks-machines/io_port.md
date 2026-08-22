---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ME入出力ポート
  icon: io_port
  position: 210
categories:
- devices
item_ids:
- ae2:io_port
---

# ME入出力ポート

<BlockImage id="io_port" p:powered="true" scale="8" />

IO Portを使うと、[ストレージセル](../items-blocks-machines/storage_cells.md)から[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)へ、
あるいはその逆方向へ、高速に中身を出し入れできます。

<ItemLink id="certus_quartz_wrench" />で向きを変更できます。

## 設定

*   IO Portは、セルが空になったとき・満杯になったとき・作業が完了したときに、セルを出力スロットへ移動するよう設定できます。
*   <ItemLink id="redstone_card" />を挿入すると、さまざまなレッドストーン条件のオプションが追加されます。
*   GUI中央には、アイテムをどちらの方向へ転送するか(セルから[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)へ、
    またはストレージからセルへ)を設定する矢印があります。

## アップグレード

IO Portは以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="speed_card" />: 1回の操作で移動する量が増加します
*   <ItemLink id="redstone_card" />: レッドストーン制御を追加し、ハイ信号時に作動・ロー信号時に作動・パルスごとに1回作動、を選択できます

## レシピ

<RecipeFor id="io_port" />
