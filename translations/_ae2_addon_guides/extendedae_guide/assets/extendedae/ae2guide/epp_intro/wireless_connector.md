---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: MEワイヤレスコネクタ
    icon: extendedae:wireless_connect
categories:
- extended devices
item_ids:
- extendedae:wireless_connect
- extendedae:wireless_tool
---

# MEワイヤレスコネクタ

<Row gap="20">
<BlockImage id="extendedae:wireless_connect" scale="6"></BlockImage>
<ItemImage id="extendedae:wireless_tool" scale="6"></ItemImage>
</Row>

MEワイヤレスコネクタは、<ItemLink id="ae2:quantum_link" />のように2つのネットワークをリンクできますが、距離に制限があり、
ディメンションをまたぐことはできません。

## ワイヤレスコネクタをリンクする

MEワイヤレスセットアップキットでリンクしたい2つのワイヤレスコネクタをクリックすると、それらをリンクできます。

スニーク+クリックで、MEワイヤレスセットアップキットの現在の設定をクリアできます。

MEワイヤレスコネクタは、リンクが確立されるとテクスチャが変化します。

未リンクのMEワイヤレスコネクタ

<GameScene zoom="5" background="transparent">
  <ImportStructure src="../structure/wireless_connector_off.snbt"></ImportStructure>
</GameScene>

リンク済みのMEワイヤレスコネクタ

<GameScene zoom="5" background="transparent">
  <ImportStructure src="../structure/wireless_connector_on.snbt"></ImportStructure>
</GameScene>

## 色

ワイヤレスコネクタはケーブルと同様に色を付けることができ、同じ色のケーブル/コネクタとのみ接続します。

コネクタに色を付けるには<ItemLink id="ae2:color_applicator" />が必要です。

このようにワイヤレスコネクタを設置できます:

<GameScene zoom="3" background="transparent" interactive={true}>
  <ImportStructure src="../structure/wireless_connector_setup.snbt"></ImportStructure>
</GameScene>


## 消費電力

MEワイヤレスコネクタは、距離が離れるほど消費エネルギーが増加します。コスト-距離曲線は線形ではないため、距離が離れすぎると
消費電力が非常に高くなることがあります。

<ItemLink id="ae2:energy_card" />を使うと電力を節約でき、カード1枚につきエネルギー消費を10%削減できます。

