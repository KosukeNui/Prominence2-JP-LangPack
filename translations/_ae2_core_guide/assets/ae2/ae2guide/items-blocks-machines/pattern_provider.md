---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEパターンプロバイダー
  icon: pattern_provider
  position: 210
categories:
- devices
item_ids:
- ae2:pattern_provider
- ae2:cable_pattern_provider
---

# MEパターンプロバイダー

<Row gap="20">
<BlockImage id="pattern_provider" scale="8" />
<BlockImage id="pattern_provider" p:push_direction="up" scale="8" />
<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_pattern_provider.snbt" />
</GameScene>
</Row>

パターンプロバイダーは、[オートクラフト](../ae2-mechanics/autocrafting.md)システムがワールドとやり取りするための主要な手段です。
自身の[パターン](patterns.md)にある材料を隣接するインベントリへ押し出し、また、アイテムを挿入することでネットワークへ
挿入することもできます。しばしば、機械の出力を(多くの場合、材料を押し出したのと同じ)近くのパターンプロバイダーへ
パイプで戻すことで、<ItemLink id="import_bus" />を使って機械の出力をネットワークへ引き込む代わりにチャンネルを節約できます。

なお、パターンプロバイダーはクラフトCPU内の[クラフトストレージ](crafting_cpu_multiblock.md#crafting-storage)から材料を直接
押し出すため、実際にはその材料をインベントリに保持することはありません。そのため、パターンプロバイダーからパイプで
取り出すことはできません。プロバイダーに一度別のインベントリ(樽など)へ押し出させてから、そこからパイプで取り出す必要があります。

また、プロバイダーは材料を*全て*一度に押し出す必要があり、半分のバッチを押し出すことはできません。これは活用できる仕様です。

パターンプロバイダーは[サブネット](../ae2-mechanics/subnetworks.md)上のインターフェースと特別なやり取りをします。インターフェースが
未編集(リクエストスロットに何も入っていない)の場合、プロバイダーはそのインターフェースを完全にスキップし、そのサブネットの
[ストレージ](../ae2-mechanics/import-export-storage.md)へ直接押し出します。つまりインターフェースをスキップし、レシピのバッチで
埋めることも無く、さらに重要な点として、機械に空きができるまで次のバッチを挿入しません。これはブロッキングモードと正しく
連携し、プロバイダーはインターフェースのスロットではなく、機械のスロットにある材料を監視します。

例えば、この設備では、精錬対象の素材と燃料の両方を、かまどの対応するスロットに直接押し込みます。これを使えば、
1つの機械の複数の面や、複数の機械へパターンプロバイドすることができます。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/furnace_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) パターンプロバイダー: ケルタスクォーツのレンチを使った方向指定バリアント。対応する処理パターンを設定済み。

        ![Iron Pattern](../assets/diagrams/furnace_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (2) インターフェース: デフォルト設定のまま。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="1.3 2 1">
        (3) ストレージバス #1: 石炭にフィルター設定。
        <ItemImage id="minecraft:coal" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 2 0" max="1 2.3 1">
        (4) ストレージバス #2: 反転カードを使い、石炭をブラックリストとしてフィルター設定。
        <Row><ItemImage id="minecraft:coal" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

これは複数の機械へ提供する場合の一般的な説明図です。

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        インターフェース(フルブロックでなくフラットである必要があります)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        ストレージバス
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        パターンプロバイドしたい場所
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

同一のパターンを持つ複数のパターンプロバイダーがサポートされており、並行して動作します。

パターンプロバイダーはバッチをすべての面にラウンドロビン方式で振り分けようとするため、接続された全ての機械が並行して使用されます。

## バリアント

パターンプロバイダーには通常型・方向指定型・フラット/[サブパート](../ae2-mechanics/cable-subparts.md)型の3種類のバリアントがあります。
これは材料をどの面に押し出すか、どの面からアイテムを受け取るか、どの面にネットワーク接続を提供するかに影響します。

*   通常のパターンプロバイダーは全ての面に材料を押し出し、全ての面から入力を受け取り、ほとんどのAE2機械と同様、
    全ての面にケーブルのようにネットワーク接続を提供します。

*   方向指定パターンプロバイダーは、<ItemLink id="certus_quartz_wrench" />を通常のパターンプロバイダーに使用して向きを変えることで
    作られます。選択された面にのみ材料を押し出し、全ての面から入力を受け取りますが、選択された面には特にネットワーク接続を
    提供しません。これにより、ネットワークを接続せずにAE2機械へ材料を押し出せるため、サブネットワークを作りたい場合に便利です。

*   フラット型パターンプロバイダーは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)であり、同じケーブルに複数配置でき、
    コンパクトな設備を組めます。方向指定パターンプロバイダーの選択された面と同様に動作し、パターンの提供・入力の受け取りを
    行いますが、その面には**ネットワーク接続を提供しません**。

パターンプロバイダーはクラフトグリッドで通常型とフラット型を切り替えられます。

## 設定

パターンプロバイダーにはさまざまなモードがあります。

*   **ブロッキングモード**は、機械内にすでに材料が入っている場合、プロバイダーが新しいバッチの材料を押し出すのを防ぎます。
*   **クラフトロック**は、さまざまなレッドストーン条件によって、または前回のクラフト結果がその特定のパターンプロバイダーに
    挿入されるまで、プロバイダーをロックできます。
*   プロバイダーは<ItemLink id="pattern_access_terminal" />上に表示・非表示を設定できます。

## 優先度

優先度は、GUI右上のレンチアイコンをクリックして設定できます。同じアイテムに対する複数の[パターン](patterns.md)がある場合、
ネットワークがより高優先度のパターンの材料を持っていない限り、優先度の高いプロバイダー内のパターンが、優先度の低いプロバイダー内の
パターンより優先して使用されます。

## よくある誤解

なぜかは分かりませんが、これをやってしまう人がよくいるので、助けになればと思ってここに書いておきます。
(おそらく<ItemLink id="export_bus" />だけがネットワークからアイテムを排出する唯一の手段だと勘違いし、パターンプロバイダーも
アイテムを排出できることを知らないのでしょう)

これはあなたが意図した動作をしません。[ケーブル](cables.md)のページで述べた通り、ケーブルはアイテムパイプではなく、
内部インベントリを持たないため、プロバイダーはケーブルへ押し出すことができません。

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/assemblies/provider_misconception_1.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 3" max="2 1 4">
        溶鉱炉ではありません
  </BoxAnnotation>

  <IsometricCamera yaw="95" pitch="5" />
</GameScene>

プロバイダーには押し出す先が無いため、機能しません。ここでプロバイダーがしているのは、単にケーブルのように振る舞い、
<ItemLink id="export_bus" />をネットワークに接続しているだけです。

また、プロバイダーが<ItemLink id="export_bus" />に何を排出すべきか伝えることもありません。エクスポートバスは、
自身のフィルターに設定したものをただ排出するだけです。

つまり、ここで実質的にやってしまっているのはこういうことです。

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/assemblies/provider_misconception_2.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 3" max="2 1 4">
        溶鉱炉ではありません
  </BoxAnnotation>

  <IsometricCamera yaw="95" pitch="5" />
</GameScene>

おそらく本当に作りたかったのはこちらでしょう。パターンプロバイダーが自身のパターンの内容を隣接する機械へ排出できる構成です。

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/assemblies/provider_misconception_3.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 3" max="2 1 4">
        溶鉱炉ではありません
  </BoxAnnotation>

  <IsometricCamera yaw="95" pitch="5" />
</GameScene>

## レシピ

<RecipeFor id="pattern_provider" />

<RecipeFor id="cable_pattern_provider" />
