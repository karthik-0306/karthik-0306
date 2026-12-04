<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Sai Karthik Thota: I fix bugs and build features inside the tools AI engineers use. Final-year B.Tech CSE at Indian Institute of Information Technology, Kottayam. AI/ML Engineering, Research, Data Science, Software Engineering." />

<br/>

<a href="#google-adk"><img src="./assets/chip-adk.svg" height="36" alt="Google ADK" /></a>
<a href="#elephant-goldfish-model"><img src="./assets/chip-egm.svg" height="36" alt="Elephant Goldfish Model" /></a>
<a href="#pytorch"><img src="./assets/chip-pytorch.svg" height="36" alt="PyTorch" /></a>
<a href="#apache-seatunnel"><img src="./assets/chip-seatunnel.svg" height="36" alt="Apache SeaTunnel" /></a>
<a href="#apache-beam"><img src="./assets/chip-beam.svg" height="36" alt="Apache Beam" /></a>
<a href="#microsoft-agent-framework"><img src="./assets/chip-maf.svg" height="36" alt="Microsoft Agent Framework" /></a>

<a href="mailto:karthikthota7777@gmail.com"><img src="./assets/btn-email.svg" height="36" alt="Email" /></a>
<a href="https://www.linkedin.com/in/karthikthota29/"><img src="./assets/btn-linkedin.svg" height="36" alt="LinkedIn" /></a>

</div>

<br/>

<img src="./assets/sec-current.svg" width="100%" alt="Currently working on" />

<p align="center">
<a href="https://github.com/google/adk-python/pull/8512"><img src="./assets/card-adk.svg" width="49%" alt="Google ADK Python: bounding tool results. Issue #8364, PR #8512, under review." /></a>
<a href="https://github.com/apache/seatunnel/pull/13402"><img src="./assets/card-seatunnel.svg" width="49%" alt="Apache SeaTunnel: pip install launcher. Issue #12707, PR #13402, under review." /></a>
</p>

<div align="center">

**Google ADK Python** · Issue [#8364](https://github.com/google/adk-python/issues/8364) · PR [#8512](https://github.com/google/adk-python/pull/8512)
&nbsp;&nbsp;|&nbsp;&nbsp;
**Apache SeaTunnel** · Issue [#12707](https://github.com/apache/seatunnel/issues/12707) · PR [#13402](https://github.com/apache/seatunnel/pull/13402)

</div>

<br/>

<a name="google-adk"></a>
<img src="./assets/sec-adk.svg" width="100%" alt="Google ADK" />

### Gemini context caching &nbsp;<img src="./assets/status-merged.svg" height="22" align="center" alt="Merged" />

**Issue [#1937](https://github.com/google/adk-go/issues/1937) · PR [#1951](https://github.com/google/adk-go/pull/1951)**

Added Gemini context caching as an ADK Go feature. Gemini API calls store repeated prompt prefixes (instructions, tools, history) once and reuse them across turns, cutting input tokens. Built invalidation and cleanup, persisted in SQL sessions.

**In plain terms:** every turn of a chat normally re-sends the same long prefix (the agent's instructions, its tool definitions and the earlier conversation), and you are billed for those input tokens every time.

- **Turn 1:** the agent sends the full prompt, as usual.
- **Turn 2:** once the same prefix has repeated, it is stored on Gemini's servers as a cache. The request now says "use cache X" and only sends the new message, so the repeated part isn't billed again at full price.
- **Keeping it correct:** if the instructions or history change, the old cache is invalidated and replaced. Old caches are deleted after the reply reaches the user, and the cache's reference is saved with the session in SQL, so it survives restarts.

It is opt-in: caching stays off unless you configure it.

### More merged work

| Status | PR | What was wrong, and what I did | Issue |
|:---:|:---:|---|:---:|
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2584](https://github.com/google/adk-go/pull/2584)** | **Agents paused for human input listed a call that did not exist.** When Gemini streamed a tool call's arguments, the A2A server also collected the call from the partial chunk, which has a different ID. Clients that answered the real call got `no input provided` for the phantom one. Only complete events are collected now, so answering the call resumes the task. | [#2583](https://github.com/google/adk-go/issues/2583) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2441](https://github.com/google/adk-go/pull/2441)** | **Claude was told that failed tool calls had succeeded.** Every tool result was sent with `is_error: false`, so Claude read a failure as a normal answer that mentioned an error. Failed calls are now flagged as errors, while keeping each result valid for the Messages API. | [#2440](https://github.com/google/adk-go/issues/2440) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2581](https://github.com/google/adk-go/pull/2581)** | **One skill file could break every run of an agent.** A `SKILL.md` whose closing `---` was the last line, with no newline after it, was rejected, and that error failed every request. The parser now accepts it, matching adk-python. | [#2575](https://github.com/google/adk-go/issues/2575) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2580](https://github.com/google/adk-go/pull/2580)** | **Tool calls cut off by the token limit still ran.** With OpenAI-compatible models, a reply that hit the limit mid-call either ran the tool with empty arguments or failed the whole run. Cut-off calls are now dropped, and the reply keeps its text and reports `MAX_TOKENS`. | [#2574](https://github.com/google/adk-go/issues/2574) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2434](https://github.com/google/adk-go/pull/2434)** | **Claude refusals and cut-off replies looked like successful empty answers.** When Claude stopped with no content (a refusal or `max_tokens`), no error code was set, so agents treated the turn as a success. It is now reported as a model error on both streaming and non-streaming paths. | [#2433](https://github.com/google/adk-go/issues/2433) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2401](https://github.com/google/adk-go/pull/2401)** | **Prompt placeholders failed inside callbacks, plugins and tools** with `unexpected context type`. `{key}` and `{artifact.name}` now resolve from those contexts too, and session state is still read only when needed. | [#2399](https://github.com/google/adk-go/issues/2399) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#2400](https://github.com/google/adk-go/pull/2400)** | **Memory search missed words in mixed-language queries**, so `Pythonについて教えて` found nothing about Python. Queries are now split the same way as stored text, and lowercasing no longer breaks words into false partial matches. | [#2398](https://github.com/google/adk-go/issues/2398) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#1748](https://github.com/google/adk-go/pull/1748)** | **Optional prompt placeholders like `{user_data?}` swallowed every error**, even a dead database, and the agent carried on with a broken prompt. Now only a genuine "not found" is ignored. | [#1747](https://github.com/google/adk-go/issues/1747) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#1729](https://github.com/google/adk-go/pull/1729)** | **Vertex AI memory silently dropped code-execution and file data**, so agents forgot the code they had run and made things up on the next turn. Added the missing round-trip serialization. | [#1728](https://github.com/google/adk-go/issues/1728) |

<br/>

<a name="elephant-goldfish-model"></a>
<img src="./assets/sec-egm.svg" width="100%" alt="Google Elephant Goldfish Model" />

| Status | PR | What was wrong, and what I did | Issue |
|:---:|:---:|---|:---:|
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#580](https://github.com/google/elephant-goldfish-model/pull/580)** | **A failed OpenCode install left a half-built folder behind**, and every retry then failed with `FileExistsError` until the user found and deleted it by hand. A failed install now removes only the folder it created, so the same command can simply be rerun. | [#480](https://github.com/google/elephant-goldfish-model/issues/480) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#581](https://github.com/google/elephant-goldfish-model/pull/581)** | **A failed plugin build blocked every retry.** If packaging stopped partway (a full disk, a filesystem without hard links, Ctrl-C), the partial output stayed and the next build refused to start. The script now removes only what that run created. | [#479](https://github.com/google/elephant-goldfish-model/issues/479) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#582](https://github.com/google/elephant-goldfish-model/pull/582)** | **Agents following `AGENTS.md` failed the PR scope check.** The guide used an em dash (`—`) in track names, while the PR template and both checkers require `--`. Aligned the names so copied track names pass. | [#481](https://github.com/google/elephant-goldfish-model/issues/481) |

<br/>

<a name="pytorch"></a>
<img src="./assets/sec-pytorch.svg" width="100%" alt="PyTorch" />

### Mixed-precision NaN guard &nbsp;<img src="./assets/status-merged.svg" height="22" align="center" alt="Merged" />

**Issue [#173885](https://github.com/pytorch/pytorch/issues/173885) · PR [#173989](https://github.com/pytorch/pytorch/pull/173989)**

FP16/BF16 training can overflow to infinity, and `∞ − ∞` silently produces NaNs that corrupt a model. Root-caused it in `torch.compile` and shipped a CPU/GPU guard that forces the difference to zero. Independently adopted by **Amazon's AWS** PyTorch team in production ([commit a5d7261](https://github.com/amazon-contributing/upstream-to-pytorch/commit/a5d7261)).

**In plain terms:** half-precision numbers have a small range, so a large value can become infinity partway through a calculation.

- **The symptom:** with `torch.compile` on CPU in float16, `LayerNorm` returned NaN when the input contained infinity, unlike eager mode and the CUDA backend.
- **The cause:** the running variance calculation (Welford's method) ended up computing `∞ − ∞`.
- **The fix:** a guard catches the non-finite result and resets it to zero, so the output stays numerically stable.

<br/>

<a name="apache-seatunnel"></a>
<img src="./assets/sec-seatunnel.svg" width="100%" alt="Apache SeaTunnel" />

### A pip install launcher for SeaTunnel &nbsp;<img src="./assets/status-progress.svg" height="22" align="center" alt="In Progress" />

**Issue [#12707](https://github.com/apache/seatunnel/issues/12707)** · co-developing

**The problem.** To try SeaTunnel today you download a **~470 MB** package, unpack it, set environment variables, make sure Java is installed and add connectors by hand. That is a lot of setup before a first run, especially in notebooks and CI.

**The goal:** `pip install` and go. A small Python package that fetches and verifies the official engine on first run, then launches it. I'm building it as small, reviewable steps:

| Step | PR | Status | What it does |
|:---:|:---:|:---:|---|
| 1 | [#12740](https://github.com/apache/seatunnel/pull/12740) | <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **Fail-fast JDK check:** finds Java, checks the version and gives a clear fix-it message instead of a cryptic JVM crash |
| 2 | [#12857](https://github.com/apache/seatunnel/pull/12857) | <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **SDK CI:** the Python SDK now builds and checks itself automatically on every PR |
| 2b | [#12994](https://github.com/apache/seatunnel/pull/12994) | <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **CI follow-up:** pinned the workflow to ubuntu-24.04 so Python 3.9 installs reliably |
| 3 | [#12858](https://github.com/apache/seatunnel/pull/12858) | <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **Plugin installer:** enables only the connectors you ask for, with atomic writes and a byte-exact rollback if anything fails |
| 4 | [#13402](https://github.com/apache/seatunnel/pull/13402) | <img src="./assets/status-review.svg" width="104" alt="Under Review" /> | **Cache location and download URL:** gives each user a per-version cache folder and builds the official release URL, with strict checks on versions and mirror addresses |

### More merged work

| Status | PR | What was wrong, and what I did | Issue |
|:---:|:---:|---|:---:|
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#12573](https://github.com/apache/seatunnel/pull/12573)** | **The Paimon connector accepted blank warehouse, database and table values** and only failed later at runtime. Added declarative `notBlank` validation so bad config is rejected when the job is submitted. | [#11007](https://github.com/apache/seatunnel/issues/11007) |

<br/>

<a name="apache-beam"></a>
<img src="./assets/sec-beam.svg" width="100%" alt="Apache Beam" />

| Status | PR | What was wrong, and what I did | Issue |
|:---:|:---:|---|:---:|
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#41393](https://github.com/apache/beam/pull/41393)** | **Sklearn pandas pipelines silently ignored `inference_args`.** The arguments reached the handler but were never passed to `model.predict`, so `RunInference(..., inference_args=...)` had no effect and raised no error. They are now passed through, as the NumPy handler already did. | [#41385](https://github.com/apache/beam/issues/41385) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#41405](https://github.com/apache/beam/pull/41405)** | **One failed model load left a worker stuck.** After a transient error in a multi-model `KeyedModelHandler`, the model was reloaded on every batch, and evicting or updating it crashed with `KeyError`. A failed load now leaves nothing behind, so the next batch retries and caches it normally. | [#41404](https://github.com/apache/beam/issues/41404) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#41389](https://github.com/apache/beam/pull/41389)** | **ONNX and XGBoost pipelines silently ignored model updates** and kept predicting with the old model. Both handlers now load the new model path, and ONNX predictions report which `model_id` produced them. | [#41384](https://github.com/apache/beam/issues/41384) |

<br/>

<a name="microsoft-agent-framework"></a>
<img src="./assets/sec-maf.svg" width="100%" alt="Microsoft Agent Framework" />

### Time limits for agent tool loops &nbsp;<img src="./assets/status-merged.svg" height="22" align="center" alt="Merged" />

**Issue [#7587](https://github.com/microsoft/agent-framework/issues/7587) · PR [#7772](https://github.com/microsoft/agent-framework/pull/7772)**

Added a wall-clock limit for tool loops that is fair to human-approval pauses and stops gracefully instead of crashing.

**The problem.** Agents can call tools in a loop. The framework limited the number of calls but not the time. An agent stuck on slow APIs could run for a very long time and cost money. And when it stopped, the developer could not tell why: did it finish, or just hit a limit?

- **The limit:** added `max_duration_seconds` and a `stop_reason` in `FunctionInvocationLayer`.
- **Fair timing:** the timer is stored in the session, so it pauses while a human is approving something and the agent is not blamed for the human's delay.
- **Graceful stop:** when time runs out, tools are switched off and the model is asked for a final summary instead of crashing.
- **Reliable tests:** rewrote fragile tests with a fake clock so they give the same result every time.

It went through several rounds of review by Microsoft engineers, where handling the timer across async streams was the hard part. **The impact:** developers can cap run time and react to the exact stop reason.

### Background tasks that go missing across servers &nbsp;<img src="./assets/status-progress.svg" height="22" align="center" alt="In Progress" />

**Issue [#8760](https://github.com/microsoft/agent-framework/issues/8760):** the background-task provider cannot tell a task running on *another server* from one whose owner *died*.

**The problem.** An agent can start a background task ("research this while we keep chatting"). The task has two halves: a **saved record** (status, result) that travels with the conversation, and the **live work**, which exists only in the memory of the one server that started it. When the next message lands on a *different* server, that server sees "marked running, but I can't find it" and declares the task **LOST**. It can't tell "the server crashed" from "it's just running somewhere else". The result:

- **Duplicate work:** the model restarts a "lost" task while the original is still running, so you pay twice and two writers can touch the same files
- **Lost results:** when the original finishes, nobody records its answer
- **Zombie tasks:** deleting a conversation on one server doesn't stop its tasks on another

I'm fixing this in two phases.

**Phase 1: PR [#9387](https://github.com/microsoft/agent-framework/pull/9387)** &nbsp;<img src="./assets/status-merged.svg" height="20" align="center" alt="Merged" />

A finished task was deleted from memory the instant it completed, so restoring a session snapshot taken *while it was running* could not find it and threw the result away. Finished tasks are now kept until they are cleared, every run is tagged with an execution ID so a stale snapshot can never pick up another run's result, and `release_session(timeout=...)` returns on time even if a task ignores cancellation.

**Phase 2: ADR [#10150](https://github.com/microsoft/agent-framework/pull/10150)** &nbsp;<img src="./assets/status-review.svg" height="20" align="center" alt="Under Review" />

I wrote the **architecture decision record (ADR 0054)** for the real cross-server design, as the maintainers asked. It compares five options and recommends a shared coordination contract for both Python and .NET. I will start implementing it as soon as the Microsoft team accepts it.

### More work

| Status | PR | What was wrong, and what I did | Issue |
|:---:|:---:|---|:---:|
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#8774](https://github.com/microsoft/agent-framework/pull/8774)** | **Errors in streaming hooks vanished silently.** If a hook or mapper crashed mid-stream, the stream never recorded the error, so monitoring spans closed looking healthy. I moved that code inside the stream's error handling. | [#8765](https://github.com/microsoft/agent-framework/issues/8765) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#6052](https://github.com/microsoft/agent-framework/pull/6052)** | **AWS Bedrock couldn't return structured output.** Built the schema translation layer and a precise wire format, with nested schemas and multiple input shapes. | [#5966](https://github.com/microsoft/agent-framework/issues/5966) |
| <img src="./assets/status-merged.svg" width="66" alt="Merged" /> | **[#7283](https://github.com/microsoft/agent-framework/pull/7283)** | **FoundryAgent inherited a stray `OPENAI_CHAT_MODEL`** that broke valid requests. Fixed at the source and stripped defensively as a second layer. | [#7272](https://github.com/microsoft/agent-framework/issues/7272) |
| <img src="./assets/status-superseded.svg" width="92" alt="Superseded" /> | **[#5947](https://github.com/microsoft/agent-framework/pull/5947)** | **MCP servers with 50–200+ tools flood the model's context.** Added `as_progressive_tools()` to discover tools progressively. A maintainer shipped a broader version in [#6233](https://github.com/microsoft/agent-framework/pull/6233) (merged). | [#5821](https://github.com/microsoft/agent-framework/issues/5821) |

<br/>

<img src="./assets/sec-projects.svg" width="100%" alt="Projects" />

### [PrismAI](https://github.com/karthik-0306/PrismAI): multi-agent LLM orchestration platform

No single LLM is best at everything, so PrismAI acts as a router. A FastAPI engine classifies each query into **9 domains**, splits it into sub-queries, sends them in parallel to the best model, **judges** every answer on a 0–3 severity scale (re-splitting and retrying bad ones) and merges the results through **LiteLLM** fallback chains across Groq and Gemini.

- **Query rewriter:** compresses verbose prompts, accepted only if the meaning stays above **0.80** cosine similarity. **16.92%** average token reduction on LMSYS-Chat-1M.
- **Conversation memory:** once a chat uses 60% of the model's context window, older messages are folded into a rolling summary and the latest turns stay verbatim.
- **Subagents:** DSA solver with step-by-step (CoT) output, Tavily web search with cited sources, and a **3-judge EvaluatorSubagent** scoring answers on 7 metrics.

`Python` `FastAPI` `LiteLLM` `React`

**[Repository](https://github.com/karthik-0306/PrismAI)** · **[Live Demo](https://prism-ai-rust.vercel.app/)**

---

### [ContextClosest](https://github.com/karthik-0306/ContextClosest): hybrid multimodal product search

Cleans **147K** raw Amazon Berkeley Objects listings into **56K** indexed products and fuses **LoRA-fine-tuned SigLIP 2** image/text embeddings (768-dim, trained with PEFT) with **SPLADE** sparse vectors using **Reciprocal Rank Fusion**. Vectors live in **Qdrant Cloud**, images and metadata on **AWS S3**, and a **FastAPI** backend serves queries serverlessly on **Modal**.

`PyTorch` `SigLIP 2` `Qdrant` `FastAPI` `Modal`

**[Repository](https://github.com/karthik-0306/ContextClosest)** · **[Live Demo](https://karthik-0306--contextclosest-search-web.modal.run/)**

---

### [Volatility Forecasting with TimeMixer](https://github.com/karthik-0306/Volatility-Forecasting-in-Global-Financial-Markets-Using-TimeMixer)

A **TimeMixer** model forecasting volatility across **4 asset classes** (equities, ETFs, crypto, forex) and **5 horizons** (12 to 720 days), computed with **Yang-Zhang** estimators from live Yahoo Finance data. Against **GARCH(1,1)** it cuts MAE by **35%** and improves sMAPE by **39%**. Deployed as a live **FastAPI** service.

`Python` `PyTorch` `FastAPI`

**[Repository](https://github.com/karthik-0306/Volatility-Forecasting-in-Global-Financial-Markets-Using-TimeMixer)** · **[Live Demo](https://global-asset-volatility-forecasting.onrender.com/)**

<br/>

<div align="center">

**Let's connect**

<a href="mailto:karthikthota7777@gmail.com"><img src="./assets/btn-email.svg" height="36" alt="Email" /></a>
<a href="https://www.linkedin.com/in/karthikthota29/"><img src="./assets/btn-linkedin.svg" height="36" alt="LinkedIn" /></a>

</div>
