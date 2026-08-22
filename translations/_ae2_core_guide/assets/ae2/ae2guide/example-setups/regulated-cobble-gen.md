---
navigation:
  parent: example-setups/example-setups-index.md
  title: 自動調整式丸石発生装置
  icon: minecraft:cobblestone
---

# 自動調整式丸石発生装置

丸石発生装置の自動化は簡単で、<ItemLink id="annihilation_plane" />をバニラの標準的な手動丸石発生装置に向けて設置するだけです。
しかし、これを行うとやがてネットワークが丸石で埋め尽くされてしまうため、何らかの調整が必要です。

消滅プレーンは(<ItemLink id="import_bus" />のように振る舞うため)、間にストレージを挟まずにインポートからエクスポートへ
直接つなぐことができないので、<ItemLink id="redstone_card" />付きの<ItemLink id="export_bus" />を向けた
<ItemLink id="level_emitter" />を単純に置くわけにはいきません。もう少し回りくどい方法が必要です。

<ItemLink id="toggle_bus" />を使うと、レッドストーン信号でネットワークの一部を接続・切断できますが、
これを行うたびにネットワークが再起動してしまいます。簡単な回避策として、トグルバスを[サブネットワーク](../ae2-mechanics/subnetworks.md)上に
置くことで、そのサブネットのみが再起動するようにします。

自己完結した<ItemLink id="annihilation_plane" />と<ItemLink id="storage_bus" />の[サブネットワーク](../ae2-mechanics/subnetworks.md)が、
メインネットワーク上の<ItemLink id="interface" />に押し込む構成にできます。トグルバスは<ItemLink id="quartz_fiber" />からの
接続・切断を行い、プレーンへの電力を遮断します。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/regulated_cobble_gen.snbt" />

<BoxAnnotation color="#dddddd" min="3 2 2" max="7 2.3 3">
        (1) 消滅プレーン群: GUIによる設定はできませんが、消費電力を減らすため効率強化と耐久力を付与できます。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 2" max="2.3 3 3">
        (2) ストレージバス: デフォルト設定のままです。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 2.3 2" max="2.7 2.7 2.3">
        (3) トグルバス: トグルバスがメインネットワークではなく
        サブネットワーク側にあることが非常に重要です。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 2.3" max="2.7 3.3 2.7">
        (4) レベルエミッター: 丸石と目的の数量が設定され、「レベルが制限以下の場合に放出」に設定されています。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 3" max="2 3 2">
        (5) インターフェース: デフォルト設定のままです。
  </BoxAnnotation>

<DiamondAnnotation pos="0 2.5 1.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

<DiamondAnnotation pos="5 1.5 3.5" color="#00ff00">
        水没した階段が水の流れを止め、溶岩が黒曜石に変わるのを防ぎます。
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* <ItemLink id="annihilation_plane" />群(1)にはGUIがなく設定できませんが、消費電力を減らすため効率強化と耐久力を付与できます。
* <ItemLink id="storage_bus" />(2)はデフォルト設定のままです。
* <ItemLink id="toggle_bus" />(3)はクォーツファイバーのサブネットワーク側になければなりません。メインネットワーク側にあると、
  切り替えるたびにメインネットワークが再起動してしまいます。
* <ItemLink id="level_emitter" />(4)は目的のアイテムと数量が設定され、「レベルが制限以下の場合に放出」に設定されています。
* <ItemLink id="interface" />(5)はデフォルト設定のままです。

## 仕組み

1. 丸石発生装置が丸石を生成します。
2. <ItemLink id="annihilation_plane" />群が丸石を破壊します。
3. <ItemLink id="storage_bus" />が丸石を<ItemLink id="interface" />に保管し、メインネットワークに送ります。
4. メインネットワーク内の丸石の量が設定量を超えると、<ItemLink id="level_emitter" />が信号の送出を停止し、
   <ItemLink id="toggle_bus" />がオフになります。
5. これによりサブネットワークへの電力が遮断され、消滅プレーンの動作が停止します。
