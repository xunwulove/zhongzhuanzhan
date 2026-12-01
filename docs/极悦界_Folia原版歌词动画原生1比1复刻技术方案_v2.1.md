# 极悦界 Folia 原版歌词动画原生 1:1 复刻实施方案

> **版本：2.1（实施规格补全版）**  
> **日期：2026-11-30**  
> **用途：供豆包 AI 阅读、理解项目约束、审查现有代码并分阶段实施。**  
> **上游基线：** `chthollyphile/folia-major`，commit `a82d000d077e4731427bff895db5dc6b3c3c8c7b`。

## 阅读说明与执行摘要

本文是极悦界 Folia 原生移植的统一执行依据。结构按“项目决策 → Folia 复用与审计 → 18 种模式 → 统一渲染架构 → 可复用开源能力 → 自动配色 → 实施与验证 → 豆包执行指令”组织。原有重复的渲染基础设施、验证策略和开源选型内容已合并，不再通过持续增加平行章节堆叠要求。

**当前已确定的关键决策：**

- Folia 只作为沉浸播放页的一套全局样式，不建设复杂自定义编辑器或参数面板。
- 正式技术路线为 Android 原生渲染；WebView 路线已废弃。原 WebView PoC 仅保留为研究记录，不合并主干，也不继续修复。Folia 动态画面的默认最终输出由一个 Native Visualizer Host 和统一 GLES 合成链负责；Skia/Android Canvas 是按需使用的二维资产生产或离屏绘制工具，不默认建立第二套独立动态 Surface。
- 目标是尽可能复用 Folia 原版资产、算法、轨迹、参数和时间行为，不接受只做“外观相似”的重画。
- 18 种内建模式均纳入长期移植范围，但应先盘点极悦界已有成果；难度表不是剩余工作量表。
- 共享渲染基础设施应服务各模式，而不是把 18 种效果统一成一种视觉模板。
- 默认采用单一动态 Canvas/Surface 与统一渲染 Runtime；统一渲染宿主不意味着简化 Folia 原版动画，18 种模式的原版算法、图层、时序和视觉效果必须完整保留或等价实现。
- **整体架构沿用统一 Canvas + 统一 Folia Runtime，不改为 ProjectM 完整引擎架构。** ProjectM 定位为原生 GLES 渲染技术的重点参考及候选代码复用来源，优先研究其 GL 线程、Shader、Texture/FBO、Feedback、Render Pass、转场、资源缓存和移动 GPU 优化；不得用 MilkDrop/Preset Runtime 替代 Folia 的 18 种效果模块。
- Folia 原版有明确默认值时直接采用；无默认值或存在产品取舍时，必须交由用户决定。
- 验证采取风险驱动和变更驱动方式：保留必要验证，不对没有变化且已有充分证据的内容重复全量验证。

**重要事实边界：** 本文中对 Folia 模式的难度评估属于源码结构和渲染技术路径层面的工程判断；极悦界依赖配置属于仓库文件核查结果。任何“已实现”“可运行”“性能达标”结论仍须以极悦界当前代码、构建结果和实际证据为准。

---

## 1. 项目目标、产品边界与已确定决策

本文定义将 Folia 原版歌词动画迁移到极悦界 Android 原生渲染环境的目标架构、移植边界、18 种内建动画的工程难度和统一渲染基础设施方案。项目已有部分动画移植成果，后续应以现有实现为起点，按实际差距开展必要检查，不得为了形式完整而重复验证已经有充分证据的部分。

本文包含对锁定版本 Folia 模式清单、入口和部分核心模块的代码核对，以及基于渲染技术路径的工程难度评估。该评估不是所有文件的逐行审计，也不代表所有效果已经完成 Android 移植。对于极悦界已经实现的效果，应先盘点现有代码与实际运行情况，只针对接口、视觉差异、性能或稳定性风险做必要验证。

上游基线：

- 仓库：[`chthollyphile/folia-major`](https://github.com/chthollyphile/folia-major)
- 锁定 commit：`a82d000d077e4731427bff895db5dc6b3c3c8c7b`
- 上游版本信息：曾识别为 0.8.2；实施前须再次核验，不得静默切换基线。

### 项目目标与已确定决策

1. 目标是尽可能完整地迁移 Folia 原版视觉资产、绘制算法、动画行为、歌词表现和时间行为，而不是重新设计一套“看起来像 Folia”的动画。
2. 正式路线采用 Android 原生渲染：OpenGL ES（优先 GLES 3.0）承担高频 GPU 动画；Skia/RN 层承担适合二维绘制和交互的内容；播放业务继续由极悦界现有播放器体系负责。
3. **WebView 路线已由项目方明确废弃。** 不再继续修复 WebView stage handshake、消息桥、时钟同步或 WebView 内核兼容性；原 WebView PoC 分支保留为研究记录，不合并 main。
4. 先完成源码和资源审计，再建立最小原生渲染闭环；不得未经审计就大规模重写或自行仿制视觉效果。
5. 每种 Visualizer、每类歌词效果独立验收；单个效果通过不代表整个 Folia 系统完成。

这是本次修订新增的产品决策，必须作为实现边界执行。

**Folia 在极悦界中只作为沉浸播放页的一套全局视觉样式。项目不需要提供复杂的自定义能力，不建设独立 Visualizer 编辑器、动画参数面板、预设管理器或复杂配置系统。**

移植目标聚焦于“默认形态的高保真复刻”，包括默认图案、默认动画轨迹、默认配色、默认图层关系、默认歌词排版、默认音频响应，以及默认播放/切换行为。

### 默认值与用户决策的边界

- **Folia 原版存在明确默认值：** 直接采用上游默认值，尽量保持原样，不额外暴露为用户可调选项。
- **Folia 原版存在多种样式，但项目尚未指定采用哪一种：** 先列出原版选项、差异和实际效果，提交用户决定；未经确认不得擅自选择。
- **Folia 原版没有默认值，或同一效果存在多个合理初始形态：** 整理选项及影响，明确标记为“待用户决策”，不得自行创造默认值。
- **某项配置只是实现层参数、技术兼容参数或性能开关：** 工程可根据设备能力选择合理实现；但如果会改变可见效果，必须说明差异并取得确认。
- **只有用户明确提出需要自定义时，才增加对应产品设置。** 不得把 Folia 内部可调参数全部映射成极悦界 UI 设置。

### 默认形态决策表

### 18 种模式的默认形态核实规范

每种模式必须核实以下维度（不适用时注明原因）：模式 ID 和注册默认项；背景来源/模式/资源/透明度；主体图案、装饰、纹理、模型和粒子；歌词字体、字号、字重、行数、行距、对齐、位置、滚动及逐字/逐词高亮；动画初始状态、入场/循环/退场轨迹、时长、缓动、相位和随机参数；音频响应开关、数据源、频段、灵敏度、平滑和衰减；默认色彩、渐变、透明度、混合、发光和后处理；逻辑画布、DPR、裁剪和方向变化；切歌、暂停、恢复、seek、无歌词、无封面及资源加载失败行为。

| 状态 | 判定 | 处理方式 |
|---|---|---|
| 源码明确默认 | 有唯一可追踪默认值，运行时无覆盖 | 直接采用并记录来源 |
| 运行时计算默认 | 由设备、歌词、封面或状态计算 | 记录规则、输入并验证代表场景 |
| 多选项无唯一默认 | 上游提供多个选项，无法确认产品选择 | 展示原版选项和差异，交用户决定 |
| 无默认值 | 上游未提供默认值或需产品指定 | 不得自行补值，交用户决定 |
| 证据不足 | 依赖链不完整或只能动态观察 | 保持未确认，补充动态验证 |

提交用户决策时，必须提供问题、原版选项、源码/截图/视频证据、体验差异、技术成本与风险、建议方案及待确认项。不得把工程师偏好包装成 Folia 默认值。用户确认后，将决定和影响范围记录回总表。


源码审计阶段必须建立下表，逐个效果填写。没有明确默认值或需要产品取舍的项目，在获得用户确认前不得擅自定案。

| 效果/模块 | Folia 原版默认值 | 可选形态及差异 | 决策状态 | 用户确认/备注 |
|---|---|---|---|---|
| Visualizer 效果类型 | 待源码审计 | 待审计 | 待核实/待用户决策 | 不得臆测 |
| 背景模式 | 待源码审计 | 待审计 | 待核实/待用户决策 | 不得臆测 |
| 歌词动画样式 | 待源码审计 | 待审计 | 待核实/待用户决策 | 不得臆测 |
| 图案/装饰形态 | 待源码审计 | 待审计 | 待核实/待用户决策 | 不得臆测 |
| 音频响应模式 | 待源码审计 | 待审计 | 待核实/待用户决策 | 不得臆测 |
| 主题/配色策略 | 待源码审计 | 待审计 | 待核实/待用户决策 | 不得臆测 |

## 2. Folia 原版复用原则与源码审计要求

本项目必须遵守：

> **原版资源优先于重新实现；原版算法优先于自行仿制；原版动画轨迹优先于重新设计。**

凡是 Folia 上游已经存在且在技术条件允许范围内可以复用的资源、算法和参数，必须先评估直接复用或最小改造移植。不得未经论证便重新绘制、重新设计，或用“看起来相似”的自制效果替代。

### 复用优先级

| 优先级 | 策略 | 适用情况 |
|---|---|---|
| P0：原样复用 | 直接使用原始资源文件或源码实现，不改变视觉内容与行为 | 图片、SVG、纹理、图案资源、静态配置、可直接兼容的 shader/路径数据 |
| P1：最小适配 | 保留原始算法、参数、输入输出和时间行为，只替换平台接口或语法 | WebGL shader 转 GLES、浏览器时钟替换为媒体时钟、资源加载器替换 |
| P2：等价重实现 | 原始实现依赖浏览器专有 API，无法直接移植时，在 Android 侧实现等价行为，并以对照测试证明 | DOM/CSS 布局、Canvas API、Web Audio AnalyserNode 等 |
| P3：替代方案 | 只有确认原版资源/算法无法复用且记录原因后，才允许设计替代实现 | 缺失的系统能力、不可移植依赖或性能/兼容性阻断项 |

### 必须盘点的 Folia 原版资产

| 资产类别 | 必须寻找的内容 | 移植要求 |
|---|---|---|
| 图案与图形 | 原版图案、形状、装饰元素、图标、线条、几何构件、背景元素 | 优先直接复用 SVG、图片、矢量路径或几何数据，不得仅凭外观相似自行重画 |
| 图片与纹理 | PNG、JPEG、WebP、SVG、纹理贴图、噪声图、渐变图、遮罩、图集 | 保留原文件、尺寸、色彩、alpha、采样方式、纹理坐标和映射关系 |
| Shader 与材质 | 顶点/片元 shader、材质参数、uniform、纹理采样、混合与深度配置 | 尽量保留原始 shader 逻辑，只做 GLES 必要适配 |
| Mesh 与几何 | 顶点、索引、UV、法线、拓扑、生成规则、模型/网格构造代码 | 保留原始几何定义和生成参数，不用近似形状替代 |
| 运行轨迹与动画 | 路径、关键帧、时间轴、位移/旋转/缩放/透明度曲线、缓动函数、循环规则、相位关系 | 逐项复用原始曲线和时序，不可只复刻起点终点或凭感觉调整 |
| 粒子系统 | 粒子生成分布、数量、生命周期、速度、加速度、随机种子、轨迹、消散与重生规则 | 保留生成规则和参数分布；随机效果应支持固定 seed 的可重复测试 |
| 图层与合成 | 层级顺序、相机、viewport、blend mode、mask、render target、后处理链 | 逐项还原，不能只保留 shader 而忽略相机、混合、深度和后处理 |
| 色彩与视觉参数 | 色板、渐变 stop、透明度、描边、阴影、发光、模糊、噪点、色彩空间 | 沿用原始数值、颜色空间和混合规则，不凭目测重新配色 |
| 歌词排版 | 字体文件/字体族、字号、字重、字距、行距、对齐、描边、渐变、逐字高亮规则 | 优先复用原字体与参数；无法使用时记录替代字体及差异 |
| 时间与音频响应 | 动画时间映射、节拍/频段驱动参数、平滑系数、衰减、峰值保持等 | 保留原始数学关系与参数，仅替换数据来源或平台接口 |

### 禁止事项

- 不得因为原生实现更方便，就把原版图案改成自制 Canvas/Skia 绘图。
- 不得把原版动画路径改成手写的近似位移、旋转或缩放曲线。
- 不得把原版粒子系统替换成数量、速度或分布明显不同的简化粒子。
- 不得只移植 shader 片段，却丢弃原版 mesh、camera、uniform、blend、depth、FBO 和后处理配置。
- 不得以“肉眼看起来差不多”作为资源复用或 1:1 完成的证据。
- 任何无法复用或必须修改的资产，都必须写明原始位置、修改原因、影响范围、替代方式和对照验证结果。

### 资产登记表字段

每个效果的资产登记至少包含：

1. 资产 ID、效果名称及所属 Visualizer；
2. 上游 commit 和原始文件路径；
3. 资产类型及依赖链；
4. 原版用途、加载方式和运行时更新方式；
5. 复用级别（P0/P1/P2/P3）；
6. 修改内容与原因（无修改也要明确标注）；
7. 原版参数与移植参数；
8. 验证证据（固定输入截图、关键帧、轨迹数据、数值比对、设备测试）；
9. 尚未解决的差异和风险。

必须以锁定 commit 为唯一审计基线。审计重点不是只找 shader 文件，而是从每个效果入口追踪完整依赖链：

**配置 → 资源加载 → geometry/mesh → camera/material → shader/uniform → 动画时间与参数 → render target → blend/post-process → 最终合成。**

每种效果都要审查：

- 入口与注册：效果名称、配置结构、默认值、生命周期和切换机制；
- 资源清单：图片、SVG、纹理、字体、shader、模型/几何、噪声/遮罩和图集；
- 绘制链：渲染器、相机、mesh、材质、uniform、纹理单元、深度/混合、FBO 和后处理；
- 动画链：时间源、关键帧、路径、缓动函数、循环、随机数、状态切换和暂停恢复行为；
- 歌词链：歌词数据结构、逐字时间戳、排版、字体、当前行/下一行切换、高亮进度与滚动逻辑；
- 音频链：AnalyserNode 或其他输入、FFT 参数、频段映射、平滑、峰值保持和幅度归一化；
- 平台依赖：DOM、CSS、Canvas、WebGL、Web Audio、requestAnimationFrame、字体加载和图片解码；
- 默认形态：明确记录原版默认值；无明确默认值的列入用户决策清单；
- 复用等级：逐项标记 P0/P1/P2/P3，P2/P3 必须写明原因。

### 审计交付物

### 文件级源码审计与依赖追踪

审计不能止于模式入口文件列表。每种模式必须从注册表、路由或工厂入口出发，追踪静态/动态 import、运行时创建、共享工具、资源引用和销毁逻辑，直到所有影响最终画面的依赖均有归属。

每种模式建立独立记录，至少包含：模式 ID 与上游 commit；注册/配置/运行时/销毁入口；直接、间接和动态依赖的真实相对路径；资源路径、格式、尺寸/字体信息、引用点和加载方式；CPU/GPU 绘制阶段、几何、坐标系/相机、材质、Shader、纹理、RenderTarget、混合和后处理；时间源/单位、关键帧/曲线、状态机、循环、随机数、暂停/恢复/seek；浏览器 API 调用点；默认值声明、合并、运行时覆盖和最终生效值；P0-P3 复用判断及 Android 映射；证据与确认状态。

审计规则：
1. 不得只搜索同名文件；必须确认注册、路由、动态加载和运行时工厂链。
2. 共享依赖单独登记，并列出使用它的模式。
3. 静态资源记录原始路径、引用点和加载方式；未被模式引用的文件不能算作该模式资产。
4. 运行时生成的几何、纹理、粒子和图案，记录生成函数、参数、随机数来源和生成时机。
5. 默认配置追踪“声明值—配置合并—运行时覆盖—最终生效值”。
6. 每个浏览器 API 记录调用点、输入输出、时钟/精度语义、生命周期和 Android 替代方案。
7. 结论必须有真实路径、符号名或可定位证据；无证据写“未确认”，不得编造。
8. 入口、依赖、资产、绘制链、动画链、默认值和平台 API 均登记后，才可标记该模式“源码审计完成”。


1. 每种 Visualizer 的源码依赖树和原始文件路径清单；
2. 原版视觉资产目录：图案、图片、纹理、SVG、Shader、Mesh、字体、配置；
3. 动画资产目录：运行轨迹、关键帧、缓动、粒子规则、时间映射；
4. 原版参数快照：颜色、尺寸、混合、相机、后处理、FFT 与平滑参数；
5. 默认形态决策表；
6. Web API 依赖表及 Android 对应实现策略；
7. 可复用比例按资产/模块逐项核算，不允许主观估算；
8. 未确认项、阻断项、待用户决策项单独列出。

## 3. 18 种内建模式与移植难度

### 评估范围与口径

本节以 Folia 锁定 commit `a82d000d077e4731427bff895db5dc6b3c3c8c7b` 的内建模式清单为基准。模式清单位于 `src/types/visualizerModes.ts`，共 18 种：

Cadenza、Cappella、Claddagh、Classic、Diorama、Nebbia、Fume、Hanabi、Lumiere、Machi、Metaphor、Monet、Partita、Pendolo、Sonnet、Still、Tempera、Tilt。

难度评估指 Android 原生移植的工程复杂度，不等于视觉价值、运行性能或最终完成质量。难度主要由渲染范式、场景组织、资源链、动画时间轴和平台专有 API 决定。由于部分模式已经在极悦界移植，表中难度不能直接当作剩余工作量；实际排期必须先看当前代码的完成状态和可复用成果。

难度等级：
- **低：** 以文字布局和常规二维绘制为主。
- **中低：** 有专门布局或轻量动画，但不依赖复杂 GPU 场景。
- **中：** 有独立布局/Canvas 动画/资源组织，需要专门适配。
- **中高：** 多层绘制、复杂时间轴、缓存或专用运行时。
- **高：** 专用 Canvas/WebGL/Pixi/Three 渲染链路，依赖较多。
- **很高：** 复杂 GPU 管线、3D 场景、多个渲染阶段或大量场景资源。

### 逐模式难度表

| Folia 模式 | 初步移植难度 | 主要代码/技术特征 | 原生移植重点 |
|---|---|---|---|
| Still（静态） | 低 | `still/VisualizerStill.tsx`；以文字呈现为主 | 字体、排版、颜色和尺寸参数 |
| Classic（流光） | 低 | `classic/Visualizer.tsx`；歌词逐字/逐词表现、发光与时间轴 | 逐字时间同步、文字测量、Glow 和动画曲线 |
| Tilt（倾诉） | 中低 | `tilt/VisualizerTilt.tsx`；倾斜文字、字符偏移和分行布局 | 字符定位、旋转、动态分行和字体测量 |
| Partita（云阶） | 中 | `partita/VisualizerPartita.tsx`、`partitaLayout.ts`、`PartitaChunk.tsx` | 分块布局、列/阶梯结构、块间过渡和逐字表现 |
| Cappella（群唱） | 中 | `cappella/VisualizerCappella.tsx`、消息行/气泡组件及头像表情资源 | 气泡布局、消息时序、原版头像/表情资源加载 |
| Claddagh（回环） | 中 | `claddagh/CladdaghRingLine.tsx`、`claddaghTimeline.ts`、布局和 Glow 模块 | 曲线文字排布、字符角度、环形轨迹与媒体时钟同步 |
| Cadenza（心象） | 中高 | `cadenzaPreparedState.ts`、片段和 placement 等预处理模块 | 歌词预处理、片段布局、位置规划和多层动画 |
| Monet（莫奈） | 中高 | `VisualizerMonet.tsx`、`MonetLyricsRail.tsx`、`MonetPortraitImage.tsx`、背景处理管线 | 海报式布局、图片/封面处理、歌词轨道、装饰层和切歌交接 |
| Fume（浮名） | 高 | `VisualizerFume.tsx`、`fumeArticleLayout.ts`、`fumeCamera.ts`、Canvas stage | 全文布局、文字块缓存、二维镜头运动和画布资源管理 |
| Pendolo（时计） | 高 | `PendoloClockworkCanvas.tsx`、`pendoloClockworkWebGL.ts`、Canvas 2D 绘制路径 | 齿轮/机械几何、运动关系、WebGL 与 2D 绘制一致性 |
| Diorama（镜台） | 很高 | Three.js / React Three Fiber；`DioramaScene`、`CameraRig`、粒子场和 camera path | 三维场景、相机轨迹、几何、粒子、场景段落与切换 |
| Metaphor（隐喻） | 很高 | `createMetaphorRuntime.ts`、camera、figures、glyphs、palette 和 shader 模块 | 程序化几何、图形图集、碰撞/形态变化、Shader 和镜头 |
| Machi（町景） | 很高 | `createMachiRuntime.ts`、engine、scenes、beat effects | 城市场景、环境状态、天气/灯光、镜头和节拍特效 |
| Nebbia（雾笺） | 很高 | 自建 WebGL2；`nebbiaGl.ts`、fog/mask/noise/snow 等模块 | 多通道 Shader、纹理/FBO、雾玻璃、水珠、透明合成和能力降级 |
| Hanabi（花火） | 很高 | PixiJS；`createHanabiPixiRuntime`、`program.ts`、scene/catalog/粒子模块 | 分镜编译、场景树、粒子、装饰纹理、转场和缓存 |
| Lumiere（绘光） | 很高 | PixiJS + GLSL；`createLumierePixiRuntime`、`lightFieldShader.ts`、light rig | 体积光场、烟雾/光束公式、Rig、纹理和多层合成 |
| Sonnet（商籁） | 很高 | PixiJS；`sonnetProgram.ts`、semantic、shot 和 scene builder 模块 | 确定性 PV 时间轴、分镜系统、动态图形、文字和转场 |
| Tempera（凝彩） | 很高 | PixiJS；`temperaProgram.ts`、shot profiles、composition 等模块 | 构图程序、纸片/图形图层、纹理、滤镜、景深和转场 |

以上是技术路径层面的初步难度判断。模式内部的具体默认形态、资产数量、完整依赖边界和当前极悦界实现覆盖率，需以相应源码和项目现状为准；不得仅凭该表推断某模式尚未实现或需要重写。

### 按渲染技术归类

| 渲染技术族 | 涵盖模式 | 共性基础能力 |
|---|---|---|
| 文字/二维动画 | Still、Classic、Tilt、Partita、Cappella、Claddagh、Cadenza、Monet | 字体测量、歌词布局、二维变换、透明合成、图片资源和动画时间轴 |
| 专用 Canvas 2D | Fume | 离屏绘制、文字块缓存、视口/相机变换、缓存失效管理 |
| Canvas 2D + WebGL | Pendolo | 2D 绘制后端、GLES 绘制后端、机械几何和统一时间输入 |
| Three.js / React Three Fiber | Diorama、Metaphor、Machi | 场景图、相机、Mesh、材质、灯光、粒子、纹理和后处理 |
| 自建 WebGL2 | Nebbia | GLES 程序管理、多纹理、FBO、浮点纹理能力探测、Shader 管线 |
| PixiJS / WebGL | Hanabi、Lumiere、Sonnet、Tempera | 场景树、Sprite/Mesh、纹理池、批处理、滤镜、渲染目标和分镜调度 |

核心结论：18 种模式不应被实现成 18 套彼此隔离的渲染系统。应先建立共享的原生渲染基础设施，再让各模式以独立效果模块接入。共性能力复用，但不能为了统一而抹平各模式独有的场景、材质、轨迹和视觉规则。

## 4. 统一原生渲染架构与关键技术实现

| 层级 | 职责 | 边界 |
|---|---|---|
| React Native 业务层 | 播放页 UI、歌词数据管理、主题/封面/用户交互、组件生命周期 | 只传递状态与用户操作，不做高频动画计算 |
| Native Adapter | 将播放器状态、媒体时钟、歌词时间轴、音频特征转换成稳定原生接口 | 处理 seek、pause、buffer、切歌、播放速度变化与 generationId |
| Folia Visualizer Core | 承载迁移的 shader、mesh、动画曲线、参数映射、效果配置 | 尽量保持原版算法，平台差异通过适配层隔离 |
| GLES Renderer | EGL/GLES 上下文、纹理、buffer、FBO、绘制和合成 | 高频 GPU 渲染，不依赖 JS 帧循环 |
| Skia / 2D Renderer | 适合二维绘制的歌词文字、描边、渐变和装饰层 | 只有确认原版效果可等价表达且合成正确时使用 |
| Android 播放/音频层 | 继续使用项目现有播放器；在可行位置获取音频分析数据 | 不重复解码音频，不阻塞音频输出线程 |

### 技术选型

- 优先评估 OpenGL ES 3.0；只有目标设备或具体效果确有需求时，再制定 GLES 2.0 降级路径。
- 使用 GLSurfaceView 或自建 EGL/Surface 封装原生渲染组件；最终选择由项目 Android 架构、Surface 合成 PoC 和生命周期测试决定。
- RN 侧通过原生组件传递低频状态，GL 线程独立完成绘制。
- 使用 Choreographer 提供帧调度/时间戳，GL 线程执行绘制；避免 JS requestAnimationFrame 与原生定时器双重驱动。

### Shader 与 WebGL 迁移

- 保留原始 shader 数学逻辑、uniform 名称/语义、采样坐标和参数范围；只做必要的 GLSL ES 语法、precision、扩展和接口适配。
- 逐项核对 WebGL 与 GLES 的纹理坐标方向、Y 翻转、坐标系、矩阵约定、sRGB/线性空间、alpha 预乘、混合模式和精度。
- 不要把 shader 文件孤立迁移；必须同时迁移其依赖的 vertex attributes、uniform、纹理、mesh、camera、render target 和 blend state。
- 若 Folia 使用 three.js，必须审计 renderer/material/camera/scene/render target/post-processing 行为，并在 GLES 侧实现等价配置。

### 动画时钟

- 动画进度必须以媒体时钟为权威，不能仅依赖累计帧数或渲染帧率。
- 使用播放器 media time 与 monotonic clock 外推，并正确处理 pause、buffer、seek、切歌、播放速度变化和音轨切换。
- 切歌使用 generationId 或等价机制，防止上一首歌的异步歌词/音频数据进入新一首歌。
- 帧调度与动画时间分离：Choreographer 负责何时绘制，媒体时钟负责当前应呈现的动画状态。

- Skia 可用于歌词文字、描边、渐变、噪点、装饰件等二维内容，但应先确认 Folia 原版相应部分的实现方式，以及 Skia 能否等价表达。
- 优先复用原版字体文件、字号、字重、字距、行距、描边、阴影、渐变和排版参数；不能只按截图目测重建。
- 如果原版图案本身由 WebGL/Shader 绘制，不应为了方便将其改成 Skia 手绘；应优先迁移其原始 GPU 绘制逻辑。
- 如果 GL 与 Skia 使用独立 Surface，必须验证透明度、Z-order、裁剪、旋转、缩放、刷新同步和设备合成；必要时考虑统一渲染 Surface。
- 极悦界现有形状绘制经验可以作为工程参考，但不能替代 Folia 原版图形资产。

- 播放仍由极悦界现有 ExoPlayer/TrackPlayer 体系管理，不在 WebView 或 JS 层二次解码。
- 先审查仓库实际 TrackPlayer 与 ExoPlayer 版本、音频输出路径及 AudioProcessor 扩展点；不得假定现有播放器必然暴露完整 PCM。
- 若能在原生音频处理链获取 PCM，优先在 Kotlin/原生侧完成 FFT 与特征计算；通过 direct ByteBuffer、双缓冲或低频聚合事件传递结果。
- FFT 不得阻塞音频输出线程；采用独立工作线程、环形缓冲或无锁/低锁数据交换。
- Android Visualizer API 可作为受限备选，但其数据范围、权限、采样率和设备差异必须验证，不能默认等价于原版 Web Audio 输入。
- 保留 Folia 原版 FFT size、频段映射、平滑系数、峰值保持、归一化和参数驱动关系；替换数据来源时要做数值校准。

| 数据 | 建议来源/传递方式 | 要求 |
|---|---|---|
| currentTime / mediaTime | 播放器原生时钟，经 Native Adapter 提供 | 单调、可外推；seek/暂停/倍速后正确重置 |
| playing / buffering | 播放器状态 | 区分播放、暂停、缓冲、结束和错误 |
| 歌词行/逐字时间戳 | 现有歌词数据层，经结构化接口传入 | 保留原始时间戳精度和逐字同步规则 |
| 封面/主题/配色 | RN 低频 props 或原生资源句柄 | 避免每帧传输大对象或重复解码图片 |
| 音频特征 | 原生音频分析线程到 GL 渲染侧的共享缓冲 | 带时间戳和 generationId，避免旧帧串入 |
| 渲染参数 | 原生 Core 内部计算，少量状态由 RN 更新 | 渲染线程不等待 JS 回调 |

### 统一 Canvas + 统一渲染 Runtime（默认实施原则）

**默认采用一个统一的动态渲染宿主（Single Canvas / Single Surface）和一个统一渲染 Runtime。** 这是极悦界的默认架构方向，不把每个动画图层、粒子层或装饰层分别创建为独立 Android View、Canvas、TextureView 或 Surface。所有需要连续刷新的动态内容，原则上在同一个原生渲染宿主中完成，由 Runtime 统一调度和合成。

这里的“一个 Canvas”指一个对外的连续动态绘制载体/渲染 Surface，不是把整个 Folia 场景压扁成一张静态图片，也不是要求内部只能有一个绘制步骤。Runtime 内部仍可保留多个逻辑图层、Scene Node、Display Object、RenderPass、离屏 RenderTarget、纹理和缓存；它们通过同一渲染上下文和最终合成链组织，不应无必要地拆成多个 Android Surface。确有证据表明某个内容适合静态原生 View/Image 或低频缓存时，可以放在动态 Canvas 之外，但不得因此为每个动态层新增独立 Surface。

**最高优先级原则：统一 Canvas 和统一 Runtime 是渲染架构的统一，不是动画效果的简化。** 移植必须以 Folia 原版视觉表现、动画行为、时间关系、图层顺序和默认参数为目标。不得因为统一渲染架构而删减、简化、合并掉有独立视觉意义的原版图层，也不得把 18 种模式改造成同一种通用动画模板。

实施要求：

1. **保留模式独立性。** 18 种模式各自保留原版的绘制算法、场景组织、资源、图层关系、动画曲线、粒子规则、随机行为、时间映射和默认参数。统一的是宿主、资源生命周期、帧调度、媒体时钟、渲染上下文与合成入口，不是模式内部的视觉设计。
2. **内部允许多层、多 Pass。** 背景、主体、粒子、环境效果、辉光、遮罩、文字和装饰仍按原版结构组织。需要离屏缓冲或后处理时，在统一 Runtime 的 RenderGraph / GLES 或相应后端内部完成；多个 RenderPass/FBO 不等于多个 Android Canvas/Surface。
3. **完整迁移原版效果。** 对 Pixi/WebGL/Three.js 特有的 Shader、Blend、Filter、Mask、RenderTarget、Camera、Mesh、粒子和后处理语义，先核对 Folia 源码与完整依赖链。目标后端没有同名 API 时，应实现等价绘制行为，或增加必要的原生扩展；不得直接删除效果、用近似静态图替代，或以“统一架构不支持”为由降级。
4. **允许必要的技术适配，不允许无说明的视觉损失。** Skia、GLES 与原版 Pixi/WebGL 的 API 和像素语义并非处处一一对应。对坐标系、混合模式、预乘 Alpha、色彩空间、滤镜顺序、采样精度、抗锯齿和时间行为，必须做语义映射。确实无法完全等价的项目应记录具体差异、影响范围和备选实现，提交项目方确认；不得把有损替代标记为 1:1 完成。
5. **静态与动态内容分流。** 不变化的背景、封面或可缓存内容可使用原生 Image/View、纹理或 Picture 缓存；连续动画、粒子和需要逐帧合成的内容集中在统一动态 Canvas。缓存只减少重复绘制，不得改变原版动画时序或视觉细节。
6. **统一调度与时间。** 由统一 Runtime/帧调度器驱动绘制，各效果读取同一权威媒体时钟；不得为每个图层创建独立定时器或 JS 帧循环。帧率变化只影响采样频率，不得改变动画速度、粒子生命周期或歌词同步。
7. **控制 Surface 数量。** 不把“每个图层一个 Canvas/Surface”作为默认实现，也不把多个 Canvas 作为无条件折中方案。只有存在明确的平台约束或经过整体验收证明确有必要时，才允许增加额外 Surface，并记录其用途、合成成本和生命周期。

**原版动画完整性判断：** 从架构上，一个统一 Canvas + Runtime 完全可以承载 Folia 原版的多层动画；它不会天然限制 18 种模式的视觉复杂度。是否达到原版效果，取决于是否完整迁移各模式的资源、算法、场景结构、GPU 能力和时间行为，而不是 Canvas 数量。对于原版依赖的高级 GPU 效果，必须在统一 Runtime 内提供等价实现或原生扩展。架构可行不等于当前移植已经完成，任何模式的完成状态仍以实际代码和对照证据为准。

**验收原则：** 以 Folia 原版默认形态为基准，做必要的整体视觉与行为对照，并验证统一宿主的稳定性、帧时间、CPU/GPU、内存和 Surface 生命周期。无需把每个内部图层或每项优化拆成独立 A/B、消融实验或开发前置门槛；只有整体结果不达标、出现具体视觉回归/性能问题，或某项效果存在明确技术阻断时，才追加针对性诊断。

### 渲染拓扑收敛：一个动态输出、统一 GLES 最终合成

本方案中的“单一动态 Surface”是默认产品与工程目标，不代表内部只有一个绘制步骤。为避免 Skia、GLES、Filament 各自形成独立动态输出链，明确以下约束：

1. **Folia 动态画面的默认最终输出后端为统一 GLES Renderer。** Native Visualizer Host 管理一个主要动态 Surface、一个明确归属的 EGL 生命周期和统一 GL 绘制线程；所有动态图层最终进入同一合成链。
2. Folia 原版需要的 Shader、Mesh、粒子、反馈纹理、FBO、后处理和最终合成直接由统一 GLES RenderGraph 承担。逻辑图层和 RenderPass 可以很多，但不得因此创建多个 Android 动态 Surface。
3. **Skia 不默认作为与 GLES 并列的独立动态 Surface 后端。** 优先将其用于文字测量/字形栅格化、路径和图形资产生成、离屏绘制、缓存或纹理生产；需要参与最终动态画面的结果，应通过可验证的纹理/位图上传或受支持的 GPU 共享路径进入统一 GLES 合成。
4. 不得假设 Skia 与自建 EGL/GLES Renderer 自动共享 GPU Context、纹理或同步状态。任何 GPU 纹理互操作必须明确 Context 共享条件、纹理格式/所有权、同步栅栏、资源释放和设备兼容性；若做不到，采用受控离屏栅格化/上传，或由 GLES 原生实现对应绘制能力。
5. 不强制所有动态文字都采用 CPU 光栅化。根据 Folia 原版字体、字形塑形、emoji、字距、逐字高亮和动画语义，选择 Skia 离屏、Glyph Atlas、原生 GLES 字形渲染或其他等价路径；不得因减少 Surface 而损害文字正确性。
6. SurfaceView 与 TextureView 不是可无条件互换的实现细节。必须结合 RN 控件叠加、Z-order、圆角/裁剪、透明度、页面转场、缩放、旋转和系统合成行为评估；选择一个主方案并验证其生命周期与页面集成。TextureView 可作为合成需求明确时的备选，不意味着应额外增加第二个动态 Surface。
7. 额外动态 Surface 仅在有明确平台限制且端到端验证证明必要时允许；必须记录新增 Surface 的用途、刷新率、同步机制、合成开销、生命周期和相对单 Surface 方案的收益。

**推荐数据流：** RN 播放页与播放器状态 → Native Visualizer Host / Folia Runtime → 统一 GLES RenderGraph（必要时消费 Skia/Canvas 生成的离屏资产）→ 一个主要动态 Surface。静态封面、低频 UI 控件等可留在 RN/View 层，但不应把连续动画拆散到多个独立 Surface。

### 统一渲染基础设施的边界

- RenderGraph 先实现 Folia 实际需要的 Pass 依赖、RenderTarget、纹理读写、Blend/Mask/Filter、Feedback/Ping-Pong 和最终合成，不预先建设通用游戏引擎级自动调度器、复杂图优化器或未被源码证明需要的 GPU Compute。
- Texture Pool、Shader 编译/预热缓存、资源上传队列和 Context 恢复属于优先基础能力；MRT、浮点渲染目标、Compute 等按真实模式依赖和设备能力启用。
- 统一 Particle Infrastructure 只统一 Buffer、纹理图集、Instancing、批量提交、资源池和通用生命周期等底层能力。每种 Folia 模式继续保留自己的粒子生成规则、随机分布、运动/积分算法、生命周期语义和视觉参数；不得用一个通用模拟算法替换原版粒子系统。
- 3D 能力先在共享 GLES 后端内实现 Folia 实际需要的最小 Scene/Node/Camera/Mesh/Material/Light 能力。Filament 仅作为特定 3D 模式的专项候选，不是当前必建后端；只有源码审计证明其能力可显著降低实现成本，且能解决与统一输出链的集成、纹理共享和生命周期问题，才单独立项。
- 以上约束是目标架构，不代表相关模块已经存在或通过实机验证。实现状态必须以极悦界源码、构建和设备测试为准。

### 架构决策：沿用统一 Folia Runtime，ProjectM 作为 GLES 技术参考

**最终决策：继续采用本方案既定的“统一动态 Canvas/Surface + 统一 Folia Runtime + 多渲染后端 + 18 种独立效果模块”架构，不将 ProjectM 整体替换为 Folia 的执行引擎，也不因 ProjectM 的发现而另起一套平行渲染架构。**

两者的职责边界如下：

| 层级 | 极悦界采用方案 | ProjectM 的定位 |
|---|---|---|
| Android 宿主与 Surface | 极悦界自己的 Native Visualizer Host，统一管理 Surface/EGL 生命周期 | 参考其 Android GL 线程和宿主集成方式 |
| 动画运行时 | 极悦界 Folia Runtime，保留 Folia 的场景、参数、时间轴和效果生命周期 | 不采用其 MilkDrop Preset Runtime 替代 Folia |
| 效果模块 | 18 种 Folia Visualizer 独立迁移，保留原版算法和视觉语义 | 不把 Folia 效果改写成 MilkDrop 预设 |
| GPU 渲染底座 | 统一 GLES Backend / RenderGraph | 重点研究并评估复用其 Shader、Texture、FBO、Feedback、Pass、转场及资源管理实现 |
| 音频与媒体时钟 | 沿用极悦界播放器和统一 MediaClock；按 Folia 原版需要提供音频特征 | ProjectM 音频分析链仅作参考，不替换极悦界播放器时钟与数据链 |

**ProjectM 优先研究的技术范围：**

1. GL 线程约束、命令队列、线程间数据交换和 EGL/Context 生命周期；
2. Shader Program 管理、编译预热与缓存；
3. Texture、Framebuffer Object、RenderTarget 和资源复用；
4. Feedback / Ping-Pong Texture、多阶段渲染及 Pass 合并条件；
5. 画面转场、离屏渲染和纹理尺寸策略；
6. 顶点/索引数据提交、批处理及移动 GPU 带宽优化；
7. 预设切换、资源释放、Context 丢失恢复和诊断方式。

**复用边界与验证要求：**

- 优先复用可独立于 MilkDrop 预设模型的通用底层代码或实现方法；凡依赖 ProjectM Preset、MilkDrop 变量/方程、Waveform/Shape 语义或其专有状态模型的部分，不得直接作为 Folia 通用接口。
- “参考实现”不等于“可直接复制”。每个候选模块必须核对真实源码路径、上游版本、依赖闭包、许可证、Android/GLES 兼容性、线程/Context 前提和与现有极悦界代码的重复情况，再决定原样复用、最小适配、借鉴重写或不采用。
- ProjectM 上游与 Android 分支的 GLES 要求、补丁和构建配置可能不同；必须以实际选定的 commit、Android 构建配置和目标设备能力为准，不得仅凭项目名称或 README 宣称兼容。
- 不为引入 ProjectM 而额外创建第二个动态 Surface、第二套帧循环、第二个 EGL 生命周期管理器或重复的音频解码链。
- 不得为追求 Pass 数量最少而改变 Folia 效果。Pass 合并必须满足输入输出依赖、反馈读取、混合顺序、精度和最终视觉行为均等价。
- 该决策确定的是架构边界，不代表 ProjectM 代码已经被移植或验证可直接集成；实际复用清单须经源码审查、构建验证和目标设备测试后确定。

**新增的统一基础能力要求：**

- RenderGraph 必须支持多个逻辑 RenderPass、FBO/离屏 RenderTarget、纹理依赖、Blend/Mask/Filter、Feedback/Ping-Pong 和最终合成；单一 Surface 不限制内部 Pass、图层或纹理数量。
- 统一粒子基础设施应支持发射器、生命周期、运动参数、批处理/Instancing、纹理图集和必要的拖尾/反馈能力；但各 Folia 模式的粒子生成规则、随机行为和运动算法仍由对应效果模块保留，不得被通用粒子系统简化或替换。
- 统一 Runtime 管理媒体时间、帧调度、资源生命周期和渲染上下文；各后端不得各自启动独立的逐帧循环。

### 架构目标

建议把 Folia 移植拆为“共享核心 + 多渲染后端 + 独立效果模块”：

1. **共享核心（Visualizer Core）：** 统一歌词数据、逐字时间轴、媒体时钟、效果生命周期、随机种子、默认参数和资源句柄。
2. **二维渲染后端（2D Backend）：** 负责普通文字、矢量图形、图片、路径、Canvas 类效果。
3. **GPU 渲染后端（GLES Backend）：** 负责 Shader、Mesh、纹理、FBO、混合、粒子和后处理。
4. **三维场景能力（3D Scene Layer）：** 在 GLES 后端之上提供场景节点、相机、几何、材质、灯光和粒子等能力，供 Diorama、Metaphor、Machi 等使用。
5. **效果模块（Visualizer Modules）：** 每种 Folia 模式保留自己的布局、场景组织、动画算法和默认参数，通过统一接口接入，不把差异强行塞进一个通用动画配置器。

建议的逻辑结构：

```text
ImmersivePlaybackPage (React Native)
  ├─ Playback / Lyrics / Theme / Cover UI
  └─ Native Folia View
       ├─ Visualizer Core
       │    ├─ Media Clock & Playback State
       │    ├─ Lyric Timeline & Grapheme Timing
       │    ├─ Font / Text Measurement
       │    ├─ Asset Registry & Resource Cache
       │    ├─ Effect Lifecycle / Default Config
       │    └─ Audio Feature Snapshot
       ├─ Renderer
       │    ├─ 2D Backend
       │    ├─ GLES Backend
       │    └─ 3D Scene Layer (on GLES)
       └─ Visualizer Modules
            ├─ Still / Classic / Tilt / ...
            ├─ Fume / Pendolo
            ├─ Diorama / Metaphor / Machi
            ├─ Nebbia
            └─ Hanabi / Lumiere / Sonnet / Tempera
```

### 核心模块职责

| 模块 | 职责 | 设计要求 |
|---|---|---|
| VisualizerHost | 原生视图入口、效果切换、尺寸与生命周期管理 | RN 只传低频状态；不得参与逐帧绘制 |
| VisualizerCore | 效果注册、默认参数、状态机和生命周期 | 不承载具体视觉细节；默认值来自 Folia 对应模式 |
| MediaClock | 媒体时间与单调时钟映射 | 处理 pause、buffer、seek、倍速、切歌和播放状态变化 |
| LyricTimeline | 行/词/字时间轴、当前行和相邻行解析 | 尽量共享极悦界现有歌词数据，保留 Folia 的时间语义 |
| TextLayout | 字体测量、字形/字素拆分、行布局和文字缓存 | 不同模式可使用不同布局算法，但共享测量与字体资源接口 |
| AssetManager | 图片、SVG、纹理、字体、噪声图、图集和缓存 | 以 Folia 原始文件路径建立可追踪映射；支持异步加载、释放和复用 |
| RenderGraph | 绘制阶段、依赖顺序、离屏目标和合成 | 显式管理 pass、输入输出、FBO、混合和资源生命周期 |
| GLESDevice | EGL/GLES 上下文、Shader、Buffer、Texture、FBO | 与具体 Visualizer 解耦，集中处理设备能力和错误 |
| Scene3D | 场景节点、相机、Mesh、材质、灯光、粒子 | 只供需要 3D 场景的效果使用，不强迫二维效果进入 3D |
| AudioFeatures | FFT/频段/节拍等音频特征快照 | 原生侧计算，带媒体时间戳和 generationId |
| Diagnostics | 帧耗时、资源占用、Shader 编译和错误信息 | 作为开发诊断，不成为用户配置界面 |

### 渲染后端策略

**A. 2D Backend**

- 对 Still、Classic、Tilt 等文字类模式，优先采用能精确控制字体测量、字形位置、透明度和混合的原生二维绘制方案。
- Android Canvas 可用于基础路径、图片和文字绘制；若项目已经具备并稳定使用 Skia，可评估作为统一二维后端。
- 不应为了统一技术栈而强制所有二维效果使用 Skia；必须先确认 Folia 原版绘制语义是否能等价表达。
- Fume 这类依赖离屏缓存和镜头移动的效果，需要额外的离屏 Surface/Bitmap/纹理缓存能力，不能简单等同于普通 TextView。

**B. GLES Backend**

- 以 OpenGL ES 3.0 作为优先目标，集中管理 EGL context、shader program、vertex/index buffer、texture、FBO、blend/depth state 和 GPU 资源释放。
- 对 Nebbia、Lumiere、Pendolo 及 Pixi 风格效果，提供可复用的纹理、Mesh、RenderPass、Filter/Shader 和离屏渲染能力。
- 建立设备能力探测：浮点纹理/浮点渲染目标、最大纹理尺寸、纹理单元数量、扩展、精度和帧缓冲格式。能力不足时采用有明确画质边界的降级策略。
- Shader 迁移必须保留原版公式、uniform 语义、采样、预乘 alpha、混合和色彩空间；不可只复制 GLSL 片段。

**C. 3D Scene Layer**

- 不应把 Three.js 源码直接视为可在 Android 上运行的原生模块；应提取并迁移其场景数据、几何生成、相机路径、材质参数、灯光和动画逻辑。
- 在共享 GLES 后端上实现必要的 Scene、Node、Camera、Mesh、Material、Light、Particle 等抽象。
- Diorama、Metaphor、Machi 的场景结构和资源需求不同，允许它们拥有独立 Scene Builder 和专用组件。
- 不必一开始实现完整通用 3D 引擎；只实现 Folia 这些效果实际依赖的能力，避免过度建设。
- 是否引入现成 Android 3D 库，需结合项目依赖、维护状态、GLES 版本、透明合成和 shader 可控性作出技术决策，不预设必须采用某个第三方引擎。

### 统一帧调度与媒体时钟

- Choreographer 负责提供系统帧节奏和帧时间戳；GL 线程执行绘制。
- 所有效果都从统一 MediaClock 读取当前媒体时间，不允许每个效果自行累计 delta time 作为歌词同步的唯一依据。
- 动画模块应尽可能采用“给定 mediaTime → 计算当前状态”的确定性模型，以便 seek、暂停恢复、后台恢复和切歌后直接定位正确画面。
- 对有惯性/物理模拟的局部效果，可以保留内部状态，但必须提供 seek/reset/rebuild 机制，并能从媒体时间重建状态。
- 对可由媒体时间直接求值的动画，帧率变化只影响采样和绘制频率，不应改变动画播放速度和歌词时间位置。
- 对依赖上一帧状态的反馈、递归或物理模拟效果，必须明确其原版更新语义。优先采用时间相关衰减/固定时间步进，并提供 seek/reset/rebuild；若原版算法本身具有帧率依赖，先保留并记录该行为，不得为了帧率无关而擅自改写视觉公式。
- Choreographer 回调线程与 EGL/GL 绘制线程必须明确区分。帧回调负责提供帧时间/调度信号，通过线程安全的帧请求或消息机制通知 GL 线程；不得假设 Choreographer 回调天然运行在 GL 线程，也不得在 UI 帧回调中执行重型 GPU 绘制。

### 线程与数据传递

- RN/UI 线程：业务状态、交互、低频 props。
- 播放器/音频线程：音频输出与必要的 PCM tap；禁止执行重型 FFT 或等待 GPU。
- Audio Analysis 线程：FFT、平滑、节拍特征和时间戳生成。
- GL 线程：GPU 资源操作与绘制；所有 GL 调用必须在正确的 GL context 线程。
- 资源加载线程：图片/字体解码、文件读取和 CPU 侧预处理；通过线程安全队列把上传任务交给 GL 线程。
- 线程间传递快照或双缓冲数据，避免每帧跨 RN Bridge 传输大量对象。

### 资源管理与生命周期

- 纹理、字体、图片和 GPU Buffer 应由统一 AssetManager/ResourceCache 管理，效果模块只持有可追踪句柄。
- 支持引用计数或明确所有权，避免切换模式后旧纹理、FBO、Program 和 Bitmap 长期滞留。
- EGL context 丢失或 Surface 重建后，必须能够重建 GPU 资源；CPU 侧原始资产和编译配置应保留。
- 模式切换应区分可共享资源与模式专属资源；切换时先准备新效果所需资源，再释放不再使用的旧资源，减少黑屏和闪烁。
- 原版有专门资源缓存、预加载或转场交接机制的，优先迁移其行为，不要用统一粗暴清理破坏原版体验。

### 统一接口建议

### Folia Web 能力到 Android 原生能力的映射规格

以下为按真实源码填写的映射模板，不代表每个模式都使用所有能力，也不代表候选 API 已集成。

| Folia/Web 能力 | Android 候选实现 | 必须核对的语义差异 | 验证要求 |
|---|---|---|---|
| requestAnimationFrame | Choreographer + GL 线程 | 帧回调时间与媒体时间不同；掉帧不能改变动画速度 | 固定媒体时间采样关键帧 |
| performance.now / Date | 单调时钟 + 播放器媒体时钟 | wall clock、monotonic clock、media position 不可混用 | pause、buffer、seek、倍速、切歌测试 |
| DOM/CSS 变换 | 原生布局、Canvas/Skia 或 GLES | CSS px、DPR、字体度量、transform-origin 和坐标系不同 | 对照边界框、锚点和矩阵 |
| Canvas 2D | Android Canvas 或 Skia | Path、文字基线、抗锯齿、滤镜、裁剪和合成模式不同 | 对照轮廓、文字边界和合成 |
| SVG | 原 SVG 兼容渲染或路径/纹理转换 | filter、mask、clipPath、gradient、stroke 支持度不同 | 核对 viewBox、滤镜和透明区域 |
| WebGL 1/2 | Android GLES 2/3 | GLSL 版本、扩展、精度、坐标原点、纹理格式和 FBO 能力不同 | Shader 编译、能力探测、纹理/FBO 对照 |
| PixiJS 场景树 | 轻量 Display Tree / RenderGraph | anchor、pivot、zIndex、mask、filter、batch、resolution 不同 | 对照顺序、变换、裁剪和滤镜 |
| Three.js / R3F | 最小 Scene Layer 或评估 Filament | 坐标系、投影、单位、材质、灯光、深度和透明排序不同 | 对照相机、投影、法线、深度和关键帧 |
| Web Audio AnalyserNode | PCM/AudioProcessor；Android Visualizer 仅作受限备选 | 采样率、声道、窗函数、FFT bin、幅度尺度和延迟不同 | 固定 PCM 比较频谱和响应时延 |
| Image/Bitmap | Android Bitmap 解码链 | 色彩空间、预乘 alpha、方向、采样和缩放不同 | 核对哈希、尺寸、alpha 和颜色样本 |
| FontFace / Web 字体 | Android Typeface/字体资源 | fallback、shaping、emoji、kerning、baseline 和字素拆分不同 | 固定文本集比较覆盖、字宽、行高和基线 |
| 定时器 | Handler/协程等低频调度 | 定时器不具备逐帧精度，不能累计动画进度 | 检查取消和生命周期 |
| FBO / post-processing | GLES FBO/RenderPass | attachment、MSAA、采样、viewport 和资源读写关系不同 | 对照 pass 顺序及输入输出纹理 |
| CSS blend/filter | GLES blend state/Shader pass 或 Skia | blend mode、预乘 alpha、颜色空间和滤镜顺序不同 | 固定色块和透明边缘测试 |

每个 API 标记为“直接复用、最小适配、等价重实现、有损降级、不适用”。有损降级不得标记为 1:1 完成，必须说明触发条件、视觉损失和设备范围并交用户确认。每个效果记录逻辑画布、DPR、坐标系、相机、viewport、裁剪规则、sRGB/线性空间、预乘 alpha 和 blend 配置。媒体时间是歌词/音乐动画权威输入；Choreographer 只决定何时绘制。随机算法、分布和 seed 必须登记。资源解码可在后台执行，GPU 上传必须在正确 GL context 线程完成。


效果模块的接口应尽量表达状态和绘制职责，而不是向用户暴露参数：

```kotlin
interface FoliaVisualizer {
    fun onAttach(context: VisualizerContext)
    fun onViewportChanged(width: Int, height: Int, density: Float)
    fun onPlaybackSnapshot(snapshot: PlaybackSnapshot)
    fun prepareAssets(assetManager: AssetManager)
    fun render(frame: RenderFrame)
    fun onSeek(mediaTimeMs: Long)
    fun onDetach()
}
```

以上为接口设计示意，不是要求直接照搬的最终代码。实际接口需根据极悦界当前 Android 原生模块结构调整。效果的默认配置由内部代码从 Folia 对应默认值构建，不提供复杂用户编辑器。

### GL 与二维层合成

- 优先评估能否在同一 EGL/GLES 渲染链中完成某个效果所需的二维文字与 GPU 图层，以减少独立 Surface 合成带来的同步和透明度问题。
- 二维内容优先在统一 GLES Surface 内通过纹理/RenderPass 合成。Skia 或 Android Canvas 如用于离屏栅格化，应明确像素格式、预乘 Alpha、色彩空间、DPR、字体度量、缓存失效和纹理上传策略。
- 不默认创建 Skia 独立动态 Surface。若某个效果确实需要独立 Surface，必须先验证透明格式、Z-order、父级裁剪、圆角、缩放、旋转、刷新同步、RN 页面转场和 Surface 生命周期，并与单 Surface 方案比较整体收益。
- SurfaceView/TextureView 的选择必须基于真实播放页叠层需求和目标设备测试，不能只根据单项渲染性能决定。
- 对原版本身使用多 RenderTarget/后处理的效果，优先在 GLES RenderGraph 内部完成，不要拆成多个 Android View。

### 建设顺序

1. 盘点现有移植成果、Skia/Canvas 使用点、Android Surface/EGL/GLES 代码和播放器数据链；复用已有且有证据的实现，不重复建设。
2. 建立最小 Native Visualizer Host 闭环：一个主要动态 Surface、明确的 EGL/GL 线程所有权、帧请求机制、基础 Shader/Texture/Buffer 和资源销毁/重建。
3. 尽早选择一个源码依赖复杂、能覆盖真实渲染难点的 Folia 代表效果，完成端到端迁移 PoC；至少覆盖其实际使用的图层、纹理、Pass、反馈/粒子或 3D 能力，而不是只用三角形或简单 Shader 证明 GLES 可用。
4. 根据该代表效果和其他已审计模式的真实依赖，补齐最小必要 RenderGraph、FBO/RenderTarget、Texture Pool、Shader Cache、Blend/Mask/Filter、反馈和批处理能力。
5. 验证二维文字/装饰资产如何进入统一 GLES 最终合成链；Skia 优先作为离屏/资产生产能力评估，不预设第二个动态 Surface。
6. 接入统一 MediaClock、歌词时间轴和播放器状态；按真实 PCM 接入条件建设音频分析，不阻塞音频输出线程。
7. 按 Folia 实际需求补足最小 3D 能力；Filament 只有通过专项集成评估后才可引入。
8. 以各模式真实依赖驱动后续基础设施演进，避免先造庞大通用引擎再寻找使用场景。

### 基础设施设计的关键约束

- 共享的是渲染能力和数据契约，不是把 18 种视觉表现统一成同一种动画模板。
- 每个模式必须保留自己的默认构图、时间轴、动画曲线、场景组织、图层顺序和资源。
- 不得为了复用而把复杂模式降级为普通二维绘制。
- 不得为了架构统一而重复重写已经在极悦界可用的动画模块；先评估能否接入统一宿主。
- 不要把所有 Folia 内部 tuning 暴露到 UI；基础设施参数属于工程内部实现。
- 统一架构的价值是降低重复建设、资源管理和生命周期成本，而不是削弱原版视觉差异。

## 5. 开源基础设施选型与极悦界现有依赖

### 调研结论

有成熟开源项目可以直接复用，但没有一个项目能够不经适配就完整承载 Folia 的全部 18 种模式。

Folia 混合使用普通二维文字动画、Canvas 2D、自建 WebGL、PixiJS 和 Three.js。成熟项目通常只覆盖其中一个技术层面。正确策略是复用经过验证的底层组件和引擎能力，由极悦界提供统一的歌词/媒体时钟、资源生命周期和效果适配层；不应把某一个游戏引擎或 3D 引擎当作 Folia 的完整替代品。

### 候选项目对比

| 项目 | 可复用能力 | 适配 Folia 的价值 | 局限与风险 | 建议 |
|---|---|---|---|---|
| React Native Skia | 高性能二维绘制、路径、图片、文字、渐变、Shader/图像滤镜；与 RN 集成 | 适合二维文字、装饰、图片和部分 Canvas 类效果 | 不是完整 3D 引擎；与 GLES 独立 Surface/纹理互通需要处理；版本必须匹配 RN | 优先评估为 2D 后端 |
| Google Filament | Android 原生实时 3D 渲染、材质、灯光、相机、阴影、后处理、glTF | 可复用成熟 3D 渲染基础设施，适合作为 Diorama/Metaphor/Machi 的候选技术底座 | 核心定位是 PBR 3D；不等于 Pixi 场景树，也不能直接承接所有 Folia 自定义 WebGL/Pixi Shader | 作为 3D 专项候选，不作为全局唯一渲染引擎 |
| libGDX | Android OpenGL ES 2/3、SpriteBatch、Mesh、Shader、纹理、相机、粒子和 2D/3D 游戏框架 | 有成熟图形基础设施，可借鉴或复用部分底层能力 | 是游戏框架，不是轻量 RN 渲染插件；生命周期、输入、资源管理和主循环可能与 RN/播放页重复 | 不建议直接整体引入；仅在具体模块明显减少工作量时考虑 |
| Rajawali | Android OpenGL ES 2/3 3D 引擎、场景、相机、材质、动画和粒子 | 与 Android 原生 3D 场景需求接近，可作为 Filament 之外的比较对象 | 需进一步核对当前维护活跃度、Android/AGP/Kotlin 兼容性、设备覆盖和自定义 Shader 能力 | 备选研究对象，未完成维护与集成评估前不进入主架构 |
| Android GLSurfaceView / EGL / GLES | Android 原生 GL Surface、上下文、线程与 GLES API | 对 Nebbia、Lumiere 及 Pixi 类自定义 Shader/RenderPass，最直接、可控 | 只是底层接口，不提供完整场景树、资源缓存、滤镜链和效果模块 | 作为 GPU 自定义渲染的基础层，在其上建设最小必要 RenderGraph |
| AndroidX Palette | 从 Bitmap 提取 dominant、vibrant、muted 等代表色 | 可直接完成封面图片的基础取色，成熟且 Android 原生 | 只负责提取色样，不负责完整动态主题生成、组件配色关系和对比度保证 | 建议采用为图像取色入口 |
| Material Color Utilities | Celebi 图像量化、HCT、Tonal Palette、动态色角色、色彩评分、对比度和色彩调和 | 将封面取出的颜色转换成有角色分工、有区分度且能控制明暗/对比度的整套色彩系统 | 不是图片解码/渲染引擎；需要与 Palette 或自身 quantizer 组合，并定义极悦界的组件角色 | 建议作为动态配色算法核心 |

### React Native Skia：二维后端首选候选

项目：[react-native-skia](https://github.com/wcandillon/react-native-skia)；[官方文档](https://shopify.github.io/react-native-skia/)。

它把 Skia 绘图能力接入 React Native，适合承担：
- 文字、字形、路径和矢量装饰；
- 图片、渐变、遮罩、混合和常见二维滤镜；
- 部分可由 Skia Runtime Effect 表达的自定义效果；
- 离屏绘制和缓存类二维场景。

**版本兼容注意：** 当前项目此前审查记录为 React Native 0.76.5。Skia v2 文档给出的 RN 兼容条件是 RN >= 0.79、React >= 19；对于 RN <= 0.78 / React <= 18，文档要求使用 @shopify/react-native-skia 1.12.4 或更早版本。因此不得直接将最新版 Skia 升级进当前项目。若采用，应先确认项目实际 React 版本、Fabric/旧架构配置、Gradle/NDK 依赖，再锁定兼容版本。当前项目 New Architecture 此前记录为关闭，这也应纳入安装与原生集成核对。

Skia 适合做二维后端，但不要把 Folia 原版 WebGL Shader 自动翻译成 Skia Runtime Effect 并假定视觉等价。两者的坐标、采样、纹理、混合、色彩空间和执行管线不同。只有逐项确认语义后才可迁移。

### Google Filament：三维场景候选

项目：[google/filament](https://github.com/google/filament)；[官方文档](https://google.github.io/filament/)。

Filament 提供 Android 原生库、Java/JNI API、Engine/Renderer/Scene/Camera/Material 等 3D 能力，并支持 Android OpenGL ES 3.0+、Vulkan 等后端。它是成熟的实时 3D 渲染引擎，值得作为 Diorama、Metaphor、Machi 的候选基础设施。

适合评估的能力：
- 三维场景、Mesh、相机、材质和灯光；
- 纹理、深度、阴影和后处理；
- Android Surface/SurfaceView/TextureView 接入；
- glTF 资源加载（若 Folia 资产格式适用）。

不能直接假设 Filament 能承接全部 Folia 渲染：
- Filament 的材质/渲染管线以实时 3D/PBR 为核心，PixiJS 的 2D DisplayObject、滤镜栈、批处理与场景时间轴并不是同一套抽象。
- Folia 自定义 GLSL 的 uniform、FBO、blend、采样和多 pass 行为，需要逐项映射；无法映射时仍需自建 GLES pass。
- 对 Nebbia 这类强依赖自定义 WebGL2 管线的模式，直接把整个渲染过程交给 Filament 可能反而增加约束。

建议：先将 Filament 定位为可替换的 3D Scene Backend，不要让 Visualizer Core 依赖 Filament 专有类型。若后续选用，效果模块通过极悦界自己的 Scene/Material/Camera 适配接口访问它。

### libGDX 与 Rajawali：为什么不直接作为全局引擎

libGDX 和 Rajawali 都提供了成熟的 Android 图形能力，但它们的整体定位是游戏/3D 框架，不是专门面向 React Native 沉浸播放页的可嵌入歌词渲染层。

主要风险：
- 自带或假设拥有渲染循环、生命周期和资源管理，可能与 RN 原生组件、播放器页面生命周期重叠；
- 其场景、材质、滤镜和动画抽象不一定与 Folia 的 Pixi/Three/WebGL 语义匹配；
- 为了适配 Folia 仍需编写大量桥接和自定义 Shader，未必比建设精简 GLES 后端更省工作；
- 引入完整框架会扩大包体、依赖、升级和调试范围。

因此不建议仅因“已有 3D 引擎”就整体引入。若某个明确模块（例如 Mesh、数学、粒子或相机工具）可以独立复用，再评估其依赖和许可证。

### 建议采用的组合，而不是单一引擎

推荐架构组合：

1. RN 页面与交互：保持现有 React Native 沉浸播放页。
2. 二维绘制：优先复用当前项目中已声明且版本兼容的 Skia/Android Canvas 能力，主要用于离屏绘制、字形/路径/图形资产生产与缓存；不默认让 Skia 建立独立动态 Surface，也不假设它与自建 GLES 自动共享 Context/纹理。
3. 自定义 GPU：Android 原生 EGL/GLES 是 Folia 动态效果的核心 GPU 后端和最终合成链，负责 Shader、纹理、多 RenderPass、反馈、批处理及 Pixi 类效果。
4. 三维场景：先在共享 GLES 后端实现 Folia 实际使用的最小 3D 能力。Filament 降为专项候选，只有在具体模式的源码依赖、视觉能力、统一输出集成和维护成本评估均支持时才引入；不把它预先定义为并列必建后端。
5. 共享核心：极悦界自建 MediaClock、LyricTimeline、AssetManager、RenderGraph 抽象、效果生命周期和音频特征快照。
6. 效果适配：每种 Folia 模式保留自己的默认构图、时间轴、动画算法和资产，通过适配器接入统一 Runtime/GLES 最终合成链；Skia 等工具只通过明确的离屏资产或受验证的 GPU 互操作接口参与。

不建议一开始同时引入 Skia、Filament、libGDX、Rajawali 等多个完整框架。Skia 当前项目依赖声明不等于其已具备与自建 GLES 的零拷贝互操作能力；必须分别核查锁定版本、实际调用点、Surface 类型、Context/纹理共享和同步成本。Filament 不进入当前必建清单。第三方引擎只有在具体模式存在明确收益、且不会破坏单一动态输出和统一生命周期时才可引入。

### 许可、版本和集成审查

第三方项目正式进入依赖前，必须核对：
- 当前主分支/稳定发行版、最近维护情况和安全公告；
- LICENSE、NOTICE、传递依赖许可证及资产许可证；
- Android minSdk、AGP、Gradle、Kotlin、NDK、CMake 和 ABI 支持；
- React Native 版本、Fabric/New Architecture 兼容性；
- 是否能在独立 Native View 中嵌入、暂停、恢复和释放；
- 是否能接管或共享 Surface，是否需要跨 GPU API 纹理复制；
- 目标设备 GLES/Vulkan 能力、驱动差异、包体和内存开销。

本次调研是候选能力与适配边界分析，不代表已经将上述任何新库添加到极悦界。正式引入前应先审查项目现有依赖，避免重复引擎和版本冲突。

### 参考资料

- [React Native Skia GitHub](https://github.com/wcandillon/react-native-skia)
- [React Native Skia v2 安装与版本兼容说明](https://wcandillon.github.io/react-native-skia/v2/docs/getting-started/installation/)
- [Google Filament GitHub](https://github.com/google/filament)
- [Filament Android / 渲染 API 文档](https://google.github.io/filament/)
- [libGDX OpenGL ES 支持说明](https://libgdx.com/wiki/graphics/opengl-es-support)
- [Rajawali Android OpenGL ES Engine](https://github.com/Rajawali/Rajawali)
- [Android OpenGL ES 环境与 GLSurfaceView](https://developer.android.com/develop/ui/views/graphics/opengl/environment)
- [Android OpenGL ES 版本与设备能力说明](https://developer.android.com/develop/ui/views/graphics/opengl/about-opengl)

本节依据对 `xunwulove/JiyueJie` 仓库 `main` 分支的实际文件读取结果补充。核查范围包括 `package.json` 与 `android/gradle.properties`；这是依赖声明和 Android 架构配置层面的事实，不等于已经证明相关库在业务页面或原生渲染代码中实际运行。

**已确认的项目配置：**

| 项目 | 仓库中确认的声明/配置 | 对本方案的影响 |
|---|---|---|
| React Native | 0.76.5 | Skia 版本必须与当前 RN 版本匹配 |
| React | 18.3.1 | 当前不能直接套用要求 React 19 的 Skia 新主版本 |
| React Native Skia | `@shopify/react-native-skia: ^1.5.0` | Skia 已在 package.json 中声明，应先核实锁文件解析版本和实际使用点，不应先重复添加 |
| 封面取色 | `react-native-image-colors: ^2.4.0` | 项目已有封面取色封装；Android 侧基于 AndroidX Palette 的能力可优先复用 |
| New Architecture | `newArchEnabled=false` | 原生集成和 Skia 兼容性评估必须按当前关闭状态进行，不得假定项目已启用 Fabric |
| Hermes | `hermesEnabled=true` | JS 引擎配置已确认；不改变原生 GL 线程与媒体时钟的职责边界 |

**Skia 版本边界：**

当前项目是 RN 0.76.5 + React 18.3.1。React Native Skia v2 的安装文档要求 RN >= 0.79 且 React >= 19；对于 RN <= 0.78 / React <= 18 的项目，官方兼容说明指向 Skia 1.12.4 或更早版本。因此：

- 不得将 Skia v2 直接升级到当前项目。
- 当前声明范围是 `^1.5.0`，但仅凭 package.json 不能确定实际安装版本；必须进一步读取 yarn.lock/package-lock.json 或实际依赖解析结果。
- 不应为了使用 Skia v2 而顺带升级 RN、React 或启用 New Architecture；这属于独立升级决策，不能混入 Folia 渲染移植。
- 在确认锁定版本、Android 原生构建配置和实际使用点前，Skia 的状态应记为“项目已声明依赖，实际业务使用与运行链路待核实”，不能写成“已完成 Skia 渲染集成”。

**封面取色现状与 MCU 的关系：**

- `react-native-image-colors` 已在项目依赖声明中，且其 Android 实现使用 AndroidX Palette 提取图片颜色。应优先审查并复用现有封面解码、取色和结果回传逻辑，避免再引入第二套重复的 Palette 包装库。
- 现有 Palette 能力主要解决“从封面提取代表色”，不等于已经具备完整的语义色角色、HCT 色调体系、组件间区分度和对比度约束。
- Material Color Utilities（MCU）仍可作为后续补充评估对象，用于 HCT、Tonal Palette、动态角色映射、颜色评分和对比度计算；是否新增依赖，应先确认项目中是否已有等价实现，再决定。
- 当前仅确认依赖声明，尚未核实取色调用位置、封面 Bitmap 来源、缓存键、线程执行位置、切歌竞态处理和沉浸播放页主题消费链路。

**尚未由本次配置核查确认的事项：**

1. `yarn.lock` 或其他锁文件中 Skia 与 image-colors 的精确解析版本及传递依赖版本；
2. Skia 是否已被沉浸播放页或其他业务组件实际 import、创建 Canvas 并绘制；
3. image-colors 是否已在真实播放链路调用，以及 Android/iOS 返回结果是否统一；
4. Android app/build.gradle 中是否已有 GLES/EGL、Filament 或其他渲染相关原生依赖；
5. Android 源码中是否已有 GLSurfaceView、EGL、SurfaceTexture、OpenGL shader 或自定义 RenderThread；
6. 当前项目是否已有 MCU 或其他动态色彩角色算法。

此前 GitHub 代码搜索没有返回相关命中，不能据此推断这些实现不存在。后续应通过读取锁文件、源码 import/调用点、Gradle 依赖和 Android 原生目录进行定点核实。

**对实施顺序的修正：**

1. 先盘点当前 Skia 和 image-colors 的实际使用点及锁定版本；
2. 对已存在且可用的能力直接复用，不重复引入同类依赖；
3. 对 Skia 当前版本做 RN 0.76.5 / React 18.3.1 / New Architecture 关闭状态下的构建兼容核对；
4. 单独审查原生 GLES/EGL 是否已存在，缺口再补齐；
5. MCU 只在确认现有取色链路缺少语义色生成、HCT 和对比度能力后再评估新增；
6. Filament 仍然只作为特定 3D 模式的候选，不因 package.json 中存在 Skia 就默认需要引入 Filament，也不应同时引入多个完整渲染框架。

本节结论：**极悦界并非从零开始准备二维绘制和封面取色依赖。Skia 与 image-colors 已经出现在项目依赖声明中；下一步的价值在于核实并利用现有能力，而不是重复安装。** 但在完成锁文件和源码调用点核查前，不得把“依赖已声明”夸大为“基础设施已集成完成”。

## 6. 歌曲自动取色与动态配色

### 是否有必要

**有必要，而且建议作为沉浸播放页的共享基础设施建设。**

用户希望不同歌曲进入沉浸播放页时，界面能根据歌曲封面自动形成协调的色彩氛围；同时歌词、进度、按钮、装饰图形、动态高亮等组件之间必须有足够区分，不能全部落在相近颜色上，导致层次不清或看不清。

仅仅从封面提取一个 dominant color 并将其应用到所有组件，是错误的做法。这样很容易产生：
- 所有组件色相接近，视觉层级消失；
- 高亮歌词与普通歌词、进度轨道和背景融在一起；
- 明亮封面生成过亮背景，浅色文字失去对比；
- 暗色封面产生一整套低明度颜色，组件互相吞没；
- 不同歌曲虽然换了颜色，但最终界面结构和可读性没有改善。

因此需要完整的 Artwork Color Extraction + Dynamic Color Scheme 流程：从封面提取多个有代表性的色样，再生成有角色分工、有明度层级、有色相差异和对比度约束的组件配色。

### 可直接复用的开源基础

**AndroidX Palette**：官方 Android Jetpack 图片取色库，可从 Bitmap 提取 dominant、vibrant、dark/light vibrant、muted、dark/light muted 等 swatch。生成应放在后台线程。它适合做基础图像色样提取，但本身不负责整套 UI 色彩系统。

- 项目/API：[AndroidX Palette API](https://developer.android.com/reference/androidx/palette/graphics/Palette)
- 版本：[AndroidX Palette Release Notes](https://developer.android.com/jetpack/androidx/releases/palette)

**Material Color Utilities（MCU）**：Google Material You 使用的色彩算法库，提供 HCT 色彩空间、Tonal Palette、图像颜色量化（Celebi/Wu/WSMeans）、颜色评分、动态色角色、色彩调和和对比度计算。它适合把提取到的源色转换成有规则的完整色彩系统。

- 项目：[material-foundation/material-color-utilities](https://github.com/material-foundation/material-color-utilities)
- 动态色彩方案说明：[Dynamic Color Scheme](https://github.com/material-foundation/material-color-utilities/blob/main/concepts/dynamic_color_scheme.md)
- 色彩方案生成说明：[Creating a Color Scheme](https://github.com/material-foundation/material-color-utilities/blob/main/dev_guide/creating_color_scheme.md)

可选择两种组合方式：
- AndroidX Palette 负责从封面 Bitmap 提取 swatch，MCU 负责选取 seed 并生成角色色；
- 或评估 MCU 自带 quantizer，从图片直接量化和评分，减少重复图像分析。

不要同时对同一张封面无意义地运行两套完整量化算法。优先选择一种图像取色入口，再由 MCU 负责色彩角色与对比度。

### 建议的动态配色流水线

    Current Track
       ├─ Artwork Bitmap / Cover URI
       ├─ Track ID + Artwork Version
       └─ Playback / Transition State
              ↓
    Artwork Color Extractor (background worker)
       ├─ Decode / downsample
       ├─ Palette swatches or MCU quantizer
       ├─ Remove transparent / near-gray / low-population noise
       └─ Score representative colors
              ↓
    Seed Selection
       ├─ Dominant / vibrant candidates
       ├─ Chroma / population / suitability score
       └─ Fallback seed when artwork is absent or unusable
              ↓
    Material Color Utilities (HCT)
       ├─ Primary tonal palette
       ├─ Secondary tonal palette
       ├─ Tertiary tonal palette
       ├─ Neutral / neutral-variant palette
       └─ Contrast-aware semantic roles
              ↓
    Jiyuejie Artwork Theme
       ├─ Background / Surface
       ├─ Main lyric / Secondary lyric
       ├─ Active word / Progress / Accent
       ├─ Controls / Icons / Decorative graphics
       └─ Per-Visualizer color mapping
              ↓
    RN UI + Native Renderer

### 颜色角色不能只靠一组相近色

建议建立语义色角色，而不是让各组件自行从封面取色：

| 角色 | 用途 | 设计要求 |
|---|---|---|
| Background | 沉浸页底色/背景基底 | 优先稳定、低干扰；不直接使用封面最亮颜色铺满背景 |
| Surface | 控件底板、浮层、信息区域 | 与 Background 有明确明度层次 |
| Primary | 主要歌词、核心信息或主控件 | 保持高可读性 |
| Secondary | 次级歌词、辅助信息 | 与 Primary 有可辨认的色相或明度差异 |
| Tertiary | 装饰图形、次要视觉组件 | 提供第三个独立色彩方向，不应只是 Primary 的微小偏色 |
| Active / Highlight | 当前逐字/逐词高亮 | 在背景和普通歌词上都足够醒目 |
| Progress | 进度、播放位置、时间指示 | 与普通歌词及轨道底色区分 |
| Muted / Track | 未激活轨道、弱化图形 | 降低视觉权重但仍保留必要辨识度 |
| On-colors | 各角色背景上的文字/图标 | 依据实际背景计算前景色，不能固定假设白色总是可读 |

角色分配应考虑 Folia 各模式原有构图。例如 Hanabi、Sonnet、Tempera 的画面本身可能有艺术指导色彩，不能把所有元素强制替换成通用 UI 颜色。动态配色系统应提供可供效果模块使用的语义色角色，同时允许模式在保留原版关键色彩关系的前提下映射这些角色。

### 组件间的区分度与可读性约束

不能只保证每个颜色与背景有对比，还必须保证相邻组件之间有视觉区分。

建议同时使用以下约束：

1. **文字对背景的对比度：** 普通文字尽量达到至少 4.5:1；大字号文字至少 3:1，作为 WCAG 对比度基线。
2. **重要非文本组件：** 图标、进度指示、关键控件等与相邻颜色应有足够对比；可参考 WCAG 非文本对比度 3:1 的要求。
3. **组件间色彩差异：** 对 Primary、Secondary、Tertiary、Active 等角色，除明度差异外，还应考虑 HCT Hue/Chroma 和感知色差；不能只用肉眼难以察觉的微小色相偏移。
4. **明度层级：** 背景、表面、正文、强调和装饰必须有明确的 tone 分层。
5. **色觉差异：** 不允许仅凭红/绿等色相区别传递唯一状态；当前播放、选中和进度状态还应有位置、形状、亮度、描边或动画等辅助线索。
6. **动态背景：** 当歌词或控件叠加在变化的图片/粒子/光效上时，应使用局部遮罩、描边、阴影、暗化层或稳定底板，确保前景可读。

HCT 能帮助控制色相、彩度和明度，但不应凭固定的 Hue 差值就宣称组件一定可辨。建议在生成主题时计算对比度，并使用感知色差/相邻角色检查作为第二道约束；若无法同时满足色彩表现和对比度，优先保证文字可读性。

### 歌曲切换时的配色过渡

- 使用 Track ID + Artwork Version 作为缓存键，避免同一封面重复量化。
- 图片解码和取色在后台线程完成，不能阻塞播放线程、UI 线程或 GL 线程。
- 每次切歌使用 generation/token 标识；旧歌曲的异步取色结果不得覆盖新歌曲主题。
- 新主题生成后按合理时长平滑过渡，不应每帧重新取色或产生明显闪烁。
- 过渡时同步处理背景、歌词、进度、图标和装饰角色，避免短时间内出现新旧配色混搭。
- 缺失封面、纯黑/纯白封面、低彩度封面、透明图片、网络图片尚未加载等情况，应回退到稳定默认主题。
- 允许在同一歌曲播放期间保持主题稳定；不要因动态背景帧变化而不断重新抽色。

### 与 Folia 原版默认颜色的关系

Folia 某些模式可能具有明确的原版配色、场景色彩和材质色彩。移植时应区分：
- **全局 UI 语义色：** 可以由歌曲封面动态生成，供沉浸播放页控件和通用歌词角色使用。
- **模式艺术指导色：** 如果颜色是 Folia 原版构图/场景的重要组成部分，应优先保留其关系；只在原版明确支持动态颜色或不会破坏视觉设计时进行主题映射。
- **图像/纹理原始颜色：** 不得为了统一主题而随意染色或改变原版资源。

动态主题负责让整个沉浸播放页与歌曲产生色彩联系，不是把 Folia 每个原版图案都强制染成封面主色。

### 建议实施范围

第一阶段建设轻量公共能力：
- 复用 AndroidX Palette 或 MCU quantizer；
- 复用 MCU 的 HCT、Tonal Palette、Dynamic Color 和 contrast 能力；
- 建立主题角色模型与缓存；
- 覆盖沉浸播放页背景、通用歌词、当前高亮、进度、控件和图标；
- 处理切歌主题过渡、异步竞态和无封面回退。

第二阶段再将语义色角色接入 Folia 各模式；每个模式按其原版默认视觉规则决定哪些角色可以参与动态主题，哪些颜色必须保留。

不需要建设颜色编辑器、色盘选择器或大量用户自定义选项。目标是自动、稳定、协调且组件之间容易区分。

### 参考资料

- [AndroidX Palette：从图片提取代表色](https://developer.android.com/develop/ui/views/graphics/palette-colors)
- [AndroidX Palette API](https://developer.android.com/reference/androidx/palette/graphics/Palette)
- [Material Color Utilities](https://github.com/material-foundation/material-color-utilities)
- [Material 动态配色与 HCT 说明](https://github.com/material-foundation/material-color-utilities/blob/main/concepts/dynamic_color_scheme.md)
- [WCAG 2.2 对比度最低要求](https://www.w3.org/TR/WCAG22/#contrast-minimum)
- [WCAG 2.2 使用颜色要求](https://www.w3.org/TR/WCAG22/#use-of-color)

## 7. 实施路线、风险与工程治理

| 阶段 | 工作内容 | 阶段出口条件 |
|---|---|---|
| 0：现状与源码差距盘点 | 盘点 18 种模式和现有移植成果；核查现有 Skia/Canvas、Surface/EGL/GLES、播放器/PCM 链路 | 形成有代码证据的现状表、风险和待用户决策项；不重复已有充分审计 |
| 1：最小 Native Host 闭环 | 一个主要动态 Surface、EGL/GL 线程所有权、帧请求、基础 Shader/Texture/Buffer、Surface/context 生命周期 | 页面叠层、前后台、旋转、销毁/重建等关键生命周期通过；确认 SurfaceView/TextureView 方案 |
| 2：复杂代表效果端到端 PoC | 选取源码依赖复杂且能覆盖实际渲染难点的 Folia 模式，贯通资源、场景、Pass、反馈/粒子或 3D（按该模式真实需求） | 证明统一 Host/Runtime/GLES 合成链可承载真实复杂效果；不能仅以简单 Shader Demo 作为出口 |
| 3：按证据补齐共享基础设施 | 根据代表效果和已审计模式补齐 RenderGraph、FBO、Texture Pool、Shader Cache、Blend/Mask/Filter、批处理等 | 基础设施均有真实 Folia 使用方，不提前建设未使用的通用引擎功能 |
| 4：二维资产与统一合成 | 验证 Skia/Android Canvas 离屏绘制、字形/字体、纹理上传或 GPU 互操作；动态画面最终进入统一 GLES 合成 | 文字、透明度、字体度量和合成正确；不默认增加第二动态 Surface |
| 5：媒体时钟与音频链路 | 接入播放器媒体时钟、歌词时间轴、状态切换；核实 PCM 数据实际路径后再接入 FFT | seek/pause/buffer/倍速/切歌正确；音频分析不阻塞音频输出线程，延迟可测量 |
| 6：逐模式迁移与设备验收 | 按真实依赖迁移其余模式；进行风险驱动的 GPU/设备、性能、内存和长时间播放检查 | 模式状态、已知差异、设备边界、性能证据和发布检查完成 |

| 风险 | 影响 | 控制措施 |

### 目标设备性能预算与兼容性判定

性能目标不得只写“流畅”或“低占用”，也不得在未测量前宣称达标。先在真实目标设备建立基线，再确定预算。记录设备型号、SoC/GPU、Android 版本、系统构建号、GLES/Vulkan 能力、分辨率/刷新率、渲染分辨率/DPR、模式和播放状态。

必须采集或说明无法采集的指标：CPU/GPU 帧耗时分布（P50/P90/P95/P99）及超预算帧比例；掉帧比例和最长卡顿；Java/Kotlin Heap、Native Heap、Graphics/GPU 可观测占用及趋势；首次进入、资源加载、模式切换和切歌恢复耗时；连续播放时热状态和降频迹象。

测量规则：
1. 以当前沉浸播放页和已移植模式为基线，不与空白页面比较。
2. 覆盖轻量、典型、最重模式，以及冷启动、稳定播放、切歌、seek、暂停恢复和长时间播放。
3. 用帧时间分布而非平均 FPS 判断流畅度。60 FPS 单帧预算约 16.67 ms；其他刷新率按实际刷新周期计算。
4. 分别观察 UI/JS、音频分析、资源解码、GL CPU 提交和 GPU 执行；音频输出线程不得等待 FFT、解码或 GPU。
5. 多轮测量建立波动范围，不以单次最佳成绩作为验收。
6. 观察切换后资源释放、Surface/context 重建后的重复分配和持续内存增长。
7. 选择不同 GPU/驱动或较低能力设备做兼容抽查；若只承诺单一设备，明确边界。

性能报告必须包含设备、系统、GPU/GLES、测试时长、模式、帧时间分位数、超预算帧、内存趋势、切换耗时和热状态。性能门槛由实测和产品目标共同确定。任何改变 Folia 可见效果的降级（粒子数、模糊质量、渲染分辨率、阴影、滤镜层数等）都必须记录并交用户确认。

|---|---|---|
| 只移植 shader，遗漏完整绘制链 | 视觉结果与原版差异明显 | 审计 camera、mesh、material、uniform、FBO、blend、depth、post-process 全链路 |
| 自行重画图案或重做轨迹 | 只能做到相似，无法达到原版一致性 | 强制资产登记和 P0-P3 复用等级；P3 必须说明原因并通过对照验收 |
| WebGL 与 GLES 语义差异 | 颜色、纹理方向、精度或混合错误 | 建立 shader 迁移检查表和固定输入截图/数值测试 |
| GL/Skia Surface 合成差异 | 透明层错位、闪烁、层级错误 | 先做独立 Surface 合成 PoC，必要时统一 Surface |
| 播放器无法提供 PCM | 音频响应无法直接复用原版输入链 | 先审查 ExoPlayer AudioProcessor；评估受限备选并明确差异 |
| 媒体时钟处理不完整 | 歌词高亮和动画出现漂移 | 统一媒体时钟、处理状态转换、generationId 和 seek 校准 |
| 随机粒子不可复现 | 截图对比和回归难以稳定 | 固定随机 seed，提供 deterministic test mode |
| 设备 GPU/字体差异 | 不同设备视觉偏差或性能不稳定 | 设备矩阵测试、记录差异、设置明确兼容级别 |
| 自定义范围膨胀 | 开发复杂度增加，偏离“全局样式”定位 | 不建设复杂编辑器或参数面板；原版默认值直接采用，取舍项交由用户决定 |

- 所有开发在独立功能分支进行，不直接污染 main；WebView PoC 保留为历史研究分支。
- 每个 PR 必须包含改动范围、对应 Folia 原始文件路径、复用等级、必要修改原因和视觉验证证据。
- 上游 Folia commit 变更必须单独评估，不得在移植过程中隐式升级。
- 原版资源与移植资源建立可追踪映射；任何资源替换、参数变化或算法简化都必须审查。
- 性能优化不得在没有对照数据的情况下改变原版动画曲线、粒子密度、shader 逻辑或歌词时序。
- 建立固定测试素材集和自动化截图/关键帧回归，避免后续改动逐步偏离原版。
- 产品层只提供沉浸播放页全局样式所需的最小控制；不因 Folia 内部参数丰富而扩展成自定义编辑器。

## 8. 必要验证策略

本项目不采用“每种动画每次改动都从头进行全套 1:1 验证”的方式。已经移植并且运行稳定的效果，若本次改动没有触及其代码、资源、接口或共享依赖，不需要重复进行完整验证。

采用以下分级：

| 情况 | 验证要求 |
|---|---|
| 已移植效果，相关代码/资源/接口没有变化 | 沿用已有实现记录，不重复全量验证 |
| 只修改某个模式的局部布局或装饰 | 只检查受影响的局部表现和对应状态 |
| 修改共享歌词时间轴、字体测量、媒体时钟、资源管理 | 对依赖该共享模块的代表性效果做有针对性的回归 |
| 修改 GLES 核心、RenderGraph、Surface 合成或资源生命周期 | 检查受影响的渲染后端和典型模式 |
| 新增一个尚未移植的模式 | 做该模式必要的功能、默认表现和关键时序检查 |
| 出现崩溃、黑屏、明显偏色、错位、掉帧或切歌残影 | 针对问题复现和修复验证 |

涉及本次架构路线的专项验证要求：

- **单 Surface 与页面合成：** 验证 RN 控件叠加、Z-order、裁剪/圆角、透明度、页面转场、缩放/旋转、前后台和 Surface 重建；按实际方案比较 SurfaceView/TextureView，不以空白页面测试代替真实播放页。
- **Skia/GLES 边界：** 验证 Skia 输出进入 GLES 的像素格式、预乘 Alpha、色彩空间、DPR、纹理方向、同步、资源所有权和释放；若采用 GPU 互操作，验证 Context 共享与同步栅栏；若采用离屏上传，测量上传频率、拷贝和内存成本。
- **复杂效果闭环：** 至少选一个真实复杂 Folia 模式，验证完整图层、Pass 顺序、FBO 读写依赖、Feedback/Ping-Pong、Blend/Mask/Filter、粒子或 3D 能力（仅验证该模式实际使用的部分）。
- **反馈动画时间：** 比较固定媒体时间、不同帧率和 seek 后重建结果；区分原版固有帧率依赖与迁移引入的偏差，不擅自改变原版行为。
- **GL 线程与生命周期：** 验证所有 GL 调用在有效 Context 所属线程执行，覆盖 Surface 创建/销毁、Context 丢失、后台恢复、模式切换、资源预热和释放。
- **音频链路：** 先确认实际 PCM 来源、输出路径、采样率/声道/格式和时间戳，再验证 FFT 数值及音画延迟；无法覆盖的播放路径必须明确标记。

必要验证保留以下底线：
- 新接入的模式能正确加载默认资源并进入/退出播放状态；
- 歌词和动画使用同一媒体时间语义，seek、pause、buffer 和切歌不产生明显错乱；
- 渲染资源能在模式切换、Surface 重建和页面退出时正确释放或恢复；
- 对改动涉及的关键画面、Shader 或合成路径做针对性检查；
- 对目标设备上的崩溃、严重掉帧、内存持续增长和明显发热问题进行必要排查。

不要求为形式而重复采集所有模式的全套关键帧，也不要求每次代码改动都重新完成跨设备矩阵。只有当共享基础设施变化或实际问题涉及多个模式时，才扩大回归范围。

验证用于发现真实风险和确认关键行为，不作为每次改动都必须重复执行的仪式。已有移植成果及其证据应登记并复用；只有发生相关代码变化、发现具体差异、涉及高风险渲染链路或目标设备出现问题时，才安排对应验证。

### 何时需要验证

- 固定 Folia commit、Visualizer 类型、配置、主题、背景、歌词、字体、封面和设备视口；
- 固定 viewport、DPR、渲染分辨率、设备方向、时间点、媒体时间、音频输入样本及随机 seed；
- 采集原版关键帧和原生关键帧；动态效果同时采集连续帧序列；
- 记录设备型号、Android 版本、GPU renderer、GLES 版本和字体环境。

### 必要检查项

### 1:1 对照验收协议与量化方法

1:1 必须通过可重复的同输入对照判断。原版和 Android 版本尽可能使用同一锁定源码、配置、资产、歌词、字体、封面、音频样本、媒体时间和逻辑视口。

每个模式固定并记录：Folia commit、模式 ID、配置快照、设备/Android/GPU/GLES、分辨率/方向/DPR/viewport、歌词与逐字时间戳、字体及 fallback、封面资源、固定 PCM/测试向量、媒体时间采样点、播放速度/状态、随机 seed、截图色彩空间和采集时机。

| 层级 | 核对内容 | 证据/方法 |
|---|---|---|
| 资产 | 图片、纹理、字体、SVG、模型、Shader | 原始路径、哈希、尺寸/格式 |
| 几何/布局 | 位置、尺寸、锚点、旋转、裁剪、相机 | 边界框、关键点、矩阵、叠图 |
| 静态画面 | 颜色、渐变、透明度、层级、滤镜 | 同视口截图、叠图、差异热图、区域统计 |
| 动画 | 轨迹、速度、缓动、循环、相位 | 多时间点关键帧、轨迹采样 |
| 歌词 | 字形、排版、逐字高亮、滚动、换行 | 固定歌词集、字素边界/高亮时间 |
| 音频 | FFT、频段能量、平滑、峰值 | 固定 PCM 下频谱/特征数值 |
| 合成 | 预乘 alpha、blend、mask、FBO、后处理 | 固定图案和透明边缘像素样本 |
| 性能/稳定性 | 生命周期、切换、内存、帧时间 | 自动化循环、性能采样、日志 |

图像对照须在同分辨率、同 viewport、同采集时机生成原版图、原生图、叠图和差异热图；报告像素绝对差、区域差异和结构相似性（如 SSIM），必要时按文字/边缘/背景分区。动态效果比较多个固定媒体时间点和连续序列。抗锯齿、字体栅格、GPU 驱动和色彩管理会产生细微像素差；不得用一个统一像素阈值覆盖所有模式。先用原版重复采集建立噪声基线，再由项目方确认区域容差；超阈差异必须定位。图像指标不能替代资产来源、轨迹、时间轴和音频链路审计。

逐字歌词和媒体时间动画，记录原版/原生事件时间戳及差值。以设备实际刷新周期作为呈现误差参考；60 Hz 一个刷新周期约 16.67 ms。若原版数据精度或采集链路达不到该精度，应如实记录。seek、pause、buffer、倍速和切歌分别测试。

随机效果原版支持 seed 时使用相同 seed；不支持时比较生成分布、粒子数量、生命周期、速度/方向分布和长期统计特征。测试固定 seed 不改变正式行为。

每种模式最终状态只能是：
- **通过：** 默认形态、资产、绘制链、时间行为有证据，无超出已确认容差的未解释差异。
- **有条件通过：** 平台差异已量化、说明并经项目方接受；不得统计为完全 1:1。
- **未通过：** 存在未解释的关键资源、构图、轨迹、歌词同步、音频响应或合成差异。
- **阻塞：** 缺少原版输入、资源、设备能力或用户决策，无法可靠对照。


| 维度 | 验证内容 |
|---|---|
| 资源一致性 | 是否使用相同图案、图片、纹理、字体、SVG、shader 和配置；资源是否发生未记录替换 |
| 几何与构图 | 形状、尺寸、位置、比例、层级、裁剪、相机和视口映射 |
| 轨迹与时序 | 路径、关键帧、缓动、速度、相位、循环、入场/退场和暂停恢复 |
| 色彩与合成 | 颜色、渐变、透明度、发光、阴影、描边、混合模式、色彩空间 |
| 粒子行为 | 粒子数量、分布、生命周期、速度、轨迹、消散和随机性 |
| 歌词表现 | 字体、排版、逐字高亮起止、滚动、行切换、歌词与媒体时钟同步 |
| 音频响应 | 输入波形/频谱、频段映射、平滑、峰值响应和动态参数 |
| 性能与稳定性 | 帧率、掉帧、CPU/GPU、内存、发热、切歌、后台/前台和长时间播放 |

GPU 驱动、字体栅格器和色彩管理可能造成跨设备像素差异。必须量化并记录差异，不应空口承诺所有设备逐像素完全相同。

## 9. 给豆包 AI 的执行指令（可直接复制）

请以本文《极悦界 Folia 原版歌词动画原生 1:1 复刻技术方案》为执行依据。当前正式路线已经确定为 Android 原生渲染，WebView 路线已废弃。不要继续修 WebView，也不要把 WebView PoC 合并到 main。

先检查极悦界当前分支和工作区，盘点 18 种模式哪些已经移植、部分移植、尚未开始。用户已经完成部分动画移植，不要把任务退回到从零审计，也不要对没有变化且已有充分证据的部分反复做全量验证。所有代码修改必须在独立功能分支进行，不得污染 main。

上游 Folia 固定基线：
- 仓库：chthollyphile/folia-major
- commit：a82d000d077e4731427bff895db5dc6b3c3c8c7b
- 先确认本地源码确实对应该 commit。

最重要的要求：原版资源优先于重新实现，原版算法优先于自行仿制，原版动画轨迹优先于重新设计。必须完整盘点 Folia 原版的图案、图片、SVG、纹理、遮罩、噪声图、Shader、Mesh、字体、配色、图层、相机、混合配置、后处理、动画路径、关键帧、缓动函数、粒子生成规则和时间映射。能够直接复用的原始资源不得自行重画或替换；必须改写的平台接口应尽量保持原始参数、输入输出和视觉行为一致。

产品范围约束：Folia 只作为极悦界沉浸播放页的一套全局样式，不建设复杂自定义编辑器或参数面板。默认采用 Folia 原版明确提供的默认形态和默认参数，不把所有内部参数暴露给用户。遇到 Folia 没有明确默认值、存在多个可选形态而项目尚未指定、或选择会明显改变产品体验的地方，必须整理选项、差异和建议，标记为“待用户决策”，先向用户确认，不得擅自决定。只有用户明确要求时才增加自定义能力。

对尚未移植或确实需要改动的模式，沿完整依赖链追踪：
效果入口/配置 → 资源加载 → 图片/纹理/字体 → geometry/mesh → camera/material → shader/uniform → 动画时间/轨迹/粒子参数 → render target → blend/depth/post-process → 最终合成。
不要只摘取 shader 文件就宣称完成分析。

同时审查极悦界现有 Android 播放链路：确认实际 TrackPlayer、ExoPlayer 版本，是否存在可用 AudioProcessor/PCM 接入点，播放器媒体时钟如何获取，以及现有 RN 原生模块/视图的集成方式。不得假定 PCM tap 一定存在。

请交付：
1. 18 种模式的现状盘点；
2. 对本轮涉及模式的文件级依赖树，所有结论标注真实文件路径和代码依据；
3. 原版视觉资产清单，逐项登记原始路径、类型、用途、加载方式；
4. 动画资产清单，逐项登记轨迹、关键帧、缓动、粒子规则、时间映射；
5. 资产复用分级：P0 原样复用、P1 最小适配、P2 等价重实现、P3 替代方案；P2/P3 必须解释原因；
6. Web API 到 Android 原生 API 的映射表；
7. 默认形态决策表，明确哪些采用 Folia 默认值，哪些需要用户确认；
8. TrackPlayer/ExoPlayer 与 PCM/FFT 可行性审计；
9. 统一渲染基础设施方案，明确 2D/GLES/3D 后端、资源管理、时间轴、线程模型和各模式复用关系；
10. 只针对本轮变更与真实风险的必要检查项，不安排无差别重复验证；
11. 风险、阻断项、待用户决策项和下一阶段实施计划。

请区分“源码已确认”“根据代码推断”“尚未验证”。不得编造文件路径、API、复用比例或实机结果。先提交现状盘点和基础设施方案。对于用户已明确要求继续推进且依赖清晰的事项，可以按小批次实施；涉及产品默认形态或明显改变视觉效果的未决选择，必须先请用户决定。

## 附录 A：逐效果资产登记模板

### 执行顺序、阶段门禁与每批交付

豆包按以下顺序推进：1）确认 Folia commit、极悦界分支/工作区、文档版本和现有移植成果；2）将 18 种模式标记为已移植、部分移植、未移植、待核实，附代码路径或运行证据；3）优先审计本轮计划实施的模式及共享依赖，复用未变化且有充分证据的既有审计；4）核实源码默认值，将无唯一默认值或产品取舍项交用户决定；5）对 GLES Shader/FBO、字体度量、PCM/FFT、Surface 合成或 3D 相机等关键差异做绑定真实模式的最小 PoC；6）分批实施并保留现有可用实现，代码在独立功能分支；7）按第 8 章针对本轮变更验收；8）报告改动、测试、设备数据、差异和下一批任务。

执行代理不得自行决定：Folia 无唯一默认值的视觉形态；明显改变原版视觉的降级或资源替换；未经审计引入完整渲染引擎或升级 RN/React/Skia 主版本；改变产品边界或增加用户自定义能力；将有条件通过/阻塞写成完全 1:1；未实测即宣布性能达标。

每批交付报告必须包含：本批模式/模块/分支/基线；改动前状态和代码依据；Folia 原版路径、关键符号和默认值来源；修改文件、复用等级和适配原因；固定输入、关键帧、差异图及时间/音频数值；构建测试命令、结果和未执行项目；设备/GPU/GLES、帧时间、内存和稳定性（未实测明确标记）；未决事项、用户决策和下一批计划。


| 字段 | 填写内容 |
|---|---|
| Visualizer / 效果名称 |  |
| Folia commit |  |
| 入口文件 / 配置文件 |  |
| 图案 / 图片 / SVG / 纹理路径 |  |
| Shader / Mesh / Camera / Material 路径 |  |
| 动画路径 / 关键帧 / 缓动 / 粒子规则 |  |
| 字体 / 歌词排版 / 色彩参数 |  |
| 原版加载与渲染链路 |  |
| 复用等级（P0-P3） |  |
| 移植修改与原因 |  |
| Folia 默认值 / 是否需要用户决策 |  |
| 验证证据与未解决差异 |  |

## 附录 B：完成定义

- **资产层面：** 所有可复用原版资源均已盘点；未复用项有明确理由和替代方案。
- **算法层面：** 原版绘制算法、动画曲线、时间映射、粒子规则和歌词同步逻辑已复用或等价实现。
- **渲染层面：** 完整绘制链路（几何、相机、材质、shader、纹理、混合、后处理）已验证。
- **视觉层面：** 只对新实现、关键改动或出现问题的部分做必要对照；已有实现及其有效证据可以沿用，不要求无差别重复验证。
- **产品范围层面：** Folia 作为沉浸播放页全局样式落地；默认形态已按原版默认值确定；所有无明确默认值或需要产品取舍的项目均有用户决策记录；未擅自扩展复杂自定义功能。
- **工程层面：** 有源码映射、回归测试、性能数据、兼容矩阵和已知差异记录。
