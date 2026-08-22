---
navigation:
  parent: example-setups/example-setups-index.md
  title: アイテム/液体「パイプ」サブネット
  icon: storage_bus
---

# アイテム/液体「パイプ」サブネット

AE2の[デバイス](../ae2-mechanics/devices.md)を使ってアイテムパイプや液体パイプを模倣するシンプルな方法で、
アイテムパイプや液体パイプが使えそうな用途であれば何にでも役立ちます。これには、クラフト結果を
<ItemLink id="pattern_provider" />に返す用途も含まれます。

これを実現する方法は、大きく分けて2種類あります。

## インポートバス → ストレージバス

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_storage_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        (1) インポートバス: フィルターできます。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        (2) ストレージバス: フィルターできます。これ(および転送先にしたい他のストレージバス)は
        ネットワーク上の唯一のストレージでなければなりません。
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
        転送元
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
        転送先
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

転送元のインベントリにある<ItemLink id="import_bus" />(1)がアイテムまたは液体をインポートし、
[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)に保管しようとします。ネットワーク上の唯一のストレージが
<ItemLink id="storage_bus" />(2)であるため(これがサブネットである理由であり、メインネットワークではない理由です)、
アイテムまたは液体は転送先のインベントリに配置され、結果として転送が行われます。エネルギーは<ItemLink id="quartz_fiber" />を通じて供給されます。
インポートバスとストレージバスはどちらもフィルターできますが、フィルターが設定されていない場合、アクセスできるものはすべて転送されます。
この構成は複数のインポートバスと複数のストレージバスでも機能します。

## ストレージバス → エクスポートバス

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/storage_export_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        (1) ストレージバス: フィルターできます。これ(および転送元にしたい他のストレージバス)は
        ネットワーク上の唯一のストレージでなければなりません。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        (2) エクスポートバス: フィルターが必須です。
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
        転送元
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
        転送先
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

転送先のインベントリにある<ItemLink id="export_bus" />が、そのフィルターに合致するアイテムを
[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)から引き出そうとします。ネットワーク上の唯一のストレージが
<ItemLink id="storage_bus" />であるため(これがサブネットである理由であり、メインネットワークではない理由です)、
アイテムまたは液体は転送元のインベントリから引き出され、結果として転送が行われます。エネルギーは<ItemLink id="quartz_fiber" />を通じて供給されます。
エクスポートバスは機能するためにフィルターが必須なので、この構成はエクスポートバスをフィルターした場合にのみ動作します。
この構成は複数のストレージバスと複数のエクスポートバスでも機能します。

## 機能しない構成(インポートバス → エクスポートバス)

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_export_pipe.snbt" />

<BoxAnnotation color="#dd3333" min="3.7 0 0" max="4 1 1">
        インポートバス: ネットワークにストレージがないため、インポート先がありません。
  </BoxAnnotation>

<BoxAnnotation color="#dd3333" min="1 0 0" max="1.3 1 1">
        (2) エクスポートバス: ネットワークにストレージがないため、エクスポートするものがありません。
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#ff0000">
        転送元
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#ff0000">
        転送先
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

インポートバスとエクスポートバスだけの構成は機能しません。インポートバスは転送元のインベントリから引き出し、
アイテムまたは液体をネットワークストレージに保管しようとします。エクスポートバスはネットワークストレージから引き出し、
アイテムまたは液体を転送先のインベントリに配置しようとします。しかしこのネットワークには**ストレージが存在しない**ため、
インポートバスはインポートできず、エクスポートバスもエクスポートできず、結果として何も起こりません。

## 1つの面を通じて入出力する

入力を受け付け、その出力を1つの面から引き出せる機械があるとします(<ItemLink id="charger" />など)。
その場合、2つのパイプサブネット方式を組み合わせることで、材料を押し込みつつ結果を引き出すことができます。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_storage_export_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="4 1 1" max="5 1.3 2">
        (1) インポートバス: フィルターできます。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 1 1" max="3 1.3 2">
        (2) ストレージバス: フィルターできます。これ(およびアイテムを押し込んだり引き出したりしたい他のストレージバス)は
        ネットワーク上の唯一のストレージでなければなりません。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0 1" max="3 1 2">
        (3) 押し込み・引き出しの対象: この場合はチャージャーです。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 1" max="1 1.3 2">
        (4) エクスポートバス: フィルターが必須です。
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 1.5" color="#00ff00">
        転送元
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 1.5" color="#00ff00">
        転送先
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## インターフェース

実は、[デバイス](../ae2-mechanics/devices.md)の中には、インポートバスやエクスポートバス以外にも
[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)へアイテムを押し込んだり引き出したりするものがあります!
ここで関係するのは<ItemLink id="interface" />です。インターフェースがストックするよう設定されていないアイテムが挿入されると、
インターフェースはそれをネットワークストレージに押し込みます。これはインポートバス→ストレージバスのパイプと同様に利用できます。
インターフェースに何かをストックするよう設定すると、それはネットワークストレージから引き出されます。これはストレージバス→エクスポートバスの
パイプと同様です。インターフェースは一部のものをストックし、他のものはストックしないよう設定できるため、
そうしたい理由があれば、ストレージバスを介して間接的にアイテムを押し引きすることもできます。

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/interface_pipes.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        インターフェース
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        ストレージバス
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.7 0 2" max="4 1 3">
        ストレージバス
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 2" max="1 1.3 3">
        ストレージバス
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 1対多・多対1(および多対多)

もちろん、<ItemLink id="import_bus" />や<ItemLink id="export_bus" />、<ItemLink id="storage_bus" />を1つだけ使う必要はありません。

<GameScene zoom="3" background="transparent">
<ImportStructure src="../assets/assemblies/many_to_many_pipe.snbt" />

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

## 複数箇所への供給

ここまでの内容から、1つの<ItemLink id="pattern_provider" />の面から、機械の配列や1台の機械の複数の面といった、
複数の異なる場所へ材料を送る方法を導き出せます。

<ItemLink id="pattern_provider" />は実際には材料を保持しないため、インポート→ストレージのパイプやストレージ→エクスポートの
パイプは使えません。プロバイダーは代わりに材料を隣接するインベントリに*押し込む*ので、アイテムをインポートできる
隣接インベントリが必要です。

これはつまり…<ItemLink id="interface" />です!
プロバイダーが方向指定モードまたはフラット・サブパートモードになっているか、インターフェースがフラット・サブパートモードに
なっていて、両者がネットワーク接続を形成しないようにしてください。

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        インターフェース(フラットである必要があり、フルブロックにはできません)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        ストレージバス群
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        パターンプロバイダーで供給したい場所(複数の機械、または1台の機械の複数の面)
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>
