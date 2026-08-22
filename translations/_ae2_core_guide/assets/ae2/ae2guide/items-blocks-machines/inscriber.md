---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 刻印機
  icon: inscriber
  position: 310
categories:
- machines
item_ids:
- ae2:inscriber
---

# 刻印機

<BlockImage id="inscriber" scale="8" />

刻印機は、[金型](presses.md)を使って回路や[プロセッサ](processors.md)を刻印したり、様々なアイテムを砕いてダストにしたりするのに使用します。AE2の電力（AE）とFabric/Forge Energy（E/FE）のどちらも受け入れ可能です。サイド別に設定でき、異なる面からアイテムを挿入すると、そのインベントリ内の異なるスロットに入るようにできます。これを実現するため、<ItemLink id="certus_quartz_wrench" />で回転させることができます。また、クラフト結果を隣接するインベントリに押し出すよう設定することもできます。

入力バッファのサイズは調整可能です。たとえば、1つのインベントリから刻印機の大きな配列へ供給したい場合、素材が刻印機の間でより最適に分配されるように（最初の刻印機だけが64まで満たされ、残りが空のままになるのを防ぐために）小さいバッファが望ましいでしょう。

4種類の回路用金型は、[プロセッサ](processors.md)のクラフトに使用します。

<Row>
  <ItemImage id="silicon_press" scale="4" />

  <ItemImage id="logic_processor_press" scale="4" />

  <ItemImage id="calculation_processor_press" scale="4" />

  <ItemImage id="engineering_processor_press" scale="4" />
</Row>

一方、名称の金型は金床のようにブロックへ名前を付けるのに使え、<ItemLink id="pattern_access_terminal" />でものにラベルを付けるのに便利です。

<ItemImage id="name_press" scale="4" />

## 設定

* 刻印機は、（以下で説明するように）サイド別に設定するか、内部フィルタでどこに何が入るかを決めて、どの面からもどのスロットにも入力できるようにするか、どちらかを選べます。サイド別でないモードでは、上面・底面のスロットからアイテムを取り出すことはできません。
* 刻印機は、隣接するインベントリへアイテムを押し出すように設定できます。
* 入力バッファのサイズは調整可能で、大きい方の設定は手動で供給する単独の刻印機向け、小さい方の設定は大規模な並列構成をより実用的にするためのものです。

## GUIとサイド別設定

サイド別モードの場合、刻印機はどの面から挿入・取り出しされたかによって、何がどこに入るかをフィルタリングします。

![Inscriber GUI](../assets/diagrams/inscriber_gui.png) ![Inscriber Sides](../assets/diagrams/inscriber_sides.png)

A. **上部入力** 刻印機の上面からアクセス（このスロットへはアイテムの挿入・取り出しの両方が可能）

B. **中央入力** 刻印機の左・右・前・後の面から挿入（このスロットへはアイテムの挿入のみ可能で、取り出しは不可）

C. **下部入力** 刻印機の底面からアクセス（このスロットへはアイテムの挿入・取り出しの両方が可能）

D. **出力** 刻印機の左・右・前・後の面から取り出し（このスロットからはアイテムの取り出しのみ可能で、挿入は不可）

## 簡易自動化

一例として、サイド別設定と回転できる性質を活かして、次のように刻印機を半自動化できます。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/inscriber_hopper_automation.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

あるいは、サイド別でないモードにして、単純に刻印機へパイプを繋いで入出力することもできます。

## アップグレード

刻印機は、以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="speed_card" />

## レシピ

<RecipeFor id="inscriber" />
