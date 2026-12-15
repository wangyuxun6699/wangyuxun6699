<picture>
  <source media="(max-width: 600px)" srcset="./assets/header-compact.svg">
  <img src="./assets/header.svg" width="100%" alt="YuXun Wang · AI Agents × Hardware · Keep coding, keep thinking.">
</picture>

<p align="center">
  <a href="https://github.com/wangyuxun6699"><strong>简体中文</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/wangyuxun6699/learn_claude_code_langchain">Agent Harness</a> &nbsp; · &nbsp;
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md">Merged PRs</a> &nbsp; · &nbsp;
  <a href="https://blog.csdn.net/kisbad">CSDN</a>
</p>

I build **coding agents** and **hardware design tools**. I work with **LangChain** and **LangGraph** in Python, and build the interfaces with FastAPI and Vue.

## <img src="./assets/agents.svg" width="26" height="26" align="absmiddle" alt=""> Agent engineering

**[Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain)** · I broke down the runtime of a coding agent into **17 runnable chapters** using LangChain and LangGraph. Three good entry points are [tool permissions](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission), [context compaction](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact) and [resumable workflows](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime).

**[Agent Console](https://github.com/ichliebewxy/Agent_Console)** · My [35 merged PRs](https://github.com/ichliebewxy/Agent_Console/pulls?q=is%3Apr+author%3Awangyuxun6699+is%3Amerged) include [LangChain session checkpoints](https://github.com/ichliebewxy/Agent_Console/pull/42) that keep per-turn permissions and recalled memories out of the saved conversation.

> **What does a retrieval hit miss?** In a [Milvus benchmark](https://github.com/ichliebewxy/Agent_Console/pull/39), vector search returned a relevant passage for all 24 answerable questions, but found all the evidence for only 21. After I added citation checks and targeted follow-up searches, correct abstentions rose from **5/8 to 8/8** while answer accuracy held at **24/24** on the [same 32 questions](https://github.com/ichliebewxy/Agent_Console/pull/40).

## <img src="./assets/hardware.svg" width="26" height="26" align="absmiddle" alt=""> VibeHard · Hardware design

I built [VibeHard](https://ldcx.tech/vibehard) to design hardware from a natural-language brief. This **50-second demo** follows a dual-camera board from part selection and schematics through six-layer PCB layout, routing and 3D inspection.

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

I also built the [VibeBoard workbench](https://github.com/wangyuxun6699/vibeborad_ts) to bring [USB flashing](https://github.com/wangyuxun6699/vibeborad_ts/pull/1), [Bluetooth provisioning and over-the-air updates](https://github.com/wangyuxun6699/vibeborad_ts/pull/5) into one interface.

## <img src="./assets/merge.svg" width="26" height="26" align="absmiddle" alt=""> Merged contributions

- **[OpenBMB / PilotDeck #357](https://github.com/OpenBMB/PilotDeck/pull/357)**　Added drive switching and direct drive-letter input to the Windows workspace picker.
- **[TradingAgents-astock #83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)**　Adapted structured output to DeepSeek and MiniMax tool-calling capabilities. [#75](https://github.com/simonlin1212/TradingAgents-astock/pull/75) and [#84](https://github.com/simonlin1212/TradingAgents-astock/pull/84) fixed invalid news-tool inputs and stuck decision reviews.
- **[MigoXLab / webqa-agent #145](https://github.com/MigoXLab/webqa-agent/pull/145)**　Fixed Flash engine startup on Windows by handling platform-specific signals and resolving MCP executables before launching them.

[**48 merged PRs across 8 public repositories →**](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md)　·　[Live results on GitHub](https://github.com/search?q=author%3Awangyuxun6699+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests)

## <img src="./assets/writing.svg" width="26" height="26" align="absmiddle" alt=""> Writing in Chinese

I remember using BFS in C++ to find the largest connected component in a grid, then sketching all four AVL rotations on paper. That same interest in state led to [an experiment with retries](https://github.com/ichliebewxy/Agent_Console/pull/37). If a tool writes a file and then times out, will the next attempt write it twice?

[My C++ roots](https://blog.csdn.net/kisbad/article/details/159437144) · [Resuming a workflow](https://blog.csdn.net/kisbad/article/details/163353753) · [Debugging with LangSmith](https://blog.csdn.net/kisbad/article/details/163474766) · [Agent evaluations](https://blog.csdn.net/kisbad/article/details/163605182)
