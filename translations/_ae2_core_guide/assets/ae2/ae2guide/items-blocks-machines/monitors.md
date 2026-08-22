---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: モニター
  icon: storage_monitor
  position: 210
categories:
- devices
item_ids:
- ae2:storage_monitor
- ae2:conversion_monitor
---

# モニター

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/assemblies/monitors.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

モニターは、GUIを開かずに単一のアイテムまたは液体を可視化・操作できるようにします。

モニターは、取り付けられている[ケーブル](cables.md)の色を継承します。

モニターが床や天井に設置されている場合、<ItemLink id="certus_quartz_wrench" />で向きを回転できます。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

# MEストレージモニター

アイテムまたは液体とその数量を表示します。農場などの近くに置いてください……

[チャンネル](../ae2-mechanics/channels.md)を必要とし*ません*。

キーバインド:

*   右クリック(アイテム持ち)、または液体コンテナで右クリック2回: モニターにそのアイテム/液体を設定
*   空手で右クリック: モニターの設定をクリア
*   空手でShift+右クリック: モニターをロック

## レシピ

<RecipeFor id="storage_monitor" />

# ME変換モニター

ME変換モニターはストレージモニターに似ていますが、設定されたアイテムを挿入または取り出しできます。

設定されたアイテムが[オートクラフト可能](../ae2-mechanics/autocrafting.md)で、ストレージ内に在庫が無い場合、取り出そうとすると
代わりにクラフトする数量を指定するUIが開きます。

[チャンネル](../ae2-mechanics/channels.md)を必要とします。

追加のキーバインド:

*   左クリック: 設定されたアイテムを1スタック取り出す、または在庫が無い場合はそのアイテムのクラフトをリクエスト
*   任意のアイテムを持って右クリック: そのアイテムを挿入
*   空手で右クリック: インベントリ内の設定されたアイテムを全て挿入

## レシピ

<RecipeFor id="conversion_monitor" />
