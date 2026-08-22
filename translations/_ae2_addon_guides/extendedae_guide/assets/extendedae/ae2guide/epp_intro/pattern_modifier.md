---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: パターンモディファイア
    icon: extendedae:pattern_modifier
categories:
- extended items
item_ids:
- extendedae:pattern_modifier
---

# パターンモディファイア

パターンモディファイアは、パターンを一括で変更するためのツールです。

<ItemImage id="extendedae:pattern_modifier" scale="4"></ItemImage>

右クリックしてGUIを開きます。

## 倍率モード

対応するボタンをクリックすることで、処理パターンの入力・出力量をx倍/x分の1にできます。

![PM](../pic/pm.png)

元のパターン:

![PM1](../pic/pm1.png)

x10倍後:

![PM2](../pic/pm2.png)

クリアボタンをクリックすることで、全てのパターンの内容をクリアし、空白パターンに戻すこともできます。

### 注意:

 - 割り算ボタンは、量が割り切れる場合のみ機能します。例えば、パターンの入力がコブルストーン3個の場合、3÷2=1.5となるため
÷2ボタンは機能しません。

 - 掛け算ボタンには上限（999999）があります。1つの材料の量をこの数値より大きくすることはできません。

## 置換モード

処理パターンの特定の入力・出力材料を別のアイテムに置き換えます。

![PM3](../pic/pm4.png)

スロットAが置き換えられる対象、スロットBが置き換え先です。

例えば、以下の設定は板材を石炭に置き換えます。

![PM4](../pic/pm6.png)

![PM5](../pic/pm5.png)

置換ボタンをクリックすると置換が実行されます。

![PM6](../pic/pm7.png)

## 複製モード

このモードでは、任意のパターンを複製できます。

![PM7](../pic/pm3.png)

