# アーキテクチャ

404のJavaソースはAPIとClientの2つのソースルートに分けられています。ただし別々のGradleプロジェクトや別MOD JARではありません。Gradleのmain SourceSetが両方をまとめてコンパイルします。

## ソース構成

| パス | 責務 |
|---|---|
| src/api/java/notfound/api/ | Setting、Event、Bus、Commandなどの共有契約 |
| src/client/java/notfound/ | Fabric entrypoint、Module、CommandManager、GUI、描画、Manager、Mixin、security、utility |
| src/client/resources/ | Fabric metadata、Mixin設定、font、shader、texture |

## 主要クラス

| クラス | 役割 |
|---|---|
| notfound.NotFound | Fabricの初期化入口 |
| features.module.Module | モジュールの基底クラス |
| manager.ModuleManager | モジュールの登録・検索・キー入力処理 |
| manager.ConfigManager | 設定ファイルの読み込み・保存を統括 |
| manager.HudManager | HUDモジュールの管理と描画 |
| manager.SocialManager | Friend / Enemyの管理 |
| command.CommandManager | コマンド接頭辞・登録・ディスパッチ |
| dev.DevModeManager | 開発モードのローカル設定と状態通知 |
| render.RenderContext | 描画処理が使う共通コンテキスト |
| render.RenderManager | 描画処理の管理 |
| features.gui.GuiTheme | ClickGUIとHUD Editorのテーマ |

## 初期化フロー

1. FabricからNotFoundの初期化メソッドが呼ばれます。
2. 通常初期化で認証処理・起動ログを実行します。
3. Client初期化時にMinecraftClientを取得し、Managerを生成します。
4. ModuleManagerがモジュールを登録します。
5. ConfigManagerが既存設定を読み込み、モジュール状態を復元します。
6. SocialManager、CommandManager、DevModeManagerなどを初期化します。
7. Mixinとイベント発火元を通じてMinecraftのTick、入力、パケット、描画へ接続します。

## APIとClientの境界

API側はClient実装パッケージをimportしないことを原則とします。ただしPacketEventやPlayerMoveEventなどはMinecraftの型を使うため、Minecraft非依存の汎用Javaライブラリではありません。404のClient機能向け契約です。

ModuleはMinecraft、ConfigManager、通知、DevMode、Busなどに依存するためClient側に置かれます。RenderWorldEventもClient側のRenderContextを公開するためClient packageにあります。

## モジュール登録

ModuleManager.init()がカテゴリごとにモジュールを登録します。ModuleManager.register()は同じ表示名がすでに存在する場合、後続のモジュールを無視します。HUDモジュールもModuleManagerのリストに含まれますが、HudManagerがHudModule型を抽出して専用に描画します。

ReferenceModuleCatalogは専用クラスへ移行していない名前の一部を仮登録する仕組みです。登録名が存在するだけで機能が完成していると判断してはいけません。

## 描画構成

- Render2D：2D描画のヘルパー。
- Render3D：3D描画のヘルパー。
- RenderContext：描画コンテキスト。
- RenderManager：描画処理の管理。
- WorldBatch：ワールド描画のバッチ処理。
- HudManager：有効なHUD要素の更新と描画。

Minecraftの描画APIやGL状態を直接扱う際は、フレームバッファ、BufferBuilder、RenderLayer、GL状態の復元、flush順を確認してください。

## Mixinとリソース

Mixinはsrc/client/resources/notfound.mixins.jsonで登録され、実装はsrc/client/java/notfound/mixin/に置かれます。package prefixはnotfound.mixinです。クラス名を変える場合はMixin設定も一致させます。フォント、シェーダー、テクスチャはsrc/client/resources/assets/以下に配置します。
