<h1 align="center">王宇讯 · AI Agent&nbsp;Engineer</h1>
<p align="center"><strong>Coding&nbsp;Agent · Agent&nbsp;Runtime · Agent&nbsp;Evaluation</strong></p>

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/agent-banner-still.png">
  <img src="./assets/agent-banner.svg" width="100%" alt="A coding robot blinks and taps alternating keys, typing agent() and eval() as gold pulses travel along the circuits on either side.">
</picture>
</p>

<p align="center">
  <a href="https://github.com/wangyuxun6699"><strong>中文</strong></a> · <a href="#agent-console">Console</a> · <a href="#coding-agent-harness">Harness</a> · <a href="#nio">NIO</a> · <a href="#selected-contributions">PRs</a> · <a href="#vibehard">PCB</a>
</p>

**The file is on disk, but the reply timed out. Should the agent write it again?**<br>
I’m YuXun Wang, an LLM application development intern at NIO working on enterprise search and data governance. I also build coding agents with Python, LangChain and LangGraph, focusing on recovery and evaluation. I’m looking for an AI agent engineering role. Reach me on [CSDN](https://blog.csdn.net/kisbad).

- [Retries](https://github.com/ichliebewxy/Agent_Console/blob/main/docs/agent-review/probe_retry.py) · I added a read on retry. **Two attempts produced one simulated write.**
- [Execution](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/live_results.json) · On 24 short synthetic tasks, direct execution passed **22** and the planning workflow passed **20**.
- [NIO](#nio) · In testing, p95 retrieval latency fell **from 4.2 s to 3.1 s** and top-1 field mapping accuracy rose **from 76% to 88%**.
- [HGLaser](#hglaser) · With 20 candidates instead of 50, **reranking fell from 12.6 s to 2.8 s** at ≥98% Recall@5.

## [Agent Console](https://github.com/ichliebewxy/Agent_Console)

Agent Console is my personal project, a workbench for multi-agent workflows and retrieval-augmented generation. I built [tool receipts, workflow recovery and delivery checks](https://github.com/ichliebewxy/Agent_Console/pull/37) and worked on session memory and retrieval evaluation.

### How can a retry recognize a previous write?

I simulated a timeout after a tool had saved a successful receipt. On retry, the agent read a file first. The write moved from slot one to slot two, so a position-based lookup would miss the receipt.

I keyed each receipt by **run, step, tool, normalized argument digest** and **occurrence of that action within the attempt**. Reads stay live. A matching write returns its recorded result. Two intentional writes with identical inputs still run twice.

> **If the journal only says “started,” pause.** A person checks the external system before retrying from the current checkpoint. Changed inputs, a new run or a downstream service without idempotency keys can still lead to duplicates.

[Receipt logic](https://github.com/ichliebewxy/Agent_Console/blob/b86f5a55515883df8f500826cf6790ec41d8c600/backend/tool_instrumentation.py#L88-L181) · [Regression tests](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_tool_replay.py) · [Offline probe](https://github.com/ichliebewxy/Agent_Console/blob/main/docs/agent-review/probe_retry.py) · [Run instructions](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/README.md#先看一条失败的任务)

### Does planning pay off on short tasks?

I ran each of the 24 tasks once per route with `deepseek-flash`. When the agent claimed success, a separate check downloaded the files and scored their contents.

<p>
<a href="https://github.com/ichliebewxy/Agent_Console/blob/main/evals/live_results.json"><picture>
  <source media="(max-width: 700px)" srcset="./assets/routes-compact-en.svg">
  <img src="./assets/routes-en.svg" width="100%" alt="Direct vs. planned workflow on 24 tasks. Correct deliveries 22 vs. 20, /chat P50 latency 1.51 s vs. 10.70 s, actual model requests 48 vs. 170.">
</picture></a>
</p>

The workflow added planning and reflection. It took longer and failed two more tasks. Long jobs that need recovery deserve a separate benchmark.

<details>
<summary>Why did 171 callbacks produce only 170 requests?</summary>

Both routes had one file-writing tool and the same 10 text, 7 table and 7 multi-file tasks. `/chat` latency includes failures and excludes downloads. The scorer takes the 12th of 24 sorted times for P50. On `26-bundle`, the request limit stopped callback 11 before it reached the model.

Both routes failed `05-file` and `08-file`. The workflow also returned incorrect contents for `11-table` and `15-table`. A single pass over a small synthetic set cannot predict production success rates.

[Task set](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/agent_cases.json) · [Scoring code](https://github.com/ichliebewxy/Agent_Console/blob/b86f5a55515883df8f500826cf6790ec41d8c600/evals/delivery_scoring.py#L116-L145) · [Experiment log](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/README.md#真实模型配对试验)

</details>

<details>
<summary>What can ship, what can resume, and who approves a tool call?</summary>

- **Delivery.** I check required files, table columns and test exit codes. A missing file pauses the workflow so the user can request a retry. [Demo](https://github.com/ichliebewxy/Agent_Console/blob/main/docs/agent-review/demo_delivery.py) · [Tests](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_delivery_acceptance.py)
- **Recovery.** Resume at the current checkpoint or fork an earlier one while keeping the original downloads. I changed [workspace publishing](https://github.com/ichliebewxy/Agent_Console/pull/16) to stage a complete copy and atomically switch the version pointer. An interrupted copy leaves the previous version intact. [Checkpoint tests](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_checkpoint_service.py)
- **Permissions.** With approval enabled, MCP calls wait for consent. Rejection or timeout blocks execution. In Docker mode each command gets a fresh snapshot of the managed workspace. Temporary changes disappear with the container. [Approval tests](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_tool_approvals.py) · [Isolation checks](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/ISOLATION.md)

</details>

<details>
<summary>What belongs in session history, and what expires after a turn?</summary>

I added [LangChain checkpoints](https://github.com/ichliebewxy/Agent_Console/pull/42) to regular chats. Streaming and non-streaming requests share a thread for the same user and session. The working directory, permissions, skills and memories recalled from mem0 enter the model prompt only for that turn. A broken stream leaves no partial reply in the next turn. [Session tests](https://github.com/ichliebewxy/Agent_Console/blob/main/backend/tests/test_chat_sessions.py) · [Memory evaluation](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/MEMORY.md)

In the [Vue workbench redesign](https://github.com/ichliebewxy/Agent_Console/pull/41), I moved the directory, permissions and acceptance criteria next to the prompt. On mobile, the task drawer shows which tools ran. This PR merged into `rag-answer-abstention`.

</details>

<details>
<summary>When does a retrieval hit leave half the question unanswered?</summary>

**Retrieval.** I uploaded five manuals through FastAPI and compared three Milvus retrieval strategies on 32 development questions. In [LangSmith](https://github.com/ichliebewxy/Agent_Console/pull/39), Hit@5 was 24/24 on the answerable questions for every strategy. The top five contained *all* required evidence for **21** questions with vector search, **22** with hybrid search and **23** after merging parent chunks. [Rankings](https://github.com/ichliebewxy/Agent_Console/blob/main/evals/manuals/RANKS.md)

M04 asked when a replacement document becomes visible and which file needs write access. The top result covered the version switch. A backup list mentioned the filename, but only a second search by subquestion found the instruction to check write access to `data/parent_chunks.json`.

**Final answers.** On the same set, the baseline and the version with citation checks and targeted retrieval both answered **24/24** answerable questions correctly. The automatic judge credited all eight baseline abstentions. An independent AI review caught guesses after disclaimers on N01, N07 and N08. With those corrections, valid abstentions rose from **5/8 to 8/8**.

<p>
<a href="https://github.com/ichliebewxy/Agent_Console/pull/40"><picture>
  <source media="(max-width: 620px)" srcset="./assets/retrieval-compact-en.svg">
  <img src="./assets/retrieval-en.svg" width="100%" alt="Reviewed scores. The baseline passed 29 of 32, missing N01, N07 and N08. Citation checks and targeted retrieval passed all 32.">
</picture></a>
</p>

Both experiments used a small development set with no independent holdout. [#40](https://github.com/ichliebewxy/Agent_Console/pull/40) merged into `langsmith-rag-evaluation`. The answer experiment is absent from the current `main`. [Pinned report](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/evals/ANSWERS.md) · [Follow-up logic](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/backend/kb_turn.py#L15-L26) · [Tests](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/backend/tests/test_kb_followup.py) · [Review decisions](https://github.com/ichliebewxy/Agent_Console/blob/eb8764a2d4291d573f61c6e7f138b099561addb6/evals/manuals/answer_reviews.json)

</details>

<details>
<summary>How do I test document replacement, concurrent messages and prompt changes?</summary>

- [Document replacement](https://github.com/ichliebewxy/Agent_Console/pull/11) · I deferred the SQLite version switch until the file, Milvus vectors and parent chunks were ready. Four injected failures left the old document searchable. A successful retry exposed only the new version.
- [Concurrent messages](https://github.com/ichliebewxy/Agent_Console/pull/12) · Locking each session from history read to reply save preserved both question–answer pairs in concurrent JSON and streaming tests. Other sessions still run in parallel.
- [GEPA prompt optimization](https://github.com/ichliebewxy/Agent_Console/pull/43) · I split 32 questions into 16 training, 8 validation and 8 held-out examples. A reviewer can enable a new passage-grading prompt only if validation accuracy improves, held-out accuracy holds or improves, and the original rule is still current. [Guide and examples](https://github.com/ichliebewxy/Agent_Console/pull/44)

</details>

## [Coding Agent Harness](https://github.com/wangyuxun6699/learn_claude_code_langchain)

I adapted the **17 chapters** of [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) into runnable Python examples. I kept the chapter structure and rebuilt the examples around LangChain’s model, tool and middleware interfaces. LangGraph runs the model–tool loop and carries message state between steps.

[Agent loop](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s01_agent_loop) → tools → [permissions](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s03_permission) → [context](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s08_context_compact) → subagents → memory → [recovery](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s16_workflow_runtime) → [acceptance](https://github.com/wangyuxun6699/learn_claude_code_langchain/tree/main/s17_goal_loop)

- [Ch. 16 · No-key demo](https://github.com/wangyuxun6699/learn_claude_code_langchain/blob/f003bda35ff5ba51200b6bd6801df1dfe8eb0dc5/s16_workflow_runtime/code.py#L511-L525) · If merging parallel code reviews fails, why pay for those reviews again? Resume with the same `runId` to reuse journaled calls with unchanged inputs. The demo makes **9 mock calls**, then **0 on resume**.
- [Ch. 17 · Goal check](https://github.com/wangyuxun6699/learn_claude_code_langchain/blob/f003bda35ff5ba51200b6bd6801df1dfe8eb0dc5/s17_goal_loop/code.py#L232-L260) · When the agent stops, a separate model call looks for evidence such as test output and exit codes. “Fixed” alone won’t pass.

<details>
<summary>From the first command to a resumable run</summary>

In chapter 1, I give `create_agent` one shell tool. The model runs a command, reads its output and chooses the next step. Chapter 3 adds middleware to intercept actions that need approval. In chapter 8, long outputs go to disk, leaving a preview and path in context.

Install the [dependencies](https://github.com/wangyuxun6699/learn_claude_code_langchain/blob/main/requirements.txt) and run this from the repository root. Compare the `agents` counters and journal hits across both runs.

`python -m s16_workflow_runtime.code demo`

</details>

## NIO

**LLM Application Development Intern** · October 2026–present

I work on an enterprise knowledge and data governance platform. Users can ask questions about documents and data, or ask an agent to find a table and map its fields to an ontology. The agent proposes changes for human review before applying them.

- **Retrieval.** I built a multimodal ingestion pipeline and a LightRAG search workflow. I filtered by source and paginated through Milvus results to keep candidates within the selected documents, then combined BM25 and vector results with reciprocal rank fusion before reranking. Across 150 test queries, **p95 retrieval latency fell from 4.2 s to 3.1 s**, down about 26%.
- **Field mapping.** I built an agent that finds tables in DataSight and imports their fields. Rules generate candidates, an LLM ranks them, and the system falls back to the rules if the model fails. It checks for type and semantic conflicts and verifies that primary keys are unique and non-null. On 200 manually labeled examples, **top-1 accuracy rose from 76% with rules alone to 88%**, a gain of 12 percentage points.

<details>
<summary>How do you stop a late worker from overwriting a newer result?</summary>

I kept a modular monolith and ran the API, pipeline, and query/MCP workloads in separate runtimes. After a concurrency check, workers claim tasks with PostgreSQL’s `SKIP LOCKED` and renew leases through heartbeats. Another worker can take over when the lease expires.

The original worker can still return with a result. I check the lease and fencing token in the same transaction that commits the result so only the current owner can write it.

</details>

<details>
<summary>What can the agent query, and who approves ontology changes?</summary>

The platform supports NL2SQL and NL2Cypher. I restricted graph queries to ontology views, inspected the Cypher abstract syntax tree (AST), and checked the execution plan with `EXPLAIN`.

I built a multi-turn modeling agent with OW and pi Runtime that loads skills on demand. The model never receives business credentials. `ToolExecutor` checks delegated authority, the tool allowlist, and permissions for the workspace and ontology. Proposed changes must pass dependency and version checks and receive human approval before they are applied.

</details>

<details>
<summary>How does the agent resume if the connection drops during a write?</summary>

I track the versions of documents and code used as evidence, stream progress over SSE, and restore confirmed context from snapshots and checkpoints. I use optimistic locking for concurrent updates and match receipts by call ID and parameter fingerprint.

If the outcome of a write is unknown, the agent pauses before retrying. It uses idempotency keys and reconciliation to check what happened and asks a person to resolve ambiguous cases.

</details>

## HGLaser

**AI Application Engineering Intern** · April–September 2026

Search sometimes returned five summaries and no instructions. I cleaned **8,600+** Confluence pages, Word files and Markdown documents, helped migrate from Chroma to Milvus and used document IDs to fetch full-text passages for reranking.

I assembled **300 business questions** for internal evaluation. Adding `bge-reranker-v2-m3` raised passage Recall@5 from **94% to 99.3%**. I then tested smaller candidate sets, timing the reranking stage separately from the full query.

<details>
<summary>Production tracing, marketing analytics and process engineering</summary>

**Tracing.** I logged the retrieved passages, stage timings and user feedback together so I could see where an answer lost its supporting text. I helped deploy the service on Kubernetes and monitored it with Prometheus and Grafana.

**Analytics.** Comparing campaign channels used to take several rounds of requests between teams. I documented the metric definitions and integrated [SQLBot](https://github.com/dataease/SQLBot) so marketing colleagues could ask questions in plain language and see the numbers and charts.

**Team tools.** I wrote reusable skills for gathering sources, choosing topics and drafting WeChat articles. I also built a RAGFlow agent to help process engineers select parameters.

</details>

## Selected contributions

My **14 merged pull requests across 6 external repositories** include these changes.

- [octog&nbsp;#81](https://github.com/octog/octog/pull/81) · I fixed subtask ID collisions and lease timing. On crash recovery, the task update, recovery event and outbox entry now commit or roll back together.
- [octog&nbsp;#82](https://github.com/octog/octog/pull/82) · The readiness probe reads at most one task and SQLite aggregates the metrics. With 100,000 local test tasks, median `/readyz` latency was **0.56 ms**.
- [TradingAgents-astock&nbsp;#83](https://github.com/simonlin1212/TradingAgents-astock/pull/83) · I traced structured output failures against live APIs, selected parameters by model capability and tested the resulting payloads.
- [PilotDeck&nbsp;#357](https://github.com/OpenBMB/PilotDeck/pull/357) · The workspace picker was stuck on C. I added a drive list and manually checked Windows path handling.
- [webqa-agent&nbsp;#145](https://github.com/MigoXLab/webqa-agent/pull/145) · I fixed Windows signal handling and MCP startup, then added five regression tests.

<details>
<summary>Model-specific parameters and Windows compatibility</summary>

**TradingAgents-astock.** DeepSeek V4 and Reasoner accept a tool schema but reject LangChain’s forced `tool_choice`. I kept the schema and omitted the forced choice. MiniMax M2 variants keep `tool_choice` and enable `reasoning_split` to keep reasoning out of the report.

**OpenBMB / PilotDeck.** The file browser API lists accessible drives. Moving up from a drive root returns to that list. Typing `D:` adds the missing backslash and suggests folders at the root.

**MigoXLab / webqa-agent.** Flash exited at startup because Windows lacks `SIGHUP`. I registered and restored only supported signals, then used `shutil.which()` to resolve the `.cmd` launcher for `chrome-devtools-mcp`. Tests cover missing commands and explicit paths too.

</details>

[All merged pull requests by project →](https://github.com/wangyuxun6699/wangyuxun6699/blob/main/CONTRIBUTIONS.md)

## [VibeHard](https://ldcx.tech/vibehard)

I independently built VibeHard, a hardware design tool used by **50+ people**. The [full demo](https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030) follows a **72 × 48 mm dual-camera board** from processor, memory and power chip selection through the bill of materials, camera connections, schematics and six-layer PCB routing.

<p>
<a href="https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030"><picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 620px)" srcset="./assets/vibehard-layers-compact-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/vibehard-layers-still.svg">
  <source media="(max-width: 620px)" srcset="./assets/vibehard-layers-compact.svg">
  <img src="./assets/vibehard-layers.svg" width="100%" alt="The six layers of the VibeHard dual-camera PCB separate and reassemble. Click for the 50-second demo. Python, C++, TypeScript, LangChain, LangGraph, FastAPI, Vue.js and Docker.">
</picture></a>
</p>

**50-second demo · 00:31–00:41**　Follow the traces out of the dense BGA pads under the processor, then watch the six layers separate and reassemble into a populated 3D board.

https://github.com/user-attachments/assets/13885e61-ffdd-4156-a32a-5bc788998030

### [VibeBoard](https://github.com/wangyuxun6699/vibeborad_ts)

I unified [browser-based USB flashing](https://github.com/wangyuxun6699/vibeborad_ts/pull/1) for ESP32-S3, Huangshan and Nordic boards. With a **physical ESP32-S3** and Edge on Windows, I verified wrong-password rejection, flashing and reconnection after reboot.

<details>
<summary>Can you catch a Wi-Fi typo before flashing?</summary>

Previously, a bad password meant waiting for a reboot and digging through serial logs. With [compatible provisioning firmware](https://github.com/wangyuxun6699/vibeborad_ts/pull/4) installed, the browser asks the board to scan for networks over USB. Flashing unlocks after authentication and a DHCP lease. I later added [BluFi provisioning after the first flash and targeted OTA updates](https://github.com/wangyuxun6699/vibeborad_ts/pull/5).

</details>

## Writing and other work

My debugging notes on [CSDN](https://blog.csdn.net/kisbad) are in Chinese.

[Resuming a task](https://blog.csdn.net/kisbad/article/details/163353753) · [Reading a LangSmith trace](https://blog.csdn.net/kisbad/article/details/163474766) · [Evaluating an agent](https://blog.csdn.net/kisbad/article/details/163605182)

<details>
<summary>From competitive C++ to debugging agents</summary>

I learned C++ through competitive programming. I remember using BFS to find the largest connected component in a huge grid. Later, I drew the LL, LR, RR and RL rotations of an AVL tree on paper until I could follow every pointer. Today I use LangSmith traces to compare state before and after a failure.

[What competitive programming meant to me](https://blog.csdn.net/kisbad/article/details/159437144)

</details>

<details>
<summary>Urban planning agent</summary>

I helped build an agent that extracts land uses, road layouts and architectural styles from a brief and generates plans subject to floor area ratios, zoning rules and site boundaries.

I used QGIS and OpenStreetMap to prepare aerial views and captions, trained SDXL 1.0 on those examples and deployed the service on an internal network with FastAPI. Planners could review proposals and export PDF or DXF drawings.

</details>
