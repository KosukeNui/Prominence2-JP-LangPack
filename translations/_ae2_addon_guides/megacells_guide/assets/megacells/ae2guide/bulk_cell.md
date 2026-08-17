---
navigation:
  title: バルクアイテムセル
  icon: bulk_item_cell
  parent: index.md
  position: 040
categories:
  - megacells
item_ids:
  - bulk_item_cell
  - bulk_cell_component
  - compression_card
  - decompression_module
---

# MEGA Cells：バルクアイテムセル

ここから、MEGA独自設計の*特殊*ストレージセルの最初の1つを紹介します。ここからが本番です。

## バルクアイテムセル

<Row>
  <ItemImage id="bulk_cell_component" scale="3" />
  <ItemImage id="bulk_item_cell" scale="3" />
</Row>

**MEGAバルクアイテムセル**は、多くの点で
[通常のストレージセル](ae2:items-blocks-machines/storage_cells.md)とは正反対の存在です。

通常のセルは最大63種類の異なるアイテムを格納できますが、バルクセルは1種類のアイテムしか保存できません。  
一見すると無意味に思えますが、バルクセルには決定的な利点があります。  
通常セルでは各アイテム種ごとに保存量に上限がありますが、バルクセルはその1種類のアイテムを***無限***に保存できます。  
ここで言う無限とは、実用上の意味での無限です。  
（興味があれば、少し下の「技術的な余談」を参照してください）

また、バルクセルはAE2やMEGAが提供する既存のセルハウジングではクラフトできません。  
専用のネザライト製ハウジングと専用コンポーネントを用いて、常に一から作成されます。  
この仕様により、バルクセルを分解してコンポーネントやハウジングに戻すこともできません
（もっとも、その必要はほとんどありません）。

<Row>
  <RecipeFor id="bulk_cell_component" />
  <RecipeFor id="bulk_item_cell" />
</Row>

作成直後のバルクセルはまだ使用できません。  
最初に*パーティション（フィルター設定）*を行い、保存するアイテムを指定する必要があります。  
これは<ItemLink id="ae2:cell_workbench" />、または便利な<ItemLink id="portable_cell_workbench" />を使って行います。

一度設定されると、バルクセルはそのアイテムを自動的に受け入れ始め、  
以後はそのアイテムが送られる最優先、かつほぼ唯一の保存先になります。

![Empty Bulk Cell](assets/diagrams/bulk_cell_empty.png)
![Partitioned Bulk Cell](assets/diagrams/bulk_cell_partitioned.png)
![Bulk Cell with contents](assets/diagrams/bulk_cell_with_contents.png)

セルが対象アイテムの保存を開始した後は、  
フィルターがすでに保存されているアイテムと一致している限り、通常のセルと同様に挿入・取り出しが可能です。

ただし、フィルターが誤って削除または別のものに置き換えられた場合、  
セルはエラー状態となり、新しいアイテムを受け付けなくなります。  
それでも既存の内容物は緊急時・復旧用として取り出すことができます。

元のフィルターを戻すか、セルを空にして新しいフィルターを設定すれば、  
再び通常どおり動作します。

![Mismatched Bulk Cell filter (empty)](assets/diagrams/bulk_cell_mismatch_1.png)
![Mismatched Bulk Cell filter (other item)](assets/diagrams/bulk_cell_mismatch_2.png)

### 容量に関する技術的な余談

MinecraftのMODにおける「無限容量」は、多くの場合、
Javaの数値型の最大値を指します（int、long、double など）。

しかし、バルクセルはこれらの制限を前提とせず、  
ユーザーが想定しうる任意の大きさの数量を扱えるよう設計されています。

MEネットワーク上で表示・処理できる最大値は約9.2クインティリオンですが、  
バルクセル内部ではその制限を超えた量も保持できます。

![Bulk cell item count of (Long.MAX_VALUE - 1)](assets/diagrams/bulk_cell_max_count_1.png)
![Bulk cell item count as displayed past Long.MAX_VALUE](assets/diagrams/bulk_cell_max_count_2.png)

## バルク圧縮

<Row>
  <ItemImage id="compression_card" scale="3" />
</Row>

バルクセルは単一アイテムを無制限に保存できますが、  
金属インゴットなどのリソースは、ブロックやナゲットなど複数形態を持ちます。

これを解決するのが、**圧縮カード**による***バルク圧縮***機能です。

<RecipeFor id="compression_card" />

圧縮が有効な場合、バルクセルは関連する派生形態を認識し、  
自動的に上位形態へと圧縮しながら保存します。

この処理はクラフトレシピに基づいて行われ、  
例えばナゲット9個がインゴット1個になる場合、  
挿入されたナゲットは自動的にインゴットへ変換されます。

この仕組みは、ブロックや他MODによる高度圧縮ブロックにも対応します。

![Bulk cell with compression enabled](assets/diagrams/bulk_cell_compressed_1.png)
![Compression-enabled bulk cell contents](assets/diagrams/bulk_cell_compressed_2.png)
![Compression-enabled bulk cell contents (+ AllTheCompressed)](assets/diagrams/bulk_cell_compressed_3.png)

内部的には、最小単位（ナゲット、粉、破片など）を基準に数量が管理されます。  
<ItemLink id="ae2:import_bus" />や<ItemLink id="ae2:export_bus" />、  
またはターミナルからのShiftクリックによる取り出しにも対応します。

## 展開モジュール

<GameScene zoom="8" background="transparent">
  <ImportStructure src="assets/assemblies/decompression_module.snbt" />
  <IsometricCamera yaw="195" pitch="10" />
</GameScene>

自動クラフトでは問題が発生する場合があります。  
圧縮により、システム上は素材数が少なく見えるためです。

これを解決するのが**MEGA展開モジュール**です。

<RecipeFor id="decompression_module" />

ネットワーク上に設置すると、圧縮対応バルクセルを検出し、  
内部的に「疑似パターン」を自動生成します。

これにより、追加のパターンプロバイダーや分子組立機を必要とせず、  
自動クラフトが正常に動作します。

注意：このモジュールは同一ネットワーク内でのみ機能し、  
サブネットワーク間では動作しません。
