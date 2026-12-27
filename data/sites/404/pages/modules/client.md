# Client Modules

**登録数: 19**

Clientカテゴリには、ClickGUI・テーマ・HUD編集・表示情報・Discord連携などのクライアント全体機能が含まれます。HUD系はHudManagerが有効Moduleを列挙し、毎フレームのprepareとdrawを分離して描画します。データ更新はTickや必要なイベントで行い、描画中の重い検索を避けます。

### Armor

**機能:** 装備中の防具アイコン・耐久度・所持数をHUDへ表示します。

**処理:** HudModuleのupdate処理で装備枠とインベントリ内の防具数を集計し、draw処理でアイコンや耐久バーを描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Armor.java)

### ClickGUI

**機能:** ModuleのON/OFF・設定変更・カテゴリ表示を行うGUIを管理します。

**処理:** Right ShiftのToggle bindでGUIを開閉し、GUIスケール・色・検索・ツールチップ・アニメーションなどの設定を提供します。Module本体の有効化処理とは独立した画面コントローラーです。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/ClickGui.java)

### Client

**機能:** クライアント全体の一般設定とGUIカラーパレットを管理します。

**処理:** ClickGUI/HUD EditorのColorSettingをテーマのColorSlotへ対応付け、設定変更を即時反映します。旧設定形式からの色移行もサポートし、Anticheatモードの参照Getterを提供します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/Client.java)

### DiscordRPC

**機能:** DiscordのRich Presenceに404のプレイ状態を表示します。

**処理:** Tickで表示内容を組み立て、専用WorkerからDiscord IPCへ接続・Handshake・Activity送信を行います。ModuleをOFFにすると接続世代を無効化し、WorkerとPipeを閉じます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/DiscordRPC.java)

### DubCounter

**機能:** 周囲のチャンクにあるチェスト・ダブルチェスト・Shulker等の数をHUDへ表示します。

**処理:** Tickごとに範囲内のロード済みチャンクを一定数ずつ走査し、BlockEntityを集計します。走査完了時に数値を一括更新し、HudManagerのdrawでテキスト表示します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/DubCounter.java)

### Font

**機能:** クライアント全体でカスタムLexend Decaフォントを有効にします。

**処理:** ログイン画面から利用できるよう、FontManager/描画テキスト処理が有効状態を参照します。モジュールのON/OFFでカスタムフォントの使用を切り替えます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/Font.java)

### MainMenu

**機能:** 404独自タイトル画面の表示・スタイル・アンチエイリアスを制御します。

**処理:** Menu描画側がModuleのStyle・Antialiasing設定を参照します。無効化するとバニラのタイトル画面表示へ戻ります。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/MainMenu.java)

### FPS

**機能:** 現在のフレームレートをHUDへ表示します。

**処理:** TextHudModuleのbuildLinesでFPS情報を文字列へ更新し、色設定とDynamic Colorを反映してHudManagerから描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Fps.java)

### HUDeditor

**機能:** HUD要素を画面上で自由に移動・編集する画面を開きます。

**処理:** KeyBindSettingからHUD Editor Screenを開き、各HudModuleの位置・サイズをプレビューしながら編集します。表示内容の更新と実描画はHudManagerを共有します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/HUDeditor.java)

### HUD

**機能:** HUD全体で使うテキスト色と背景プレート表示を制御します。

**処理:** 静的Getterから共通テキストカラーとPlate設定を提供し、各HudModuleが個別設定より優先する共通スタイルとして利用します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Hud.java)

### Inventory

**機能:** ホットバーを除いたプレイヤーインベントリの内容をHUDへ表示します。

**処理:** HudModuleのupdateで表示対象Stackを取得し、drawでアイコン・Stack Overlayを描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Inventory.java)

### NoNarrator

**機能:** MinecraftのNarrator音声出力を無効にします。

**処理:** Narrator起動・読み上げのMixin判定が有効状態を参照し、音声出力処理を抑制します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/NoNarrator.java)

### Notification

**機能:** Moduleの有効化・無効化通知をチャットに表示するか制御します。

**処理:** Module.setEnableの状態変更後にNotification Moduleの有効状態を確認し、必要な場合だけ切替メッセージを送ります。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/client/Notification.java)

### Ping

**機能:** 接続先サーバーへの現在のPingをHUDへ表示します。

**処理:** TextHudModuleのbuildLinesでNetworkHandlerからPing値を取得し、文字列と色設定を更新します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Ping.java)

### PlayerView

**機能:** ローカルPlayerの3DプレビューをHUDへ表示します。

**処理:** HudModuleのdrawでPlayerモデルを専用MatrixStackへ描画し、サイズとYaw/Pitch回転設定を適用します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/PlayerView.java)

### Position

**機能:** プレイヤーの現在座標をHUDへ表示します。

**処理:** TextHudModuleのbuildLinesでX/Y/Z座標を取得し、小数点表示設定に応じた文字列を生成します。座標値に変化がある時だけ表示用キャッシュを更新します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Position.java)

### PotionEffect

**機能:** 現在のステータス効果と残り時間をHUDへ表示します。

**処理:** buildLinesでActive StatusEffectを列挙し、効果名・レベル・残り時間を整形します。効果一覧のSignatureが変化した時にキャッシュを再構築します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/PotionEffect.java)

### Speed HUD

**機能:** 現在の水平移動速度をブロック毎秒で表示します。

**処理:** Tickごとに前回位置と現在位置のX/Z差を測定し、20Ticks/秒で換算します。移動値を平滑化してTextHudModuleの行へ反映します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Speed.java)

### Watermark

**機能:** クライアント名とバージョンをHUDへ表示します。

**処理:** HudModuleのupdateで表示テキストを構築し、drawで画面上の指定位置へ描画します。バージョン色設定を適用できます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/hud/Watermark.java)
