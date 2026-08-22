---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: MEしきい値搬出バス
    icon: extendedae:threshold_export_bus
categories:
- extended devices
item_ids:
- extendedae:threshold_export_bus
---

# MEしきい値搬出バス

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_threshold_export_bus.snbt"></ImportStructure>
</GameScene>

MEしきい値搬出バスは、MEネットワーク内に保管されているアイテムの数量がしきい値を上回った/下回った時に動作します。

## 例

![GUI](../pic/thr_bus_gui1.png)

銅のしきい値が128に設定されているため、ネットワーク内の銅の保管量が128を超えると搬出します。

![GUI](../pic/thr_bus_gui2.png)

しきい値は上記と同じですが、モードがBELOW（下回った時）に設定されています。保管されている銅の量が128を下回ると搬出します。