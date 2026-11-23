# HUD Editor

HUD Editorはゲーム画面に表示する情報要素の配置と設定を編集する画面です。HUD要素は通常のClickGUIカテゴリ内の機能モジュールとは異なり、HudManagerがHudModuleとして管理・描画します。

## HUD要素

| 要素 | 表示内容 |
|---|---|
| Watermark | クライアント名とバージョン |
| FPS | 現在のフレームレート |
| Ping | サーバーとの遅延 |
| Position | プレイヤー座標 |
| Armor | 防具アイコン、耐久、所持数 |
| Inventory | ホットバー以外のメインインベントリ |
| PotionEffect | 状態効果の名前と残り時間 |
| PlayerView | 自分のプレイヤーの3Dプレビュー |
| DubCounter | 読み込み済みチャンク内のチェスト・コンテナ数 |

HUDカテゴリの **HUD** はHUD全体の表示設定で、Text colorやPlateなどを持ちます。

## HUD共通設定

HudModuleの基底クラスにはScale、Background、BackgroundColor、Border、TextColor、BorderColorなどの共通設定があります。各HUDが利用する項目はそれぞれ異なります。

## 編集・保存

HUD要素の配置とサイズは、通常のモジュール設定とは別にメイン設定のGUI情報として保存されます。HudManagerは有効なHUD要素を更新して描画します。要素ごとの例外を捕捉し、問題のある要素をスキップして他のHUDを描画できる構成です。

## 登録上の注意：Speed

HUD側にSpeedクラスがありますが、MovementカテゴリのSpeedと表示名が重複しています。ModuleManager.registerは同じ表示名を重複登録しないため、現行の登録順ではHUD側Speedは登録されません。ソースにクラスが存在することと、実行時に登録されることを区別してください。
