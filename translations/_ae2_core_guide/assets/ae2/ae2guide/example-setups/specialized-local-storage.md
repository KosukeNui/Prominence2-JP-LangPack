---
navigation:
  parent: example-setups/example-setups-index.md
  title: 専用ローカルストレージ
  icon: drive
---

# 専用ローカルストレージ

[インターフェースの特殊な挙動](../items-blocks-machines/interface.md#special-interactions)の1つを利用すると、
[サブネットワーク](../ae2-mechanics/subnetworks.md)は、メインネットワークのストレージを見ることができないまま、
自身のストレージの中身をメインネットワークに提示でき、しかも[チャンネル](../ae2-mechanics/channels.md)を1つしか使いません。

これは、何らかの農場のローカルストレージとして便利で、アイテムがメインストレージにあふれ出さないようにできます。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/local_storage.snbt" />

<BoxAnnotation color="#dddddd" min="4 0 0" max="5 2 1">
        (1) アイテムをインポートする何らかの手段(この場合はインターフェース)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 0 0" max="4 1 1">
        (2) ドライブ: いくつかのセルが入っています。セルは農場が出力するものにフィルターしておくべきです。
        セルには等分配カードやオーバーフロー破棄カードを付けられます。
        <Row><ItemImage id="item_storage_cell_4k" scale="2" /> <ItemImage id="equal_distribution_card" scale="2" /> <ItemImage id="void_card" scale="2" /></Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 1 0" max="4 2 0.3">
        (3) クラフトターミナル: サブネット上のドライブの中身は見られますが、メインネットワークのストレージの中身は見られません。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0 0" max="2.3 1 1">
        (4) インターフェース #2: デフォルト設定のままです。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1.7 0 0" max="2 1 1">
        (5) ストレージバス: 優先度がメインストレージより高く設定され、農場が出力するものにフィルターできます。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 0.3">
        クラフトターミナル: メインネットワークのストレージの中身*と*サブネットワークの両方が見られます。
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* 1つ目の<ItemLink id="interface" />(1)は、用意した農場から出るアイテムを単純に受け取り、サブネットに押し込みます。
* <ItemLink id="drive" />(2)には、いくつかの[セル](../items-blocks-machines/storage_cells.md)が入っています。
  セルは、農場が出力するものに応じて[パーティション設定](../items-blocks-machines/cell_workbench.md)しておくべきです。
  セルには<ItemLink id="equal_distribution_card" />や<ItemLink id="void_card" />を付けられます。
* 2つ目の<ItemLink id="interface" />(4)はデフォルト設定のままです。
* <ItemLink id="storage_bus" />は、メインストレージより高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に
  設定されています。農場が出力するものにフィルターできます。

## 仕組み

* サブネット上の<ItemLink id="interface" />が、メインネットワーク上の<ItemLink id="storage_bus" />に
<ItemLink id="drive" />の中身を提示します。これによりストレージバスは、ドライブ内のセルへ直接アイテムを引き出したり押し込んだりできます。
* ストレージバスは高い[優先度](../ae2-mechanics/import-export-storage.md#storage-priority)に設定されているため、
  アイテムはメインストレージではなく優先的にサブネットに戻されます。
* 重要な点として、サブネット内のセルが満杯になった場合、アイテムはメインネットワークにあふれ出しません。
  農場が詰まると壊れてしまうタイプのものであれば、代わりに<ItemLink id="void_card" />を使って余分なアイテムを削除できます。
* 農場が複数のアイテムを出力する場合、<ItemLink id="equal_distribution_card" />を使うことで、
1つのアイテムがすべてのセルを埋めてしまい、他のアイテムを保管できなくなるのを防げます。
