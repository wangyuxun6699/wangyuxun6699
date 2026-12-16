<p>
  <a href="#vibehard"><picture>
    <source media="(max-width: 620px)" srcset="./assets/vibehard-layers-compact.svg">
    <img src="./assets/vibehard-layers.svg" width="100%" alt="YuXun Wang · Coding agents and hardware. The six layers of VibeHard’s 72 × 48 mm dual-camera PCB separate and reassemble. Watch the full demo. Python · C++ · TypeScript · LangChain · LangGraph · FastAPI · Vue.js · Docker">
  </picture></a>
</p>

[中文](https://github.com/wangyuxun6699) · [HGLaser](#hglaser) · [Selected PRs](#selected-merged-pull-requests) · [Merged PRs](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md) · [CSDN](https://blog.csdn.net/kisbad)

I’m YuXun Wang. I build **coding agents, retrieval systems and hardware design tools**. I use Python and **LangChain** to connect models to knowledge bases and MCP tools. With **LangGraph**, I build multi-step workflows that can resume from a checkpoint.

At HGLaser, I cut reranking time from **12.6 to 2.8 seconds** while [improving search](#retrieval-and-evaluation) for an enterprise knowledge base. In [Agent Console](https://github.com/ichliebewxy/Agent_Console), I work on tool timeouts, workflow recovery and missing evidence in search results.

I also built [VibeHard](#vibehard) independently. The **50-second demo** follows a dual-camera board from component selection to six-layer PCB routing.

## HGLaser

**AI Application Engineering Intern** · April to September 2026

### Retrieval and evaluation

I cleaned more than 8,600 technical documents from Confluence, Word and Markdown and helped migrate the index from Chroma to Milvus. Sometimes every top result was a summary. The model knew which document mattered but couldn’t see the instructions inside it. I used document IDs to fetch the corresponding passages from the full text and sent those passages to the reranker.

I assembled an evaluation set of **300 business questions**. Adding `bge-reranker-v2-m3` raised **passage Recall@5 from 94% to 99.3%**. I then reduced the number of candidates per query from 50 to 20. **Reranking time fell from 12.6 to 2.8 seconds**, with recall still **at or above 98%**.

In production, I logged the retrieved passages, stage timings and user feedback together. When someone flagged a bad answer, I could trace where the relevant passage dropped out. I also helped deploy the service on Kubernetes and monitored it with Prometheus and Grafana.

### Self-service analytics for marketing

Which channels worked best for a campaign? Answering that used to take several rounds of requests between teams. I documented how campaign and channel metrics were calculated and integrated the open-source [SQLBot](https://github.com/dataease/SQLBot) project. The marketing team could then ask questions in plain language and see the figures and charts directly.

I also wrote agent skills for gathering source material, choosing topics and drafting WeChat articles, and built a RAGFlow agent to help process engineers select parameters.

## Coding agents

### [Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain) · From one tool to a resumable workflow

I put together **17 runnable chapters** on how coding agents like Claude Code work. In [the first chapter](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s01_agent_loop), I give LangChain’s `create_agent` a single shell tool. You can watch the model run a command, read the result and decide what to do next.

[Chapter 16](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime) tackles an expensive failure. Imagine reviewing several modules in parallel and then combining the findings. If the last step fails, do you pay for all those reviews again? I wrote each completed call to a journal. Resume with the original `runId` and the runtime can reuse results for calls whose inputs haven’t changed.

The [permission middleware](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission) checks whether a tool needs approval before it runs. [Context compaction](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact) can save a long command output to disk and leave a preview and a path in the conversation. In [the goal loop](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s17_goal_loop), a separate model call checks whether the run actually contains evidence that the tests passed.

### [Agent Console](https://github.com/ichliebewxy/Agent_Console) · What happens after a timeout?

A tool saves a file. The connection drops before the reply gets back. If the agent retries, does it write the file twice?

I [tested this](https://github.com/ichliebewxy/Agent_Console/pull/37) by simulating a timeout after the first write. On the retry, I slipped in an extra read. That shifts the call order, so relying on position alone would make the write look new.

I matched each receipt to the run, step, tool and a digest of its normalized arguments. I also kept track of how often the same action occurred within an attempt. The retry produced **one write across two attempts**. A deliberate pair of identical writes in the same attempt still ran twice.

What if the log shows that the write started, but there’s no record of how it ended? The runtime pauses until someone checks the external system.

A crash during a file copy could leave a half-written workspace. I changed [how workspaces are published](https://github.com/ichliebewxy/Agent_Console/pull/16) so each version is built in a separate directory and activated in one atomic step. If the copy fails, the previous version stays intact.

I also added [LangChain session checkpoints](https://github.com/ichliebewxy/Agent_Console/pull/42) and kept temporary permissions and recalled memories out of the saved conversation. For the [Vue redesign](https://github.com/ichliebewxy/Agent_Console/pull/41), I moved the folder, permissions and acceptance criteria next to the prompt. On a phone, you can open a drawer to see which tools ran.

### Agent Console · When a retrieval hit misses half the answer

I wrote [32 questions against five technical documents](https://github.com/ichliebewxy/Agent_Console/pull/39). One asked when a replacement document becomes visible and which file needs write access during troubleshooting. Milvus put the version-switching instructions first. The filename was missing from the top five results. Hit@5 still counted that as a success.

This happened three times. Vector search returned a relevant passage for all 24 answerable questions and all the required evidence for only 21. I added citation checks and a second search for missing evidence. On that particular question, the second pass found `data/parent_chunks.json`.

<p align="center">
  <a href="https://github.com/ichliebewxy/Agent_Console/pull/40"><picture>
    <source media="(max-width: 620px)" srcset="./assets/retrieval-compact-en.svg">
    <img src="./assets/retrieval-en.svg" width="100%" alt="LangSmith evaluation on 32 questions. The baseline missed N01, N07 and N08. Both runs answered 24 of 24 answerable questions correctly. Correct abstentions rose from 5 of 8 to 8 of 8.">
  </picture></a>
</p>

In [this LangSmith comparison](https://github.com/ichliebewxy/Agent_Console/pull/40), the baseline and final version both scored **24/24** on the answerable questions. The other eight had no answer in the documents. Three times, the baseline admitted it didn’t know and then guessed anyway. With evidence checks and targeted retrieval, correct abstentions went from **5/8 to 8/8**.

## Hardware and design tools

### [VibeHard](https://ldcx.tech/vibehard)

This **50-second demo** starts with a brief for a dual-camera board. It follows the design from component selection and the bill of materials through the camera connections, schematics and six-layer PCB layout.

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

Watch the ten seconds from **00:31 to 00:41**. You can follow the traces out from the dense grid of pads under the processor. The six board layers then separate, and you get a 3D view of the assembled board.

### [VibeBoard](https://github.com/wangyuxun6699/vibeborad_ts) · Flashing hardware from the browser

I brought [USB flashing for ESP32-S3, Huangshan and Nordic boards](https://github.com/wangyuxun6699/vibeborad_ts/pull/1) into one workbench. On the ESP32-S3, I wanted people to find out they’d mistyped a Wi-Fi password before flashing firmware, waiting for a reboot and digging through serial logs.

With [compatible provisioning firmware](https://github.com/wangyuxun6699/vibeborad_ts/pull/4), the browser asks the board to scan for nearby Wi-Fi networks over USB. The interface enables flashing once the board has authenticated and obtained an IP address via DHCP. I tested a wrong password, a successful flash and reconnection after reboot in Edge on Windows with a physical ESP32-S3. I later added [Bluetooth provisioning after the first flash and targeted OTA updates](https://github.com/wangyuxun6699/vibeborad_ts/pull/5).

### Urban planning agent

I helped build an agent that turns a written brief into an urban plan. It extracts land uses, road layouts and architectural styles, then generates a proposal that takes floor area ratios, zoning rules and site boundaries into account.

I used QGIS and OpenStreetMap to prepare aerial views and their descriptions, trained SDXL 1.0 on those examples and deployed the service on an internal network with FastAPI. Planners can review each proposal and export it as a PDF or DXF drawing.

## Selected merged pull requests

**Keeping documents searchable during replacement**　[Agent&nbsp;Console&nbsp;#11](https://github.com/ichliebewxy/Agent_Console/pull/11)

If an upload failed halfway through replacing a document, the old copy could disappear from search. I staged the file, its Milvus vectors and its parent chunks under a new version, then switched the active version in SQLite once all three were ready. I injected failures during embedding, vector insertion, parent chunk storage and commit. The old version stayed searchable after each failure. After a successful retry, only the new version appeared in results.

**Preventing lost messages in concurrent chats**　[Agent&nbsp;Console&nbsp;#12](https://github.com/ichliebewxy/Agent_Console/pull/12)

Two requests in the same conversation could read the same history and overwrite each other’s replies. I made each turn acquire a session lock before reading history and hold it until the reply was saved. Other sessions can still run in parallel. I added tests that submit two questions at once and check the order of all four messages for both streamed and regular responses.

**Adapting structured output to DeepSeek and MiniMax**　[TradingAgents-astock&nbsp;#83](https://github.com/simonlin1212/TradingAgents-astock/pull/83)

I compared how the live APIs handled structured output requests from LangChain. DeepSeek V4 and Reasoner accept a tool schema but reject the forced `tool_choice` that LangChain sends by default. I added a model capability table so the client could keep the schema and omit that parameter for those models. For MiniMax M2 models, I kept `tool_choice` and enabled `reasoning_split` to separate reasoning from the final report. The regression tests check the parameters sent to the model.

**Switching drives in the Windows workspace picker**　[OpenBMB&nbsp;/&nbsp;PilotDeck&nbsp;#357](https://github.com/OpenBMB/PilotDeck/pull/357)

The picker opened in the user’s home directory on C with no way to reach a project on D. I added a drive list to the file browser API and made the Up button at a drive root return to that list. When a user types `D:`, the picker adds the missing backslash and suggests folders at the root of that drive.

**Getting browser automation to start on Windows**　[MigoXLab&nbsp;/&nbsp;webqa-agent&nbsp;#145](https://github.com/MigoXLab/webqa-agent/pull/145)

The Flash engine first failed because Windows lacks `SIGHUP`. Once past that, it couldn’t launch `chrome-devtools-mcp`. I limited signal registration and restoration to supported signals and used `shutil.which()` to locate the actual `.cmd` launcher before spawning the subprocess. I added five tests covering signal handling, missing commands and explicit executable paths.

## C++ and writing

I got into C++ through competitive programming. I still remember using BFS in C++ to find the largest connected component in a huge grid. Later, my scratch paper filled up with sketches of the four AVL rotations. I had to work out where each pointer was going before I could change the code.

I wrote about [what competitive programming meant to me](https://blog.csdn.net/kisbad/article/details/159437144). I still work through state changes one step at a time when I debug an agent. These days I follow a LangSmith trace. Here are a few of my debugging notes in Chinese on [CSDN](https://blog.csdn.net/kisbad).

[Resuming interrupted work](https://blog.csdn.net/kisbad/article/details/163353753) · [Reading a LangSmith trace](https://blog.csdn.net/kisbad/article/details/163474766) · [Evaluating an agent](https://blog.csdn.net/kisbad/article/details/163605182)
