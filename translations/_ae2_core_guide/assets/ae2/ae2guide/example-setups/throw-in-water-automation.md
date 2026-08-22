---
navigation:
  parent: example-setups/example-setups-index.md
  title: 水投入の自動化
  icon: fluix_crystal
---

# 水投入レシピの自動化

これは<ItemLink id="pattern_provider" />を使用するため、[オートクラフト](../ae2-mechanics/autocrafting.md)構成に
組み込むことを想定しています。

一部のレシピはアイテムを水に投げ込む必要があります(似た構成で他の場所に投げ込むことにも応用できます)。
これは<ItemLink id="formation_plane" />、<ItemLink id="annihilation_plane" />、およびいくつかの補助設備で自動化できます
(実質的に2つの改造版[パイプサブネット](pipe-subnet.md)です)。

この構成は<ItemLink id="charged_certus_quartz_crystal" />を供給するため、[チャージャーの自動化](charger-automation.md)と
組み合わせて使うことを想定しています。

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/throw_in_water.snbt" />

<BoxAnnotation color="#dddddd" min="2 0 1" max="3 1 2">
        (1) パターンプロバイダー: デフォルト設定のままで、関連する処理パターンを持っています。

        ![Fluix Pattern](../assets/diagrams/fluix_pattern_small.png) ![Flawed Budding Pattern](../assets/diagrams/flawed_budding_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1.7 0 1" max="2 1 2">
        (2) インターフェース: デフォルト設定のままです。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 .7 1" max="2 1 2">
        (3) 形成プレーン: 入力をアイテムとしてドロップするよう設定されています。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 2 1" max="2 2.3 2">
        (4) 消滅プレーン: GUIによる設定はできません。
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 1 1" max="3 1.3 2">
        (5) ストレージバス: パターンの出力にフィルターされています。
        <Row><ItemImage id="fluix_crystal" scale="2" /><BlockImage id="flawless_budding_quartz" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="3.9 0.5 1.5" color="#00ff00">
        メインネットワークとチャージャーの自動化へ
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/charger_automation.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
    </DiamondAnnotation>

  <IsometricCamera yaw="180" pitch="0" />
</GameScene>

## 設定とパターン

* <ItemLink id="pattern_provider" />(1)はデフォルト設定のままで、関連する<ItemLink id="processing_pattern" />を持っています。
  * <ItemLink id="fluix_crystal" />については、JEI/REIのデフォルトレシピで問題ありません。

    ![Fluix Pattern](../assets/diagrams/fluix_pattern.png)

  * <ItemLink id="flawed_budding_quartz" />については、<ItemLink id="quartz_block" />から直接作るのが恐らく最善です。
    これにより、あるレシピの入力が別のレシピの出力になってしまい、ストレージバスがフィルターできなくなる問題を回避できます。

    ![Flawed Budding Pattern](../assets/diagrams/flawed_budding_pattern.png)

* <ItemLink id="interface" />(2)はデフォルト設定のままです。
* <ItemLink id="formation_plane" />(3)は入力をアイテムとしてドロップするよう設定されています。
* <ItemLink id="annihilation_plane" />(4)にはGUIがなく設定できません。
* <ItemLink id="storage_bus" />(5)はパターンの出力にフィルターされています。

## 仕組み

1.  <ItemLink id="pattern_provider" />が、緑色のサブネット上にある側面の<ItemLink id="interface" />に材料を押し込みます。
2.  インターフェースは(デフォルトで何も保持しないよう設定されているため)、その中身を[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)に押し込もうとします。
3.  緑色のサブネット上の唯一のストレージは<ItemLink id="formation_plane" />で、受け取ったアイテムを水中に落とします。
4.  橙色のサブネット上の<ItemLink id="annihilation_plane" />が、たった今落とされたアイテムを拾おうとしますが、
    パターンプロバイダーの上にある<ItemLink id="storage_bus" />(橙色のサブネット上の唯一のストレージ)が、
    起こりうるクラフトの結果しか受け付けないようフィルターされているため、拾うことができません。
5.  アイテムがゲーム内での変化を起こします。
6.  ストレージバスがそれを保管できるようになるため、消滅プレーンは目の前にあるアイテムを今度は拾うことができます。
7.  ストレージバスが結果のアイテムをパターンプロバイダーに保管し、ネットワークに戻します。
