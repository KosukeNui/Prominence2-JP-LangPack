---
navigation:
  parent: example-setups/example-setups-index.md
  title: アメジスト農場
  icon: minecraft:amethyst_shard
---

# アメジストの農場化

<ItemLink id="growth_accelerator" />はアメジストにも効果がありますが、[ケルタスの芽](../items-blocks-machines/budding_certus.md)を
<ItemLink id="annihilation_plane" />でフィルターする通常の方法はアメジストの芽には通用しません。未成熟なケルタスの芽が
<ItemLink id="certus_quartz_dust" />をドロップするのに対し、未成熟なアメジストの芽は何もドロップしないため、
ネットワークは常に「何もない」ものを保管できてしまい、消滅プレーンが常にそれを破壊してしまいます。

これを回避する方法は、消滅プレーンにシルクタッチを付与することです。そうすれば未成熟なアメジストの芽も何か
(芽の物理ブロックの各成長段階)をドロップするようになり、フィルターできるようになります。

その後、<ItemLink id="minecraft:amethyst_cluster" />を<ItemLink id="formation_plane" />で改めて設置し、
シルクタッチなしの<ItemLink id="annihilation_plane" />で再度破壊することで、<ItemLink id="minecraft:amethyst_shard" />を得ます。

なお、塊には向きがあるため、形成プレーンの正面には必ず設置面となる固体ブロックが必要です。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/amethyst_farm.snbt" />

  <BoxAnnotation color="#dddddd" min="2.7 1 1" max="3 2 2">
        (1) 消滅プレーン #1: GUIによる設定はできませんが、シルクタッチが付与されています。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1 1" max="2.3 2 2">
        (2) 形成プレーン: アメジストの塊にフィルターされています。
        <ItemImage id="minecraft:amethyst_cluster" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 0.7 1" max="2 1 2">
        (3) 消滅プレーン #2: GUIによる設定はできませんが、幸運のエンチャントを付与できます。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 1" max="1.3 1 2">
        (4) ストレージバス #1: アメジストのかけらにフィルターされています。
        <ItemImage id="minecraft:amethyst_shard" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 .7" max="1 1 1">
        (5) ストレージバス #2: アメジストのかけらにフィルターされています。優先度がメインストレージより高く設定されています。
        <ItemImage id="minecraft:amethyst_shard" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* 1つ目の<ItemLink id="annihilation_plane" />(1)にはGUIがなく設定できませんが、シルクタッチを付与する必要があります。
* <ItemLink id="formation_plane" />(2)は<ItemLink id="minecraft:amethyst_cluster" />にフィルターされています。
* 2つ目の<ItemLink id="annihilation_plane" />(3)にはGUIがなく設定できませんが、幸運のエンチャントを付与できます。
* 1つ目の<ItemLink id="storage_bus" />(4)は<ItemLink id="minecraft:amethyst_shard" />にフィルターされています。
* 2つ目の<ItemLink id="storage_bus" />(5)は<ItemLink id="minecraft:amethyst_shard" />にフィルターされ、
  メインストレージより高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されています。

## 仕組み

1. 1つ目の<ItemLink id="annihilation_plane" />は目の前のブロックを破壊しようとしますが、サブネット上の唯一のストレージが
   アメジストの塊にフィルターされた<ItemLink id="formation_plane" />であるため、<ItemLink id="minecraft:amethyst_cluster" />しか破壊できません。
   これはプレーンにシルクタッチが付与されているために成り立つ仕組みで、そうでなければ未成熟な芽は何もドロップしないため破壊できてしまいます。
2. <ItemLink id="formation_plane" />がその向かいのブロックに塊を設置します。
3. 2つ目の<ItemLink id="annihilation_plane" />が塊を破壊し、<ItemLink id="minecraft:amethyst_shard" />を生成します。
4. 1つ目の<ItemLink id="storage_bus" />がかけらを樽に保管します。技術的にはフィルターは不要です。なぜなら2つ目の消滅プレーンが
   遭遇するのは完全に成長した塊だけのはずだからです。
5. 2つ目の<ItemLink id="storage_bus" />により、メインネットワークが樽の中のアメジストのかけらすべてにアクセスできるようになります。
   アメジストのかけらがメインストレージではなく優先的に樽に戻されるよう、高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されています。
