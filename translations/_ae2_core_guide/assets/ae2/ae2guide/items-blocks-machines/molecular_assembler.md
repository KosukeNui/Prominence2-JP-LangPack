---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 分子組立機
  icon: molecular_assembler
  position: 310
categories:
- machines
item_ids:
- ae2:molecular_assembler
---

# 分子組立機

<BlockImage id="molecular_assembler" scale="8" />

分子組立機は、投入されたアイテムを受け取り、隣接する<ItemLink id="pattern_provider" />で指定された操作、あるいは挿入された
<ItemLink id="crafting_pattern" />、<ItemLink id="smithing_table_pattern" />、<ItemLink id="stonecutting_pattern" />で指定された
操作を実行し、結果を隣接するインベントリへ送り出します。

この組立機には「オークの原木1個 = オークの板材4個」のレシピを指定するクラフトパターンが設定されています。オークの原木が
上部のホッパーに投入されると、組立機はクラフトを行い、下部のホッパーへオークの板材を排出します。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/standalone_assembler.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 分子組立機の主な用途

しかし、分子組立機の主な用途は<ItemLink id="pattern_provider" />に隣接させることです。この場合パターンプロバイダーは特別な
挙動をし、材料と共に該当パターンの情報を隣接する組立機へ送信します。組立機はクラフト結果を自動で隣接インベントリへ排出する
(つまりパターンプロバイダーの返却スロットへ排出する)ため、パターンプロバイダーの上に組立機を置くだけで、クラフトパターンの
自動化に必要な作業は完了します。

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## アップグレード

分子組立機は以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="speed_card" />

## レシピ

<RecipeFor id="molecular_assembler" />

## 注意

Optifineは「隣接インベントリへ排出する」機能を破壊するため、組立機を使うほとんどのクラフト設備が動作しなくなります。
