---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ターミナル
  icon: crafting_terminal
  position: 210
categories:
- devices
item_ids:
- ae2:terminal
- ae2:crafting_terminal
- ae2:pattern_encoding_terminal
- ae2:pattern_access_terminal
---

# ターミナル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/terminals.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="pattern_provider" />や<ItemLink id="import_bus" />、<ItemLink id="storage_bus" />などが、AE2ネットワークが
ワールドとやり取りするための主な手段であるのに対し、ターミナルはAE2ネットワークが*あなた*とやり取りするための主な手段です。
機能の異なるいくつかのバリアントがあります。

ターミナルは、取り付けられている[ケーブル](cables.md)の色を継承します。

これらは[ケーブルサブパーツ](../ae2-mechanics/cable-subparts.md)です。

## ターミナルの設置

ターミナルはしばしば最初に設置される[サブパーツ](../ae2-mechanics/cable-subparts.md)であるため、向きを間違えて逆向きに
設置してしまうことがよくあります。以下は正しい例と誤った例です。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/terminal_placement.snbt" />
  <IsometricCamera yaw="195" pitch="30" />

  <LineAnnotation color="#ff3333" from="2.5 .5 .5" to="4.5 2.5 .5" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="2.5 2.5 .5" to="4.5 .5 .5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="-.5 2.5 .5" to="1 .5 .5" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1 .5 .5" to="1.5 1 .5" alwaysOnTop={true} thickness="0.05"/>
</GameScene>

こちらもターミナルとエネルギーアクセプターを使っていますが、今度はターミナルが正しい向きでネットワークにきちんと接続されており、
さらに省スペースにも収まっています。

<a name="terminal-ui"></a>

# MEターミナル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

基本的なターミナルで、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)の内容を閲覧・操作したり、
[オートクラフト](../ae2-mechanics/autocrafting.md)設備にクラフトをリクエストしたりできます。

## UIについて

基本的なターミナルのUIには複数の区画があります。

中央の区画は、ネットワークのストレージへのアクセスを提供します。アイテムを出し入れできます。いくつかのマウス/キー操作の
ショートカットがあります。

*   左クリックでスタックを掴み、右クリックで半分のスタックを掴みます。
*   アイテムや液体などが[オートクラフト可能](../ae2-mechanics/autocrafting.md)な場合、「ピックブロック」に割り当てられた
    キー(通常は中クリック)を押すと、クラフトする数量を指定するUIが開きます。`3*64/2`のような数式を入力したり、
    `=32`と入力してストレージ内が32個になるまで必要な数だけクラフトさせたりすることもできます。
*   Shiftを押しながらだと、表示されているアイテムがその場で固定され、数量の変化や新しいアイテムの流入による並べ替えが
    停止します。
*   バケツなどの液体コンテナを持って右クリックすると液体を預け入れ、空の液体コンテナを持ってターミナル内の液体を左クリックすると
    液体を引き出します。

左側の区画には、以下の設定ボタンがあります。

*   名前・MOD・数量などの属性で並べ替え
*   保存済み・クラフト可能・両方のいずれかを表示
*   アイテム・液体・両方のいずれかを表示
*   並び順の変更
*   詳細なターミナル設定ウィンドウを開く
*   ターミナルUIの高さの変更

右側には<ItemLink id="view_cell" />用のスロットがあります。

中央区画右上のハンマーボタンは、[オートクラフト](../ae2-mechanics/autocrafting.md)状況UIを開き、オートクラフトの進行状況や
各[クラフトCPU](crafting_cpu_multiblock.md)が何をしているかを確認できます。

## レシピ

<RecipeFor id="terminal" />

<a name="crafting-terminal-ui"></a>

# MEクラフトターミナル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/crafting_terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

クラフトターミナルは通常のターミナルと似ており、全ての設定と区画が同じですが、[ネットワークストレージ](../ae2-mechanics/import-export-storage.md)から
自動的に補充されるクラフトグリッドが追加されています。出力をShiftクリックする際は注意してください!

なるべく早くターミナルをクラフトターミナルへアップグレードすることをお勧めします。

## UIについて

クラフトターミナルは通常のターミナルと同じUIですが、中央にクラフトグリッドが追加されています。

追加で2つのボタンがあり、クラフトグリッドの中身をネットワークストレージまたはインベントリへ空にできます。

## レシピ

<RecipeFor id="crafting_terminal" />

<a name="pattern-encoding-terminal-ui"></a>

# MEパターンエンコーディングターミナル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/pattern_encoding_terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

パターンエンコーディングターミナルは通常のターミナルと似ており、全ての設定と区画が同じですが、[パターン](patterns.md)の
エンコーディングインターフェースが追加されています。見た目はクラフトターミナルのUIに似ていますが、このクラフトグリッドは
実際にはクラフトを行いません。

クラフトターミナルに加えて、こちらも1台用意しておくと良いでしょう。

## UIについて

クラフトターミナルと同じUIに加えて、[パターン](patterns.md)エンコーディングインターフェースがあります。

パターンエンコーディングインターフェースにはいくつかの区画があります。

<ItemLink id="blank_pattern" />を挿入するスロット。

パターンをエンコードするための大きな矢印。

エンコード済みパターン用のスロット。すでにエンコードされたパターンをこのスロットに置くと編集でき、「エンコード」矢印を
クリックします。

右側の4つのタブで、エンコードするパターンの種類を以下の間で切り替えられます。

*   クラフト
*   処理
*   鍛冶
*   石切り

中央のUIは、エンコードするパターンの種類によって変化します。

*   クラフトモードでは:
    *   JEI/REIから材料を左クリックまたはドラッグしてレシピを組み立てます。右クリックで材料を削除します。
    *   代替材料を有効にすると、任意の板材の種類でスティックをクラフトするといったことが可能になります。これは本当に
        必要な場合にのみ使うべきです。
    *   液体の代替は、バケツの代わりに保存済みの液体を使用できるようにします。
    *   JEI/REIのレシピ画面から直接パターンをエンコードすることもできます。

*   処理モードでは:
    * JEI/REIから材料を左クリック・右クリック・ドラッグして、レシピの入力と出力を指定します。
    * 液体コンテナ(バケツや液体タンクなど)を持って右クリックすると、バケツやタンク自体ではなく、その液体を材料として設定できます。
    * スタックを持っているとき、左クリックでスタック全体を配置し、右クリックで1個だけ配置します。既存の材料スタックを
        左クリックするとスタック全体を削除し、右クリックするとスタックを1個減らします。「ピックブロック」に割り当てられた
        キー(通常は中クリック)を使うと、アイテムまたは液体の正確な量を指定できます。
    * 出力スロットには主出力と、オートクラフトアルゴリズムに知らせたい副出力用のスペースがあります。
    * 入力・出力スロットどちらもスクロールでき、最大81種類の材料と26種類の副出力を設定できます。
    * JEI/REIのレシピ画面から直接パターンをエンコードすることもできます。

*   鍛冶モードと石切りモードのUIは、それぞれ鍛冶台と石切台とよく似た動作をします。

## レシピ

<RecipeFor id="pattern_encoding_terminal" />

<a name="pattern-access-terminal-ui"></a>

# MEパターンアクセスターミナル

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/pattern_access_terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

パターンアクセスターミナルは、ある特定の問題を解決するためのものです。<ItemLink id="pattern_provider" />と
<ItemLink id="molecular_assembler" />を密集させたタワーでは、物理的にプロバイダーへアクセスして新しいパターンを
挿入することができません。さらに、拠点の反対側まで歩いて[パターン](patterns.md)を挿入するのが面倒な場合もあるでしょう。
パターンアクセスターミナルを使えば、ネットワーク上の全てのパターンプロバイダーへアクセスできます。

## UIについて

このターミナルは、他の全てのターミナルとは異なるUIを持っています。

ターミナルの高さと、どのパターンプロバイダーを表示するかの設定があります。

ターミナル内の各行は、特定の1台のパターンプロバイダーに対応しています。

ターミナル内のパターンプロバイダーは、接続されているブロックや、(金床や<ItemLink id="name_press" />で)付けた名前によって
並べ替えられます。

## レシピ

<RecipeFor id="pattern_access_terminal" />
