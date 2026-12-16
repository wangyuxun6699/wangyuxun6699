<p>
  <a href="#user-content-vibehard"><picture>
    <source media="(max-width: 620px)" srcset="./assets/vibehard-layers-compact.svg">
    <img src="./assets/vibehard-layers.svg" width="100%" alt="王宇讯 · 编程智能体与硬件开发工具。VibeHard 的 72 × 48 mm 双摄核心板逐层展开后合拢。点击观看完整演示。 Python · C++ · TypeScript · LangChain · LangGraph · FastAPI · Vue.js · Docker">
  </picture></a>
</p>

[English](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/README.en.md) · [华工激光](#user-content-华工激光) · [精选 PR](#user-content-代表性开源贡献) · [合并记录](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md) · [CSDN](https://blog.csdn.net/kisbad)

我是王宇讯，做**编程智能体、检索系统和硬件设计工具**。我熟悉 **LangChain 和 LangGraph**，用 Python 把模型接到知识库和 MCP 工具上，让多步任务能在中断后从检查点继续。

在华工激光做[知识库检索与评测](#user-content-知识库检索与评测)时，我把重排耗时从 **12.6 秒降到 2.8 秒**。在 [Agent Console](https://github.com/ichliebewxy/Agent_Console) 里，我主要解决工具超时、工作流恢复和检索证据不全的问题。

我也独立开发了 [VibeHard](#user-content-vibehard)。这段 **50 秒的演示**里，我用它设计了一块双摄核心板，从器件选型一直做到六层 PCB 布线。

## 华工激光

**AI 应用工程师（实习）** · 2026 年 4 月至 9 月

### 知识库检索与评测

我清洗了 8,600 多份 Confluence 页面、Word 文档和 Markdown 文件，参与了从 Chroma 到 Milvus 的迁移。检索时，排在前面的结果有时全是摘要。模型知道该看哪份文档，却看不到具体的操作步骤。我改用文档 ID 找回对应的正文片段，再交给重排模型筛选。

我整理了 **300 道业务问题**做评测。引入 `bge-reranker-v2-m3` 后，文档切片的 **Recall@5 从 94% 提高到 99.3%**。接着我把每次送去重排的候选片段从 50 个减到 20 个。重排耗时从 **12.6 秒降至 2.8 秒**，召回率仍在 **98% 以上**。

上线后，我把每次查询召回的片段、耗时和用户反馈记在一起。有人反馈答案不对时，可以沿着记录查到原文在哪一步被漏掉了。我也参与了服务的 Kubernetes 部署，用 Prometheus 和 Grafana 监控运行状态。

### 市场数据自助查询

市场同事复盘一场活动，想比较不同渠道的效果，往往得找其他团队反复取数。我梳理了营销活动和渠道效果的指标口径，用开源的 [SQLBot](https://github.com/dataease/SQLBot) 搭建了自助查询入口。现在，市场同事可以直接用自然语言提问，查看结果和图表。

我也把资料整理、选题和公众号初稿撰写做成了市场部可以复用的 Skills。另外，我为工艺部门开发了一个接入 RAGFlow 的 Agent，辅助工程师选择工艺参数。

## 编程智能体

### [Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain) · 从一次工具调用到任务恢复

我把 Claude Code 这类编程智能体的运行机制用langchain框架拆成了 **17 章**，每章都有能跑的 Python 代码。[第一章](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s01_agent_loop)很短，给 `create_agent` 一个命令行工具就能看到模型执行命令、读回结果，再决定下一步。

[第 16 章的断点恢复](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime)解决了一个很费钱的问题。几个 Agent 并行审查不同模块，汇总意见时出了错，重跑一次就得再付一遍审查费用。为此，我把每次调用的结果写进运行日志。带着原来的 `runId` 续跑时，参数没变的调用可以直接复用结果。

工具执行前，[权限中间件](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission)决定哪些操作要先征得同意。遇到几万字的命令输出，[上下文压缩](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact)会把大段结果存到磁盘，给模型留下路径和预览。到了[目标验收](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s17_goal_loop)，我用一次独立的模型调用检查已有的执行记录，确认测试是否真的通过。

### [Agent Console](https://github.com/ichliebewxy/Agent_Console) · 工具超时以后

工具已经写完文件，回传结果时连接断了，Agent 会不会再写一次？我在 Agent Console 里做了个[故障复现实验](https://github.com/ichliebewxy/Agent_Console/pull/37)。第一次写入成功后模拟超时，重试时故意多插了一次读取。只按调用顺序判断，第二次写入就会被当成新操作。

我给每次工具调用留了一张回执，记下运行编号、步骤、工具名、参数摘要，以及同一轮里这是第几次执行相同操作。重试时即使多了一次读取，也能找到原来的回执。这个实验里，**两轮尝试只写了一次**。如果本来就要连写两次，第二次也会照常执行。

还有一种情况更棘手。日志只记了开始，外部系统到底有没有写成功？这时程序会暂停，等人核实后再决定要不要重试。

复制文件时程序崩溃，用户可能只拿到半个工作区。我把[工作区提交](https://github.com/ichliebewxy/Agent_Console/pull/16)改成先在独立目录准备完整版本，再原子切换版本指针。即使复制中断，用户也能打开完整的上一版。

我还接入了 [LangChain 会话检查点](https://github.com/ichliebewxy/Agent_Console/pull/42)，让本轮权限和召回的记忆只在调用模型时生效。重做 [Vue 工作台](https://github.com/ichliebewxy/Agent_Console/pull/41)时，我把目录、权限和验收条件放到输入框旁边。手机上点开任务详情，就能看到刚才调用过哪些工具。

### Agent Console · 检索命中了，证据够用吗？

我通过 FastAPI 接口上传了 5 份技术文档，用 [32 道题评测检索效果](https://github.com/ichliebewxy/Agent_Console/pull/39)。有一道题问同名文档什么时候切换版本，还问排障时要检查哪个文件的写权限。Milvus 把版本切换的说明排在第一，前五条里却找不到文件名。只看 Hit@5，这道题已经算命中。

类似的情况出现了三次。纯向量检索在 24 道可答题上全部命中，找齐证据的只有 21 道。我让系统逐条核对引文，缺哪一问就补查哪一问。补查一次后，系统找到了写着 `data/parent_chunks.json` 的那段排障说明。

<p align="center">
  <a href="https://github.com/ichliebewxy/Agent_Console/pull/40"><picture>
    <source media="(max-width: 620px)" srcset="./assets/retrieval-compact.svg">
    <img src="./assets/retrieval.svg" width="100%" alt="LangSmith 的 32 题对照实验。基线误答了 N01、N07、N08。两组均答对 24 道可答题，8 道无答案题中正确拒答从 5 道提高到 8 道。">
  </picture></a>
</p>

在[这组 LangSmith 对照实验](https://github.com/ichliebewxy/Agent_Console/pull/40)里，基线和最终版本都答对了 **24/24** 道可答题。剩下 8 道题，文档里压根没有答案。基线模型有三次先说不知道，接着又猜了一个答案。加上证据核验和按需补检后，正确拒答从 **5/8 提高到 8/8**。

## 硬件与设计工具

### [VibeHard](https://ldcx.tech/vibehard)

这段 **50 秒**的演示记录了我用 VibeHard 设计一块双摄核心板的过程。先选主控、内存和电源管理芯片，生成物料清单，再把两路摄像头接到主控。你可以沿着这些连接一路看到原理图和六层 PCB。

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

我最想让你看的是 **00:31 到 00:41** 这十秒。镜头先贴着主控下方的焊盘，能看到信号线怎么从密集的球栅阵列里引出来。接着六层板逐层展开，最后再合回装好元件的 3D 整板。

### [VibeBoard](https://github.com/wangyuxun6699/vibeborad_ts) · 在浏览器里给真板烧录

我把 ESP32-S3、黄山派和 Nordic 开发板的 [USB 固件烧录](https://github.com/wangyuxun6699/vibeborad_ts/pull/1)放在了同一个网页里。给 ESP32-S3 配网时，我希望用户输错密码能当场知道，省得刷完固件、等板子重启，再去翻串口日志。

给开发板[预装兼容的配网固件](https://github.com/wangyuxun6699/vibeborad_ts/pull/4)后，网页就能通过 USB 让板子扫描附近网络。等密码验证通过，板子通过 DHCP 拿到 IP 地址，烧录按钮才会亮起来。我用 Windows 上的 Edge 浏览器接了一块 ESP32-S3，实测了输错密码时的拦截、烧录和重启后联网，后来又接入了[首次烧录后的蓝牙配网和定向 OTA 更新](https://github.com/wangyuxun6699/vibeborad_ts/pull/5)。

### 城市规划图生成 Agent

我参与开发了一套把自然语言需求转成城市规划图的工具。Agent 从描述里提取功能分区、道路布局和建筑风格，生成方案时还要考虑容积率、控规和用地红线。

我用 QGIS 和 OpenStreetMap 整理城市鸟瞰图和配套文字，用这些图文数据训练 SDXL 1.0，再通过 FastAPI 把服务部署到内网。规划人员可以审核生成的方案，导出 PDF 或 DXF 图纸。

## 代表性开源贡献

**替换知识库文档时，旧版仍可检索**　[Agent&nbsp;Console&nbsp;#11](https://github.com/ichliebewxy/Agent_Console/pull/11)

上传同名文档时，如果向量只写了一半，旧文档还能搜到吗？我给每次上传分配独立的版本号，等原文件、Milvus 向量和父文本块全部写完，才更新 SQLite 里的版本指针。我在生成向量、写入向量、保存父块和提交事务时分别模拟故障，确认失败后旧版仍可检索，重试成功后只会命中新版。

**避免并发请求覆盖聊天记录**　[Agent&nbsp;Console&nbsp;#12](https://github.com/ichliebewxy/Agent_Console/pull/12)

连发两个问题时，两次请求可能读到同一份聊天记录，后一轮写入时就会覆盖前一轮。我让每次请求在读取历史前先拿到会话锁，存完回复再释放。不同会话仍能并行。我给普通和流式接口都加了并发测试，确认两问两答按顺序完整保存。

**适配 DeepSeek 和 MiniMax 的结构化输出**　[TradingAgents-astock&nbsp;#83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)

用真实 API 对照测试时，我发现 DeepSeek V4 和 Reasoner 接受工具定义，却会拒绝 LangChain 用来强制指定工具的 `tool_choice`。我给模型加了能力表，让这两类模型保留输出字段约束，省去强制调用参数。MiniMax M2 系列则保留 `tool_choice`，并启用 `reasoning_split` 分离推理过程和最终报告。

**让 Windows 用户能跨盘选择工作区**　[OpenBMB&nbsp;/&nbsp;PilotDeck&nbsp;#357](https://github.com/OpenBMB/PilotDeck/pull/357)

项目放在 D 盘，选择器却只能从 C 盘的用户目录往下找。我给文件浏览接口加了盘符列表，在任意盘的根目录点“上一级”就能换盘。直接输入 `D:` 时，选择器会自动补上反斜杠，列出 D 盘下的文件夹。

**修复 Windows 上的浏览器自动化启动故障**　[MigoXLab&nbsp;/&nbsp;webqa-agent&nbsp;#145](https://github.com/MigoXLab/webqa-agent/pull/145)

Windows 没有 `SIGHUP`，Flash 引擎注册信号时就会退出。修好后，我又发现它启动不了 `chrome-devtools-mcp`。我让引擎只处理系统支持的信号，并在创建子进程前用 `shutil.which()` 定位 `.cmd` 启动脚本，还补了 5 个测试，覆盖信号注册与恢复、命令缺失和指定绝对路径等情况。

## 从 C++ 到技术写作

我写 C++ 是从算法竞赛开始的。印象最深的是一次用 BFS 在大矩阵里找最大连通块。后来写 AVL 树，我在纸上反复画 LL、LR、RR、RL 四种旋转，想弄清楚每次旋转后，哪根指针该指向哪里。

我把这段经历写进了[《作为一名普通人，算法到底意味着什么》](https://blog.csdn.net/kisbad/article/details/159437144)。现在调 Agent，我还是会把出错前后的状态摊开看，只不过纸上的树换成了 LangSmith 里的调用记录。下面几篇是我在 [CSDN](https://blog.csdn.net/kisbad) 上写的调试笔记。

[任务中断后怎么继续](https://blog.csdn.net/kisbad/article/details/163353753) · [用 LangSmith 追踪一次调用](https://blog.csdn.net/kisbad/article/details/163474766) · [怎么评测 Agent](https://blog.csdn.net/kisbad/article/details/163605182)
