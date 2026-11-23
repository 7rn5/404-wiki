# API・イベント

API packageはClient側のモジュールや処理が共有するイベント・設定・コマンドの契約を提供します。

## Setting

Setting基底クラスは名前、説明、初期値、現在値、表示条件などを持ちます。

| 型 | 用途 |
|---|---|
| BoolSetting | ON/OFF |
| SliderSetting | 数値 |
| ColorSetting | ARGB色 |
| EnumSetting | enum候補の選択 |
| KeyBindSetting | キー・マウス割り当て |
| MultiSelectSetting | 複数選択 |
| StringSetting | 文字列 |
| SubSettingsSetting | 子設定のグループ |

Setting名は保存JSON内のキーになります。既存Setting名や意味を変更すると、既存ユーザーの保存値との互換性がなくなる可能性があります。

## Event / Bus

Eventはイベント基底型、BusはGuava EventBusを利用した購読管理です。@Subscribeメソッドを持つModuleは有効化時に登録され、無効化時に解除されます。通常のModuleでonEnableから同じBusへ重複登録しないでください。

## イベント型と発火元

| イベント | 内容 | 主な発火元 |
|---|---|---|
| KeyEvent | キー入力 | KeyboardMixin |
| PacketEvent | パケット送受信 | ClientConnectionMixin |
| PlayerMoveEvent | プレイヤー移動 | PlayerMoveMixin |
| TickEvent | Client Tick | MinecraftClientMixin |
| RenderWorldEvent | ワールド描画コンテキスト | WorldRendererMixin / RenderEventHandler |

RenderWorldEventはClientのRenderContextを含むため、一般的なAPIイベント型ではなくClient側のpackageにあります。

## スレッドに関する注意

PacketEventのINBOUNDはNettyスレッドで発火します。そのスレッドからMinecraftのワールド、Screen、チャットなどを直接変更しないでください。必要な情報をスレッドセーフなキューへ渡し、Client Tick上で処理します。

## Settingの保存

SettingSerializerはBool、Slider、Color、KeyBind、Enum、String、MultiSelectをcodecで保存・復元し、SubSettingsSettingの子設定を再帰的に処理します。新しい型を追加する場合はcodec登録とGUI側の描画・入力処理が必要です。

## Mixin

Mixin設定はsrc/client/resources/notfound.mixins.jsonです。JSON内のpackage prefixはnotfound.mixinで、Java実装はsrc/client/java/notfound/mixinに置きます。対象メソッドを変更した場合はMinecraft 1.21.4のYarn MappingとMixin injection pointを照合してください。
