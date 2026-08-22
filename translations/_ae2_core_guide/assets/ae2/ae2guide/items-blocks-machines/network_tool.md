---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ネットワークツール
  icon: network_tool
  position: 410
categories:
- tools
item_ids:
- ae2:network_tool
---

# ネットワークツール

<ItemImage id="network_tool" scale="4" />

ネットワークツールは、ネットワークの診断情報を表示でき、[アップグレードカード](upgrade_cards.md)を収納できるように改造された
[レンチ](wrench.md)です。ものを素早く分解したり、ケーブルから[サブパーツ](../ae2-mechanics/cable-subparts.md)を引き抜いたりする
レンチの機能は保持していますが、ものを回転させることはできません。

[アップグレードカード](upgrade_cards.md)を収納するスロットが9個あり、このツールがインベントリのどこかにあれば、
任意のAE2デバイスのUIでそれらを利用できます。

ネットワークの任意の部分を右クリックすると、<ItemLink id="controller" />を右クリックしたときと同様の診断情報ウィンドウが表示されます。
このウィンドウには以下が表示されます。

*   ネットワーク上で使用中のチャンネル数
*   エネルギーをAEまたはE/FEで表示するグローバル設定の切り替え
*   ネットワークに蓄えられている[エネルギー](../ae2-mechanics/energy.md)量と、ネットワークの最大エネルギー容量
*   ネットワークに流入し使用されているエネルギー量
*   ネットワーク上の全ての[デバイス](../ae2-mechanics/devices.md)とコンポーネントの一覧

このウィンドウは、[サブネットワーク](../ae2-mechanics/subnetworks.md)を使って作業しているとき、2つの異なるケーブルや
デバイスが同じネットワークの一部かどうかを判断するのにも役立ちます。

## 外装の非表示化

ネットワークツールをどちらかの手に持っていると、<a href="facades.md">外装</a>は非表示になります。

外装で隠されたブロックには、外装を先に外さなくても操作できます。

## レシピ

<RecipeFor id="network_tool" />
