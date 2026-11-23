# 404-NotFound

404-NotFound は Minecraft Java Edition 1.21.4 向けの Fabric クライアントMODです。このWikiでは導入、基本操作、GUI、設定、コマンド、モジュール、開発構成を案内します。

## はじめに

| 知りたいこと | ページ |
|---|---|
| 初めて導入する | [導入ガイド](#/guide-install) |
| 最初の操作 | [最初の操作](#/guide-first-steps) |
| ClickGUIの操作 | [ClickGUI](#/guide-clickgui) |
| HUDを編集する | [HUD Editor](#/guide-hud) |
| モジュールを探す | [モジュール一覧](#/modules-index) |
| 設定を保存する | [設定と保存](#/guide-config) |
| コマンドを調べる | [コマンド](#/guide-commands) |
| 開発・ビルド | [開発ガイド](#/dev-build) |

## クライアント情報

| 項目 | 内容 |
|---|---|
| Minecraft | Java Edition 1.21.4 |
| Java | 21 |
| Fabric Loader | 開発時0.16.9、metadataは0.16.2以上を要求 |
| Mod ID | notfound |
| 表示名 | 404-NotFound |
| ソース内バージョン | 0.1 |
| ライセンス | MIT |

## モジュールカテゴリ

Combat、Movement、Player、Render、Exploit、World、Misc、Chat、Clientの9カテゴリです。HUD要素もClient内に登録され、HudManagerによって個別に描画されます。

- [Combat / 戦闘](#/module-combat)
- [Movement / 移動](#/module-movement)
- [Player / プレイヤー](#/module-player)
- [Render / 描画](#/module-render)
- [Exploit / 挙動変更](#/module-exploit)
- [World / ワールド](#/module-world)
- [Misc / その他](#/module-misc)
- [Chat / チャット](#/module-chat)
- [Client / HUD](#/module-client-hud)

## このWikiのデータ構造

ページ本文はMarkdown、ページ一覧とナビゲーションはJSON、テーマは専用フォルダのJSONで管理します。ページや文章、テーマを変更するときに表示コードを毎回変更する必要はありません。編集手順はリポジトリのREADMEに記載しています。

## 注意事項

- ソースにクラスや登録名が存在することは、すべての環境での動作保証を意味しません。
- ReferenceModuleを使う共通実装と、機能専用のクラスを区別してください。
- サーバー上での利用は、そのサーバーのルールと利用規約に従ってください。
- 認証情報、個人情報、サーバーアドレスなどを含むローカル設定ファイルを公開リポジトリへアップロードしないでください。
