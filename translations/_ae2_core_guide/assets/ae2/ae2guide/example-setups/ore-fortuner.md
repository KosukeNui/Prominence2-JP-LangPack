---
navigation:
  parent: example-setups/example-setups-index.md
  title: 自動鉱石フォーチュン装置
  icon: minecraft:raw_iron
---

# 鉱石フォーチュンの自動化

<ItemLink id="annihilation_plane" />には任意のピッケルエンチャント(幸運を含む)を付与できるため、
いくつかに幸運を付与し、<ItemLink id="formation_plane" />と<ItemLink id="annihilation_plane" />で
鉱石を高速で設置・破壊させるのが分かりやすい使い方です。

<ItemLink id="import_bus" />は「徐々に速度が上がる」仕様のため、この構成は最初は遅く動き、数秒後にフル速度に達する点に注意してください。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/ore_fortuner.snbt" />

  <BoxAnnotation color="#dddddd" min="2.7 0 2" max="3 1 3">
        (1) インポートバス: 加速カードがいくつか入っています。
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 2" max="2 1 2.3">
        (2) 形成プレーン群: デフォルト設定のままです。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 0.7" max="2 1 1">
        (3) 消滅プレーン群: GUIによる設定はできませんが、幸運のエンチャントが付与されています。
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 0 0" max="3 1 1">
        (4) ストレージバス: デフォルト設定のままです。
  </BoxAnnotation>

<DiamondAnnotation pos="3.5 0.5 2.5" color="#00ff00">
        入力
    </DiamondAnnotation>

<DiamondAnnotation pos="3.5 0.5 0.5" color="#00ff00">
        出力
    </DiamondAnnotation>

<DiamondAnnotation pos="4 0.5 1.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

*   <ItemLink id="import_bus" />(1)にはいくつかの<ItemLink id="speed_card" />が入っています。配列内の形成プレーンが多いほど、
    インポートバスが一度に引き出すアイテム数が増えるため、より多くのカードが必要になります。
*   <ItemLink id="formation_plane" />群(2)はデフォルト設定のままです。
*   <ItemLink id="annihilation_plane" />群(3)にはGUIがなく設定できませんが、幸運が付与されています。
*   <ItemLink id="storage_bus" />(4)はデフォルト設定のままです。

## 仕組み

1.  緑色のサブネット上の<ItemLink id="import_bus" />が、1つ目の樽からブロックを[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)にインポートします。
2.  緑色のサブネット上の唯一のストレージは<ItemLink id="formation_plane" />で、これがブロックを設置します。
3.  橙色のサブネット上の<ItemLink id="annihilation_plane" />がブロックを破壊し、幸運を適用します。
4.  橙色のサブネット上の<ItemLink id="storage_bus" />が、破壊結果を2つ目の樽に保管します。
