# World Modules

**登録数: 5**

Worldカテゴリはブロック設置・採掘・トンネル作成・周辺ブロック検索を扱います。Tickで対象ブロックと配置可能性を確認し、操作は通常のInteractionManagerやBaritone APIを使用します。走査系はロード済みチャンクを対象にし、範囲外のチャンクを無理に読み込みません。

### AirPlace

**機能:** クロスヘアがブロックを指していない時、手持ちブロックを到達距離の端へ設置します。

**処理:** TickでSingleplayer・アイテム・クロスヘア・InteractionManagerを確認し、ブロック対象が無い場合だけReach終端の位置に配置リクエストを送ります。マルチプレイでは動作しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/world/AirPlace.java)

### AutoTunnel

**機能:** 前進しながら水平トンネルを掘る、またはBaritoneに掘削ルートを任せます。

**処理:** Autoは前進入力中に前方のトンネル断面を集め、BlockBreakingEventを使って対象を順次採掘します。BaritoneモードはCustom Goalを構築してパス探索を委譲します。BaritoneのGoal APIでは正確な矩形断面は保証されず、Width/Heightは到達判定に使われます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/world/AutoTunnel.java)

### BaseFinder

**機能:** 周囲の収納ブロックを段階的に検索し、拠点候補を見つけます。

**処理:** Tickごとにロード済みチャンクのブロックを範囲・垂直距離で分割走査し、チェスト等の収納ブロック位置を記録します。Scan Intervalを使って再検索を制限します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/world/BaseFinder.java)

### Nuker

**機能:** Reach内の見えているブロックを通常の採掘操作で順番に破壊します。

**処理:** Tickごとに範囲内から最も近い対象ブロックを探し、レイキャストで視線と到達可能性を確認します。通常のAttack/BlockBreaking処理を利用し、採掘完了や対象変更後に次のブロックを選びます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/world/Nuker.java)

### Scaffold

**機能:** プレイヤーの足元にブロックが必要な時、手持ちブロックを配置します。

**処理:** Tickごとに足元の置換可能性・配置面・手持ちBlock・InteractionManagerを確認し、必要な場合だけ通常のブロック配置処理を行います。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/world/Scaffold.java)
