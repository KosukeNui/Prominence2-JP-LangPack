---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 量子ネットワークブリッジ
  icon: quantum_ring
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:quantum_link
- ae2:quantum_ring
---

# 量子ネットワークブリッジ

![A formed Quantum Network Bridge](../assets/diagrams/quantum_bridge_demonstration.png)

量子ネットワークブリッジは、[ネットワーク](../ae2-mechanics/me-network-connections.md)を無限の距離に、さらにはディメンション間にまで
拡張できます。合計32チャンネルを運搬でき(各面にどれだけケーブルが接続されているかに関わらず)、実質的には無線の
[高密度ケーブル](cables.md#dense-cable)のように機能します。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/quantum_bridge_internal_structure_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/quantum_bridge_internal_structure_2.snbt" />

  <BoxAnnotation color="#33dd33" min="1 1 1" max="6 2 3">
        2つの端点をつなぐ、仮想的なケーブル
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

なお、**両側ともチャンクロードされている必要がある**ため、2つの側が離れている場合は<ItemLink id="spatial_anchor" />や
他のチャンクローダーを使用する必要があります。

# ME量子リング

<BlockImage id="quantum_ring" scale="8" />

これらのブロック8個を<ItemLink id="quantum_link" />の周囲に配置すると、量子ネットワークブリッジが作成されます。
<ItemLink id="quantum_link" />に隣接する4つの<ItemLink id="quantum_ring" />ブロックのみがネットワーク接続を受け付け、
角の4つのブロックはケーブルを接続できません。

## レシピ

<RecipeFor id="quantum_ring" />

# ME量子リング室

<BlockImage id="quantum_link" scale="8" />

このブロック1個を<ItemLink id="quantum_ring" />で囲むと、量子ネットワークブリッジが作成されます。このブロックはケーブルに
接続せず、完全なブリッジが作られたときのみネットワークの一部として認識されます。

このブロックのインベントリは<ItemLink id="quantum_entangled_singularity" />を1個だけ保持でき、自動化でアクセスできます。

## レシピ

<RecipeFor id="quantum_link" />
