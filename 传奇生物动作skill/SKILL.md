---
name: 传奇生物动作skill
description: 参考《传奇怪物（Legendary Monsters）》模组的 Minecraft 1.20.1+ 原生关键帧动画与打击感优化指南。适用于优化 Boss 或生物攻击动画、解决动作生硬/跳帧、重构腰部联动骨骼、编排 CATMULLROM 样条前摇与命中帧对齐。触发词：传奇生物动作、动作优化、Boss动画丝滑化、CATMULLROM动画、打击感优化。
---

# 传奇生物动作优化 Skill（Minecraft 1.20.1+ 原生关键帧方案）

本 Skill 总结自参考《传奇怪物（`legendarymonsters-2.1.20`）》重构 Minecraft Boss 战斗动作的实战经验。**无需引入 GeckoLib 等第三方动画库**，仅靠 Minecraft 原生 `AnimationDefinition` + `AnimationState` + `CATMULLROM` 三次样条插值即可做出丝滑、有重量感且 100% 还原原版味道的 Boss 演出。

---

## 一、骨骼层级重构：腰部轴心法（Hips Pivot）

原版人形/灾厄/女巫模型的 `body` 轴心通常在肩颈（`y = 0`），且 `head` 与 `body` 并列挂在 `root` 下，导致挥刀弯腰或后仰时头身脱节、动作僵硬。

### 改造原则
1. **躯干轴心下移至腰部（`y = 12.0F`）**：
   - `body` 的 `PartPose.offset(0.0F, 12.0F, 0.0F)`，内部所有方块 Y 坐标减去 `12.0F` 保持视觉位置不变。
2. **上半身全部挂为 `body` 子骨骼**：
   - `head`（含尖帽/头饰）、`right_pauldron`、`left_pauldron`、`cape`、`right_combat_arm`、`left_combat_arm` 全部作为 `body` 的子节点。
   - `right_leg`、`left_leg` 留在 `root` 下，确保双腿稳稳踩地。
3. **效果**：只要旋转 `body`（前倾、后仰、扭腰、下蹲位移），头、帽、护肩、披风与双臂自动整体联动，绝不脱节。

---

## 二、原生 `CATMULLROM` 样条关键帧系统

使用 `AnimationDefinition.Builder` + `AnimationChannel.Interpolations.CATMULLROM`（三次样条插值），天然自带加减速与过冲弹性，比线性插值或纯 `sin/cos` 丝滑得多。

### 1. 四段式打击感节奏（每套攻击动作必备）
| 阶段 | 时间占比 | 动作要点 |
| :--- | :--- | :--- |
| **蓄力前摇（Anticipation）** | 25% ~ 35% | 反向扭腰、高举/后拉武器、身体微下蹲、副手张开蓄势，给玩家清晰躲避信号 |
| **爆发命中（Strike / Impact）** | 10% ~ 15% | 极短时间内大幅度挥落/横扫/突刺，配合身体前扑与扭腰发力 |
| **过冲惯性（Overshoot）** | 15% ~ 20% | 武器与躯干略微超过目标终点，帽尖/披风滞后甩动，制造重量感 |
| **弹性回位（Recovery）** | 30% ~ 40% | 平滑回弹至战斗待机姿态，不生硬归零 |

### 2. 全身次级跟随（Secondary Motion）
不要只动一只持武器的手臂，至少联动以下骨骼：
- `body`：扭腰（Y）、前扑/后仰（X）、下蹲/腾空位移（`POSITION` 通道）
- `head` & `hat2`（帽尖/头饰）：略微滞后的点头与惯性甩动
- `right_pauldron` / `left_pauldron`：随手臂高举微微外翻上抬
- `cape`：挥砍与腾空时向后剧烈甩起，落地后回摆
- `left_combat_arm`（副手）：挥刀时反向后摆保持平衡，施法/引雷时高举呼应

### 3. 关键帧代码模板（1.20.1 Mojang Mappings）
```java
public static final AnimationDefinition HEAVY_CLEAVE = AnimationDefinition.Builder.withLength(0.75F)
    .addAnimation("body", new AnimationChannel(AnimationChannel.Targets.ROTATION,
        new Keyframe(0.00F, KeyframeAnimations.degreeVec(0, 0, 0), AnimationChannel.Interpolations.CATMULLROM),
        new Keyframe(0.22F, KeyframeAnimations.degreeVec(-14, -18, 0), AnimationChannel.Interpolations.CATMULLROM), // 蓄力后仰扭腰
        new Keyframe(0.36F, KeyframeAnimations.degreeVec(24, 16, 0), AnimationChannel.Interpolations.CATMULLROM),   // 爆发下劈命中
        new Keyframe(0.48F, KeyframeAnimations.degreeVec(28, 20, 0), AnimationChannel.Interpolations.CATMULLROM),   // 过冲惯性
        new Keyframe(0.75F, KeyframeAnimations.degreeVec(0, 0, 0), AnimationChannel.Interpolations.CATMULLROM)      // 弹性回位
    ))
    .addAnimation("right_combat_arm", new AnimationChannel(AnimationChannel.Targets.ROTATION,
        new Keyframe(0.00F, KeyframeAnimations.degreeVec(0, 0, 0), AnimationChannel.Interpolations.CATMULLROM),
        new Keyframe(0.22F, KeyframeAnimations.degreeVec(-155, -15, 18), AnimationChannel.Interpolations.CATMULLROM),
        new Keyframe(0.36F, KeyframeAnimations.degreeVec(18, 12, -10), AnimationChannel.Interpolations.CATMULLROM),
        new Keyframe(0.48F, KeyframeAnimations.degreeVec(26, 16, -12), AnimationChannel.Interpolations.CATMULLROM),
        new Keyframe(0.75F, KeyframeAnimations.degreeVec(0, 0, 0), AnimationChannel.Interpolations.CATMULLROM)
    ))
    .build();
```

---

## 三、双端同步与状态平滑混合（彻底消除 1 帧跳变）

### 1. 安全的动画触发同步
- 在实体上定义两个 `EntityDataAccessor<Integer>`：`DATA_ANIM_ID`（动作编号）与 `DATA_ANIM_SEQ`（每次触发自增的序列号，确保连续释放同一招也能重新触发）。
- 仅在客户端 `onSyncedDataUpdated` 中调用 `animState.start(this.tickCount)`；并在客户端 `tick()` 中按动作时长精确 `stop()`，**绝不在后台线程修改 `SynchedEntityData`**（避免与 `revelationfix` 等模组冲突）。

### 2. 平滑混合权重（Blend Weights）
在 `HierarchicalModel` 中维护姿态切换权重（如 `meleeBlend`、`shieldBlend`、`orbBlend`、`sweepRollBlend`），每帧用 `Mth.lerp` 平滑逼近 `0.0F` 或 `1.0F`：
- **待机呼吸**：空闲时叠加缓慢的躯干微起伏与披风轻摆。
- **武器/护盾演出**：横斩时刀身随 `sweepRollBlend` 平滑放平；法盾召唤时从中心扇形展开缩放，每次吸收弹射物时叠加短暂受击反震脉冲。
- **模型渲染顺序**：先 `this.root().getAllParts().forEach(ModelPart::resetPose)`，再应用基础走路/呼吸/姿态混合，最后调用 `this.animate(animState, ANIM_DEF, ageInTicks, 1.0F)` 叠加关键帧偏移。

---

## 四、服务端命中帧与前摇预告对齐

动画再丝滑，如果“起手瞬间就出伤害”依然会显得假。正确做法是把每次攻击拆成 **Tick 状态机**：
1. **Tick 0（起手）**：同步 `DATA_ANIM_ID` + `DATA_ANIM_SEQ`，播放蓄力音效，在武器/双手处生成原版预告粒子（如 `CRIT`、`WITCH`、`FLAME`、`ELECTRIC_SPARK`）。
2. **Tick N（命中帧，与关键帧最低点/挥落点对齐）**：
   - 给 Boss 一个微小的朝目标踏步/突进冲量增强力量感。
   - 在这一帧精确结算伤害、击退、Debuff 与原版爆发粒子（`SWEEP_ATTACK`、`EXPLOSION`、`LIGHTNING_BOLT` 等）。
   - **高速连招防吞伤**：若连招间隔接近原版 `10` tick 无敌帧，在主段命中前检查 `if (target.invulnerableTime > 10) target.invulnerableTime = 0;`（附加副伤害时同样重置无敌帧并保留原速度避免乱飞）。
3. **收招阶段**：收招留 `2~5` tick 缓冲即切下一招，兼顾丝滑演出与高频进攻节奏。

---

## 五、上线前必做校验清单

1. **骨骼名 100% 校验**：核对 `AnimationDefinition` 中所有 `addAnimation("<bone>", ...)` 名称必须全部存在于 `Model.createBodyLayer()`，缺失任何一根骨骼都会导致该通道静默失效。
2. **超时与死亡兜底**：动画状态、浮空 `setNoGravity(false)`、禁锢/定身 `setNoAi(false)` 在技能结束、Boss 死亡、目标死亡及退出存档时必须全部安全恢复。
3. **原版画风一致**：所有特效坚持使用原版 `ParticleTypes`、`SoundEvents` 与视觉 `LightningBolt`（`setVisualOnly(true)`），不破坏 Minecraft 原版质感。
