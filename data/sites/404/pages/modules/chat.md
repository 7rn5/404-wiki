# Chat Modules

**登録数: 5**

Chatカテゴリはチャット送信・受信・装備状態通知を扱います。送信前イベントで内容を検査する機能、Tickで条件を監視する機能、Mixinからローカル表示を加工する機能があります。翻訳は非同期要求を使い、完了後に接続先やModule状態を再確認してから結果を表示・送信します。

### AntiSpam

**機能:** 日本語文字を除く非ASCII文字が多すぎる送信メッセージをブロックします。

**処理:** ChatSendEventでUnicode code point単位に文字数を数えます。ひらがな・カタカナ・漢字・全角/半角形式を除外し、設定閾値を超えた場合はイベントをキャンセルして理由を表示します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/chat/AntiSpam.java)

### ArmorAlert

**機能:** 装備中の防具が壊れそうになった時にチャットで警告します。

**処理:** Tickごとに頭・胴・脚・足スロットの耐久割合を確認し、選択した部位の閾値を下回ると警告します。同じ装備に対する連続通知を避け、装備交換やWorld変更時に監視状態を整理します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/chat/ArmorAlert.java)

### Spammer

**機能:** 設定したメッセージを一定Tick間隔で通常チャットとして送信します。

**処理:** Tickごとに接続状態とCooldownを確認し、改行など無効文字を除去して空でない場合だけsendChatMessageを呼びます。IntervalはTicks単位です。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/chat/Spammer.java)

### Timestamp

**機能:** 受信チャットにローカル時刻を付けて表示します。

**処理:** Timestamp用Mixinがチャット行の表示時にフォーマット・括弧・色のGetterを参照し、表示上の文字列を装飾します。サーバーへメッセージを再送しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/chat/Timestamp.java)

### Translation

**機能:** 受信チャットをローカル翻訳し、`tr`コマンドで送信する文も翻訳します。

**処理:** ChatReceiveEventとTranslationMixinから受信本文を抽出し、Source Mode/Source Language/DM設定を確認して非同期翻訳要求を送ります。完了後はModule状態・Generation・Worldを再確認してHUDへ追記します。送信翻訳は接続Handlerが変わっていないことと文字列の妥当性を確認してから送信します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/chat/Translation.java)
