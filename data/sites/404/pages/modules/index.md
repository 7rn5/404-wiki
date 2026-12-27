# 404 Module Catalog

## 収録範囲

このカタログは、ソースの `ModuleManager.init()` が登録している**全147 Module**を対象にしています。補助クラス、共通ユーティリティ、Moduleに登録されない内部クラスは一覧に含めていません。

各ページには、Moduleごとに次の情報を記載しています。

- **機能:** ゲーム内で何をするModuleか
- **処理:** Tick・Render・Packet・Mixin・Inventory操作など、どこで何を確認し、どのように処理するか
- **ソースコード:** 対応する実装ファイルへのリンク

## カテゴリ別一覧

| カテゴリ | 登録数 | 主な役割 |
|---|---:|---|
| [Combat](#/modules-combat) | 16 | ターゲット選択、攻撃、防具、ブロック設置 |
| [Player](#/modules-player) | 18 | インベントリ、アイテム使用、採掘、視点 |
| [Movement](#/modules-movement) | 18 | 移動入力、速度、ジャンプ、飛行 |
| [Render](#/modules-render) | 52 | Entity・World・HUD・環境描画 |
| [World](#/modules-world) | 5 | ブロック探索、採掘、設置 |
| [Exploit](#/modules-exploit) | 7 | Packet、衝突、Tickへの介入 |
| [Misc](#/modules-misc) | 7 | 接続管理、FakePlayer、NoteBot |
| [Chat](#/modules-chat) | 5 | チャット、翻訳、通知 |
| [Client](#/modules-client) | 19 | GUI、HUD、テーマ、Discord連携 |
| **合計** | **147** | |

## 処理方式の読み方

404のModuleは共通のModuleライフサイクルを持ちます。有効化時に必要なEvent購読や初期化を行い、無効化時に入力・Timer・キャッシュ・一時状態を解放します。

| 処理方式 | 役割 |
|---|---|
| TickEvent | 毎Tickの条件確認、対象選択、Cooldown、状態遷移 |
| PlayerMoveEvent | バニラの移動ベクトルを変更・制限 |
| RenderWorldEvent / RenderHudEvent | キャッシュ済み情報のワールド・HUD描画 |
| PacketEvent | 送受信パケットの確認、変更、キャンセル |
| その他のEvent | BlockAttack、BlockUpdate、EntityAdded/Removed、Chatなどの発生時処理 |
| Mixin | バニラに専用Eventがない描画・入力・衝突・アイテム使用などへの限定的な接続 |

Eventを購読するModuleは有効化中だけ登録されます。ワールドやPlayerが切り替わった場合は、前のセッションに属するターゲット・スロット・キュー・描画キャッシュなどを破棄する実装を採用しています。

## 注意

Moduleの動作は、Minecraft 1.21.4のクライアント側処理、サーバー側の検証、接続先サーバーのルールに影響されます。クライアント側で表示やパケットを変更しても、サーバーが受理することを保証するものではありません。
