---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEトグルバス
  icon: toggle_bus
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:toggle_bus
- ae2:inverted_toggle_bus
---

# MEトグルバス

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/assemblies/toggle_bus.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="fluix_glass_cable" />や他のケーブルと同様に機能するバスですが、レッドストーンによってその接続状態を
切り替えられます。これにより、[MEネットワーク](../ae2-mechanics/me-network-connections.md)の一部を切り離すことができます。

レッドストーン信号が供給されると、このパーツは接続を有効化しますが、<ItemLink id="inverted_toggle_bus" />は逆の動作をし、
代わりに接続を無効化します。

なお、これらを切り替えると、ネットワークが再起動して接続されたデバイスを再計算することがあります。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

## レシピ

<RecipeFor id="toggle_bus" />

<RecipeFor id="inverted_toggle_bus" />
