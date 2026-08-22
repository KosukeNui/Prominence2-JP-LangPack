---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: アップグレードカード
  icon: speed_card
  position: 410
categories:
- tools
item_ids:
- ae2:basic_card
- ae2:advanced_card
- ae2:redstone_card
- ae2:capacity_card
- ae2:void_card
- ae2:fuzzy_card
- ae2:speed_card
- ae2:inverter_card
- ae2:crafting_card
- ae2:equal_distribution_card
- ae2:energy_card
---

# アップグレードカード

<Row>
  <ItemImage id="redstone_card" scale="2" />

  <ItemImage id="capacity_card" scale="2" />

  <ItemImage id="void_card" scale="2" />

  <ItemImage id="fuzzy_card" scale="2" />

  <ItemImage id="speed_card" scale="2" />

  <ItemImage id="inverter_card" scale="2" />

  <ItemImage id="crafting_card" scale="2" />

  <ItemImage id="equal_distribution_card" scale="2" />

  <ItemImage id="energy_card" scale="2" />
</Row>

アップグレードカードは、AE2の[デバイス](../ae2-mechanics/devices.md)や機械の動作を変化させ、速度を上げたり、フィルター容量を
改善したり、レッドストーン制御を有効にしたりします。

## カードのベース

<Row>
  <ItemImage id="basic_card" scale="2" />

  <ItemImage id="advanced_card" scale="2" />
</Row>

カードは基本カードベースまたは上級カードベースを使ってクラフトされます。

<Row>
  <RecipeFor id="basic_card" />

  <RecipeFor id="advanced_card" />
</Row>

## レッドストーンカード

<ItemImage id="redstone_card" scale="2" />

レッドストーンカードはレッドストーン制御を追加し、デバイスのGUIにさまざまなレッドストーン条件を切り替えるトグルボタンを
追加します。

<RecipeFor id="redstone_card" />

## 容量カード

<ItemImage id="capacity_card" scale="2" />

容量カードは、インポートバス・エクスポートバス・ストレージバス・形成プレーンのフィルタースロットの数を増加させます。

<RecipeFor id="capacity_card" />

## オーバーフロー破棄カード

<ItemImage id="void_card" scale="2" />

オーバーフロー破棄カードは<ItemLink id="cell_workbench" />で[ストレージセル](storage_cells.md)に適用でき、セルが満杯の場合に
流入するアイテムを削除します。(セルを[区分け](cell_workbench.md)しておくのを忘れないでください!)均等分配カードと組み合わせると、
たとえ他のアイテムの区画が空いていても、その特定のアイテムのセル内区画が満杯であればアイテムが破棄されます。

<RecipeFor id="void_card" />

## ファジーカード

<ItemImage id="fuzzy_card" scale="2" />

ファジーカードは、フィルターを持つデバイスや道具がダメージレベルでフィルタリングしたり、アイテムNBTを無視したりできるように
します。これにより、ダメージレベルに関係なく全ての鉄の斧をエクスポートしたり、逆に完全修理された剣を除いて損傷したダイヤモンドの
剣だけをエクスポートしたりできます。

以下は、ファジーダメージ比較がどのように機能するかの例です。左側がバスの設定、上部が比較対象のアイテムです。

| 25%                    | 10%損傷のピッケル | 30%損傷のピッケル | 80%損傷のピッケル | 完全修復済みピッケル |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| ほぼ壊れたピッケル  | ✅                   | \*\*\*\*            | \*\*\*\*            | \*\*\*\*            |
| 完全修復済みピッケル | \*\*\*\*            | ✅                   | ✅                   | ✅                   |

| 50%                    | 10%損傷のピッケル | 30%損傷のピッケル | 80%損傷のピッケル | 完全修復済みピッケル |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| ほぼ壊れたピッケル  | ✅                   | ✅                   | \*\*\*\*            | \*\*\*\*            |
| 完全修復済みピッケル | \*\*\*\*            | \*\*\*\*            | ✅                   | ✅                   |

| 75%                    | 10%損傷のピッケル | 30%損傷のピッケル | 80%損傷のピッケル | 完全修復済みピッケル |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| ほぼ壊れたピッケル  | ✅                   | ✅                   | \*\*\*\*            | \*\*\*\*            |
| 完全修復済みピッケル | \*\*\*\*            |                     | ✅                   | ✅                   |

| 99%                    | 10%損傷のピッケル | 30%損傷のピッケル | 80%損傷のピッケル | 完全修復済みピッケル |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| ほぼ壊れたピッケル  | ✅                   | ✅                   | ✅                   | \*\*\*\*            |
| 完全修復済みピッケル | \*\*\*\*            | \*\*\*\*            | \*\*\*\*            | ✅                   |

| 無視                 | 10%損傷のピッケル | 30%損傷のピッケル | 80%損傷のピッケル | 完全修復済みピッケル |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| ほぼ壊れたピッケル  | ✅                   | ✅                   | ✅                   | **✅**               |
| 完全修復済みピッケル | **✅**               | **✅**               | **✅**               | ✅                   |

<RecipeFor id="fuzzy_card" />

## 加速カード

<ItemImage id="speed_card" scale="2" />

加速カードは物事を高速化し、インポートバスとエクスポートバスが1回の操作で移動するアイテム数を増やし、刻印機や組立機の
動作を速くします。

<RecipeFor id="speed_card" />

## 反転カード

<ItemImage id="inverter_card" scale="2" />

反転カードは、デバイスや道具のフィルターをホワイトリストからブラックリストに切り替えます。

<RecipeFor id="inverter_card" />

## クラフトカード

<ItemImage id="crafting_card" scale="2" />

クラフトカードは、デバイスが必要とするアイテムを得るために、[オートクラフト](../ae2-mechanics/autocrafting.md)システムへ
クラフトリクエストを送信できるようにします。

<RecipeFor id="crafting_card" />

## 等分配カード

<ItemImage id="equal_distribution_card" scale="2" />

等分配カードは<ItemLink id="cell_workbench" />で[ストレージセル](storage_cells.md)に適用でき、カードが[区分け](cell_workbench.md)
されている内容に基づいて、セルを均等なサイズの区画に分割します。これにより、1つのアイテムタイプがセル全体を埋め尽くすことを
防ぎます。

<RecipeFor id="equal_distribution_card" />

## エネルギーカード

<ItemImage id="energy_card" scale="2" />

エネルギーカードは、ポータブルターミナルなどの特定の道具にエネルギー貯蔵量を追加し、<ItemLink id="vibration_chamber" />の
効率を向上させます。

<RecipeFor id="energy_card" />
