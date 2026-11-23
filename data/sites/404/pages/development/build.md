# ビルド・開発環境

## 開発要件

| 項目 | 値 |
|---|---|
| Minecraft | 1.21.4 |
| Java | 21 |
| Yarn mappings | 1.21.4+build.4 |
| Fabric Loader | gradle.propertiesでは0.16.9 |
| Fabric Loom | 1.11系 |
| Gradle | 同梱のGradle Wrapper |
| Mod ID | notfound |

## ビルド手順

Linux、macOS、TermuxなどでプロジェクトルートからGradle Wrapperを実行します。

1. 初回はgradlewに実行権限を付与します。
2. Java 21が利用可能であることを確認します。
3. buildタスクを実行します。
4. build/libsとbuild/obfuscatedに成果物が出ているか確認します。

実行コマンド：

    chmod +x ./gradlew
    ./gradlew build

クリーンビルド：

    ./gradlew clean build --no-daemon

## 成果物

| 出力先 | 内容 |
|---|---|
| build/libs/ | 通常のFabric MOD JAR |
| build/obfuscated/ | 難読化済み配布JAR |
| build/mappings/ | 難読化処理の対応表などビルド用出力 |

通常JARと難読化JARを同時にmodsフォルダへ配置しないでください。

## Baritone API

build.gradleではBaritone API 1.13.1を取得し、コンパイル時だけの依存として利用します。これはBaritone本体を実行環境へ同梱するものではありません。

## ソース変更時の確認

- Module名とSetting名は既存設定との互換性を維持します。
- 新規ModuleはModuleManager.init()への登録と重複名を確認します。
- Setting型を追加する場合はSettingSerializerとGUI描画・入力を確認します。
- PacketEvent INBOUNDのスレッドに注意します。
- Mixinを変更したらnotfound.mixins.jsonと対象メソッドを照合します。
- API側からClient実装への依存を追加しません。
- ビルド成功とMinecraft実機での動作確認を区別します。

## 開発用クライアント

READMEではMinecraft ClientのGradle run構成を使うよう案内しています。古いマシン固有のApplication構成ではなく、GradleのrunClientタスクを利用してください。
