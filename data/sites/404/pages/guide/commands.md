# コマンド

既定の接頭辞はピリオド（.）です。CommandManagerは接頭辞の後の最初の単語をコマンド名、それ以降を引数として処理します。

## 標準コマンド

| コマンド | 動作 |
|---|---|
| .clickgui | ClickGUIを開く |
| .save | メイン設定を保存 |
| .save config | メイン設定を保存 |
| .config save <name> | 名前付き設定を保存 |
| .config load <name> | 名前付き設定を読み込む |
| .config list | 保存済み設定名を表示 |
| .prefix <symbol> | コマンド接頭辞を変更 |
| .friend list | Friend一覧を表示 |
| .friend add <mcid> | Friendへ追加 |
| .friend remove <mcid> | Friendから削除 |
| .enemy list | Enemy一覧を表示 |
| .enemy add <mcid> | Enemyへ追加 |
| .enemy remove <mcid> | Enemyから削除 |

## 接頭辞の変更

.prefix <symbol> は1～3文字の空白を含まない接頭辞を受け付けます。変更後の接頭辞は404-notfound/command-config.jsonへ保存されます。

## Friend / Enemy

追加時はMinecraftプロフィールからUUIDを取得し、UUIDをキーとして保存します。表示名が変更されても同じUUIDとして識別できます。FriendとEnemyは同じUUIDを同時に保持しないよう、反対側の一覧から削除してから追加します。

## Dev Mode

開発用のDev Modeコマンドは通常コマンド一覧とは別経路で処理されます。開発者向けの任意機能であり、通常の利用では標準コマンドを参照してください。DevModeManagerのソースコメントでは、送信する状態通知はDev ModeのON/OFFに限定し、モジュール状態やチャット、サーバー情報等を送らない設計とされています。

## 入力例

- .config list
- .config save default
- .config load default
- .prefix !
- !clickgui

接頭辞を変更した後は新しい接頭辞でコマンドを実行してください。
