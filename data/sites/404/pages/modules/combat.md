# Combat Modules

**登録数: 16**

Combatカテゴリは、対象の選定、攻撃、装備・オフハンド管理、ブロック設置などを担当します。多くはクライアントTickで条件を評価し、MinecraftのInteractionManagerや既存のCombatUtilを通じて操作します。ターゲットが存在しない場合、範囲外、画面表示中、死亡中、インベントリ操作不可などの条件では処理を中止します。

### AimAssist

**機能:** 近くのプレイヤーへ視点を滑らかに合わせます。攻撃自体は行いません。

**処理:** Tickごとに生存中・非Spectator・フレンド以外のプレイヤーを検索し、距離と水平FOVで絞り込みます。最も近い対象の中心方向を求め、Smoothness設定に応じてYaw/Pitchを少しずつ補正します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AimAssist.java)

### Anchor

**機能:** Respawn Anchorを使った設置・チャージ・起爆を段階的に行います。

**処理:** Tickごとのステージ管理で対象選択、設置、Glowstoneによるチャージ、別アイテムでの起爆を順番に処理します。各段階で設置可能位置、ターゲットへの推定ダメージ、自分へのダメージ上限を再確認し、危険な場合はステージを破棄します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/Anchor.java)

### Aura

**機能:** 範囲内の敵プレイヤーを自動攻撃します。

**処理:** Tickごとに候補を距離・フレンド・視線・設定したTarget優先順位で選び、Minecraftの攻撃Reachと攻撃Cooldownを確認します。条件を満たした場合だけ通常の攻撃処理を呼び出し、必要に応じて攻撃間隔や回転を適用します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/Aura.java)

### AutoArmor

**機能:** インベントリから防具を選び、空きスロットへの装備や現在の防具の更新を行います。

**処理:** TickごとにPlayerの装備枠とインベントリを比較します。防御力・タフネス・Protection系エンチャント・耐久度から候補を評価し、インベントリ画面とScreenHandler、カーソル状態、移動中かどうかを確認してからスロット交換を行います。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AutoArmor.java)

### AutoClicker

**機能:** 攻撃キーを押している間、設定した間隔で攻撃を繰り返します。

**処理:** Tickごとに攻撃キー、画面状態、クロスヘア対象、対象の生存状態を確認します。CPS設定からTick間隔を算出し、Cooldown経過後に通常のEntity攻撃と手の振りを実行します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AutoClicker.java)

### AutoCrystal

**機能:** エンドクリスタルの設置と既存クリスタルの破壊を自動化します。

**処理:** Tickごとに敵プレイヤーと設置可能な黒曜石・岩盤位置、既存クリスタルを候補化します。爆発威力、距離減衰、遮蔽、難易度、防具、耐性、エンチャント保護を用いてダメージを見積もり、最小ダメージ・自傷上限・自爆防止を通過した候補だけを処理します。設置・破壊は別々のTimerで管理します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AutoCrystal.java)

### AutoLog

**機能:** 体力低下または致命的なエンドクリスタル爆発が予測された場合に切断します。

**処理:** Tickごとに体力と設定された吸収ハートの扱いを評価します。必要に応じて近くのクリスタルの爆発ダメージを計算し、Totem保有条件も確認します。条件に達すると理由をログへ記録して切断し、次回接続時に再発火しないよう自身を無効化します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AutoLog.java)

### AutoMine

**機能:** クロスヘア下のブロック採掘を自動的に継続し、必要なら最適なツールを選びます。

**処理:** Tickごとに対象ブロック、距離、採掘可能性を検査します。Auto Tool有効時はブロック状態から最速のホットバーツールを選択し、変更したスロットを所有Playerとともに記録して、終了時または状態変更時に安全に復元します。物理攻撃キーを押している間は通常の採掘を優先します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AutoMine.java)

### AutoTrap

**機能:** 近くの敵プレイヤーの周囲へブロックを配置して囲みます。

**処理:** Tickごとに対象を選択し、Feet・Head・Topの配置位置をモードに応じて順序付けします。配置済み・空き・支持面・手持ちブロック・Reachを検査し、Blocks Per TickとDelayで作業量を制限します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/AutoTrap.java)

### Blocker

**機能:** 近くの敵に反応して盾を構えます。

**処理:** Tickごとに敵との距離や武器所持条件を調べ、必要ならUseキーを一時的に押します。敵が離れた直後もRelease Delayの間は構えを維持し、条件が終了したら物理キーの状態へ戻します。盾を安全に使用できない手持ち構成では動作しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/Blocker.java)

### Critical

**機能:** 攻撃のタイミングをジャンプ後の落下中へ遅らせ、クリティカル条件を満たすよう補助します。

**処理:** CriticalMixinから攻撃要求を受けると対象EntityとWorldを記録し、通常攻撃を一時保留します。Tickごとに対象の生存・World内の同一Entity・Reach・待機期限を再検査し、落下状態が適切になった時だけ保留攻撃を実行します。期限切れや状態変化では破棄します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/Critical.java)

### Offhand

**機能:** 状況に応じてTotem、Crystal、Golden Appleなどをオフハンドへ移します。

**処理:** Tickごとに体力・吸収・Elytra飛行・落下危険度から必要アイテムを決定します。AutoTotemがTotemを保持すべき状況では競合を避け、通常のインベントリ画面だけを対象に、利用可能なホットバーまたはインベントリスロットから交換します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/Offhand.java)

### Pusher

**機能:** ピストンとレッドストーンブロックを使って近くのプレイヤーを押し出します。

**処理:** Tickごとに最寄りの対象と周囲の空き位置を確認し、ピストン配置と動力ブロック配置をステージ化して処理します。両方の素材、配置面、Reach、Cooldownを確認し、順番に通常のブロック設置操作を呼び出します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/Pusher.java)

### SelfFill

**機能:** 足元の置換可能ブロックを埋めます。

**処理:** Tickごとにプレイヤーの足元ブロックを調べ、空きまたは置換可能なら設定ブロックを探して配置します。配置成功時にCooldownを設定し、Disable After有効時は床が埋まった段階で自身を停止します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/SelfFill.java)

### TriggerBot

**機能:** クロスヘア上に有効なEntityがある場合、自動で攻撃します。

**処理:** Tickごとにクロスヘア結果をEntityHitResultとして確認し、生存・Spectator・距離・フレンド・攻撃Cooldownを検査します。条件を通過した対象に通常攻撃を実行し、Delay分のCooldownを設定します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/TriggerBot.java)

### WebAura

**機能:** 最も近い敵の足元や頭上へCobwebを配置します。

**処理:** Tickごとに対象の足元・頭位置を候補化し、Cobweb所持、配置可能性、Reachを検査します。Feet/Head設定に従って不足位置だけを配置し、DelayとRotate、完了時の自動停止を管理します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/combat/WebAura.java)
