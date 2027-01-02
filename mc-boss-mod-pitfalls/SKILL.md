---
name: mc-boss-mod-pitfalls
description: Minecraft 1.20.1 Forge Boss 模组开发避坑与预防指南。涵盖整套角色动作提示词与验收、Blockbench/Three.js 导出坐标系对齐、双手握刀定位、人形走跑与落脚校准、超大动画类 64KB 拆分、打击感与双端顿帧同步、跨阶段锁血防跳段、Oculus 光影粒子兼容与尺寸规范、PCL 2.13 Java 17 环境与假死/存档锁排查。触发词：MC模组、Forge Boss、加Boss、模组避坑、Boss动画、Oculus粒子、PCL卡退。
---

# Minecraft 1.20.1 Forge Boss 模组开发避坑与预防清单

在开始编写或集成任何 Minecraft 1.20.1 Forge Boss 实体、模型、动画、粒子或打包测试前，**默认执行本清单**，将历史上踩过的坑全部提前消除。

做整套角色动作或编写动作需求时，按[角色整套动作提示词](references/character-animation-prompt.md)检查从待机到接招、再回到移动态的完整过程。以用户指定的角色风格、修改范围和原有判定为准，按实际骨骼与技能选择适用条目。

---

## 一、模型与动画导出：坐标系与 `<clinit>` 防坑

### 1. Three.js / Blockbench 导出 Z 轴反置修正
- **根因**：Three.js 预览/导出脚本常用 `+Z` 朝前、`+Y` 朝上；而 Minecraft `ModelPart` 经 `LivingEntityRenderer` 渲染后为 **`-Z` 朝前、`+Y` 朝下、`+X` 为实体左侧**，且原版 Box UV 默认 `-Z` 为正面。直接导入会导致腰带结/眉毛/脚尖/骨冠前后反置、前扑变后退、双臂内折穿胸。
- **预防（精确 180° X 轴同构变换 `M = diag(1, -1, -1)`）**：
  - **模型方块**：每个 `addBox(x, y, z, w, h, d)` 变换为 `newZ = -(z + d)`；每个骨骼 `PartPose.offset(ox, oy, oz)` 变换为 `(ox, oy, -oz)`。
  - **动画关键帧**：
    - `KeyframeAnimations.posVec(x, y, z)` → **`posVec(x, y, -z)`**（MC 源码已自带 `-y`）。
    - `KeyframeAnimations.degreeVec(rx, ry, rz)` → **`degreeVec(rx, -ry, -rz)`**（ZYX 欧拉顺序完全保真）。
  - 导入任何第三方模型/动画前，先抽查 1 个正面附件（如腰带结、眼睛、脚尖）与 1 个直拳前扑帧的 Z 符号。

### 2. 超大 `AnimationDefinition` 触发 `<clinit>` 64KB 溢出与静态字段声明顺序坑
- **根因 1（64KB 溢出）**：十余套高频 `CATMULLROM` 动画直接写在 `public static final` 字段初始化里，会合并进单个 `<clinit>`，极易超过 JVM 65535 字节限制报 `code too large for static initializer`。
- **根因 2（`<clinit>` 静态字段顺序空指针）**：拆分为 `public static final AnimationDefinition XXX = build_XXX();` 后，若 `build_XXX()` 内部引用了本类的辅助静态常量/骨骼名数组（如 `private static final String[] SKIRT_PANELS = {...}`），而该辅助数组声明在 `XXX` 字段**下方**，编译期零报错警告，但运行期首次渲染实体触发 `<clinit>` 时该数组仍为 `null`，直接抛 `ExceptionInInitializerError`（`NullPointerException`）卡退。
- **预防**：每套动画一律封装为独立 `private static AnimationDefinition build_XXX()` 方法；**所有辅助 `static final` 常量与骨骼名数组必须声明在全部 `AnimationDefinition` 字段最顶部**，构建后对动画类执行 `Class.forName(...)` 初始化自检。

### 3. 动作切换 1 帧硬跳（僵硬）与 `EntityModel` 单例共享坑
- **根因**：`HierarchicalModel.setupAnim` 每帧先 `resetPose()` 再直接切换 `IDLE` / 各攻击 `AnimationState`（且攻击裁剪了尾帧），导致“待机 ↔ 攻击 ↔ 连段 ↔ 侧移”瞬间 1 帧瞬移；同时 Minecraft 对同类所有实体**共享同一个 `EntityModel` 实例**，若直接把上一帧骨骼状态作为字段存在 Model 中，同屏多个同类 Boss 会互相污染姿态。
- **预防**：在 Model 中使用 **`WeakHashMap<Entity, ModelPoseBlender>`** 按实体隔离每根骨骼的 `(x, y, z, xRot, yRot, zRot)` 快照；监听实体唯一姿态键 `getClientPoseBlendKey()`（动作态返回 `1000 + clientAnimSeq`，常态返回 `strafeDir + 2`），切换时执行 `4.0~4.5 tick` 三次缓出（Cubic Ease-Out + 最短角差 `wrapRadians`）交叉淡入淡出，并配合骨盆/膝盖/小臂/衣带二次延迟步行动画彻底消除生硬感。

### 4. 程序化游动/受击高频抖动与相位爆炸坑（必防）
- **根因 1（相位爆炸）**：在 `Model.setupAnim` 中把累积递增相位 `swimDist` 或 `ageInTicks` 乘以动态变化的频率参数（如 `cos(swimDist * (0.28F * (1 + gape * 0.28F)))`），当 `swimDist` 累积到数百~数千后，`gape` 一旦平滑渐变，瞬时相位增量 `Δω * swimDist` 暴增数十弧度，导致整条模型剧烈抽搐抖动。
- **根因 2（同 tick 双重转向 / 后置站位点折返）**：攻击前摇内同 tick 先后调用 `faceToward` 与 `steerToward`，或 `strafeFacingTarget` 在站位点位于实体身后时朝身后 180° 折返，导致 `yBodyRot` 反复左右跳变带动整条脊柱抖动。
- **根因 3（高频平移震颤）**：受击反应或顿帧时使用高频正弦位移（如 `sin(age * 2.4F)` 叠加 `torso.x += ...`）会呈现廉价抽搐感。
- **预防**：
  - `cos(swimDist * freq)` 中的 `freq` **必须为常量**；加速摆尾一律在 `Entity.tick()` 中按步长增量积分进 `swimDist`（`swimDist += base + speed + surgeExtra`），模型侧仅动态缩放振幅。
  - 每 tick 至多调用一次转向函数；`strafeFacingTarget` 仅在目标站位点位于前方（`dot > 0.25`）时才向其弧线切入。
  - 巨兽受击反应改用低频厚重侧倾/晃动（`0.42~0.46 rad/t` + 慢插值 `0.16~0.22`），禁用 `torso.x` 高频左右平移抖动。

### 5. 大角度扛肩/屈肘初始绑骨导致的“站桩僵硬 + 招式同质化”坑
- **根因**：人形武器 Boss 若初始 `PartPose` 带大角度肩扛/屈肘（如 `r_arm2 xRot = -84°`、`sword = (-18, 14, 24)`），而原版 `KeyframeAnimations` 采用**叠加增量**；若攻击关键帧只写 `+30°~+60°` 小幅增量且未驱动共享根节点（如 `everything`）与双腿弓步、也无循环战斗待机架势，实机表现会一直扛在肩上站桩，且多招轮廓几乎无法区分。
- **预防**：
  - 关键帧必须显式**反向抵消**持武手臂的基础 `PartPose`（如 `r_arm2 +84°` 伸直、`sword +108°` 前指或 `+78°` 砸地），让武器在劈砍/直刺/鞭扫中彻底离开肩部进入身前大空间。
  - 必加循环 `IDLE_COMBAT` 侧身弓步呼吸架势；全部攻击动画驱动双阶段共享根节点 `everything`（下蹲、腾空、`LINEAR` 360° 旋斩、空中倾角）与双腿弓步，并纳入 `ModelPoseBlender` 插值列表。
  - 在 Renderer 侧用 Oculus 安全的 `RenderType.eyes(...)`（取中心高亮不透明纹素）为每招渲染专属 3D 世界空间刀光/同心突刺环/巨型链鞭弧/六角盾/交叉 X 闪斩，保证每段攻击一眼可辨。

### 6. 持刀动作的多层旋转与刀尖偏移
- 腰、胸、肩、肘与腕的旋转会沿父子链累乘。可直接编排角色局部空间里的刀尖方向与刃面倾角，再用父链旋转的逆乘以目标旋转，换回手腕局部姿态。需要保留的整身旋转应排除在抵消范围外。
- 1.20.1 附带的 JOML 1.10.5 在 `Quaternionf.getEulerAnglesZYX` 的 X 角分母里加了 y²，复合旋转时可能明显偏航。对归一化四元数，X 角用 `atan2(y*z + w*x, 0.5 - x*x - y*y)`。按 `ModelPart` 的 ZYX 顺序重建并比对实际刀尖和握柄位置，检查命中帧、收招最低点与跨动作插值。

### 7. 双手拔刀预备姿势的握点漂移
- 刀鞘挂在腰上，双手却经过胸、肩和肘。单独给胸或手臂叠加呼吸，静止时对齐的手掌就会离开刀柄。先在刀鞘局部空间标出护手两侧的握柄点和鞘口点，把两只手掌中心与对应目标变换到同一坐标系再对齐。
- 保持握刀时，让腰部这个共同父节点承担呼吸和走路时的转动。分别采样两阶段的完整呼吸周期，改变视线方向，计算两只手到目标点的最大距离。再检查拔刀、收刀和中途接招，确保手中刀柄与鞘上刀柄每帧只显示一个。

### 8. 人形走跑的膝盖折叠、落脚与步频
- 只交替摆大腿会让小腿像直杆。先画脚踝轨迹，再按髋、膝、踝的实际关节间距做两段逆向运动学求解。支撑时重心移向承重腿，脚跟落地后放平鞋底，蹬地时围绕前掌滚动。摆动时先收脚跟，让膝盖带动小腿前送，落地前再伸膝。鞋底俯仰要抵消大腿和小腿的累计旋转，并补偿鞋底厚度与接触边缘的位置。
- 抬脚过高会把脚踝拉得太靠近髋部，导致过度屈膝。降低上抬量并把脚跟向后收。一个实测模型的跑步最大屈膝角由约 158° 降到 118°。角度随骨长和姿势变化，调试时应扫过走路、跑步及中间混合权重，检查膝角峰值、鞋跟与前掌的最低点。平地行走应有双脚同时支撑的时段，奔跑可有短暂腾空。
- 同一只脚连续两次落地算一个完整周期。若周期前进距离为 L 格，水平速度为 v 格/tick，在稳定的 20 TPS 下，双脚合计每秒约走 `40 × v / L` 步。模型统一缩放为 s 时，周期距离对应 `16 × L / s` 个模型像素。用同一个周期距离推进相位和计算支撑脚后移量，穿过走跑切换点时保持相位连续。
- 分阶段测巡逻、近身接敌和远距离追跑的实际步频。若近身步频接近追跑，连同导航速度一起校准，单独放慢动画容易滑步。追跑的启动距离应大于减速距离，避免目标在边界附近移动时反复切换。排除技能突进和传送的位移。

### 9. 行进中拔刀、收步和中途接招
- 移动中切换持武状态时，全身从上一帧重新插值会让支撑脚短暂停住。将骨盆和腿的混合计时与上身分开。切换前后都在走时，沿用腿部的混合起点和步态相位。用两个同步实例对照，其中一个中途拔刀，逐帧比对左右脚掌轨迹。
- 鞘上与手中的刀柄可能使用不同的旋转中心。在腰部局部空间计算两只手掌的中心，沿两点连线摆正刀鞘与刀身，先对齐两个刀镡再切换显示。按双手间距相对握刀初态的增量控制露刃长度，离鞘后再转腕。保存混合后的基础姿势和拔刀进度，每帧只施加一次握点约束，避免接招时重复修正。
- 即使两端脚掌贴地，插值髋膝角度也会让鞋底陷地。平地收步时检查混合后的鞋底最低点，按穿入深度抬高踝关节目标，用两段逆向运动学重新求髋膝角，并保留鞋底朝向和踝关节的水平位置。
- 攻击前摇可能在镜头外开始。用动作已播放的时间推算混合起点，让出鞘结束与突进或命中刻对齐。分别连续采样和跳过前摇直接采样，比较同一攻击刻的刀尖位置、刀身长度和刀柄可见性。

### 10. 零厚度翼膜的斜向条纹

- 用 `CubeListBuilder.addBox(x, y, z, w, 0, d)` 做翼膜时，Box UV 的上下面重合、法线相反。关闭背面剔除会同时绘制两面，斜看时不同光照交错成细密条纹。普通实体方块的同向共面重叠也可能产生闪纹。
- 给翼膜的上下面都画上与翼骨对齐的透明裁切贴图。对使用完整盒体且两面都存在的 `HierarchicalModel`，可在构造器中调用 `super(RenderType::entityCutout)` 开启背面剔除。单面自定义网格要先补齐反面或单独渲染。两个同向面重叠时，调整方块边界消除共面。
- 在 Forge 1.20.1 客户端从正面、斜侧和背面俯视复拍。对照修复前后的翼膜，确认两面都可见，斜向条纹消失，透明边缘与翼骨接合。排查同一骨骼下的普通盒体时，若同向面的平面坐标相等，且另两轴的区间都有正长度交集，就检查该处是否有外露重面。

### 11. 同级子骨骼四足 IK、大翼防穿背与原版末影龙流线振翅
- **平级肢体骨骼防脱臼**：生成器/Blockbench 导出的四足骨骼若将 `elbow`/`wrist`/`paw` 全部平级挂在 `leg` 下而非嵌套父子链，直接旋转 `elbow` 会令小腿与脚掌悬空脱臼；须在 `leg` 局部空间用精确正向/解析逆向运动学（IK）实时计算下级关节偏移与底面贴地约束（零脱臼、零滑步、零入地）。
- **宽翼膜防穿背**：大型飞龙翼膜若带长后缘弦（`+Z`），过大的单节向后横摆 `|innerY| > 30°` 会把后缘翼膜反向扫过脊柱中线与对侧翼穿模；俯冲收翼应改用高上反角 V 字收拢（`innerZ ≈ -46°` + 温和后掠 `innerY ≈ -16°`）。
- **飞龙振翅防机械僵硬、垂帘翼尖、仰天点头与蝎尾符号坑**：
  - 勿直接把原版 `EnderDragon` 的 `(sin(f8 + 2.0F) + 0.5F) * 0.76F` 套在长外翼（外翼占比 > 60%）飞龙上——在下扑底端 `innerZ > 0` 与 `outerZ > 0` 同向叠加会把外翼折到 `+105°` 垂直下垂如破帘；应改为参考《冰与火传说》冰龙 `flight1..6` 的 **6 帧周期 Catmull-Rom 样条**：下扑时外翼逆向承压微上翘（`outerZ ≈ -28°`）并前扫（`innerY ≈ +16°`），上抬高点顺风折腕收翼（`innerZ ≈ -34°`, `outerZ ≈ +40°`），使世界系外翼倾角全程落在 `[-38°, +42°]`，并由速度/爬升增量积分 `flapTime` 驱动（配 4 根翼指滞后弹性弯曲与热气流滑翔权重）。
  - 原版末影龙颈部为平级 5 节独立块；若在**父子嵌套**颈链（`neck_0 -> neck_1 -> ... -> skull`）每节直接叠加 `cos(i*0.5 + f8) * 0.115` 与 `-dY * 0.085`，4 节累乘会叠加出 `40°~50°` 仰天点头！嵌套颈链必须采用前庭稳定 S 波（近端 `neck_0/1` 随振翅轻俯、远端 `neck_2/3` 与 `skull` 反向补偿抵消，净抬头变化 ≤ 3°）。
  - **+Z 尾骨 `xRot` 正负号**：朝后延伸（`+Z`）的尾骨绕 `+X` 旋转时 **`+xRot` 向上抬（`-Y`）、`-xRot` 向下垂（`+Y`）**；悬停下垂与死亡垂尾必须用负角（如 `-2.8°/节`），且环形缓冲对每节尾骨高度差俯仰限幅在 `±0.036 rad` 内，否则悬停或骤降会反向卷成竖直蝎尾。常态巡航/滑翔/悬停之间不要用 `PoseBlender` 冻结混合（仅对离散技能/死亡切换触发混合）。

### 12. 四足衔剑巨兽 20Hz 步态卡顿、攻击直腿穿地、反膝与“拍剑背”僵硬坑
- **根因 1（20Hz 步态阶跃卡顿）**：客户端 `tickClient()` 每 tick 更新一次 `stridePhase` / `strideWeight` / `smoothYawVel`，若 `setupAnim` 直接读取而未保存 `prev*` 做 `partialTick` 插值（且相位对 `1.0F` 取模后插值会跳变），高刷屏下奔跑会被锁在 20 FPS 阶跃卡顿，跨方块台阶 `onGround()` 瞬断还会抽腿。
- **根因 2（蹲身直腿穿地与犬科肘膝反折）**：四肢挂在 `body` 下时，技能仅做 `body.y += 10~15` 下蹲而不解算四肢 IK，四条直腿会直接扎入地下 10+ 像素；且犬科前肢肘关节朝后（`lower.xRot <= 0` 前折）、后肢膝/股胫关节朝前而飞节朝后（`lower.xRot >= 0` 后折），反向给符号会折成火烈鸟反膝。
- **根因 3（口衔横剑短弧抽搐、剑脊拍人与剑柄穿颚）**：横向咬在嘴里的巨剑（如剑身沿 `+X`、双刃沿 `±Y`、静息后掠 `~123°`）若只给 `head.yRot += 50°` 根本扫不到正前方，纯 `yRot` 会用宽剑面拍击空气，大改 `sword.yRot/zRot` 又会让剑柄穿破上下颚。
- **预防**：
  - 用不取模连续相位 `prevStrideTotal -> strideTotal` 做 `Mth.frac(Mth.lerp(pt, ...))` 亚 Tick 插值，加 3-tick 台阶离地宽容与 `tickHeadTurn` 平滑躯干跟转，由对角小跑（Trot）平滑过渡至犬科旋回疾驰（Rotary Gallop：`BL -> BR -> FR -> FL` + 腾空收腹期 + 前庭稳视 + 压弯侧倾）。
  - 全程（含呼吸、急刹、三连踏步、人立扬躯、落地缓冲）用四肢双骨解析 IK（含掌垫前后缘滚动补偿与 `PoseBlender` 后置 `clampLimbAboveGround` 防过渡陷地）；人立蓄力时后肢 IK 撑地、双前肢屈肘收爪于胸前。
  - 用口衔巨剑刃向链求解器：保持 `sword.yRot/zRot` 锁死在咬合初始角零穿颚，在 `root` 空间构建 `[X_blade | Y_edge | Z_normal]`，按挥砍速度切线自动利用双刃对称性（`<= 90°` 绕圆柱剑柄 `sword.xRot` 翻刃）对齐锋刃，由 `body` 领转 + 四元数 `slerp` 分配 `neck`（46%）/`head`（54%）打出 `210°+` 正反手连贯大弧，并叠加服务端跑动急刹滑步与多 Tick 蹬地突进曲线。

### 13. 人形 Boss 动作僵硬四大隐蔽根因（腿挂 `body`、步态 `contact` 断层、`strafeDir` 冻腿与未消弯副手）
- **根因 1（腿挂 `body` 下却在攻击帧转 `body.xRot/zRot`）**：若程序化骨骼将 `left_leg`/`right_leg` 直接挂在 `body` 下，攻击关键帧旋转 `body.xRot`（如 `+22°~+26°`）会把双腿连同骨盆像木偶一样整块翘离地面，且破坏步态 IK 落地。
- **根因 2（步态 `contact` 截断跳脚与 `settleFoot` 抹平外八）**：在 `sampleFoot` 中对 `contact = clamp((front + back) / stride, ...)` 强行截断，会破坏 `front - stride * contact == -back` 的 C¹ 连续性，每半步在支撑→摆动切换点产生数像素瞬移；且 `settleFoot` 重算 `thigh.setRotation(hip, 0, spread)` 会清零 `thigh.yRot` 抹平自然足尖外展。
- **根因 3（高频 `strafeDir` 写入 `getClientPoseBlendKey()`）**：把每 10~14 tick 切换的侧移方向编入 `PoseBlendKey`，会导致 `PoseBlender` 反复快照并冻结双腿 4 tick，走位呈机械顿挫；且未区分上下半身混合与持武手腕四元数 `slerp` 会让刀锋切换发僵。
- **根因 4（大角度副手初始弯肘未反向抵消 + 动画时长被截断）**：副手默认搭鞘大角度屈肘（如 `-99°`）若不在攻击与奔跑中按比例反向抵消，手臂会僵硬外撅；动画 `withLength` 长于服务端 `getDurationForSkill()` 会在收招前 2~3 tick 硬切。
- **预防**：
  - 腿挂 `body` 下时，`body` 仅作 `POSITION` 下蹲/前冲平移，全部前倾/后仰/扭腰/鞭甩经 `waist -> torso -> chest -> neck -> head` 分层滞后传递，并给足部 IK 与 `settleFoot` 保留 `thigh.yRot` 平面求解。
  - `contact` 严格取 `(front + back) / stride`（同步调整 `WALK_STRIDE`/`RUN_STRIDE` 使走有双支撑、跑有腾空期），零跳点。
  - 侧移改用每 tick 平滑插值 `clientStrafeSmooth`，禁止写入 `PoseBlendKey`；`PoseBlender` 拆分上下半身（持续步行不重置下肢）并对持武手腕用四元数 `slerp`。
  - 全部技能时长与服务端 `getDurationForSkill()` 1:1 对齐，长通道技能（如蓄力/硬直窗）必须写入呼吸起伏避免静帧站桩。

---

## 二、1.20.1 Forge 编译与双端安全规范

1. **伤害类型与音效常量（1.20.1 专坑）**：凋零伤害判定用 `source.is(DamageTypes.WITHER)`，1.20.1 **不存在** `DamageTypeTags.IS_WITHER`；`SoundEvents.SOUL_ESCAPE` 在 1.20.1 直接为 `SoundEvent`（并非 1.20.5+ 的 `Holder.Reference`），禁止写 `.value()`。
2. **双端隔离**：实体类（如 `onSyncedDataUpdated`）中触发客户端镜头震动、粒子或 UI 时，必须通过 `DistExecutor.unsafeRunWhenOn(Dist.CLIENT, () -> () -> ...)` 隔离，禁止服务端直接加载 `net.minecraft.client.*`。
3. **Windows Gradle JDK 定位与 PowerShell 5.1 参数防拆分**：若系统 `PATH` 无 `java`，自动探测 `C:\Users\lemon\.jdks\jdk-17*` 或 Adoptium/Microsoft JDK 17，并在同一 PowerShell 会话设置 `$env:JAVA_HOME` 与 `$env:PATH` 后执行 `.\gradlew.bat build --no-daemon`；在 PowerShell 5.1 传递带点号的 `-D` 参数（如 `"-Dnet.minecraftforge.gradle.check.certs=false"`）必须加双引号或写入 `$env:GRADLE_OPTS`，防止被 PowerShell 按 `.` 拆断失效。
4. **打包同步校验**：构建成功后，同步 JAR 到客户端 `mods/` 目录，并解压校验新增 `.class`、贴图、粒子 JSON 与掉落表已打入重混淆 JAR。
5. **`SynchedEntityData` 多字段乱序坑（必防）**：1.20.1 `SynchedEntityData.packDirty()` 按 FastUtil `Int2ObjectOpenHashMap` 哈希桶顺序发包，而非字段定义顺序。同 tick 分别写入 `DATA_ANIM_ID` 与 `DATA_ANIM_SEQ` 时，`SEQ` 可能先到达客户端并读到旧的 `ID == 0`，导致攻击动画/张嘴等状态完全不触发。关联触发状态（动画、顿帧等）一律打包为单个 `EntityDataAccessor<Integer>`（`(seq << 8) | value`）原子同步。
6. **超大水生实体 A\* 寻路假死、深潜防漂与互斗防穿模**：
   - `4~5` 格宽水生实体配 `FOLLOW_RANGE=64` 走原版 `WaterBoundPathNavigation` / `RandomSwimmingGoal` 会引发单次近十万次流体检查拖死主线程；应覆写 `createPath` 返回 `null` 禁用 A\*，改用直接向量巡航 + 三向须状探针避障。
   - 放大模型（如 `2.0×`）视觉背鳍顶点可达 `getY() + 6.7~7.6` 格；必须禁掉 `jumpInLiquid` 与原版 `SmoothSwimmingMoveControl`，以 `surfaceY - visualTopOffset - 2.0` 作水下上限并用 PD 深度保持器（`kp=0.04, kd=0.60`）在 `travel()` 移动前修正 `vy`，彻底杜绝水面漂浮。
   - 多部件巨兽互斗需在 `travel()` 前对双方全部 `PrehistoricPartEntity` AABB 做质量比软碰撞分离，近战改为停靠敌方躯干表面外 `0.5` 格 + 错开攻击窗口（`>= 15t`）；侧移/拉距走位时必须将位移方向与朝向解耦（`strafeFacingTarget` 始终面朝对手），避免把尾巴/背部朝向敌人。
   - 水生巨兽攻击陆地目标防穿地、岸边检测与“掉头拖入开阔海域再进食”两段状态机：检测水岸不可只查 `target.y - 1`（河岸常高出水面 2~6 格导致漏判），须垂直扫 `y-8..y+2`；伏击前在离岸安全水域（距岸 `>= 吻长`）布位面朝目标，破浪期间在 `travel()` 绕过粘滞地面摩擦并按 `findGroundTopY` 钳制腹部离地。岸边初咬必须设为**非致死叼咬**（防低血量牛羊/村民死在岸边导致拖行中断）；咬中瞬间**零停顿立即 180° 掉头**（注意仍在浅水且 `yawErr > 75°` 时先用离岸合成速度外拉转正，禁止直接沿朝岸方向前推导致重新顶上岸），保持闭嘴中性游姿游至经 `isOpenDeepSea`（8 方向 8/14 格半径 + 水深检测）确认的开阔深海后，再无缝切入从闭嘴起手的 `ANIM_SHORE_FEED` 开始进食撕咬。
7. **`setupRotations` 俯仰角正负号与客户端速度坑（必防）**：
   - `LivingEntityRenderer.setupRotations` 在 `scale(-1, -1, 1)` 之前执行，世界 `+Y` 朝上而模型吻部在 `-Z`。`Axis.XP.rotationDegrees(+pitch)` 为**抬头**、负角为**低头**，目标俯仰角必须用 `+atan2(vy, horiz)`（切忌加负号导致上浮低头、贴底防穿地钳制反置）。
   - 客户端 `PathfinderMob.getDeltaMovement()` 不会每 tick 随服务端同步，计算游速/俯仰角在客户端应改用 `super.tick()` 后的 `(getX() - xo, getY() - yo, getZ() - zo)` 实际位移。
   - 播放 `CATMULLROM` 咬合/抓取动画时，将程序化呼吸与追击张口权重归零，避免与关键帧叠加导致闭嘴不严或下颌抖动。
8. **大型长体水生生物自然游姿与丝滑弧线转向（Alex's Mobs + UP2 + BVF 方案）**：
   - **骨骼父子连通**：`tail_base` / `tail_1` 必须挂为 `body_core` / `torso` 的子节点（忌与躯干同级挂在 `root` 下），否则翻滚/俯仰时腰部断层裂开。
   - **杜绝“木棍原地旋转”的两大物理坑**：
     1. 不可直接把速度 `lerp` 向 `dest - pos`（180° 掉头时与当前速度抵消归零，巨兽停在原地如转盘木棍旋转，侧移也会蟹行）；应仿 UP2 `SmoothSwimmingMoveControl` / BVF `BvfWaterAnimalMoveControl`，推进力始终严格沿当前朝向 `getHorizontalForward()` 施加（`swimArcToward`），急转时保留 `~62%`（不低于 `0.24`）前进速度自然划出平滑圆弧。
     2. 原版 `LivingEntity.tickHeadTurn()` 在客户端会按移动方向或 `±75°` 阈值硬扳 `yBodyRot` 导致转向卡顿/脊柱无弯；必须覆写 `createBodyControl()` 与 `tickHeadTurn()`，在客户端用 `Mth.rotLerp(0.34F, yBodyRot, getYRot())` 保持 `yBodyRot` 每帧丝滑插值。
   - **UP2 + BVF 混合 C 型脊柱弯曲**：在 64-tick `ringBuffer` 3D 拖尾基础上，融合 UP2 弹簧角速度累积器 `tailYaw += (-yawDiff - tailYaw) * 0.18F`（首帧即时起弯）与 BVF `SharkAnimator` 累积式 `yawTrail(i+5..21 -> 0)` 传波；头部/颈部取反号（右转 `yRot > 0`）主动**领转入弯**，多节尾巴取同向渐进（右转 `yRot < 0`）形成连贯 C 弯，叠加躯干向内压弯侧倾（右转 `zRot < 0`）、内侧胸鳍/鳍肢制动下压、外侧前掠及转向尾拍推力增强。
9. **多部件实体（`PartEntity`）兼容「生物大乱斗（MobBattle）」激怒杖与点选判定坑（必防）**：
   - **根因**：`mobbattle-1.20.1-2.5.3-forge` 的 `CrossPlatformStuffImpl.tryGetEntity(Entity)` 存在写法缺陷——对被左键点中的 `PartEntity` 调用了 `entity.isMultipartEntity()` 而非 `entity instanceof PartEntity`，导致点击头/颈/尾任意子部件全返回 `null`、完全选不中！
   - **修复**：在自定义 `PartEntity` 子类覆写 `isMultipartEntity()` 返回 `true`、`getParts()` 返回 `new PartEntity<?>[]{this}`（让 `MobBattle` 沿 `getParent()` 正确解包出父实体），同时覆写 `getPickRadius()`（如 `0.65F`）与 `interact()` 转发给父实体，并按放大后真实视觉高度配齐主/子碰撞箱尺寸。
10. **Forge 47.4.x (`eventbus-6.2.x`) 同包同名内部 `@EventBusSubscriber` 类 ASM 包装名静默碰撞坑（高危必防）**：
   - **根因**：Forge 1.20.1-47.4.20 升级至 `eventbus-6.2.33` 后，`IEventListenerFactory.getUniqueName(Method)` 将动态监听器类名改为 `%s.__%s_%s_%s`（依次取 `packageName`、`declaringClass.getSimpleName()`、`methodName`、`paramType.getSimpleName()`），**移除了旧版自增序号且 `getSimpleName()` 会剥离外部类名**。当同一包下存在多个带同名内部类（如 `com.fawang.registry.SkeletonReaperRegistry$ClientSetup`、`ShaShaBossRegistry$ClientSetup`、`SatanBossRegistry$ClientSetup`、`PainBossRegistry$ClientSetup`）且 `@SubscribeEvent` 方法名相同（如 `onRegisterLayers` / `onRegisterRenderers` / `onClientSetup`）时，`ModLauncherFactory.enqueueWrapper` 的 `PENDING.computeIfAbsent(name, ...)` 与 `Class.forName(name)` 会直接复用首个注册的包装类，**无任何报错地把后续所有 Boss 的模型层、渲染器与客户端特效注册静默丢弃**——召唤立即报 `entityrenderer is null`，或补注渲染器后启动即报 `No model for layer ...#main` 触发资源包 `Recovery` 清空全部渲染器。
   - **预防**：所有 Boss 的模型层（`RegisterLayerDefinitions`）、实体渲染器（`RegisterRenderers`）与客户端总线特效（`FMLClientSetupEvent`）**统一收口到唯一顶层类**（如 `ClientModEvents`），禁止同包下多个类定义同名内部 `@Mod.EventBusSubscriber` 类（`ClientSetup` / `ClientModEvents` 等）；构建后静态校验全模组 `@SubscribeEvent` 的 `(package, simpleClassName, methodName, paramSimpleName)` 四元组 100% 唯一。
11. **大型整合包 `EntityRenderers.PROVIDERS` 并发丢桶兜底**：
   - **根因**：原版 `EntityRenderers.PROVIDERS` 是非线程安全 `java.util.HashMap`。部分大模组（已实测 `L_Enders_Cataclysm`、`Mowzie's Mobs`、`Legendary Monsters`）在并行 `FMLClientSetupEvent` 中未包 `enqueueWork` 直接调用 `EntityRenderers.register(...)`，并发 `resize()` 有概率丢弃已有实体渲染器桶。
   - **预防**：在顶层 `ClientModEvents.onClientSetup` 的 `event.enqueueWork(...)` 中串行重申本模组全部实体渲染器，并在 `EntityRenderersEvent.AddLayers` 校验 `event.getRenderer(type) != null`。

---

## 三、节奏、压迫感与打击感出厂标准（一步到位）

不要等玩家反馈“太慢/没打在身上”再返工，初次实现即按以下标准落盘：

1. **裁剪空回位 + 倍速同步**
   - 导出动画末尾常含 `1.5s~2.5s` 空回位硬直。根据关键帧有效收招点裁剪总时长，并以 `1.50x~1.80x` 加速播放（`HierarchicalModel.animate(..., speed)`），服务端命中帧按同一倍率换算并对齐。
   - 招式间隔压至 `0~2 tick`，普攻收招支持 `55%~70%` 概率零硬直派生连段；中距离（`3.6~15` 格）立即触发突进技能或带残影的瞬步/猛扑，绝不慢走发呆。
2. **贴身踏步 + 2-tick 活性判定窗 + 清无敌帧**
   - 近战触发距离贴合真实臂长（`2.6~3.2` 格），前摇期间持续 `stepCloseToTarget` 挤入 `1.15~1.5` 格，避免隔空挥拳。
   - 每次命中采用 `2 tick` 活性窗口 + `hitWindowMask` 位掩码防单帧擦边空刀，分离水平距离与垂直容差以稳定拦截浮空目标。
   - 命中前强制 `victim.invulnerableTime = 0`，杜绝连招被原版 10t 无敌帧吞伤；对高抗击退 Boss 保留约 `45%` 最低击退系数，保证肉眼可见的受击踉跄。
3. **五重打击感**
   - **双端顿帧与恢复跳帧**。1.20.1 的 `AnimationState.updateTime` 会累加相邻采样时刻的差值。若只在渲染时固定年龄，解除顿帧后传入原始年龄，暂停期间的时长会在一帧内补播。低帧率下仅在渲染时将速度设为零也可能错过整段暂停。
     - 动作按实体维护局部时钟，以 `state.start(0)` 开始。命中时同步动作序号、命中刻和停顿长度，等本批数据更新完再按序号匹配。暂停期间保持命中刻并关闭部分刻插值，恢复后从该刻继续。服务端若用 `skipHitstopDecrement` 跳过一次倒计时，客户端也要计入这一次。姿态混合和衣物摆动使用扣除累计暂停时间的时钟。
     - 回归测试应覆盖持续渲染、暂停期间一次也不渲染和连续释放同一招。验证恢复后半刻的累计时间等于 `命中刻 × 50 + 25` 毫秒（1 倍速）。服务端暂停技能计时与双方速度，顿帧结束后才释放缓存的击退。对玩家可用 `ClientboundSetEntityMotionPacket` 同步。
   - **短促阻尼震屏**：客户端监听 `ViewportEvent.ComputeCameraAngles`（指数衰减 `0.62F`），按命中档位（轻/重/终结/变身）与距离触发。
   - **三层音效**：轻击（`PLAYER_ATTACK_CRIT` + `PLAYER_ATTACK_STRONG` + `ZOMBIE_ATTACK_IRON_DOOR`）、重击（`WARDEN_ATTACK_IMPACT` + 暴击 + `IRON_GOLEM_ATTACK`）、终结（监守者冲击 + `GENERIC_EXPLODE` + `ANVIL_LAND` + `WITHER_BREAK_BLOCK`）。
   - **精确接触点特效**：取 `bossMid.lerp(victimMid, 0.72D)` 触发 `FLASH` + `SWEEP_ATTACK` + `CRIT` + 垂直冲击波环 + 脚下 `BLOCK` 碎石；出招前 `2t` 补破风声与挥击弧。

---

## 四、多阶段切血与 Boss 对战兼容性

1. **防一击跳阶段**：在 `hurt()` 内置 `allowPhase2Clamp = true` 并在 `setHealth()` 拦截 `<= 0` 伤害（`/kill` 等 `BYPASSES_INVULNERABILITY` 除外），确保半血触发二阶段永不被高伤秒杀跳过。
2. **即时满血切阶段**：跨阶段立即 `flushPendingLaunch()` + `cancelActiveMove()` + 提升 `Attributes.MAX_HEALTH` + `setHealth(getMaxHealth())` + 更新 `ServerBossEvent` 颜色/名称与 `refreshDimensions()`；NBT 读写保存 `Phase2` 且读档时先恢复上限再恢复保存血量。
3. **防跨 Boss 机制冲突**：
   - 抓取/连打定身目标时，若目标进入无敌变身态（如 `FawangEntity.isTransformingMode()`）必须立刻松手。
   - 对抗带近战吸收/高倍反伤的 Boss（如法王格挡）时，破盾或二阶段攻击应附加/转用无视护甲的伤害源（如 `damageSources().wither()`），防止高频连段自杀。
   - **对抗《传奇怪物》堕落圣骑（`PossessedPaladinEntity` / 奥莱恩·碎裂之兆）两大隐蔽秒杀与吞伤坑（必防）**：
     1. **血量上限机制秒杀**：`PossessedPaladinEntity` 每次命中通过 `applyStackingEffect` 叠加 `ModEffects.SOUL_FRACTURE`（`SoulEater`），属性修改器为 `MAX_HEALTH -20% MULTIPLY_TOTAL`，叠到 5 层直接 `-100% MAX_HEALTH` 将任意 Boss 血上限压成 `1 HP` 无视护甲与 `damageCap` 直接秒杀，并附带 `STUN` 与 `startRiding` 强制骑乘抓走。**预防**：Boss 实体在 `canBeAffected` 与 `forceAddEffect` 拦截全部 `MobEffectCategory.HARMFUL` 负面效果，并覆写 `startRiding` 返回 `false`。
     2. **同 tick 拆分伤害被 `BossInvulnerabilityTime=10t` 吞掉**：堕落圣骑受任意一次 `hurt()` 后立即开启 `10 tick` 硬无敌（且高度差 `> 4` 格会触发 `isTargetCheesing(-4, 4)` 免疫）。若单次挥砍同 tick 拆成 `mobAttack` + `sonicBoom` 两次 `hurt()`，第二段穿甲伤会被堕落圣骑 100% 吞掉，而对无硬无敌的本模组其他 Boss 又造成双倍秒杀失衡！**预防**：每次近战严格只调用 **1 次** `hurt()`（普攻 `mobAttack`，重击/二阶段 `sonicBoom`），悬停技能高度控制在 `≤ 3.5` 格，且不要盲目拉高多段投射物倍率。

---

## 五、Oculus 光影兼容、粒子尺寸与防卡顿

1. **渲染通道**：在 Oculus + Embeddium 环境下，自发光层/残影臂优先使用 **`RenderType.eyes(...)`**，避免 `RenderType.entityTranslucentEmissive(...)` 引发着色器重编译卡顿。
2. **自定义自发光粒子**：继承 `TextureSheetParticle`，返回 **`ParticleRenderType.PARTICLE_SHEET_LIT`** 且覆写 `getLightColor()` 返回 `0xF000F0`（满亮度，避免半透明排序开销）。
3. **粒子尺寸与密度控制**（禁止“大团遮脸”）：
   - 自定义光点粒子 `baseQuadSize` 控制在 **`0.06F ~ 0.12F`**，寿命 `7 ~ 15t`。
   - 原版 `DustParticleOptions` 缩放控制在 **`0.65F ~ 0.90F`**（禁止 `1.6F+`），黑烟用 `SMOKE` 代替 `LARGE_SMOKE`。
   - 单次命中环形 `sendParticles` 发包总数控制在 **`8 ~ 12`** 次以内，防止连打期瞬间刷爆客户端与光影管线。
4. **世界坐标定位屏幕折射（Forge 47.4.20）**。在 `RenderLevelStageEvent.Stage.AFTER_LEVEL`，事件的 `PoseStack` 已含投影。对相机相对坐标先套用这个栈再乘投影矩阵，会让镜头正前方的点也出现 `clip.w < 0`，着色器正常加载却没有画面变化。
   - 用插值后的世界坐标减相机位置，再用 `new Matrix3f(RenderSystem.getInverseViewRotationMatrix()).invert()` 转入观察空间。补齐齐次分量 1，只乘一次 `event.getProjectionMatrix()`。确认 `clip.w > 0` 后做透视除法，按主帧缓冲的实际视口换算像素坐标。
   - 实测可在同一帧截取折射前后的画面，分别用普通 Forge 和 Oculus + Embeddium + BSL 检查近景、远景及偏离屏幕中心的目标。对照直线背景的弯曲范围和波心位置，避免把实体移动当成折射。

---

## 六、PCL 2.13+ 联调环境排障速查

遇到游戏无报错假死（退出码 `-805306369` / Windows `Application Hang`）或“存档被另一个实例锁定”时，按此顺序 30 秒定位：

1. **核查实际启动的 Java 版本**：1.20.1 Forge + Oculus 必须用 **Java 17**；绝不能用 **Java 25 (`java-runtime-epsilon`) + `-XX:+UseCompactObjectHeaders`**（会频繁引发无日志假死）。
2. **PCL 2.13 Java 列表位置**：PCL 2.13 已将 Java 列表从旧注册表 `HKCU:\Software\PCL` 迁至 **`%APPDATA%\PCL\config.json` (`JavaList`)**；修改注册表无效时直接检查并写入该文件。
3. **内存上限**：16 GB 物理内存机器建议分配 **`5120 ~ 5632 MB`**（忌分 `7.5 GB+` 榨干剩余内存导致系统与光影狂吃虚拟内存假死）。
4. **存档锁定修复**：先查后台是否残留假死 `java.exe` / `javaw.exe` 进程（先尝试 `CloseMainWindow()`，超时再强杀），再删除 `saves/<世界>/session.lock`。
5. **无日志假死抓栈与三线程死锁排查**：若 Java 17 与内存正常仍报 `AppHangB1` / `-805306369`，在假死瞬间用 JDK `jstack -l <PID>` 导出线程栈。已实测 `[Forge]RevelationFix-1.20.1-4.4.jar`（内嵌于 `GoetyRevelation`）在 `EntityExpandedContext.<init>` 中用 `CompletableFuture.runAsync` 持 `entityHealthData` 锁写 `SynchedEntityData`，遇 `fintastic` 等 `onSyncedDataUpdated -> refreshDimensions()` 实体会触发 `ForkJoinPool` / `Server thread` / `Render thread` 三线程 AB-BA 死锁；需通过 Forge CoreMod 改为原线程同步执行。
