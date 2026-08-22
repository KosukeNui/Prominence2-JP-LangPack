---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: ネットワーク接続
  icon: fluix_glass_cable
---

# ネットワーク接続

## 「ネットワーク」とはどういう意味ですか?

「ネットワーク」とは、[ケーブル](../items-blocks-machines/cables.md)やフルブロックのマシンや[デバイス](../ae2-mechanics/devices.md)など、  
[チャンネル](../ae2-mechanics/channels.md)が通過できるブロックによってリンクされた[デバイス](../ae2-mechanics/devices.md)のグループです。  
(<ItemLink id="charger" />、<ItemLink id="interface" />、<ItemLink id="drive" />など)  
技術的には、1本のケーブルがネットワークになります。

## デバイスのポジショニングに関する余談

特定のネットワーク機能 ([ネットワークストレージ](../ae2-mechanics/import-export-storage.md) に搬入出する<ItemLink id="interface" />、  
ネットワークストレージの内容を読み取る<ItemLink id="level_emitter" />、  
ネットワークストレージである<ItemLink id="drive" />など)を持つ[デバイス](../ae2-mechanics/devices.md)の場合、デバイスの物理的な位置は異なります。

繰り返しますが、**デバイスの物理的な位置は重要ではありません**。  
重要なのは、デバイスがネットワークに接続されているかどうか(もちろん、どのネットワークに接続されているか)だけです。

## ネットワーク接続

ネットワーク内に何が接続されているかを確認する簡単な方法は、<ItemLink id="network_tool" />を使用することです。  
ネットワーク上のすべてのコンポーネントが表示されるため、表示すべきでないものが表示されたり、  
表示されるべきものが表示されなかったりする場合は、問題があります。

たとえば、これは 2 つの別個のネットワークです。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        Network 1
  </BoxAnnotation>

<BoxAnnotation color="#915dcd" min="2 0 0" max="3 2 2">
        Network 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="quartz_fiber" />はネットワーク接続を提供せずに[エネルギー](../ae2-mechanics/energy.md)を共有するため、　　
これも2つの別個のネットワークです。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        Network 1
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="1.3 0 0" max="3 2 2">
        Network 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

ただし、これは1つのネットワークにすぎず、2つの別個のネットワークではありません。  
[量子ブリッジ](../items-blocks-machines/quantum_bridge.md)は無線[高密度ケーブル](../items-blocks-machines/cables.md#dense-cable)のように動作するため、両端は同じネットワーク上にあります。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="7 3 3">
        All 1 network
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

[ケーブル](../items-blocks-machines/cables.md)の色は、異なる色のケーブルが互いに接続されていないことを除き、  
ネットワーク接続とは関係がないため、これも1つのネットワークにすぎません。すべての色はFluix(または「無色」)ケーブルに接続します。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        All 1 network
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 直感的ではない接続

この場合、フルブロックデバイスである <ItemLink id="pattern_provider" />はケーブルのように動作し、  
<ItemLink id="inscriber" />も同様の動作をするため、これは1つのネットワークにすぎません。  
したがって、ネットワーク接続はプロバイダーと刻印機を通過します。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        All 1 network
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

これを防ぐには([サブネットワーク](../ae2-mechanics/subnetworks.md)を含む多くの自動作成セットアップに役立ちます)、  
<ItemLink id="certus_quartz_wrench" />でプロバイダーを右クリックして方向を指定できます。この場合、片側にはチャネルが通過しません。

<Row gap="40">
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="2 2 2">
        Network 1
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="2 0 0" max="4 2 2">
        Network 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_directional_connection.snbt" />

  <BoxAnnotation color="#ee3333" min="1 .3 .3" max="1.3 .7 .7">
        ケーブルが接続されない様子を観察してください
  </BoxAnnotation>

  <IsometricCamera yaw="255" pitch="30" />
</GameScene>
</Row>

方向性のあるネットワーク接続を提供しない他のパーツは、  
<ItemLink id="import_bus" />、<ItemLink id="storage_bus" />、<ItemLink id="cable_interface" />などの  
ほとんどの[サブパーツ](../ae2-mechanics/cable-subparts.md) [デバイス](../ae2-mechanics/devices.md)です。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/subpart_no_connection.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>