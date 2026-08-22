---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: ネットワーク接続
  icon: fluix_glass_cable
---

# ネットワーク接続

## 「ネットワーク」とは何か？

「ネットワーク」とは、[チャンネル](../ae2-mechanics/channels.md)を通せるブロック――[ケーブル](../items-blocks-machines/cables.md)やフルブロック機械、[デバイス](../ae2-mechanics/devices.md)――
によってつながれた[デバイス](../ae2-mechanics/devices.md)群のことです。
（<ItemLink id="charger" />、<ItemLink id="interface" />、<ItemLink id="drive" />など）
実は、技術的にはケーブル1本だけでもネットワークです。

## デバイスの配置についての余談

[ネットワーク](../ae2-mechanics/import-export-storage.md)ストレージへの押し込み・引き出しを行う<ItemLink id="interface" />や、ネットワークストレージの中身を読み取る
<ItemLink id="level_emitter" />、ネットワークストレージそのものである<ItemLink id="drive" />など、何らかの特定のネットワーク機能を持つ
[デバイス](../ae2-mechanics/devices.md)にとって、その物理的な設置位置は関係ありません。

繰り返しますが、**デバイスの物理的な位置は関係ありません**。重要なのはそのデバイスがネットワークに接続されていること
（そして当然ながらどのネットワークに接続されているか）だけです。

## ネットワーク接続

ネットワーク内で何が接続されているかを調べる簡単な方法は<ItemLink id="network_tool" />を使うことです。ネットワークワークツールは
ネットワーク上のすべてのコンポーネントを表示するので、あるはずのないものが見えたり、あるはずのものが見えなかったりすれば、
何か問題があるということです。

例えば、これは2つの別々のネットワークです。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        ネットワーク1
  </BoxAnnotation>

<BoxAnnotation color="#915dcd" min="2 0 0" max="3 2 2">
        ネットワーク2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

これも2つの別々のネットワークです。<ItemLink id="quartz_fiber" />はネットワーク接続を提供せずに[エネルギー](../ae2-mechanics/energy.md)だけを
共有するためです。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        ネットワーク1
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="1.3 0 0" max="3 2 2">
        ネットワーク2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

しかし、これは2つに分かれておらず、単一のネットワークです。[量子ブリッジ](../items-blocks-machines/quantum_bridge.md)は無線の
[高密度ケーブル](../items-blocks-machines/cables.md#dense-cable)のように振る舞うため、両端は同じネットワーク上にあります。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="7 3 3">
        すべて1つのネットワーク
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

これも単一のネットワークです。[ケーブル](../items-blocks-machines/cables.md)の色は、異なる色同士のケーブルが接続しないという点以外は
ネットワーク接続と一切関係ありません。すべての色はフルーシュ（「無色」）ケーブルには接続します。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        すべて1つのネットワーク
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 直感的でない接続

このケースでは、<ItemLink id="pattern_provider" />はフルブロックデバイスであるためケーブルのように振る舞い、
<ItemLink id="inscriber" />も同様に振る舞うため、これも単一のネットワークです。したがって、ネットワーク接続は
プロバイダーと刻印機を通り抜けます。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        すべて1つのネットワーク
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

これを防ぐには（[サブネットワーク](../ae2-mechanics/subnetworks.md)を使うオートクラフトセットアップの多くで便利です）、
<ItemLink id="certus_quartz_wrench" />でプロバイダーを右クリックして方向指定型にすることで、片側でチャンネルが
通らないようにできます。

<Row gap="40">
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="2 2 2">
        ネットワーク1
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="2 0 0" max="4 2 2">
        ネットワーク2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_directional_connection.snbt" />

  <BoxAnnotation color="#ee3333" min="1 .3 .3" max="1.3 .7 .7">
        ケーブルが接続していないことに注目してください
  </BoxAnnotation>

  <IsometricCamera yaw="255" pitch="30" />
</GameScene>
</Row>

方向指定のネットワーク接続を提供しない他のパーツとして、<ItemLink id="import_bus" />、<ItemLink id="storage_bus" />、
<ItemLink id="cable_interface" />のようなほとんどの[サブパート](../ae2-mechanics/cable-subparts.md)[デバイス](../ae2-mechanics/devices.md)が挙げられます。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/subpart_no_connection.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
