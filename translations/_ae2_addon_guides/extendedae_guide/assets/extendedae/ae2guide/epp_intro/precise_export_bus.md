---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME精密搬出バス
    icon: extendedae:precise_export_bus
categories:
- extended devices
item_ids:
- extendedae:precise_export_bus
---

# ME精密搬出バス

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_precise_export_bus.snbt"></ImportStructure>
</GameScene>

ME精密搬出バスは、指定した数量ぴったりでアイテム/流体を搬出します。搬出先の容器が出力全量を受け入れられる場合のみ搬出を行います。

## 例

![GUI](../pic/pre_bus_gui1.png)

これは1回の操作でコブルストーンを3個搬出する設定です。ネットワーク内のコブルストーンの量が3個を下回ると搬出を停止します。

![GUI](../pic/pre_bus_gui2.png)

また、搬出先の容器が搬出量の全てを受け入れられない場合も搬出を停止します。このチェストはあと2個分のコブルストーンしか
受け入れられないため、搬出バスは停止します。
