# Chat / チャット

このページは現在のModuleManager登録と対応クラスの説明・Setting定義を基準にしています。Setting欄にはソース内で確認した名前を記載しています。実行時の値範囲や選択肢はゲーム内設定画面を最終的な参照先にしてください。

## モジュール

| 名前 | 機能概要 | 実装状態 |
|---|---|---|
| AntiSpam | 非ASCII文字が過剰な送信メッセージをブロック | 専用実装 |
| ArmorAlert | 装備中の防具が壊れそうなときに通知 | 専用実装 |
| Spammer | シングルプレイのローカルチャット欄に文字列を繰り返し表示 | 専用実装 |
| Timestamp | チャットメッセージへローカル時刻を追加 | 専用実装 |

## Setting一覧

| モジュール | Setting名 |
|---|---|
| AntiSpam | Non-ASCII limit |
| ArmorAlert | Threshold、Head、Chest、Legs、Feet |
| Spammer | Message、Interval |
| Timestamp | Brackets、Color |

## Spammerの動作範囲

ソース説明はシングルプレイのローカルチャット欄での表示です。サーバーへメッセージを自動送信する機能として案内しないでください。
