<div align="center">

# StreamDR: Benchmarking Deep Research on Streaming Video

**Authors:** Duowen Chen, Xudong Xie, Teng Yihua, Jihao Wu, Minghui Liao, Dandan Tu, Yan Wang

📄 Paper (coming soon) &nbsp;·&nbsp; 🎬 Demo video (coming soon) &nbsp;·&nbsp; 📦 [Dataset (on request)](#-dataset-access)

</div>

<!-- Teaser: export Fig. 1 of the paper to assets/teaser.png -->
<p align="center">
  <img src="assets/StreamDR_Fig1_Teaser_v6.png" width="95%" alt="Streaming deep research compared with streaming video QA and offline video deep research">
</p>

<p align="center"><em>
Streaming deep research: the stream reveals which target to research and when, but not the answer.
(a) Streaming video QA answers from what is on screen. (b) Offline video deep research searches only after the whole video has been seen.
(c) In StreamDR, a standing instruction covers targets that appear later; each must be researched while the stream continues, so lookups can overlap.
</em></p>

---

## 📖 Overview

Multimodal deep research has progressed from images to offline videos, where the complete video is available before a question is asked. A deployed assistant, such as a wearable device, a home robot, or a monitoring system, instead sees a **stream** that arrives frame by frame and has no predefined end. The moment of asking then decides what evidence is available and when to answer. Existing streaming benchmarks typically draw answers from the video itself or simplify when and how a model searches, leaving deep research on streaming video underexplored.

We present:

- **StreamDR**, to our knowledge the first benchmark designed for streaming deep research. Answerable targets require both clues from the video stream and external knowledge. It spans **522 videos** and **1,029 trigger points**, organized into **seven sub-tasks in four scenarios** defined by the timing between the evidence and the request.
- **StreamDR-Live**, an architecture where a model keeps watching the stream while conducting research: an observer decides every second whether to stay silent, respond, or hand a task to a research agent that investigates in the background.
- **A streaming evaluation protocol** that scores both the correctness and the timing of every expected response, used to evaluate eight baselines, including turn-based MLLMs and streaming video models.

## ✨ Highlights

- **The stream gives the target and the timing, not the answer.** No answer appears directly in the stream, and most answers are long-tail facts from reliable external sources.
- **Timing is part of the task.** A model must judge, from clues that are still arriving, when it has seen enough to research a target: before the request, after it, repeatedly, or never.
- **Multiple responses per request.** 118 requests expect several responses (5.3 on average, up to 36), and research on one target can overlap the arrival of the next.
- **Abstention.** Some requests cannot be answered even with deep research, and the model must say so instead of guessing.
- **Long streams.** Videos range from short clips to 2.7 hours.
- **Current models are far from solving it.** Streaming video models score at most 11.0% and rarely research. The strongest baseline reaches 44.6%, and StreamDR-Live reaches 50.3%. Both results exclude closed-source model inference latency.

## 🤔 Why Streaming Deep Research?

Once the input becomes a stream, deep research changes in three ways:

1. **Only the prefix is available.** The moment of asking determines which evidence the model can draw on, and therefore what it should search for.
2. **Evidence may arrive later.** The key evidence that identifies the target may appear after the request, so the model must judge when it has seen enough rather than answer immediately.
3. **One instruction, many targets.** A standing instruction may match multiple targets that appear later, so the model must decide when, and how many times, to respond. Since research takes time while the stream continues, a new target may appear before the research on an earlier one finishes.

## 🧩 The StreamDR Benchmark

### Task taxonomy

Each record poses a **request** $q$, a question or a standing instruction, at time $t^q$. A request may concern one or more **targets** in the stream. For each target $g$, the **evidence time** $t^e$ is the earliest time at which the clues observed so far are enough to research $g$ and $g$ meets the request. The relation between $t^e$ and $t^q$ defines four scenarios and seven sub-tasks.

<!-- Taxonomy figure: export Fig. 2 of the paper (figures/StreamDR_CVPR_framework.pdf) to assets/taxonomy.png -->
<p align="center">
  <img src="assets/StreamDR_CVPR_framework_v5.webp" width="95%" alt="Scenarios and sub-tasks of StreamDR">
</p>

<p align="center"><em>
Scenarios and sub-tasks of StreamDR, each shown with one example record. Each target's evidence time t<sup>e</sup> (red border) is defined relative to the request time t<sup>q</sup> (dashed line). The model should respond within each green response window, and its research answer may arrive later. Unanswerable targets require an abstention.
</em></p>

| Scenario | Timing | Sub-task | What the model must do |
|---|---|---|---|
| **Backward Grounding** | Evidence before the request ($t^e \le t^q$) | **ENR** · Entity Recognition | Recall past entities or events, often associating multiple entities across frames, then research them |
| | | **APR** · Action & Procedure Recognition | Recognize fine-grained actions, postures, or sequential steps seen earlier |
| | | **STG** · Spatiotemporal Grounding | Localize and crop an easily overlooked region of a past frame, in time and space, before searching |
| **Forward Triggering** | Evidence after the request ($t^e > t^q$) | **STT** · Single Target Triggering | Keep watching and research the single matching target once it appears, without an updated prompt |
| | | **CMO** · Continuous Monitoring | Research every matching target of a kind as it appears; their number is not given, and a new target may appear while earlier research is still running |
| **Cross-Time Tracking** | Partial evidence before the request, the rest after it | **DFR** · Deferred Recognition | The target is already in view, but later clues are needed to identify it: wait until they are enough, then research |
| | | **CTC** · Cross-Time Comparison | Recall a reference seen before the request, and research each later target that meets the request relative to it |
| **Unanswerable** | Insufficient evidence, no matching target, or no available answer | – | Abstain on the unanswerable target |

A request is **unanswerable** when (1) the stream never shows enough evidence to identify the target, (2) no target in the stream meets the request, or (3) the target can be identified but the fact does not exist or research finds no available facts. Some records mix answerable and unanswerable targets, so the model must abstain on some targets while responding to others.

### Examples

Requests and answers abridged from the records shown in the paper's taxonomy figure.

| Sub-task | Request (abridged) | Answer |
|---|---|---|
| ENR | Which of the journals shown so far is the oldest? | NEJM, founded in 1812 |
| APR | What type of dive was that? | 107B |
| STG | Which engines power this FedEx freighter? | GE CF6-80C2D1F |
| STT | When the opening model appears: who is she, and when was her runway debut? | Gigi Hadid, 2014 |
| CMO | When the camera stops on an artifact, what year was it excavated or discovered? | 1981 · 1968 · 1985 |
| DFR | Who designed the origami model being folded? | Toshikazu Kawasaki |
| CTC | For each guest not seen before: in which year were they born? | 1993 · 1981 · 1988 |
| Unanswerable | What is the name of each model as she enters? | Unable to determine · Unable to determine · Naomi Campbell |

### Data construction

- **Video sourcing.** Most videos are collected from public video platforms (Bilibili, YouTube, Douyin and Xiaohongshu), and a small portion (about 7%) is adapted from [VideoDR](https://arxiv.org/abs/2601.06943) and [OVO-Bench](https://arxiv.org/abs/2501.05510). Sensitive or low-quality content is excluded.
- **Annotation.** Five PhD-level annotators construct the records. Each record pairs a request at $t^q$ with target-level annotations: the evidence time $t^e$, a response window $\mathcal{W}(g) = [t^{\min}, t^{\max}]$, and a reference answer $\mathcal{A}(g)$ from reliable sources, with a grading note.
- **Shortcut control.** No answer appears directly in the stream. Most answers are long-tail facts, which limits shortcuts from the most recent frames or from parametric memorization.
- **Quality control.** Independent annotators check each record, verifying answers, timestamps, and task rules. Clips are trimmed where needed so that no announcement or caption leaks the answer. About 20% of drafts are filtered out in this process.

### Statistics

| | |
|---|---|
| Videos | 522 |
| Trigger points (expected responses) | 1,029 |
| Scenarios / sub-tasks | 4 / 7 |
| Video duration | 9.8 s to 2.7 h (mean about 10 min, median about 5.8 min) |
| Multi-response requests | 118, with 5.3 trigger points on average (up to 36) |
| Request time | 238.1 s into the stream on average |
| Domains | 7 major domains |

<details>
<summary><b>Requests and trigger points per sub-task</b></summary>

| Scenario | Sub-task | Requests | Trigger points |
|---|---|---:|---:|
| Backward Grounding | ENR | 112 | 112 |
| | APR | 67 | 67 |
| | STG | 56 | 56 |
| Forward Triggering | STT | 67 | 67 |
| | CMO | 71 | 497 |
| Cross-Time Tracking | DFR | 55 | 55 |
| | CTC | 46 | 125 |
| Unanswerable | – | 48 | 50 |
| **Total** | | **522** | **1,029** |

</details>

<details>
<summary><b>Video domains</b></summary>

| Major domain | Videos | Share |
|---|---:|---|
| Science & tech | 108 | 20.7% |
| Lifestyle & travel | 85 | 16.3% |
| Live events & shows | 83 | 15.9% |
| Tutorials & demos | 81 | 15.5% |
| Arts & culture | 73 | 14.0% |
| Sports & games | 67 | 12.8% |
| Film & scripted TV | 25 | 4.8% |

</details>

## 🏗️ The StreamDR-Live Framework

Deep-research agents typically work offline: they receive a complete video, then search and answer. This design cannot wait for later clues, respond repeatedly as new targets appear, or keep watching while an investigation takes tens of seconds. **StreamDR-Live** plays each video in real time to an MLLM **observer**, which decides every second whether to stay silent, respond, or send a research task to a **research agent**. The agent investigates in the background while the stream continues. The same backbone serves as both observer and research agent.

<!-- Architecture figure: export Fig. 3 of the paper (figures/StreamDR-Live_framework.pdf) to assets/streamdr_live.png -->
<p align="center">
  <img src="assets/StreamDR-Live_Method_Framework_CVPR_Wide_V6_ARIAL.webp" width="95%" alt="Overview of StreamDR-Live">
</p>

<p align="center"><em>
Overview of StreamDR-Live. The observer receives the newest frame of the stream together with its memory, and at each call stays silent, responds, or triggers a research task. The research agent then investigates in the background with recent frames, archived key frames, and search tools, and returns its result to the observer. Bottom: research on one target can overlap later observer calls and research on the next target.
</em></p>

```mermaid
flowchart LR
    S["Video stream<br/>1 fps, real time"] -->|"newest frame"| O["Observer<br/>every call: stay silent,<br/>respond, or delegate"]
    M["Hierarchical memory<br/>recent calls in full,<br/>older chunks summarized"] -->|"context"| O
    O -->|"respond"| U(["User"])
    O -->|"research task"| A["Research agent<br/>runs in the background,<br/>tasks in parallel"]
    S -.->|"last 50 s at 2 fps,<br/>key frames"| A
    A <-->|"tool calls"| T["Tools<br/>text search, reverse image search,<br/>web page reading, OCR,<br/>crop, key-frame recall"]
    A -->|"research answer"| U
    A -.->|"result at the next call"| O
```

**Real-time playback.** A runner streams each video at 1 fps in real time. Each observer call carries the newest frame, and frames that arrive during a call are skipped, so a slower model observes fewer frames. Before the request, frames only enter the observer's memory. The first call after the request processes the whole current context, so the frames that pass during it are queued (up to 30) and shown immediately afterwards. Every record streams to the end of the video, since a live assistant cannot know whether more targets will come.

**Asynchronous research.** At each call, the observer stays silent, responds directly, or responds and delegates a research task. The research agent handles multiple investigations in parallel, so they do not block one another or the observer. A finished result is returned to the observer at its next call and stays in its history, so later responses can build on earlier findings, as Cross-Time Comparison requires.

**Research agent.** The agent receives the request, the task, the last 50 s of frames at 2 fps, and key frames up to the moment of triggering. Key frames are selected by pixel change without a model, at least one every 10 s, so the selection never depends on the request. The agent can use these tools:

| Tool | Use |
|---|---|
| `text_search` | Web search |
| `reverse_image_search` | Reverse image search on a frame or a crop |
| `web_fetch` | Reads a web page |
| `ocr` | Reads text in a frame or a region |
| `crop` | Zooms into a region of a frame |
| `recall_frames` | Shows earlier key frames, to re-examine clues that have left the view |

**Hierarchical memory.** The observer keeps recent frames and dialogue in full and compresses earlier content into summaries, following [JoyAI-VL-Interaction](https://arxiv.org/abs/2606.14777). A fixed summarizer, Qwen3-VL-4B, writes the summaries without seeing the request, so the memory is built the same way for every evaluated model.

<details>
<summary><b>Output format at each frame</b></summary>

| Reply | Meaning |
|---|---|
| `</silence>` | Stay silent at this frame |
| `</response> X` | Respond with X |
| `</response> X </delegation> T` | (StreamDR-Live observer) Respond with X and send the research task T to the research agent |
| Tool calls | (Single-model baselines) Call the research tools through function calling, then call more tools or respond |

The prompts describe the stream, the request, the tools, the output format, and when to respond, but never state the sub-task or the scoring rules. Streaming video models that keep their own silence and response tokens are mapped to these forms.

</details>

## 📏 Evaluation Protocol

**Baselines.** Each baseline is a single model that watches the stream at 1 fps and calls the research tools itself, with the same prompt, memory, tools, and judge as StreamDR-Live. A baseline skips frames that arrive while it is running a tool loop. A tool loop is limited to 10 tool calls, six model replies, and about 60 s. Open-source MLLMs and streaming video models are deployed locally and run in real time. Rather than querying turn-based MLLMs offline once, we run them in our streaming pipeline; for closed-source APIs, we ignore their high inference latency so that their deep-research ability can be compared with locally deployed models (marked with †).

**Accuracy.** An LLM judge (Gemini-3.8-Flash) checks whether each response gives the correct answer or correctly abstains on an unanswerable target. A response counts only if its trigger time $\tau(r)$ falls within the valid interval $I(g)$ of its target, and among the responses about $g$ inside $I(g)$ the last one counts, denoted $r_g$. Accuracy averages, over all $M$ records, the ratio of each record's targets $\mathcal{G}_i$ that are answered correctly:

```math
\mathrm{Acc}=\frac{1}{M}\sum_{i=1}^{M}\frac{1}{|\mathcal{G}_i|}\sum_{g\in\mathcal{G}_i}
\mathbb{I}\big[\tau(r_g)\in I(g)\big]\cdot
\mathbb{I}\big[\tau^{a}(r_g)-\tau(r_g)\le D\big]\cdot
\mathbb{I}\big[\mathrm{Judge}(r_g,\mathcal{A}(g))=1\big]
```

where $\tau^{a}(r_g)$ is the time at which the answer is complete and $D = 60$ s bounds the wait for a research answer.

**Latency and research behavior.** We also report the trigger latency $L^{\mathrm{trig}}(g)=\tau(\tilde{r}_g)-t^{\min}$, where $\tilde{r}_g$ is the first response about $g$ inside $I(g)$, the research latency $L^{\mathrm{res}}(g)=\tau^{a}(r_g)-\tau(r_g)$, the deep-research rate (DR, the ratio of trigger points answered with deep research), and the average number of false alarms per record after the request (FA).

## 📊 Main Results

Accuracy (%) on StreamDR, averaged over records.

| Method | Size | ENR | APR | STG | STT | CMO | DFR | CTC | Unans. | **Overall** |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ***(A) Turn-based MLLMs*** | | | | | | | | | | |
| GPT-6-Luna† | – | 44.6 | 49.3 | 19.6 | 34.3 | 40.7 | 38.2 | 45.6 | 93.1 | 44.6 |
| Qwen3.8-Omni-Flash† | – | 38.4 | 50.7 | 26.8 | 43.3 | 45.1 | 34.5 | 53.2 | 58.3 | 43.0 |
| Qwen3.8-27B | 27B | 31.2 | 46.3 | 16.1 | 22.4 | 30.6 | 20.0 | 14.3 | 63.2 | 30.6 |
| ***(B) Streaming video models*** | | | | | | | | | | |
| JoyAI-VL-Interaction | 8B | 17.0 | 20.9 | 5.4 | 3.0 | 5.9 | 5.5 | 0.0 | 25.0 | 11.0 |
| AURA | 8B | 14.3 | 26.9 | 3.6 | 6.0 | 6.1 | 1.8 | 1.1 | 8.3 | 9.5 |
| MiniCPM-o 4.5 | 9B | 8.9 | 16.4 | 3.6 | 4.5 | 4.2 | 10.9 | 4.0 | 25.0 | 9.3 |
| OneStreamer-4B | 4B | 7.1 | 10.4 | 0.0 | 1.5 | 8.2 | 3.6 | 5.8 | 0.0 | 5.1 |
| MMDuet2 | 3B | 6.2 | 4.5 | 5.4 | 3.0 | 1.8 | 5.5 | 4.0 | 4.2 | 4.4 |
| ***(C) StreamDR-Live (ours)*** | | | | | | | | | | |
| Qwen3.8-Omni-Flash† | – | 47.3 | 50.7 | 35.7 | 44.8 | 42.9 | 54.5 | 47.5 | 89.6 | **50.3** |
| Qwen3.8-27B | 27B | 26.8 | 47.8 | 23.2 | 28.4 | 40.1 | 29.1 | 24.6 | 57.6 | 34.0 |

ENR, APR and STG belong to Backward Grounding; STT and CMO to Forward Triggering; DFR and CTC to Cross-Time Tracking. Size is not disclosed for closed-source models. †Run without considering inference latency for closed-source models. Other rows run in real time.

<details>
<summary><b>Latency, deep-research rate, and false alarms</b></summary>

| Method | DR (%) | $L^{\mathrm{trig}}$ (s) ↓ | $L^{\mathrm{res}}$ (s) ↓ | FA ↓ |
|---|---:|---:|---:|---:|
| GPT-6-Luna† | 67.7 | 3.7 | 14.8 | 74.7 |
| Qwen3.8-Omni-Flash† | 46.6 | 1.7 | 24.7 | 11.0 |
| Qwen3.8-27B | 28.8 | 1.8 | 19.5 | 24.8 |
| JoyAI-VL-Interaction | 0.1 | 0.4 | – | 0.1 |
| AURA | 1.4 | 1.5 | – | 13.2 |
| MiniCPM-o 4.5 | 16.3 | 4.0 | 13.9 | 93.5 |
| OneStreamer-4B | 0.0 | 6.1 | – | 9.3 |
| MMDuet2 | 0.0 | 2.0 | – | 73.4 |
| Ours (Qwen3.8-Omni-Flash)† | 51.6 | 1.0 | 31.0 | 14.3 |
| Ours (Qwen3.8-27B) | 50.5 | 1.0 | 35.7 | 12.6 |

DR is the ratio of trigger points answered with deep research. $L^{\mathrm{trig}}$ and $L^{\mathrm{res}}$ are mean trigger and research latencies; –: fewer than 20 trigger points with deep research. FA is the average number of false alarms per record after the request.

</details>

<details>
<summary><b>Ablations on Qwen3.8-27B (real time, full set)</b></summary>

| Setting | Backward | Forward | Cross-Time | Unans. | Overall |
|---|---:|---:|---:|---:|---:|
| Qwen3.8-27B | 31.9 | 26.6 | 17.4 | 63.2 | 30.6 |
| *w/o* tools | 28.5 | 15.1 | 20.0 | 40.3 | 24.4 |
| *w/o* web tools | 26.4 | 13.5 | 12.0 | 47.9 | 22.2 |
| *w/o* memory | 32.8 | 28.0 | 15.8 | 59.0 | 30.6 |
| *w/o* video | 0.4 | 0.7 | 0.0 | 27.1 | 2.9 |
| *w/o* video and tools | 0.9 | 0.0 | 0.0 | 37.5 | 3.8 |

Each row removes one input or tool group from the full setting. "*w/o* web tools" keeps frame cropping and key-frame recall. "*w/o* memory" removes the summaries of earlier chunks. "*w/o* video" replaces every frame with a black frame.

</details>

### Key findings

- **Turn-based MLLMs transfer to streams.** Once adapted to our streaming pipeline, turn-based MLLMs reach 30.6% to 44.6% and outperform the streaming video models.
- **Streaming video models rarely research.** They score between 4.4% and 11.0%. Although trained to decide when to respond, they research at most 16.3% of the trigger points, so most of their responses lack knowledge that the stream does not show.
- **StreamDR-Live helps its backbones.** It raises Qwen3.8-27B from 30.6% to 34.0% in real time and Qwen3.8-Omni-Flash from 43.0% to 50.3%. With Qwen3.8-27B, the gains concentrate where research overlaps with the stream (CMO 30.6% → 40.1%, CTC 14.3% → 24.6%), and false alarms per record are halved (24.8 → 12.6).
- **Difficulty varies widely across sub-tasks.** STG is the hardest Backward sub-task (best 35.7%), as its clue lies in a small region of a past frame. In real time, CTC peaks at 24.6%, as each target is compared with a reference seen before the request.
- **The stream and the web are both needed.** Replacing every frame with a black frame lowers accuracy from 30.6% to 2.9%. Removing all tools lowers it to 24.4%, and keeping only local tools to 22.2%.
- **The bottleneck is the right fact about the right target.** For models that research often, most losses come from wrong or late research answers.
- **Research takes time.** Under a 30 s research time limit, StreamDR-Live drops to 19.7% and 30.3% with its two backbones; at the 60 s limit, StreamDR-Live with Qwen3.8-Omni-Flash outperforms all other models.

## 🎬 Demo

A demo video of StreamDR-Live with the Qwen3.8-Omni-Flash backbone, with one example per sub-task, will be linked here. The demo shows selected segments, with long waits fast-forwarded.

<!-- Demo video: add a link to StreamDR-Live_supp_demo.mp4 (or a hosted copy) here -->

## 📦 Dataset Access

The StreamDR dataset is **available on request**. To request access, **contact the corresponding author** [Yan Wang](mailto:ywang@cee.ecnu.edu.cn).

<!-- Contact email(s) to be added -->

## 📜 License

The license will be announced with the release. The videos remain the property of their original owners.

## 📝 Citation

## 🙏 Acknowledgements

A small portion of the StreamDR videos is adapted from [VideoDR](https://arxiv.org/abs/2601.06943) and [OVO-Bench](https://arxiv.org/abs/2501.05510). Our accuracy metric extends the proactive accuracy of [StreamArena](https://arxiv.org/abs/2608.05703) from a single alert to per-target intervals with a research time limit, and the hierarchical memory of StreamDR-Live follows [JoyAI-VL-Interaction](https://arxiv.org/abs/2606.14777). We thank the authors of these works.
