---
navigation:
  parent: example-setups/example-setups-index.md
  title: プロセッサの自動化
  icon: inscriber
---

# プロセッサ生産の自動化

[プロセッサ](../items-blocks-machines/processors.md)を自動化する方法は数多くありますが、これはその一例です。

この全体構成は、フィルターできさえすれば、どんな種類のアイテム輸送パイプやコンジット、ダクト(MODによる呼び方は様々ですが)でも実現できます。

![The Process FLow Diagram](../assets/diagrams/processor_flow_diagram.png)

以下では、["パイプ"サブネット](pipe-subnet.md)を使い、AE2だけでこれを実現する方法を詳しく説明します。

これは<ItemLink id="pattern_provider" />を使用するため、[オートクラフト](../ae2-mechanics/autocrafting.md)構成に
組み込むことを想定しています。プロセッサを単体で自動化したいだけの場合は、パターンプロバイダーを別の樽に置き換え、
材料を上部の樽に直接入れてください。

たとえ<ItemLink id="inscriber" />が方向性を持つ場合でも、パイプサブネットは正しい面に対して挿入・引き出しを行うため、
この構成は以前のAE2バージョンとの後方互換性もあります。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/processor_automation.snbt" />

  <BoxAnnotation color="#dddddd" min="5 1 0" max="6 2 1" thickness=".05">
        (1) パターンプロバイダー: デフォルト設定のままで、関連する処理パターンを持っています。

        <Row>
            ![Logic Pattern](../assets/diagrams/logic_pattern_small.png)
            ![Calculation Pattern](../assets/diagrams/calculation_pattern_small.png)
            ![Engineering Pattern](../assets/diagrams/engineering_pattern_small.png)
        </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4.7 2 0" max="5 3 1" thickness=".05">
        (2) ストレージバス #1: デフォルト設定のままです。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="4.3 2 1" thickness=".05">
        (3) エクスポートバス #1: シリコンにフィルターされ、加速カードを2枚搭載しています。
        <Row><ItemImage id="silicon" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="4.3 3 1" thickness=".05">
        (4) エクスポートバス #2: 金インゴットにフィルターされ、加速カードを2枚搭載しています。
        <Row><ItemImage id="minecraft:gold_ingot" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="4.3 4 1" thickness=".05">
        (5) エクスポートバス #3: ケルタスクォーツの水晶にフィルターされ、加速カードを2枚搭載しています。
        <Row><ItemImage id="certus_quartz_crystal" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 6 0" max="4.3 5 1" thickness=".05">
        (6) エクスポートバス #4: ダイヤモンドにフィルターされ、加速カードを2枚搭載しています。
        <Row><ItemImage id="minecraft:diamond" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 0" max="2 2 1" thickness=".05">
        (7) エクスポートバス #5: レッドストーンダストにフィルターされ、加速カードを2枚搭載しています。
        <Row><ItemImage id="minecraft:redstone" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="3 2 1" thickness=".05">
        (8) 刻印機 #1: デフォルト設定のままです。シリコンの金型と加速カードを4枚搭載しています。
        <Row><ItemImage id="silicon_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 3 0" max="3 4 1" thickness=".05">
        (9) 刻印機 #2: デフォルト設定のままです。論理回路の金型と加速カードを4枚搭載しています。
        <Row><ItemImage id="logic_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="3 5 1" thickness=".05">
        (10) 刻印機 #3: デフォルト設定のままです。演算回路の金型と加速カードを4枚搭載しています。
        <Row><ItemImage id="calculation_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="3 6 1" thickness=".05">
        (11) 刻印機 #4: デフォルト設定のままです。情報処理回路の金型と加速カードを4枚搭載しています。
        <Row><ItemImage id="engineering_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 0" max="1 3 1" thickness=".05">
        (12) 刻印機 #5: デフォルト設定のままです。加速カードを4枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 2 0" max="3 1 1" thickness=".05">
        (13) インポートバス #1: デフォルト設定のままで、加速カードを2枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 4 0" max="3 3 1" thickness=".05">
        (14) インポートバス #2: デフォルト設定のままで、加速カードを2枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 5 0" max="3 4 1" thickness=".05">
        (15) インポートバス #3: デフォルト設定のままで、加速カードを2枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 6 0" max="3 5 1" thickness=".05">
        (16) インポートバス #4: デフォルト設定のままで、加速カードを2枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 3 0" max="1 3.3 1" thickness=".05">
        (17) ストレージバス #2: デフォルト設定のままです。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1.7 0" max="1 2 1" thickness=".05">
        (18) ストレージバス #3: デフォルト設定のままです。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 0" max="0.7 3 1" thickness=".05">
        (19) インポートバス #5: デフォルト設定のままで、加速カードを2枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="5 0.7 0" max="6 1 1" thickness=".05">
        (20) ストレージバス #4: デフォルト設定のままです。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.3 2.7 0.3" max="3.7 3 0.7" thickness=".05">
        クォーツファイバーが3台の刻印機すべてに電力を供給します。刻印機はケーブルのように振る舞い、エネルギーを伝送するためです。
  </BoxAnnotation>

<DiamondAnnotation pos="7 1.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="185" pitch="5" />
</GameScene>

## 設定

* <ItemLink id="pattern_provider" />(1)はデフォルト設定のままで、関連する<ItemLink id="processing_pattern" />を持っています。

  ![Logic Pattern](../assets/diagrams/logic_pattern.png)
  ![Calculation Pattern](../assets/diagrams/calculation_pattern.png)
  ![Engineering Pattern](../assets/diagrams/engineering_pattern.png)

* <ItemLink id="storage_bus" />群(2, 17, 18, 20)はデフォルト設定のままです。
* <ItemLink id="export_bus" />群(3-7)はそれぞれ関連する材料にフィルターされています。<ItemLink id="speed_card" />を2枚搭載しています。
    <Row>
      <ItemImage id="silicon" scale="2" />
      <ItemImage id="minecraft:gold_ingot" scale="2" />
      <ItemImage id="certus_quartz_crystal" scale="2" />
      <ItemImage id="minecraft:diamond" scale="2" />
      <ItemImage id="minecraft:redstone" scale="2" />
    </Row>
* <ItemLink id="import_bus" />群(13-16, 19)はデフォルト設定のままです。<ItemLink id="speed_card" />を2枚搭載しています。
* <ItemLink id="inscriber" />群はデフォルト設定のままで、関連する[金型](../items-blocks-machines/presses.md)と
   <ItemLink id="speed_card" />を4枚搭載しています。
   <Row>
     <ItemImage id="silicon_press" scale="2" />
     <ItemImage id="logic_processor_press" scale="2" />
     <ItemImage id="calculation_processor_press" scale="2" />
     <ItemImage id="engineering_processor_press" scale="2" />
   </Row>

## 仕組み

1. <ItemLink id="pattern_provider" />が材料を樽に押し込みます。
2. 1つ目の[パイプサブネット](pipe-subnet.md)(橙色)がシリコン、レッドストーンダスト、および各プロセッサに応じた材料
   (金インゴット、ケルタスクォーツの水晶、またはダイヤモンド)を樽から引き出し、対応する<ItemLink id="inscriber" />に入れます。
3. 最初の4台の<ItemLink id="inscriber" />が<ItemLink id="printed_silicon" />と、<ItemLink id="printed_logic_processor" />、
   <ItemLink id="printed_calculation_processor" />、または<ItemLink id="printed_engineering_processor" />を作ります。
4. 2つ目と3つ目の[パイプサブネット](pipe-subnet.md)(緑色)が、印刷された回路を最初の4台の<ItemLink id="inscriber" />から取り出し、
    5台目の最終組立用<ItemLink id="inscriber" />に入れます。
5. 5台目の<ItemLink id="inscriber" />が[プロセッサ](../items-blocks-machines/processors.md)を組み立てます。
6. 4つ目の[パイプサブネット](pipe-subnet.md)(紫色)がプロセッサをパターンプロバイダーに入れ、メインネットワークに戻します。
