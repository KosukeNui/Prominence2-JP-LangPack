---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: P2Pトンネル
  icon: me_p2p_tunnel
  position: 210
categories:
- devices
item_ids:
- ae2:me_p2p_tunnel
- ae2:redstone_p2p_tunnel
- ae2:item_p2p_tunnel
- ae2:fluid_p2p_tunnel
- ae2:fe_p2p_tunnel
- ae2:light_p2p_tunnel
---

# ポイント・トゥ・ポイント・トンネル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_tunnels.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

P2Pトンネルは、アイテム・液体・レッドストーン信号・電力・光、そして[チャンネル](../ae2-mechanics/channels.md)などを、
ネットワークと直接やり取りさせることなくネットワークの中で移動させる手段です。P2Pトンネルには多くの種類がありますが、
それぞれ自身の特定の種類のものしか運搬できません。基本的には、距離を隔てた2つのブロック面を直接接続するポータルのように
動作します。双方向ではなく、入力と出力が明確に定義されています。

![Portal](../assets/assemblies/p2p_portal.png)

例えば、Item P2Pに面したホッパーは、樽に直接接続されているかのように振る舞い、アイテムが流れます。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_hopper_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

しかし、隣り合った2つの樽の間ではアイテムは転送されません。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_barrel_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Redstone P2Pのような、他の種類も存在します。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_redstone.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## P2Pトンネルの種類と同調

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_tunnels.snbt" />
  <IsometricCamera yaw="180" pitch="90" />
</GameScene>

P2Pトンネルには多くの種類があります。直接クラフトできるのはME P2Pトンネルのみで、他の種類は他のP2Pトンネルに特定のアイテムで
右クリックすることによって作られます。
- ME P2Pトンネル: 任意の[ケーブル](../items-blocks-machines/cables.md)で右クリックして選択します。
- Redstone P2Pトンネル: さまざまなレッドストーン部品で右クリックして選択します。
- Item P2Pトンネル: チェストやホッパーで右クリックして選択します。
- Fluid P2Pトンネル: バケツや瓶で右クリックして選択します。
- Energy P2Pトンネル: エネルギーを含むほぼ任意のアイテムで右クリックして選択します。
- Light P2Pトンネル: たいまつやグロウストーンで右クリックして選択します。

トンネルの種類によっては癖があります。例えば、ME P2Pトンネルのチャンネルは他のME P2Pトンネルを通過できず、
Energy P2Pトンネルは自身を流れるFEやEに対して、自身の[エネルギー](../ae2-mechanics/energy.md)消費量を増加させることで
間接的に5%の税を徴収します。

## 最もよく使われるP2Pの形

P2Pトンネルの最も一般的な使い道は、ME P2Pトンネルを使って[チャンネル](../ae2-mechanics/channels.md)輸送の密度を圧縮することです。
高密度ケーブルの束の代わりに、1本の高密度ケーブルだけで多数のチャンネルを運搬できます。

この例では、8本のME P2P入力がメインネットワークの<ItemLink id="controller" />から256チャンネル(8*32)を受け取り、8本のME P2P出力が
それらを別の場所へ出力しています。それぞれのP2Pトンネルの入力または出力がチャンネルを1つずつしか使用していないことに注目してください。
こうすることで、細いケーブル1本で多数のチャンネルを通すことができます。さらに、このP2Pトンネルは専用の[サブネットワーク](../ae2-mechanics/subnetworks.md)上に
あるため、これを行うのにメインネットワークのチャンネルを一切消費していません!また、P2Pトンネルはコントローラーに直接接続することも
できますが、[高密度スマートケーブル](../items-blocks-machines/cables.md#smart-cable)を間に挟むことで、チャンネルをより見やすく可視化できることにも注目してください。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/p2p_compact_channels.snbt" />

  <BoxAnnotation color="#dddddd" min="1.3 1.3 6.3" max="2 2.7 6.7">
        クォーツファイバーが、メインネットワークとP2Pサブネットワークの間でエネルギーを共有しています。
  </BoxAnnotation>

  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

もう1つの例(こちらは[量子ネットワークブリッジ](quantum_bridge.md)との併用例)として、手直しする気になれない
このMSペイントの図も参照してください。

![P2P and quantum bridges](../assets/diagrams/p2p_quantum_network.png)

## ネスト

しかし、これを使って1本のケーブルに無限のチャンネルを通すことはできません。ME P2Pトンネルのチャンネルは別のME P2Pトンネルを
通過しないため、これらを再帰的にネストすることはできません。赤いケーブル上にある外側のレイヤーのME P2Pトンネルがオフラインに
なっているのに注目してください。これはME P2Pトンネルにのみ当てはまり、他の種類のP2PトンネルはME P2Pトンネルを通過できることに
注意してください。Redstone P2Pトンネルが問題なく動作していることからもわかります。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_nesting.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

## リンク

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_linking_frequency.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

P2Pトンネルの接続の両端は、<ItemLink id="memory_card" />を使ってリンクできます。周波数はトンネルの背面に2x2の色の配列として
表示されます。
- Shift+右クリック: 新しいP2Pリンク周波数を生成
- 右クリック: 設定・アップグレードカード・リンク周波数をペースト

Shift+右クリックしたトンネルが入力、右クリックしたトンネルが出力になります。出力は複数持つことができますが、ME P2Pトンネルの
場合、入力に流れるチャンネルが出力間で分割されるため、チャンネルを複製することはできません。

## レシピ

<RecipeFor id="me_p2p_tunnel" />
