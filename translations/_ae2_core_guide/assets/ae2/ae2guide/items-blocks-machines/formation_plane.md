---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 形成プレーン
  icon: formation_plane
  position: 210
categories:
- devices
item_ids:
- ae2:formation_plane
---

# 形成プレーン

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/formation_plane.snbt" />
</GameScene>

形成プレーンはブロックを設置し、アイテムをドロップします。挿入専用の<ItemLink id="storage_bus" />のような働きをし、<ItemLink id="import_bus" />や<ItemLink id="interface" />のような[デバイス](../ae2-mechanics/devices.md)が[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)に「格納」しようとしたものを、設置/ドロップします。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/formation_plane_demonstration.snbt" />
  <IsometricCamera yaw="255" pitch="30" />
</GameScene>

このデバイスは、[パイプサブネット](../example-setups/pipe-subnet.md)などで使われているストレージバスの仕組みを利用しており、アイテムを輸送する代わりにアイテムをドロップ/ブロックを設置したい場合は、そうしたセットアップでストレージバスの代わりに使えます。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

**チャンククレームでフェイクプレイヤーを有効にすることを忘れずに**

## フィルタリング

デフォルトでは、プレーンは何でも設置/ドロップします。フィルタースロットに挿入されたアイテムはホワイトリストとして機能し、その特定のアイテムのみが設置されるようになります。

アイテムや液体は、実際に持っていなくてもJEI/REIからスロットにドラッグ&ドロップできます。

液体コンテナ（バケツや液体タンクなど）を右クリックすると、バケツやタンクそのものではなく、その液体をフィルタとして設定できます。

## 優先度

優先度は、GUI右上のレンチをクリックすることで設定できます。ネットワークに入ってくるアイテムは、優先度が最も高いストレージから処理されます。

## 設定

*   プレーンはブロックをワールドに設置するか、アイテムをドロップするかを設定できます

## アップグレード

形成プレーンは、以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="capacity_card" />はフィルタースロットの数を増やします
*   <ItemLink id="fuzzy_card" />はダメージ値でフィルタリングしたり、アイテムのNBTを無視したりできるようにします
*   <ItemLink id="inverter_card" />はフィルタをホワイトリストからブラックリストに切り替えます

## レシピ

<RecipeFor id="formation_plane" />
