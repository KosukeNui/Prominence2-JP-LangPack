---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: マターコンデンサー
  icon: condenser
  position: 310
categories:
- machines
item_ids:
- ae2:condenser
---

# マターコンデンサー

<BlockImage id="condenser" scale="8" />

マターコンデンサーは、ゴミ箱として、あるいは<ItemLink id="matter_ball" />や[シンギュラリティ](singularities.md)を作るために使用できます。ストレージセルが保管できるものであれば、アイテムでも液体でもその他何でも受け入れられます。

## 設定・レシピ

*   ゴミ箱モードでは、マターコンデンサーは入ってきたものをすべて消滅させます
*   マターボールモードでは、コンデンサーは投入したものから<ItemLink id="matter_ball" />を作ります。このモードでは、コンデンサーの上部スロットにストレージコンポーネントを入れる必要があります。マターボール1個には256個のアイテムまたはバケツが必要なので、<ItemLink id="cell_component_1k" />（8192ビットの容量を提供）で十分です。
*   マターシンギュラリティモードでは、コンデンサーは投入したものから[シンギュラリティ](singularities.md)を作ります。このモードでは、コンデンサーの上部スロットにストレージコンポーネントを入れる必要があります。シンギュラリティ1個には256,000個のアイテムまたはバケツが必要なので、<ItemLink id="cell_component_64k" />（524,288ビットの容量を提供）で十分です。

何らかの資源が生成される後者2つのモードでは、マターコンデンサーはエネルギーと出力アイテムのバッファの両方が完全に満たされると、詰まって以降の入力を受け付けなくなる*可能性がある*ことに注意してください。

## レシピ

<RecipeFor id="condenser" />
