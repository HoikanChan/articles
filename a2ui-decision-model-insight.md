# 告别“把一切塞进一次生成”：基于 Google A2UI 决策模型实验的架构洞察与项目启发

做生成式 UI（GenUI），很容易掉进一个直觉陷阱：**当页面变慢、选错组件或提示词失控时，第一反应往往是继续往系统提示词（Prompt）里塞规则，或者换一个更大的模型“一口气把整页代码写完”。**

Google A2UI 决策模型实验的实证结论与这个直觉相反：**不要把“要不要画界面、选哪些组件、套哪张模板、开关哪些区块、哪个字段填哪”五个互相独立的决定捆死在一次逐字生成里；也不要把所有请求都串成一条重型流水线；更不要让后端已经拿到的结构化 JSON 白白再去聊天大模型里绕一圈。**

本文基于我们精读 Google A2UI 实验仓库（`a2ui-agent-experimental`），并使用真实在线模型 **`gemini-decision-1`** 与 **`qwen3.7-plus`** 抓取的完整协议报文、概率分布和耗时轨迹展开剖析。全篇按 **4 个独立的业务场景** 组织，每个场景先讲清楚“为什么要分出这一条”，再严格按照**真实执行顺序（步骤 1 → 步骤 2 → …）** 把核心原理与真实报文穿插进去，最后提炼出对 OpenUI 项目本身的五条架构启发（不涉及落地排期与实施步骤）。

---

## 1. 破局点：单次大模型生成 UI 的“全能黑盒”天花板

**OpenUI** 是我们当前迭代的生成式 UI 项目，已接入 **49 个组件契约**，体验目标是将流式首渲染时间控制在 **3 秒以内**。把所有控制决策压在同一次大模型逐字生成里后，结构性瓶颈直接暴露在实测数据上：

1. **纯文字问答仍在支付“组件契约税”。** 用户只问一条不需要任何界面的文本问题，只要走常规生成链路，组件契约部分就占去 **33,778 字符（约 3.4 万字）**。基线对比中，拦截为纯文字回复后该段直接归零（`33,778 → 0`，**-100%**）。
2. **局部需求要通读全量手册。** 请求“展示服务器近 24 小时 CPU 和内存趋势折线图”时，模型仍要同时读完表单、日期选择器、标签页、步骤条等无关定义，总提示词达 **38,686 字符**；按需剪枝为 7 个核心组件后降至 **24,723 字符**（**-36%**）。
3. **同构刷新反复重写整棵组件树。** 监控或订单卡片每次刷新时，字段结构未变、仅状态值从 `Delayed` 变为 `Delivered`，单次生成模式仍需重新输出整份布局 DSL，无法退化为单条增量数据更新。
4. **五个决策耦合在同一黑盒里，既测不准也换不动。** 出现“纯文字误出卡片”或“图表组件选错”时，无法单独对某个控制环节做单元测试、缓存或切换底层模型。

官方指南用一段为 `"Where is my order A-1042?"` 生成的 A2UI Express 片段，把这五个藏在单次逐字输出里的决策标了出来：

```text
<a2ui>                                  # [决策 1] gate:needs_ui：本轮到底需不需要界面？
$/order/id = "A-1042"                   # [内容] 数据、文案与动作名始终由内容面提供
$/order/status = "Delayed"              # [内容] （若改用服务端 @macro，主模型只传订单号等参数）
$/order/eta = "Dec 14"                  # [内容]
root = Card(                            # [决策 2] prune:*：选 Card/Column/Text/Button 这 4 个组件（共 18 个）
  Column([                              # [决策 3] route:template：页面整体怎么排布？
    Text($/order/id),                   # [决策 5] bind:<target>:<slot>：哪个字段填入哪个槽位？
    Text("Running late", "caption"),    # [决策 4] gate:<component>：可选提示行要不要显示？
    Text($/order/eta),                  # [决策 5] bind:<target>:<slot>
    Button(Text("Track package"),       # [决策 2] + [内容]
      action=Event("track", {id: $/order/id}))  # [决策 5]
  ])
)
</a2ui>                                 # [决策 1]
```

这五项决策**互相独立且可按需组合**，每委托出一项，就从主模型里剥离一层控制负担；而**内容**（业务数据、文案标签、动作定义）始终留在主模型或服务端代码里。使用服务端 `@macro` 时，主模型甚至只需要传入订单号等参数，由服务端拉取数据并组装组件树。

**核心结论（TL;DR）：** 瓶颈根源不在于主模型能力不足，而在于把**“离散决策（路由、裁剪、选模板、槽位绑定）”**和**“开放式生成（组织话术与动态排版）”**混在同一次昂贵的逐字解码里。A2UI 的解法是把控制面拆出去，交给单次前向返回概率分布、**`total_output_tokens = 0`** 的决策模型，主大模型只处理开放内容。

---

## 2. 先建立全局视角：什么是决策模型，以及为什么要拆成 4 个场景

### 2.1 决策模型与三个基础概念

决策模型（Decision Model）是面向离散判断与排序的专用判别模型（如 Google `gemini-decision-1` / `gemini-decision-2`、TypeSafe `jev-1.14.0`）。它接收一段共享上下文 `input` 和一批带类型的结构化问题——布尔判断（`noul`，A2UI 决策接口中是非题的专用类型名）、多选一（`choice`）或打分（`score`）——在单次前向计算内直接返回各选项 `0–1` 概率，**不逐 token 生成文本或代码**。

此外，客户端适配器默认会对原始概率做一次温度锐化（**`T = 0.25`**：以 `0.5` 为界，小于 `0.5` 的概率进一步压向 `0`、大于 `0.5` 的进一步推向 `1`，用来拉大候选间的区分度）。下文同时展示原始值与锐化后值。

先统一 A2UI 源码中的三个基础概念：

| 概念 | 在 A2UI 中的具体定义 |
| :--- | :--- |
| **`Catalog`（组件目录）** | 前端允许渲染的组件集合。A2UI `BasicCatalog` 含 **18** 个组件；OpenUI 契约含 **49** 个组件。 |
| **`Preset`（预置模板包）** | 预定义布局模板集合（如 `detail`、`dashboard`、`form`、`checkout`，基础包共 **14** 张）。 |
| **`Surface`（独立画布）** | 由唯一 `surfaceId` 标识、可独立创建/刷新/删除的界面区域（如 `"order"`），更新互不干扰。 |

**前端渲染器零改动约束：** 无论请求经过 `DecisionCascadeRouter`、`DecisionFormat`、`GatedTemplateEvaluator`、`ToolPointerBinder` 还是 `ProseSurfaceUpgrader`，最终吐出的始终是**标准 A2UI v1.0 协议帧**（`createSurface` / `updateComponents` / `updateDataModel` / `deleteSurface`）。所有控制面拆解都收敛在服务端，前端渲染器无需感知或修改。

---

### 2.2 四大业务场景全生命周期总览

用**两把尺子**就可以把所有生成式 UI 需求切得清清楚楚：**① 需不需要主大模型理解或总结内容？ ② 页面是自由排版、固定模板，还是存量纯文本不能改？** 切出来恰好是 4 个互相独立的业务场景：

![A2UI 四大业务场景全生命周期架构图：四个生成场景与展示后表单语义校验闭环](https://cdn.jsdelivr.net/gh/HoikanChan/pics@main/img/a2ui-lifecycle-scenarios-v2.png)

图从左到右固定了**一次请求的生命周期环节**（请求入口 → 调主模型前 → 主模型生成 → 生成后编译/缓存/直出 → 前端渲染，外加右下角“展示后：表单语义校验”闭环），从上到下按本文第 3 节的讲解顺序排列 4 条独立场景：

| 场景 | 输入与业务特征 | 经过的环节（按执行顺序） | 核心收益 |
| :--- | :--- | :--- | :--- |
| **场景一**（第 3.1 节） | 开放提问，需要自由排版（或根本不需要 UI） | 入口 → **环节 2 前置分流与剪枝** → 纯文字短路 / 主模型精简生成 | 纯文字 0 组件；自由生成提示词最多裁掉 **36%** |
| **场景二**（第 3.2 节） | 需主模型理解总结，页面较标准且常高频刷新 | 入口 → 主模型（纯数据）→ **环节 4 先查缓存 → 未命中才编模板** | 提示词恒 **1,418 字**；同构刷新 **`0 ms`** |
| **场景三**（第 3.3 节） | 后端接口已返回规整 JSON，无需主模型总结 | 入口 → **跳过环节 2–3** → 脱敏 → 门控/直绑引擎 | 彻底绕开 4 秒多主大模型（**~370 ms** 出卡） |
| **场景四**（第 3.4 节） | 存量纯文本机器人上线已久，不愿改原 Prompt | 入口 → 原纯文本回复不变 → **环节 4 旁路挂卡** | 原对话零侵入，仅在包含具体记录时外挂卡片 |

**这 4 个场景是自动判断，还是开发者按入口人工选型？**
- **场景级选型由开发者按业务入口在代码里显式编排**，并非由一个黑盒总网关自动猜：例如“老纯文本机器人出口挂 `ProseSurfaceUpgrader`”（场景四）、“工具回调或按键实时表单直接接 `GatedTemplateEvaluator`/`ToolPointerBinder` 绕过主模型”（场景三）、“标准对话页给 Agent 配 `DecisionFormat`”（场景二）。
- **只有在同一个聊天框里混着纯问答、标准卡片和自由排版时**，才用 `DecisionCascadeRouter` 做自动分流（纯文字 / 模板 / 剪枝自由生成），避免手写硬编码分流规则。

**这 4 个场景之间能不能串联？**
- **内部默认顺序：** 只有**场景二**内部天然串着两步——**先查本地缓存，未命中再做模板编译**；如果编译时发现模板装不下，按图中向上虚线**回退自由生成**。
- **官方 `Composed` 三向分流组合（场景一 + 场景二）：** 官方设计意图是用前置路由器接管异构流量，拆成三个互斥出口——纯文字走 `TEXT_ONLY`（不调 UI Prompt）、模板装不下的走自由生成（**根本不进 `DecisionFormat`**）、**只有命中 `TEMPLATE` 的流量**才使用 1,418 字规则并进入场景二。但在当前实验版 SDK 中，外层路由结果不会透传给内层，导致 `TEMPLATE` 分支首轮仍要再跑一次内层路由批（总耗时 **`5,569.44 ms`**，详见第 4.2 节抓包拆解），适合异构混合流量 + 高频缓存复用，不适合纯模板单场景。
- **互斥，不需要串：** 场景三的价值就是跳过主模型，场景四面向不让改 Prompt 的老机器人，两者都独立使用。

*注：除了上述 4 个页面生成场景，A2UI 官方还定义了“页面渲染后的表单语义校验”与通用 `ask()` 原语，详见第 3.5 节补充。*

---

## 3. 逐个走通 4 个场景：按真实执行顺序拆解原理与实测数据

---

### 3.1 场景一：自由问答与自定义排版（主模型之前先分流、再剪枝）

**为什么要单独分出这个场景？**
对于开放式对话（比如航班客服提问或临时做一个小工具），在调主大模型之前面临两个躲不开的问题：① 一大半问题其实用纯文字就能答清，不该白读约 3.4 万字组件手册；② 就算真的要画界面，套不上固定模板时也只需要组件库里的一部分。**要想省 Token 和避免注意力分散，判断和瘦身必须发生在调主大模型之前。**

#### 步骤 1 · 发起一次前置批请求，先判“要不要画界面”（案例：航班客服问行李费）

用户在航班客服里只问了一句“经济舱行李费是多少？”（原文 `"What is the baggage fee for economy flights?"`）。前置分流器（`DecisionCascadeRouter`）把“要不要画 UI”“选哪层方案”“像哪张模板”“18 个组件各留不留”共 **21 道题**打包成 1 次 `POST /v1beta/decisions` 请求发出去：

```json
// 真实 wire_request（共 21 题：q_0 界面门控 + q_1 方案层级 + q_2 模板选择 + q_3..q_20 组件保留判断）
{
  "model": "gemini-decision-1",
  "input": "User request: What is the baggage fee for economy flights?\nCatalogs: https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json (18 components)\nRegistered templates: 14\nSandbox app allowed: False",
  "questions": {
    "q_0": {
      "type": "noul",
      "instructions": "Does this request benefit from a visual UI surface over plain text?",
      "criteria": {
        "true_description": "Structured or interactive UI improves clarity or usability.",
        "false_description": "A plain text response answers the request directly."
      }
    },
    "q_1": {
      "type": "choice",
      "instructions": "Which rendering tier best fits this request?",
      "criteria": {
        "template": "Match a pre-registered UI surface template directly.",
        "pruned_catalog": "Generate a UI surface with a pruned component subset.",
        "full_catalog": "Generate a UI surface with the full component catalogs."
      }
    },
    "q_15": {
      "type": "noul",
      "instructions": "Keep component 'Button' for this UI?"
    }
  }
}
```

模型在 **`445.61 ms`** 内返回响应（`total_input_tokens = 1565`，**`total_output_tokens = 0`**）：

```json
// 真实 wire_response 关键字段（经 T = 0.25 锐化前后对照）
{
  "q_0 (gate:needs_ui)": {
    "raw": { "type": "noul", "noul": 0.1247, "confidence": 0.8753 },
    "calibrated": { "yes": 0.000411, "no": 0.999589 }
  },
  "q_1 (route:tier)": {
    "raw": { "type": "choice", "choice": "template", "probabilities": { "template": 0.5848, "pruned_catalog": 0.2588, "full_catalog": 0.1564 } },
    "calibrated": { "template": 0.9583, "pruned_catalog": 0.0368, "full_catalog": 0.0049 }
  },
  "q_2 (route:template)": {
    "raw": { "type": "choice", "choice": "none", "confidence": 0.4030 },
    "calibrated": { "none": 0.9000, "detail": 0.0609, "article": 0.0387 }
  },
  "q_15 (prune:0:Button)": {
    "raw": { "type": "noul", "noul": 0.3280 },
    "calibrated": { "yes": 0.0537, "no": 0.9463 }
  }
}
```

*注：题号里如 `prune:0:Button` 中间的 `:0:` 是组件目录索引，表示来自第 0 个注册目录。*

这里体现了三个关键设计：**① 单批并发省往返**（21 题共享一份 `input` 前缀，只发 1 次 HTTP）；**② 确定性短路**（虽然同批 `q_1` 把 `template` 排到了 `0.9583`，但前门 `q_0` 校准后仅 `0.000411 < 0.50`，路由器直接返回纯文字 `TEXT_ONLY`，**丢弃其余 20 题**，下游 0 组件进入主模型）；**③ 无解码成本**（`total_output_tokens = 0`，不会吐坏 JSON）。

#### 步骤 2 · 若确定需要自由排版：做“双向依赖图闭包剪枝”后交给主模型

如果步骤 1 判定需要 UI 且选定精简自由生成（`pruned_catalog`），路由器直接复用同批的组件保留得分（默认阈值 `0.25`）裁剪组件库。**关键原理：** 不能简单按分数一刀切——万一删掉了父容器（如 `Column` / `Card`）或必需的数据子组件（如折线图依赖的 `Series`），前端渲染就会报错。所以 A2UI 会做**双向依赖图闭包**：以过线组件和最小结构底座为种子，向上沿父引用补齐可达根容器、向下补齐必需子组件类型，最后踢掉不可达的孤儿节点。

**案例 A（18 组件目录：4 人聚餐 AA 算账小工具）：** 用户要求“做一个 4 人聚餐 AA 算账页面，总额 120 美元，带一个调小费比例的滑块”（原文 `"Build an interactive dinner bill splitter for 4 friends totaling $120 with tip slider"`）。单批 21 题耗时 **`380.58 ms`**（`1,574 in / 0 out`），全部 18 个组件完整得分如下：

| 组件 | 原始 `noul` | 校准后 `P(yes)`（`T=0.25`） | 是否保留（精确 18→12） |
| :--- | :---: | :---: | :---: |
| `Slider` | `0.9728` | `1.0000` | 保留 |
| `Text` | `0.9386` | `1.0000` | 保留 |
| `Column` | `0.9249` | `1.0000` | 保留 |
| `Card` | `0.8557` | `0.9992` | 保留 |
| `Row` | `0.8408` | `0.9987` | 保留 |
| `List` | `0.8345` | `0.9985` | 保留 |
| `Button` | `0.8334` | `0.9984` | 保留 |
| `Divider` | `0.7352` | `0.9835` | 保留 |
| `ChoicePicker` | `0.6724` | `0.9466` | 保留 |
| `Icon` | `0.6572` | `0.9310` | 保留 |
| `CheckBox` | `0.6424` | `0.9124` | 保留 |
| `TextField` | `0.5302` | `0.6186` | 保留 |
| **`Image`（被锐化压过阈值）** | **`0.3793`（≥ 0.25）** | **`0.1225`（< 0.25）** | **剔除** |
| `Modal` | `0.1902` | `0.0030` | 剔除 |
| `DateTimeInput` | `0.1364` | `0.0006` | 剔除 |
| `Tabs` | `0.1211` | `0.0004` | 剔除 |
| `Video` | `0.0769` | `0.0000` | 剔除 |
| `AudioPlayer` | `0.0584` | `0.0000` | 剔除 |

*注：在这组 18 组件样本里，12 个保留组件自身得分均高于 `0.25`；双向依赖图闭包主要在更复杂的组件图上兜底。*

裁剪后，`ExpressFormat`（A2UI 更紧凑的组件简写语法，相比按完整 JSON Schema 吐出组件树的 `DirectJson` 更省字数，但两者仍需在提示词里带上完整组件手册）从 **20,698 → 19,511 字符（-5.73%）**——目录越小，固定语法规则段占比越高，剪枝省下来的比例越有限。

**案例 B（OpenUI 49 组件目录：服务器 24 小时 CPU/内存趋势折线图）：** 用户查服务器近 24 小时趋势图（带 `host`、`points[{ts, cpu, mem}]`）。1 个批请求打包 **53 道题**（49 组件 + 4 路由/模板题），耗时 **`653.25 ms`**（`3,717 in / 0 out`）：
- **高分保留：** `LineChart`（`0.9833 → 1.0000`）、`Series`（`0.8930 → 0.9998`）、`CardHeader`（`0.7433 → 0.9860`）、`Card`（`0.6981 → 0.9662`）、`AreaChart`（`0.4552 → 0.3276`）。
- **校准翻转剔除（原始 ≥ 0.25，校准 < 0.25）：** `Stack`（`0.3749 → 0.1145`）、`ExtraCol`（`0.3070 → 0.0371`）、`DatePicker`（`0.3052 → 0.0359`）、`ImageBlock`（`0.2531 → 0.0130`）。
- **无关剔除：** `Tabs`（`0.1307 → 0.0005`）、`Steps`（`0.0264 → 0.0000`）。

在 49 组件规模下，只保留折线图闭包（且自动补回 `LineChart` 依赖的子组件 `Series`）后，提示词从 **38,686 → 24,723 字符（-36%）**——组件越多，剪枝越划算。

> **规模与延迟两条安全降级线：** 源码中 `DecisionCascadeRouter` 对剪枝题设了两道硬边界——
> - **`max_questions` 与 `max_components`（默认上限 128 个组件）：** 目录过大或总题数超限时，路由器自动跳过全部 `prune:*` 剪枝题，退回全量目录（`FULL_CATALOG`），避免单批请求失控。
> - **`latency_budget_ms`（默认紧预算线 `tight_budget_ms = 500 ms`）：** 面向语音或强实时交互，传入的预算低于 `500 ms` 时，路由器自动剥离 `route:tier` 与全部 `prune:*` 剪枝题，只问 `gate:needs_ui` 和 `route:template`，把本轮强制限定在 `TEMPLATE` 或 `TEXT_ONLY`；模板置信度不足时直接退回纯文字，优先守住延迟红线。

---

### 3.2 场景二：标准业务页与高频刷新（纯数据 → 先查缓存 → 未命中才编模板 → 装不下兜底）

**为什么要单独分出这个场景？**
大多数业务页面（订单详情、工单摘要、状态面板）其实都能落进预设模板里，而且经常每隔几秒刷新一次数据。如果还走场景一让主模型读组件手册写 DSL，既浪费几万字 Prompt，又没法在刷新时复用页面结构。因此 A2UI 干脆**跳过前置剪枝**，把主模型改造成“只吐纯业务数据的引擎”，并在它后面按固定顺序串上**“先查缓存 → 未命中才编模板 → 装不下兜底”**。

下面以**查询并追踪延迟订单 `A-1042`** 为例，严格按真实执行顺序走完 5 步（纯数据 → 查缓存 → 编模板 → 刷新复用 → 装不下兜底）：

#### 步骤 1 · 主大模型不读组件手册，只输出纯业务 JSON（`DecisionBlock`）

在后置模板编译模式（`DecisionFormat`）下，主大模型的系统提示词被压缩到恒定 **1,418 字符**——不随组件库规模膨胀（比 18 组件 `ExpressFormat` 的 20,698 字符短 **93.15%**，比 `DirectJson` 的 45,003 字符短 **96.85%**）。主模型输出的结构官方称为 **`DecisionBlock`**，`qwen3.7-plus` 实测耗时 **`4,434.58 ms`**（`prompt_tokens = 491, completion_tokens = 155`），返回如下结果：

```text
Here is the status of order A-1042, which is currently delayed with an estimated arrival on Dec 14.

<a2ui>
{
  "surfaceId": "order",
  "intent": "Show order status and allow tracking",
  "title": "Order A-1042",
  "summary": "Status: Delayed. ETA: Dec 14",
  "payload": {
    "id": "A-1042",
    "status": "Delayed",
    "eta": "Dec 14"
  },
  "actions": {
    "track": "Track package"
  }
}
</a2ui>
```

JSON 里**没有任何组件名或布局属性**。后面 4 步全部围绕这份 JSON 运转，各字段去向如下：
- **`surfaceId`（`"order"`）：** 画布唯一标识。步骤 2 拿它查 `PlanCache`，步骤 3 拿它指定前端 `createSurface` / `updateDataModel` 要更新哪块区域。
- **`intent` + `title`：** 业务意图摘要。喂给步骤 3 第 1 批决策，用来从预置模板里挑出最匹配的一张，并判断组件能力够不够用。
- **`payload`（进入下一步前，框架会把顶层的 `title` 与 `summary` 一并归入数据模型根路径 `/`）+ `actions`：** 分两路复用——① **结构与语义摘要**用来在步骤 2 计算缓存指纹、在步骤 3 第 2 批把字段配对进模板槽位；② **真实字段值**直接放进 `updateDataModel` 帧发给前端渲染，主模型和决策模型都不再重复抄写。

这一步把“产业务数据”和“写 UI 组件”彻底拆开，主模型只管出数据，后面的步骤各司其职。

**关于多块输出与完整字段契约：**
- **一次回复支持多个 `DecisionBlock`：** 既可以在单个 `<a2ui>...</a2ui>` 里放 JSON 数组 `[{...}, {...}]`（`parse_blocks()` 原生解析），也可以在一段回复里穿插多个 `<a2ui>` 块（`parse_response_async()` 按顺序逐块编译）。整个响应包裹在 `transaction()` 事务里，任意一块编译失败，状态与缓存会整体回滚。
- **除上面示例的 6 个字段外，官方 `DecisionBlock` 契约还定义了另外 7 个控制字段**（这正是步骤 2 的 5 元组缓存指纹里 `mutable_paths`、`layout`、`labels` 的来源）：

| 控制字段 | 作用（主模型何时填它） | 与后续步骤的关联 |
| :--- | :--- | :--- |
| **`delete`**（bool） | 设为 `true` 移除画布，只需写 `{"surfaceId":"order","delete":true}`（连 `intent` 都可省） | 步骤 2 直接 0 次决策发 `deleteSurface` |
| **`replace`**（bool） | 设为 `true` 强制重选布局，不复用旧骨架 | 步骤 2 跳过 `PlanCache` 命中 |
| **`mutablePaths`**（路径数组） | 标出允许用户编辑的字段路径（如 `["/shipping/address"]`） | 进入步骤 2 的 5 元组指纹；提示模板编译层出输入框 |
| **`exclude` / `labels` / `layout`** | `exclude` 禁显字段黑名单；`labels` 覆盖字段显示名；`layout` 传简短排版提示 | `labels`、`layout` 直接进入步骤 2 的 5 元组指纹 |
| **`fallbackDsl`**（string，默认 Prompt 不教） | 块内附带兜底 Express 片段（需开发者自行加入 Prompt 才会生成） | 对应步骤 5 折叠状态机里的 `fallback_dsl` 分支 |

#### 步骤 2 · 先过 `delete` 快路径与纯本地语义指纹缓存（`PlanCache`，0 模型调用）

> **先回答一个直觉疑问：主模型都跑完产出 JSON 了，再查缓存对吗？到底省了什么？**
> - **缓存的不是“业务结果”，而是“这套数据结构对应的页面骨架（模板 + 槽位映射）”。** 每轮订单状态或监控数值都是新数据，必须先拿到新 JSON 才能比对字段结构有没有变，所以缓存天然放在拿到 `DecisionBlock` 之后、调决策模型之前。
> - **它省的是后半段 UI 编译与整树重建。** 命中缓存后，跳过 2 批决策模型调用（约 `800–1,600 ms`）以及 `createSurface` / `updateComponents` 重建，只下发 1 条轻量 `updateDataModel`，把新数值灌进页面里已有的 `@path` 槽位。
> - **两种触发来源的区别：** 如果是用户对话触发主模型生成新 JSON，前半段主模型耗时仍在，缓存省去的是后半段编译耗时和页面整树闪烁；如果是同画布的高频轮询或数据推送，宿主业务代码直接组装同结构的新 `DecisionBlock` 喂给 `synthesizer.synthesize()`，**完全不调主模型**，此时才实现真正的 `0 ms` 决策 + 单帧增量更新。

拿到 `DecisionBlock` 后，**并不会立刻去调决策模型**：
- **若设置了 `delete: true`：** 直接跳过缓存与决策模型（**0 次决策调用**），立即下发 `deleteSurface` 移除对应画布。
- **否则先查 `PlanCache`：** 且按官方规则，缓存**仅复用上一轮“高置信度模板命中”的布局计划**（如果上一轮是低置信度降级渲染，标记 `degraded = True`，不会写入缓存）。
  - **为什么不能只按 JSON 字段名集合做缓存？** 因为可能出现“字段名没变，但值的性质变了”——比如 `/order/status` 从简短状态词 `"Delayed"` 突然变成多词描述 `"Out for delivery"`，强行复用旧布局就会把长句塞进紧凑的状态徽章位置，撑坏排版。
  - **核心原理：** 缓存**通过纯本地确定性规则（不调用任何模型，耗时可忽略）**自动识别 38 种语义类型（`SemanticType`，区分编号 `identifier`、短状态词 `status`、普通文本 `string` 等），把字段指针、动作、可变路径打包成 **5 元组结构指纹**（`shape_signature()`）：

```python
# 以嵌套订单载荷 {"order": {"id": "A-1042", "status": "Delayed", "eta": "Dec 14"}} 为例
# (字段指针列表, 按钮动作列表, 可变路径, 布局提示, 自定义标签)
# 每条字段指针格式: (JSON路径, JSON基础类型, 本地识别语义类型, 显示标签, 数组元素键, 示例指针)
(
  (('/order',        'object', 'object',     'Order',  (), ()),
   ('/order/eta',    'string', 'string',     'Eta',    (), ()),
   ('/order/id',     'string', 'identifier', 'ID',     (), ()),
   ('/order/status', 'string', 'status',     'Status', (), ())),
  (('track', 'Track package', ()),),  # actions
  (),  # mutable_paths（未设置）
  (),  # layout（未设置）
  ()   # labels（未设置）
)
```

第一次请求该画布时缓存为空（未命中），顺流进入步骤 3。

#### 步骤 3 · 缓存未命中：两批决策编译进预设模板（`DecisionFormat`）

- **预置模板是什么、从哪来？** 模板是**开发者或 SDK 预置包提前写好并注册进系统的“半成品组件树蓝图”**，不是大模型现场临时发明的（例如 A2UI 为基础组件库自带 `BASIC_CATALOG_PRESET` 共 14 张通用模板：`detail`、`dashboard`、`form`、`checkout`、`timeline` 等；业务方也可以按自有组件库手写注册）。它只定好整体布局骨架，故意留出两类空位：**可选区块开关**（显隐由决策模型定）和 **`@path` 数据槽位占位符**（具体绑哪个字段由决策模型定）。
- **为什么需要“编译（Synthesize）”，编译到底在做什么？** 主模型只给了纯业务 JSON，前端渲染器拿到后并不知道用什么组件、摆在哪里。所谓**编译**，就是把“纯业务 JSON”加工成“前端可直接渲染的标准组件树 + 数据帧”的过程——由决策模型分两批完成三件事：**① 选蓝图**（从已注册模板里挑出 `detail` 并校验能力够不够）；**② 定开关并填路径**（关掉不需要的可选区块，把 `/title`、`/status` 等路径填入模板留好的 `@path` 槽位）；**③ 拆帧输出并写缓存**（输出 `createSurface` + `updateComponents` + `updateDataModel` 三条标准帧，同时把这套“模板 + 槽位映射方案”写进步骤 2 的 `PlanCache`）。

下面先看一眼本次选中的预置 `detail` 模板结构（方便看懂第 2 批的 20 道开关/绑定题）：

```text
detail 模板（共 5 个区块，其中 3 个可选区块由 gate:0..2 独立控制显隐）
├── headline（固定必选）: kicker（顶标）/ title（主标题）/ subtitle（副标题）/ badge（徽章）
├── picture （gate:0）   : 可选配图（url / description / caption）
├── facts   （固定必选）: 关键属性键值对表（values:0..4 勾选展示哪些字段）
├── prose   （gate:1）   : 可选长文描述（body / heading / caption）
└── actions （gate:2）   : 可选操作按钮（actions:0 控制显示哪个动作）
```

然后决策模型分两批完成编译：

- **第 1 批决策（选模板 + 测能力是否够用，9 题，`624.33 ms`，`972 in / 0 out`）：**
  `gate:needs_ui = yes (0.999986)`、`route:tier = template (0.994125)`、`route:template = detail (raw 0.2925 → cal 0.5675，次选 timeline 0.3569)`、`fit:preset_sufficient = yes (0.925849)`（其余 5 题探测是否缺失音频/视频/滑块/弹窗/日期选择器能力）。
- **第 2 批决策（按区块开关并绑定字段路径，20 题，`1,043.04 ms`，`2,204 in / 0 out`）：**

```text
// 第 2 批决策真实 wire_request.input（由 format_state 生成，接步骤 1 扁平载荷）
Intent: "Show order status and allow tracking"
Title: "Order A-1042"
Summary: "Status: Delayed. ETA: Dec 14"
Actions: "track" ("Track package")
Payload pointers:
- "/id" (string/identifier, label="ID")
- "/status" (string/status, label="Status")
- "/eta" (string/string, label="Eta")
- "/title" (string/title, label="Title")
- "/summary" (string/long_text, label="Summary")
Values: {"id": "A-1042", "status": "Delayed", "eta": "Dec 14", "title": "Order A-1042", "summary": "Status: Delayed. ETA: Dec 14"}
```

部分关键判定结果（`slot` 题号中间数字是编译管线的区块索引）：
- `gate:0`（`picture`）→ `no (0.99996)`；`gate:1`（`prose`）→ **`no (0.9897)`**；`gate:2`（`actions`）→ **`yes (0.99996)`**
- `slot:2:title` → **`/title`（1.0000）**；`slot:2:badge` → **`/status`（0.9988）**
- `slot:2:kicker` → **`/status`（0.7173**，次选 `none 0.2697`）；`slot:2:subtitle` → **`/status`（0.4780**，次选 `none 0.4078`）
- `slot:5:body` → **`/summary`（0.9996）**；`slot:6:actions:0` → **`yes`（0.9999）**

**最终编译出的 3 条 A2UI v1.0 协议帧（节选 `updateComponents` 前 5/19 个组件）**——注意骨架里不写死值，只存 **`@path`**（指向下方数据模型的路径指针），编译完成后同时**回写步骤 2 的 `PlanCache`**：

```json
[
  { "version": "1.0", "createSurface": { "surfaceId": "order", "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json" } },
  {
    "version": "1.0",
    "updateComponents": {
      "surfaceId": "order",
      "components": [
        { "id": "root", "component": "Card", "child": "main_col" },
        { "id": "main_col", "component": "Column", "children": ["headline", "facts", "actions"] },
        { "id": "headline__text_1", "component": "Text", "text": { "@path": "/status" }, "variant": "caption" },
        { "id": "headline__text_2", "component": "Text", "text": { "@path": "/title" } },
        { "id": "headline__text_3", "component": "Text", "text": { "@path": "/status" }, "variant": "caption" }
      ]
    }
  },
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "order",
      "path": "/",
      "value": { "id": "A-1042", "status": "Delayed", "eta": "Dec 14", "title": "Order A-1042", "summary": "Status: Delayed. ETA: Dec 14" }
    }
  }
]
```

> **两处实测边界细节：**
> 1. **`prose` 为何没出现在 `main_col.children` 中？** 同批并行请求里 `slot:5:body` 虽然把 `/summary` 绑给了 `prose`（`0.9996`），但门控题 `gate:1` 判定 `"Status: Delayed. ETA: Dec 14"` 不是长文描述（`no 0.9897`），因此整个 `prose` 区块被裁掉——这和下文场景三里的 4K 电影弃权案是同一套“门控优先于并行槽位题”的机制。
> 2. **槽位重复绑定：** 上面组件树里，`headline__text_1`（`kicker`）和 `headline__text_3`（`subtitle`）同时绑定了 `{ "@path": "/status" }`，页面会把 `"Delayed"` 渲染两遍。原因是 `subtitle` 对 `/status`（`0.4780`）和 `none`（`0.4078`）的把握差距很小，而决策器没有自动剔除相邻槽位已占用的字段。**槽位去重和最小概率间隔过滤**是真实接入时必须补齐的工程细节。

#### 步骤 4 · 后续数据刷新时，回到步骤 2 看缓存命中与语义漂移

订单卡片的嵌套载荷 `{"order": {"id": "A-1042", "status": "Delayed", "eta": "Dec 14"}}` 被步骤 3 写入缓存后，我们连续模拟两次刷新：

| 对比维度 | 第一次刷新（同构更新，命中缓存） | 第二次刷新（语义漂移，失效重算） |
| :--- | :--- | :--- |
| **变更后的 `payload`** | `status: "Delayed" → "Delivered"`, `eta: "Dec 14" → "Dec 15"` | `status: "Delayed" → "Out for delivery"`, `eta: "Dec 14" → "Dec 14 2pm"` |
| **`/order/status` 语义类型** | **`status` → `status`**（仍是短状态词） | **`status` → `string`**（多词短语触发降级） |
| **5 元组指纹比对** | `sig_equal = True` | `sig_equal = False` |
| **决策调用与耗时** | **0 次 · 0 ms** | 2 次 · **`421.33 ms` (9 题) + `413.58 ms` (19 题)** |
| **下发协议帧** | **仅 1 条** `updateDataModel` | **4 条重建**：`deleteSurface → createSurface → updateComponents → updateDataModel` |

第一次刷新实际下发的全部协议消息只有这一条：

```json
[
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "order",
      "path": "/",
      "value": {
        "order": { "id": "A-1042", "status": "Delivered", "eta": "Dec 15" },
        "title": "Order A-1042"
      }
    }
  }
]
```

正因为步骤 2 的语义类型推断是纯本地零延迟规则，刷新命中才能真正做到 **`0 ms`**；同时在“复用速度”和“排版不出错”之间划出了自动失效线。

#### 步骤 5 · 兜底出口：万一预置模板装不下怎么办？

假设用户要求“做一个同时支持播客音频、课程视频和倍速滑块的媒体播放器页面”，主模型照常吐出纯业务 JSON：

```json
{
  "surfaceId": "media_studio",
  "intent": "Build an interactive audio podcast player and video lesson player with playback slider",
  "title": "Media Studio",
  "payload": {
    "audioUrl": "https://example.com/episode1.mp3",
    "videoUrl": "https://example.com/lesson1.mp4",
    "durationSec": 340,
    "playbackSpeed": 1.25
  }
}
```

步骤 3 的第 1 批决策（9 题，**`379.52 ms`**）直接给模板路线判了“不可用”：
- `gate:needs_ui`: **`yes`（`0.999998`）**；`route:tier`: **`full_catalog`（raw `0.4086` → cal `0.6456`）**；`route:template`: **`none`（`0.999998`）**
- `fit:preset_sufficient`: **`no`（`yes` 仅 `0.000428`）**
- 缺失能力探测：准确标出 **`AudioPlayer`（`0.999784`）、`Slider`（`0.999939`）、`Video`（`0.999977`）** 全部需要，同时排除 `DateTimeInput`（`0.000002`）与 `Modal`（`0.000139`）。

**决策模型只擅长“选已知”，不擅长“造新布局”。** 配置了全量兜底函数 `fallback_fn` 后，系统自动切回全量 18 组件自由编译（`fallback_full_catalog`）；由于本样本里 `route:template` 以 `99.9998%` 选了 `none` 且 `fit:preset_sufficient` 低至 `0.000428`，在**未配置 `fallback_fn`（且无 `fallbackDsl`、直绑也未能产出界面）**时，既没有可降级的近似模板也没有兜底出口，运行时直接抛出 `A2uiCompilationError`: `"No preset template, direct catalog binding, or fallback produced a surface for 'media_studio'."`。

上面 5 步已经覆盖了场景二最常见的主流程（纯数据 → 查缓存 → 编模板 → 刷新复用 → 装不下兜底）。如果需要对照 A2UI 源码核查**删除画布（`delete`）、未注册模板时的基础组件直绑（`direct_binding`）、低置信降级渲染（`degraded`）以及内联 `fallbackDsl`** 等全部边缘分支，可按需展开下方的官方完整裁决状态机：

<details>
<summary>展开查看：A2UI 官方 DecisionFormat 完整裁决状态机（全分支参考）</summary>

```mermaid
flowchart TD
    block["主模型输出 DecisionBlock"] --> del{"是否设置 delete?"}
    del -- "是" --> D["deleteSurface（0 次决策）"]
    del -- "否" --> cache{"同构指纹且上轮为高置信模板?"}
    cache -- "是" --> C["cached: 仅 updateDataModel（0 次决策）"]
    cache -- "否" --> reg{"是否注册了预设或模板?"}
    reg -- "是" --> c1["第 1 批决策: 选模板并测能力"]
    c1 -- "命中模板" --> c2["第 2 批决策: 区块开关与槽位绑定"]
    c2 --> T["template（高置信度可回写缓存）"]
    c1 -- "需模板未覆盖组件" --> bind["直绑基础组件目录（单批决策）"]
    c1 -- "置信度不足" --> fb{"是否配置了兜底?"}
    fb -- "否" --> deg["第 2 批降级渲染最接近模板（degraded=True，不缓存）"]
    fb -- "是" --> fall
    reg -- "否" --> bind
    bind -- "成功" --> DB["direct_binding"]
    bind -- "失败" --> fall{"进入兜底链路"}
    fall -- "含 fallbackDsl" --> X["fallback_dsl: 编译内联 Express 片段"]
    fall -- "已配 fallback_fn" --> F["fallback_full_catalog / fallback_pruned_catalog"]
    fall -- "均未配置或无结果" --> E["抛出 A2uiCompilationError"]
```

</details>

---

### 3.3 场景三：后端接口已有结构化 JSON（彻底跳过主大模型，0-LLM 直出）

**为什么要单独分出这个场景？**
很多高频界面（查订单状态、看工单详情、展示确认卡）后端接口已经返回了规整 JSON，根本不需要聊天大模型去理解或总结，硬过一遍主模型平白多耗 4 秒多。**与场景二的真正分界线不在“数据是不是来自后端 API”（两者都可以调后端接口），而在“拿回 JSON 后要不要主大模型再加工一层”**：如果还需要主模型写自然语言解释、汇总多接口数据、归纳 `intent`/`summary` 和按钮动作，走场景二；如果单接口返回的 JSON 本身已经规整、无需主模型总结话术，就由开发者在工具回调或交互入口显式走场景三，直接跳过 4 秒多主大模型。

实际上，`GatedTemplateEvaluator` 和 `ToolPointerBinder` 是两套**通用的 0-LLM 结构化绑定原语**——既适合后端工具 JSON 快车道，也适合在用户输入过程中实时拼装表单卡片（例如 A2UI 官方 `Typeahead` 示例，在触发兜底前全程不调主大模型），同时也会被场景二的 `DecisionFormat` 在内部 3 处直接复用：① 调决策模型前先走 `_redact_payload` 脱敏；② 步骤 3 第 2 批复用 `GatedTemplateSpec` 与 `gated/pruner` 门控裁剪（即裁掉 `prose` 区块的那套逻辑）；③ 折叠状态机的 `direct_binding` 分支直接调用 `ToolPointerBinder.bind_tool_output()` 做无模板直绑。

直接走这条通道时，需要先把三个风险挡在前面：① 返回体夹带密钥字段；② 条件显隐靠业务代码硬写 `if/else` 越来越乱；③ 组件库展示不了这份数据时硬拼出错误界面。

#### 步骤 1 · 入口精准脱敏（`redact_payload`）

把工具 JSON 交给决策模型前，先按规则精准剥离凭证键，同时避免误杀良性分页或展示字段：

```json
// 输入：5 个顶层键
["order", "api_key", "session_id", "page_token", "customer_email"]

// 脱敏输出：精准剔除 api_key / session_id，保留 page_token 与业务展示字段
{
  "order": { "id": "A-1042", "status": "Delayed", "note": "Weather hold" },
  "page_token": "next-page-2",
  "customer_email": "alice@example.com"
}
```

#### 步骤 2 · 两条亚秒出卡通道：有模板做门控裁剪 / 无模板直接绑定组件（含安全弃权）

**通道 A · 有预设模板：声明式条件裁剪（`GatedTemplateEvaluator`，`374.38 ms`，2 题）**

组件直接在 `@metadata.extensions` 中声明显隐条件与互斥组，不用在业务代码里硬编码 `if/else` 拼界面：

```json
// 模板组件扩展元数据（同一互斥组 status_badge 包含 badge_ok 与 badge_warn）
[
  {
    "id": "late_banner",
    "component": "Text",
    "text": "Running late due to weather.",
    "@metadata": {
      "extensions": {
        "a2ui_gate": { "condition": "Show when the order is delayed or running late.", "threshold": 0.5 }
      }
    }
  },
  {
    "id": "badge_ok",
    "component": "Text",
    "text": "On Time",
    "@metadata": {
      "extensions": {
        "a2ui_variant": { "group": "status_badge", "name": "on_time", "prompt": "Which status badge fits the order?", "description": "Order is on schedule.", "allowNone": false }
      }
    }
  },
  {
    "id": "badge_warn",
    "component": "Text",
    "text": "Delayed",
    "@metadata": {
      "extensions": {
        "a2ui_variant": { "group": "status_badge", "name": "delayed", "prompt": "Which status badge fits the order?", "description": "Order is delayed.", "allowNone": false }
      }
    }
  }
]
```

单批 2 题实测：`gate:late_banner`（`raw 0.8084 → cal 0.9969`）保留；`variant:status_badge` 中 `delayed`（`raw 0.9992 → cal 1.0000`）胜出。经可达性裁剪后保留 `['root', 'col', 'title', 'late_banner', 'badge_warn']`，互斥项 `badge_ok` 自动移出。

**通道 B · 无预设模板：直接挑组件并绑定字段（`ToolPointerBinder`）**

`ToolPointerBinder` 一次通过 `select:target` **只选 1 个目标组件**（且源码刻意排除带 `Child` / `ChildList` 子槽的容器组件，不现场拼嵌套树）。但在真实业务里，候选目标通常不是单个文本框，而是封装好的业务卡片或宏组件：
- **前端预封装业务复合组件（Client-Side Template）：** 例如 `<OrderCard orderId status eta />`（订单状态卡）、`<ServerMetricsCard host cpu mem />`（主机监控卡）、`<FlightCard flightNo gate status />`（航班动态卡）——对外只暴露扁平 props，决策模型选出目标并绑定 `/orderId`、`/status`、`/eta` 后，前端直接渲染出整张完整业务卡片。
- **服务端 `@macro` 复合组件：** 例如官方 `Typeahead` 里的 `MeetingCard(who, day, time, length, agenda)`——决策模型层面仍是单选 1 个目标，填完 5 个参数后由服务端 `MacroExpander` 自动展开成完整 `Card(Column([Row(...), ...]))`。
- **基础目录里的单个无子槽原子组件（如 `Text`、`Image`、`AudioPlayer`）：** 仅用于单值展示。

为了用最小候选集看清“命中绑定 vs 不匹配弃权”的底层打分，下面以只开放单组件 `Text` 的实测做正反对照（真实业务中把候选换成上面的 `OrderCard` / `MeetingCard` 等业务卡片，选目标、填 props 与弃权机制完全相同）：

| 对比项 | 成功绑定：查订单状态（`get_order`，`368.57 ms` / 3 题） | 安全弃权：播 4K 电影（`get_movie`，`454.08 ms` / 4 题） |
| :--- | :--- | :--- |
| **意图与工具数据** | `"Show the current order status text"`<br/>`{"status": "Delayed due to weather", "orderId": "A-1042"}` | `"Play a 4K surround-sound movie with interactive video timeline"`<br/>`{"videoStreamUrl": ".../movie.m3u8", "durationMinutes": 142, "resolution": "4K"}` |
| **识别出的语义指针** | `/status (string)`、`/orderId (identifier)` | `/videoStreamUrl (video_url)`、`/durationMinutes (duration)`、`/resolution (quantity)` |
| **`select:target` 得分** | `Text`: raw `0.9285` → cal **`0.999965`** | **`none`**: raw `0.9695` → cal **`0.999999`** |
| **同批槽位题得分** | `bind:Text:text → /status (1.0000)`<br/>`bind:Text:variant → body (0.9986)` | `bind:Text:text → /resolution (0.9853)`<br/>`bind:Text:weight → none (1.0000)` |
| **最终产物** | `{"id":"root","component":"Text","text":{"@path":"/status"},"variant":"body"}` | **`abstained = True`**, `reason = "target selection chose none"` |

4K 电影案例里有一个关键细节：**同批并行询问里，`bind:Text:text` 明明以 `98.53%` 给 `Text` 挑了 `/resolution`，但运行时先采信 `select:target = none`（`99.9999%`），直接丢弃整批无效绑定并安全弃权**，绝不会拿纯文本标签硬充视频播放器。

> **交互延伸：模板锁定与服务端 `@macro` 防漂移（官方 Typeahead 范式）。** 在用户输入过程中实时组装卡片时，官方 `Typeahead` 将前置路由器与上述两个 0-LLM 原语串成“先锁模板、后并行填槽”：输入 `"Schedule a meeting"` 时先跑 21 题路由器锁定 `meeting` 模板；后续按键输入（`"…with Priya Tuesday at 3pm for 30 min on video"`）**跳过路由器（`router_skipped = True`），单批题量从 21 题直降到 6 题**，并行执行 `ToolPointerBinder` 填槽与 `GatedTemplateEvaluator` 开关视频行（`gate:video_row`），触发兜底前主大模型调用次数始终为 0。同时，卡片骨架定义为服务端 `@macro`（`MeetingCard`），决策模型只填 `who` / `day` / `time` / `length` / `agenda` 5 个参数，结构不会偏离设计稿。

---

### 3.4 场景四：已上线的存量纯文本机器人（不改原 Prompt，回复后旁路挂卡）

**为什么要单独分出这个场景？**
很多存量客服或运维机器人已经在线上稳定运行，团队不愿冒险重写原有系统提示词（无法改造成场景二那种 `<a2ui>` 输出），但又希望回复里提到具体订单或工单时能自动配一张卡片。难点在于不能误把泛泛的排查建议，或者缺了核心订单号的残缺回复，硬抽成一张残缺甚至编造字段的卡片。

#### 步骤 1 · 原对话流程完全不变

老机器人继续按原有 Prompt 输出纯文本回复，**零侵入、不增加首字等待**。

#### 步骤 2 · 回复发出后，旁路执行 2 题双关门控（`ProseSurfaceUpgrader`）

同时问“文字里有没有具体的结构化业务记录”与“匹配哪张卡片模板”。两关都过，再进入字段抽取并逐字核对词边界、否定词与日期/数字是否在原文真实出现。官方指南给出的完整判定链路与三条弃权出口如下：

```mermaid
flowchart LR
  reply(["原机器人纯文本回复"]) --> batch
  subgraph batch["单批 2 题决策"]
    g["gate:has_structured_content >= 0.50"] --> s["select:template >= 0.65"]
  end
  s --> ex["FieldExtractor 抽取 TypedFieldSpec 并校验 source_span"]
  ex -->|"全部必填字段可溯源"| card["下发伴生卡片 createSurface + updateDataModel"]
  g -->|"低于门控阈值"| none["abstained=True（仅留纯文本）"]
  s -->|"选 none 或低置信"| none
  ex -->|"缺失 / 截断 / 需复核 / 无原文锚点"| none
```

三条真实客服纯文本回复对照如下：

| 原始纯文本回复 | `gate:has_structured_content`（原始 → 校准） | `select:template`（校准） | 耗时 | 结果 |
| :--- | :---: | :---: | :---: | :--- |
| `"Your order A-1042 shipped on Dec 9 and should arrive on Dec 14."` | `0.7599 → 0.9901` | `order_details (1.0000)` | `361.74 ms` | 通过，进入挂卡 |
| `"To debug high CPU on Linux, start by checking top or htop."` | `0.0100 → 0.0000` | `none (1.0000)` | `416.21 ms` | 跳过 |
| **`"Your package shipped and should arrive on Dec 14."`（缺订单号）** | **`0.4588 → 0.3407`（< 0.500）** | `order_details (0.9964)` | `425.06 ms` | **前门拦截弃权** |

第三行再次说明了双关门控的作用：即便模板选择给 `order_details` 打了 `99.64%`，只要前门判断“信息不够具体完整”（`0.3407 < 0.500`），管线就在抽取字段前直接拦截弃权。

**强原文溯源守卫（`TypedFieldSpec` + `source_span` + `ExtractionThresholds`）：** 过关进入第二阶段后，每个必填字段（`ExtractedField`）必须附上原文子串锚点 `source_span`，并同时满足默认守卫阈值——`min_field_confidence = 0.7`、`max_p_null = 0.5`、`reject_truncated = True`、`reject_needs_review = True`、`require_grounded_span = True`。官方 `Card Dealer` 快速入门示例给出了直观对比：`"Order ORD-5521 for $64.00 shipped via Parcel Pro and should arrive Friday."` 可逐项溯源并出卡；而 `"Order ORD-5521 is on its way."` 因为没写状态词，直接在抽取层以 `missing field '/status'` 弃权，绝不脑补。*（差异说明：我们的 `gemini-decision-1` 实测更早在前门就把缺订单号的残缺回复拦了下来，连抽取调用都省掉了。）*

*注：因本次测试所用 Gemini key 未开通文本生成接口，旁路挂卡的第二阶段（字段抽取与原文事实核对）使用了本地 Mock 桩，上表仅统计第一阶段（门控与选模板）的真实在线耗时。*

---

### 3.5 补充时机：页面展示后的表单语义校验与通用 `ask()` 原语

除了上述 4 个“生成页面”的场景，A2UI 官方指南还补齐了另外两个独立调用时机：

- **页面展示后的表单语义谓词校验（`NamedPredicateSpec` + `callAgentFunction` + `SessionRateLimiter`）：** 面向需要“语义判断”而非简单正则的表单规则（例如“这段会议议程是否围绕产品发布主题？”）。前端只通过 `callAgentFunction` 把用户输入值 `value` 发给服务端，真正的判定提示词（`question_prompt`）始终留在服务端，浏览器既看不到也篡改不了规则；服务端先检查 **`max_input_length`** 长度守卫（官方组件说明为 2,000 字符，`Typeahead` 示例收紧到 500 字符），再用 `SessionRateLimiter` 按**经过校验的 `session_id`**（绝不信任客户端传来的 `surfaceId`）做限流（默认每 60 秒 10 次），最终只返回 `true`（`P(yes) ≥ 0.5`）、`false`、`RATE_LIMITED` 或脱敏后的 `EXECUTION_ERROR`。`TextField` 与提交 `Button` 共用同一条 `@checks` 时，校验失败会自动显示提示文案并禁用提交按钮。

```mermaid
sequenceDiagram
  participant R as 前端渲染器
  participant A as Agent 服务端
  participant D as 决策模型
  R->>A: callAgentFunction (agenda_on_topic, args: value)
  A->>A: 校验 max_input_length 与 SessionRateLimiter(session_id)
  alt 未超限流配额
    A->>D: DecisionBatch (state=value, 单题 yes/no)
    D-->>A: 返回 P(yes)
    A-->>R: agentFunctionResponse (value = P(yes) >= 0.5)
  else 超出配额
    A-->>R: agentFunctionResponse (error = RATE_LIMITED)
  end
```

- **通用 `ask()` 原语：** 当业务不需要套任何 A2UI 页面策略、只想在任意业务代码里做一次轻量分类/是非/打分判断时，直接调用 `ask()`（内置 `yes_no`、`choice`、`score`）即可发起单批请求。

---

### 3.6 全场景实测数据总表（含官方模型基准）

| 归属场景 | 模型与题目规模 | 主大模型 | 决策调用与实测耗时 | 关键观测结果 |
| :--- | :--- | :---: | :---: | :--- |
| **官方基准 · Jev** | `jev-1.14.0`（中位数 6 题） | — | 中位 **117 ms** / p95 211 ms | 官方**单批**耗时（非整页端到端），64k 上下文 |
| **官方基准 · Gemini 2** | `gemini-decision-2`（中位数 6 题） | — | 中位 **289 ms** / p95 461 ms | 官方**单批**耗时（非整页端到端），多模态 262k |
| **场景一 · 航班纯文字问答拦截** | `gemini-decision-1`（21 题 / 1,565 in） | 下游 0 组件 | 1 次 · **445.61 ms** | `needs_ui` 原始 `0.1247` / 校准 `0.000411` |
| **场景一 · 订单详情命中模板** | `gemini-decision-1`（21 题 / 1,574 in） | 无需排布局 | 1 次 · **664.38 ms** | 校准 `76.39%` 命中 `detail` 模板 |
| **场景一 · 聚餐 AA 算账剪枝** | `gemini-decision-1`（21 题 / 1,574 in） | 下游读 12 组件 | 1 次 · **380.58 ms** | 18→12，Express 提示词 `20,698→19,511`（**-5.73%**） |
| **场景一 · 题目上限 5 题兜底** | `gemini-decision-1`（3 题，上限 5 题） | 下游读 18 组件 | 1 次 · **408.61 ms** | 跳过剪枝，校准 `99.88%` 选 `full_catalog` |
| **场景一 · OpenUI 49 组件压力批测** | `gemini-decision-1`（**53 题 1 批** / 3,717 in） | — | 1 次 · **653.25 ms** | `total_output_tokens = 0`，单批吞吐全部 49 个组件 |
| **场景二 · 订单追踪首轮编译** | `qwen3.7-plus` + `gemini-decision-1` | **4,434.58 ms** | 2 次 · **624.33 + 1,043.04 ms** | 第 1 批 9 题 / 第 2 批 20 题；Prompt 恒 1,418 字 |
| **场景二 · 订单同构刷新（缓存命中）** | `PlanCache` 命中 | — | **0 次 · 0 ms** | 仅下发 1 条 `updateDataModel` 增量帧 |
| **场景二 · 订单语义漂移（缓存失效）** | `gemini-decision-1`（9+19 题） | — | 2 次 · **421.33 + 413.58 ms** | `/order/status` 漂移为 `string`，缓存作废重算 |
| **场景二 · 删除画布** | 确定性快路径 | — | **0 次 · 0 ms** | 直接返回 `deleteSurface` |
| **场景二 · 音视频模板不够用兜底** | `gemini-decision-1`（9 题） | 按需兜底 | 1 次 · **379.52 ms** | 检出缺 `AudioPlayer`/`Slider`/`Video`，回退全量自由编译 |
| **场景三 · 延迟订单门控模板** | `gemini-decision-1`（2 题） | **0 次** | 1 次 · **374.38 ms** | 5 键脱敏删 2 留 3，保留延迟横幅裁掉准点徽章 |
| **场景三 · 无模板直绑（订单 / 4K 电影）** | `gemini-decision-1`（3 题 / 4 题） | **0 次** | 1 次 · **368.57 / 454.08 ms** | 订单直绑 `Text`（`99.9965%`）；4K 电影 `99.9999%` 弃权 |
| **场景四 · 三组客服回复旁路挂卡** | `gemini-decision-1`（2 题） | 原纯文本不变 | 1 次 · **361.74–425.06 ms** | 订单触发挂卡；问答与缺单号样本均安全弃权 |
| **官方 Composed 组合 · 模板分支首轮** | 外 21 题 + `qwen` + 内 9+20 题 | **4,119.59 ms** | **664.38 + 391.39 + 394.08 ms** | 端到端合计 **5,569.44 ms**（见第 4.2 节） |

---

## 4. 架构演进与工程实测的三个硬核真相

### 4.1 改造前后全景对比

把上述 4 个场景压缩成一张前后架构对比图，核心变化只有一件事：**移除每次必塞的 ~34k 字全量组件手册，把“控制平面”按业务场景拆出去，只留下“内容平面”。**

![生成式 UI 范式演进：从单次黑盒到按场景独立选型](https://cdn.jsdelivr.net/gh/HoikanChan/pics@main/img/a2ui-architecture-delta.png)

**读图指南：** 左列 `Before` 是旧版单次全量黑盒（请求每次必经 ~34k 字手册再交给耦合了 5 个决定的主模型）；中间 `Changes` 逐条列出 5 个组件与 6 条连线变更；右列 `After` 拆成三条独立路径——**左支**是场景一（前置剪枝后自由生成直达渲染器），**中支**是场景二（跳过剪枝直进纯数据主模型，再经后置编译与缓存输出），**右支**是场景三（彻底绕过主模型的 0-LLM 工具直出快车道）。

---

### 4.2 真相一：官方 `Composed` 三向分流在单场景下为何不划算？（真实抓包纠偏）

官方指南推荐的 `Composed` 组合（`DecisionCascadeRouter + DecisionFormat`），设计意图是用前置路由器接管**异构混合流量**，并拆成三个互斥出口：纯文字直接走 `TEXT_ONLY`（不调 UI Prompt），模板装不下的走剪枝自由生成（**根本不进 `DecisionFormat`**），**只有命中 `TEMPLATE` 的流量**才改用 1,418 字规则并进入场景二。

但只看官方概念图时，很容易误以为 `TEMPLATE` 分支里“内层第 1 批决策拿到了完整 `payload` 指针，所以需要再调一次模型”。**核对真实抓包 `wire_request.input` 后，事实并非如此——下面把 `TEMPLATE` 分支首轮的 3 次决策输入原文并排摆出来：**

```text
[1] 外层前置分流（21 题，664.38 ms）—— 含 18 道组件剪枝题
User request: Show the status of my order A-1042 and let me track it.
Catalogs: https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json (18 components)
Registered templates: 14
Sandbox app allowed: False

[2] 内层第 1 批决策（9 题，391.39 ms）—— 关掉 18 道剪枝题，改问模板够不够用 + 5 道缺失能力检查
User request: Show order status and allow tracking (Order A-1042)
Catalogs: https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json (18 components)
Registered templates: 14
Sandbox app allowed: False

[3] 内层第 2 批决策（20 题，394.08 ms）—— 真正注入 Payload 指针、SemanticType 与动作
Intent: "Show order status and allow tracking"
Title: "Order A-1042"
Summary: "Status: Delayed. ETA: Dec 14"
Actions: "track" ("Track package")
Payload pointers:
- "/id" (string/identifier, label="ID")
- "/status" (string/status, label="Status")
- "/eta" (string/string, label="Eta")
- "/title" (string/title, label="Title")
- "/summary" (string/long_text, label="Summary")
Values: {"id": "A-1042", "status": "Delayed", "eta": "Dec 14", "title": "Order A-1042", "summary": "Status: Delayed. ETA: Dec 14"}
```

这个抓包对照澄清了两处关键实现真相：
1. **内层第 1 批决策并没有吃完整 `payload` 指针。** 它收到的是主大模型规整出的 `intent (title)`；与外层最大的差异在于**关掉了 18 道组件剪枝题，改问 `fit:preset_sufficient` 与 5 道 `need:*` 缺失能力检查题**。
2. **真正消费 `payload` 指针与 38 种 `SemanticType` 的位置，是 `PlanCache` 和内层第 2 批决策（槽位绑定）。** 外层分流在当前 A2UI 源码里也不会把结果透传给内层——这也是串联首轮出现两次相似路由开销（`664.38 ms + 391.39 ms`）的直接原因。

---

### 4.3 真相二：“接入决策模型”不等于自动变快，真正释放 3 秒预算的只有三处

![A2UI 实测耗时分口径对照（毫秒：仅左侧“端到端出图”可直对 3s 基线）](https://cdn.jsdelivr.net/gh/HoikanChan/pics@main/img/a2ui-latency-budget.png)

严格区分上方柱状图的三组口径，只看左侧**“端到端出图耗时”**对抗 **3 秒流式首渲染基线（TTFR，Time to First Render）**：
- **同轮主模型耗时 `4,120 ms`（仅带 1,418 字纯数据提示词）vs 场景一+二串联首轮 `5,569.44 ms`**（外层前置分流 `664.38 ms` + `qwen3.7-plus` `4,119.59 ms` + 内层第 1 批决策 `391.39 ms` + 内层第 2 批决策 `394.08 ms`）。串联反而**多出约 1.45 秒**等待，且外层 `664 ms` 挡在主模型吐出第一个字之前，流式输出也无法掩盖。*（注：图中 `4,120 ms` 不是带 ~3.4 万字全量手册的旧版生成耗时，而是本轮仅传 1,418 字纯数据规则时的主模型耗时。）*
- 真正能立竿见影释放 3 秒预算的红利集中在三处：
  1. **场景一 · 纯文字前门短路（`445.61 ms`）：** 拦下纯问答请求，直接免去约 3.4 万字组件契约和后续校验修复。
  2. **场景二 · 同构刷新命中缓存（`0 ms`）：** 跳过全部决策调用与组件树重编，仅发 1 条 `updateDataModel`。
  3. **场景三 · 0-LLM 工具直出（`368.57–374.38 ms`）：** 彻底绕过 4 秒以上的主大模型，把高频标准卡片压进亚秒级。

---

### 4.4 真相三：温度校准会改写剪枝结果，通用思考模型无法平替专用决策模型

适配器默认对原始概率执行温度锐化（`T = 0.25`），以 `0.5` 为界把概率压向两极。以下是实测中跨过 `0.25` 阈值的真实翻转样本：

| 业务测试场景 | 组件名 | 原始 `noul` | 校准后 `P(yes)`（`T=0.25`） | 跨阈值结果（`0.25`） |
| :--- | :--- | :---: | :---: | :--- |
| 聚餐 AA 算账（18 组件） | `Image` | `0.3793` | **`0.1225`** | 从保留翻转至**剔除** |
| 服务器趋势图（49 组件） | `Stack` | `0.3749` | **`0.1145`** | 从保留翻转至**剔除** |
| 服务器趋势图（49 组件） | `ExtraCol` | `0.3070` | **`0.0371`** | 从保留翻转至**剔除** |
| 服务器趋势图（49 组件） | `DatePicker` | `0.3052` | **`0.0359`** | 从保留翻转至**剔除** |
| 服务器趋势图（49 组件） | `ImageBlock` | `0.2531` | **`0.0130`** | 从保留翻转至**剔除** |

这意味着**校准温度与判定阈值不能直接照抄默认值**；每换一个决策模型，分布都会偏移，必须重新标定。

另一方面，我们也实测了“不接入专用决策模型，直接拿通用聊天模型 `qwen3.7-plus` 当打分器”的可行性。具体做法是把选择题塞给通用模型，限制只吐 1 个选项字母（`A`/`B`），再读取该首词元的对数概率（`logprobs`：`0.0` 对应接近 `100%` 把握，数值越负代表概率越趋近 `0%`）来模拟打分。开启思考模式后，模型先在思维链里把答案写死，轮到输出字母时概率分布被压成非黑即白（`A = 0.0`、`B = -18.75`），彻底丧失按置信度排序和调阈值所需的梯度：

| 调用方式 | 实测耗时 | 思维链 | 首词元 `logprobs` 实测信号 |
| :--- | :---: | :---: | :--- |
| `qwen3.7-plus`（默认开思考） | **`8,646.1 ms`** / 单题 | 有 | 另一对照中直接返回 `None`；本对照中极端饱和：`A: 0.0`, `<\|im_end\|>: -17.75`, `B: -18.75` |
| `qwen3.7-plus`（`enable_thinking: false`） | **`3,238.6 ms`** / 单题（快 2.67×） | 无 | 恢复平滑分布：`A: -0.0161`, `B: -4.1411` |
| `gemini-decision-1`（专用批接口） | **`653.25 ms`** / **53 题** | 无 | 单次 HTTP 吞吐全部 49 个组件，`total_output_tokens = 0` |

思考模式不仅拉长 2.67 倍延迟，还会彻底破坏置信度分辨率；而如果把 49 个组件拆成 53 个单题并发打给聊天模型，还会迅速撞上限流。

---

## 5. 给项目本身的核心启发（只谈架构认知，不涉及落地计划）

剥离 A2UI 具体的 Python 包名与脚手架，这次实证对 OpenUI 项目本身最有价值的是五条架构认知：

1. **把“渲染控制面”从主大模型提示词里剥离，比继续叠加 Prompt 规则更治本。**
   场景一的纯文字问答拦截（Prompt 从 **33,778 → 0**）和 49 组件服务器趋势图单批 **53 题 / `653.25 ms`** 剪枝（提示词压降 **36%**）说明：组件库越庞大，让主模型在一份长 Prompt 里同时做“选组件 + 排布局 + 写参数”的收益就越低。把离散控制题拆到零输出 Token 的批接口里，不仅能稳住准确率和上下文成本，还能让路由、剪枝与阈值校验通过 **`RuleStandIn` / `MockDecisionModel`** 在无 API Key 的离线 CI 里单独单测——这是黑盒单次生成根本做不到的。
2. **分离“页面骨架”与“动态数据”，用纯本地语义守卫防静态错位。**
   对比场景二同一张订单卡片的两次刷新——`"Delayed" → "Delivered"` 命中缓存（**`0 ms`** 仅发 1 条 `updateDataModel`），而 `"Delayed" → "Out for delivery"` 因语义类型退化为 `string` 自动作废重算——启发非常直接：高频刷新要想跳出“反复重写组件树”，前提是 DSL 层只存 `@path` 指针而不是写死值；而缓存能否安全命中，不能只看 JSON key 集合，还必须加上纯本地、零延迟的字段语义类型守卫。
3. **承认并非所有界面都需要经过主聊天大模型，入口脱敏与模板锁定应成为默认约束。**
   对于场景三这类后端已经拿到结构化 JSON 的详情卡、状态通知和确认卡，绕开 4 秒多主大模型直接出卡（实测 **`368.57–374.38 ms`**）是释放 3 秒首屏预算最直接的方式。而含密钥订单接口的脱敏案例（精准剥离 `api_key`、`session_id`，保留良性分页键 `page_token`）提醒我们，数据直接进决策模型前，“精准脱敏”应该是默认入口约束而不是事后补丁；同时如官方 `Typeahead` 所示，连续输入场景下由服务端 `@macro` 守住页面骨架，并在模板锁定后跳过重复路由（21 题 → 6 题），既防排版漂移又省往返开销。
4. **把“安全弃权（Abstain）”、“槽位去重”和“受控兜底（Fallback）”设计成一等公民，且记住“描述即上限”。**
   场景三的 4K 电影样本顶着槽位题 `98.53%` 的干扰仍以 **`99.9999%`** 选 `none` 弃权，场景四缺订单号的包裹通知被前门 **`0.3407 < 0.500`** 拦截，场景二的音视频双播放器（`media_studio`）精准报出 3 项缺失组件并退回全量自由编译，以及订单详情 `kicker` 和 `subtitle` 双重绑定 `/status` 暴露出的去重缺口——这些实测指向同一个标准：生成式 UI 的可靠性，不只看顺风局的命中率，更看它在**拿不准、缺字段、缺能力、相邻槽位冲突**时能不能干净地退回纯文本、去重或自由生成。同时如官方指南反复提醒的：**决策模型只能读到你提前写好的模板、字段和谓词 `description` / `instructions`**，描述写得含糊或彼此重叠，再好的模型与阈值校准（且每换一个模型 ID 都须重标定阈值）也救不回来。
5. **与此前 AVA 数据洞察实验拼出完整拼图：内容平面 vs 控制平面。**
   两次实验分别站在同一条生成式 UI 链路的互补两侧：

| 对比维度 | AVA 数据洞察实验（前作） | A2UI 决策模型实验（本文） |
| :--- | :--- | :--- |
| **解决的核心问题** | **内容平面：** 数据统计准不准、洞察深不深、图型选得合不合理 | **控制平面：** 要不要画 UI、保留哪些组件、能否复用缓存、能否绕过主模型 |
| **核心发力手段** | 本地确定性画像、高基数熔断、业务语义红线、沙箱实算 | 零输出 Token 批决策、双向图闭包剪枝、5 元组语义指纹缓存、安全弃权与兜底 |
| **实测印证的同一规律** | 不要让主大模型靠概率口算代码能算准的统计事实 | 不要让主大模型靠超长提示词逐字包揽离散路由与模板选择 |
| **3 秒基线下的约束** | 同步前置 LLM 分析会叠加在首渲染前；本地计算仅 ~1.5 ms | 场景一+二串联首轮（`5,569 ms`）同样挤压首屏；缓存命中（`0 ms`）与 0-LLM 直出（`~370 ms`）才能释放预算 |

归根结底，这两次探索共同指向同一个工程原则：**把确定的交给规则与缓存，把离散的选择交给零输出 Token 的低成本决策模型，只把真正需要理解与创造的开放部分留给主大模型——并且永远为概率的不确定性留好安全出口。**
