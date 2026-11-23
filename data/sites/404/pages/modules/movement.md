# Movement / 移動

このページは現在のModuleManager登録と対応クラスの説明・Setting定義を基準にしています。Setting欄にはソース内で確認した名前を記載しています。実行時の値範囲や選択肢はゲーム内設定画面を最終的な参照先にしてください。

## モジュール

| 名前 | 機能概要 | 実装状態 |
|---|---|---|
| AirJump | 空中で追加ジャンプを行う | 専用実装 |
| AntiVoid | 奈落への落下を避けるための復帰処理 | 専用実装 |
| AutoJump | 移動中のジャンプを自動化 | 専用実装 |
| AutoWalk | 通常入力またはBaritoneを使った自動移動 | 専用実装 |
| ElytraFly | エリトラ飛行を複数の制御方法で補助 | 専用実装 |
| EntityControl | 操作中の乗り物の移動を補助 | 専用実装 |
| FastStop | 移動キーを離したとき素早く停止 | 専用実装 |
| Fly | 複数の制御モードを持つ飛行移動 | 専用実装 |
| HoleSnap | 近くの安全な穴への移動を補助 | 専用実装 |
| Jesus | 水・溶岩などの液体表面での移動を補助 | 専用実装 |
| LongJump | 通常のジャンプの水平移動距離を拡張 | 専用実装 |
| NoSlow | アイテム使用による移動速度低下を制御 | 専用実装 |
| ReverseStep | 段差から素早く落下して着地 | 専用実装 |
| SafeWalk | ブロック端からの落下を防止 | 専用実装 |
| Speed | 地上・空中の移動速度を調整 | 専用実装 |
| Sprint | 条件に応じてダッシュ状態を維持 | 専用実装 |
| Step | 設定した高さの段差を上る | 専用実装 |
| Velocity | 受け取ったノックバックや速度を調整 | 専用実装 |

## Setting一覧

| モジュール | Setting名 |
|---|---|
| AirJump | Jump Height、Jump Delay、Auto Jump、Only Moving、Ground Check |
| AntiVoid | なし |
| AutoJump | Jump Delay、Only Forward、Only Sprinting、Smart Jump、Jump When Obstacle、Pause In Water |
| AutoWalk | Sprint、Jump、Stop When GUI、Stop When Collision、Stop Baritone On Disable、Stop Baritone When GUI、Auto Start Baritone、Respect Manual Input |
| ElytraFly | Horizontal Speed、Vertical Speed、Boost Speed、Acceleration、Deceleration、Auto Takeoff、Auto Start、Auto Stop、Only While Wearing Elytra、Pause In Water、Pause In Lava、Stop When GUI、Respect Manual Input、No Rotate、Notification、Stop Baritone When GUI、Respect Existing Path、Auto Firework、Obstacle Avoidance、Avoid Distance |
| EntityControl | Horizontal Speed、Vertical Speed、Boost Speed、Acceleration、Deceleration、Only While Riding、Only Controllable Entities、Respect Manual Input、Stop When GUI、Pause In Water、Notification |
| FastStop | なし |
| Fly | Horizontal Speed、Vertical Speed、Boost Speed、Glide Speed、Acceleration、Deceleration、Auto Sprint、Stop When GUI、Only In Air、Pause In Water、Pause In Lava、Respect Manual Input、Notification |
| HoleSnap | Range、Speed、Vertical Range、Bedrock、Obsidian、Mixed、One By One、Two By One、Auto Disable、Only On Ground |
| Jesus | Speed、Vertical Speed、Bounce Strength、Surface Offset、Only While In Fluid、Water、Lava、Dip If Burning、Dip On Fall、Dip Fall Height、Pause When Sneaking、Pause When GUI、Respect Manual Input、Notification |
| LongJump | Power、Burst Initial Speed、Burst Boost Factor、Horizontal Speed、Vertical Speed、Boost Speed、Acceleration、Jump Delay、Max Duration、Only On Ground、On Jump、Auto Disable、Disable On Rubberband、Only Forward、Only Sprinting、Auto Sprint、Preserve Momentum、Reset On Landing、Stop When GUI、Pause In Water、Pause In Lava、Respect Manual Input、Notification |
| NoSlow | Food、Bow、Crossbow、Shield、Potion |
| ReverseStep | Height、Speed |
| SafeWalk | Only Sneaking、Only Ground、Speed、Diagonal、Min Fall Distance |
| Speed | Vanilla Speed、Strafe Speed、Speed Limit、Speed、Ground Speed、Air Speed、Jump Height、Auto Jump、Only On Ground、Preserve Y、Smooth、In Liquids、When Sneaking |
| Sprint | Only Forward、Keep Sprint、While Using、In Air、Sprint While Stationary、Unsprint On Hit |
| Step | Height、Only Ground、Strict、Entity Check、Disable In Water、Disable In Lava |
| Velocity | Horizontal、Vertical、Inverse、Explosions、Push、Liquids |

## Baritone連携

AutoWalkとElytraFlyなど一部の移動機能はBaritone APIを利用する経路を持っています。ビルド時に取得されるBaritone APIはコンパイル用であり、Baritone本体をMODへ同梱するものではありません。連携モードを使用する場合は対応するBaritone環境を確認してください。
