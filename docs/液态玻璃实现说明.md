# 液态玻璃实现说明

碎银记的液态玻璃不是「半透明卡片 + `backdrop-filter: blur()`」——那只是毛玻璃。这里做的是**实时把背景像素按一块超椭圆透镜重新采样**，让它产生真实的边缘压缩、色散彩边与按压形变。

## 1. 能力分级

| 等级 | class | 判定 | 表现 |
| --- | --- | --- | --- |
| L0 | 无 | 不支持 `backdrop-filter` | 近实底卡片，无玻璃 |
| L1 | `.lg` | 支持 `backdrop-filter` | 普通毛玻璃（背景模糊 + 饱和 + 描边 + 内高光） |
| L2 | `.lg-lite` | 再加：≤2 核 CPU 或 ≤2GB 内存 | 更轻的模糊，不挂折射 |
| L3 | `.lg-sdf` | 能力实测通过且帧耗时达标 | **SDF 透镜折射 + 三通道色散 + 按压弹簧** |
| 降级 | `.lg-nosdf` | 探测失败 / 帧耗时超标 | 回落到 L1，布局完全不变 |

判定顺序在 `initGlass()`（分级）与文件末尾「液态玻璃 v3」脚本的 `boot()`（真实能力实测 + 帧耗时门控）。

`@supports` 对 `backdrop-filter: url(#f)` 存在**假阳性**：浏览器声称支持，却把整条声明作废，折射静默失效。所以真实探测是「写进 style → 读回 `getComputedStyle().backdropFilter` → 确认 `url(` 还在」。

## 2. 光学管线

```
背景像素（元素背后的真实内容）
   │  backdrop-filter: blur(4px) saturate(135%)     ← 先轻度失焦，保留结构
   ▼
SourceGraphic
   │  filter url(#lgSdfN)
   ├─ feImage            ← 超椭圆 SDF 位移图（R=x 位移，G=y 位移，128 为中点）
   ├─ feDisplacementMap ×3（scale 分别 ×0.90 / 1.00 / 1.10）
   ├─ feColorMatrix ×3   ← 各留一个通道（R / G / B）
   └─ feBlend screen ×2  ← 三通道合回：位移不同 → 彩边
   ▼
玻璃表面（元素自身背景/描边/高光绘制在其上）
```

### 关键点

- **SDF 位移图**：canvas 逐像素算超椭圆 `f(x,y)` 与梯度，`u = min(1, -f/|∇f| / band)` 是「到最近边界的归一化距离」，`t = 4u(1-u)` 在边界处严格归零。
  - `t` 归零 → 边缘像素不做位移 → **不会采到元素外的空白**，这是原版「采样黑块」的根因，也是本版彻底消掉它的原因。
  - 距离用 `≈ -f/|∇f|` 一阶近似换算成真实像素，而不是直接用 SDF 原值——原值在长条元素上横竖比例失衡，会让横向折射带宽被拉长。
- **方向**：`R = 128 + gx/|∇f| · t · 63.5`，`G` 同理取 `gy`。位移方向总是**沿梯度指向边界**，即背景被「吸向棱边」，这就是透镜压缩感。
- **色散**：三条 `feDisplacementMap` 用同一张图、不同 `scale`，各留一通道后 `screen` 混合。中心区位移一致 → 无偏色；越靠棱边通道错位越大 → 紫/青彩边。
- **滤镜区域**：`filterUnits="userSpaceOnUse"`，外扩 25%（`x=-0.25w, width=1.5w`），给位移留出采样余量；`feImage` 显式写 `x=0,y=0,width=w,height=h` + `preserveAspectRatio="none"`，避免贴图被居中裁掉一半（否则只剩中间一段有折射）。
- **菲涅尔**：`inset 0 1px 0 rgba(255,255,255,.8)` + 顶部 `::after` 径向高光 + 紫色细描边，配合折射一起形成「棱边发亮」的玻璃感。

## 3. 参数表（调参）

所有可调项集中在脚本顶部 `TUNE`：

| 参数 | 默认 | 作用 | 调大之后 |
| --- | --- | --- | --- |
| `n` | 3.2 | 超椭圆指数（形状） | 越接近矩形，棱边越「方」；2 是椭圆 |
| `bandK` | 0.5 | 折射带厚度 = 短边 × bandK | 折射影响范围更宽，中心更「鼓」 |
| `bandMax` | 48 | 折射带厚度上限（px） | 大元素也不会整块扭曲 |
| `scaleK` | 2.0 | 位移强度 = 带宽 × scaleK | 扭曲更夸张；过大像水波 |
| `scaleMin/Max` | 10 / 56 | 位移强度上下限 | 小元素不至于没效果 / 大元素不过冲 |
| `chroma` | [.90, 1, 1.10] | 三通道位移倍率 | 差异越大色散越明显；>1.2 会变彩虹 |
| `pressBoost` | 0.5 | 按压时位移放大比例 | 按下去更「果冻」 |
| `pressMs` | 360 | 弹簧时长（ms） | 更慢更弹 |

模糊与透明度在 CSS 里：

| 变量/规则 | 值 | 说明 |
| --- | --- | --- |
| `body.lg-sdf .bottom-nav` | `blur(4px) saturate(135%)` | Dock 要「清」，模糊控制在 4px |
| `body.lg-sdf .bottom-nav` 背景 | `rgba(255,255,255,.58)` | 太实会把折射完全挡住 |
| `body.lg-sdf .modal` | `blur(10px) saturate(126%)` | 弹层有正文，模糊重一些保证可读 |
| `body.lg-sdf .modal` 背景 | `rgba(255,255,255,.80)` | 正文对比度优先 |
| `body.lg-sdf .toast` | `blur(8px) saturate(130%)` | 小面积浮层；`wait:1` 等入场动画落定再挂，避免动画期间连帧全屏重采样 |

**调参顺序建议**：先定模糊（能看清背景结构即可）→ 再定 `scaleK`（能看到棱边弯曲）→ 最后微调 `chroma`（彩边刚刚好、不脏）。

> 经验：把模糊加到 14px 以上，折射会连同细节一起被抹平，看起来就退化成普通毛玻璃。这是「装了但看不出来」最常见的原因。

## 4. 已知问题与修复

| 现象 | 根因 | 修复 |
| --- | --- | --- |
| 元素边缘出现黑块 / 黑边 | 位移把边界外的透明像素采样进来；`feImage` 默认按比例居中，贴图没铺满 | `t = 4u(1-u)` 边界归零；滤镜区外扩 25%；`feImage` 显式 x/y/w/h + `preserveAspectRatio="none"` |
| 长条元素横竖折射不均 | 直接拿 SDF 原值当位移量，长边距离被放大 | 用 `-f/|∇f|` 换成真实像素距离 |
| 掉帧 | 每次重绘都重建滤镜 / 位移图按元素全尺寸生成 | 位移图长边≤168px 生成后拉伸；滤镜按 `宽x高` 缓存；同尺寸复用不重建；超过 4 个才淘汰，且只淘汰无引用的 |
| 弹层打开卡一下 | 入场缩放动画期间测量尺寸，读到中间值 | 用 `offsetWidth/offsetHeight`（不受 transform 影响），并延迟 420ms 等动画结束再挂 |
| 低端机卡死 | 没有成本上限 | 32 帧中位耗时门控（>26ms 复测一次，仍超标整体关闭）+ `navigator.webdriver` 下跳过（自动化环境是软件光栅化） |

## 5. 给新元素加折射

在脚本的 `TARGETS` 里加一行即可：

```js
{ sel:'.my-glass-bar', bf:'blur(5px) saturate(130%)' }
```

要求：

- 元素本身有 `background` 且**不是全不透明**（否则折射被自己挡住）
- 有 `border-radius`（位移图按矩形+圆角生成，直角元素也可以用）
- 尺寸 < 60×26px 会被跳过（太小看不出效果，纯浪费）
- 带入场动画的浮层（弹层/toast 这类）加 `wait:1`，等 420ms 动画落定再挂，避免动画期间每帧全屏重采样

## 6. 与 Jetpack Compose / AGSL 的对应关系

碎银记的运行时是 WebView（单文件 HTML），没有 Gradle 构建链，所以**没有**内置 Compose 组件。若要在原生 Compose 里复刻同一套光学效果，对应关系如下（一键一映射，参数含义完全一致）：

| 本实现（Web） | Compose / AGSL 等价物 |
| --- | --- |
| `backdrop-filter: blur(Npx) saturate(x%)` | `Modifier.blur(N.dp)`，或 `RenderEffect.createBlurEffect`；饱和需要自己写 shader 或在绘制前做 `ColorMatrix` |
| `feImage` + SDF 位移图 | 不必再用贴图：AGSL 里直接解析计算 `sdRoundRect()` 与梯度 |
| `feDisplacementMap scale` | `uv += normalize(grad) * t * refractPx / size` |
| 三通道不同 scale | 对 R/G/B 分别用 `content.eval(uv * (1+δi))` 采样三次再相加 |
| `feBlend screen` | 三次采样结果直接相加（各自只占一个通道，等价于 screen） |
| `t = 4u(1-u)` | 同一公式，`u` 由 SDF 归一化距离得到 |
| 按压弹簧 | `animateFloatAsState(spring(dampingRatio, stiffness))` → 传给 `uniform float press` |
| 帧耗时门控 | 不必做：GPU 上单次全屏采样是固定的，可按设备 `Build.VERSION.SDK_INT`/`ActivityManager.isLowRamDevice` 降级 |

AGSL 核心（`RuntimeShader`，API 33+）大致长这样，参数与上表一一对应：

```glsl
uniform shader content;      // 背景快照
uniform float2 size;         // 元素尺寸
uniform float2 halfSize;
uniform float  radius;       // 圆角
uniform float  refractPx;    // ↔ scaleK * band（位移像素）
uniform float  band;         // 折射带厚度
uniform float  press;        // 0~1，弹簧驱动
uniform float3 chroma;       // ↔ chroma 参数

float sdRoundRect(float2 p, float2 b, float r){
  float2 q = abs(p) - b + r;
  return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
}
half4 main(float2 xy){
  float2 p  = xy - halfSize;
  float  f  = sdRoundRect(p, halfSize - 1.0, radius);
  float2 g  = float2(
    sdRoundRect(p + float2(1,0), halfSize - 1.0, radius) - f,
    sdRoundRect(p + float2(0,1), halfSize - 1.0, radius) - f);
  float gl  = max(length(g), 1e-4);
  float u   = clamp(-f / gl / (band * (1.0 + press * 0.5)), 0.0, 1.0);
  float t   = 4.0 * u * (1.0 - u);            // 边界归零，杜绝越界采样
  float2 dir = g / gl;
  float  amp = refractPx * t;
  half3 col = half3(0.0);
  col.r = content.eval(xy + dir * amp * chroma.r).r;
  col.g = content.eval(xy + dir * amp * chroma.g).g;
  col.b = content.eval(xy + dir * amp * chroma.b).b;
  return half4(col, 1.0);
}
```

要点与 Web 版完全一致：**位移方向取梯度、幅度在边界归零、三通道用不同倍率**。菲涅尔高光在 Compose 里用 `Box` 叠一层 `Brush.radialGradient` + 1px 内描边即可，不必进 shader。

> 说明：上面的 AGSL 为对照参考片段（本仓库的构建链是 aapt2 + javac + d8，不含 Gradle，无法在此环境中编译验证）。碎银记 App 内实际生效的是 Web 版实现。

## 7. v4（构建 #41）：材质统一——大面积不挂折射，玻璃感来自材质与光

v3 的折射只挂在 Dock 与弹层上，页面主体仍是一排排实心白卡——「玻璃 App」里最占面积的部分反而不是玻璃。v4 把策略反过来：**真折射继续只挂小面积浮层（成本固定），大面积玻璃感交给「材质透」与「光跟随」**，不付任何合成层代价。

### 7.1 卡片薄玻璃化（不挂 backdrop-filter）

- 支持设备（`body.lg`）上把实心卡换成半透明材质：`.card` 90% 透、`.card2` 92%、磁贴/分类块/日期输入 72%（深色 88% / 78%），背景极光与相邻内容微微透出
- **为什么不给卡片挂折射**：卡片动辄 300×200px，位移只在棱边带宽内可见，中央纹丝不动，帧耗却按面积涨。半透明底色本身零合成层开销，是「大面积玻璃」唯一买得起的方式

### 7.2 指针跟随光斑（`initGlassGlow()`）

- document 级 `pointerdown/move/up` 委托，只对按中的玻璃面（`.card/.card2/.quick-strip/.today-summary/.coin-clock`）写 `--mx/--my` 两个变量（rAF 合帧），光完全由 ::before 的径向渐变呈现——低端机 JS 只写两个变量，亮度交给 CSS
- 堆叠细节：光层用 `z-index:-1`，但卡片默认不是堆叠上下文，负 z 会落到卡片背景**之后**（看不见）。解法是 `body.lg .lit{isolation:isolate}`——只在点亮时建堆叠上下文，让光落在「卡片底之上、内容之下」；松手移除 `.lit`，一切还原
- 伪元素分配：`.card/.card2/.today-summary/.type-toggle` 的 ::after 被棱镜环占用 → 光斑统一用 ::before；`.coin-clock` 的 ::before 是金色光斑 → 光斑用 ::after

### 7.3 toast 真折射

`TARGETS` 加入 `{sel:'.toast', bf:'blur(8px) saturate(130%)', wait:1}`——`wait:1` 与弹层同路径：等 420ms 入场动画落定再挂滤镜。toast 体积小、存活短（2s），是验证「折射可以低成本扩展到任意浮层」的最好样本。

### 7.4 顶栏滚动变实 + Dock 更透

- `.top-bar.scrolled`：blur 18→24px、饱和 130→150%、阴影拉远——内容滚过顶栏时玻璃「沉」下来，正文与顶栏层次更清楚（深色同步）
- Dock 基础透明度 .78→.74（SDF 态仍 .58），折射与背景极光更可感知；菲涅尔边缘强度 `--lg-rim` .58→.66

### 7.5 v4 实测结论

- SDF 探针通过；Dock / 弹层 / toast 三处滤镜挂载成功，toast 读回 `blur(8px) saturate(1.3) url(#lgSdf3)`
- 光斑：按下 `lit=true`、`--mx 11.2%` 跟随指尖、`isolation:isolate` 生效、松手还原
- 顶栏滚动后 `blur(24px) saturate(1.5)` 生效；全程 console 无应用级报错

## 8. v5（构建 #42）：背景纵深、低配取舍与全尺寸适配

v4 把材质铺满了页面，但背景仍是一块平铺底色，玻璃「透」出来的东西没有层次；同时低配设备上常驻玻璃层与极光动画仍在白烧电。v5 补的是**玻璃背后的那层世界**，以及「不同设备各退一步」的取舍。

### 8.1 背景纵深：固定渐变 + 天光 + 收敛层

- `.bg-aurora` 从纯色改成固定定位的纵向三段渐变：`--bg-top`（顶部偏亮）→ `--bg`（中部主色）→ `--bg-bottom`（底部收暗）。页面滚动时背景不跟随，内容在其上滑过——这是「玻璃压在纸面上」的观感来源
- `.bg-aurora::after` 再叠两层：顶部一层极淡白色径向（模拟天光打在纸面上），底部一层向内的收敛径向（让 Dock 附近自然变沉，内容不会「飘」）
- 深色单独校准为 `#0E0E17 → #0C0C12 → #08080D`，天光强度降到浅色的约 1/3，否则深色顶部会发灰
- 极光三团重新配比：紫 .30 / 蓝 .26（色相改到 120,158,232）/ 暖紫 .14，只保留「呼吸」级别的存在感；深色统一压到 .46

### 8.2 低配取舍：`lg-lite` 与前后台暂停

| 措施 | 触发条件 | 省下的开销 |
| --- | --- | --- |
| 模糊 14px → 9px（`--lg-blur-sm`） | `hardwareConcurrency<4` 或 `deviceMemory<4` | 每次重绘的降采样半径更小 |
| 关掉 `.coin-clock` / `.budget-reminder` 的 `backdrop-filter` | 同上 | 砍掉两层**常驻且面积不小**的采样（记账页最贵的两笔） |
| 极光动画 `animation-play-state:paused` | `lg-lite` / `perf-low` / `doc-hidden` | 后台不再有合成层每帧重绘 |
| 隔页 `visibility:hidden` | 与当前页距离 > 1 | 合成器跳过不可见页的布局/绘制/合成 |
| 刷新率门控（2.5s 后 32 帧中位 > 26ms 则卸 SDF） | 启动后实测 | 保住 60fps，退回 L1 毛玻璃 |

`doc-hidden` 由一次绑定的 `visibilitychange` 维护：切到后台标签页/应用退到后台时暂停极光，回到前台自动恢复。

### 8.3 全尺寸适配

- `@media(max-width:340px)`：压缩顶栏、页面内边距、卡片、快捷条、金额输入、分类格、账单行；320px 下隐藏时钟诗句只留时间。**修掉一处真实溢出**：记一笔页「日期 + 时间」同一行时，时间输入框右侧超出视口 46px（`scrollWidth 360 > 320`），改为日期 `flex:1`、时间固定 86px 后归零
- `@media(orientation:landscape) and (max-height:560px)`：横屏矮视口收顶栏/页面/弹层高度，并用 `--safe-top` 重新吸收安全区，避免内容被刘海或状态栏压住
- `@media(min-width:700px)`：平板把玻璃模糊提到 15px、饱和 175%、菲涅尔 `--lg-rim` 调到 .7，并给 `#app` 加一层外扩投影——大屏视距更远，玻璃需要更明确的边界，否则整个窗口会「糊」在桌面背景里
- `@media(prefers-contrast:more)`：加深 `--t2/--t3/--border/--glass-border`，玻璃卡提到 97% 不透明——系统要求高对比度时，玻璃必须让位给可读性
- `text-size-adjust:100%` 防系统字体放大破版；`overscroll-behavior:none` 防 iOS 回弹露白

### 8.4 v5 修复

| 现象 | 根因 | 修复 |
| --- | --- | --- |
| 深色下诗卡/星图卡变成白卡 | v4 的 `body.lg .card{background:rgba(255,255,255,.9)}` 特异性高于两卡自身的渐变材质 | 选择器加 `:not(.poem-card):not(.star-card)`，并移除星图卡的棱镜 `::before` |
| 手动切深浅色后状态栏颜色不跟 | 两条 `theme-color` 只按系统 `prefers-color-scheme` 生效 | `MutationObserver` 监听 `body` class，把两条 `theme-color` 都改写成当前实际背景色 |
| 储蓄目标数据缺字段时整页白屏 | 模板直接 `g.current.toFixed(2)`，`undefined` 抛错中断渲染 | 先 `Number(x)||0` 取值再格式化，进度按 `target>0` 兜底 |

### 8.5 v5 实测结论

- 390 / 320 / 768 / 横屏四种尺寸、四个页面巡检：`scrollWidth === clientWidth`，无横向溢出
- 滚动 120 帧：中位 16.7ms、p90 16.9ms、最大 19.9ms（稳定 60fps）；DOM 387 节点、DCL 约 238ms
- 可见 `backdrop-filter` 层 10 个（含隐藏页统计项）；记账页实际约 6 层，低配档再砍 2 层
- 深色切换、弹层、提交记账、快捷记账、删除二次确认、预算弹窗全部通过；console 无应用级报错

## 9. v6（构建 #43）：大 R 角与桌面悬浮屏

参考 iPhone 与小米 Fold 的机身曲率：元素越大，圆角必须跟着变大，否则会出现「卡片很大、四角很尖」的廉价感。v6 把圆角做成一套尺度，而不是逐处拍脑袋。

### 9.1 圆角尺度表

| 元素 | v5 | v6 | 依据 |
| --- | --- | --- | --- |
| 卡片 / 账单行 / 目标卡 | 18 | 26 | 约为卡片短边的 20%，接近 iOS 卡片的视觉曲率 |
| 弹层 | 22 | 30 | 弹层接近「面板」，更大的圆角能压住内部密集信息 |
| 底部面板 | 18/18/0/0 | 32/32/0/0 | 与 Dock 曲率呼应，上缘更柔 |
| Dock | 26 | 32 | 高度约 58px，32 接近胶囊但保留一点「跑道」感 |
| 输入框 / 表单 | 11~12 | 16 | 高度 42~46px，再圆就像按钮，16 更稳 |
| 分类格 | 14 | 20 | 约 24% 短边，接近 App 图标的 squircle 比例 |
| 成就格 | 12 | 24 | 格子更大，圆角同比放大 |
| 320 小屏档 | 16 / 17 / 13 | 22 / 24 / 18 | 小屏等比缩小，但仍明显大于 v5 |

### 9.2 圆角变大后必须同步的部分

- **跟随容器半径的伪元素**：`.bottom-nav::before/::after`、`.nav-indicator::before`、`.modal::before/::after`、`.card::after` 棱镜环、`.widget-box::before`。只改外层不改内层，会在四个大角处露出一圈旧弧线，像贴了两层边。
- **导航指示器**：Dock 32 → 指示器 26、内圈 25，保持「胶囊套胶囊」的同心关系。
- **阴影**：圆角越大，边缘周长越长，原来的 20px 阴影会显得「贴地」。`--shadow` 提到 `0 10px 26px`，光更散，卡片才浮得起来。
- **玻璃高光**：顶部 inset 高光在 32px 角上会被集中反射，深色下保持低透明度，避免四角发亮。

### 9.3 桌面「悬浮屏」

```css
@media (min-width:700px) and (min-height:640px){
  body{display:flex;align-items:center;justify-content:center;padding:18px 0}
  #app{width:min(480px,100%);height:calc(100dvh - 36px);max-height:980px;
    border-radius:44px;
    box-shadow:0 36px 90px rgba(42,36,96,.24),0 10px 30px rgba(42,36,96,.12),
      0 0 0 6px rgba(255,255,255,.62),0 0 0 7px rgba(98,89,214,.14),
      inset 0 0 0 1px rgba(255,255,255,.5)}
}
```

44px 约为 480px 版式的 9%，与 iPhone 机身 R 角、小米 Fold 外屏观感接近；再大就会裁到顶栏标题与 Dock 两端。

关键点是 `#app` 已有 `contain:layout`——它让内部 `position:fixed` 的 Dock、弹层、toast 以 `#app` 而不是视口为包含块，所以机身圆角 + `overflow:hidden` 能干净裁切，不需要给每个浮层再写一套定位。

### 9.4 v6 实测

- 390 / 320 / 768 三档截图与计算样式核对：卡片 26px、Dock 32px、弹层 30px，320 档 22 / 24 / 18
- 桌面帧 `480×980 @ 768×1024`，`border-radius:44px`，四周留白约 18~22px，投影与机身环完整
- 四页巡检 `scrollWidth === clientWidth`；提交、快捷记账、删除确认、预算弹窗回归通过，无 pageerror
