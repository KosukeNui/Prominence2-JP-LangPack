---
navigation:
  parent: example-setups/example-setups-index.md
  title: レベルエミッターによる自動補充
  icon: level_emitter
---

# レベルエミッターによる自動補充

「必要に応じてクラフトしながら、あるアイテムを一定量ストックしておくにはどうすればいいか?」と思う人もいるでしょう。

1つの解決策は、<ItemLink id="export_bus" />、<ItemLink id="level_emitter" />、<ItemLink id="crafting_card" />を使い、
ネットワークの[オートクラフト](../ae2-mechanics/autocrafting.md)に新しいアイテムを自動的にリクエストすることです。
この構成は、1つのアイテムを大量に維持するためのものです。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/level_emitter_autostocking.snbt" />

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (1) エクスポートバス: 目的のアイテムにフィルターされています。レッドストーンカードとクラフトカードを持っています。
        レッドストーンモードは「信号有りで有効」、クラフト動作は「ストックされたアイテムを使用しない」に設定されています。
        <Row><ItemImage id="redstone_card" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0.7 1 0" max="1 2 1">
        (2) レベルエミッター: 目的のアイテムと数量が設定され、「レベルが制限以下の場合に放出」に設定されています。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (3) インターフェース: デフォルト設定のままです。
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* <ItemLink id="export_bus" />(1)は目的のアイテムにフィルターされています。<ItemLink id="redstone_card" />と<ItemLink id="crafting_card" />を持っています。
  「レッドストーンモード」は「信号有りで有効」に、「クラフト動作」は「ストックされたアイテムを使用しない」に設定されています。
* <ItemLink id="level_emitter" />(2)は目的のアイテムと数量が設定され、「レベルが制限以下の場合に放出」に設定されています。
* <ItemLink id="interface" />(3)はデフォルト設定のままです。

## 仕組み

1. [ネットワークストレージ](../ae2-mechanics/import-export-storage.md)内の目的のアイテムの量が<ItemLink id="level_emitter" />で
   指定した数量を下回ると、レッドストーン信号を放出します。
2. レッドストーン信号を受け取ると(そして<ItemLink id="crafting_card" />があり、ストックされたアイテムを使用しない設定であるため)、
   <ItemLink id="export_bus" />はネットワークの[オートクラフト](../ae2-mechanics/autocrafting.md)に目的のアイテムをもっとクラフトするよう
   リクエストし、その後エクスポートします。
3. アイテムが押し込まれると(内部インベントリに何も保持しない設定であるため)、<ItemLink id="interface" />はそのアイテムをネットワークストレージに押し込みます。
