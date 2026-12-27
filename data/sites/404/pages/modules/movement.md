# Movement Modules

**登録数: 18**

Movementカテゴリは、移動入力・PlayerMoveEvent・TickEvent・PacketEventを使い分けて移動を制御します。MovementControlの優先順位を使うController系Moduleは、同時に複数のModuleが移動ベクトルを書き換えないように所有権を確認します。バニラ衝突判定を維持する方式と、入力・速度・パケットを扱う方式があります。

### AirJump

**機能:** 空中で追加ジャンプを行います。水平速度は直接変更しません。

**処理:** Tickでジャンプ入力、空中状態、遅延、アンチチート状態を確認し、条件を満たすと垂直速度だけを設定します。Auto Jump設定では入力なしでも条件に応じて発動します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/AirJump.java)

### AntiVoid

**機能:** 奈落へ落ちる状況で落下を一時停止します。

**処理:** PlayerMoveEventで落下距離と足元の地面有無を検査し、閾値を超えて支えがなければY移動だけを抑制します。X/Zは通常通りにして戻る余地を残します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/AntiVoid.java)

### AutoJump

**機能:** 移動中にバニラの通常ジャンプを自動入力します。

**処理:** Tickごとに前進入力・スプリント・障害物・水中状態・Cooldownを確認し、通常のJump入力を発生させます。独自の速度や位置パケットは作りません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/AutoJump.java)

### AutoWalk

**機能:** 前進・指定方向への自動歩行、またはBaritoneによる移動を行います。

**処理:** Vanillaモードはキー入力を一時的に保持して歩行・ジャンプを制御し、物理入力があれば優先します。Baritoneモードは自分が開始したGoalだけを追跡し、GUI・ワールド・Player変更時にキーやGoalを解放します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/AutoWalk.java)

### ElytraFly

**機能:** Elytra飛行を視点方向・Baritone・自動航行・複数の制御モードで補助します。

**処理:** TickでElytra装備・耐久・飛行状態を判定し、PlayerMoveEventで速度や高度を調整します。AutoモードはElytraAutoPilotが障害物回避と高度調整を担当し、Baritoneモードは対応環境で既存Goalを利用します。Boost/Control/Creative/Packet/Newなどの計算は内部のElytraGlideModesへ分離されています。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/ElytraFly.java)

### EntityControl

**機能:** 乗っている馬・豚・ボートなどの車両移動を補助します。

**処理:** Tickで現在の車両と操作権限、GUI、物理入力、ロード済みチャンクを確認します。Controlは速度を直接調整し、Boostは目標速度へ補間します。Force Interact使用時は対象の送受信パケットを制御し、Player/World変更時に状態を解除します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/EntityControl.java)

### FastStop

**機能:** 移動キーを離した時に横方向の滑りを止めます。

**処理:** PlayerMoveEventでSELF移動か、横方向速度があるか、物理入力があるかを確認します。入力がなければX/Zだけをゼロにし、Y方向の落下やジャンプ速度は維持します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/FastStop.java)

### Fly

**機能:** 複数の方式でクライアント側の飛行移動を補助します。

**処理:** Tickで飛行可能状態・液体・GUI・Baritoneの移動所有権を確認します。NormalはPlayerMoveEventの移動ベクトルを置き換え、他のモードは速度補間やCreative飛行権限の一時付与を使います。付与した能力とSprint状態は元のPlayerだけに復元します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/Fly.java)

### HoleSnap

**機能:** 近くのBedrock/Obsidianで保護された穴を探し、その穴へ向かって移動します。

**処理:** Tickで範囲内の穴候補を検出し、床・壁・空間のロード状態と安全性を検証して目標を選びます。PlayerMoveEventで段階的に操舵し、到達・無効化・Player変更時は対象と移動制御をリセットします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/HoleSnap.java)

### Jesus

**機能:** 水面や溶岩面での移動をモード別に補助します。

**処理:** Tickで液体接触・スニーク・GUI・他Controllerの所有権を確認し、Legit/Solid/Dolphin/Lava/Trampoline等の状態を管理します。Mixinの衝突調整と一部PacketEventで水面高さ・浮上挙動を補助します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/Jesus.java)

### LongJump

**機能:** 通常ジャンプの水平移動距離をモード別に伸ばします。

**処理:** Tickでジャンプ開始・着地・セットバックを追跡し、PlayerMoveEventまたは速度補間で水平移動を制御します。Vanilla/Burstは移動ベクトル、Normal/Boost/NCP/YPortはTickごとの速度を扱い、途中で所有権が失われた場合はSprint状態を元に戻します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/LongJump.java)

### NoSlow

**機能:** アイテム使用・スニーク・Soul Sand・Cobwebなどによる移動低下を設定別に調整します。

**処理:** Mixinがアイテム種類やブロック種類ごとのバニラ減速係数を照会します。Packetモードは盾使用中に移動パケット前後でUse状態を調整し、2B2TモードはSneak状態を送信します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/NoSlow.java)

### ReverseStep

**機能:** 段差から素早く降り、地面へ早く着地します。

**処理:** PlayerMoveEventで地上・落下可能な段差・移動方向・入力・他Controllerの優先権を検査します。対象の落差がHeight以内なら下向き速度を適用し、サーバーの位置補正後は一定時間処理を控えます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/ReverseStep.java)

### SafeWalk

**機能:** ブロック端から誤って落ちないように移動ベクトルを調整します。

**処理:** PlayerMoveEventの移動方向に対して足元の支持ブロックを確認し、支持がなくなる方向のX/Z移動を段階的に縮めます。速度やPlayerの入力状態によって適用可否を決め、Y速度は基本的に変更しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/SafeWalk.java)

### Speed

**機能:** 地上・空中の移動速度を複数のモードで調整します。

**処理:** Tickでモード状態、入力、地面・液体・Collision・セットバックを確認します。Vanilla/Strafe/Simple/Plusは移動イベントの水平ベクトルを置き換え、Ground/LowHop/Legit系は速度を補間します。必要なTickRateはMovementTimerへ要求し、Resetで必ず解放します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/Speed.java)

### Sprint

**機能:** 有効な移動入力がある時に自動でスプリントを要求します。

**処理:** Tickで前後左右入力、空中、アイテム使用、衝突、飛行、Baritone制御を判定します。モードごとに前進必須条件を変え、Keep SprintやUnsprint On HitはMixin/PacketEventからバニラの停止・攻撃直前処理に介入します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/Sprint.java)

### Step

**機能:** バニラより高い段差を登る処理をモード別に補助します。

**処理:** Tickで段差・液体・Entityの頭上空間・Sneak等を検査します。Vanilla/SmoothはStep Heightを拡張し、Packetは途中座標を分割送信、Plusは高さ設定または位置パケットを使います。使用後のMovementTimer要求は終了時に解放します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/Step.java)

### Velocity

**機能:** 受信KnockbackやExplosionの速度を縮小・変更し、各種押し出しを抑制します。

**処理:** EntityVelocity/Explosionパケットの適用前にVelocity側の処理へ渡し、水平・垂直割合や反転設定を使って速度ベクトルを変換します。PlayerMoveEventではPiston/Shulker等の押し出し、Entity・Block・Fluidの押し出しも設定ごとに処理します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/movement/Velocity.java)
