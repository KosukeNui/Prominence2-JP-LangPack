---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: MEタグストレージバス
    icon: extendedae:tag_storage_bus
categories:
- extended devices
item_ids:
- extendedae:tag_storage_bus
---

# MEタグストレージバス

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_tag_storage_bus.snbt"></ImportStructure>
</GameScene>

MEタグストレージバスは、アイテムまたは流体のタグでフィルターでき、いくつかの基本的な論理演算子にも対応した<ItemLink id="ae2:storage_bus" />です。

以下に例を示します:

- 原鉱石のみを受け入れる

c:raw_materials

- 全てのインゴットと宝石を受け入れる

c:ingots/* | c:gems/*

