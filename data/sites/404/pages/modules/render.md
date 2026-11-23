# Render / 描画

このページは現在のModuleManager登録と対応クラスの説明・Setting定義を基準にしています。Setting欄にはソース内で確認した名前を記載しています。実行時の値範囲や選択肢はゲーム内設定画面を最終的な参照先にしてください。

## モジュール

| 名前 | 機能概要 | 実装状態 |
|---|---|---|
| Ambience | クライアント側の空・時間の雰囲気を変更 | 専用実装 |
| Blur | GUIパネル背後にGaussian Blurを描画 | 専用実装 |
| BreakHighlight | 対象ブロックや採掘進捗を強調表示 | 専用実装 |
| Cape | プレイヤーへカスタムケープを表示 | 専用実装 |
| Chams | エンティティを色付きで描画 | 専用実装 |
| ChunkBorders | チャンク境界を表示 | 専用実装 |
| ESP | エンティティやアイテムを枠・塗り・線で強調 | 専用実装 |
| Fullbright | クライアント側の明るさを引き上げる | 専用実装 |
| Hitbox | エンティティの当たり判定表示を変更 | 専用実装 |
| HoleESP | 穴の種類や安全性を強調 | 専用実装 |
| ItemShader | アイテムへ色付き描画効果 | 専用実装 |
| LogoutSpot | ログアウトしたプレイヤーの最終位置を表示 | 専用実装 |
| NameTag | プレイヤー上に情報ラベルを表示 | 専用実装 |
| NoHurtCam | ダメージ時のカメラ揺れを抑制 | 専用実装 |
| NoRender | 選択した一人称オーバーレイを非表示 | 専用実装 |
| PhaseESP | ブロックと交差しているエンティティを強調 | 専用実装 |
| Skeleton | エンティティの簡易スケルトン表示 | 専用実装 |
| SkyColor | クライアント側の空色を変更 | 専用実装 |
| StorageESP | 周辺の保管ブロックを強調 | 専用実装 |
| TimeChanger | クライアント側のワールド時刻を変更 | 専用実装 |
| Tooltips | アイテムツールチップに追加情報を表示 | 専用実装 |
| Tracer | 対象エンティティへの線を描画 | 専用実装 |
| Trajectories | 飛翔物の推定軌道を描画 | 専用実装 |
| TunnelESP | トンネル状空間を強調 | 専用実装 |
| ViewClip | 三人称カメラのブロック衝突を調整 | 専用実装 |
| ViewModel | 一人称の手持ちアイテム位置・角度を変更 | 専用実装 |
| VoidESP | プレイヤー下方の空洞を表示 | 専用実装 |
| WeatherChanger | クライアント側の雨・雷表示を変更 | 専用実装 |
| Xray | 指定鉱石を見つけやすく表示 | 専用実装 |
| Zoom | カメラの視野角を調整 | 専用実装 |

## Setting一覧

| モジュール | Setting名 |
|---|---|
| Ambience | Time |
| Blur | Strength |
| BreakHighlight | Outline、Fill、Progress、Through Walls、Color、Progress Start、Progress End、Fill Alpha、Line Width |
| Cape | Custom Cape File |
| Chams | Players、Mobs、Self、Through Walls、Tint、Color、Range |
| ChunkBorders | Chunk Radius、Sections、Grid、Grid Spacing、Through Walls、Color、Neighbour Color、Grid Color、Line Width |
| ESP | Box ESP、Filled ESP、Tracer ESP、Players、Hostile Mobs、Passive Mobs、Animals、Items、ESP Color、Fill Color、Tracer Color、Line Width、Fill Alpha、Render Distance |
| Fullbright | Brightness |
| Hitbox | なし |
| HoleESP | Range、Bedrock、Safe、Unsafe、Fill、Fill Alpha、Height、Through Walls、Bedrock Color、Safe Color、Unsafe Color、Line Width |
| ItemShader | Through Walls、Tint、Color、Range |
| LogoutSpot | Fill、Fill Alpha、Label、Color、Line Width |
| NameTag | Health、Ping、Distance、Invisible、Background、Name Color、Background Color、Range |
| NoHurtCam | なし |
| NoRender | Fire、Water、Blocks、Totem、Portal、Nausea、Vignette、Boss Bar |
| PhaseESP | Range、Players Only、Self、Fill、Color、Fill Alpha、Line Width |
| Skeleton | Range、Players、Humanoid Mobs、Self、Player Color、Mob Color、Line Width |
| SkyColor | Color |
| StorageESP | Range、Chests、Trapped Chests、Ender Chests、Shulker Boxes、Barrels、Hoppers、Furnaces、Dispensers、Fill、Fill Alpha、各種Color、Line Width |
| TimeChanger | Time |
| Tooltips | Item ID、Durability、Repair Cost、Stack Size |
| Tracer | Range、Players、Mobs、Items、Player Color、Mob Color、Item Color、Distance Fade、Line Width |
| Trajectories | Range、Held Item、In Flight、Landing、Through Walls、Color、Other Color、Entity Hit Color、Line Width |
| TunnelESP | Range、Full Height、Fill、Fill Alpha、Through Walls、Color、Line Width |
| ViewClip | Distance |
| ViewModel | Scale、X、Y、Z、Rotate X、Rotate Y、Rotate Z |
| VoidESP | Range、Fill、Fill Alpha、Through Walls、Color、Line Width |
| WeatherChanger | Clear Rain、Clear Thunder |
| Xray | Range、鉱石別ON/OFF、Fill、Fill Alpha、Line Width |
| Zoom | Zoom、Smooth、Speed |
