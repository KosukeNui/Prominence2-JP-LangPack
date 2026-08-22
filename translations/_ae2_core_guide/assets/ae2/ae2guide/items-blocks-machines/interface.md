---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: インターフェース
  icon: interface
  position: 210
categories:
- devices
item_ids:
- ae2:interface
- ae2:cable_interface
---

# インターフェース

<Row gap="20">
<BlockImage id="interface" scale="8" />
<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_interface.snbt" />
</GameScene>
</Row>

インターフェースは小さなチェストと液体タンクのように振る舞い、スロットで在庫として保持するよう設定した内容に応じて、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)から自動で補充・排出を行います。これを1ゲームティック内に完了しようとするため、高速なアイテムパイプがあれば、1ゲームティックあたり最大9スタックまで補充・排出できる高速な入出力手段になります。

もう一つの有用な特徴として、多くの液体タンクは1種類の液体しか保管できないのに対し、インターフェースはアイテムに加えて最大9種類の液体を保管できます。実質的には少し追加機能の付いたチェスト/複数種対応の液体タンクであり、どのネットワークにも接続しないままにしておけばその追加機能を無効にできます。
そのため、様々な種類のものを少量ずつ保管したいというニッチな場合に便利です。

## インターフェースの内部動作

前述の通り、インターフェースは基本的には、たくさんのすごい<ItemLink id="import_bus" />と<ItemLink id="export_bus" />、それに大量の<ItemLink id="level_emitter" />が取り付けられたチェスト/タンクです。

<GameScene zoom="3" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_internals.snbt" />

  <BoxAnnotation color="#dddddd" min="1.3 0.3 1.3" max="9.7 1 1.7">
        要求された在庫量を制御する、たくさんのレベルエミッター
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/level_emitter.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 4 1.3" max="9.7 4.7 1.7">
        要求された在庫量を制御する、たくさんのレベルエミッター
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/level_emitter.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 1.3 1.3" max="9.7 2 1.7">
        1ゲームティックあたり1スタックを転送できる、たくさんのすごいインポートバス
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/import_bus.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 3 1.3" max="9.7 3.7 1.7">
        1ゲームティックあたり1スタックを転送できる、たくさんのすごいエクスポートバス
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/export_bus.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 1" max="10 3 2">
        9個の独立した内部スロット
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="15" />
</GameScene>

## 特別な相互作用

インターフェースには、他のAE2[デバイス](../ae2-mechanics/devices.md)との特別な相互作用がいくつかあります。

未設定のインターフェースに<ItemLink id="storage_bus" />を設置すると、そのインターフェースのネットワークの[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)全体が、あたかもインターフェースのネットワークがストレージバスの設置された1つの巨大なチェストであるかのように、ストレージバスのネットワークへ提示されます。インターフェースのフィルタースロットに在庫対象のアイテムを設定すると、この動作は無効になります。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_storage.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

パターンプロバイダーは、[サブネット](../ae2-mechanics/subnetworks.md)上のインターフェースと特別な相互作用をします。インターフェースが未設定の場合、プロバイダーはそのインターフェースを完全にスキップして、そのサブネットの[ストレージ](../ae2-mechanics/import-export-storage.md)へ直接押し込みます。つまりインターフェースをスキップし、レシピのバッチでインターフェースを満たすこともなく、さらに重要な点として、ストレージに空きができるまで次のバッチを挿入しません。

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        インターフェース（フラットタイプである必要があり、フルブロックは不可）
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        ストレージバス
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        パターン提供先にしたい場所（複数の機械、または1台の機械の複数の面）
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

## バリエーション

インターフェースには通常タイプとフラット/[サブパーツ](../ae2-mechanics/cable-subparts.md)タイプの2種類があります。これにより、そのインベントリへアクセスできる具体的な面や、ネットワーク接続を提供する面が変わります。

*   通常のインターフェースは、あらゆる面からの押し込み・引き出し・インベントリへのアクセスを許可し、他の大半のAE2機械と同様、すべての面にネットワーク接続を提供するケーブルのように振る舞います。

*   フラットインターフェースは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)であるため、同じケーブルに複数個設置でき、省スペースな構成が可能です。設置面からの押し込み・引き出し・インベントリへのアクセスは許可しますが、その面にはネットワーク接続を提供しません。

インターフェースは、クラフトグリッドで通常タイプとフラットタイプを切り替えられます。

## 設定

インターフェース上部のスロットは、インターフェース自身に何を在庫として保持するかを決定します。そこに何かを設置するか、JEI/REIからドラッグすると、数量を設定できるレンチが表示されます。

液体コンテナ（バケツや液体タンクなど）を右クリックすると、バケツやタンクそのものではなく、その液体をフィルタとして設定できます。

## アップグレード

インターフェースは、以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="fuzzy_card" />はダメージ値でフィルタリングしたり、アイテムのNBTを無視したりできるようにします
*   <ItemLink id="crafting_card" />は、欲しいアイテムを得るためにインターフェースから[オートクラフト](../ae2-mechanics/autocrafting.md)システムへクラフトリクエストを送れるようにします。可能であれば、新しいアイテムのクラフトをリクエストする前に、ストレージからアイテムを引き出そうとします。

## 優先度

優先度は、GUI右上のレンチをクリックすることで設定できます。優先度の高いインターフェースは、優先度の低いインターフェースよりも先にアイテムを受け取ります。

## レシピ

<Recipe id="network/blocks/interfaces_interface" />

<RecipeFor id="cable_interface" />
