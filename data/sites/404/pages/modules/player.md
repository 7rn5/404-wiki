# Player / プレイヤー

このページは現在のModuleManager登録と対応クラスの説明・Setting定義を基準にしています。Setting欄にはソース内で確認した名前を記載しています。実行時の値範囲や選択肢はゲーム内設定画面を最終的な参照先にしてください。

## モジュール

| 名前 | 機能概要 | 実装状態 |
|---|---|---|
| AntiAFK | 一定間隔で小さな動作を行う | 専用実装 |
| AutoEat | 空腹や体力に応じて食料使用を補助 | 専用実装 |
| AutoFish | 釣り上げを検知して釣り操作を補助 | 専用実装 |
| AutoNameTag | 名前のない近くのMobへの名札使用を補助 | 専用実装 |
| AutoRespawn | 死亡後のリスポーン操作を自動化 | 専用実装 |
| AutoTool | 対象ブロックに適したホットバーツールを選択 | 専用実装 |
| AutoTotem | トーテムをオフハンドへ移動 | 専用実装 |
| ChestStealer | コンテナ内アイテムのインベントリへの移動を補助 | 専用実装 |
| FastPlace | ブロック設置試行のクライアント側待機を変更 | 専用実装 |
| FastUse | ブロック以外のアイテム使用待機を変更 | 専用実装 |
| Freecam | プレイヤー本体と分離したローカルカメラ | 専用実装 |
| InventoryTweaks | インベントリ整理や指定アイテムのドロップを補助 | 専用実装 |
| PacketMine | クリック対象ブロックの採掘を補助 | 専用実装 |
| Refill | ホットバーの少ないスタックを補充 | 専用実装 |
| SpeedMine | ブロック採掘速度を補助 | 専用実装 |
| AutoDupe | 複製関連の機能を想定した名前だけの仮登録。機能処理は存在しません | 仮登録 |

## 仮登録

AutoDupeはReferenceModuleCatalogがPlayerカテゴリへ追加する仮登録です。ReferenceModuleの処理分岐にAutoDupeの動作は存在せず、機能として利用できる実装ではありません。

## Setting一覧

| モジュール | Setting名 |
|---|---|
| AntiAFK | Interval、Randomize、Jump、Swing、Sneak、Strafe、Spin、Spin Speed、Chat、Message |
| AutoEat | Hunger、Health、Search Inventory、Blacklist |
| AutoFish | Auto Cast、Auto Switch、Anti Break、Catch Delay、Cast Delay、Variance |
| AutoNameTag | Range、Delay、Require Name、Auto Switch |
| AutoRespawn | Delay、Death Position |
| AutoTool | Silk Ender Chest、Anti Break、Anti Break %、Only While Mining、Switch Back、Switch Delay |
| AutoTotem | Delay、Health、Elytra、Fall |
| ChestStealer | Delay、Random Delay、Open Delay、Auto Close、Items |
| FastPlace | Delay |
| FastUse | Items、Delay |
| Freecam | Speed、Block Interaction、Toggle On Damage、Toggle On Death |
| InventoryTweaks | Sort、Require Ctrl、Include Hotbar、Merge Stacks、Clicks Per Tick、Auto Drop、Drop Items、Drop From Hotbar、Drop Delay |
| PacketMine | なし |
| Refill | Threshold、Delay、Refill Empty、Unstackable、Offhand |
| SpeedMine | Haste Level、Threshold、Remove Delay |

## 注意

PacketMineなどパケット連携を含む機能は、サーバー側の検証やルールによって結果が異なります。クライアント側の表示・操作がサーバー側で受理されることを保証しません。
