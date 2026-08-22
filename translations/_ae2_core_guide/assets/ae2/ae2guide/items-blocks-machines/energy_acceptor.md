---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: エネルギーアクセプター
  icon: energy_acceptor
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:energy_acceptor
---

# エネルギーアクセプター

<Row gap="20">
<BlockImage id="energy_acceptor" scale="8" /> 

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_energy_acceptor.snbt" />
</GameScene>
</Row>

エネルギーアクセプターは、他のテックMODから供給される一般的な形式のエネルギーを、AE2内部の[エネルギー](../ae2-mechanics/energy.md)形式であるAEに変換します。<ItemLink id="controller" />も同様の変換ができますが、コントローラーの面は貴重なので、代わりにエネルギーアクセプターを使う方が良いことがよくあります。

Forge EnergyおよびTechreborn Energyの変換比率は次のとおりです。

*   2 FE = 1 AE（Forge）
*   1 E  = 2 AE（Fabric）

変換速度は、ネットワークがどれだけAEを蓄えられるかに完全に依存します。理由については[このページ](../ae2-mechanics/energy.md)で解説しています。

## バリエーション

エネルギーアクセプターには通常タイプとフラット/[サブパーツ](../ae2-mechanics/cable-subparts.md)タイプの2種類があります。これにより、より省スペースな構成にできます。

エネルギーアクセプターは、クラフトグリッドで通常タイプとフラットタイプを切り替えられます。

## レシピ

<RecipeFor id="energy_acceptor" />

<RecipeFor id="cable_energy_acceptor" />
