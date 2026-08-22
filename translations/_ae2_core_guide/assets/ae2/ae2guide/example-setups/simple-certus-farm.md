---
navigation:
  parent: example-setups/example-setups-index.md
  title: シンプルケルタス農場
  icon: certus_quartz_crystal
  position: 110
---

# シンプルケルタス農場

[ケルタスの成長](../ae2-mechanics/certus-growth.md)で述べたとおり、<ItemLink id="certus_quartz_crystal" />の収穫の自動化には
<ItemLink id="annihilation_plane" />と<ItemLink id="storage_bus" />が使われます。
<ItemLink id="growth_accelerator" />はケルタスクォーツの芽の成長を大幅に高速化するために使われ、その後プレーンが
完全に成長した<ItemLink id="quartz_cluster" />を破壊します。未成熟なケルタスの芽は何もドロップせずに
<ItemLink id="certus_quartz_dust" />をドロップするという、都合の良い特性を利用してフィルターされています。

この農場は<ItemLink id="flawless_budding_quartz" />があれば完全に自動で動作しますが、傷ついた・欠けた・壊れかけた
芽生えたケルタスクォーツの場合は、芽生えたブロックを手動で交換する必要があります。あるいは[準自動ケルタス農場](semiauto-certus-farm.md)や
[上級ケルタス農場](advanced-certus-farm.md)で説明されているように、自動で行うこともできます。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/simple_certus_farm.snbt" />

  <BoxAnnotation color="#dddddd" min="3.7 1 1" max="4 2 2">
        (1) 消滅プレーン: GUIによる設定はできませんが、幸運のエンチャントを付与できます。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 1" max="3.3 2 2">
        (2) ストレージバス #1: ケルタスクォーツの水晶にフィルターされています。
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 .7" max="2 2 1">
        (3) ストレージバス #2: ケルタスクォーツの水晶にフィルターされています。優先度がメインストレージより高く設定されています。
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* 1つ目の<ItemLink id="annihilation_plane" />(1)にはGUIがなく設定できませんが、幸運のエンチャントを付与できます。
* 1つ目の<ItemLink id="storage_bus" />(2)は<ItemLink id="certus_quartz_crystal" />にフィルターされています。
* 2つ目の<ItemLink id="storage_bus" />(3)は<ItemLink id="certus_quartz_crystal" />にフィルターされ、
  メインストレージより高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されています。

## 仕組み

1. <ItemLink id="annihilation_plane" />は目の前のブロックを破壊しようとしますが、サブネット上の唯一のストレージが
   <ItemLink id="certus_quartz_crystal" />にフィルターされた<ItemLink id="storage_bus" />であるため、<ItemLink id="quartz_cluster" />しか破壊できません。
4. 1つ目の<ItemLink id="storage_bus" />がケルタスクォーツの水晶を樽に保管します。
5. 2つ目の<ItemLink id="storage_bus" />により、メインネットワークが樽の中のケルタスクォーツの水晶すべてにアクセスできるようになります。
   ケルタスクォーツの水晶がメインストレージではなく優先的に樽に戻されるよう、高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されています。
