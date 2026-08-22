---
navigation:
  parent: example-setups/example-setups-index.md
  title: 上級ケルタス農場
  icon: certus_quartz_crystal
  position: 120
---

# 上級ケルタス農場

これは基本的に[準自動ケルタス農場](semiauto-certus-farm.md)と同じですが、MEシステムに完全に統合されています。

芽生えたブロックを大量に備蓄しておき、時々手動で補充する代わりに、この構成では
[チャージャーの自動化](charger-automation.md)と[水投入の自動化](throw-in-water-automation.md)
を使ってそれを自動的に行います。

**これは複雑な建築物で、一部が他の部分の裏に隠れています。あらゆる角度から見るために視点を回転させてください**

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/advanced_certus_farm.snbt" />

  <BoxAnnotation color="#ddaaaa" min="3.7 2 1" max="4 3 2">
        (1) 消滅プレーン #1: GUIによる設定はできませんが、幸運のエンチャントを付与できます。
  </BoxAnnotation>

  <BoxAnnotation color="#ddaaaa" min="2 2 1.7" max="3 3 2">
        (2) ストレージバス #1: ケルタスクォーツの水晶にフィルターされています。
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 2.5 1.5" color="#ff0000">
    塊破壊サブネット
  </DiamondAnnotation>

  <BoxAnnotation color="#aaddaa" min="3.7 1 1" max="4 2 2">
        (3) 消滅プレーン #2: GUIによる設定はできませんが、シルクタッチが付与されています。
  </BoxAnnotation>

  <BoxAnnotation color="#aaddaa" min="2 1 1.7" max="3 2 2">
        (4) ストレージバス #2: ケルタスクォーツブロックにフィルターされています。
        <BlockImage id="quartz_block" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 1.5 1.5" color="#00ff00">
    ケルタスブロック破壊サブネット
  </DiamondAnnotation>

  <BoxAnnotation color="#ffddaa" min="4 0.7 1" max="5 1 2">
        (5) 形成プレーン: デフォルト設定のままです。
  </BoxAnnotation>

  <BoxAnnotation color="#ffddaa" min="2 0.7 2" max="3 1 3">
        (6) インポートバス: 傷ついた芽生えたケルタスクォーツにフィルターされています。
        <BlockImage id="flawed_budding_quartz" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 0.5 1.5" color="#ddcc00">
    芽生えたブロック設置サブネット
  </DiamondAnnotation>

  <BoxAnnotation color="#aaaadd" min="1.7 2 2" max="2 3 3">
        (7) ストレージバス #3: ケルタスクォーツの水晶にフィルターされています。優先度がメインストレージより高く設定されています。
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#aaaadd" min="2 1 2" max="3 2 3">
        (8) インターフェース: 傷ついた芽生えたケルタスクォーツを1個自身に保持するよう設定され、クラフトカードを持っています。
        <Row><BlockImage id="flawed_budding_quartz" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="1.5 0.5 0" color="#00ff00">
        メインネットワーク、チャージャーの自動化、水投入の自動化へ
        <Row>
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/charger_automation.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/throw_in_water.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
        </Row>
    </DiamondAnnotation>

  <IsometricCamera yaw="165" pitch="5" />
</GameScene>

## 設定

### 塊破壊機:

* 1つ目の<ItemLink id="annihilation_plane" />(1)にはGUIがなく設定できませんが、幸運のエンチャントを付与できます。
* 1つ目の<ItemLink id="storage_bus" />(2)は<ItemLink id="certus_quartz_crystal" />にフィルターされています。

### ケルタスブロック破壊機:

* 2つ目の<ItemLink id="annihilation_plane" />(3)にはGUIがなく設定できませんが、シルクタッチを付与する必要があります。
* 2つ目の<ItemLink id="storage_bus" />(4)は<ItemLink id="quartz_block" />にフィルターされています。

### 芽生えたブロック設置機:

* <ItemLink id="formation_plane" />(5)はデフォルト設定のままです。
* <ItemLink id="import_bus" />(6)は<ItemLink id="flawed_budding_quartz" />にフィルターされています。

### メインネットワーク上:

* 3つ目の<ItemLink id="storage_bus" />(7)は<ItemLink id="certus_quartz_crystal" />にフィルターされ、
  メインストレージより高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されています。
* <ItemLink id="interface" />(8)は傷ついた芽生えたケルタスクォーツを1個自身に保持するよう設定され、<ItemLink id="crafting_card" />を持っています。

## 仕組み

### 塊破壊機:

塊破壊サブネットは[シンプルケルタス農場](simple-certus-farm.md)のサブネットと非常によく似た仕組みで動作します。

1. <ItemLink id="annihilation_plane" />は目の前のブロックを破壊しようとしますが、サブネット上の唯一のストレージが
   <ItemLink id="certus_quartz_crystal" />にフィルターされた<ItemLink id="storage_bus" />であるため、<ItemLink id="quartz_cluster" />しか破壊できません。
2. <ItemLink id="storage_bus" />がケルタスクォーツの水晶を樽に保管します。

### ケルタスブロック破壊機

ケルタスブロック破壊サブネットは、消耗した芽生えたブロックがただの<ItemLink id="quartz_block" />になった後、それを破壊する役割を果たします。
塊破壊機とよく似た仕組みで動作します。

1. <ItemLink id="annihilation_plane" />は目の前のブロックを破壊しようとしますが、サブネット上の唯一のストレージが
   <ItemLink id="quartz_block" />にフィルターされた<ItemLink id="storage_bus" />であるため、<ItemLink id="quartz_block" />しか破壊できません。
   プレーンにはシルクタッチが必要です。そうしないと芽生えたブロックが破壊時に劣化してしまい、プレーンが早すぎるタイミングで破壊してしまいます。
2. <ItemLink id="storage_bus" />がケルタスクォーツブロックを<ItemLink id="interface" />に保管し、
   [水投入の自動化](throw-in-water-automation.md)がそれを使って新しい<ItemLink id="flawed_budding_quartz" />を作れるようにします。

### 芽生えたブロック設置機

芽生えたブロック設置サブネットは、破壊機サブネットが古い消耗ブロックを破壊した際に、新しい<ItemLink id="flawed_budding_quartz" />を設置する役割を果たします。

1. <ItemLink id="import_bus" />が<ItemLink id="interface" />から芽生えたブロックを[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)にインポートします。
2. サブネット上の唯一のストレージは<ItemLink id="formation_plane" />で、これが芽生えたブロックを設置します。

### メインネットワーク上

* <ItemLink id="storage_bus" />により、メインネットワーク(および[チャージャーの自動化](charger-automation.md))が樽の中のケルタスクォーツの水晶すべてにアクセスできるようになります。
  ケルタスクォーツの水晶がメインストレージではなく優先的に樽に戻されるよう、高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されています。
* <ItemLink id="interface" />により、芽生えたブロック設置サブネットが<ItemLink id="flawed_budding_quartz" />にアクセスできるようになり、
  ケルタスブロック破壊サブネットが消耗したブロックをメインネットワークに戻す手段が得られます。
  <ItemLink id="crafting_card" />により、インターフェースはメインネットワークの[オートクラフト](../ae2-mechanics/autocrafting.md)に新しい芽生えたブロックをリクエストできます。
