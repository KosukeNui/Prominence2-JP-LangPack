---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: チャージャー
  icon: charger
  position: 310
categories:
- machines
item_ids:
- ae2:charger
---

# チャージャー

<BlockImage id="charger" scale="8" />

チャージャーは、対応するツールや<ItemLink id="certus_quartz_crystal" />を充電する手段を提供します。

電力は上面または底面から供給でき、AE2の[ケーブル](cables.md)、または他のmodの電力ケーブルのどちらも使用できます。AE2の電力（AE）とForge Energy（FE）のどちらも受け入れ可能です。アイテムはどの面からでも挿入・取り出しができます。取り出せるのは結果物のみなので、ケルタス水晶がチャージ済みケルタスと間違って取り出されるのを防ぐためのフィルターは不要です。自動化を容易にするため、<ItemLink id="certus_quartz_wrench" />で回転させることができます。

<ItemLink id="certus_quartz_crystal" />から<ItemLink id="charged_certus_quartz_crystal" />を、<ItemLink id="minecraft:compass" />から<ItemLink id="meteorite_compass" />を作るのに使用できます。

手動で電力を供給するには、上面または底面に<ItemLink id="crank" />を設置し、アイテムがチャージされるまで右クリックし続けます。

また、AE2の村人の作業台としても機能します。

## 簡易自動化

一例として、回転できる性質を活かして、次のようにチャージャーを半自動化できます。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/charger_hopper.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## レシピ

<RecipeFor id="charger" />
