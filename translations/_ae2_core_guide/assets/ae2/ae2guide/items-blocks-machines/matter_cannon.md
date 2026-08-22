---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: マターキャノン
  icon: matter_cannon
  position: 410
categories:
- tools
item_ids:
- ae2:matter_cannon
---

# マターキャノン

<ItemImage id="matter_cannon" scale="4" />

マターキャノンは、<ItemLink id="matter_ball" />や金属のナゲットなどの小さなアイテムを弾丸として発射できる携帯レールガンです。
ダメージは発射するアイテムによって異なり、金のナゲット(10ダメージ)のような「重い」アイテムは、マターボール(2ダメージ)のような
軽いアイテムよりも大きなダメージを与えます。1発につき基本1600 AEのエネルギーを消費します。

コンフィグオプション「matterCannonBlockDamage」がtrueの場合、キャノンは弾薬のダメージとブロックの硬度に応じてブロックを破壊します。

エネルギーは<ItemLink id="charger" />で充電できます。

マターキャノンは[ストレージセル](storage_cells.md)のように振る舞い、その弾薬マガジンは、キャノンを<ItemLink id="chest" />の
ストレージセルスロットに入れることで最も簡単に補充できます。

## アップグレード

マターキャノンは、<ItemLink id="cell_workbench" />を通じて挿入する以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="fuzzy_card" />: セルをダメージレベルで区分けしたり、アイテムNBTを無視したりできるようになります
*   <ItemLink id="inverter_card" />: フィルターをホワイトリストからブラックリストに切り替えます
*   <ItemLink id="speed_card" />: 1発あたりの消費エネルギーを増加させ、より強力な威力で発射できるようになります
*   <ItemLink id="void_card" />: セルが満杯のとき、挿入されたアイテムを破棄します。区分け設定には注意してください!
*   <ItemLink id="energy_card" />: バッテリー容量を増加させます

## レシピ

<RecipeFor id="matter_cannon" />
