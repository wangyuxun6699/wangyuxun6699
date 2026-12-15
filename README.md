<picture>
  <source media="(max-width: 600px)" srcset="./assets/header-compact.svg">
  <img src="./assets/header.svg" width="100%" alt="YuXun Wang · AI Agents × Hardware · Keep coding, keep thinking.">
</picture>

<p align="center">
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/README.en.md"><strong>English</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/wangyuxun6699/learn_claude_code_langchain">Agent Harness</a> &nbsp; · &nbsp;
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md">合并记录</a> &nbsp; · &nbsp;
  <a href="https://blog.csdn.net/kisbad">CSDN</a>
</p>

我做**编程智能体**和**硬件设计工具**。熟悉 **LangChain** 和 **LangGraph**，用 Python 写 Agent 运行时，用 FastAPI 和 Vue 构建工作台。

## <img src="./assets/agents.svg" width="26" height="26" align="absmiddle" alt=""> Agent 工程

**[Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain)** · 我用 LangChain 和 LangGraph 把编程智能体拆成了 **17 个可运行的章节**。如果只看三处实现，我推荐从[工具权限](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission)、[上下文压缩](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact)和[工作流断点恢复](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime)开始。

**[Agent Console](https://github.com/ichliebewxy/Agent_Console)** · 我为这个多智能体工作台提交的 [35 个 PR](https://github.com/ichliebewxy/Agent_Console/pulls?q=is%3Apr+author%3Awangyuxun6699+is%3Amerged) 已合并。我接入了 [LangChain 会话检查点](https://github.com/ichliebewxy/Agent_Console/pull/42)，把本轮的工具权限和召回记忆与长期对话历史分开。

> **检索命中了，证据就够了吗？** 在 [Milvus 检索评测](https://github.com/ichliebewxy/Agent_Console/pull/39)里，纯向量检索在 24 道可答题上全部命中，但只有 21 道找齐了证据。我加入引文核验和按需补检后，在[同一组 32 道题](https://github.com/ichliebewxy/Agent_Console/pull/40)上，可答题仍答对 **24/24**，无答案题正确拒答从 **5/8** 提高到 **8/8**。

## <img src="./assets/hardware.svg" width="26" height="26" align="absmiddle" alt=""> VibeHard · AI 硬件设计

我独立开发了 [VibeHard](https://ldcx.tech/vibehard)。这段 **50 秒**的演示从“做一块双摄核心板”开始，展示器件选型、原理图生成、六层 PCB 布局布线和 3D 整板预览。

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

我还做了 [VibeBoard 硬件工作台](https://github.com/wangyuxun6699/vibeborad_ts)，把 [USB 烧录](https://github.com/wangyuxun6699/vibeborad_ts/pull/1)、[蓝牙配网和 OTA 更新](https://github.com/wangyuxun6699/vibeborad_ts/pull/5)串到同一个界面里。

## <img src="./assets/merge.svg" width="26" height="26" align="absmiddle" alt=""> 开源贡献

- **[OpenBMB / PilotDeck #357](https://github.com/OpenBMB/PilotDeck/pull/357)**　让 Windows 用户在创建工作区时可以跨盘选择目录，也能直接输入盘符。
- **[TradingAgents-astock #83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)**　根据模型能力选择结构化输出方式，解决 DeepSeek 和 MiniMax 的工具参数兼容问题。[#75](https://github.com/simonlin1212/TradingAgents-astock/pull/75) 和 [#84](https://github.com/simonlin1212/TradingAgents-astock/pull/84) 还修复了新闻工具误传参数和历史决策长期待结算的问题。
- **[MigoXLab / webqa-agent #145](https://github.com/MigoXLab/webqa-agent/pull/145)**　修复 Windows 上不支持的信号处理和 MCP 子进程启动失败，让 Flash 引擎能正常启动。

[**查看 8 个公开仓库的 48 个已合并 PR →**](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md)　·　[GitHub 实时记录](https://github.com/search?q=author%3Awangyuxun6699+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests)

## <img src="./assets/writing.svg" width="26" height="26" align="absmiddle" alt=""> 技术写作

写 C++ 时，我用 BFS 找矩阵里的最大连通块，在纸上推演 AVL 树的四种旋转。现在我把同样的思路用在 Agent 上。比如，工具已经写完文件，响应却超时了，重试会不会再写一次？我把这个问题做成了[可复现的实验](https://github.com/ichliebewxy/Agent_Console/pull/37)。

[我的 C++ 与算法经历](https://blog.csdn.net/kisbad/article/details/159437144)　·　[用检查点恢复任务](https://blog.csdn.net/kisbad/article/details/163353753)　·　[用 LangSmith 追踪调用](https://blog.csdn.net/kisbad/article/details/163474766)　·　[Agent 评测](https://blog.csdn.net/kisbad/article/details/163605182)
