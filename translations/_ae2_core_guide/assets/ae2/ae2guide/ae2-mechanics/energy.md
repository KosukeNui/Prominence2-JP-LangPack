---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: エネルギー
  icon: energy_cell
---

# エネルギー

あなたのネットワークを稼働させるにはエネルギーが必要です。ネットワークは、[デバイス](../ae2-mechanics/devices.md)が直接消費するエネルギープールを持ち、
<ItemLink id="vibration_chamber" />、<ItemLink id="energy_acceptor" />（および<ItemLink id="controller" />）がそこへエネルギーを供給します。
ネットワーク上のどこかを<ItemLink id="network_tool" />で右クリックする、あるいはコントローラーがあればそのコントローラーを右クリックすることで、
そのネットワークのエネルギー統計を確認できます。このネットワーク全体での貯蔵・分配の仕組みにより、
エネルギー転送速度の上限は存在しません。そのためデバイスは任意の高い量のエネルギーを消費でき、
エネルギーアクセプターはエネルギー貯蔵量の許す限り、事実上無制限の速度で受け入れることができます。

## エネルギーの受け入れ

<Row>
  <BlockImage id="energy_acceptor" scale="4" />

  <GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/blocks/cable_energy_acceptor.snbt" />
  </GameScene>

  <BlockImage id="controller" p:state="online" scale="4" />

  <BlockImage id="vibration_chamber" p:active="true" scale="4" />
  
  <BlockImage id="crystal_resonance_generator" scale="4" />
</Row>

AE2は内部でForge Energy（Forge版）やTechReborn Energy（Fabric版）を直接使用しません。代わりにそれらを
独自の単位であるAEに変換します。この変換は一方向のみです。エネルギーは<ItemLink id="energy_acceptor" />や
<ItemLink id="controller" />によって変換できますが、コントローラーの面はより多くの[チャンネル](../ae2-mechanics/channels.md)を得るために使う方が良いでしょう。
<ItemLink id="vibration_chamber" />で発電することも、<ItemLink id="crystal_resonance_generator" />を使ってパッシブに発電することもできますが、AE2は
より優れた発電手段を持つ他のテクノロジー系MODと組み合わせて使うことを想定して設計されています。

つまり、拠点のエネルギー分配インフラを設計する際は、AE2ネットワークを1つの巨大なマルチブロック機械として
扱うのが最善だということです。

Forge EnergyおよびTechreborn Energyの変換比率は以下の通りです。

*   2 FE = 1 AE（Forge）
*   1 E  = 2 AE（Fabric）

## エネルギーストレージ

<Row>
  <BlockImage id="energy_cell" scale="4" p:fullness="4" />

  <BlockImage id="dense_energy_cell" scale="4" p:fullness="4" />

  <BlockImage id="creative_energy_cell" scale="4" />
</Row>

当然の理由により、ネットワークは1ゲームティックあたり、自身が貯蔵できる量を超えるエネルギーを取り込んだり消費したりできません。ネットワークが
800 AEしか貯蔵できない場合、[デバイス](../ae2-mechanics/devices.md)がエネルギーを要求しても、（貯蔵量が満タンだと仮定して）最大800 AEしか
使用できず、エネルギーアクセプターも（貯蔵量が空だと仮定して）最大800 AEしかネットワークに投入できません。

これは奇妙な挙動の一般的な原因です。例えば、エネルギーアクセプター・ドライブ・ターミナルといくつかのデバイスだけの小さなネットワークを作り、
インベントリいっぱいの丸石を一気にネットワークに投げ込もうとしたとします。その丸石を1ゲームティックで一度に挿入するには、
ネットワークが貯蔵しているよりも多くのエネルギーが必要になるため、丸石の一部しか挿入されず、ネットワークは
エネルギー切れになり、その結果再起動します。

**これはエネルギーセルを追加することで解決できます。**

ネットワークには、ケーブル・機械・パーツ1つあたり25 AEの内蔵エネルギーバッファがあります。

<ItemLink id="controller" />には少量の内部エネルギー貯蔵があり、8,000 AEです。

<ItemLink id="energy_cell" />は20万AEを貯蔵でき、ほとんどの用途にはこれ1個で十分で、
通常のネットワーク使用時の電力サージも問題なく処理できます。

<ItemLink id="dense_energy_cell" />は160万AEを貯蔵でき、貯蔵した電力だけでネットワークを運用したい場合や、
大規模な[空間ストレージ](spatial-io.md)セットアップの膨大な瞬間的エネルギー消費を処理したい場合に使います。

<ItemLink id="creative_energy_cell" />はテスト用のクリエイティブアイテムで、無限のパワーを提供します。
