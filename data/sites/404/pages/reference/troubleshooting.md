# トラブルシューティング

## MODがロードされない

- Minecraftが1.21.4か確認します。
- Java 21が使われているか確認します。
- Fabric Loaderのバージョンを確認します。
- modsフォルダに404-NotFoundの古いJARが複数ないか確認します。
- 起動ログで依存関係やMixinのエラーを探します。

## ClickGUIが開かない

- 初期キーRight Shiftを確認します。
- 他のScreenが開いていないか確認します。
- キーバインドを変更した場合はClientカテゴリのClickGUI設定を確認します。
- コマンド接頭辞を変更していないか確認し、現在の接頭辞でclickguiを実行します。

## 設定が初期化された

- 404-notfound/main/modules.jsonが存在するか確認します。
- modules.json.corruptが作成されていないか確認します。
- JSONを直接編集した場合は構文とSetting名を確認します。
- 古い設定を戻す場合は先に404-notfoundフォルダ全体をバックアップします。

## フォント・ロゴ・GUIが表示されない

- 古いJARがmodsフォルダに残っていないか確認します。
- 起動ログで実際にロードされたMODを確認します。
- Mod Menuなど任意MODを含む場合は、追加したMODを一つずつ外して原因を切り分けます。
- リソースパス、font JSON、shader JSON、textureのパスを確認します。

## ビルドに失敗する

最初に失敗したGradleタスクと、その直前のエラー行を確認します。Task validation errorとJava compile errorは別の問題です。まずクリーンビルドを試します。

    ./gradlew clean build --no-daemon

特定タスクだけが失敗する場合は、そのタスクが参照するgeneratedディレクトリを生成するタスクへの依存関係も確認します。

## 黒画面・描画されない

- latest.logまたはCrash Reportの最初の例外を確認します。
- BufferBuilderが空のまま描画されていないか確認します。
- Framebufferのclear/resize、RenderLayer、頂点形式、描画後の状態復元を確認します。
- ワールド描画とGUI描画のフックを区別して調べます。

## ログを共有する場合

latest.logやCrash Reportを共有する前に、ユーザー名、ローカルパス、サーバーアドレス、認証情報などが含まれていないか確認してください。不要な個人情報は伏せてください。
