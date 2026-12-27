# Misc Modules

**登録数: 7**

Miscカテゴリは、接続・サイン入力・ローカルテストEntity・補助アクションなど、戦闘や移動に直接属さない処理をまとめています。

### AutoDisconnect

**機能:** 体力が設定値以下になった時にサーバーから切断します。

**処理:** TickごとにPlayerとWorldの有無を確認し、体力条件を評価します。条件を満たすと一度だけDisconnectUtilを呼び出し、再実行を防ぐためModule自身も無効化します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/AutoDisconnect.java)

### AutoReconnect

**機能:** 切断画面が表示された時、最後に接続していたマルチプレイヤーサーバーへ再接続します。

**処理:** 接続先アドレスとサーバー情報を記録し、DisconnectedScreenを検出したTickで再接続を試みます。再試行Cooldownを持ち、Singleplayerでは接続先記録を消去します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/AutoReconnect.java)

### AutoSign

**機能:** 看板編集画面を開いた時、設定した4行の文字列を入力します。

**処理:** 看板画面を開く処理から各行を取得するMixin連携用のGetterを提供します。入力文字列はModuleの設定から読み出し、サーバーへ送る内容はMinecraft標準の看板編集処理に委ねます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/AutoSign.java)

### FakePlayer

**機能:** ローカルワールドにだけ存在するダミープレイヤーを生成し、Combat系機能のテストに使います。

**処理:** 有効化時に現在のPlayer情報を複製したOtherClientPlayerEntityを生成します。必要なら装備・Potion・防具属性・体力ダメージモデルを適用します。FakePlayerへの攻撃パケットは送信前にキャンセルし、攻撃や爆発をローカルで再現します。サーバー上に実体は生成されません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/FakePlayer.java)

### KillEffect

**機能:** LivingEntityが死亡した位置に小さなパーティクルを表示します。

**処理:** EntityDeathEventを購読し、対象がLivingEntityであることとクライアントスレッド・Worldの有効性を確認してから、死亡位置へParticleを追加します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/KillEffect.java)

### MCC

**機能:** 有効化後に現在の接続先アドレスをチャットへ一度表示します。

**処理:** 有効化状態でTickを受けた際、PlayerとWorldが準備できているかを確認します。Singleplayerならその旨、マルチプレイならサーバーアドレスを表示し、二重表示を防ぐフラグを立てます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/MCC.java)

### NoteBot

**機能:** Note Block Studio形式のNBS楽曲を、周囲のNote Blockを使って再生します。

**処理:** `<ゲームディレクトリ>/404-notfound/songs`から曲を読み込み、音程・楽器に対応するNote Blockを周囲のロード済み範囲から割り当てます。再生前に右クリックで音程を調整し、曲のTickに合わせて左クリックします。サバイバルモードでのみ動作し、ブロック探索・調律・演奏を段階化して進めます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/misc/NoteBot.java)
