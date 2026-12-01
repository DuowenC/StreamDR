<p align="center">
  <img src="assets/streamdr-banner.gif" alt="StreamDR" width="100%">
</p>

<div align="center">

<h1>StreamDR: Benchmarking Deep Research on Streaming Video</h1>

<!-- Authors: to be added -->

<a href="https://arxiv.org/abs/2611.41405"><img src="https://img.shields.io/badge/arXiv-2611.41405-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="Paper: arXiv 2611.41405"></a>
<a href="https://github.com/DuowenC/StreamDR"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Code: GitHub"></a>
<a href="#-demo"><img src="https://img.shields.io/badge/Demo-video-2456E8?style=for-the-badge" alt="Demo video"></a>
<a href="#-dataset-access"><img src="https://img.shields.io/badge/Dataset-on_request-0B1F4D?style=for-the-badge" alt="Dataset on request"></a>

</div>

## 🔥 News

- **[2026-12-01]** 🎉 StreamDR and the StreamDR-Live demo are released. The dataset is available on request.
- **[2026-11-30]** 📄 Paper submitted to [arXiv](https://arxiv.org/abs/2611.41405).

## 🎬 Demo

[▶ Watch the StreamDR-Live demo](assets/StreamDR-Live_demo_github.mp4)

<p align="center"><sub>StreamDR-Live with the Qwen3.8-Omni-Flash backbone on one example per sub-task: the observer keeps watching while the research agent works in the background. Selected segments; long waits are fast-forwarded.</sub></p>

<p align="center"><sub><b>0:02</b> ENR · <b>0:26</b> APR · <b>0:47</b> STG · <b>1:12</b> STT · <b>1:35</b> CMO · <b>2:19</b> DFR · <b>2:47</b> CTC · <b>3:30</b> Unanswerable</sub></p>

## ✨ Overview

<p align="center">
  <img src="assets/fig1_teaser.png" alt="Streaming video QA, offline video deep research, and streaming deep research" width="62%">
</p>

<p align="center"><sub><b>Streaming deep research.</b> (a) Streaming video QA answers from what is on screen. (b) Offline video deep research searches after the whole video has been seen. (c) In a stream, the moment of asking decides what evidence exists and when to research, and lookups on different targets can overlap.</sub></p>

**StreamDR** is, to our knowledge, the first benchmark designed for streaming deep research: every answer needs both the video stream and external knowledge. It spans **522 videos** and **1,029 trigger points**, with seven sub-tasks in four scenarios defined by the timing between the evidence and the request. We also propose **StreamDR-Live**, an architecture that keeps watching the stream while it conducts research.

## 🧩 Benchmark

<p align="center">
  <img src="assets/fig2_taxonomy.png" alt="Scenarios and sub-tasks of StreamDR" width="100%">
</p>

<p align="center"><sub><b>Four scenarios, seven sub-tasks</b>, each shown with one example record. <b>Backward Grounding</b>: ENR, APR, STG · <b>Forward Triggering</b>: STT, CMO · <b>Cross-Time Tracking</b>: DFR, CTC · <b>Unanswerable</b>. Red borders mark the evidence time; green bars are response windows.</sub></p>

<p align="center">
  <img src="assets/fig4_stats.png" alt="Video domains and durations" width="72%">
</p>
<p align="center">
  <img src="assets/fig6_stats_supp.png" alt="Request time, request vocabulary, and sub-task ratios" width="100%">
</p>

<p align="center"><sub><b>Statistics.</b> Top: video domains and durations. Bottom: request time, request vocabulary, and the share of each sub-task.</sub></p>

<details>
<summary><b>Comparison with related benchmarks</b></summary>
<br>
<p align="center">
  <img src="assets/tab1_comparison.png" alt="Comparison with related benchmarks" width="85%">
</p>

</details>

## 🤖 StreamDR-Live

<p align="center">
  <img src="assets/fig3_streamdr_live.png" alt="Overview of StreamDR-Live" width="100%">
</p>

<p align="center"><sub>Every second, the <b>observer</b> sees the newest frame with its memory and stays silent, responds, or hands a task to the <b>research agent</b>, which investigates in the background with recent frames, key frames, and search tools. Research on one target can overlap the next.</sub></p>

## 📊 Results

<p align="center">
  <img src="assets/tab3_main_results.png" alt="Accuracy on StreamDR" width="85%">
</p>

- 📉 **Streaming video models rarely research** and score at most 11.0%.
- 🔁 **Turn-based MLLMs transfer to streams**, reaching 30.6% to 44.6% in our streaming pipeline.
- 🚀 **StreamDR-Live strengthens its backbones**: Qwen3.8-27B from 30.6% to 34.0% in real time, Qwen3.8-Omni-Flash from 43.0% to 50.3%.

<p align="center">
  <img src="assets/fig5_analysis.png" alt="Analysis on StreamDR" width="100%">
</p>

<p align="center"><sub>(a) Where targets are lost. (b) Premature responses that are correct in content, by delay after the request. (c) Accuracy under shorter research time limits.</sub></p>

<details>
<summary><b>Latency and ablations</b></summary>
<br>
<p align="center">
  <img src="assets/tab4_latency.png" alt="Deep research rate, latencies and false alarms" width="48%">
  <img src="assets/tab5_ablation.png" alt="Ablations on Qwen3.8-27B" width="48%">
</p>

</details>

## 📦 Dataset Access

The StreamDR dataset is **not publicly downloadable**. Anyone interested in accessing it should **contact the authors by private email**.

Contact: [duowen_chen@hotmail.com](mailto:duowen_chen@hotmail.com).

## 🙏 Acknowledgments

Part of our videos is adapted from [VideoDR](https://arxiv.org/abs/2601.06943) and [OVO-Bench](https://arxiv.org/abs/2501.05510). Our metric builds on [StreamArena](https://arxiv.org/abs/2608.05703), and StreamDR-Live's memory follows [JoyAI-VL-Interaction](https://github.com/jd-opensource/JoyAI-VL-Interaction).

## 📝 Citation

```bibtex
@misc{streamdr2026,
  title  = {{StreamDR}: Benchmarking Deep Research on Streaming Video},
  author = {Duowen Chen and Xudong Xie and Teng Yihua and Jihao Wu and Minghui Liao and Dandan Tu and Yan Wang},
  year   = {2026},
  eprint = {2611.41405},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url    = {https://arxiv.org/abs/2611.41405}
}
```
