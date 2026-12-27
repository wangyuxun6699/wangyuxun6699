<h1 align="center">王宇讯 · AI Agent&nbsp;Engineer</h1>
<p align="center"><strong>Coding&nbsp;Agent · Agent&nbsp;Runtime · Agent&nbsp;Evaluation</strong></p>

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/agent-banner-still.png">
  <img src="./assets/agent-banner.svg" width="100%" alt="编程智能体在电脑前眨眼、交替敲键，终端依次显示 agent() 和 eval()，两侧金色电路流动发光">
</picture>
</p>

<p align="center">
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/README.en.md"><strong>English</strong></a> · <a href="#user-content-agent-console">Console</a> · <a href="#user-content-coding-agent-harness">Harness</a> · <a href="#user-content-上海蔚来汽车有限公司">蔚来</a> · <a href="#user-content-精选开源贡献">PR</a> · <a href="#user-content-vibehard">硬件</a>
</p>

**写入成功，回传超时。Agent 该重试吗？**<br>
我目前在蔚来做大模型应用开发实习，参与企业知识检索与数据治理。我也用 Python、LangChain 和 LangGraph 开发编程智能体，关注任务恢复与交付验收。正在寻找 AI Agent 工程师岗位，欢迎在 [CSDN](https://blog.csdn.net/kisbad) 交流。

- [超时重试](https://github.com/ichliebewxy/Agent_Console/blob/main/docs/agent-review/probe_retry.py)　重试时插入一次读取，**两次尝试只触发一次模拟写入**。
- [执行策略](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/live_results.json)　24 个合成短任务，直接执行正确交付 **22 个**，规划工作流 **20 个**。
- [蔚来](#user-content-上海蔚来汽车有限公司)　测试中，检索 P95 **从 4.2 秒降至 3.1 秒**，字段映射 Top-1 命中率**从 76% 提升到 88%**。
- [华工激光](#user-content-华工激光)　候选从 50 减到 20，**重排耗时从 12.6 秒降至 2.8 秒**，Recall@5 ≥ 98%。

## [Agent Console](https://github.com/ichliebewxy/Agent_Console)

这是我开发的多智能体与 RAG 工作台。我实现了[工具回执、工作流恢复和交付验收](https://github.com/ichliebewxy/Agent_Console/pull/37)，也参与了会话记忆和检索评测。

### 重试时，怎样认出同一次写入？

我让工具先写入并保存成功回执，再模拟超时。第二次尝试多读了一次文件，写操作从第一位变成了第二位。按调用顺序查，原来的回执就对不上了。

我用运行编号、步骤、工具名和规范化参数摘要识别动作，再数**这个动作在本次尝试中出现了几次**。读操作每次都执行，写操作匹配到成功回执就返回旧结果。同一轮有意连写两次，第二次仍会执行。

> **只有开始记录时，先停下来。** 我让工作流等人核对外部状态，确认未写入后才能从当前检查点重试。换了参数、另起运行或下游不支持幂等键，仍有重复写入的风险。

[回执匹配](https://github.com/ichliebewxy/Agent_Console/blob/b86f5a55515883df8f500826cf6790ec41d8c600/backend/tool_instrumentation.py#L88-L181) · [回归测试](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_tool_replay.py) · [离线复现](https://github.com/ichliebewxy/Agent_Console/blob/main/docs/agent-review/probe_retry.py) · [运行说明](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/README.md#先看一条失败的任务)

### 短任务值得先规划吗？

我用同一个 `deepseek-flash` 模型，给两条路径各跑一遍相同的 24 个合成任务。模型报告完成后，我另行下载文件，按内容判分。

<p>
<a href="https://github.com/ichliebewxy/Agent_Console/blob/main/evals/live_results.json"><picture>
  <source media="(max-width: 700px)" srcset="./assets/routes-compact.svg">
  <img src="./assets/routes.svg" width="100%" alt="直接执行与规划工作流对比。正确交付 22/24 和 20/24，/chat 延迟 P50 为 1.51 秒和 10.70 秒，实际模型请求 48 次和 170 次。">
</picture></a>
</p>

工作流增加了规划和反思环节，在这组短任务上更慢，还多错了两题。需要跨步骤恢复的长任务得单独测。

<details>
<summary>实验口径与失败样本 · 为什么 171 次回调只发出 170 次请求？</summary>

两组都只用一个文件写入工具，执行 10 个文本、7 个表格和 7 个组合任务。`/chat` 耗时含失败请求，不含下载。P50 按耗时从低到高取第 12 个值。`26-bundle` 的第 11 次回调触发了请求上限，没有发往模型。

两组都在 `05-file` 和 `08-file` 上失败。工作流在 `11-table` 和 `15-table` 上交付的表格内容也有误。单次小样本无法说明线上成功率。

[任务集](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/agent_cases.json) · [判分代码](https://github.com/ichliebewxy/Agent_Console/blob/b86f5a55515883df8f500826cf6790ec41d8c600/evals/delivery_scoring.py#L116-L145) · [实验记录](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/README.md#真实模型配对试验)

</details>

<details>
<summary>文件交付前检查什么？中断后怎样恢复？</summary>

- **验收。** 我按任务检查文件、表格列和测试退出码。缺文件就暂停，等用户决定如何重做。[交付演示](https://github.com/ichliebewxy/Agent_Console/blob/main/docs/agent-review/demo_delivery.py) · [验收测试](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_delivery_acceptance.py)
- **恢复。** 从当前检查点继续，或从旧检查点分叉，保留原下载链接。我把[工作区提交](https://github.com/ichliebewxy/Agent_Console/pull/16)改为先在独立目录备齐文件，再原子切换版本指针。复制中断，上一版依然完整。[检查点测试](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_checkpoint_service.py)
- **权限。** 开启审批后，MCP 工具须等用户确认，超时或拒绝就停止。Docker 隔离模式为每条命令复制托管工作区快照，容器里的临时写入随容器丢弃。[审批测试](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_tool_approvals.py) · [隔离验证](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/ISOLATION.md)

</details>

<details>
<summary>会话要记住什么？哪些信息只在本轮有效？</summary>

我为普通对话接入了 [LangChain 会话检查点](https://github.com/ichliebewxy/Agent_Console/pull/42)。同一用户的同一会话能衔接普通和流式请求。本轮目录、权限、Skills 和 mem0 召回结果只在调用模型时注入。流式回复中断时，半截回答不会进入下一轮历史。[会话测试](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_chat_sessions.py) · [记忆评测](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/MEMORY.md)

我还在 [Vue 工作台改版](https://github.com/ichliebewxy/Agent_Console/pull/41)中把目录、权限和验收条件移到输入框旁，在手机上点开任务详情就能查工具调用。该 PR 合入了 `rag-answer-abstention` 分支。

</details>

<details>
<summary>检索命中了，证据够吗？一次漏检与三次错误作答</summary>

**检索实验。** 我通过 FastAPI 上传 5 份技术文档，在 Milvus 上用 32 道开发回归题比较检索策略。[LangSmith 记录](https://github.com/ichliebewxy/Agent_Console/pull/39)中，三组在 24 道可答题上的 Hit@5 都是 24/24。前五条里找齐全部证据的题数，纯向量是 **21**，混合检索是 **22**，再合并父块是 **23**。[逐题排名](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/manuals/RANKS.md)

剩下的 M04 既问同名文档何时切换版本，也问排障时哪个文件需要写权限。第一条结果答对了前半问。备份清单里虽有文件名，却无法证明要检查写权限。我把问题拆开补检，才找到了明确要求检查 `data/parent_chunks.json` 可写性的原文。

**最终回答实验。** 在相同题集上，基线和加入引文核验、按需补检的版本都答对了 **24/24** 道可答题。自动裁判把基线的 8 道无答案题全判为正确拒答。独立 AI 复核发现，N01、N07 和 N08 先说证据不足，随后仍给出猜测。按复核口径，正确拒答从 **5/8 提高到 8/8**。

<p>
<a href="https://github.com/ichliebewxy/Agent_Console/pull/40"><picture>
  <source media="(max-width: 620px)" srcset="./assets/retrieval-compact.svg">
  <img src="./assets/retrieval.svg" width="100%" alt="复核后基线通过 29/32，错在 N01、N07 和 N08。加入证据核验和补检后通过 32/32。">
</picture></a>
</p>

两次实验样本都小，没有独立留出集。[#40](https://github.com/ichliebewxy/Agent_Console/pull/40) 合入 `langsmith-rag-evaluation`，当前 `main` 未包含这套回答实验。[固定版本报告](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/evals/ANSWERS.md) · [补检逻辑](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/backend/kb_turn.py#L15-L26) · [补检测试](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/backend/tests/test_kb_followup.py) · [复核明细](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/evals/manuals/answer_reviews.json)

</details>

<details>
<summary>文档替换、并发消息和提示词变更，分别怎么验证？</summary>

- [文档替换](https://github.com/ichliebewxy/Agent_Console/pull/11)　替换同名文档时，等文件、Milvus 向量和父块全部就绪再切换 SQLite 版本指针。四处故障注入都能搜到旧版，成功重试后只命中新版。
- [并发消息](https://github.com/ichliebewxy/Agent_Console/pull/12)　同一会话在读历史前加锁，保存回复后释放。普通和流式并发测试都保住了两问两答的顺序，不同会话仍能并行。
- [GEPA 提示词优化](https://github.com/ichliebewxy/Agent_Console/pull/43)　我把 32 道题分成 16 道训练题、8 道验证题和 8 道留出题。只有验证集准确率提高、留出集准确率没有下降且原规则未变，才允许手动启用新的片段判分提示词。[使用说明与示例](https://github.com/ichliebewxy/Agent_Console/pull/44)

</details>

## [Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain)

我沿用 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) 的章节结构，用 Python 重构了 **17 章**可运行示例。LangChain 提供模型、工具和中间件接口，LangGraph 驱动模型与工具之间的循环，传递每一步的消息状态。

[Agent Loop](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s01_agent_loop) → 工具调用 → [权限](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission) → [上下文](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact) → 子智能体 → 记忆 → [工作流恢复](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime) → [目标验收](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s17_goal_loop)

- [第 16 章 · 无密钥演示](https://github.com/wangyuxun6699/learn_claude_code_langchain/blob/f003bda35ff5ba51200b6bd6801df1dfe8eb0dc5/s16_workflow_runtime/code.py#L511-L525)　并行审查后汇总失败，还要把审查费再付一遍吗？用原 `runId` 续跑，输入没变的调用能复用日志里的结果。无密钥演示首次调用 **9 次**，续跑新增 **0 次**。
- [第 17 章 · 独立验收](https://github.com/wangyuxun6699/learn_claude_code_langchain/blob/f003bda35ff5ba51200b6bd6801df1dfe8eb0dc5/s17_goal_loop/code.py#L232-L260)　模型停止调用工具时，另一次模型调用会检查测试输出和退出码。光说“修好了”还不够。

<details>
<summary>从第一条命令到恢复演示</summary>

第 1 章只给 `create_agent` 一个命令行工具。模型执行命令，读回结果，再决定下一步。第 3 章用权限中间件拦下需要确认的操作。到第 8 章，遇到几万字的命令输出，我把原文落盘，只在上下文里留下文件路径和预览。

在仓库根目录安装[依赖](https://github.com/wangyuxun6699/learn_claude_code_langchain/blob/main/requirements.txt)后运行第 16 章。比较两次运行的 `agents` 计数和日志中的缓存命中记录。

`python -m s16_workflow_runtime.code demo`

</details>

## 上海蔚来汽车有限公司

**大模型应用开发实习生**　2026 年 10 月至今

我参与开发企业知识管理与数据治理平台。业务人员可以用自然语言检索文档、查询数据，也可以让 Agent 找到业务表，把字段映射到本体。涉及修改时，Agent 先提交提案，由人审核后再写入。

- **知识检索。** 我搭建了多模态文档处理和 LightRAG 检索流程。先在 Milvus 中按来源过滤、分页取回指定文档范围内的候选，再用 RRF 融合 BM25 与向量召回结果，最后重排。在 150 条测试查询中，检索阶段的 **P95 从 4.2 秒降至 3.1 秒**，降低约 26%。
- **字段映射。** 我让 Agent 在 DataSight 中搜表、导入字段，先用规则筛选候选，再由大模型排序。模型异常时回退到规则排序，同时检查类型和语义冲突、主键非空和唯一性。在 200 条人工标注样本上，与纯规则排序相比，**Top-1 命中率从 76% 提升到 88%**，提高了 12 个百分点。

<details>
<summary>旧 Worker 恢复后，怎样防止它覆盖新结果？</summary>

我把 API、Pipeline 和 Query/MCP 放在不同的运行时里，保留模块化单体的代码结构。任务先经过并发准入检查，Worker 用 PostgreSQL 的 `SKIP LOCKED` 认领任务，通过心跳续租。租约过期后，其他 Worker 可以接管。

旧 Worker 仍可能带着迟到的结果回来。提交时，我在同一个事务里校验租约和 Fence Token，只有当前持有者能写入结果。

</details>

<details>
<summary>建模 Agent 能查什么，谁来批准修改？</summary>

平台支持 NL2SQL 和 NL2Cypher。我用本体视图限定可查询的范围，检查 Cypher 语法树（AST），再用 `EXPLAIN` 检查执行计划。

我基于 OW 和 pi Runtime 开发多轮建模 Agent，按需加载 Skill。业务凭据与模型隔离，由 `ToolExecutor` 核对用户委托、工具白名单、空间和本体权限。提案还要通过依赖检查、版本校验和人工审核才能写入本体。

</details>

<details>
<summary>工具写入后断线，Agent 从哪里继续？</summary>

我记录每次引用的文档和代码版本，通过 SSE 同步进度，用快照和检查点恢复已确认的上下文。并发更新由乐观锁控制，同一调用通过调用 ID 和参数指纹匹配已有回执。

如果写入结果未知，Agent 会暂停重放。能用幂等键核对的先对账，仍无法确定的交给人工确认。

</details>

## 华工激光

**AI 应用工程师（实习）**　2026 年 4 月至 9 月

检索结果有时全是摘要，模型知道该看哪份文档，却找不到操作步骤。我清洗了 **8,600 多份** Confluence 页面、Word 和 Markdown 文档，参与了从 Chroma 到 Milvus 的迁移，再按文档 ID 取回正文片段做重排。

我整理了 **300 道业务题**做内部评测。引入 `bge-reranker-v2-m3` 后，片段 Recall@5 从 **94% 提升到 99.3%**。随后我逐步缩减候选集，单独测量重排阶段的耗时。

<details>
<summary>上线追踪、市场自助查询与工艺参数选择</summary>

**上线追踪。** 我把召回片段、分段耗时和用户反馈关联到同一次查询。遇到错答，可以回查原文在哪一步被漏掉。我参与了 Kubernetes 部署，用 Prometheus 和 Grafana 监控服务。

**市场自助查询。** 复盘一场活动时，市场同事过去要跨团队反复取数。我梳理活动与渠道效果的指标口径，接入开源 [SQLBot](https://github.com/dataease/SQLBot)，让同事直接用自然语言提问、查看数据和图表。

**部门工具。** 我把资料整理、选题和公众号初稿撰写做成可复用的 Skills，还为工艺部门开发了接入 RAGFlow 的 Agent，辅助工程师选择工艺参数。

</details>

## 精选开源贡献

我提交的 **14 个 PR** 已在 **6 个开源仓库**合并，其中包括以下改动。

- [octog&nbsp;#81](https://github.com/octog/octog/pull/81)　我修复了子任务 ID 冲突和租约计时问题。崩溃恢复时，任务状态、恢复事件与 Outbox 消息在同一事务里提交，任一步失败就整体回滚。
- [octog&nbsp;#82](https://github.com/octog/octog/pull/82)　我让就绪探测最多读取一条任务记录，把监控聚合交给 SQLite。在 10 万条任务的本地测试库上，`/readyz` 响应耗时中位数为 **0.56 毫秒**。
- [TradingAgents-astock&nbsp;#83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)　我用真实 API 排查结构化输出失败，按模型能力分派参数，并用回归测试核对请求。
- [PilotDeck&nbsp;#357](https://github.com/OpenBMB/PilotDeck/pull/357)　工作区选择器困在 C 盘。我加了盘符列表，手动核对盘符跳转和路径补全。
- [webqa-agent&nbsp;#145](https://github.com/MigoXLab/webqa-agent/pull/145)　修复 Windows 下的信号注册和 MCP 启动，补了 5 个测试。

<details>
<summary>模型请求参数与 Windows 兼容性细节</summary>

**TradingAgents-astock。** DeepSeek V4 和 Reasoner 接受工具定义，却拒绝 LangChain 强制指定工具的 `tool_choice`。我保留字段约束，省去强制调用参数。MiniMax M2 系列保留 `tool_choice`，用 `reasoning_split` 分开推理过程和最终报告。

**OpenBMB / PilotDeck。** 文件浏览接口列出可访问的盘符，在根目录点“上一级”就能换盘。输入 `D:` 时自动补上反斜杠，列出 D 盘目录。

**MigoXLab / webqa-agent。** Windows 没有 `SIGHUP`，Flash 引擎一启动就退出。我让它只注册和恢复可用信号，再通过 `shutil.which()` 找到 `chrome-devtools-mcp` 的 `.cmd` 启动脚本。测试也覆盖命令缺失和指定绝对路径。

</details>

[按项目查看全部合并记录 →](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md)

## [VibeHard](https://ldcx.tech/vibehard)

我独立开发了这套硬件设计工具，已有 **50+ 人**使用。我用它设计了一块 **72 × 48 mm 双摄核心板**。从主控、内存和电源管理芯片选型，到物料清单、双摄连接、原理图和六层 PCB 布线，都能在[完整演示](https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030)里看到。

<p>
<a href="https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030"><picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 620px)" srcset="./assets/vibehard-layers-compact-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/vibehard-layers-still.svg">
  <source media="(max-width: 620px)" srcset="./assets/vibehard-layers-compact.svg">
  <img src="./assets/vibehard-layers.svg" width="100%" alt="VibeHard 双摄核心板的六层 PCB 逐层展开再合拢。点击播放 50 秒演示。Python、C++、TypeScript、LangChain、LangGraph、FastAPI、Vue.js 和 Docker。">
</picture></a>
</p>

**50 秒演示 · 00:31–00:41**　看信号线怎样从主控下方密集的 BGA 焊盘引出，再看六层板展开、合回装好元件的 3D 整板。

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

### [VibeBoard](https://github.com/wangyuxun6699/vibeborad_ts)

我把 ESP32-S3、黄山派和 Nordic 开发板的 [USB 烧录](https://github.com/wangyuxun6699/vibeborad_ts/pull/1)放进同一个网页。在 Windows Edge 上，我用一块 **ESP32-S3 真板**验证了错密码拦截、烧录和重启后联网。

<details>
<summary>怎样在刷机前发现 Wi-Fi 密码输错了？</summary>

以前要刷完固件、等板子重启，再翻串口日志。现在先[预装兼容的配网固件](https://github.com/wangyuxun6699/vibeborad_ts/pull/4)，网页通过 USB 让板子扫描附近网络，密码验证通过并由 DHCP 分配 IP 后，烧录按钮才亮起。后来我又接入了[首次烧录后的 BluFi 蓝牙配网和定向 OTA 更新](https://github.com/wangyuxun6699/vibeborad_ts/pull/5)。

</details>

## 技术写作与其他经历

我的 Agent 调试笔记写在 [CSDN](https://blog.csdn.net/kisbad)。

[任务中断后怎么继续](https://blog.csdn.net/kisbad/article/details/163353753) · [用 LangSmith 追踪一次调用](https://blog.csdn.net/kisbad/article/details/163474766) · [怎么评测 Agent](https://blog.csdn.net/kisbad/article/details/163605182)

<details>
<summary>从 C++ 算法竞赛到 Agent 调试</summary>

我写 C++ 是从算法竞赛开始的。印象最深的是用 BFS 在大矩阵里找最大连通块。后来学 AVL 树，我反复画出 LL、LR、RR、RL 四种旋转，逐根核对指针的去向。现在调 Agent，我还是会把出错前后的状态摊开看，纸上的树换成了 LangSmith 里的调用记录。

[《作为一名普通人，算法到底意味着什么》](https://blog.csdn.net/kisbad/article/details/159437144)

</details>

<details>
<summary>城市规划图生成 Agent</summary>

我参与开发了一套从自然语言生成城市规划图的工具。Agent 从描述里提取功能分区、道路布局和建筑风格，生成时考虑容积率、控规和用地红线。

我用 QGIS 和 OpenStreetMap 整理城市鸟瞰图和配套文字，用这些图文数据训练 SDXL 1.0，再通过 FastAPI 把服务部署到内网。规划人员可以审核方案并导出 PDF 或 DXF 图纸。

</details>
