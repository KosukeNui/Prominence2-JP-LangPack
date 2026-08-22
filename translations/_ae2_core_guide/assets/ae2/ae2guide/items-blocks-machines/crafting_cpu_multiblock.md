---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: クラフトCPUマルチブロック（ストレージ・コプロセッサ・モニター・ユニット）
  icon: 1k_crafting_storage
  position: 210
categories:
- devices
item_ids:
- ae2:1k_crafting_storage
- ae2:4k_crafting_storage
- ae2:16k_crafting_storage
- ae2:64k_crafting_storage
- ae2:256k_crafting_storage
- ae2:crafting_accelerator
- ae2:crafting_monitor
- ae2:crafting_unit
---

# クラフトCPU

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<Row>
  <BlockImage id="1k_crafting_storage" scale="4" />

  <BlockImage id="crafting_accelerator" scale="4" />

  <BlockImage id="crafting_monitor" scale="4" />

  <BlockImage id="crafting_unit" scale="4" />
</Row>

クラフトCPUはクラフトのリクエスト/ジョブを管理します。複数の工程からなるクラフトジョブの実行中、中間素材を保管し、大規模なジョブがどこまで大きくできるか、またある程度は完了までの速度にも影響します。詳細は[オートクラフト](../ae2-mechanics/autocrafting.md)を参照してください。

各クラフトCPUは1つのリクエストまたはジョブしか処理できないため、演算プロセッサとスムーズストーン256個を同時にリクエストしたい場合は、CPUマルチブロックが2つ必要です。

プレイヤーからのリクエスト、自動化（エクスポートバスやインターフェース）からのリクエスト、またはその両方を受け付けるように設定できます。

右クリックすると、そのCPUが処理しているクラフトジョブの進行状況を確認できるクラフトステータスUIが表示されます。

## 設定

*   CPUは、プレイヤーからのみ、自動化（<ItemLink id="crafting_card" />を挿入した<ItemLink id="export_bus" />など）からのみ、またはその両方からリクエストを受け付けるように設定できます。

## 構築

クラフトCPUはマルチブロックであり、隙間の無い直方体でなければなりません。いくつかのコンポーネントで構成されています。

各CPUには、クラフトストレージブロックが少なくとも1つ必要です（実際、最小限のCPUは1k クラフトストレージ1つだけで構成できます）。

# クラフトユニット

<BlockImage id="crafting_unit" scale="4" />

（任意）クラフトユニットは、他のコンポーネントが足りない場合にCPUを隙間の無い直方体にするため、単に空間を埋めるだけのものです。また、他のコンポーネントの基本素材でもあります。

<RecipeFor id="crafting_unit" />

# クラフトストレージ

<Row>
  <BlockImage id="1k_crafting_storage" scale="4" />

  <BlockImage id="4k_crafting_storage" scale="4" />

  <BlockImage id="16k_crafting_storage" scale="4" />

  <BlockImage id="64k_crafting_storage" scale="4" />

  <BlockImage id="256k_crafting_storage" scale="4" />
</Row>

（必須）クラフトストレージは、標準のセルサイズ（1k、4k、16k、64k、256k）すべてが利用可能です。クラフトに関わる素材や中間素材を保管するため、CPUがより多くの素材を含むクラフトジョブを処理するには、より大きな、あるいはより多くのストレージが必要になります。

<Column>
  <Row>
    <RecipeFor id="1k_crafting_storage" />

    <RecipeFor id="4k_crafting_storage" />

    <RecipeFor id="16k_crafting_storage" />
  </Row>

  <Row>
    <RecipeFor id="64k_crafting_storage" />

    <RecipeFor id="256k_crafting_storage" />
  </Row>
</Column>

# 並列クラフトユニット

<BlockImage id="crafting_accelerator" scale="4" />

（任意）並列クラフトユニットは、<ItemLink id="pattern_provider" />から素材バッチをより頻繁に送り出すようにします。これにより、処理速度の速い機械にも遅れずについていけるようになります。一例として、複数の<ItemLink id="molecular_assembler" />に囲まれたパターンプロバイダーが、1台の組立機が処理できる速度よりも速く素材を送り出し、周囲の組立機の間で素材バッチを分配できるようになります。

<RecipeFor id="crafting_accelerator" />

# クラフトモニター

<BlockImage id="crafting_monitor" scale="4" />

（任意）クラフトモニターは、CPUが現在処理しているジョブを表示します。
画面は<ItemLink id="color_applicator" />で色を付けられます。

<RecipeFor id="crafting_monitor" />
