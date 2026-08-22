---
navigation:
  parent: example-setups/example-setups-index.md
  title: チャージャーの自動化
  icon: charger
---

# チャージャーの自動化

これは<ItemLink id="pattern_provider" />を使用するため、[オートクラフト](../ae2-mechanics/autocrafting.md)構成に
組み込むことを想定しています。<ItemLink id="charger" />を単体で自動化したいだけの場合は、ホッパーとチェストなどを使ってください。

<ItemLink id="charger" />の自動化はかなり単純です。<ItemLink id="pattern_provider" />が材料をチャージャーに押し込み、
[パイプサブネット](pipe-subnet.md)や他のアイテムパイプが結果をプロバイダーに押し戻します。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/charger_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) パターンプロバイダー: デフォルト設定のままで、関連する処理パターンを持っています。またケーブルのように振る舞い、チャージャーに電力を供給します。

        ![Charger Pattern](../assets/diagrams/charger_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 0" max="1 1.3 1">
        (2) インポートバス: デフォルト設定のままです。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (3) ストレージバス: デフォルト設定のままです。
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        メインネットワークへ
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## 設定

* <ItemLink id="pattern_provider" />(1)はデフォルト設定のままで、関連する<ItemLink id="processing_pattern" />を持っています。
  また[ケーブル](../items-blocks-machines/cables.md)のように振る舞うため、<ItemLink id="charger" />に[エネルギー](../ae2-mechanics/energy.md)を供給します。
  
    ![Charger Pattern](../assets/diagrams/charger_pattern.png)

* <ItemLink id="import_bus" />(2)はデフォルト設定のままです。
* <ItemLink id="storage_bus" />(3)はデフォルト設定のままです。

## 仕組み

1. <ItemLink id="pattern_provider" />が材料を<ItemLink id="charger" />に押し込みます。
2. チャージャーがチャージ処理を行います。
3. 緑色のサブネット上の<ItemLink id="import_bus" />がチャージャーから結果を引き出し、
   [ネットワークストレージ](../ae2-mechanics/import-export-storage.md)に保管しようとします。
4. 緑色のサブネット上の唯一のストレージは<ItemLink id="storage_bus" />で、結果のアイテムをパターンプロバイダーに保管し、メインネットワークに戻します。
