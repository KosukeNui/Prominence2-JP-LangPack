---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ケーブル
  icon: fluix_glass_cable
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:white_glass_cable
- ae2:orange_glass_cable
- ae2:magenta_glass_cable
- ae2:light_blue_glass_cable
- ae2:yellow_glass_cable
- ae2:lime_glass_cable
- ae2:pink_glass_cable
- ae2:gray_glass_cable
- ae2:light_gray_glass_cable
- ae2:cyan_glass_cable
- ae2:purple_glass_cable
- ae2:blue_glass_cable
- ae2:brown_glass_cable
- ae2:green_glass_cable
- ae2:red_glass_cable
- ae2:black_glass_cable
- ae2:fluix_glass_cable
- ae2:white_covered_cable
- ae2:orange_covered_cable
- ae2:magenta_covered_cable
- ae2:light_blue_covered_cable
- ae2:yellow_covered_cable
- ae2:lime_covered_cable
- ae2:pink_covered_cable
- ae2:gray_covered_cable
- ae2:light_gray_covered_cable
- ae2:cyan_covered_cable
- ae2:purple_covered_cable
- ae2:blue_covered_cable
- ae2:brown_covered_cable
- ae2:green_covered_cable
- ae2:red_covered_cable
- ae2:black_covered_cable
- ae2:fluix_covered_cable
- ae2:white_covered_dense_cable
- ae2:orange_covered_dense_cable
- ae2:magenta_covered_dense_cable
- ae2:light_blue_covered_dense_cable
- ae2:yellow_covered_dense_cable
- ae2:lime_covered_dense_cable
- ae2:pink_covered_dense_cable
- ae2:gray_covered_dense_cable
- ae2:light_gray_covered_dense_cable
- ae2:cyan_covered_dense_cable
- ae2:purple_covered_dense_cable
- ae2:blue_covered_dense_cable
- ae2:brown_covered_dense_cable
- ae2:green_covered_dense_cable
- ae2:red_covered_dense_cable
- ae2:black_covered_dense_cable
- ae2:fluix_covered_dense_cable
- ae2:white_smart_cable
- ae2:orange_smart_cable
- ae2:magenta_smart_cable
- ae2:light_blue_smart_cable
- ae2:yellow_smart_cable
- ae2:lime_smart_cable
- ae2:pink_smart_cable
- ae2:gray_smart_cable
- ae2:light_gray_smart_cable
- ae2:cyan_smart_cable
- ae2:purple_smart_cable
- ae2:blue_smart_cable
- ae2:brown_smart_cable
- ae2:green_smart_cable
- ae2:red_smart_cable
- ae2:black_smart_cable
- ae2:fluix_smart_cable
- ae2:white_smart_dense_cable
- ae2:orange_smart_dense_cable
- ae2:magenta_smart_dense_cable
- ae2:light_blue_smart_dense_cable
- ae2:yellow_smart_dense_cable
- ae2:lime_smart_dense_cable
- ae2:pink_smart_dense_cable
- ae2:gray_smart_dense_cable
- ae2:light_gray_smart_dense_cable
- ae2:cyan_smart_dense_cable
- ae2:purple_smart_dense_cable
- ae2:blue_smart_dense_cable
- ae2:brown_smart_dense_cable
- ae2:green_smart_dense_cable
- ae2:red_smart_dense_cable
- ae2:black_smart_dense_cable
- ae2:fluix_smart_dense_cable
---

# ケーブル

<GameScene zoom="3" background="transparent">
  <ImportStructure src="../assets/assemblies/cables.snbt" />
  <IsometricCamera yaw="180" pitch="30" />
</GameScene>

MEネットワークは隣接するME対応機器同士でも構築されますが、ケーブルはより広い範囲にMEネットワークを拡張するための主な手段です。

異なる色のケーブルを使うことで、隣接するケーブル同士が接続しないようにでき、[チャンネル](../ae2-mechanics/channels.md)をより効率的に分配できます。また接続されたターミナルの色にも影響するため、すべてのターミナルを紫色にする必要はありません。フルーシュケーブルはどの色とも接続します。

なお、**チャンネルはケーブルの色とは一切関係ありません**

## 重要な注意

**AE2初心者でチャンネルに不慣れな場合は、できる限りスマートケーブルと高密度スマートケーブルを使用してください。チャンネルがネットワーク内をどのように経由するかが表示されるため、その挙動が理解しやすくなります。**

## もう一つの注意

**これらはアイテムや液体、エネルギーなどのパイプではありません。** 内部インベントリを持たず、パターンプロバイダーや機械が中に「押し込む」こともありません。ケーブルが行うのは、AE2の[デバイス](../ae2-mechanics/devices.md)同士をネットワークとして接続することだけです。

## ガラスケーブル

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/fluix_glass_cable.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="fluix_glass_cable" /> は最も単純に作れるケーブルで、電力と最大8[チャンネル](../ae2-mechanics/channels.md)を伝送します。17色のバリエーションがあり、デフォルトはフルーシュ色で、16種類の染料のいずれでも染色できます。

色付きケーブルをクラフトするには、同じ種類のケーブル8個（ガラス・スマートなど種類は揃える必要がありますが色は問いません）で任意の染料を囲みます。ワールド内でForge対応の塗装ブラシを使ってケーブルを塗ることもできます。

任意の色付きケーブルは水バケツと一緒にクラフトすることで染料を取り除けます。

ケーブルを羊毛で覆うと<ItemLink id="fluix_covered_cable" />になり、<ItemLink id="fluix_smart_cable" />をクラフトすれば、あなたの[チャンネル](../ae2-mechanics/channels.md)がどうなっているかをより把握しやすくなります。

<RecipeFor id="fluix_glass_cable" />

<RecipeFor id="blue_glass_cable" />

## カバーケーブル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_covered_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

カバーケーブルのバリエーションは、<ItemLink id="fluix_glass_cable" /> と比べてゲームプレイ上の利点はありません。ただし、覆われた見た目を好む場合には、見た目の選択肢として使用できます。

<ItemLink id="fluix_glass_cable" /> と同じ方法で色を付けられます。<ItemLink id="fluix_covered_cable" /> を4個、レッドストーンとグロウストーンと一緒にクラフトすると<ItemLink id="fluix_covered_dense_cable" />になります。

<Recipe id="network/cables/covered_fluix" />

<RecipeFor id="blue_covered_cable" />

## 高密度ケーブル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_covered_dense_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

より高い容量を持つケーブルで、通常のケーブルが8チャンネルまでしか伝送できないのに対し、こちらは32チャンネルを伝送できます。ただしバスをサポートしないため、バスやパネルを使う前に、まず高密度ケーブルからより小さいケーブル（<ItemLink id="fluix_glass_cable" /> や <ItemLink id="fluix_smart_cable" /> など）へ変換する必要があります。

高密度ケーブルは、チャンネルの「最短経路」の挙動をわずかに上書きします。チャンネルは高密度ケーブルまでの最短経路を通り、そこからその高密度ケーブルを経由してコントローラーまでの最短経路を通ります。

<Recipe id="network/cables/dense_covered_fluix" />

<RecipeFor id="blue_covered_dense_cable" />

## スマートケーブル

<Row>
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_smart_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_smart_dense_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
</Row>

見た目は <ItemLink id="fluix_covered_cable" /> といくらか似ていますが、ケーブル上のチャンネル使用状況を可視化する診断機能を備えています。チャンネルはケーブルの黒い縞模様に沿って走る、色付きの光った線として表示され、ネットワーク上でチャンネルがどのように使われているかを把握できます。通常のスマートケーブルでは、最初の4チャンネルはケーブルの色に合った線として表示され、次の4チャンネルは白い線として表示されます。高密度スマートケーブルでは、各縞が4チャンネルを表します。

<ItemLink id="controller" /> のあるネットワークでは、ケーブル上の線はチャンネルが実際に通る経路を正確に示します。

アドホックネットワーク上のスマートケーブルは、そのケーブルを流れるチャンネル数ではなく、代わりにネットワーク全体で使用中のチャンネル数を表示します。

これらも <ItemLink id="fluix_glass_cable" /> と同じ方法で色を付けられます。

<Recipe id="network/cables/smart_fluix" />

<Recipe id="network/cables/dense_smart_fluix" />

<RecipeFor id="blue_smart_cable" />
