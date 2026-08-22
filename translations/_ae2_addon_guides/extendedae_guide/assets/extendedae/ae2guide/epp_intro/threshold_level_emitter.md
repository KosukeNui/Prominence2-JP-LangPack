---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: MEしきい値レベルエミッタ
    icon: extendedae:threshold_level_emitter
categories:
- extended devices
item_ids:
- extendedae:threshold_level_emitter
---

# MEしきい値レベルエミッタ

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_threshold_level_emitter.snbt"></ImportStructure>
</GameScene>

これはリセット・セットラッチのように動作します。ネットワーク内のアイテムの数量が下限しきい値を下回るとレッドストーン信号を
オフにし、上限しきい値を上回るとオンにします。

例えば、下限しきい値を100、上限しきい値を150に設定した場合を考えます。

最初はネットワークが空のため、エミッタは動作しません。

アイテムの数量が増加して150を超えると、エミッタはレッドストーン信号を送信します。

数量が減少して150を下回っても、エミッタは信号を送信し続けます。

最終的に数量が100を下回ると、エミッタはオフになります。
