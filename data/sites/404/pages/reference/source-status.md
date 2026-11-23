# ソース確認情報

このWiki初版は、404クライアントのmainブランチを次のコミットで調査して作成しています。

## 参照スナップショット

| 項目 | 値 |
|---|---|
| Repository | 7rn5/404 |
| Branch | main |
| Commit | 3cfe8d0cf4cfcc815811dda05c2730f2fdfb17eb |
| 確認日 | 2026-11-23 |
| Minecraft | 1.21.4 |
| Java source files | 268 |
| API Java files | 16 |
| Client Java files | 252 |

## 登録数

| カテゴリ | 一意な登録数 |
|---|---:|
| Combat | 16 |
| Misc | 9 |
| Render | 30 |
| Movement | 18 |
| Player | 15 |
| Client / HUD | 16 |
| Exploit | 8 |
| World | 6 |
| Chat | 4 |
| AutoDupe仮登録 | 1 |
| 合計 | 123 |

この集計は、同じ表示名が重複した場合にModuleManager.registerが後続登録を無視する動作を考慮しています。HUD側SpeedはMovement Speedと表示名が重複するため除外されます。AutoDupeはReferenceModuleCatalogによる仮登録です。

## 主要な参照ファイル

- src/client/java/notfound/manager/ModuleManager.java：モジュール登録
- src/client/java/notfound/features/module/Module.java：モジュール基底・カテゴリ・Bind Mode
- src/client/java/notfound/features/module/reference/ReferenceModule.java：共通実装
- src/client/java/notfound/features/module/reference/ReferenceModuleCatalog.java：仮登録
- src/client/java/notfound/manager/ConfigManager.java：設定保存・復元
- src/client/java/notfound/manager/HudManager.java：HUD管理
- src/client/java/notfound/command/CommandManager.java：コマンド処理
- src/client/resources/fabric.mod.json：Fabric metadata
- src/client/resources/notfound.mixins.json：Mixin登録
- README.md、docs/ARCHITECTURE.md、docs/DEVELOPMENT.md、docs/module.md：既存ドキュメント
- [ソース構成マップ](#/dev-source-map)：パッケージとディレクトリの用途

## 実装状態の注意

- ModuleManagerに登録されても、全モジュールが専用クラスを持つわけではありません。
- CombatModuleはReferenceModuleを継承するカテゴリ用アダプターです。
- AutoDupeは名前だけの仮登録で、ReferenceModuleの処理分岐に機能本体がありません。
- HUD Speedクラスは存在しますが、重複名により実行時リストから除外されます。
- Setting名はソースに定義された名前を掲載しています。すべての値範囲や選択肢、実機での動作を保証するものではありません。
- Wikiはソースコードの説明であり、すべての機能がMinecraft実機でテスト済みという意味ではありません。

## 更新ルール

404本体のmainが更新されたら、ModuleManagerの登録、Module/ReferenceModuleの処理、各クラスのSetting定義、ConfigManager、Mixin設定を再確認し、参照コミットとWiki内容を更新してください。削除済みモジュールや設定を残さないようにしてください。
