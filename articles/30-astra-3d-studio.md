---
id: 30
title: "GPT-6.3 Astra 3D 工作室：让 Agent 自己看画面、自己改到不假"
category: "AI 与 Agent"
tags: ["GPT-6.3 Astra", "3D", "Three.js", "Blender", "Unreal", "Persistent 模式", "Movez"]
pinned: false
cover_key: astra-3d-studio-01-cover
summary: "Movez 的观点：Astra 做 3D 强，不是因为它懂 Three.js 或着色器，而是它能跑一个长闭环——搭场景、渲染一帧、看自己渲出来的像素、修掉看起来假的地方、再渲。这篇把整套玩法打包成一个「3D 工作室」：一个主智能体领队，多个引擎和生成模型各管一摊，人只写场景简报、定时间预算、用导演的语言纠偏。全文九章：装工作室、按镜头选引擎、渲染—截图—修正循环、写简报拆子智能体、给 Persistent 模式上时钟、Blender 脚本建模、生成资产供应链、Unreal 开放世界、跳过引擎手写 C++ 渲染器，最后附 12 条提示词的用途清单和「第一晚两小时」路线。模型名、版本、耗时和配额数字都是作者与各创作者的自述，未经独立核实。"
source_note: "来源：Movez（@0xMovez）X Article《GPT-6.3 Astra: how to build a realistic 3D Studio ( full prompting course)》，2026-12-18，https://x.com/0xMovez/status/2133949526553567667 。本文用自己的话整理成学习笔记，提示词模板只转述它做什么、关键规则是什么，不照抄原文。模型名（GPT-6.3 Astra、Gemini 4 Neon）、引擎版本（Three.js r187、Blender 5.2、Unreal 5.9）、发布日期、Persistent 模式 24 小时、价格与配额都是作者的呈现，未向 OpenAI、Google 或各引擎厂商核实；文中嵌的约 25 条他人帖子多为视频，没有逐条看，耗时、配额百分比、三角面数、玩家数等都是创作者自述经作者转述。作者在文中推广自己的 Substack 和开源仓库，语气带货。原文 19 张图（含封面）已全部收录。"
updated_at: "2026-12-21T00:08:00.000Z"
---

# GPT-6.3 Astra 3D 工作室：让 Agent 自己看画面、自己改到不假

这篇的核心论点一句话：**Astra 做 3D 的强项不是懂 Three.js 或着色器，而是能跑一个长闭环**——搭场景、渲染一帧、看自己渲出来的像素、把看起来假的地方修掉、再渲染。作者把这套玩法打包成一个「3D 工作室」：一个主智能体领队，多个引擎和生成模型各管一摊，人只做三件事——写场景简报、定时间预算、用导演的语言纠偏。

开篇给了两个例子（都是作者转述）：一个可玩的城市，9.99MB、1 小时 02 分、只用了 2 条提示词；另一个游戏 68 条提示词、23 小时，做到 7 万玩家。按作者说法，模型 12 月 11 日发布，文中嵌了 OpenAI 12 月 12 日的发布帖，开头还先推了自己的 Substack。

先把话说在前面：开篇承诺了不少东西——完整工作室搭建、团队分工、按镜头选引擎（声称 5 天里看了 30 多个真实作品）、渲染—截图—修正的 harness、像外景勘景员一样写简报、给 Astra 上时钟加中途纠偏、第二个模型当评审、真实成本（声称从每周配额的 0.25% 到「几乎全部」）、作者自己的游戏 Highwater 完整构建日志（36 个智能体任务、一夜、公开站点）、跳过引擎手写 C++ 渲染器、12 条可复制提示词。实际交付要打个折：**没有独立的成本章节，Highwater 的完整日志也没有**（只提了几句）；第 04 章说「第 09 步有完整日志」，但第 09 章其实是 C++ 那章，编号对不上。开篇说城市例子用了 100 美元套餐配额的 3.6%，嵌的原帖却写 200 美元 Pro 套餐，前后不一致。流程本身是完整的，数字和承诺要打折，文末集中说。

这跟本站前面几篇接得上：第 17 篇是同一作者 Movez 讲 Gemini 4 Neon 智能体团队，第 18 篇是拿 Neon 做能卖的东西的十条心得；第 25 篇 8 种模式里，harness 和评估是横贯原则，这篇的渲染循环就是 harness 的具体形态；第 26 篇讲 Astra 五级玩法，这篇是它在 3D 这一条线上的展开。

## 地图：工作室的四张桌子

![工作室地图：赛车 HUD、虚幻引擎城市、水池场景拼图，四个工位各管一摊](kbimg:astra-3d-studio-02-four-desks.jpg)

作者把工作室拆成几个工位，每个工位一个负责人：

| 工位 | 负责什么 |
|---|---|
| Astra（Codex，Persistent ∞ 模式） | 写场景、脚本和 harness，渲染测试帧，自己看图自己改 |
| Three.js r187 + WebGPU + TSL | 实时场景，能打包成单个 HTML 或静态站点直接发 |
| Blender 5.2（bpy 脚本 + MCP） | 重几何、绑定、路径追踪烘焙、Cycles 电影级渲染 |
| Unreal Engine 5.9（Unreal MCP） | 开放世界、MetaHuman、Nanite、Lumen 光照 |
| fal / Tripo / 图像生成 | 参考图、纹理、主角网格、带绑定的角色、声音 |
| Gemini 4 Neon | 头脑风暴简报，当第二双眼睛试玩评审 |

后面九章就是逐个工位讲怎么装、怎么用、什么时候用哪个。

## 01 装工作室：先把工位摆好

![Persistent 模式界面：ChatGPT/Codex 设置里的开关和 ∞ 按钮](kbimg:astra-3d-studio-03-persistent-mode.jpg)

作者的说法是：除了 Unreal 占硬盘和生成服务的花费，其余都免费或已含在订阅里。步骤大致是：

1. **开 Persistent 模式**：更新 ChatGPT 桌面端或 Codex CLI，在设置里启用 Persistent 模式，选 GPT-6.3 Astra，按 ∞ 按钮。按作者说法，单次请求最长能跑 24 小时，CLI 里也有对应命令。
2. **本地渲染套件**：Node 跑场景，Playwright 无头 Chromium 带 WebGPU 截图，FFmpeg 把帧拼成视频（原文给了 macOS/Windows 安装命令）。作者还提到 @teddyaisi 用类似方法出 4K。
3. **Blender 5.2 LTS + MCP**：用 `codex mcp add` 接入，插件随 Blender 启动，Codex 能看场景、能在运行中的 Blender 里执行 Python。长任务前先保存，或者开安全模式拦危险操作。
4. **Unreal 5.9 + Unreal MCP**：作者称 5.9 在 12 月 10 日发布，实验性的 Unreal MCP 随编辑器启动，配置细节在第 08 章。
5. **fal 和 Higgsfield 走 MCP**：原文给了添加和登录命令。作者称 Higgsfield 是 OpenAI 插件市场里的插件（v1.2.1），提供第二套图像/视频/3D 工具。

不想自己接线，可以用作者的开源仓库 github.com/0xCodez/astra-3d-studio（有在线演示）：一句话简报，它先研究光线、材质、物理；一切都由代码生成——几何、程序化材质、光、运动、声音，不用任何生成资产。仓库里有五个练习：

- **Meridian No.7 实景镜头**（光学与材质，Blender Cycles 转 GLB）
- **Vesper 蛋白石台灯**（光，Three.js）
- **Valley Station 时钟**（物理与声音，Three.js + Web Audio）
- **Meridian 丝质横幅**（布料与运动，来自 Highwater 竞技场）
- **Brass gallery 黄铜画廊**（场景组装，Unreal 5 转 GLB）

![仓库练习：黄铜实景镜头与蛋白石台灯的黏土/线框/成片三联图](kbimg:astra-3d-studio-04-repo-exercises.jpg)

仓库流程是克隆、安装、跑 doctor 自检；简报命令生成 BRIEF.md（校准陀螺仪加评审清单）；Three.js 场景是确定性的——同一个时间参数永远出同一帧，还有黏土等通道，渲染命令一次出三个通道，这就是第 03 章说的「眼睛」。

第一天建议装的技能：OpenAI 的 Game Studio 插件（Three.js、R3F、Rapier、glTF、试玩），Amir Mušić 的 blender-cinematic-loops 等。用法是在提示词里按名字调用技能，装完开新会话。文中嵌了 @AmirMushich 12 月 15 日的帖子，称 Astra 现在是个免费的动态设计师。

## 02 按镜头选引擎：五种栈

![五种栈总览：五列对照，从纯 Three.js 到智能体原生引擎](kbimg:astra-3d-studio-05-five-stacks.jpg)

作者把这几天时间线上的作品归成五种栈，选型逻辑是「你要什么镜头，就选什么栈」：

**栈 1：纯 Three.js 单个 HTML。** 浏览器游戏、谁都能打开走进去的场景。例子：@TokenGremlin 的赛车城市 9.99MB、2 条提示词、1 小时 02 分（嵌的原帖说用了 200 美元 Pro 配额的 3.6%）；他另一个首日作品 1 小时 11 分，单个 HTML 小于 15MB、无外部资产。@Avenoxai 的悬浮滑板游戏 19 分钟；@ish_creative 的写实水池漫步只有 124KB；@norio 的东京街道已上线（norio.github.io/tokyo-platform，嵌的帖子称 Astra max 40 分钟内一发入魂，但招牌朝向是错的）；@diegocabezas01 在 Persistent 模式下做的战斗机起飞，发动机声音驱动镜头抖动。

**栈 2：Three.js 只当管线，上面架自研引擎。** 「这是真的吗」级别的场景从这里开始。@Dimillian 的 Afterlight：Three.js 只管相机和 GPU 缓冲，C++ 做多反弹全局光照，GLSL 着色（有在线站点）；@ish_creative 观察到 Astra 用 C++ 时质量会跳一档；@pradeepXkapoor 跳过浏览器，用 C# + Direct3D 着色器做了 Windows 骑龙游戏，1080p 约 54fps。

![Afterlight：水池场景与光照参数，Three.js 只当管线、C++ 算光](kbimg:astra-3d-studio-06-afterlight.jpg)

**栈 3：Blender 当电影渲染器。** 你要的是镜头，不是游戏时用。@mizugame_22 用 Cycles 重建 1987 年的九龙城寨：50 秒、14 个镜头、102 个人，全部脚本生成。

![Blender 九龙城寨：成片/黏土/线框三联图，全部脚本生成](kbimg:astra-3d-studio-07-blender-kowloon.jpg)

**栈 4：Unreal 5.9。** 带真人角色的开放世界。@xikhar 12 小时、@kevin_t_ngo 18 小时、@echtzeittokyo 约 4 天，都是 Unreal、Blender、生成资产混着用。

![Unreal 作品拼图：多个开放世界案例，标注了作者账号](kbimg:astra-3d-studio-08-unreal-cases.jpg)

**栈 5：智能体原生引擎。** @SeanPinnock 的 Rust 引擎 Talos，确定性模拟、亚秒级启动；作者称基准测试里智能体在同类任务上快 2–3 倍、只用 1/2 到 1/3 的 token。

经验法则：**先从 Three.js 开始；几何重了去 Blender；要真人角色或开放世界去 Unreal。**

## 03 渲染→截图→修正：给 Astra 一双眼睛

![闭环示意：渲染、截图、看图、修正，再渲染](kbimg:astra-3d-studio-09-render-loop.jpg)

这是全篇的方法核心：**Astra 只能修它看得见的东西。** 作者说时间线上每个好结果，背后都有这一步，只是藏着没露。@teddyaisi 的要点是：当整个世界都在文本文件里，Astra 就能自己跑完整循环，不用你碰。

关键技巧是「一个时钟」：所有波浪、车辆、相机运动都由同一个确定性时间 t 驱动，无头 Chromium 在任意 t 截图，改前改后同一个 t 出同一帧，可以直接对比。Playwright 截图、FFmpeg 拼视频。

harness 提示词的要旨（转述）：在搭场景之前，先把渲染 harness 搭好——能打开的本地开发服务器链接、固定相机和时间点的 6 张证明静帧、MP4 导出等。先有眼睛，再建世界。

游戏同理：锁相机路径加录制输入，就能重放同一个镜头。@max7dev 的技巧是改一盏灯、重放同一条、对比差异；@Avenoxai 的地铁游戏仓库是成熟版：120Hz 模拟，npm test 验证确定性重放，41 项检查（作者数字）。动态设计也一样：Python 逐帧画图，小 C++ 渲染器给工作室打光，FFmpeg 导出 1080p。

## 04 写场景简报，拆给 7 个子智能体

![简报解剖：哥特教堂场景与简报的四个块](kbimg:astra-3d-studio-10-brief-anatomy.jpg)

最大的错误是规定技术手段——指定某个 bloom 通道、指定平面反射。正确做法是**像建筑师、摄影师、植物学家一样描述这个地方**，让 Astra 自己选技术。

真实简报例子：@teddyaisi 的森林大教堂——60 秒 4K 电影感漫游，一座被遗弃 100 多年的欧洲哥特教堂。简报里没有 Blender 节点名、没有面数预算，Astra 先给自己写笔记，研究哥特建筑的传力路径等。文中嵌了他 12 月 14 日的文章《How to Make Realistic 3D Scenes with GPT-6.3 Astra (A Crash Course)》，称 3 天做了 4 个代码构建的 4K 场景（雨街等）。

@norio 的结构（日译英）：提示词在 Astra max 上 30–40 分钟一发入魂，四个带标签的块——**设定、光线与氛围、细节、执行/分工**（要旨）。同样的简报形状加一张参考照片，做了镰仓铁路道口，38 分钟。

作者的洞察：简报的最后一块其实是一张组织架构图。「需要多少子智能体就用多少」加一份分层清单，就把一个 Astra 变成了团队；@Dimillian 的 Afterlight 一次运行结束时有 7 个智能体干完活。

作者自己的拆法是**按文件拆**，并行智能体绝不改同一个文件：

| 角色 | 负责文件与职责 |
|---|---|
| Lead（领队） | BRIEF.md、main.js、stage.js；集成模型；保证相机、构图、捕获能跑 |
| Model（模型） | geometry.js；一个组，米制，+Y 朝上、+Z 朝前，桌面 y=0 |
| Finish（表面） | materials.js；材质名开工前先和 Model 约定好 |
| Light（光线） | lighting.js；交回相机目标、眼睛位置、FOV |
| Motion（运动） | motion.js；姿势函数在 seek、重放、刷新后变换一致 |
| Review（评审） | qa.js、QA.md；量尺寸，看过真实帧才签字 |

![团队分工：Lead 领队，Model/Finish/Light/Motion/Review 按文件拆](kbimg:astra-3d-studio-11-team-split.jpg)

给 Lead 的交接要点（转述）：拆分之前，先把尺寸、材质槽位、轴心点名字约定好。作者在 T3 Code 里跑这个团队。Lead 提示词要旨：你是队长，前 10 分钟不要自己动手，把场景拆给子智能体，一人一层。

## 05 给 Persistent 模式上 3 小时时钟，用导演批注纠偏

![3 小时运行时间线：检查点与纠偏时机](kbimg:astra-3d-studio-12-three-hour-run.jpg)

作者称 Astra 是第一个会按给定时间自己调节节奏的模型，引 Codex 负责人 Tibo（@thsottiaux，12 月 12 日）的话大意：可以 2 分钟赶完，也可以花 20 分钟打磨。时间预算就是简报的最后一行。

@teddyaisi 的九龙猫步道简报结尾大意：每一轮都严厉批评任何暴露 CG 痕迹的地方，一直改到看起来像实拍素材；给了 3 小时，它跑了六轮完整批评才出最终渲染；5 小时的曼谷场景细节更多。长时钟买的是看得见的细节：@EHuanglu 的动漫村庄跑了 7 小时（火影村，标注了 AI 生成）；@LexnLin 的特写证明相机贴近时小细节也立得住。

**只看两次，别悬停盯着**：15–20 分钟时打开本地链接，在着色器变重之前检查 blockout 构图；最终导出前，用 4K 拖看特写静帧。直白的导演批注胜过技术指令，@Dimillian 和 @teddyaisi 的真实纠偏大意是：修相机和曝光；把阳光下的地面从蓝改红并重算反弹光，等等。文中嵌了 @Dimillian 12 月 14 日的帖子（自研引擎写实项目启动，4 张图）。@n1stal 的警告大意：可以含糊、可以有野心，但要频繁汇报进度。

第二个模型当评审：@oguzsai 的 3D 无尽跑酷跑了 3 小时以上、5 次迭代、18 个机制，用 Gemini 试玩评审。Gemini 4 Neon 评审提示词要旨：附上屏幕录制，你是严厉的试玩者加摄影师，列出问题；把清单贴回正在运行的 Astra 线程当纠偏。

诚实的下限：@earthtojake 的蛛网摆荡游戏不是一发入魂，68 条提示词、23 小时、从零重启两次——就是开篇说的 7 万玩家那个案例。

## 06 在 Blender 5.2 里用 Python 脚本建场景

![Blender 分层：黏土、材质、成片三层推进](kbimg:astra-3d-studio-13-blender-layers.jpg)

Astra 不拖顶点，它**写 Python 搭场景、渲染、看图、改代码**。整块是一个可重跑的文件，所以 Blender 这条路能放大。规模例子：@dhruvalgolakiya 用 Astra + Blender + fal 做悬崖场景，2 小时出 V1，先黏土后光线材质。

作者的 Blender 起手提示词要旨：用 Blender MCP，场景写成 /blender/ 下的 Python 脚本，一层一个脚本（地形、建筑、道具……），先黏土通道，再材质，最后成片渲染。

成品循环和揭示镜头用 Amir 的 blender-cinematic-loops 技能：先低分辨率动态测试，渲染 73 帧，对比首尾帧；例子提示词要旨：6 秒竖版 24fps 循环，铬甲虫展开翅膀之类。重 Cycles 渲染会压垮笔记本，@earthtojake 用 renderboy.dev 按需租 GPU。

![Blender 提示词截图：聊天界面与 Blender MCP 调用，模型名显示为 GPT-6.1 Sol Light](kbimg:astra-3d-studio-14-blender-prompt.jpg)

注意这张截图里模型名写的是「GPT-6.1 Sol Light」，和全文的 Astra 6.3 对不上，文末打折一节会提。

## 07 用 fal、Higgsfield、Tripo 生成角色、道具和特效

![资产供应商：fal、Higgsfield、Tripo 各管一摊](kbimg:astra-3d-studio-15-asset-suppliers.jpg)

纯代码擅长建筑、水、光，不擅长脸、布料、有机的主角道具，所以 Astra 通过 MCP 调用其他模型当供应商。@xikhar 的智能体游戏原型清单：图像做参考和纹理，视频做参考和动画指导，3D 生成做超复杂细节资产，音频模型做音乐和音效；全部走 fal，一个密钥加 MCP。他的 GTA 风格测试在 fal 上花了 150 美元以上（嵌的 12 月 12 日帖子：12 小时，Unreal × fal × Blender）。

角色用 Tripo 绑定一次：@MengTo 让 Astra Persistent 跑了 30 小时做艾尔登法环主题公园，角色用 Tripo3D 生成加绑定；他开源技能的路线是 H3.5 出最接近的外观、Smart Mesh P2.0 出干净四边面、再绑定等。

一个资产过四个工具：@kevin_t_ngo 的 Signal Nine 是最清楚的拆解——飞机先由 fal 生成图像，再 Tripo H3.5 做 3D 研究，在 Blender 里重建成 26 个网格物体，最后在 Unreal 5.9 里沿相机路径飞。

![Signal Nine 飞机管线：生成图→3D 研究→Blender 网格→Unreal 飞行](kbimg:astra-3d-studio-16-signal-nine-plane.jpg)

道具从图像来：@echtzeittokyo 的银翼杀手公寓，Astra 数墙上的砖、解算电影相机位置、通过 MCP 在 Blender 建模；或者用 Higgsfield 做 3D 这一步：把参考图发给 generate_3d，或在 Scene Builder 3D 里 blockout 再拉 .blend 进来。资产智能体提示词要旨：/refs/props/ 里每个道具先生成干净的产品风参考图，再转成网格。

4 秒片段当特效：Amir 用 LTX-2.5 在纯黑背景上生成爆炸（两条约 1 美元），智能体把它抠出来。

## 08 在 Unreal 5.9 里用 Unreal MCP 建开放世界

![Unreal MCP 工具集：编辑器与工具集界面](kbimg:astra-3d-studio-17-unreal-mcp.jpg)

作者称 5.9 在 12 月 10 日发布，比 Astra 早一天，是为智能体造的，Unreal MCP 随编辑器启动。把 Codex 接上分四步：启用 Unreal MCP 插件（默认开）加 All Toolsets，重启；在编辑器偏好 Agentic Workflows → MCP 里确认自动启动服务器和端口（原文给了端口）；MCP Client 选 Codex 生成客户端配置，或跑控制台命令；从项目文件夹启动 Codex，先问它当前选中了哪些 actor。工具集覆盖 actor、Blueprint、材质、MetaSound、PCG、Niagara、Sequencer、性能分析等。限制也写明了：实验性、仅回环无鉴权、工具调用在游戏线程上串行。

Unreal 作品的共同线：@xikhar 用 MetaHuman + GASP 走跑，其余动画全部自制，第一个作品没用外部 3D 资产；@kevin_t_ngo 18 小时（Astra + Unreal + Blender + fal），雨景最耗时，因为雨滴必须打湿表面；@echtzeittokyo 约 4 个整天，4090 上流畅，用掉了 200 美元套餐每周配额的几乎全部。文中嵌了他 12 月 16 日的银翼杀手 Deckard 公寓拆解（数砖、解电影相机、Blender MCP 建模、道具 Seedream→Tripo、Unreal 5.9 实时）和 @kevin_t_ngo 12 月 13 日的 18 小时作品。@xikhar 第二次 Unreal 测试后自称「懒人提示」，称 200 美元套餐加 fal 加 Unreal 达到了接近 GTA6 的画面和玩法（嵌的 12 月 15 日帖子引了 Epic 的 Daniel Vogel 说 GTA 的模块终将落入 AI 之手）。

![Unreal 作品拼图：银翼杀手公寓、雨街、MetaHuman](kbimg:astra-3d-studio-18-unreal-works.jpg)

不开编辑器用 Unreal：作者仓库的 brass gallery 故意做得很小——石拱下一口一米的黄铜钟；关键是构建方法：Python 桥先在 Unreal 外把整张地图规划好，再进编辑器建（规划/构建命令要旨，规划只读）。Unreal 起手提示词要旨：你通过 unreal-mcp 连着我的 Unreal 5.9 编辑器、通过 blender MCP 连着 Blender，还有 fal，建场景 X。诚实的缺口：5.9 的 Web 导出是实验性的，需要源码构建和移动渲染器。

## 09 跳过引擎：用 Astra 手写 C++ 渲染器

![C++ 作品拼图：teddyaisi 的海港与小镇、petergostev 的短片](kbimg:astra-3d-studio-19-cpp-works.jpg)

第三条路，一些最「不可能」的结果出自这里：Astra 把几何、光、相机和渲染器全自己写，逐帧渲染。什么时候走这条：要电影/过场而不是可玩的；不想操心资产授权（每个网格、纹理、声音都来自代码）；付得起每帧几分钟（不需要 60fps）。想走进去就回 Three.js 或 Unreal，Highwater 两条都做。

从风格库起步，别从空白文件起步：Peter Gostev 发布了 630 个可复用的 C++ 风格，每个是一条 6 秒短片加一份短配方（嵌的 12 月 12 日帖子，站点 cpp-3d-styles.petergostev.chatgpt.site，仓库 github.com/petergpt/cpp-3d-styles）；他最喜欢的是 90 岁老妇人带着手绘地图回香港。仓库的 AGENTS.md 给 Astra 三条命令，免得它把整个目录塞进上下文（克隆后用 styles.py 按关键词找等）；然后技能接手：先测最难那一拍的运动、渲染、评审、交付 MP4 加代码。值得偷的一条规则：成片需要独立的画面评审和声音评审。Peter 的起手提示词要旨：打开仓库、读 AGENTS.md、按 Code to Video (C++) 技能做一条指定秒数的短片；如果外观已知，在风格查看器里点 Copy recipe，替换掉「最多建议三种风格」那行。

进阶自研光线追踪：@teddyaisi 整个海港纯 C++ 加自研 Metal 光线追踪器，Mac 上无引擎，船爬升 20 米（原文数字）；他的回复补充：2060 万个三角面、无导入模型/纹理、Metal 离线路径追踪 4K、每像素每帧 48 个采样、逐帧渲染、36 抽头空间滤波（深度加法线引导）降噪、14 层 Python 合成声音。第二天相机进山坡小镇，同一世界 3660 万个三角面（嵌的 12 月 17、18 日帖子）。注意他拆解视频的顺序：线框、黏土、成片——就是第 03 章的循环；先渲黏土通道确认形状，再把采样花在材质上。C++ 无引擎电影提示词要旨：纯 C++17、无引擎、无导入模型/纹理，做指定秒数指定场景的短片，先测最难的镜头，逐帧渲染，独立画面加声音评审等。

## 12 条提示词：各自解决什么问题

作者说前 6 条来自创作者的真实提示词，其余是他自己的总结。下面只转述每条的用途和关键规则，不照抄原文：

1. **开放世界赛车（两条中的第一条）**：受 Forza Horizon 启发的写实 AAA 开放世界赛车游戏，Blender + Three.js + WebGPU，先把可玩的城市和驾驶做出来。
2. **打磨轮（第二条）**：全面的 AAA 级打磨，把每个占位资产换成高度细化的自建资产，材质、光线、细节逐项升级。
3. **自研引擎 + C++ 路径追踪**：从空仓库开始，从零做写实可玩的第一人称浏览器体验，Three.js 只当管线，C++ 多反弹光照（Afterlight 路线）。文中嵌 @max7dev 12 月 13 日帖子，称 Devin + Astra 的自研引擎架在 Three.js 上，在 M5 Pro 的 Chrome 里跑。
4. **可走进的水池（源头作品）**：浏览器里能跑的最写实第一人称体验，强调看起来的真实，胜过技术清单。
5. **重放锁定的光照测试**：可玩的 Three.js 场景（僵尸抓肩），120Hz 模拟，保存初始状态加输入，精确重放对比光照。
6. **游戏加预告片一条龙**：运行游戏本身并导出完整重放，固定 60fps 捕获恰好 2400 帧，做 40 秒预告片。
7. **简报写手（开 Codex 前先问 Gemini 4 Neon）**：为多小时场景给 3D 编码智能体写简报，头脑风暴五个视觉冲击强的真实地点，扩成简报素材。
8. **定时场景模板**：45 秒、原生 4K、连续镜头、Three.js + WebGPU + TSL、纯程序化代码、无导入资产，写明时间预算加批评轮次。
9. **CG 瑕疵猎手**：暂停新功能，4K 渲 6 张证明静帧，列出每个 CG 瑕疵（漂浮物体、重复纹理、假反射……）逐个修。
10. **相机先于着色器**：保留所有资产和光线，把相机挪到真人会站的位置——1.6 米眼高、前景遮挡物等，构图先于着色。
11. **带技能的动漫小镇（Amir 的 README 简报）**：在现有 Unity 项目里调用 $anime-game-builder，五分钟山坡洗衣店悬疑。
12. **交付（任何浏览器作品的最后一轮）**：打包成不超过 15MB、可离线打开的单个 HTML 加静态站点文件夹，附 20 秒预告渲染。

## 你的第一晚：2 小时 Persistent 场景

作者给的入门路线七步：

1. 装第 01 章的套件加启用 Persistent（20 分钟）。
2. 在测试立方体上跑第 03 章的 harness 提示词，确认 6 张静帧加 MP4（15 分钟）。
3. 用提示词 7 让 Gemini 4 Neon 给五个地点，选一个（10 分钟）。
4. 把提示词 8 模板填上「2 小时」，贴进 Codex 按 ∞（5 分钟）。
5. 第 20 分钟打开本地链接，发一条构图导演批注（5 分钟）。
6. 去吃饭，回来跑一次提示词 9，让它跑完。
7. 下个周末把主角道具挪到 Blender（第 06 章）或整件搬进 Unreal（第 08 章）。

## 结论：瓶颈从手挪到了眼睛

作者的收尾：瓶颈从手挪到了眼睛。一周前写实场景意味着几个月建模加付费资产包，现在是一个文本文件夹加一个长闭环；时间线上的赢家不是更会写着色器的人，而是更会写外景笔记、更会选检查点的人。Astra 建世界，Blender 和 Unreal 扛重量，你决定什么算真实。

## 需要打折的地方

- **模型名和版本全是作者口径**：GPT-6.3 Astra、Gemini 4 Neon、Three.js r187、Blender 5.2、Unreal 5.9、发布日期、Persistent ∞ 24 小时、价格和配额，都没有向 OpenAI、Google 或各引擎厂商核实。第 06 章截图里模型名显示为「GPT-6.1 Sol Light」，和全文的 Astra 6.3 对不上。
- **开篇承诺没兑现两项**：没有独立的成本章节，Highwater 完整构建日志也没有（只有提及）；第 04 章说「第 09 步有完整日志」，第 09 章却是 C++ 章，编号错位。开篇说城市例子用了 100 美元套餐配额的 3.6%，嵌的原帖写 200 美元 Pro 套餐，前后不一致。
- **数字都是自述转述**：文中嵌约 25 条他人帖子，多为视频，没有逐条看；耗时、配额百分比、三角面数（2060 万、3660 万）、7 万玩家、Talos 快 2–3 倍等，都是创作者自述经作者转述，未经核实。「接近 GTA6」「99% 的人」这类是带货话术。
- **「免费/已含」要打折**：生成花费是真金白银，文中自己的例子就是 fal 花了 150 美元以上；Unreal 占硬盘、重渲染要租 GPU。
- **Unreal MCP 按作者说法是实验性的**：仅回环、无鉴权、工具调用串行；Web 导出实验性、需源码构建。真要用之前先核对官方文档。
- **作者有利益相关**：开头推自己的 Substack，文中推自己的开源仓库和在线演示。流程可以照着试，结论和数字别照单全收。
