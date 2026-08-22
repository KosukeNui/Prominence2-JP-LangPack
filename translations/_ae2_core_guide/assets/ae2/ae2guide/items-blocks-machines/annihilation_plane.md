---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 消滅プレーン
  icon: annihilation_plane
  position: 210
categories:
- devices
item_ids:
- ae2:annihilation_plane
---

# 消滅プレーン

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/annihilation_plane.snbt" />
</GameScene>

消滅プレーンはブロックを破壊し、アイテムを回収します。<ItemLink id="import_bus" /> と似た働きをし、回収したものを[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)へ送り込みます。アイテムが回収されるには、プレーンの面に接触する必要があり、範囲内にあるだけでは回収されません。

消滅プレーンにはピッケル系のエンチャントであれば何でも付与できます。つまり、とんでもないレベルの幸運を付けて[鉱石処理を自動化する](../example-setups/ore-fortuner.md)ことも、使用しているモッドパックの設定が許せば可能です。さらに、シルクタッチは期待通りに機能し、効率強化はブロック破壊に必要なエネルギーコストを下げ、耐久力はエネルギーを消費しない確率を与えます。

消滅プレーンは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

**チャンククレームでフェイクプレイヤーを有効にすることを忘れずに**

## フィルタリング

消滅プレーンは、破壊した結果生じるドロップ品/アイテムをネットワークに保管できる場合にのみ、ブロックの破壊やアイテムの回収を行います。つまりフィルタリングするには、*そのネットワークに保管できるものを制限する*必要があり、多くの場合は[サブネットワーク](../ae2-mechanics/subnetworks.md)に乗せることで実現します。<ItemLink id="storage_bus" /> や[セル](../items-blocks-machines/storage_cells.md)を[パーティション設定](cell_workbench.md)することでこれを実現できます。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/annihilation_filtering.snbt" />

  <DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
        破壊したいものからドロップするアイテムにフィルタリングされている。
  </DiamondAnnotation>

  <DiamondAnnotation pos=".5 0.5 2.5" color="#00ff00">
        破壊したいものからドロップするアイテムにパーティション設定されている。
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

繰り返しになりますが、これは*アイテムのドロップによって*フィルタリングされます。たとえば <ItemLink id="minecraft:amethyst_cluster" /> の破壊をフィルタリングしたい場合、シルクタッチが付与されたプレーンが必要です。そうしないと、それ以前の成長段階では何もドロップしないため、ネットワークは常に「何も無い」ものを保管できてしまい、プレーンは何であろうと破壊してしまいます。

## レシピ

<RecipeFor id="annihilation_plane" />
