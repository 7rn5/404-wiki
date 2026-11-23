# 導入ガイド

404-NotFoundはMinecraft Java Edition 1.21.4向けのFabricクライアントMODです。導入前にMinecraft本体、Java、Fabric Loaderのバージョンを確認してください。

## 必要な環境

| 項目 | バージョン |
|---|---|
| Minecraft | Java Edition 1.21.4 |
| Java Runtime | Java 21 |
| Fabric Loader | Minecraft 1.21.4対応版 |
| 開発時のLoader | 0.16.9 |
| MOD metadata | fabricloader 0.16.2以上を要求 |

## インストールの流れ

1. Minecraft Java Edition 1.21.4を一度起動し、ゲームディレクトリを作成します。
2. Java 21が起動環境で使われていることを確認します。
3. Minecraft 1.21.4対応のFabric Loaderをインストールします。
4. 404-NotFoundの1.21.4向けJARをmodsフォルダへ配置します。
5. Fabricプロファイルからゲームを起動します。
6. 起動ログで404-NotFoundがロードされたことを確認します。

## JARの種類

開発リポジトリでは、通常JARと難読化済み配布JARを別々の場所へ出力します。

| 種類 | 出力先 | 用途 |
|---|---|---|
| 通常JAR | build/libs/ | 開発・通常テスト |
| 難読化JAR | build/obfuscated/ | 保護された配布用 |

同じMODの古いJARや通常JARを複数modsフォルダに残さないでください。テスト時は古い404-NotFoundのJARを取り除き、使用するファイルを1つにしてください。

## Baritone連携

ビルド時にBaritone API 1.13.1をコンパイル用依存として取得します。これはBaritone本体をMODに同梱することを意味しません。Baritoneを利用するモードでは、対応するBaritone MODがゲーム環境に必要になる場合があります。

## 起動できない場合

Minecraft、Java、Fabric Loaderのバージョンを確認し、modsフォルダに同じMODが重複していないか確認してください。問題が続く場合は[トラブルシューティング](#/reference-troubleshooting)を参照してください。
