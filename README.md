<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="./assets/header-compact.svg">
  <img src="./assets/header.svg" width="100%" alt="YuXun Wang · AI Agents × Hardware · Keep coding, keep thinking.">
</picture>
</p>

<p align="center">
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/README.en.md"><strong>English</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md">合并记录</a> &nbsp;·&nbsp;
  <a href="https://blog.csdn.net/kisbad">CSDN</a>
</p>

我做**编程智能体**和**硬件设计工具**。熟悉 **LangChain** 和 **LangGraph**，用 Python 写 Agent 运行时，用 FastAPI 和 Vue 构建[交互式工作台](https://github.com/ichliebewxy/Agent_Console/pull/41)。

## <img src="./assets/agents.svg" width="26" height="26" align="absmiddle" alt=""> Agent 工程

**[Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain)** · 我把编程智能体的运行机制拆成 **17 章**，每章都有可运行的 Python 实现。推荐从[工具权限](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission)、[上下文压缩](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact)和[工作流断点恢复](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime)开始。

**[Agent Console](https://github.com/ichliebewxy/Agent_Console)** · 这个多智能体工作台已合并我提交的 [35 个 PR](https://github.com/ichliebewxy/Agent_Console/pulls?q=is%3Apr+author%3Awangyuxun6699+is%3Amerged)。我接入了 [LangChain 会话检查点](https://github.com/ichliebewxy/Agent_Console/pull/42)。每轮调用时才注入权限和召回的记忆，临时信息不会写入对话历史。

> **检索命中了，证据就够了吗？** 在 [Milvus 检索评测](https://github.com/ichliebewxy/Agent_Console/pull/39)中，24 道可答题的前五条结果里都有相关片段，但只有 21 道找齐了证据。我加入引文核验和按需补检后，在[同一组 32 道题](https://github.com/ichliebewxy/Agent_Console/pull/40)上，可答题仍答对 **24/24**，无答案题的正确拒答数从 **5/8** 提高到 **8/8**。

## <img src="./assets/hardware.svg" width="26" height="26" align="absmiddle" alt=""> VibeHard · AI 硬件设计

我独立开发了 [VibeHard](https://ldcx.tech/vibehard)。视频用 **50 秒**演示双摄核心板的器件选型、原理图生成、六层 PCB 布局布线与 3D 预览。

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

我还做了 [VibeBoard 硬件工作台](https://github.com/wangyuxun6699/vibeborad_ts)，把 [USB 烧录](https://github.com/wangyuxun6699/vibeborad_ts/pull/1)、[蓝牙配网和 OTA 更新](https://github.com/wangyuxun6699/vibeborad_ts/pull/5)串到同一个界面里。

## <img src="./assets/merge.svg" width="26" height="26" align="absmiddle" alt=""> 开源贡献

- **[OpenBMB / PilotDeck #357](https://github.com/OpenBMB/PilotDeck/pull/357)**　让 Windows 用户在创建工作区时可以跨盘选择目录，也能直接输入盘符。
- **[TradingAgents-astock #83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)**　根据模型能力选择结构化输出方式，适配 DeepSeek 和 MiniMax。[#75](https://github.com/simonlin1212/TradingAgents-astock/pull/75) 和 [#84](https://github.com/simonlin1212/TradingAgents-astock/pull/84) 还修复了新闻工具误传参数和历史决策长期待结算的问题。
- **[MigoXLab / webqa-agent #145](https://github.com/MigoXLab/webqa-agent/pull/145)**　修复 Flash 引擎在 Windows 上的启动故障，处理信号兼容和 MCP 可执行文件路径问题。

[**48 个已合并 PR · 8 个仓库 →**](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md) · [实时查询](https://github.com/search?q=author%3Awangyuxun6699+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests)

## <img src="./assets/writing.svg" width="26" height="26" align="absmiddle" alt=""> 技术写作

[我的 C++ 之路](https://blog.csdn.net/kisbad/article/details/159437144)从算法竞赛开始。那时我用 BFS 找矩阵里的最大连通块，在纸上推演 AVL 树的四种旋转。现在我追踪 Agent 执行任务时的状态变化。工具写入后超时，重试会不会重复写入？在[这次模拟实验](https://github.com/ichliebewxy/Agent_Console/pull/37)里，工具执行了两轮，只写入一次。

[断点恢复](https://blog.csdn.net/kisbad/article/details/163353753) · [LangSmith 追踪](https://blog.csdn.net/kisbad/article/details/163474766) · [Agent 评测](https://blog.csdn.net/kisbad/article/details/163605182)
