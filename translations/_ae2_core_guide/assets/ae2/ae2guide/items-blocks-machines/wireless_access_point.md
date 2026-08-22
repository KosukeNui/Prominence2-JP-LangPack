---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ME無線アクセスポイント
  icon: wireless_access_point
  position: 210
categories:
- devices
item_ids:
- ae2:wireless_booster
- ae2:wireless_access_point
---

# ME無線アクセスポイント

<BlockImage id="wireless_access_point" p:state="has_channel" scale="8" />

<ItemLink id="wireless_terminal" />による無線アクセスを可能にします。
範囲と消費電力は、設置されている<ItemLink id="wireless_booster" />の数によって決まります。

1つのネットワークには、無線アクセスポイントをいくつでも設置でき、それぞれに<ItemLink id="wireless_booster" />を
いくつでも設置できるため、設備を調整することで電力消費と範囲を最適化できます。

[チャンネル](../ae2-mechanics/channels.md)が必要です。

[無線ターミナル](wireless_terminals.md)を接続するためにも使われます。

# 無線ブースター

<ItemImage id="wireless_booster" scale="2" />

無線アクセスポイントの範囲を広げるために使います。

## レシピ

<RecipeFor id="wireless_access_point" />

<RecipeFor id="wireless_booster" />
