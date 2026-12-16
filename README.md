<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/header-compact.svg">
    <img src="./assets/header.svg" width="100%" alt="YuXun Wang · AI Agents × Hardware · Keep coding, keep thinking.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/README.en.md"><picture><source media="(max-width: 460px)" srcset="./assets/english-compact.svg"><img src="./assets/english.svg" alt="English"></picture></a>
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md"><picture><source media="(max-width: 460px)" srcset="./assets/prs-compact.svg"><img src="./assets/prs.svg" alt="合并记录"></picture></a>
  <a href="https://blog.csdn.net/kisbad"><picture><source media="(max-width: 460px)" srcset="./assets/blog-compact.svg"><img src="./assets/blog.svg" alt="CSDN"></picture></a>
</p>

我是王宇讯，做**编程智能体**和**硬件设计工具**。我熟悉 **LangChain 和 LangGraph**，用 Python 写 Agent 运行时。

[Agent Console](https://github.com/ichliebewxy/Agent_Console) 已合并我提交的 [35 个 PR](https://github.com/ichliebewxy/Agent_Console/pulls?q=is%3Apr+author%3Awangyuxun6699+is%3Amerged)，涉及工作流恢复、知识库检索和会话管理。<br>
在[这段 50 秒的演示](#user-content-vibehard)里，我用独立开发的 VibeHard 设计了一块双摄核心板，从器件选型一直做到六层 PCB 布线。

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/technologies-compact.svg">
    <img src="./assets/technologies.svg" width="100%" alt="Python · LangChain · LangGraph · FastAPI · Vue.js · TypeScript · C++ · Docker">
  </picture>
</p>

## <img src="./assets/agents.svg" width="29" height="29" align="absmiddle" alt=""> 编程智能体

### [Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain) · 从一次工具调用到任务恢复

我把 Claude Code 这类编程智能体的运行机制拆成了 **17 章**，每章都有能跑的 Python 代码。[第一章](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s01_agent_loop)很短，给 `create_agent` 一个命令行工具就能看到模型执行命令、读回结果，再决定下一步。

[第 16 章的断点恢复](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime)解决了一个很费钱的问题。几个 Agent 并行审查不同模块，汇总意见时出了错，重跑一次就得再付一遍审查费用。为此，我把每次调用的结果写进运行日志。带着原来的 `runId` 续跑时，参数没变的调用可以直接复用结果。

工具执行前，[权限中间件](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission)决定哪些操作要先征得同意。遇到几万字的命令输出，[上下文压缩](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact)会把大段结果存到磁盘，给模型留下路径和预览。到了[目标验收](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s17_goal_loop)，我用一次独立的模型调用检查已有的执行记录，确认测试是否真的通过。

### [Agent Console](https://github.com/ichliebewxy/Agent_Console) · 工具超时以后

工具已经写完文件，回传结果时连接断了，Agent 会不会再写一次？我在 Agent Console 里做了个[故障复现实验](https://github.com/ichliebewxy/Agent_Console/pull/37)。第一次写入成功后模拟超时，重试时故意多插了一次读取。只按调用顺序判断，第二次写入就会被当成新操作。

我给每次工具调用留了一张回执，记下运行编号、步骤、工具名、参数摘要，以及同一轮里这是第几次执行相同操作。重试时即使多了一次读取，也能找到原来的回执。这个实验里，**两轮尝试只写了一次**。如果本来就要连写两次，第二次也会照常执行。

还有一种情况更棘手。日志只记了开始，外部系统到底有没有写成功？这时程序会暂停，等人核实后再决定要不要重试。

我还接入了 [LangChain 会话检查点](https://github.com/ichliebewxy/Agent_Console/pull/42)，让本轮权限和召回的记忆只在调用模型时生效。重做 [Vue 工作台](https://github.com/ichliebewxy/Agent_Console/pull/41)时，我把目录、权限和验收条件放到输入框旁边。手机上点开任务详情，就能看到刚才调用过哪些工具。

### 检索命中了，证据够用吗？

我通过 FastAPI 接口上传了 5 份技术文档，用 [32 道题评测检索效果](https://github.com/ichliebewxy/Agent_Console/pull/39)。有一道题问同名文档什么时候切换版本，还问排障时要检查哪个文件的写权限。Milvus 把版本切换的说明排在第一，前五条里却找不到文件名。只看 Hit@5，这道题已经算命中。

类似的情况出现了三次。纯向量检索在 24 道可答题上全部命中，找齐证据的只有 21 道。我让系统逐条核对引文，缺哪一问就补查哪一问。补查一次后，系统找到了写着 `data/parent_chunks.json` 的那段排障说明。

<p align="center">
  <a href="https://github.com/ichliebewxy/Agent_Console/pull/40"><picture>
    <source media="(max-width: 600px)" srcset="./assets/rag-compact.svg">
    <img src="./assets/rag.svg" width="100%" alt="LangSmith 的 32 题对照实验。两组都答对了 24 道可答题，8 道无答案题中正确拒答从 5 道提升到 8 道。">
  </picture></a>
</p>

在[这组 LangSmith 对照实验](https://github.com/ichliebewxy/Agent_Console/pull/40)里，基线和最终版本都答对了 **24/24** 道可答题。剩下 8 道题，文档里压根没有答案。基线模型有三次先说不知道，接着又猜了一个答案。加上证据核验和按需补检后，正确拒答从 **5/8 提高到 8/8**。

## <img src="./assets/hardware.svg" width="29" height="29" align="absmiddle" alt=""> 硬件开发工具

### [VibeHard](https://ldcx.tech/vibehard)

这段 **50 秒**的演示记录了我用 VibeHard 设计一块双摄核心板的过程。先选主控、内存和电源管理芯片，生成物料清单，再把两路摄像头接到主控。你可以沿着这些连接一路看到原理图和六层 PCB。

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

我最想让你看的是 **00:31 到 00:41** 这十秒。镜头先贴着主控下方的焊盘，能看到信号线怎么从密集的球栅阵列里引出来。接着六层板逐层展开，最后再合回装好元件的 3D 整板。

### [VibeBoard](https://github.com/wangyuxun6699/vibeborad_ts) · 在浏览器里给真板烧录

我把 ESP32-S3、黄山派和 Nordic 开发板的 [USB 固件烧录](https://github.com/wangyuxun6699/vibeborad_ts/pull/1)放在了同一个网页里。给 ESP32-S3 配网时，我希望用户输错密码能当场知道，省得刷完固件、等板子重启，再去翻串口日志。

给开发板[预装兼容的配网固件](https://github.com/wangyuxun6699/vibeborad_ts/pull/4)后，网页就能通过 USB 让板子扫描附近网络。等密码验证通过，板子通过 DHCP 拿到 IP 地址，烧录按钮才会亮起来。我用 Windows 上的 Edge 浏览器接了一块 ESP32-S3，实测了输错密码时的拦截、烧录和重启后联网，后来又接入了[首次烧录后的蓝牙配网和定向 OTA 更新](https://github.com/wangyuxun6699/vibeborad_ts/pull/5)。

## <img src="./assets/merge.svg" width="29" height="29" align="absmiddle" alt=""> 我提交的开源改动

<p align="center">
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md"><picture>
    <source media="(max-width: 600px)" srcset="./assets/merges-compact.svg">
    <img src="./assets/merges.svg" width="100%" alt="8 个公开仓库合并了我提交的 48 个 PR，其中 41 个合入上游。2026 年 6 月至 12 月 15 日每月分别合并 2、8、1、26、0、1、10 个。">
  </picture></a>
</p>

截至 2026 年 12 月 15 日，我有 **48 个 PR** 合入 8 个公开仓库。其中 41 个合入上游项目，7 个合入个人仓库。

- **[OpenBMB / PilotDeck #357](https://github.com/OpenBMB/PilotDeck/pull/357)**　项目放在 D 盘，工作区选择器却一直困在 C 盘的用户目录。我加了盘符列表，也让直接输入 `D:` 的用户能看到目录提示。
- **[TradingAgents-astock #83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)**　有些 DeepSeek 和 MiniMax 模型支持工具调用，却不接受默认的 `tool_choice` 参数。我按模型能力选择结构化输出方式，保留原来的字段约束。另外两次修改分别处理了[新闻工具把概念词当成股票代码](https://github.com/simonlin1212/TradingAgents-astock/pull/75)和[历史决策长期卡在待结算状态](https://github.com/simonlin1212/TradingAgents-astock/pull/84)的问题。
- **[MigoXLab / webqa-agent #145](https://github.com/MigoXLab/webqa-agent/pull/145)**　Flash 引擎在 Windows 上启动失败。先是系统没有 `SIGHUP`，解决后又找不到 MCP 命令。我让程序只注册系统支持的信号，并在创建子进程前解析出实际的 `.cmd` 路径。

[按项目查看全部 48 个 PR](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md) · [查看 GitHub 最新合并记录](https://github.com/search?q=author%3Awangyuxun6699+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests)

## <img src="./assets/writing.svg" width="29" height="29" align="absmiddle" alt=""> 从 C++ 到技术写作

我写 C++ 是从算法竞赛开始的。印象最深的是一次用 BFS 在大矩阵里找最大连通块。后来写 AVL 树，我在纸上反复画 LL、LR、RR、RL 四种旋转，想弄清楚每次旋转后，哪根指针该指向哪里。

我把这段经历写进了[《作为一名普通人，算法到底意味着什么》](https://blog.csdn.net/kisbad/article/details/159437144)。现在调 Agent，我还是会把出错前后的状态摊开看，只不过纸上的树换成了 LangSmith 里的调用记录。下面几篇是我在 [CSDN](https://blog.csdn.net/kisbad) 上写的调试笔记。

[任务中断后怎么继续](https://blog.csdn.net/kisbad/article/details/163353753) · [用 LangSmith 追踪一次调用](https://blog.csdn.net/kisbad/article/details/163474766) · [怎么评测 Agent](https://blog.csdn.net/kisbad/article/details/163605182)
