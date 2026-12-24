---
name: mc-prehistoric-creature-polish
description: Minecraft 1.20.1+ Forge 史前/大型生物动作、游泳、战斗技能与凶猛眼部贴图综合优化指南。整合 UP2 零滑步相位锁定步态、双端安全 SmoothAnimationState 混合、两栖/深水四肢划水游泳、体型体积判定持续撕咬与超远甩飞、720° 死亡翻滚、击杀威压怒吼、原版像素风凶猛眼部 Box-UV 重绘与 3D 离线渲染自检。触发词：生物动作优化、恐龙动画、防滑步、游泳动画、死亡翻滚、持续撕咬、眼睛贴图改凶、史前生物优化。
---

# Minecraft 1.20.1+ 大型生物动作、战斗与眼部贴图优化 Skill

本 Skill 沉淀自 1.20.1 Forge 史前生物模组（霸王龙、食肉牛龙、帝鳄、猛犸象）的完整打磨流程。无需 GeckoLib 等第三方动画库，仅用原版 `AnimationDefinition` + `SmoothAnimationState` + Python 离线 3D 贴图核验即可达到一线大型生物模组品质。

---

## 一、零滑步步态与 UP2 风格弹性行走/奔跑

### 1. 客户端增量步态积分器（彻底消除滑步与相位爆炸）
原版 `limbSwing` 易在变速时滑步，而把累积相位乘以动态频率会触发相位爆炸。正确做法是在 `Entity.tick()` 客户端侧按**真实水平位移**积分归一化相位：

```java
double dx = this.getX() - this.xo;
double dz = this.getZ() - this.zo;
float horizSpeed = (float) Math.sqrt(dx * dx + dz * dz);

if (this.clientHitstopTicks <= 0 && !swimming) {
    float strideBlocks = Mth.lerp(this.chargeRunWeight,
            Mth.lerp(this.runWeight, walkStrideBlocks, runStrideBlocks), chargeStrideBlocks);
    float cycleDelta = Math.min(horizSpeed / strideBlocks, 0.14F);
    this.gaitCycles += cycleDelta;
}
```
- **归一化相位约定**：`WALK`、`RUN`、`CHARGE_RUN` 统一规定 `u = 0.00` 为左脚落地、`u = 0.50` 为右脚落地；按 `walkW / runW / chargeW` 权重同时采样，起步、加速、冲锋之间无缝过渡。
- **步幅校准**：实测单步跨越格数（如中型双足约 `3.8 / 5.3 / 6.2` 格，巨型双足约 `4.5 / 6.4 / 7.4` 格），保证脚掌着地期与地面相对静止。

### 2. UP2（Unusual Prehistory 2）级动物生命力细节
仅摆动大腿依然显得僵硬，必须叠加以下 5 层细节：
1. **落脚弹性微压缩（Squash & Stretch）**：左/右脚触地后 `0.08s` 对 `torso`（`1.015~1.045, 0.975~0.985, 1.015~1.045`）和大腿（`1.0, 0.975, 1.05`）做瞬时压扁回弹。
2. **颈头稳视补偿**：躯干上下起伏与侧倾时，`neck` 与 `head_upper` 反向俯仰并加微小垂直反补偿，奔跑时视线锁死猎物。
3. **三关节高抬腿 + 脚尖甩动（Toe-Flick）**：摆动期先蹬地压脚（`-20°~-24°`），随即高收胫骨与大幅扣脚尖（`+45°~+56°`），落脚前展平。
4. **按模型骨长缩放位移通道**：参考外部动画时，若目标模型胫骨较短，需将 `POSITION` 抬升量按比例缩小（约 `0.5~0.6×`），严防高抬腿时小腿与大腿脱臼。
5. **动态转向惯性（`tailYaw` 弹簧滞后）**：
   ```java
   float bodyDelta = Mth.wrapDegrees(this.yBodyRot - this.yBodyRotO);
   this.tailYaw = Mth.clamp(this.tailYaw * 0.85F + bodyDelta * 1.4F, -48.0F, 48.0F);
   ```
   将 `tailYaw` 递进叠加到 `tail_1/2/3.yRot`（向弯外甩尾）、反向少量加到 `neck.yRot`（先转头入弯），并在奔跑/冲锋时驱动 `torso.zRot` 压弯侧倾。

---

## 二、双端安全平滑动画混合（`SmoothAnimationState`）

- 继承 `net.minecraft.world.entity.AnimationState`，内部维护 `factorOld / factor` 与 `animateWhen(boolean cond, int tickCount)` / `restart(int tickCount)`。
- **硬性隔离**：`SmoothAnimationState` **严禁导入任何 `net.minecraft.client.*` 类**，让实体类在独立服务端安全加载；调用 `KeyframeAnimations.animate(...)` 的辅助方法只写在 `*Model.java` 中。
- **原子状态同步**：动画 ID 与序号打包进单个 `EntityDataAccessor<Integer>`：`packed = (seq << 8) | (animId & 0xFF)`（顿帧同理），杜绝 1.20.1 `SynchedEntityData` 乱序丢帧。
- **64KB `<clinit>` 预防**：每个 `AnimationDefinition` 封装为独立 `private static buildXXX()` 方法。
- **MC `KeyframeAnimations` 符号速查（-Z 朝前模型）**：
  - 朝前骨骼（颈、头、嘴、象鼻）：`+X` 向下俯 / 张开下颌，`-X` 向上抬。
  - 朝下腿骨：`leg` `-X` 向前迈、`+X` 向后蹬；`shin/calf` `+X` 向后屈膝。
  - `posVec(x, +y, z)`：`+y` 向上抬，`-z` 向前伸。

---

## 三、自然游泳与水陆两栖表现

### 1. 陆地巨兽深水游泳（杜绝浮在水面滑行）
- 覆写 `getFluidJumpThreshold() = this.getBbHeight() * 0.56~0.58D`，浅水正常涉行不乱跳。
- 用自定义 `SwimGoal` 控制吃水线：水深超过阈值给温和浮力（`+0.055`）使躯干半潜水中、头部露出呼吸；水平撞岸（`horizontalCollision`）时给上岸抬升（`+0.18`）。
- `SWIM` 动画：`root` 下沉入水（`pos y = -4`）、四肢大幅前后划水、尾部强 S 波推进；长鼻类（如猛犸）游泳时抬高 `trunk_1/2/3` 当作通气管。

### 2. 两栖鳄类 / 水陆掠食者（杜绝水中脚僵直）
- `canBreatheUnderwater() = true`、`isPushedByFluid() = false`；在 `travel()` 中实现水中 3D 追击与无目标时贴近水面潜伏的浮力控制。
- **`SWIM` 必做四肢动态划水**：严禁给四条腿只写 1 帧静态 `rot(0.0F, ...)`！必须为 `leg_fl/fr/bl/br` 与 `foot_fl/fr/bl/br` 编排至少 4~5 个关键帧的交替划水 + 脚掌回划（feathered recovery），并与 `torso` 侧摆及三段尾波相位同步。

---

## 四、高区分度招牌技能与打击感设计

### 1. 体型限制统一用包围盒体积
```java
double selfVol = this.getBbWidth() * this.getBbWidth() * this.getBbHeight();
double targetVol = target.getBbWidth() * target.getBbWidth() * target.getBbHeight();
boolean smaller = targetVol < selfVol;
```
- **避坑**：若模组内所有大型生物都实现了自定义多部件接口（如 `IMultipart*`），在抓取判定中**不要直接排除该接口**，否则会误屏蔽比自己小的同模组生物（如霸王龙无法叼起食肉牛龙/帝鳄/猛犸象）。

### 2. 持续撕咬与超远甩飞（借鉴《传奇怪物》堕落圣骑）
- **叼起定位**：通过 `startRiding(this, true)` + 覆写 `positionRider` 按口部关键帧轨迹实时更新猎物坐标，并用 `findClearPos` 防止把猎物塞进方块；挂点高度用 `Math.max(0.25D, mouthY - passenger.getBbHeight() * 0.58D)` 让中型猎物也能明显离地。
- **超远甩飞参数**：参考 `PossessedPaladin` 的插剑甩飞力道（~22~28 格）：
  - 抛出初速：`fwd.scale(3.35D).add(left.scale(0.45D)).add(0.0D, 0.96D, 0.0D)`。
  - **独立抗击退上限**：普通攻击可按目标 `KNOCKBACK_RESISTANCE` 最多减免 `75%`，但**抓取物理甩飞**必须把减免上限压低（如 `cap = 0.20D`），并发送 `ClientboundSetEntityMotionPacket`，避免重甲生物被甩飞时原地掉落。

### 3. 720° 死亡翻滚与多段技能
- **多圈旋转插值**：翻滚时 `root` 的 `zRot`（`0° -> 180° -> 360° -> 540° -> 720°`）**必须用 `AnimationChannel.Interpolations.LINEAR`**，防止 `CATMULLROM` 样条在 720° 末尾过冲回弹；四肢、尾巴与颌骨仍用 `CATMULLROM`。
- **三段冲锋（Start → Run → Hit / End）**：起手刨地锁向 → 冲刺破叶撞击（命中触发顿帧+高抛+破盾并进 `Hit` 过冲，撞墙/超时进 `End` 急刹滑行）。
- **击杀威压怒吼**：在所有致死伤害出口调用 `onPreyKilled()` 置 `pendingKillRoar = true`，待当前招式结束立即无缝衔接怒吼（不打断动作）；爆发帧施加范围迟缓（`MOVEMENT_SLOWDOWN`）与小型生物恐吓逃跑（`scaredMobs` 每 10t 刷新 `DefaultRandomPos.getPosAway`）。
- **顿帧与震屏**：命中触发双端顿帧（服务端冻结移速 + 客户端动画倍速归零 & 渲染微颤），并通过 `DistExecutor.unsafeRunWhenOn(Dist.CLIENT, ...)` 调用 `ClientHooks.triggerCameraShake`。

---

## 五、原版像素风凶猛眼部贴图重绘与 3D 渲染自检

**禁止用 AI 生图糊弄像素贴图**，应直接用 Python (`PIL + numpy`) 在原贴图上精绘像素并离线 3D 渲染核验。

### 1. 告别呆傻眼的四条像素美术法则
以“生物面向右侧（左=脑后，右=吻部）”视角设计 `5×5` ~ `6×5` 像素网格：
1. **斜压怒眉（`\`）**：最上两行暗眉向吻部（右）下压 1 像素，切断可爱圆眼轮廓。
2. **深陷暗影眼窝**：眼周用比皮肤深 2~3 档的炭暗色包裹，中远距离依然显得凶狠深邃。
3. **竖瞳裂隙 + 双侧亮虹膜**：用 `1×2` 极黑竖瞳，**竖瞳左右两侧都必须有高饱和亮色虹膜**（熔岩橙/琥珀金/硫黄），切忌让黑瞳紧贴暗框导致糊成黑团；吻侧前角点 1 像素最亮高光（catchlight）。
4. **立体眼脊防“对眼”穿帮**（鳄类等突出眼眶方块）：只在外侧面与正面外角绘眼，**面向鼻梁的内侧面必须覆盖回深色鳞甲**，并在眼脊下方主颅骨顶缘补 1~2 行眼窝阴影。

### 2. Minecraft Box-UV 左右对称映射公式
对于 `texOffs(u, v).addBox(..., w, h, d)`：
- **左侧面（`+X`）**：起点 `(u + d + w, v + d)`，宽 `d` 高 `h`，`col = 0` 朝前（`-Z` 吻部），`col = d - 1` 朝后（`+Z`）。
- **右侧面（`-X`）**：起点 `(u, v + d)`，宽 `d` 高 `h`，`col = 0` 朝后（`+Z`），`col = d - 1` 朝前（`-Z`）。
- **自动镜像**：若左脸列号为 `col_l`（`col_l = back_col - dc`），则右脸严格对称列号为 `col_r = (d - 1) - col_l`。

### 3. 3D 离线软光栅核验闭环
- 编写轻量 Python 3D MC 方块光栅化脚本，按 `*Model.createBodyLayer()` 精确层级矩阵与 Box-UV 渲染修改前/后头部特写拼接对比图。
- 用视觉检查确认：怒眉斜向朝前无反置、双侧对称、无贴图错位、凶猛度达标后再打包，零返工。

---

## 六、逆向参考与打包验证清单

1. **精准提取参考模组参数**：对本地模组 JAR 用 JDK 17 `javap -cp <mod.jar> -p -c <FullClassName>` 查看精确速度/击飞/判定逻辑，或直接解压动画 JSON 对照骨骼转换，不靠臆测。
2. **提交构建前必跑静态校验**：
   - 正则扫描所有 `*Animations.java` 的 `addAnimation("<bone>")`，确保 100% 存在于对应 `*Model.java` 的 `addOrReplaceChild("<bone>")`（缺失数必须为 `0`）。
   - 用 `json.load` 校验 `src/main/resources` 下全部语言、刷怪蛋、掉落表、群系生成 JSON 语法。
3. **JDK 17 构建与同步**：设置 `$env:JAVA_HOME` 为 JDK 17 执行 `.\gradlew.bat build --no-daemon`，核验重混淆 JAR 内所有新增 `.class / .png / .json`，复制到客户端 `mods/` 后比对双端 `SHA-256` 一致即交付。
