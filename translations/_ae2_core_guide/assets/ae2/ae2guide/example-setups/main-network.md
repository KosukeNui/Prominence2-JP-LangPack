---
navigation:
  parent: example-setups/example-setups-index.md
  title: 「メインネットワーク」の一例
  icon: controller
---

# 「メインネットワーク」の一例

他の多くの構成が「メインネットワーク」を参照しています。これらの[デバイス](../ae2-mechanics/devices.md)がどのように
組み合わさって機能するシステムになるのか、疑問に思うかもしれません。以下に一例を示します。

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/assemblies/treelike_network_structure.snbt" />

    <BoxAnnotation color="#dddddd" min="3.9 0 1.9" max="9.1 5 7.1" thickness="0.05">
        パターンプロバイダーと組立機の大きなクラスターが、クラフト・石切り・鍛冶パターンのための十分なスペースを提供します。
        市松模様の配置により、コンパクトさを保ちながら複数の組立機をプロバイダーが並行して利用できます。
        8個ずつグループ化することで、チャンネルが誤った経路を通ることがなくなります。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="3.9 0 9.9" max="5.1 3 12.1" thickness="0.05">
        いくつかの機械と、その出力をプロバイダーに押し込むパイプサブネットです。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="-0.1 0 8.9" max="1.1 3 13.1" thickness="0.05">
      いくつかのターミナルと、雑多な便利アイテム群です。(通常のターミナル_と_クラフトターミナルの両方ではなく、クラフトターミナルだけあれば十分でしょう)
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="-0.1 0 -0.1" max="2.1 3 8.1" thickness="0.05">
      クラフトCPUの配列です。ストレージ量の多いものが少数と、ストレージ量の少ないものがもう少し多く配置されています。
      実際の構成では、このシーンには少し大きすぎるとしても、もっと多くの並列クラフトユニットを用意したほうがよいでしょう。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5.9 0 13.9" max="7.1 1 15.1" thickness="0.05">
      コントローラーは拠点の中央に配置すべきで、これよりもう少し大きいほうがよいでしょう。棒状の形がかなり良いです。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="11.9 0 7.9" max="13.1 4 13.1" thickness="0.05">
        ドライブやストレージバスを使った、さまざまなストレージ方式です。すべて8個ずつグループ化されている点に注目してください。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="10.9 0 0.9" max="13.1 2 7.1" thickness="0.05">
        ドライブやストレージバスを使った、さまざまなストレージ方式です。すべて8個ずつグループ化されている点に注目してください。
    </BoxAnnotation>

  <IsometricCamera yaw="315" pitch="30" />
</GameScene>
