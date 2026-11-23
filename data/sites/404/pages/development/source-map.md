# ソース構成マップ

このページは404の現在のmainブランチのディレクトリ構成を、役割ごとに整理したものです。APIとClientは別ソースルートですが、同じmain SourceSetでコンパイルされます。

## APIソース

| ディレクトリ | 主な責務 |
|---|---|
| src/api/java/notfound/api/command/ | Commandインターフェースなどコマンド契約 |
| src/api/java/notfound/api/event/ | Event基底型・Busなどイベント基盤 |
| src/api/java/notfound/api/event/client/ | Clientイベント |
| src/api/java/notfound/api/event/packet/ | Packet送受信イベント |
| src/api/java/notfound/api/event/player/ | プレイヤー移動イベント |
| src/api/java/notfound/api/event/world/ | Tick・World関連イベント |
| src/api/java/notfound/api/settings/ | Setting基底型 |
| src/api/java/notfound/api/settings/impl/ | Bool、Slider、Color、Enum、KeyBind、MultiSelect、String、Group |

## Clientソース

| ディレクトリ | 主な責務 |
|---|---|
| src/client/java/notfound/client/ | クライアント初期化補助 |
| src/client/java/notfound/client/event/ | Clientイベントハンドラー |
| src/client/java/notfound/client/event/render/ | 描画イベント処理 |
| src/client/java/notfound/command/ | コマンド管理 |
| src/client/java/notfound/command/impl/ | 個々のコマンド実装 |
| src/client/java/notfound/dev/ | Dev Modeの設定・状態 |
| src/client/java/notfound/features/gui/ | GUI共通部品 |
| src/client/java/notfound/features/gui/background/ | GUI背景描画 |
| src/client/java/notfound/features/gui/clickgui/ | ClickGUI本体 |
| src/client/java/notfound/features/gui/clickgui/animation/ | ClickGUIアニメーション |
| src/client/java/notfound/features/gui/clickgui/component/ | ClickGUIコンポーネント |
| src/client/java/notfound/features/gui/hud/ | HUD Editor |
| src/client/java/notfound/features/gui/ink/ | タイトル画面のInk背景 |
| src/client/java/notfound/features/gui/loading/ | ロード画面 |
| src/client/java/notfound/features/gui/util/ | GUI描画・入力ユーティリティ |
| src/client/java/notfound/features/module/ | Module基底クラス |
| src/client/java/notfound/features/module/chat/ | Chatカテゴリの専用Module |
| src/client/java/notfound/features/module/client/ | ClickGUI、Client、Font等 |
| src/client/java/notfound/features/module/combat/ | Combat用アダプター・専用Module |
| src/client/java/notfound/features/module/exploit/ | Exploitカテゴリ |
| src/client/java/notfound/features/module/hud/ | HUD表示Module |
| src/client/java/notfound/features/module/misc/ | Miscカテゴリ |
| src/client/java/notfound/features/module/movement/ | Movementカテゴリ |
| src/client/java/notfound/features/module/player/ | Playerカテゴリ |
| src/client/java/notfound/features/module/reference/ | ReferenceModule共通実装・仮登録カタログ |
| src/client/java/notfound/features/module/render/ | Renderカテゴリ |
| src/client/java/notfound/features/module/world/ | Worldカテゴリ |
| src/client/java/notfound/manager/ | Module、Config、HUD、Social等のManager |
| src/client/java/notfound/manager/config/ | モジュール設定の読み書き・シリアライズ |
| src/client/java/notfound/mixin/ | MinecraftクラスへのMixin |
| src/client/java/notfound/render/ | 2D・3D描画、描画コンテキスト、バッチ処理 |
| src/client/java/notfound/security/ | 認証・UIDなどの保護関連処理 |
| src/client/java/notfound/util/ | 汎用ユーティリティ |
| src/client/java/notfound/util/layout/ | GUIレイアウト関連 |

## リソース

src/client/resources/以下にFabric metadata、Mixin設定、テクスチャ、フォント、シェーダーなどがあります。ファイル名や登録名を変更するときはfabric.mod.json、notfound.mixins.json、リソースの参照元を合わせて確認します。

## 主な調査入口

| 目的 | 最初に読むファイル |
|---|---|
| MOD初期化 | src/client/java/notfound/NotFound.java |
| Module登録 | src/client/java/notfound/manager/ModuleManager.java |
| Moduleの共通仕様 | src/client/java/notfound/features/module/Module.java |
| Reference共通実装 | src/client/java/notfound/features/module/reference/ReferenceModule.java |
| 仮登録一覧 | src/client/java/notfound/features/module/reference/ReferenceModuleCatalog.java |
| 設定の保存 | src/client/java/notfound/manager/ConfigManager.java |
| HUD描画 | src/client/java/notfound/manager/HudManager.java |
| コマンド | src/client/java/notfound/command/CommandManager.java |
| Mixin一覧 | src/client/resources/notfound.mixins.json |

## ソース確認時の原則

ディレクトリ名から機能を推測せず、ModuleManager登録、クラスの実装、イベント購読、Mixinの対象メソッド、Setting定義を合わせて確認します。共通実装や仮登録は専用Moduleの実装と区別してください。
