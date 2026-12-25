# 告别“把一切塞进一次生成”：基于 Google A2UI 决策模型实验的架构洞察与项目启发

做生成式 UI（GenUI），很容易掉进一个直觉陷阱：**当页面变慢、选错组件或提示词失控时，第一反应往往是继续往系统提示词（Prompt）里塞规则，或者换一个更大的模型“一口气把整页代码写完”。**

Google A2UI 决策模型实验的实证结论与这个直觉相反：**不要把“要不要画界面、选哪些组件、套哪张模板、开关哪些区块、哪个字段填哪”五个互相独立的决定捆死在一次逐字生成里；也不要把所有请求都串成一条重型流水线；更不要让后端已经拿到的结构化 JSON 白白再去聊天大模型里绕一圈。**

本文基于我们精读 Google A2UI 实验仓库（`a2ui-agent-experimental`），并使用真实在线模型 **`gemini-decision-1`** 与 **`qwen3.7-plus`** 抓取的完整协议报文、概率分布和耗时轨迹展开剖析。每个核心机制都先交代要解决的工程问题背景，再配一个可直接看懂的真实业务案例与数据结构，最后提炼出对 OpenUI 项目本身的五条架构启发（不涉及落地排期与实施步骤）。

---

## 1. 破局点：单次大模型生成 UI 的“全能黑盒”天花板

**OpenUI** 是我们当前迭代的生成式 UI 项目，已接入 **49 个组件契约**，体验目标是将流式首渲染时间控制在 **3 秒以内**。把所有控制决策压在同一次大模型逐字生成里后，结构性瓶颈直接暴露在实测数据上：

1. **纯文字问答仍在支付“组件契约税”。** 用户只问一条不需要任何界面的文本问题，只要走常规生成链路，组件契约部分就占去 **33,778 字符（约 3.4 万字）**。基线对比中，拦截为纯文字回复后该段直接归零（`33,778 → 0`，**-100%**）。
2. **局部需求要通读全量手册。** 请求“展示服务器近 24 小时 CPU 和内存趋势折线图”时，模型仍要同时读完表单、日期选择器、标签页、步骤条等无关定义，总提示词达 **38,686 字符**；按需剪枝为 7 个核心组件后降至 **24,723 字符**（**-36%**）。
3. **同构刷新反复重写整棵组件树。** 监控或订单卡片每次刷新时，字段结构未变、仅状态值从 `Delayed` 变为 `Delivered`，单次生成模式仍需重新输出整份布局 DSL，无法退化为单条增量数据更新。
4. **五个决策耦合在同一黑盒里，既测不准也换不动。** 出现“纯文字误出卡片”或“图表组件选错”时，无法单独对某个控制环节做单元测试、缓存或切换底层模型。

**核心结论（TL;DR）：** 瓶颈根源不在于主模型能力不足，而在于把**“离散决策（路由、裁剪、选模板、槽位绑定）”**和**“开放式生成（组织话术与动态排版）”**混在同一次昂贵的逐字解码里。A2UI 的解法是把控制面拆出去，交给单次前向返回概率分布、**`total_output_tokens = 0`** 的决策模型，主大模型只处理开放内容。

---

## 2. 技术洞察：从真实报文与数据结构看懂 A2UI 决策模型

### 2.1 决策模型与真实协议报文（案例：航班客服纯文字提问）

决策模型（Decision Model）是面向离散判断与排序的专用判别模型（如 Google `gemini-decision-1` / `gemini-decision-2`、TypeSafe `jev-1.14.0`）。它接收一段共享上下文 `input` 和一批带类型的结构化问题——布尔判断（`noul`，A2UI 决策接口中是非题的专用类型名）、多选一（`choice`）或打分（`score`）——在单次前向计算内直接返回各选项 `0–1` 概率，**不逐 token 生成文本或代码**。

先统一 A2UI 源码中的三个基础概念：

| 概念 | 在 A2UI 中的具体定义 |
| :--- | :--- |
| **`Catalog`（组件目录）** | 前端允许渲染的组件集合。A2UI `BasicCatalog` 含 **18** 个组件；OpenUI 契约含 **49** 个组件。 |
| **`Preset`（预置模板包）** | 预定义布局模板集合（如 `detail`、`dashboard`、`form`、`checkout`，基础包共 **14** 张）。 |
| **`Surface`（独立画布）** | 由唯一 `surfaceId` 标识、可独立创建/刷新/删除的界面区域（如 `"order"`），更新互不干扰。 |

**业务场景：** 用户在航班客服里只问了一句“经济舱行李费是多少？”（原文 `"What is the baggage fee for economy flights?"`），不需要渲染任何卡片或表单，纯文字就能答清。

下面直接看一次 `POST /v1beta/decisions` 请求的真实线上报文（21 道题打包在 1 次 HTTP 调用里，节选关键题项）：

```json
// 真实 wire_request（共 21 题：1 道界面门控 + 1 道方案层级 + 1 道模板选择 + 18 道组件保留判断）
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

模型在 **`445.61 ms`** 内返回响应（`total_input_tokens = 1565`，**`total_output_tokens = 0`**）。客户端适配器默认会对原始概率做一次温度锐化（**`T = 0.25`**：以 `0.5` 为界，小于 `0.5` 的概率进一步压向 `0`、大于 `0.5` 的进一步推向 `1`，用来拉大候选间的区分度）：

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

这段报文同时揭示了三个工程细节：
- **单批并发省往返：** 21 个问题共享同一份 `input` 前缀，只需 1 次网络往返即可全部拿到概率分布。
- **确定性短路：** 虽然同批里的 `q_1` 把 `template` 排到校准 `0.9583`，但前置门控 `q_0` 校准后只有 `0.000411 < 0.50`，路由器直接短路返回 `TEXT_ONLY`，**丢弃其余 20 题结果**，下游 0 组件进入主大模型。
- **无自回归生成成本：** 全程没有解码 JSON 字符串或标签，`total_output_tokens = 0`，避免格式破损与重试。

---

### 2.2 全生命周期架构图：五大机理分别在哪个环节介入

在逐个拆解具体机理之前，先按**一次请求的生命周期（从左到右 4 个环节）**和**4 条独立业务链路（从上到下）**看清五个机理各自站在哪里：

![A2UI 请求全生命周期架构图：五大机理分别在哪个环节介入](https://cdn.jsdelivr.net/gh/HoikanChan/pics@main/img/a2ui-decision-mechanism.png)

**按 4 个环节读懂整张图：**
- **环节 1（请求入口）：** 先判断手里拿的是哪类输入——① 开放自然语言提问、② 标准页面/刷新请求、③ 存量老机器人对话、④ 后端已返回的结构化 JSON。
- **环节 2（调主模型前）：** 只有链路 ① 经过**`机理一`（前置分流与剪枝）**——纯文字走虚线短路直接结束，自定义布局裁剪组件后再送进主模型。其余链路都跳过这一关。
- **环节 3（主模型生成）：** 链路 ① 拿精简目录自由生成 DSL，链路 ② 只读恒定 1,418 字规则输出纯业务 JSON，链路 ③ 保持老机器人纯文本原回复不变，**链路 ④ 彻底跳过主大模型（0 LLM）**。
- **环节 4（生成后编译 / 缓存 / 直出）：** 这里挂着其余四个机理——链路 ② 默认先过**`机理三`（`PlanCache` 本地语义指纹缓存，注意它没有连向底部决策模型的蓝线，命中即 `0 ms` 直达渲染器）**，未命中再进**`机理二`（后置模板编译）**；链路 ③ 走**`机理五`（旁路卡片升级）**；链路 ④ 脱敏后走**`机理四`（门控 / 直绑引擎）**。

**5 类业务场景选型总表：**

| 你遇到的业务场景 | 走哪条链路 & 哪个环节 | 对应机理 | 核心收益 |
| :--- | :--- | :---: | :--- |
| **开放问答 + 需要自由排版**（不确定要不要画界面，或组件库太大） | 链路 ① · **环节 2**（调主模型前） | **机理一** | 纯文字 `TEXT_ONLY` 短路（0 组件）；需画界面则剪枝后送主模型自由生成 |
| **需要主模型理解/总结，但页面结构较标准**（订单详情、状态面板） | 链路 ② · **环节 3 → 4**（主模型后） | **机理二** | 主模型仅读 1,418 字规则吐纯业务 JSON，告别 2–4.5 万字组件手册 |
| **上述标准页面需要高频刷新数据**（监控看板、物流变更） | 链路 ② · **环节 4 入口**（刷新时） | **机理三** | 纯本地语义指纹命中，跳过模板编译与决策模型，**0 ms** 仅发 1 条更新帧 |
| **后端接口已返回规整 JSON，无需主模型总结**（查订单、确认卡） | 链路 ④ · **跳过环节 2–3，直达 4** | **机理四** | 脱敏后门控裁剪或无模板直绑，绕开 4 秒多主大模型（**~370 ms** 出卡） |
| **存量纯文本机器人上线已久，不想改原 Prompt**（老客服/运维问答） | 链路 ③ · **环节 4 旁路**（回复后） | **机理五** | 原纯文本回复零侵入，回复后双关门控，仅在有具体记录时外挂伴随卡片 |

**五大机理之间能不能串联？**

| 组合方式 | 能否串联 | 原因与实测依据 |
| :--- | :---: | :--- |
| **机理三（缓存）→ 机理二（后置编译）**<br/>**机理二 → 自由生成兜底** | **默认串联** | 缓存本来就挡在后置编译前面（命中 `0 ms`，未命中再编译并回写）；模板装不下时（图中向上虚线，如音视频双播放器）自动回退自由生成。 |
| **机理一（前置分流）→ 机理二（后置编译）** | **能串，但不推荐默认串** | 外层结果不会透传给内层第 1 批，首轮触发 3 次决策调用，总耗时 **`5,569.44 ms`**（比同轮主模型 `4,120 ms` 多出 ~1.45 秒，详见第 3 节抓包拆解）。 |
| **机理四（0-LLM 直出）** 与 **机理一 / 二 / 五**<br/>**机理五（旁路挂卡）** 与 **机理二** | **互斥，不串** | 机理四的价值就是绕开 4 秒主模型（~370 ms）；机理五面向不能改 Prompt 的老机器人，一旦允许改 Prompt 输出 `<a2ui>` JSON 就直接用机理二。 |

---

### 2.3 五大核心机理：逐个拆解问题背景、解法与真实数据

#### 机理一【环节 2 · 调主模型前】：不需要全量组件库时，如何先分流与“瘦身”？

**问题背景：** 组件库扩大到 49 个组件后，完整契约手册动辄 3–4 万字符，每次都塞给主大模型既费 Token 又分散注意力；但如果简单按打分删掉低分组件，很容易把父容器（如 `Column` / `Card`）或必需的数据子组件（如折线图依赖的 `Series`）一起删断，导致前端渲染报错。

**A2UI 的解法：** 在调用主大模型之前，先发起一次前置路由与剪枝批请求（`DecisionCascadeRouter`）。当判断需要自由拼装但不需要全量组件时，复用同批的组件保留得分（默认阈值 `0.25`）和最小结构底座做**双向依赖图闭包**——向上沿父引用补齐可达 `Surface` 的根容器，向下补齐必需子组件类型，最后踢掉不可达的孤儿节点。

**案例 A（18 组件目录：4 人聚餐 AA 算账小工具）：** 用户要求“做一个 4 人聚餐 AA 算账页面，总额 120 美元，带一个调小费比例的滑块”（原文 `"Build an interactive dinner bill splitter for 4 friends totaling $120 with tip slider"`）。这种交互工具套不上常规详情或列表模板，需要主模型自由组合组件，但显然只需要文本、输入框、滑块和按钮，完全用不到视频播放器、音频播放器和标签页。单批 21 题实测耗时 **`380.58 ms`**（`1,574 in / 0 out`），**全部 18 个组件完整得分如下**：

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

*注：在这组 18 组件样本里，12 个保留组件自身得分均高于 `0.25`；双向依赖图闭包主要在更复杂的组件图上兜底（例如下方 49 组件目录里确保保留 `LineChart` 时不会丢掉必需子组件 `Series` 与父容器）。*

裁剪后，`ExpressFormat`（A2UI 更紧凑的组件简写语法，相比按完整 JSON Schema 吐出组件树的 `DirectJson` 更省字数，但两者仍需在提示词里带上完整组件手册）从 **20,698 → 19,511 字符（-5.73%）**。之所以 18 剪到 12 只降了 5.73%，是因为目录本身较小、固定语法规则段占比高。

**案例 B（OpenUI 49 组件目录：服务器 24 小时 CPU/内存趋势折线图）：** 用户请求“展示服务器近 24 小时 CPU 和内存趋势折线图”，并带有 `host` 与 `points[{ts, cpu, mem}]` 时序数据。1 个批请求直接塞进 **53 道题**（49 个组件 + 4 道路由/模板题），实测耗时 **`653.25 ms`**（`3,717 in / 0 out`）：
- **高分保留：** `LineChart`（`0.9833 → 1.0000`）、`Series`（`0.8930 → 0.9998`）、`CardHeader`（`0.7433 → 0.9860`）、`Card`（`0.6981 → 0.9662`）、`AreaChart`（`0.4552 → 0.3276`）。
- **校准翻转剔除（原始 ≥ 0.25，校准 < 0.25）：** `Stack`（`0.3749 → 0.1145`）、`ExtraCol`（`0.3070 → 0.0371`）、`DatePicker`（`0.3052 → 0.0359`）、`ImageBlock`（`0.2531 → 0.0130`）。
- **无关剔除：** `Tabs`（`0.1307 → 0.0005`）、`Steps`（`0.0264 → 0.0000`）。

在 OpenUI 49 组件规模下，只保留折线图闭包（且会自动补回 `LineChart` 依赖的子组件 `Series`）后，提示词从 **38,686 → 24,723 字符（-36%）**——组件目录越大，剪枝收益越明显。

---

#### 机理二【环节 3 → 4 · 主模型吐纯数据后】：怎样让主大模型不再写组件代码，改用模板编译？

**问题背景：** 只要还要求主大模型直接吐出组件树或界面标签，组件库每新增一个组件，系统提示词就跟着膨胀（如 A2UI 18 组件下，`DirectJson` 已达 **45,003 字符**，紧凑版的 `ExpressFormat` 也要 **20,698 字符**）；更麻烦的是，布局标签和具体数值混写在一起，后续想只更新数据、不重画页面结构几乎不可能。

**A2UI 的解法：** 后置模板编译模式（`DecisionFormat`）把主大模型的系统提示词压缩到恒定 **1,418 字符**（不随组件数膨胀，较 `ExpressFormat` 短 **93.15%**，较 `DirectJson` 短 **96.85%**），要求主模型只输出不含任何组件名的纯业务数据块（`DecisionBlock`）。随后由决策模型分两批完成“选模板 + 检查模板够不够用”和“把数据字段绑到模板槽位”，最终输出“骨架只存 **`@path`**（指向下方数据模型的路径指针）、数据单独下发”的协议帧。

**预置 `detail` 模板的区块与门控结构示意**（理解下方第 3 步的 20 道开关/绑定题含义）：

```text
detail 模板（共 5 个区块，其中 3 个可选区块由 gate:0..2 独立控制显隐）
├── headline（固定必选）: kicker（顶标）/ title（主标题）/ subtitle（副标题）/ badge（徽章）
├── picture （gate:0）   : 可选配图（url / description / caption）
├── facts   （固定必选）: 关键属性键值对表（values:0..4 勾选展示哪些字段）
├── prose   （gate:1）   : 可选长文描述（body / heading / caption）
└── actions （gate:2）   : 可选操作按钮（actions:0 控制显示哪个动作）
```

**业务案例（查询并追踪延迟订单 `A-1042`）：**

**第 1 步 · 主大模型只输出业务数据块**（`qwen3.7-plus`，**`4,434.58 ms`**，`prompt_tokens = 491, completion_tokens = 155`）：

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

输出里**没有任何组件名或布局属性**。进入第 3 步前，框架会自动把顶层的 `title` 与 `summary` 一并归入数据模型根路径 `/`，与 `payload` 内的 `id`、`status`、`eta` 并列供模板槽位引用。

**第 2 步 · 第 1 批决策（选模板并检查模板够不够用）**（9 题，**`624.33 ms`**，`972 in / 0 out`）：
`gate:needs_ui = yes (0.999986)`、`route:tier = template (0.994125)`、`route:template = detail (raw 0.2925 → cal 0.5675，次选 timeline 0.3569)`、`fit:preset_sufficient = yes (0.925849)`（其余 5 题用于探测是否缺失音频/视频/滑块/弹窗/日期选择器能力）。

**第 3 步 · 第 2 批决策（按上述区块并行开关并绑定槽位）**（20 题，**`1,043.04 ms`**，`2,204 in / 0 out`）：

```text
// 第 2 批决策真实 wire_request.input（由 format_state 生成）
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

**最终编译出的 3 条 A2UI v1.0 协议帧（节选 `updateComponents` 前 5/19 个组件）：**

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
> 1. **`prose` 为何没出现在 `main_col.children` 中？** 同批并行请求里 `slot:5:body` 虽然把 `/summary` 绑给了 `prose`（`0.9996`），但门控题 `gate:1` 判定 `"Status: Delayed. ETA: Dec 14"` 不是长文描述（`no 0.9897`），因此整个 `prose` 区块被裁掉——这和后文 4K 电影弃权案是同一套“门控优先于并行槽位题”的机制。
> 2. **槽位重复绑定：** 上面生成的组件树里，`headline__text_1`（`kicker`）和 `headline__text_3`（`subtitle`）同时绑定了 `{ "@path": "/status" }`，页面会把 `"Delayed"` 渲染两遍。原因是 `subtitle` 对 `/status`（`0.4780`）和 `none`（`0.4078`）的把握差距很小，而决策器没有自动剔除已被相邻槽位占用的字段。这说明**槽位去重和最小概率间隔过滤**是真实接入时必须补齐的工程细节。

核心收获不变：**`updateComponents` 里不写死业务值，只存 `{ "@path": "/..." }` 指针**，这直接为下一节的数据刷新缓存奠定了基础。

---

#### 机理三【环节 4 入口 · 高频刷新时】：如何复用旧布局而不至于“塞错位”？

**问题背景：** 订单页或监控看板每隔几秒就会拉取一次新数据，页面结构明明没变，如果每次刷新都重新跑模型选模板、重新绑槽位，既慢又费钱。但如果偷懒只按 JSON 的 key 集合做缓存，就会踩一个隐蔽的坑：**字段名没变，但值的性质变了**——比如 `/order/status` 从简短状态词 `"Delayed"` 突然变成一段多词描述 `"Out for delivery"`，强行复用旧布局就会把长句硬塞进原本给状态徽章预留的紧凑位置里，直接撑坏排版。

**A2UI 的解法：** 布局缓存（`PlanCache`）在调用任何模型之前执行检查。它**通过纯本地确定性规则（不调用任何模型，耗时可忽略）**自动识别 38 种语义类型（`SemanticType`，区分编号 `identifier`、短状态词 `status`、普通文本 `string` 等），再把字段指针、动作、可变路径等打包成一个 **5 元组结构指纹**（`shape_signature()`）。只有新旧数据的结构与语义完全一致时才命中缓存，跳过全部模型调用、只下发 1 条数据更新帧；一旦语义漂移，自动作废缓存重新计算。

**业务案例（同一张嵌套订单卡片 `{"order": {"id": "A-1042", "status": "Delayed", "eta": "Dec 14"}}` 连续刷新两次）：**

先看真实 `shape_signature()` 生成的 5 元组指纹（已对齐为同一套嵌套订单载荷，保留原始字段结构并加行内注释）：

```python
# (字段指针列表, 按钮动作列表, 可变路径, 布局提示, 自定义标签)
# 每条字段指针格式: (JSON路径, JSON基础类型, 本地识别语义类型, 显示标签, 校验规则, 扩展信息)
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

随后连续触发两次数据更新，实测结果截然不同：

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

正因为语义类型推断是纯本地零延迟规则，缓存命中才能真正做到 **`0 ms`**；同时在“复用速度”和“排版不出错”之间划出了自动失效线。

---

#### 机理四【跳过主模型 · 后端 JSON 直达环节 4】：如何彻底绕开慢速的主大模型？

**问题背景：** 很多高频界面（查订单状态、看工单详情、展示确认卡）后端接口已经返回了规整 JSON，根本不需要聊天大模型去理解和总结，硬过一遍主模型平白多耗 4 秒多；但直接把接口数据交给决策模型，马上会遇到三个实际风险：
1. 返回体里常夹带 `api_key`、`session_id` 等敏感键，直接发给模型有泄漏风险；
2. 卡片里如果有“延迟才显示告警横幅”“按状态二选一徽章”这类条件区块，靠业务代码硬写 `if/else` 拼界面会越来越乱；
3. 万一现有组件库压根展示不了这份数据（比如要播放 4K 视频，但只注册了纯文本组件），强行绑定会拼出荒谬的界面。

**A2UI 的解法：** 提供三条可按需组合的零主大模型（0-LLM）机制——入口精准脱敏（`redact_payload`）、在模板元数据里声明条件开关与互斥组的裁剪器（`GatedTemplateEvaluator`）、以及无模板时直接挑选组件绑定字段并在拿不准时主动弃权的绑定器（`ToolPointerBinder`）。

**真实案例一：含密钥字段的订单接口脱敏**

```json
// 输入：5 个顶层键
["order", "api_key", "session_id", "page_token", "customer_email"]

// 脱敏输出：精准剔除 api_key / session_id，不误杀分页键 page_token 与业务展示字段
{
  "order": { "id": "A-1042", "status": "Delayed", "note": "Weather hold" },
  "page_token": "next-page-2",
  "customer_email": "alice@example.com"
}
```

**真实案例二：延迟订单卡片的声明式条件裁剪（`374.38 ms`，2 题）**

组件直接在 `@metadata.extensions` 中声明显隐条件与互斥组，无需硬编码拼接分支：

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

单批 2 题实测结果：`gate:late_banner`（`raw 0.8084 → cal 0.9969`）保留；`variant:status_badge` 中 `delayed`（`raw 0.9992 → cal 1.0000`）胜出。经可达性裁剪后，最终保留 `['root', 'col', 'title', 'late_banner', 'badge_warn']`，互斥项 `badge_ok` 被自动移出。

**真实案例三：无模板直接绑定组件（订单状态查询 vs 4K 电影播放请求，均只开放 `Text` 组件）**

| 对比项 | 成功绑定：查订单状态（`get_order`，`368.57 ms` / 3 题） | 安全弃权：播 4K 电影（`get_movie`，`454.08 ms` / 4 题） |
| :--- | :--- | :--- |
| **意图与工具数据** | `"Show the current order status text"`<br/>`{"status": "Delayed due to weather", "orderId": "A-1042"}` | `"Play a 4K surround-sound movie with interactive video timeline"`<br/>`{"videoStreamUrl": ".../movie.m3u8", "durationMinutes": 142, "resolution": "4K"}` |
| **识别出的语义指针** | `/status (string)`、`/orderId (identifier)` | `/videoStreamUrl (video_url)`、`/durationMinutes (duration)`、`/resolution (quantity)` |
| **`select:target` 得分** | `Text`: raw `0.9285` → cal **`0.999965`** | **`none`**: raw `0.9695` → cal **`0.999999`** |
| **同批槽位题得分** | `bind:Text:text → /status (1.0000)`<br/>`bind:Text:variant → body (0.9986)` | `bind:Text:text → /resolution (0.9853)`<br/>`bind:Text:weight → none (1.0000)` |
| **最终产物** | `{"id":"root","component":"Text","text":{"@path":"/status"},"variant":"body"}` | **`abstained = True`**, `reason = "target selection chose none"` |

4K 电影案例里有一个关键细节：**在同一批并行询问中，槽位题 `bind:Text:text` 明明以 `98.53%` 给 `Text` 挑了 `/resolution`，但运行时先采信 `select:target = none`（`99.9999%`），直接丢弃整批无效绑定并安全弃权**，不会拿纯文本标签硬充视频播放器。

---

#### 机理五【环节 4 旁路 · 存量纯文本回复后】：不想改老机器人提示词，如何安全外挂卡片？

**问题背景：** 很多存量客服或运维机器人已经在线上稳定运行，团队不愿冒险重写原有系统提示词去输出结构化块，但又希望回复里提到具体订单或工单时能自动配一张卡片；难点在于不能误把泛泛的排查建议，或者缺了核心订单号的残缺回复，硬抽成一张残缺甚至编造字段的卡片。

**A2UI 的解法：** 旁路卡片升级器（`ProseSurfaceUpgrader`）完全不碰原对话流程，只在纯文本回复发出后旁路做 2 题决策——同时判断“文字里有没有具体的结构化业务记录”与“该匹配哪张卡片模板”。两关都过，再进入字段抽取并逐字核对词边界、否定词与日期/数字是否在原文真实出现。

**业务案例（三条真实客服纯文本回复对照）：**

| 原始纯文本回复 | `gate:has_structured_content`（原始 → 校准） | `select:template`（校准） | 耗时 | 结果 |
| :--- | :---: | :---: | :---: | :--- |
| `"Your order A-1042 shipped on Dec 9 and should arrive on Dec 14."` | `0.7599 → 0.9901` | `order_details (1.0000)` | `361.74 ms` | 通过，进入挂卡 |
| `"To debug high CPU on Linux, start by checking top or htop."` | `0.0100 → 0.0000` | `none (1.0000)` | `416.21 ms` | 跳过 |
| **`"Your package shipped and should arrive on Dec 14."`（缺订单号）** | **`0.4588 → 0.3407`（< 0.500）** | `order_details (0.9964)` | `425.06 ms` | **前门拦截弃权** |

第三行说明了双关门控的作用：即便模板选择给 `order_details` 打了 `99.64%`，只要前门判断“信息不够具体完整”（`0.3407 < 0.500`），管线就在抽取字段前直接拦截弃权。

*注：因本次测试所用 Gemini key 未开通文本生成接口，旁路挂卡的第二阶段（字段抽取与原文事实核对）使用了本地 Mock 桩，上表仅统计第一阶段（门控与选模板）的真实在线耗时。*

---

### 2.4 官方基准与全场景实测总表

| 场景与用法 | 模型与题目规模 | 主大模型 | 决策调用与实测耗时 | 关键观测结果 |
| :--- | :--- | :---: | :---: | :--- |
| **官方基准 · Jev** | `jev-1.14.0`（中位数 6 题） | — | 中位 **117 ms** / p95 211 ms | 官方文档基准，低延迟，64k 上下文 |
| **官方基准 · Gemini 2** | `gemini-decision-2`（中位数 6 题） | — | 中位 **289 ms** / p95 461 ms | 支持多模态与 262k 上下文 |
| **前置分流 · 航班纯文字问答拦截** | `gemini-decision-1`（21 题 / 1,565 in） | 下游 0 组件 | 1 次 · **445.61 ms** | `needs_ui` 原始 `0.1247` / 校准 `0.000411` |
| **前置分流 · 订单详情命中模板** | `gemini-decision-1`（21 题 / 1,574 in） | 无需排布局 | 1 次 · **664.38 ms** | 校准 `76.39%` 命中 `detail` 模板 |
| **前置分流 · 聚餐 AA 算账剪枝** | `gemini-decision-1`（21 题 / 1,574 in） | 下游读 12 组件 | 1 次 · **380.58 ms** | 18→12，Express 提示词 `20,698→19,511`（**-5.73%**） |
| **前置分流 · 题目上限 5 题兜底** | `gemini-decision-1`（3 题，上限 5 题） | 下游读 18 组件 | 1 次 · **408.61 ms** | 跳过剪枝，校准 `99.88%` 选 `full_catalog` |
| **后置模板编译 · 订单追踪首轮** | `qwen3.7-plus` + `gemini-decision-1` | **4,434.58 ms** | 2 次 · **624.33 + 1,043.04 ms** | 第 1 批 9 题 / 第 2 批 20 题；Prompt 恒 1,418 字 |
| **后置模板编译 · 订单同构刷新** | `PlanCache` 命中 | — | **0 次 · 0 ms** | 仅下发 1 条 `updateDataModel` 增量帧 |
| **后置模板编译 · 订单语义漂移** | `gemini-decision-1`（9+19 题） | — | 2 次 · **421.33 + 413.58 ms** | `/order/status` 漂移为 `string`，缓存作废重算 |
| **后置模板编译 · 删除画布** | 确定性快路径 | — | **0 次 · 0 ms** | 直接返回 `deleteSurface` |
| **后置模板编译 · 音视频模板不够用** | `gemini-decision-1`（9 题） | 按需兜底 | 1 次 · **379.52 ms** | 检出缺 `AudioPlayer`/`Slider`/`Video`，走全量自由编译 |
| **前后串联 · 订单追踪首轮** | 外 21 题 + `qwen` + 内 9+20 题 | **4,119.59 ms** | **664.38 + 391.39 + 394.08 ms** | 端到端合计 **5,569.44 ms**（首轮未命中缓存） |
| **纯文本旁路挂卡 · 三组客服回复** | `gemini-decision-1`（2 题） | 原纯文本不变 | 1 次 · **361.74–425.06 ms** | 订单触发挂卡；问答与缺单号样本均安全弃权 |
| **0-LLM 门控模板 · 延迟订单卡片** | `gemini-decision-1`（2 题） | **0 次** | 1 次 · **374.38 ms** | 5 键脱敏删 2 留 3，保留延迟横幅裁掉准点徽章 |
| **0-LLM 无模板直绑 · 订单 / 4K 电影** | `gemini-decision-1`（3 题 / 4 题） | **0 次** | 1 次 · **368.57 / 454.08 ms** | 订单直绑 `Text`（`99.9965%`）；4K 电影 `99.9999%` 弃权 |
| **OpenUI 49 组件压力批测** | `gemini-decision-1`（**53 题 1 批** / 3,717 in） | — | 1 次 · **653.25 ms** | `total_output_tokens = 0`，单批吞吐全部 49 个组件 |

---

## 3. 范式演进与两处容易误解的内部机制

把上述能力压缩成一张前后架构对比图，核心变化只有一件事：**移除每次必塞的 ~34k 字全量组件手册，按业务场景拆出前置分流、后置编译缓存、以及绕过主模型的 0-LLM 工具直出快车道。**

![生成式 UI 范式演进：从单次黑盒到按场景独立选型](https://cdn.jsdelivr.net/gh/HoikanChan/pics@main/img/a2ui-architecture-delta.png)

**读图指南：** 左列 `Before` 是旧版单次全量黑盒（请求每次必经 ~34k 字手册再交给耦合了 5 个决定的主模型）；中间 `Changes` 逐条列出 5 个组件与 6 条连线变更；右列 `After` 把链路拆成三条独立路径——**左支**是前置剪枝后自由生成直达渲染器，**中支**是跳过剪枝直进纯数据主模型再经后置编译与缓存输出，**右支**则是彻底绕过主模型的 0-LLM 工具直出快车道。

理解这套结构时，有两个细节只看文档很容易误解，必须对照真实抓包才能看清：

### 疑问一：为什么必须拆成“主大模型之前”和“主大模型之后”？

这是由**因果先后顺序**决定的：
- **省 Prompt 必须在调用主大模型之前做。** 判断“要不要画界面”和“49 个组件里留哪几个”如果等到主大模型读完 3.8 万字契约后才发生，Token 和首屏延迟就已经付完了。
- **绑 `@path` 必须在拿到真实数据之后做。** 没有工具返回的 JSON 结构和字段值，就无法提取语义类型、判断哪些可选区块该打开、以及把哪个指针填入哪一个槽位。

### 疑问二：把前置分流和后置模板编译串起来用时，为什么前后一共调了三次决策模型？（抓包纠偏）

**先说串联动机：** 有些团队希望用一个统一的前置路由器接管所有用户流量——纯文字直接拦、自定义布局做剪枝自由生成、命中模板的则交给后置模板编译——这就自然形成了“前后串联”。

只看概念图时，很容易误以为“内层第 1 批决策拿到了完整 `payload` 指针，所以需要再调一次模型”。**核对真实抓包 `wire_request.input` 后，事实并非如此——下面把同一轮订单追踪请求里的 3 次决策输入原文并排摆出来：**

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
1. **内层第 1 批决策并没有吃完整 `payload` 指针。** 它收到的是主大模型消化完工具结果后规整出的 **`intent (title)`**（从 `"Show the status of my order..."` 规整成 `"Show order status and allow tracking (Order A-1042)"`）；它与外层最大的差异在于**关掉了 18 道组件剪枝题，改问 `fit:preset_sufficient` 与 5 道 `need:*` 缺失能力检查题**。
2. **真正消费 `payload` 指针与 38 种 `SemanticType` 的位置，是 `PlanCache` 指纹比对和内层第 2 批决策（槽位绑定）。** 外层分流在当前 A2UI 源码里也不会把结果透传给内层——这也是前后串联首轮会出现两次相似路由开销（`664.38 ms + 391.39 ms`）的直接原因。

---

## 4. 实测暴露的三个反直觉真相与物理边界

把官方链路跑在真实在线模型上之后，有三个结论和文档第一眼给人的印象明显不同：

![A2UI 实测耗时分口径对照（毫秒：仅左侧“端到端出图”可直对 3s 基线）](https://cdn.jsdelivr.net/gh/HoikanChan/pics@main/img/a2ui-latency-budget.png)

### 真相一：温度校准会直接改写剪枝集合，通用思考模型无法平替专用决策模型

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

### 真相二：“接入决策模型”不等于自动变快，真正释放 3 秒预算的只有三处

严格区分上方柱状图的三组口径，只看左侧**“端到端出图耗时”**对抗 **3 秒流式首渲染基线（TTFR，Time to First Render）**：
- **同轮主模型耗时 `4,120 ms`（仅带 1,418 字纯数据提示词）vs 前后串联首轮 `5,569.44 ms`**（外层前置分流 `664.38 ms` + `qwen3.7-plus` `4,119.59 ms` + 内层第 1 批决策 `391.39 ms` + 内层第 2 批决策 `394.08 ms`）。串联反而**多出约 1.45 秒**等待，且外层 `664 ms` 挡在主模型吐出第一个字之前，流式输出也无法掩盖。*（注：图中 `4,120 ms` 不是带 ~3.4 万字全量手册的旧版生成耗时，而是本轮仅传 1,418 字纯数据规则时的主模型耗时。）*
- 真正能立竿见影释放 3 秒预算的红利集中在三处：
  1. **纯文字前门短路（`445.61 ms`）：** 拦下纯问答请求，直接免去约 3.4 万字组件契约和后续校验修复。
  2. **同构二次刷新命中缓存（`0 ms`）：** 跳过全部决策调用与组件树重编，仅发 1 条 `updateDataModel`。
  3. **0-LLM 工具直出（`368.57–374.38 ms`）：** 彻底绕过 4 秒以上的主大模型，把高频标准卡片压进亚秒级。

### 真相三：决策模型只擅长“选已知”，不擅长“造新布局”（案例：音视频双播放器 `media_studio`）

当业务数据超出预设模板覆盖范围时，决策模型不会强行发明不存在的布局。假设用户要求“做一个同时支持播客音频、课程视频和倍速滑块的媒体播放器页面”：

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

内层第 1 批决策（9 题，**`379.52 ms`**）返回的实测概率直接给模板路线判了“不可用”：
- `gate:needs_ui`: **`yes`（`0.999998`）**
- `route:tier`: **`full_catalog`（raw `0.4086` → cal `0.6456`）**
- `route:template`: **`none`（raw `0.9329` → cal `0.999998`）**
- `fit:preset_sufficient`: **`no`（`yes` 仅 `0.000428`）**
- 缺失能力探测：准确标出 **`AudioPlayer`（`0.999784`）、`Slider`（`0.999939`）、`Video`（`0.999977`）** 全部需要，同时排除 `DateTimeInput`（`0.000002`）与 `Modal`（`0.000139`）。

这个案例把边界展现得非常清楚：**配置了全量兜底函数 `fallback_fn` 后**，系统自动切到 `fallback_full_catalog`，把全部 18 个组件交回 `ExpressFormat` 自由编译；**未配置 `fallback_fn`（且无兜底 DSL）时**，运行时直接抛出 `A2uiCompilationError`: `"No preset template, direct catalog binding, or fallback produced a surface for 'media_studio'."`。模板与决策模型只负责吃掉高频已知形态，开放式自由生成永远必须作为安全出口保留。

---

## 5. 给项目本身的核心启发（只谈架构认知，不涉及落地计划）

剥离 A2UI 具体的 Python 包名与脚手架，这次实证对 OpenUI 项目本身最有价值的是五条架构认知：

1. **把“渲染控制面”从主大模型提示词里剥离，比继续叠加 Prompt 规则更治本。**
   航班纯文字问答拦截（Prompt 从 **33,778 → 0**）和 49 组件服务器趋势图单批 **53 题 / `653.25 ms`** 剪枝（提示词压降 **36%**）说明：组件库越庞大，让主模型在一份长 Prompt 里同时做“选组件 + 排布局 + 写参数”的收益就越低。把离散控制题拆到零输出 Token 的批接口里，才能同时稳住准确率和上下文成本。
2. **分离“页面骨架”与“动态数据”，用纯本地语义守卫防静态错位。**
   对比同一张订单卡片的两次刷新——`"Delayed" → "Delivered"` 命中缓存（**`0 ms`** 仅发 1 条 `updateDataModel`），而 `"Delayed" → "Out for delivery"` 因语义类型退化为 `string` 自动作废重算——启发非常直接：高频刷新要想跳出“反复重写组件树”，前提是 DSL 层只存 `@path` 指针而不是写死值；而缓存能否安全命中，不能只看 JSON key 集合，还必须加上纯本地、零延迟的字段语义类型守卫。
3. **承认并非所有界面都需要经过主聊天大模型，入口脱敏应成为默认前置。**
   对于后端已经拿到结构化 JSON 的详情卡、状态通知和确认卡，绕开 4 秒多主大模型走 0-LLM 直出（实测 **`368.57–374.38 ms`**）是释放 3 秒首屏预算最直接的方式。而含密钥订单接口的脱敏案例（精准剥离 `api_key`、`session_id`，保留良性分页键 `page_token`）提醒我们，数据直接进决策模型前，“精准脱敏”应该是默认入口约束而不是事后补丁。
4. **把“安全弃权（Abstain）”、“槽位去重”和“受控兜底（Fallback）”设计成一等公民。**
   4K 电影样本里顶着槽位题 `98.53%` 的干扰仍以 **`99.9999%`** 选 `none` 弃权，缺订单号的包裹通知被前门 **`0.3407 < 0.500`** 拦截，音视频双播放器（`media_studio`）精准报出 3 项缺失组件并退回全量自由编译，以及延迟订单案例里 `kicker` 和 `subtitle` 双重绑定 `/status` 暴露出的去重缺口——这些实测指向同一个标准：生成式 UI 的可靠性，不只看顺风局的命中率，更看它在**拿不准、缺字段、缺能力、相邻槽位冲突**时能不能干净地退回纯文本、去重或自由生成。
5. **与此前 [AVA 数据洞察实验](./ava-genui-insight-poc.md)拼出完整拼图：内容平面 vs 控制平面。**
   两次实验分别站在同一条生成式 UI 链路的互补两侧：

| 对比维度 | AVA 数据洞察实验（前作） | A2UI 决策模型实验（本文） |
| :--- | :--- | :--- |
| **解决的核心问题** | **内容平面：** 数据统计准不准、洞察深不深、图型选得合不合理 | **控制平面：** 要不要画 UI、保留哪些组件、能否复用缓存、能否绕过主模型 |
| **核心发力手段** | 本地确定性画像、高基数熔断、业务语义红线、沙箱实算 | 零输出 Token 批决策、双向图闭包剪枝、5 元组语义指纹缓存、安全弃权与兜底 |
| **实测印证的同一规律** | 不要让主大模型靠概率口算代码能算准的统计事实 | 不要让主大模型靠超长提示词逐字包揽离散路由与模板选择 |
| **3 秒基线下的约束** | 同步前置 LLM 分析会叠加在首渲染前；本地计算仅 ~1.5 ms | 首轮前后串联（`5,569 ms`）同样挤压首屏；缓存命中（`0 ms`）与 0-LLM 直出（`~370 ms`）才能释放预算 |

归根结底，这两次探索共同指向同一个工程原则：**把确定的交给规则与缓存，把离散的选择交给零输出 Token 的低成本决策模型，只把真正需要理解与创造的开放部分留给主大模型——并且永远为概率的不确定性留好安全出口。**
