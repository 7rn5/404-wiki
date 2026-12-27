# Player Modules

**登録数: 18**

Playerカテゴリは、アイテム使用・インベントリ・採掘・視点・プレイヤー状態を補助します。多くはTick単位で条件とCooldownを評価し、インベントリ操作では現在のScreenHandlerとPlayerを確認してから通常のクリック操作を発行します。スロットを一時変更するModuleは、変更を開始したPlayerと元のスロットを記録して復元します。

### AntiAFK

**機能:** 操作がない時に小さなアクションを定期的に行います。

**処理:** Tickごとに物理キー入力を調べ、ユーザーが動いている間は待機タイマーをリセットします。完全にアイドルの時だけ、設定されたジャンプ・スイング・スニーク・移動・回転などを開始し、操作を検出したら即時解除します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AntiAFK.java)

### AutoEat

**機能:** 空腹や体力が低下した時に食料を選び、自動で食べます。

**処理:** TickでHealth/Hunger条件を判定し、食料の満腹度・飽和度・優先順位から候補を選びます。必要ならインベントリからホットバーへ移し、Useキーを保持してInteractionManagerから食事を開始します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoEat.java)

### AutoFish

**機能:** 釣り竿に魚がかかった時に巻き上げ、必要なら再投入します。

**処理:** Tickで釣り竿のBobber状態を見てCatch Delayを待ち、リール操作を実行します。Auto Cast有効時は再投入し、竿の耐久・ホットバースロット・ランダム化した待機時間も管理します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoFish.java)

### AutoNameTag

**機能:** 近くの名前のないMobへ、使用可能なName Tagを使います。

**処理:** Tickで対象LivingEntity・距離・名前・設定ターゲットを検査し、各UUIDへの試行を記録します。必要ならName Tagへスロット変更し、対象へ使用してから元スロットに戻します。WorldChangeEventで試行履歴を消去します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoNameTag.java)

### AutoRespawn

**機能:** 死亡画面が表示された時、自動でリスポーンします。

**処理:** TickでDeathScreenと設定されたDelayを確認し、時間が経過したら死亡画面の通常Respawn操作を呼び出します。任意の死亡メッセージも処理できます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoRespawn.java)

### AutoTool

**機能:** 採掘対象ブロックに最適なホットバーツールを自動選択します。

**処理:** Tickでクロスヘア下のBlockStateを読み、候補ツールがブロックを適切に採掘できるか、エンチャント、採掘速度、耐久を比較します。採掘中のみスロットを切り替え、手動変更・Player変更時は上書きせずに終了します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoTool.java)

### AutoTotem

**機能:** オフハンドにTotem of Undyingを維持します。

**処理:** TickでHealth・Elytra・落下危険度などのSmart条件を評価し、必要ならPlayer自身のInventory ScreenHandlerからTotemを探してオフハンドへ移します。Chest等の別Container画面では操作を行いません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoTotem.java)

### AutoDupe

**機能:** Creativeモードでメインハンドのアイテムスタックを複数のインベントリ枠へコピーします。

**処理:** 有効化後に現在のPlayer・World・ScreenHandlerからコピー計画を作ります。Tickごとに少数のCreative inventory actionを実行し、画面やPlayerが変わったらキューを破棄します。サバイバル用の複製処理ではなく、バニラCreative操作を使用します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AutoDupe.java)

### AntiInteract

**機能:** ブロック操作とEntity操作を個別に制限します。

**処理:** BlockInteractionEvent/EntityInteractionEventに相当するMixin判定から有効状態を問い合わせ、設定された種類の通常操作をキャンセルします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/AntiInteract.java)

### ChestStealer

**機能:** 対応Containerの内容を自分のインベントリへ順次移します。

**処理:** Tickで開いているScreenHandlerがChest/Barrel/Ender Chest/Shulker/Hopper/Dispenser/Dropper等の対象か判定します。Player・World・Handlerの実体を記録し、フィルターとDelayを確認しながら1スタックずつShift-clickします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/ChestStealer.java)

### FastPlace

**機能:** ブロック設置試行間のクライアント側Cooldownを短縮します。

**処理:** ItemUseCooldownEventで手持ちStackが対象か確認し、設定されたDelayを返します。実際の設置可否やサーバーの設置ルールは通常のMinecraft処理に従います。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/FastPlace.java)

### FastUse

**機能:** ブロック以外のアイテム使用間のクライアント側Cooldownを短縮します。

**処理:** ItemUseCooldownEventとMixinが手持ちアイテムを照合し、All/Selected等のモードとDelayに応じて使用待機を変更します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/FastUse.java)

### Freecam

**機能:** Player本体を移動させず、切り離したローカルカメラを操作します。

**処理:** 有効化時にローカルPlayerの姿勢をOtherClientPlayerEntityへコピーし、カメラEntityへ設定します。Tickで物理キー入力からカメラ座標を更新し、本体の移動キー状態を隠します。カメラ移動用のパケットは送信せず、OFF時にカメラとキー状態を戻します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/Freecam.java)

### InventoryTweaks

**機能:** インベントリや対応Containerをソートし、指定アイテムを自動ドロップします。

**処理:** キー入力で対象スロットを集め、Stackの統合・分類順からクリック計画を作成します。Tickごとに少数のクリックを実行し、ScreenHandler・Player・同期IDが変わった場合はキューを破棄します。Auto Dropは画面が開いている間だけ動作します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/InventoryTweaks.java)

### NoRotate

**機能:** サーバーからの回転更新でローカル視点が強制的に回るのを抑えます。

**処理:** ClientPlayNetworkHandlerの位置・回転更新フックで現在のYaw/Pitchを保存し、サーバーパケット適用後に条件を確認して元の視点を戻します。Anticheat条件や他Moduleの回転制御を優先します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/NoRotate.java)

### PacketMine

**機能:** 見た目の手持ちを変えず、サーバー側だけ別のホットバーツールを選択して採掘します。

**処理:** BlockAttackEvent/BlockBreakingEventで対象を捕捉し、最適Pickaxeのスロットを計算します。サーバーへ必要な選択・採掘操作を送り、ローカルの選択スロットと手持ち描画は維持します。対象Player・Worldが変わると採掘セッションを破棄します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/PacketMine.java)

### Refill

**機能:** ホットバーのStackが少なくなった時や空になった時、メインインベントリから補充します。

**処理:** Tickごとに対象ホットバースロットの以前のStackを記憶し、閾値と同一アイテム・Componentの補充元を照合します。GUIが開いていない時だけ通常のInventory clickで補充し、空スロットでも補充元テンプレートを維持します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/Refill.java)

### SpeedMine

**機能:** 既に採掘しているブロックの破壊速度を補助します。

**処理:** Hasteモードは自分が付与したクライアント側Haste効果を追跡し、OFF時に自分の効果だけを解除します。Damageモードは採掘進行度が設定閾値を超えた時に完了処理を促します。採掘対象を自動で探すModuleではありません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/player/SpeedMine.java)
