---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: MEキャナー
    icon: extendedae:caner
categories:
- extended devices
item_ids:
- extendedae:caner
---

# MEキャナー

<BlockImage id="extendedae:caner" scale="8"></BlockImage>

MEキャナーは、液体、Mekanismのガス、Botaniaのマナ、さらにはエネルギーまで、あらゆるものを「缶詰」にする機械です。

1番目のスロットには詰める対象を、2番目のスロットには詰められる容器を入れます。

動作にはエネルギーが必要で、1回の操作につき80 AEを消費します。

![GUI](../pic/caner_gui.png)

デフォルトでは液体のみを詰めることができます。他のものを詰めるには対応するアドオンを導入する必要があります。

### 対応アドオン:
- Applied Flux
- Applied Mekanistics
- Applied Botanics Addon

## MEキャナーでのオートクラフト

エネルギーの受け取りとネットワークへの接続ができるのは上面と下面のみです。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../structure/caner_example.snbt"></ImportStructure>
</GameScene>

MEキャナーのシンプルな設置例です。MEキャナーは<ItemLink id="ae2:pattern_provider" />から材料を受け取ると、詰め終わったアイテムを自動で排出します。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../structure/caner_auto.snbt"></ImportStructure>
</GameScene>

パターンには詰める対象と詰められる容器のみを含める必要があります。以下に例を示します:

水入りバケツを作る:

![P1](../pic/fill_water.png)

エネルギータブレットを充填する（Applied Fluxの導入が必要）:

![P1](../pic/fill_energy.png)


## 空にする（Uncaning）

MEキャナーは空にするモードで容器から中身を抜き取ることもできます。パターンの入力と出力を入れ替える必要があります。
