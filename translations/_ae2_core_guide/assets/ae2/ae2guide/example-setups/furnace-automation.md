---
navigation:
  parent: example-setups/example-setups-index.md
  title: かまどの自動化
  icon: minecraft:furnace
---

# かまどの自動化

これは<ItemLink id="pattern_provider" />を使用するため、[オートクラフト](../ae2-mechanics/autocrafting.md)構成に
組み込むことを想定しています。かまどを単体で自動化したいだけの場合は、ホッパーとチェストなどを使ってください。

<ItemLink id="minecraft:furnace" />の自動化は、[チャージャー](../example-setups/charger-automation.md)のようなより単純な機械の自動化より
少し複雑です。かまどは2つの異なる面から入力を受け付け、3つ目の面から取り出す必要があります。精錬するアイテムは上面から、
燃料は側面から押し込み、結果は底面から引き出さなければなりません。

これは、上面に<ItemLink id="pattern_provider" />、側面に燃料を常に押し込む<ItemLink id="export_bus" />、
底面に結果をネットワークにインポートする<ItemLink id="import_bus" />を使うことでも実現できます。しかしこの方法では
3つの[チャンネル](../ae2-mechanics/channels.md)を使用します。

以下は、チャンネル1つだけで実現する方法です。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/furnace_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) パターンプロバイダー: ケルタスクォーツのレンチを使った方向指定バリアントで、関連する処理パターンを持っています。

        ![Iron Pattern](../assets/diagrams/furnace_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (2) インターフェース: デフォルト設定のままです。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="1.3 2 1">
        (3) ストレージバス #1: 石炭にフィルターされています。
        <ItemImage id="minecraft:coal" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 2 0" max="1 2.3 1">
        (4) ストレージバス #2: 反転カードを使い、石炭を除外するようフィルターされています。
        <Row><ItemImage id="minecraft:coal" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* <ItemLink id="pattern_provider" />(1)はデフォルト設定のままで、関連する<ItemLink id="processing_pattern" />を持っています。
    <ItemLink id="certus_quartz_wrench" />を使うことで方向指定にしてあります。

  ![Iron Pattern](../assets/diagrams/furnace_pattern.png)

* <ItemLink id="interface" />(2)はデフォルト設定のままです。
* 1つ目の<ItemLink id="storage_bus" />(3)は石炭、または使用したい任意の燃料にフィルターされています。
* 2つ目の<ItemLink id="storage_bus" />(4)は、使用する燃料を除外するよう<ItemLink id="inverter_card" />でフィルターされています。

## 仕組み

1. <ItemLink id="pattern_provider" />が材料を<ItemLink id="interface" />に押し込みます。
   (実際には、最適化としてストレージバスをプロバイダーの面の延長として扱い、そこを通じて直接押し込みます。アイテムは実際にはインターフェースに入りません。)
2. インターフェースは何も保持しないよう設定されているため、材料を[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)に押し込もうとします。
3. 緑色のサブネット上の唯一のストレージは<ItemLink id="storage_bus" />です。石炭にフィルターされたバスは側面を通じて石炭をかまどの燃料スロットに配置します。
    石炭以外にフィルターされたバスは、上面を通じて精錬対象のアイテムを上部スロットに配置します。
4. かまどがかまど処理を行います。
5. ホッパーがかまどの底面から結果を引き出し、プロバイダーの返却スロットに配置してメインネットワークに戻します。
