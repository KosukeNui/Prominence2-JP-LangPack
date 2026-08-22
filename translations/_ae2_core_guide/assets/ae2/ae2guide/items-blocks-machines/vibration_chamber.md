---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: 火力発電機
  icon: vibration_chamber
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:vibration_chamber
---

# 火力発電機

<BlockImage id="vibration_chamber" p:active="true" scale="8" />

ネットワークへ[エネルギー](../ae2-mechanics/energy.md)を供給する主要な想定手段は<ItemLink id="energy_acceptor" />ですが、
火力発電機は少量から中程度の量のAEを直接発電できます。

デフォルトでは([アップグレード](upgrade_cards.md)無し・デフォルトコンフィグの場合)40 AE/tを発電します。

ネットワークの[エネルギー](../ae2-mechanics/energy.md)貯蔵が満杯になると、火力発電機は燃料を節約するために出力を抑えますが、
完全に停止することはできません。

## 設定

*   火力発電機は、エネルギーをAEまたはE/FEで表示するグローバル設定にアクセスできます。

## アップグレード

火力発電機は以下の[アップグレード](upgrade_cards.md)に対応しています。

*   <ItemLink id="energy_card" />: 発電機の効率を+50%増加させ、最大+150%(基本効率の250%)まで増加します。
*   <ItemLink id="speed_card" />: 発電機の燃焼速度を+50%増加させ、最大+150%(基本出力の250%)まで増加します。

## コンフィグ

火力発電機のプロパティは、.minecraft\フォルダ内のconfigフォルダにあるae2フォルダ内のcommon.jsonで編集できます。

*   baseEnergyPerFuelTickは、火力発電機のアップグレード無しの基本効率を設定します。
*   minEnergyPerGameTickは、発電量の最低値を設定します(ネットワークがエネルギーを必要としない場合でも、発電機は
    常にわずかに燃料を消費します)。
*   maxEnergyPerGameTickは、火力発電機のアップグレード無しの最大出力(および速度)を設定します。

## レシピ

<RecipeFor id="vibration_chamber" />
