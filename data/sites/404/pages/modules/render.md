# Render Modules

**登録数: 52**

Renderカテゴリは、ゲーム内のHUD・Entity・ブロック・環境・カメラ表示を変更します。主にTickで対象やキャッシュを更新し、RenderHudEvent / RenderWorldEventまたは専用Mixinから描画します。描画処理とワールド探索を分離し、複数の探索系ModuleはTick単位で走査量を制限します。環境表示の多くはクライアント側だけの変更です。

### Ambience

**機能:** クライアント側の空の時刻を変更します。

**処理:** 設定値をgetTime()で提供し、時刻を参照するMixin側がバニラのワールド時間の代わりに使用します。サーバー時間や他プレイヤーの時間は変更しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/Ambience.java)

### Animation

**機能:** 手の振り・スニーク時の表示アニメーションを調整します。

**処理:** 設定値を静的GetterでMixinへ渡し、バニラのSwing処理やSneak描画値を置き換えます。毎Tickで複雑なEntity探索は行いません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/Animation.java)

### AntiFog

**機能:** 距離・水中・溶岩のフォグ描画を抑制します。

**処理:** AntiFogMixinから有効状態を問い合わせ、対象のFogパラメータを描画時に無効化します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/AntiFog.java)

### AntiOverlay

**機能:** 炎・水・ブロック・ポータルなどの画面オーバーレイを個別に非表示にします。

**処理:** NoRender系のMixinとHUD描画フックが設定Getterを参照します。NoRenderと共通の判定関数を利用し、種類ごとに表示可否を返します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/AntiOverlay.java)

### ArmorHide

**機能:** 選択したEntityの防具モデルを非表示にします。

**処理:** 描画MixinからshouldHide(wearer, slot)が呼ばれ、対象種別と装備スロット別の設定を評価してモデル描画をスキップします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/ArmorHide.java)

### Blur

**機能:** ClickGUIのカテゴリーパネル背面にGaussian Blurを表示します。

**処理:** GUI描画時にBlurの有効状態とStrengthを参照し、Framebufferを使ったブラー処理を適用します。通常のワールド描画全体をぼかすModuleではありません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/Blur.java)

### BossStack

**機能:** 複数のBoss Barを省スペースで表示します。

**処理:** TickごとにWither・Ender Dragon等の対象をキャッシュし、BossBarHudMixinから呼ばれるrender処理で表示対象・ラベル・縮尺・配置を調整します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/BossStack.java)

### Breadcrumbs

**機能:** プレイヤーの移動軌跡を線として残します。

**処理:** Tickで現在位置を記録し、距離・点数・平滑化設定に応じて古い点を整理します。RenderWorldEventで保存した点列を線として描画し、無効化時に記録処理を停止します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/Breadcrumbs.java)

### BreakHighlight

**機能:** 採掘中のブロックを枠と進行率で強調表示します。

**処理:** RenderWorldEventでクロスヘア対象と周囲の採掘進行情報を取得し、対象ブロックの枠、進行度に応じた表示、百分率テキストを描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/BreakHighlight.java)

### Cape

**機能:** ローカルプレイヤーにカスタムCapeを表示します。

**処理:** DefaultまたはCustomのTextureを選び、Customでは`config/404-notfound/capes`のPNGを読み込みます。CapeFeatureRendererはバニラのまま、Mixinで参照Textureのみを差し替えます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/Cape.java)

### Chams

**機能:** Entityを単色・半透明・ワイヤーフレームなどで再描画します。

**処理:** EntityPainterとして描画対象を判定し、ChamsRenderMixinがモデル形状を取得します。paint処理で可視部と壁越し部分を別の深度設定・色で描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/Chams.java)

### ChunkBorders

**機能:** カメラ位置のチャンク境界や近隣チャンク境界を表示します。

**処理:** RenderWorldEventでカメラのチャンク座標を求め、境界線・グリッド・セクション区切りをRenderContextへ描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/ChunkBorders.java)

### Crosshair

**機能:** バニラの照準をサイズ・色・太さ・中央点などを設定できる描画に置き換えます。

**処理:** HUD描画時に画面中央を基準に4方向のパーツと任意の中央点を描きます。Dynamic Color有効時はクロスヘア対象に応じて色を切り替えます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/Crosshair.java)

### CrystalSpawns

**機能:** 新しく出現したEnd Crystalの周囲に広がるリングを表示します。

**処理:** EntityAddedEventで出現時刻を記録し、EntityRemovedEventとWorldChangeEventで不要な記録を消去します。RenderWorldEventで経過時間から半径・透明度を計算します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/CrystalSpawns.java)

### ESP

**機能:** プレイヤー・Mob・アイテムなどのEntityを箱・Glow・Shaderで強調表示します。

**処理:** RenderWorldEventで対象種別・距離・フレンド等を判定し、Boxモードは枠を直接描画します。Glow/ShaderモードはEntityOutlineMixinとWorldOutlineMixinでアウトラインやシルエットを合成します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/ESP.java)

### ExtraTab

**機能:** プレイヤー一覧の表示上限を拡張します。

**処理:** ExtraTabMixinがバニラのプレイヤー一覧上限を問い合わせ、設定値を返します。画面の描画内容そのものを別形式へ置き換えるものではありません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/ExtraTab.java)

### EyeFinder

**機能:** Entityが向いている方向を頭部付近から線で表示します。

**処理:** Tickで対象Entityを距離・種別・可視状態などから絞り込み、RenderWorldEventで視線方向ベクトルを線として描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/EyeFinder.java)

### FriendHighlight

**機能:** フレンド名をチャットやTab一覧で強調します。

**処理:** FriendChatMixinとFriendTabMixinがSocialManagerのフレンド判定を行い、テキストStyleや名前表示を装飾します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/FriendHighlight.java)

### Fullbright

**機能:** クライアントのガンマ値を上げ、暗所を見やすくします。

**処理:** 有効化時に元のGamma設定を保持し、Tickで目標値へ段階的に近づけます。無効化時は元の設定値へ戻します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/Fullbright.java)

### GuiAnimation

**機能:** ホットバーの選択スロット移動にアニメーションを加えます。

**処理:** GuiAnimationMixinからオフセット計算を呼び出し、前回状態と経過時間から滑らかな移動値を返します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/GuiAnimation.java)

### Hitbox

**機能:** Entityの当たり判定枠をESP形式で表示します。

**処理:** ESPを継承した専用プリセットです。対象判定・ワールド描画・色や枠の処理はESP側の実装を共有します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/Hitbox.java)

### HoleESP

**機能:** 周囲の安全な穴を検出し、種類ごとに色分けして表示します。

**処理:** TickごとにPlayer周囲の座標を走査し、床・壁・空間の衝突形状とブロック耐爆性から穴を分類します。走査は一定数ずつ進め、完了したキャッシュをRenderWorldEventで描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/HoleESP.java)

### HungerOverlay

**機能:** 満腹度バー上に満腹度・飽和度や手持ち食料の回復量を重ねて表示します。

**処理:** HungerOverlayMixinからHUD描画時に呼ばれ、現在のFoodStatsと食料アイテムのFoodComponentを読み取ってバー上へ追加表示します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/HungerOverlay.java)

### ItemShader

**機能:** ドロップアイテムにChams風の単色塗り・ワイヤーフレーム効果を適用します。

**処理:** EntityPainterとしてItemEntityだけを対象にし、Entity描画Mixinから形状を取得してChamsと共通の描画バックエンドで塗り・輪郭を描きます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/ItemShader.java)

### LogoutSpot

**機能:** 退出したプレイヤーの最後の位置をマーカー表示します。

**処理:** LogoutSpotMixinがPlayerRemoveパケットを受け、クライアントスレッドで退出前の位置をLogoutSpotTrackerへ記録します。重複UUIDを更新し、上限を設け、RenderWorldEventで位置を描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/LogoutSpot.java)

### MapPreview

**機能:** Filled Mapにマウスを重ねた時、マップ内容をプレビューします。

**処理:** HandledScreenのアイテムホバー描画からItemPreviewを呼び出し、MapPreviewが有効な場合に地図のMapRenderStateを使って内容を表示します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/MapPreview.java)

### MobOwner

**機能:** 飼いならしたMobの所有者や、馬の速度・ジャンプ能力を表示します。

**処理:** RenderWorldEventで対象Mobを判別し、所有者UUIDから名前を取得します。ワールド切替時にキャッシュを破棄し、同じ名前検索を毎フレーム繰り返さないようにします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/MobOwner.java)

### NameTag

**機能:** Entityの頭上に距離・体力・装備・エンチャントなどを含むNametagを表示します。

**処理:** RenderWorldEventで対象Entityを絞り込み、距離に応じた縮尺の2Dタグを描画します。NameTagMixinで置き換え対象のバニララベルを隠し、PacketEventでTotem Pop回数も記録します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/NameTag.java)

### NoBob

**機能:** 歩行・スプリント時のカメラ揺れを無効化します。

**処理:** NoBob用Mixinが有効状態を確認し、バニラのカメラボブ値を適用しないようにします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/NoBob.java)

### NoHurtCam

**機能:** ダメージを受けた時のカメラ傾きを無効化します。

**処理:** GameRenderer系MixinがModuleの状態を参照し、HurtCamの回転・揺れ処理をスキップします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/NoHurtCam.java)

### NoMineAnimation

**機能:** ブロック採掘中の進行オーバーレイを非表示にします。

**処理:** バニラのブロック破壊オーバーレイ描画に介入し、有効時だけ進行表示を抑制します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/NoMineAnimation.java)

### NoRender

**機能:** 選択したOverlay・Entity・Particle・BlockEntity表示などを非表示にします。

**処理:** 複数のNoRender系MixinとPacketEvent/TickEventを使用し、描画前の表示判定を種類別に返します。既存Entityの整理や一部のスキャンも行い、WorldChangeEventで状態をリセットします。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/NoRender.java)

### OreESP

**機能:** 近くのロード済みチャンクから鉱石を探し、色付きマーカーで表示します。

**処理:** Tickごとに範囲内のブロックを一定量ずつ走査し、対象鉱石の位置と種類を保存します。RenderWorldEventはキャッシュを読み、輪郭・塗りを描きます。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/OreESP.java)

### PhaseESP

**機能:** ブロックの衝突形状と重なっているEntityを強調表示します。

**処理:** RenderWorldEventでEntityのHitboxと周囲ブロックの衝突形状の重なりを検査し、該当Entityに色付き枠を描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/PhaseESP.java)

### Search

**機能:** 設定したブロック一覧を周囲のロード済みチャンクから検索し、位置を表示します。

**処理:** 設定文字列をBlock識別子へパースし、Tickごとにチャンクセクションを分割走査します。対象座標を距離順に保持してキャッシュへ公開し、RenderWorldEventで描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/Search.java)

### SelectionHighlight

**機能:** クロスヘアが指しているブロックまたはEntityを強調表示します。

**処理:** RenderWorldEventで現在のHitResultを取得し、BlockHitResultなら対象Block、EntityHitResultなら対象Hitboxを枠・塗りで描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/SelectionHighlight.java)

### Skeleton

**機能:** 人型Entityの姿勢を簡略化した骨格線で表示します。

**処理:** RenderWorldEventで対象Entityの位置・体の向き・頭部回転・歩行位相から関節座標を近似し、頭・胴体・四肢を線で結びます。実モデルのBone Transformを複製するものではありません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/Skeleton.java)

### SkyColor

**機能:** 空の色をクライアント側で上書きします。

**処理:** 設定ColorをGetterで提供し、空色を決める描画処理のMixinが有効時にその値を利用します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/SkyColor.java)

### StorageESP

**機能:** チェスト・Shulker・その他の収納BlockEntityや収納Entityを枠で表示します。

**処理:** Tickでロード済みチャンクのBlockEntityと対象Entityを分割走査し、種類と色をキャッシュします。RenderWorldEventではキャッシュ済み座標だけを描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/StorageESP.java)

### TimeChanger

**機能:** クライアントのワールド時刻表示を変更します。

**処理:** 設定値をGetterで提供し、時刻を参照する描画Mixinがバニラ時刻の代わりに利用します。サーバー時刻そのものは変更しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/TimeChanger.java)

### TNTESP

**機能:** 起爆待ちのPrimed TNTを枠で強調し、爆発までのFuseを表示します。

**処理:** RenderWorldEventで周囲のPrimedTntEntityを検索し、位置・残りFuseから色付き枠とカウント表示を描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/TNTESP.java)

### Tooltips

**機能:** アイテムのTooltipにID・耐久・修理コスト・スタック数などを追加し、Shulker中身もプレビューします。

**処理:** HandledScreenTooltipMixinがTooltip生成後にTooltips.appendToを呼びます。アイテムのComponentやItemStack情報を読み、必要な行だけを追加します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/overlay/Tooltips.java)

### Tracer

**機能:** 画面の固定位置から対象Entityまで線を引きます。

**処理:** RenderWorldEventで距離・種別・フレンド設定に合うEntityを検索し、カメラ座標へ変換して画面基準点から線を描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/Tracer.java)

### Trajectories

**機能:** 手持ち投射物の仮想軌道と、飛行中Projectileの残り軌道を予測表示します。

**処理:** 投射物の種類から初速・重力・投射角を決め、Tick相当の物理ステップで位置を積分します。ブロック・Entityとの衝突点を求め、RenderWorldEventで軌道線と着地点を描画します。ランダムな散布はモデル化しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/entity/Trajectories.java)

### TunnelESP

**機能:** トンネル状の空間を検出し、線分またはセル単位で表示します。

**処理:** Tickで近くのブロックを走査し、向かい合う壁・床・天井と空間サイズから通路を分類します。RenderWorldEventでSegments/Cellsのキャッシュを描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/TunnelESP.java)

### ViewClip

**機能:** 三人称カメラの壁衝突・距離・視点条件を調整します。

**処理:** ViewClipMixinがカメラ距離や衝突判定を問い合わせます。Tickでキー保持・画面状態を確認し、条件を外れた際はカメラ状態を解放します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/ViewClip.java)

### ViewModel

**機能:** 一人称視点の手持ちアイテムの位置・回転・大きさを調整します。

**処理:** HeldItemRendererMixinから適用対象のItemStackと左右のArmを受け取り、設定されたPoseをMatrixStackへ適用します。左右手別設定にも対応します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/ViewModel.java)

### VoidESP

**機能:** 奈落へ続く穴や空洞の列を見つけて表示します。

**処理:** Tickごとに周囲のColumnを分割走査し、ワールド下層の空間や足元の空洞をモード別に判定します。完了キャッシュをRenderWorldEventで描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/VoidESP.java)

### WeatherChanger

**機能:** 雨・雷のクライアント側描画を個別に抑制します。

**処理:** WeatherChangerの状態を描画Getterで提供し、天候レンダリングMixinがRain/Thunderの描画有無を判断します。サーバー天候は変更しません。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/environment/WeatherChanger.java)

### Waypoint

**機能:** サーバー・ディメンションごとに名前付きの位置を保存し、道標として表示します。

**処理:** `.waypoint`コマンドなどから追加・削除・切替を行い、サーバー識別子とディメンション別に設定ファイルへ保存します。RenderWorldEventでラベルやTracerを描画します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/Waypoint.java)

### Xray

**機能:** 指定ブロックだけを見せる表示、または鉱石を強調表示するXray機能を提供します。

**処理:** BlocksモードはXray用Mixinで通常ブロックの描画を抑制し、HighlightモードはTickごとに周辺ブロックを分割走査して鉱石マーカーを作ります。RenderWorldEventで強調表示します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/world/Xray.java)

### Zoom

**機能:** 視野角を狭めて拡大表示し、ズーム中のマウス感度も調整します。

**処理:** KeyEvent/TickEventでToggleまたはHoldの入力状態を管理し、FOVと感度を段階的に補間します。GameRendererMixinとMouseSensitivityMixinから現在のズーム値を参照します。

[ソースコード](https://github.com/7rn5/404/blob/a36b6b0b1fe831dd9a57530a723c62f30eaa7a5e/client/src/main/java/notfound/features/module/render/effects/Zoom.java)
