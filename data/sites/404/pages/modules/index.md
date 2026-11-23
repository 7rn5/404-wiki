# モジュール一覧

このページはmainブランチのModuleManager登録とReferenceModuleCatalogを基準にしています。登録名だけで機能の完成度を判断せず、実装状態も確認してください。

## カテゴリ一覧

| カテゴリ | 登録数 | 内容 |
|---|---:|---|
| Combat | 16 | 戦闘操作 |
| Misc | 9 | その他の補助 |
| Render | 30 | 描画・表示 |
| Movement | 18 | 移動 |
| Player | 15 | プレイヤー操作・インベントリ |
| Client / HUD | 16 | クライアントGUIとHUD |
| Exploit | 8 | クライアント挙動の変更 |
| World | 6 | ワールド操作 |
| Chat | 4 | チャット |
| 仮登録 | 1 | AutoDupe |
| 合計 | 123 | 重複名を除外した一意な登録数 |

## 実装状態の見方

- **専用実装**：モジュール専用Javaクラスに処理が存在します。
- **共通実装**：ReferenceModuleの共通クラスがモジュール名で処理を分岐します。
- **HUD専用**：HudModule系のクラスで画面表示を行います。
- **仮登録**：名前を登録しますが、現行の共通処理に機能本体がありません。

## カテゴリ別ページ

- [Combat / 戦闘](#/module-combat)
- [Movement / 移動](#/module-movement)
- [Player / プレイヤー](#/module-player)
- [Render / 描画](#/module-render)
- [Exploit / 挙動変更](#/module-exploit)
- [World / ワールド](#/module-world)
- [Misc / その他](#/module-misc)
- [Chat / チャット](#/module-chat)
- [Client / HUD](#/module-client-hud)

## 登録処理の補足

ModuleManager.registerは、すでに同じ表示名が登録されている場合に後続の登録を無視します。HUD Speedクラスはソースにありますが、Movement Speedと名前が重複するため、現行登録順では登録されません。

AutoDupeはReferenceModuleCatalogが追加する仮登録です。ReferenceModuleの処理分岐にはAutoDupeの機能本体がありません。
