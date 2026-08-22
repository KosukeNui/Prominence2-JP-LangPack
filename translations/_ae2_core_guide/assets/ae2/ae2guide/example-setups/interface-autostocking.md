---
navigation:
  parent: example-setups/example-setups-index.md
  title: インターフェースによる自動補充
  icon: interface
---

# インターフェースによる自動補充

「必要に応じてクラフトしながら、様々なアイテムを一定量ストックしておくにはどうすればいいか?」と思う人もいるでしょう。

1つの解決策は、<ItemLink id="interface" />と<ItemLink id="crafting_card" />を使い、ネットワークの
[オートクラフト](../ae2-mechanics/autocrafting.md)に新しいアイテムを自動的にリクエストすることです。この構成は、
多種多様なアイテムを少量ずつ維持するのに適しています。

このデモ構成は幅を取りすぎないよう省略されていますが、実際には<ItemLink id="interface" />を4つと
<ItemLink id="storage_bus" />を4つ使い、通常の[ケーブル](../items-blocks-machines/cables.md)が持つ8つの
[チャンネル](../ae2-mechanics/channels.md)をすべて使うのが最適でしょう。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_autostocking.snbt" />

<BoxAnnotation color="#dddddd" min="0 0 0" max="2 1 1">
        (1) インターフェース: 目的のアイテムを自身に保持するよう設定されています。クラフトカードを持っています。
        <ItemImage id="crafting_card" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 0" max="2 1.3 1">
        (2) ストレージバス: 「入力/出力モード」が「抽出のみ」に設定されています。
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* <ItemLink id="interface" />(1)は、目的のアイテムを上部スロットにクリックまたはJEIからドラッグして入れ、
   スロット上部のレンチアイコンをクリックして数量を設定することで、目的のアイテムを自身に保持するよう設定されています。<ItemLink id="crafting_card" />を持っています。
* <ItemLink id="storage_bus" />(2)は「入力/出力モード」が「抽出のみ」に設定されています。

## 仕組み

1. <ItemLink id="interface" />が設定されたアイテムを[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)から
   十分に取得できない場合、(<ItemLink id="crafting_card" />を持っていれば)ネットワークの[オートクラフト](../ae2-mechanics/autocrafting.md)に
   そのアイテムをもっとクラフトするようリクエストします。
2. <ItemLink id="storage_bus" />により、ネットワークがインターフェースの中身にアクセスできるようになります。
