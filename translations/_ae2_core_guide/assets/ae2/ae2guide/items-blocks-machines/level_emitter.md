---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: MEレベルエミッター
  icon: level_emitter
  position: 220
categories:
- devices
item_ids:
- ae2:level_emitter
- ae2:energy_level_emitter
---

# MEレベルエミッター

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/level_emitter.snbt" />
</GameScene>

MEレベルエミッターは、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)内にあるアイテムの数量に応じて
レッドストーン信号を出力します。

ネットワークに蓄えられている[エネルギー](../ae2-mechanics/energy.md)量に応じてレッドストーン信号を出力するバージョンもあります。

アイテムや液体を実際に所持していなくても、JEI/REIからスロットへドラッグ&ドロップしてフィルターを設定できます。

液体コンテナ(バケツや液体タンクなど)を持って右クリックすると、バケツやタンク自体ではなく、その液体をフィルターとして設定できます。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

他の[デバイス](../ae2-mechanics/devices.md)とは異なり、レベルエミッターは[チャンネル](../ae2-mechanics/channels.md)を*必要としません*。

## 設定

*   MEレベルエミッターは「以上」モードまたは「未満」モードに設定できます
*   <ItemLink id="crafting_card" />を挿入すると、「アイテムがクラフト中の間レッドストーンを出力」または
    「アイテムをクラフトするためにレッドストーンを出力」に設定できます

## アップグレード

MEレベルエミッターは以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="fuzzy_card" />: ダメージレベルによるフィルタリングや、アイテムNBTの無視ができるようになります
*   <ItemLink id="crafting_card" />: クラフト機能を有効化します

## クラフト機能

<ItemLink id="crafting_card" />を挿入すると、エミッターはクラフトモードに切り替わります。

これにより、2つのオプションが利用できるようになります。

1つ目の「アイテムがクラフト中の間レッドストーンを出力」は、<ItemLink id="pattern_provider" />を通じて[オートクラフト](../ae2-mechanics/autocrafting.md)が
特定のアイテムをクラフトしている間、エミッターがレッドストーン信号を出力するようにします。これは、実際に使われているときだけ
電力を大量に消費する自動化設備を作動させたい場合に便利です。

2つ目の「アイテムをクラフトするためにレッドストーンを出力」は、無限農場や、確実な出力ではなく確率的にしか出力が得られない
自動化設備のような、特定の用途で非常に有用です。
この設定は、エミッターのフィルタースロットに入っているアイテムに対して、[オートクラフト](../ae2-mechanics/autocrafting.md)が使用する仮想的な
[パターン](patterns.md)を作成します。
(正しく機能させるためには、同じアイテムの実際のパターンが<ItemLink id="pattern_provider" />内に**存在しないようにしてください**)

この「パターン」は材料を一切定義せず、材料を気にもしません。
これが示しているのは単に「このレベルエミッターからレッドストーンが出力されたら、MEシステムは近い将来か遠い将来のいつかに、
このアイテムを受け取る」ということだけです。これは通常、材料入力を必要としない無限農場を起動・停止させたり、
再帰的なレシピ(通常のオートクラフトでは理解できません)を扱うシステムを起動させるために使われます。たとえば、
石を複製する機械を持っている場合の「丸石1個 = 石2個」のような設定です。

## レシピ

<RecipeFor id="level_emitter" />

<RecipeFor id="energy_level_emitter" />
