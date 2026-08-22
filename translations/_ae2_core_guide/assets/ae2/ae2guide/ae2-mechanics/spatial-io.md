---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: 空間IO
  icon: spatial_storage_cell_2
---

# 空間IO

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/spatial_storage_1x1x1.snbt" />

  <BoxAnnotation color="#33dd33" min="1 1 1" max="2 2 2">
        移動対象の空間
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />

</GameScene>

空間IOは、ワールド内の物理的な空間の体積を切り取り・貼り付けする方法です。<ItemLink id="flawless_budding_quartz" />を移動させたり、
拠点内の部屋で様々な内装を入れ替えて用途を変えたりするのに使えます。エンドポータルを移動させることさえ可能です！

これは、定義した体積を空間ストレージディメンション内の同じサイズの体積と*入れ替える*ことで動作します。標識（パイロン）の配列内にあるものは
空間ストレージディメンションへ送られ、そのディメンション内にあるものはパイロン配列へ送られます。

つまり、ディメンション間を移動する何らかの手段があれば（空間IOでテレポーターを作ることも*可能*ですが、
実現するのは非常に複雑で少々不安定なため、本ガイドの範囲を超えます）、カスタムサイズのコンパクト機械やポケットディメンションのように
使うことができます。

# マルチブロックのセットアップ

空間IOは、機能させ、切り取り・貼り付けする体積を定義するために、構成部品を特定の配置にする必要があります。

すべての構成部品は機能するために同一の[ネットワーク](me-network-connections.md)上になければならず、1つのネットワークに空間IOセットアップは
1つしか置けません。そのため[サブネットワーク](subnetworks.md)の使用を推奨します。

## 空間入出力ポート

<BlockImage id="spatial_io_port" p:powered="true" scale="4" />

<ItemLink id="spatial_io_port" />は空間IO操作を制御します。マルチブロックセットアップの統計情報を表示し、
[空間セル](../items-blocks-machines/spatial_cells.md)を保持します。

表示される情報は以下の通りです。
- ネットワーク内の貯蔵[エネルギー](energy.md)と最大値
- 操作を実行するために必要なエネルギー。これはかなり大きくなることがあり、瞬間的に消費されるため、
  すべてを賄えるだけの十分な[エネルギーセル](../items-blocks-machines/energy_cells.md)を用意してください。
- パイロン配列の効率
- 定義された体積のサイズ

空間IO操作を実行するには、入力スロットに空間ストレージセルを置き、空間入出力ポートにレッドストーンパルスを与えます。
すると、パイロン内の体積と空間ストレージディメンション内の体積が*入れ替わり*ます。つまり、ある一連のブロックを
空間ストレージディメンションへ送った後、*パイロン内に別の一連のブロックを置き*、セルを入力スロットに戻して
入出力ポートを再度起動すると、2番目のブロック群が消え、1番目のブロック群が再出現します。

**注意してください。定義された体積内にいるエンティティは、あなた自身も含めすべて一緒に運ばれます。脱出手段がない場合、
暗く何もない空間ストレージディメンション内に閉じ込められてしまいます。** 友達をびっくりさせるのに使いましょう！

## パイロン

<BlockImage id="spatial_pylon" p:powered_on="true" scale="4" />

<ItemLink id="spatial_pylon" />は空間IOセットアップの主要な構成要素で、影響を受ける体積を定義します。

体積は、パイロンの外側の境界ボックスから全方向に1ブロック内側へ縮めたものとして定義されます。

ルールは以下の通りです。
- 最小サイズは3x3x3（これは1x1x1の体積を定義します）
- すべての空間パイロンは外側の境界ボックス内に収まっていなければなりません
- すべての空間パイロンは同一ネットワーク上になければなりません
- すべてのパイロンは長さが2ブロック以上でなければなりません

例えば、3x3x3の体積を定義したいとします。ルール2に従い、すべてのパイロンは定義したい体積を囲む5x5x5のシェル内に
収まっていなければなりません。その1ブロック厚の5x5x5シェル内に収まっている限り、ほぼどんな配置でも構いません。

<GameScene zoom="4" interactive={true}>
<ImportStructure src="../assets/assemblies/spatial_storage_3x3x3_pylon_demonstration.snbt" />

<BoxAnnotation color="#33dd33" min="1 1 1" max="4 4 4">
        移動対象の空間
  </BoxAnnotation>

<BoxAnnotation color="#3333ff" min="5 5 0" max="0 0 5">
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

より現実的なセットアップは次のようになります。

<GameScene zoom="4" interactive={true}>
<ImportStructure src="../assets/assemblies/better_spatial_storage_3x3x3.snbt" />

<BoxAnnotation color="#33dd33" min="1 1 1" max="4 4 4">
        移動対象の空間
  </BoxAnnotation>

<BoxAnnotation color="#3333ff" min="5 5 0" max="0 0 5">
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 効率

パイロン配列の効率は、シェルをどれだけ埋めているかに依存します。大きな体積の周りに最小限のセットアップしか
組まないと非常に非効率になり、*数十億*AEが必要になることもあります。

## セルのサイズ

一度[空間セル](../items-blocks-machines/spatial_cells.md)が使用されると、そのセルはXYZの寸法（例: 3x4x2）が永久に固定され、
空間ストレージディメンション内のある体積にリンクされます。**一度使用した空間セルはリセット・フォーマット・サイズ変更ができません。**
異なる寸法で使いたい場合は新しいセルを作ってください。

これはセルの名前にある寸法とは異なります。16³セルは16x16x16*まで*の任意の寸法を持てます。

なお、この体積には向きがあり、回転させることはできません。2x2x3の体積は、同じ体積であっても3x2x2の体積とは
同一とみなされません。

セルのXYZ寸法が（入出力ポートに表示される）定義済みの体積と一致しない場合、入出力ポートは動作しません。
