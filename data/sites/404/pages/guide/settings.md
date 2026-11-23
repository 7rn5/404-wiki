# 設定タイプ

モジュール設定はSettingを基底とするオブジェクトです。Settingは名前、説明、初期値、現在値、表示条件などを持ちます。

## 設定の種類と操作

| 種類 | 操作 |
|---|---|
| Boolean | 行をクリックしてON/OFF |
| Number / Slider | バーをドラッグ。値欄をクリックして数値入力。Enterで確定、Escで取消 |
| Enum | 左クリックで次の候補、右クリックで前の候補 |
| Color | 彩度・明度フィールド、色相バー、Alphaバー、HEX欄 |
| String | クリックして文字列を入力し、Enterで終了 |
| Key Bind | クリック後にキーまたはマウスボタンを押す |
| Multi-select | 展開して項目ごとの選択を切り替える |
| Group | 子設定を展開・折りたたむ |

## 共通操作

- Middle-click：設定を初期値に戻します。
- 設定にカーソルを合わせる：説明、初期値、値の範囲などを表示します。
- 設定ウィンドウのフッター：モジュールのBind、Bind Mode、RESETを操作します。
- Tab / Shift + Tab：テキスト入力・数値入力の次または前の項目へ移動します。

## Number / Slider

値欄をクリックして数値を直接入力します。Enterで確定、Escでキャンセルします。CtrlまたはShiftを押しながらホイールを動かすと1ステップずつ値を調整できます。右クリックで初期値へ戻します。

## Color

カラーピッカーは彩度・明度、色相、Alpha、HEX値で色を編集します。HEXはRRGGBBまたはRRGGBBAA形式です。色見本の左側をクリックすると、ピッカーを開いた時点の色に戻せます。

## String

テキスト欄をクリックして編集します。Ctrl + Vで貼り付け、Ctrl + Cでコピー、Ctrl + Aで全体を選択します。Enterで入力を終了します。

## Key Bind

キー設定をクリックしてからキーまたはマウスボタンを入力します。Escはキャンセル、Delete / Backspaceは割り当て解除です。モジュールのBind ModeはToggle、Hold、Reverse Holdです。

## 開発者向け

新しいSetting型を追加する場合、GUIの描画だけでは不十分です。SettingSerializerに保存codecを追加し、ModuleSettingsPanel側の表示・入力にも対応してください。Setting名は保存JSONのキーとなるため、安易な改名は避けてください。
