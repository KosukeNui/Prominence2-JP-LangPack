---
navigation:
  parent: example-setups/example-setups-index.md
  title: セルの空/充填装置
  icon: io_port
---

# セルの空/充填装置

「セルの中身をチェストやドロワー、バックパックに素早く空にする、あるいは逆に、それらからセルに充填するにはどうすればいいか?」
と思う人もいるでしょう。

答えは<ItemLink id="io_port" />と、アイテムの出し入れ先を制限するためのサブネットの利用です。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/cell_dumper_filler.snbt" />

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 1">
        (1) 入出力ポート: GUI中央の矢印ボタンで「ネットワークへのデータ転送」または
        「ストレージセルへのデータ転送」のどちらかに設定できます。加速カードを3枚搭載しています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0.7 0" max="1 1 1">
        (2) ストレージバス: デフォルト設定のままです。
  </BoxAnnotation>

<BoxAnnotation color="#33dd33" min="0 1 0" max="1 2 1">
        ここに、空にしたいもの・充填したいものを何でも設置してください。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0.35 0.35" max="2.3 0.65 0.65">
        クォーツファイバー: エネルギー源が別のネットワークである場合のみ必要です。
  </BoxAnnotation>

<DiamondAnnotation pos="3 0.5 0.5" color="#00ff00">
        別のネットワークやエネルギーアクセプターなど、何らかのエネルギー源へ。
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* <ItemLink id="io_port" />(1)はGUI中央の矢印ボタンで「ネットワークへのデータ転送」または
  「ストレージセルへのデータ転送」のどちらかに設定できます。最大速度のために加速カードを3枚搭載しています。
* <ItemLink id="storage_bus" />(2)はデフォルト設定のままです。

## 仕組み

### 「ネットワークへのデータ転送」モードの場合

1. <ItemLink id="io_port" />は、挿入された[ストレージセル](../items-blocks-machines/storage_cells.md)の中身を
   [ネットワークストレージ](../ae2-mechanics/import-export-storage.md)に排出しようとします。
2. サブネット上の唯一のストレージは<ItemLink id="storage_bus" />で、アイテムや液体などを、目の前に設置したもの
   (チェストやドロワーなど)に保管します。
* <ItemLink id="energy_cell" />は、1ゲームティックあたりに大量のアイテムを転送することによる[エネルギー](../ae2-mechanics/energy.md)消費で
   ネットワークがエネルギー切れにならないよう、十分なバッファを提供します。

### 「ストレージセルへのデータ転送」モードの場合

1. <ItemLink id="io_port" />は、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)の中身を
   挿入された[ストレージセル](../items-blocks-machines/storage_cells.md)に排出しようとします。
2. サブネット上の唯一のストレージは<ItemLink id="storage_bus" />で、目の前に設置したもの(チェストやドロワーなど)から
   アイテムや液体などを引き出します。
* <ItemLink id="energy_cell" />は、1ゲームティックあたりに大量のアイテムを転送することによる[エネルギー](../ae2-mechanics/energy.md)消費で
  ネットワークがエネルギー切れにならないよう、十分なバッファを提供します。
