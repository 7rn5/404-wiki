# Combat / 戦闘

このページは現在のModuleManager登録と対応クラスの説明・Setting定義を基準にしています。Setting欄にはソース内で確認した名前を記載しています。実行時の値範囲や選択肢はゲーム内設定画面を最終的な参照先にしてください。

## モジュール

| 名前 | 機能概要 | 実装状態 |
|---|---|---|
| AimAssist | 周囲のプレイヤーへカメラ照準を補助 | 専用実装 |
| AutoClicker | 攻撃キーを押している間に攻撃入力を繰り返す | 専用実装 |
| AutoCrystal | エンドクリスタルの設置・破壊を管理 | 専用実装 |
| TriggerBot | 照準下の有効な対象を検知して攻撃する | 専用実装 |
| Anchor | リスポーンアンカーを利用する戦闘操作を補助 | 共通実装 |
| Aura | 周囲の対象への攻撃を補助 | 共通実装 |
| AutoArmor | 防具の装備を補助 | 共通実装 |
| AutoLog | 指定した体力条件で接続を切断 | 共通実装 |
| AutoMine | 対象ブロックの採掘を補助 | 共通実装 |
| AutoTrap | 対象の周囲へのブロック設置を補助 | 共通実装 |
| Blocker | 防御・ブロック操作を補助 | 共通実装 |
| Critical | クリティカル攻撃のタイミングを補助 | 共通実装 |
| Offhand | オフハンドのアイテム管理を補助 | 共通実装 |
| Pusher | 近くのプレイヤーへの押し出し処理 | 共通実装 |
| SelfFill | プレイヤーの足元へのブロック設置を補助 | 共通実装 |
| WebAura | 対象周辺へのクモの巣設置を補助 | 共通実装 |

## Setting一覧

| モジュール | Setting名 |
|---|---|
| AimAssist | Range、FOV、Smoothness |
| AutoClicker | CPS |
| AutoCrystal | Place、Break、Place Range、Break Range、Target Range、Place Delay、Break Delay、Min Damage、Max Self Damage、Anti Suicide、Face Place Health、Auto Switch、Pause On Use、Rotate、Render、Color |
| TriggerBot | Delay |
| Anchor | Range |
| Aura | Range |
| AutoArmor | なし |
| AutoLog | Health |
| AutoMine | Range |
| AutoTrap | Range |
| Blocker | Range |
| Critical | なし |
| Offhand | なし |
| Pusher | Range |
| SelfFill | なし |
| WebAura | Range |

## 共通実装

Anchor、Aura、AutoArmor、AutoLog、AutoMine、AutoTrap、Blocker、Critical、Offhand、Pusher、SelfFill、WebAuraはCombatModuleを通じてReferenceModuleを継承します。CombatModuleはカテゴリ登録用のアダプターです。機能処理はReferenceModuleの名前別処理にあります。AimAssist、AutoClicker、AutoCrystal、TriggerBotは個別クラスを持ちます。
