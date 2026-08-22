---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: チャンネル
  icon: controller
---

# チャンネル

Applied Energistics 2の[MEネットワーク](me-network-connections.md)は、ネットワーク化されたストレージや他のネットワークサービスを
使用する[デバイス](../ae2-mechanics/devices.md)をサポートするためにチャンネルを必要とします。チャンネルは、すべてのデバイスをつなぐUSBケーブルのようなものだと考えてください。
コンピューターにはUSBポートの数に限りがあり、接続できるデバイスの数にも上限があります。ほとんどの機械、フルブロックデバイス、標準ケーブルは
最大8チャンネルまでしか通せません。フルブロックデバイスと標準ケーブルは、8本の「チャンネル線」の束だと考えられます。ただし、[高密度ケーブル](../items-blocks-machines/cables.md#dense-cable)は
最大32チャンネルまで通せます。32チャンネルを伝送できる他のデバイスは<ItemLink id="me_p2p_tunnel" />と
[量子ネットワークブリッジ](../items-blocks-machines/quantum_bridge.md)のみです。デバイスがチャンネルを1本使用するたびに、束からUSBの「線」を1本
引き抜くところを想像してください。当然、その「線」はそれより先では使えなくなります。

<GameScene zoom="7" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_demonstration_1.snbt" />

  <LineAnnotation color="#33ff33" from="1 .4 .7" to="2.4 .4 .7" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .7" to="2.4 .6 .7" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .6" to="2.6 .4 .6" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .6" to="2.6 .6 .6" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .6" to="2.6 .6 .6" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.4 .6 .7" to="2.4 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.4 .4 .7" to="2.4 .4 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .6 .6" to="2.6 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .4 .6" to="2.6 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.1 .6 1.5" to="2.4 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .4 1.5" to="2.9 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.6 .6 1.5" to="2.6 .9 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.4 .1 1.5" to="2.4 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1 .6 .4" to="3.5 .6 .4" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .4" to="3.5 .4 .4" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="3.5 .6 .4" to="3.5 .9 .4" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="3.5 .1 .4" to="3.5 .4 .4" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1 .6 .3" to="1.5 .6 .3" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .3" to="1.5 .4 .3" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1.5 .6 .3" to="1.5 .9 .3" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1.5 .1 .3" to="1.5 .4 .3" alwaysOnTop={true}/>

  <LineAnnotation color="#ff3333" from="3.5 .5 .5" to="5.5 .5 .5" alwaysOnTop={true}>
  ケーブル内の8チャンネルがすべて使われているため、ドライブはチャンネルを取得できません。
  </LineAnnotation>

  <LineAnnotation color="#993333" from="1 .5 .5" to="1.25 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="1.5 .5 .5" to="1.75 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="2 .5 .5" to="2.25 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="2.5 .5 .5" to="2.75 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="3 .5 .5" to="3.25 .5 .5" alwaysOnTop={true}/>

  <DiamondAnnotation pos="3.6 0.5 0.5" color="#ff0000">
        ケーブル内の8チャンネルがすべて使われているため、ドライブはチャンネルを取得できません。
    </DiamondAnnotation>

  <IsometricCamera yaw="15" pitch="30" />
</GameScene>

チャンネルの使われ方とルーティングを確認する簡単な方法は、[スマートケーブル](../items-blocks-machines/cables.md)を使うことです。スマートケーブルには
チャンネルの経路と使用状況が表示されます。

チャンネルは、それが通過するノード1つにつき1⁄128 ae/tを消費します。つまり、8デバイス・96ノード超のネットワークに
<ItemLink id="controller" />を追加すると、チャンネルの割り当てられ方が変わるため、
実際には消費電力が減少することがあります。

なお、**チャンネルはケーブルの色とは一切関係ありません**。ケーブルの色が影響するのは、ケーブル同士が接続するかどうかだけです。

## チャンネルのルーティング

<ItemLink id="controller" />を使用している場合、チャンネルは3段階で経路を決定します。まず隣接する機械を経由して最も近い[通常ケーブル](../items-blocks-machines/cables.md)
（ガラス・カバー・スマートのいずれか）への最短経路を取ります。次にその通常ケーブルを経由して最も近い[高密度ケーブル](../items-blocks-machines/cables.md)
（高密度またはスマート高密度）への最短経路を取ります。そしてその高密度ケーブルを経由して<ItemLink id="controller" />への最短経路を取ります。
最短経路が既に上限に達している場合、一部の[デバイス](devices.md)が必要なチャンネルを取得できないことがあります。色付きケーブル、ケーブルアンカー、
トンネルをうまく活用して、チャンネルを希望する経路に通すようにしましょう。

例えば、このケースではケーブルの容量自体は十分にもかかわらず、チャンネルが最短経路を取ろうとするため一部のケーブルが過負荷になり、
他が空いたままになり、一部のドライブがチャンネルを得られません。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_path_length_issue.snbt" />

  <LineAnnotation color="#33ff33" from="3 .5 1.4" to="0.4 0.5 1.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 .5 1.4" to="0.4 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 0.5 3.6" to="1.4 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.4 0.5 3.6" to="1.4 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="3 0.5 3.6" to="1.6 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.6 0.5 3.6" to="1.6 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#ff3333" from="3 .5 1.6" to="0.6 .5 1.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="0.6 .5 1.6" to="0.6 .5 3.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="0.6 .5 3.4" to="1.4 .5 3.4" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#ff3333" from="3 .5 3.4" to="1.6 .5 3.4" alwaysOnTop={true} thickness="0.05"/>

  <BoxAnnotation color="#dddddd" min="1.2 0.2 3.2" max="1.8 0.8 3.8" alwaysOnTop={true} thickness="0.05">
        ここに8チャンネルを超える数が通ろうとしているため、一部が遮断されています。
  </BoxAnnotation>

  <IsometricCamera yaw="90" pitch="90" />

</GameScene>

これは、チャンネルが取れる経路をより慎重に制限することで解決できます。ネットワークは木状（または茂み状）にすべきです。
ループや経路の曖昧さは最小限にしましょう。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_path_length_issue_fix.snbt" />

  <LineAnnotation color="#33ff33" from="3 .5 1.4" to="0.4 0.5 1.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 .5 1.4" to="0.4 0.5 5.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 0.5 5.6" to="1 0.5 5.6" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="3 0.5 3.6" to="1.6 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.6 0.5 3.6" to="1.6 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <IsometricCamera yaw="90" pitch="90" />

</GameScene>

## アドホックネットワーク

<ItemLink id="controller" />を持たないネットワークはアドホックとみなされ、最大8つまでチャンネルを使用するデバイスをサポートできます。
8デバイスを超えると、ネットワークのチャンネルを使用するデバイスがシャットダウンします。
デバイスを減らすか、<ItemLink id="controller" />を追加してください。

コントローラーを使うネットワークとは異なり、アドホックネットワーク上の[スマートケーブル](../items-blocks-machines/cables.md)は、
その特定のケーブルを通過するチャンネル数ではなく、ネットワーク全体で使用中のチャンネル数を表示します。

アドホックネットワークでは、各デバイスがネットワーク全体で1チャンネルを使用します。これは、
<ItemLink id="controller" />が最短経路に基づいてチャンネルを割り当てる方式とは大きく異なります。

## 設計

[チャンネルのルーティング](channels.md#channel-routing)で前述の通り、ネットワークはコントローラーから高密度ケーブルが枝分かれし、
高密度ケーブルから通常ケーブルが枝分かれし、通常ケーブル上に[デバイス](../ae2-mechanics/devices.md)を8個以下のクラスターで配置するという
木状の構造で設計するのが最善です。

やってはいけない例を示します。

チャンネルの経路を追ってみると、

1. コントローラーからすぐ右に出た時点で、ドライブが通常ケーブルのように振る舞うため8チャンネルに制限されます。
ただしここではスマートケーブルを使っていないので、何チャンネル使用中かは確認できません。残り8チャンネル。
2. ドライブが1チャンネルを取得します。残り7チャンネル。
3. 2チャンネルがターミナルへ上っていきます。残り5チャンネル。
4. さらに右へ進むと、インターフェースがもう1チャンネルを取得します。残り4チャンネル。
5. 1チャンネルがパターンプロバイダーへ上っていきます。残り3チャンネル。
6. さらに右へ進むと、1チャンネルがインポートバスへ上っていきます。残り2チャンネル。
7. 組立機に給餌するパターンプロバイダーのクラスターは2チャンネルしか得られないため、プロバイダーのうち2台はチャンネルを取得できません。

結局、チャンネルをボトルネックにしてしまい、どうチャンネルが分配されるかを考えずに設計したことが誤りです。

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/bad_network_structure.snbt" />

<LineAnnotation color="#33ff33" from="6.5 .5 1.5" to="6 .5 1.5" alwaysOnTop={true} thickness="0.4">
  32チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="6 .5 1.5" to="5.5 .5 1.5" alwaysOnTop={true} thickness="0.2">
  8チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="5.5 1.5 1.5" alwaysOnTop={true} thickness="0.1">
  2チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="5.5 .3 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 1.5 1.5" to="5.5 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 2.5 1.5" to="5.5 2.5 1.1" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="4.5 .5 1.5" alwaysOnTop={true} thickness="0.158">
  5チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="4.5 .3 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="4.5 1.5 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="3.5 .5 1.5" alwaysOnTop={true} thickness="0.122">
  3チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 .5 1.5" to="3.5 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 2.5 1.5" to="3.7 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 .5 1.5" to="1.5 .5 1.5" alwaysOnTop={true} thickness="0.1">
  2チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="1.5 0.5 1.5" to="1.5 0.3 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="1.5 0.5 1.5" to="0.5 0.5 1.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#33ff33" from="0.5 0.5 1.5" to="0.5 0.5 0.5" alwaysOnTop={true} thickness="0.071">
  1チャンネル
</LineAnnotation>

<LineAnnotation color="#ff3333" from="0.5 1.5 1.5" to="0.5 1.3 1.5" alwaysOnTop={true} thickness="0.071">
  チャンネルなし
</LineAnnotation>

<LineAnnotation color="#ff3333" from="1.5 1.5 0.5" to="1.5 1.3 0.5" alwaysOnTop={true} thickness="0.071">
  チャンネルなし
</LineAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

---

良い構造の例を示します。

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/assemblies/treelike_network_structure.snbt" />

    <BoxAnnotation color="#dddddd" min="6.9 0 4.9" max="9.1 4 7.1" thickness="0.05">
        パターンプロバイダーが8個ずつの別々のグループに分かれていることに注目してください。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5 4 4" max="8 5 5" thickness="0.05">
        チャンネルで満杯の通常ケーブル2本が合流する場合、高密度ケーブルが必要になります。
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5 0 13" max="8 1 14" thickness="0.05">
        隣接するケーブル同士が接続しないよう、異なる色のケーブルを使用しています。
    </BoxAnnotation>


  <IsometricCamera yaw="315" pitch="30" />
</GameScene>

## チャンネルモード

Minecraft 1.18向けのAE2 10.0.0では、ワールド内でのAE2チャンネルの挙動を変更する新しいオプションが導入されました。
generalセクションにこれを制御する新しい設定オプション（`channels`）があり、ゲーム内からモードや設定を変更できる
オペレーター向けの新コマンドもあります。コマンドは、変更する場合は`/ae2 channelmode <mode>`、
現在のモードを表示する場合は`/ae2 channelmode`です。ゲーム内でモードを変更すると、既存の全グリッドが
再起動し、直ちに新しいモードが適用されます。

これはMinecraft 1.12で利用可能だったオプションを復活・改良したもので、メカニクス自体を完全に削除することは望まないものの、
もう少し肩の力を抜いたプレイをしたいプレイヤー向けに、より良い選択肢を提供します。

以下の表は、設定ファイルとコマンドの両方で利用可能なモードの一覧です。

| 設定       | 説明                                                                                                                                                                                                                               |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `default`  | このサイト全体で説明されている、ケーブルとアドホックネットワークのチャンネル容量を持つ標準モード                                                                                                                           |
| `x2`       | すべてのチャンネル容量が2倍になる（通常ケーブルで16、高密度ケーブルで64、アドホックネットワークは16チャンネルまで対応）                                                                                                                           |
| `x3`       | すべてのチャンネル容量が3倍になる（通常ケーブルで24、高密度ケーブルで92、アドホックネットワークは24チャンネルまで対応）                                                                                                                           |
| `x4`       | すべてのチャンネル容量が4倍になる（通常ケーブルで32、高密度ケーブルで128、アドホックネットワークは32チャンネルまで対応）                                                                                                                       |
| `infinite` | すべてのチャンネル制限が撤廃される。コントローラーは依然としてグリッドの消費電力を*大幅に*削減する。スマートケーブルは、完全にオフ（チャンネルなし）と完全にオン（1チャンネル以上）の切り替えのみを表示する。 |
