---
navigation:
  title: はじめかた (1.20+)
  position: 10
---

<div class="notification is-info">
  以下の情報は、Minecraft 1.20以降のApplied Energistics 2にのみ当てはまります。
</div>

# はじめかた

## 最初の素材を手に入れる

<GameScene zoom="4" background="transparent">
  <ImportStructure src="assets/assemblies/meteor_interior.snbt" />
</GameScene>

Applied Energistics 2を始めるには、まず[隕石](ae2-mechanics/meteorites.md)を見つける必要があります。隕石はかなりよく見られ、地形に巨大な穴を残す傾向があるので、おそらく旅の途中で既に1つは遭遇しているでしょう。
まだ見つけていない場合は、<ItemLink id="meteorite_compass" />をクラフトすると、最も近い<ItemLink id="mysterious_cube" />の方向を指し示してくれます。

隕石を見つけたら、その中心部へ掘り進んでください。ケルタスクォーツの塊、ケルタスクォーツの芽、様々な種類の[芽生えたケルタスブロック](items-blocks-machines/budding_certus.md)、そして中心部にある神秘的なキューブが見つかります。

ケルタスクォーツの塊と、見つけたケルタスクォーツブロックはすべて採掘しましょう。芽生えたケルタスブロックも回収できますが、シルクタッチなしで採掘すると1段階劣化します。

完璧な芽生えたケルタスは絶対に壊さないでください。シルクタッチを使っても傷ついた芽生えたケルタスに劣化してしまい、完璧な状態に戻すことは不可能です。

また、隕石の中心にある神秘的なキューブも採掘して、4種類すべての刻印機用金型を入手しましょう。

## ケルタスクォーツを育てる

<GameScene zoom="4" background="transparent">
<ImportStructure src="assets/assemblies/budding_certus_1.snbt" />
</GameScene>

ケルタスクォーツの芽は、アメジストと同様に[芽生えたケルタスブロック](items-blocks-machines/budding_certus.md)から生えてきます。成長し切っていない芽を壊すと、
フォーチュンの影響を受けずに<ItemLink id="certus_quartz_dust" />を1個ドロップします。完全に成長した塊を壊すと、
<ItemLink id="certus_quartz_crystal" />を4個ドロップし、フォーチュンによってこの数は増加します。

芽生えたケルタスブロックには「完璧・傷ついた・欠けた・壊れかけ」の4段階のティアがあります。

<GameScene zoom="4" background="transparent">
<ImportStructure src="assets/assemblies/budding_blocks.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

芽が1段階成長するたびに、芽生えたブロックは一定確率で1段階劣化し、最終的にはただのケルタスクォーツブロックになります。
芽生えたブロック（またはケルタスクォーツブロック）を1個以上の<ItemLink id="charged_certus_quartz_crystal" />と共に水に投げ込むことで、
修復（および新たな芽生えたブロックの作成）ができます。

<RecipeFor id="damaged_budding_quartz" />

完璧な芽生えたケルタスブロックは劣化せず、無限にケルタスを生成し続けます。ただし、ピッケルでは（シルクタッチを使っても）
クラフトも移動もできません。（ただし[空間ストレージ](ae2-mechanics/spatial-io.md)を使えば移動*できます*）

芽生えたケルタスクォーツの芽は、放っておくと非常にゆっくりとしか成長しません。幸い、<ItemLink id="growth_accelerator" />を
芽生えたブロックに隣接して設置すると、この過程が大幅に加速します。まず最優先でこれをいくつか作るべきです。

<GameScene zoom="4" background="transparent">
<ImportStructure src="assets/assemblies/budding_certus_2.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="energy_acceptor" />や<ItemLink id="vibration_chamber" />を作るクォーツもまだ足りない場合は、
<ItemLink id="crank" />を作って加速器の端に取り付けることもできます。

ケルタスの自動採取については[こちら](example-setups/simple-certus-farm.md)で解説しています。

## フルーシュについての小話

もう1つ必要になる素材がフルーシュです。既に成長加速器を作る際に見かけているはずです。チャージ済みケルタス、レッドストーン、ネザークォーツを水に投げ込むことで作られます。これを自動化する方法は「読者への課題として残しておきます」。

<ItemLink id="charger" />は<ItemLink id="charged_certus_quartz_crystal" />を生産するために必要です。まだ作っていなければ作りましょう。

## いくつかのプロセッサを刻印する

隕石を漁っている間に、神秘的なキューブを壊して4種類の「金型」を入手しているはずです。これらは<ItemLink id="inscriber" />で使い、3種類のプロセッサを作ります。

<ItemGrid>
  <ItemIcon id="silicon_press" />

  <ItemIcon id="logic_processor_press" />

  <ItemIcon id="calculation_processor_press" />

  <ItemIcon id="engineering_processor_press" />
</ItemGrid>

刻印機はバニラのかまどと同様に面ごとに動作が異なる機械です。上下から挿入すると上下スロットにアイテムが入り、側面や背面から挿入すると中央スロットに入ります。結果は側面や背面から取り出せます。

ホッパーによる自動化をしやすくする（そしてパイプのごちゃつきを減らせるかもしれない）ため、刻印機は<ItemLink id="certus_quartz_wrench" />で向きを変えられます。

次のステップ、つまり非常に基本的なMEシステムを作る準備として、各種プロセッサをいくつか生産しておきましょう。プロセッサ生産の自動化は「読者への課題として残しておきます」。

## マター・エナジー技術：MEネットワークとストレージ

### MEストレージとは？

「エム・イー」と発音し、Matter Energy（マターエナジー）の略です。

Matter EnergyはApplied Energistics 2の主要コンポーネントで、いわばマッドサイエンティスト版のマルチブロックチェストのようなもので、
あなたのストレージ事情を一変させることができます。MEはMinecraftの他のストレージシステムとは全く異なり、
慣れるには少し発想の転換が必要かもしれませんが、一度使い始めれば、狭い空間に膨大な量のストレージを収め、
複数のアクセスターミナルを持てるといったことは、実現できることのほんの一部に過ぎません。

### 始めるために知っておくべきことは？

まず、MEはアイテムを他のアイテム（[ストレージセル](items-blocks-machines/storage_cells.md)と呼ばれます）の中に保存し、5段階のティアがあり、それぞれ保存量が増えていきます。ストレージセルを使うには、
<ItemLink id="chest" />または<ItemLink id="drive" />のいずれかにセルを入れる必要があります。

<ItemLink id="chest" />はセルを入れた瞬間にその中身を表示し、
<ItemLink id="minecraft:chest" />と同じようにアイテムを出し入れできますが、実際にはアイテムは
<ItemLink id="chest" />自体ではなくストレージセルに保存されている点が異なります。

<ItemLink id="chest" />はMEの概念に触れる良い入口ですが、本当に活用するには
[MEネットワーク](ae2-mechanics/me-network-connections.md)を構築する必要があります。

## あなたの最初のMEシステム

Applied Energistics 2の基本素材と機械が全て揃ったので、いよいよ最初のME（マターエナジー）システムを作ることができます。今回はごく基本的なもので、オートクラフトもロジスティクスもない、ただの快適で検索可能なストレージです。

<GameScene zoom="6" interactive={true}>
<ImportStructure src="assets/assemblies/tiny_me_system.snbt" />

</GameScene>

*   必要な素材リスト:
    * <ItemLink id="drive" /> ×1
    * <ItemLink id="terminal" />または<ItemLink id="crafting_terminal" /> ×1
    * <ItemLink id="energy_acceptor" /> ×1
    * [ケーブル](items-blocks-machines/cables.md)数本（ガラス・カバー・スマートのいずれか、高密度は不可）
    * [ストレージセル](items-blocks-machines/storage_cells.md)数個（容量とタイプ数のバランスが良い4kサイズがおすすめです。4kと1kを混ぜて[パーティション](items-blocks-machines/cell_workbench.md)すればより効率的ですが、今はそこまで複雑な話はしません）
---
1.  ドライブを設置します。
2.  エネルギーアクセプター（および他のいくつかのAE2[デバイス](ae2-mechanics/devices.md)）にはキューブ型とフラット型の2つのモードがあります。クラフトグリッドで切り替えられます。エネルギーアクセプターがキューブ型なら、ドライブの隣に設置してください。フラットな正方形の場合は、ドライブにケーブルを設置し、そのケーブルにアクセプターを設置してください。
3.  お気に入りの発電MODから、ケーブルやパイプ、コンジットを使ってエネルギーアクセプターへ電力を送り込みます。
4.  ドライブの上（または目線の高さ）にケーブルを設置し、そこにターミナルまたはクラフトターミナルを設置します。
5.  ストレージセルをドライブに入れます。
6.  儲けもの。
7.  ターミナルの設定をいじってみましょう。
8.  自らの圧倒的な力と能力に浸りましょう。
9.  そしてこのネットワークが、全体で見ればまだかなり小さいことに気づくでしょう。

### ネットワークを拡張する

これで基本的なストレージと、そのストレージへのアクセス手段が手に入りました。良いスタートですが、おそらく次は
処理の自動化を目指したくなるでしょう。

その良い例が、かまどの上に<ItemLink id="export_bus" />を置いて鉱石を投入し、
かまどの下に<ItemLink id="import_bus" />を置いて精錬済みの鉱石を取り出す方法です。

<ItemLink id="export_bus" />はネットワークからアイテムを取り出して接続先のインベントリへ搬出し、
<ItemLink id="import_bus" />は接続先のインベントリからアイテムをネットワークへ搬入します。

### 限界を乗り越える

この時点で、おそらく[デバイス](ae2-mechanics/devices.md)が8個前後になっているでしょう。9個目のデバイスに達すると、
[チャンネル](ae2-mechanics/channels.md)の管理が必要になります。多くのデバイスは（すべてではありませんが）機能するのにチャンネルを必要とします。

デフォルトでは、ネットワークは8チャンネルまでしかサポートできません。この上限を超えると、
<ItemLink id="controller" />をネットワークに追加する必要があります。これによりネットワークを大幅に拡張できます。
[スマートケーブル](items-blocks-machines/cables.md)を使うと、チャンネルがネットワーク内をどう経由しているか確認できます。序盤のうちはこれを積極的に使い、
チャンネルの挙動を学んだり、レッドストーンやグロウストーンに余裕がある場合に活用しましょう。
