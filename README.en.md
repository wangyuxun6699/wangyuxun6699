<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/header-compact.svg">
    <img src="./assets/header.svg" width="100%" alt="YuXun Wang · AI Agents × Hardware · Keep coding, keep thinking.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/wangyuxun6699"><picture><source media="(max-width: 460px)" srcset="./assets/chinese-compact.svg"><img src="./assets/chinese.svg" alt="简体中文"></picture></a>
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md"><picture><source media="(max-width: 460px)" srcset="./assets/prs-compact.svg"><img src="./assets/prs.svg" alt="Merged PRs"></picture></a>
  <a href="https://blog.csdn.net/kisbad"><picture><source media="(max-width: 460px)" srcset="./assets/blog-compact.svg"><img src="./assets/blog.svg" alt="CSDN"></picture></a>
</p>

I’m YuXun Wang. I build **coding agents** and **hardware design tools**. I use **LangChain and LangGraph** to write agent runtimes in Python, with FastAPI and Vue for the web interface.

[Agent Console](https://github.com/ichliebewxy/Agent_Console) has merged [35 of my PRs](https://github.com/ichliebewxy/Agent_Console/pulls?q=is%3Apr+author%3Awangyuxun6699+is%3Amerged), including work on workflow recovery, document retrieval and session management. I also built [VibeHard](#vibehard) independently. There’s a 50-second demo below that follows the design of a dual-camera board.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/technologies-compact.svg">
    <img src="./assets/technologies.svg" width="100%" alt="Python · LangChain · LangGraph · FastAPI · Vue.js · TypeScript · C++ · Docker">
  </picture>
</p>

## <img src="./assets/agents.svg" width="29" height="29" align="absmiddle" alt=""> Coding agents

### [Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain) · From one tool to a resumable workflow

I put together **17 runnable chapters** on how coding agents like Claude Code work. In [the first chapter](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s01_agent_loop), I give LangChain’s `create_agent` a single shell tool. You can watch the model run a command, read the result and decide what to do next.

[Chapter 16](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime) tackles an expensive failure. Imagine reviewing several modules in parallel and then combining the findings. If the last step fails, do you pay for all those reviews again? I wrote each completed call to a journal. Resume with the original `runId` and the runtime can reuse results for calls whose inputs haven’t changed.

The [permission middleware](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission) checks whether a tool needs approval before it runs. [Context compaction](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact) can save a long command output to disk and leave a preview and a path in the conversation. In [the goal loop](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s17_goal_loop), a separate model call checks whether the run actually contains evidence that the tests passed.

### [Agent Console](https://github.com/ichliebewxy/Agent_Console) · What happens after a timeout?

A tool saves a file. The connection drops before the reply gets back. If the agent retries, does it write the file twice?

I [tested this](https://github.com/ichliebewxy/Agent_Console/pull/37) by simulating a timeout after the first write. On the retry, I slipped in an extra read. That shifts the call order, so relying on position alone would make the write look new.

I matched each receipt to the run, step, tool and a digest of its normalized arguments. I also kept track of how often the same action occurred within an attempt. The retry produced **one write across two attempts**. A deliberate pair of identical writes in the same attempt still ran twice.

What if the log shows that the write started, but there’s no record of how it ended? The runtime pauses until someone checks the external system.

I also added [LangChain session checkpoints](https://github.com/ichliebewxy/Agent_Console/pull/42) and kept temporary permissions and recalled memories out of the saved conversation. For the [Vue redesign](https://github.com/ichliebewxy/Agent_Console/pull/41), I moved the folder, permissions and acceptance criteria next to the prompt. On a phone, you can open a drawer to see which tools ran.

### When a retrieval hit misses half the answer

I wrote [32 questions against five technical documents](https://github.com/ichliebewxy/Agent_Console/pull/39). One asked when a replacement document becomes visible and which file needs write access during troubleshooting. Milvus put the version-switching instructions first. The filename was missing from the top five results. Hit@5 still counted that as a success.

This happened three times. Vector search returned a relevant passage for all 24 answerable questions and all the required evidence for only 21. I added citation checks and a second search for missing evidence. On that particular question, the second pass found `data/parent_chunks.json`.

<p align="center">
  <a href="https://github.com/ichliebewxy/Agent_Console/pull/40"><picture>
    <source media="(max-width: 600px)" srcset="./assets/rag-compact.svg">
    <img src="./assets/rag.svg" width="100%" alt="LangSmith evaluation on 32 questions. Both runs answered 24 of 24 correctly. Correct abstentions rose from 5 of 8 to 8 of 8.">
  </picture></a>
</p>

In [this LangSmith comparison](https://github.com/ichliebewxy/Agent_Console/pull/40), the baseline and final version both scored **24/24** on the answerable questions. The other eight had no answer in the documents. Three times, the baseline admitted it didn’t know and then guessed anyway. With evidence checks and targeted retrieval, correct abstentions went from **5/8 to 8/8**.

## <img src="./assets/hardware.svg" width="29" height="29" align="absmiddle" alt=""> Hardware development tools

### [VibeHard](https://ldcx.tech/vibehard)

This **50-second demo** starts with a brief for a dual-camera board. It follows the design from component selection and the bill of materials through the camera connections, schematics and six-layer PCB layout.

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

Watch the ten seconds from **00:31 to 00:41**. You can follow the traces out from the dense grid of pads under the processor. The six board layers then separate, and you get a 3D view of the assembled board.

### [VibeBoard](https://github.com/wangyuxun6699/vibeborad_ts) · Flashing hardware from the browser

I brought [USB flashing for ESP32-S3, Huangshan and Nordic boards](https://github.com/wangyuxun6699/vibeborad_ts/pull/1) into one workbench. On the ESP32-S3, I wanted people to find out they’d mistyped a Wi-Fi password before flashing firmware, waiting for a reboot and digging through serial logs.

With [compatible provisioning firmware](https://github.com/wangyuxun6699/vibeborad_ts/pull/4), the browser asks the board to scan for nearby Wi-Fi networks over USB. The interface enables flashing once the board has authenticated and obtained an IP address via DHCP. I tested a wrong password, a successful flash and reconnection after reboot in Edge on Windows with a physical ESP32-S3. I later added [Bluetooth provisioning after the first flash and targeted OTA updates](https://github.com/wangyuxun6699/vibeborad_ts/pull/5).

## <img src="./assets/merge.svg" width="29" height="29" align="absmiddle" alt=""> Open source contributions

<p align="center">
  <a href="https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md"><picture>
    <source media="(max-width: 600px)" srcset="./assets/merges-compact.svg">
    <img src="./assets/merges.svg" width="100%" alt="48 merged PRs across 8 public repositories, including 41 upstream. Monthly totals from June to 15 December 2026 were 2, 8, 1, 26, 0, 1, 10.">
  </picture></a>
</p>

As of December 15, 2026, **48 of my pull requests** had merged across eight public repositories. Of those, 41 went upstream and seven went into my own repositories.

- **[OpenBMB / PilotDeck #357](https://github.com/OpenBMB/PilotDeck/pull/357)** A project could be on drive D while the workspace picker was stuck in the user directory on C. I added a drive list and directory suggestions for people who type `D:` directly.
- **[TradingAgents-astock #83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)** Some DeepSeek and MiniMax models accepted tools but rejected the default `tool_choice` argument. I made structured output depend on model capabilities while keeping the schema intact. Two other patches addressed [a news tool receiving a keyword instead of a stock code](https://github.com/simonlin1212/TradingAgents-astock/pull/75) and [decision reviews stuck in a pending state](https://github.com/simonlin1212/TradingAgents-astock/pull/84).
- **[MigoXLab / webqa-agent #145](https://github.com/MigoXLab/webqa-agent/pull/145)** The Flash engine failed on Windows because `SIGHUP` was missing. Once past that, the MCP command couldn’t be found. I registered only supported signals and resolved the actual `.cmd` path before starting the subprocess.

[Browse all 48 pull requests by project](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md) · [Live results on GitHub](https://github.com/search?q=author%3Awangyuxun6699+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests)

## <img src="./assets/writing.svg" width="29" height="29" align="absmiddle" alt=""> C++ and writing

I got into C++ through competitive programming. I still remember using BFS in C++ to find the largest connected component in a huge grid. Later, my scratch paper filled up with sketches of the four AVL rotations. I had to work out where each pointer was going before I could change the code.

I wrote about [what competitive programming meant to me](https://blog.csdn.net/kisbad/article/details/159437144). I still work through state changes one step at a time when I debug an agent. These days I follow a LangSmith trace. Here are a few of my debugging notes in Chinese on [CSDN](https://blog.csdn.net/kisbad).

[Resuming interrupted work](https://blog.csdn.net/kisbad/article/details/163353753) · [Reading a LangSmith trace](https://blog.csdn.net/kisbad/article/details/163474766) · [Evaluating an agent](https://blog.csdn.net/kisbad/article/details/163605182)
