---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: コントローラー
  icon: controller
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:controller
---

# コントローラー

<BlockImage id="controller" p:state="online" scale="8" />

コントローラーは、[MEネットワーク](../ae2-mechanics/me-network-connections.md)のルーティングの中枢です。
これが無いと、ネットワークは「アドホック」状態となり、チャンネルを使用する[デバイス](../ae2-mechanics/devices.md)は合計で最大8個までしか接続できません。

1つの[MEネットワーク](../ae2-mechanics/me-network-connections.md)にコントローラーを2つ持つことはできません。

コントローラーは、面ごとに32[チャンネル](../ae2-mechanics/channels.md)を提供します。

コントローラーが機能するには、コントローラーブロック1つにつき6 AE/tが必要です。コントローラーブロック1つは8000 AEを蓄えられるため、より大きなネットワークでは追加のエネルギーストレージが必要になる場合があります。詳細は[エネルギー](../ae2-mechanics/energy.md)を参照してください。

マルチブロックのコントローラーは、かなり自由な形状で組み立てられます。

<GameScene zoom="2" background="transparent">
  <ImportStructure src="../assets/assemblies/controllers.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

ただし、いくつか守らなければならないルールがあります。

1.  [MEネットワーク](../ae2-mechanics/me-network-connections.md)上のすべてのコントローラーブロックは接続されていなければなりません。そうでない場合、ブロックは赤くなります。
2.  コントローラーのサイズは7x7x7以内でなければなりません。そうでない場合は赤くなります。
3.  コントローラーは、隣接するブロックをいずれか1つの軸方向にしか2つまで持てません。このルールに違反するブロックは無効化され、赤くなります。

<GameScene zoom="2" background="transparent">
  <ImportStructure src="../assets/assemblies/controller_rules.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

すべてのルールが守られ、電力が供給されていれば、コントローラーは光り、色が変化し続けるはずです。

コントローラーを右クリックすると、<ItemLink id="network_tool" />と同じGUIが開きます。

## レシピ

<RecipeFor id="controller" />
