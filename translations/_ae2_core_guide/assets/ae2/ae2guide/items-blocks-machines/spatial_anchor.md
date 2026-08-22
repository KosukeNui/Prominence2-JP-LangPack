---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 空間アンカー
  icon: spatial_anchor
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:spatial_anchor
---

# 空間アンカー

<BlockImage id="spatial_anchor" p:powered="true" scale="8"/>

AE2ネットワークは、その[デバイス](../ae2-mechanics/devices.md)が機能するためにチャンクロードされている必要があり、
一部だけがロードされている場合、正しく動作しないことがあります。空間アンカーはこの問題を解決します。ネットワークが
占有しているチャンクを強制ロードします。チャンク境界をまたいで伸びるケーブル1本だけでも、その新しいチャンクをロードするのに
十分です。

この「ロード」効果は[量子ブリッジ](quantum_bridge.md)を越えて伝播しますが、ディメンションをまたいでは伝播しないため、
ネザーへの量子ブリッジがある場合は、自分の拠点のネットワークとネザー側のネットワークの両方に空間アンカーが必要です。

デフォルトでは、ロードしたチャンクでランダムティックも有効化しますが、これはae2のコンフィグでオフにできます。

理由があれば、<ItemLink id="certus_quartz_wrench" />で向きを回転できます。

## 設定

*   空間アンカーは、エネルギーをAEまたはE/FEで表示するグローバル設定にアクセスできます。
*   ロードされているチャンクを示すワールド内ホログラムを表示できます。

## エネルギー

空間アンカーは以下の式に従って[エネルギー](../ae2-mechanics/energy.md)を消費します。

e = 80 + (x\*(x+1))/2

ここでxはロードされているチャンク数です

## レシピ

<RecipeFor id="spatial_anchor" />
