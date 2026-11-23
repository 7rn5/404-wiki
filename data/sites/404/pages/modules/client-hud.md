# Client / HUD

このページは現在のModuleManager登録と対応クラスの説明・Setting定義を基準にしています。Setting欄にはソース内で確認した名前を記載しています。実行時の値範囲や選択肢はゲーム内設定画面を最終的な参照先にしてください。

## モジュール

| 名前 | 機能概要 | 実装状態 |
|---|---|---|
| ClickGUI | カテゴリ・モジュールと設定を操作するGUI | 専用実装 |
| Client | クライアント全般の設定とテーマ | 専用実装 |
| DiscordRPC | Discordへ現在のアクティビティを表示 | 専用実装 |
| Font | クライアント全体でLexend Decaフォントを有効化 | 専用実装 |
| Notification | モジュールのON/OFFをチャットで通知 | 専用実装 |
| HUD | HUD全体の表示設定 | HUD専用 |
| HUDeditor | HUD要素の移動・編集 | 専用実装 |
| Armor (HUD) | 防具アイコン・耐久・所持数を表示 | HUD専用 |
| DubCounter | 読み込み済みチャンク内のコンテナ数を表示 | HUD専用 |
| FPS | 現在のフレームレートを表示 | HUD専用 |
| Inventory (HUD) | ホットバー以外のインベントリを表示 | HUD専用 |
| Ping | サーバーとのPingを表示 | HUD専用 |
| PlayerView | 回転可能なプレイヤー3Dプレビュー | HUD専用 |
| Position | プレイヤー座標を表示 | HUD専用 |
| PotionEffect | 状態効果の名前と残り時間を表示 | HUD専用 |
| Watermark | クライアント名とバージョンを表示 | HUD専用 |

## Setting一覧

| モジュール | Setting名 |
|---|---|
| ClickGUI | Pause Game、Scale、Tooltips、Text color、Outline color、Background color、White enabled modules、Panel opacity、Blur strength、Animations、Animation speed、Module count、Search |
| Client | MainMenuAnimation、Show Scrollbar、Top Highlight、ClickGUI Colors、HUD Editor Colors |
| DiscordRPC | ShowServer、ShowCoords |
| Font | なし |
| Notification | なし |
| HUD | Text color、Plate |
| HUDeditor | Keybind |
| Armor (HUD) | DurabilityBar、耐久色設定 |
| DubCounter | Range |
| FPS | DynamicColor、色設定 |
| Inventory (HUD) | なし |
| Ping | DynamicColor、色設定 |
| PlayerView | Size、Rotation、Tilt |
| Position | Decimals |
| PotionEffect | EffectColors、BeneficialColor、HarmfulColor |
| Watermark | VersionColor |

## HUD登録の注意

HUD Speedクラスはソースにありますが、MovementカテゴリのSpeedと表示名が重複します。ModuleManager.registerは同じ表示名を重複登録しないため、現行登録順ではHUD Speedは除外されます。上の16件がClient/HUDの登録済み一覧です。DiscordIPCClient、HudModule、TextHudModule、RatingColorsなどは補助クラスで、独立したモジュール登録名ではありません。
