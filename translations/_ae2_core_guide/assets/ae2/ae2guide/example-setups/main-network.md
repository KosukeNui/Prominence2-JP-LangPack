---
navigation:
  parent: example-setups/example-setups-index.md
  title: 「メインネットワーク」の例
  icon: controller
---

# 「メインネットワーク」の例

他の多くのセットアップは「メインネットワーク」を参照します。また、  
これらすべての[デバイス](../ae2-mechanics/devices.md)がどのようにして1つの機能的なシステムに統合されるのかを尋ねるかもしれません。以下に例を示します:

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/assemblies/treelike_network_structure.snbt" />

    <BoxAnnotation color="#dddddd" min="3.9 0 1.9" max="9.1 5 7.1" thickness="0.05">
        パターンプロバイダーと分子組立機の大規模なクラスターにより、  
        パターンの作成、石切り、鍛冶のための多くのスペースが提供されます。  
        チェッカーボードパターンにより、  
        プロバイダはコンパクトさを保ちながら複数のアセンブラを並行して利用できるようになります。  
        8つのグループにより、チャネルが誤ってルーティングされることがなくなります。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="3.9 0 9.9" max="5.1 3 12.1" thickness="0.05">
        一部のマシンでは、  
        出力をプロバイダーに搬出するためのパイプサブネットを備えています。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="-0.1 0 8.9" max="1.1 3 13.1" thickness="0.05">
      いくつかの端末とさまざまなユーティリティのいたずら。  
      (通常のターミナルとクラフトターミナルではなく、  
      クラフトターミナルだけが必要になる可能性があります)
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="-0.1 0 -0.1" max="2.1 3 8.1" thickness="0.05">
      クラフト用CPUの配列。ストレージ容量が大きいものはいくつかあり、  
      ストレージ容量が少ないものはもう少し多くなります。  
      実際のセットアップでは、さらに多くのコプロセッサーが必要になると思われますが、  
      このシーンでは少し大きくなります。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5.9 0 13.9" max="7.1 1 15.1" thickness="0.05">
      コントローラーはベースの中央に配置する必要があり、  
      おそらくこれよりも少し大きいはずです。スティック形状がなかなか良いです。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="11.9 0 7.9" max="13.1 4 13.1" thickness="0.05">
      ドライブまたはストレージバスを使用したストレージのさまざまな方法。  
      全てが8つのグループになっていることに注目してください。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="10.9 0 0.9" max="13.1 2 7.1" thickness="0.05">
      ドライブまたはストレージバスを使用したストレージのさまざまな方法。  
      全てが8つのグループになっていることに注目してください。
    </BoxAnnotation>

  <IsometricCamera yaw="315" pitch="30" />
</GameScene>
