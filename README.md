<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0f172a,100:2563eb&text=Omar%20Tayb&fontColor=ffffff&fontSize=44&fontAlignY=36&desc=Building%20software,%20AI%20tools%20and%20things%20with%20wires&descAlignY=57&descSize=16&animation=fadeIn" alt="Omar Tayb banner" />

<!-- [![CV](https://img.shields.io/badge/CV-View_my_CV-111827?style=for-the-badge\&logo=readme\&logoColor=white)](./Omar-Tayb-CV.pdf) -->
[![Projects](https://img.shields.io/badge/Projects-Explore_my_work-2563EB?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/Tayb0mar?tab=repositories)
[![HackerRank](https://img.shields.io/badge/HackerRank-View_my_profile-2563EB?style=for-the-badge\&logo=hackerrank\&logoColor=white)](https://www.hackerrank.com/profile/taybomar07)
[![Email](https://img.shields.io/badge/Email-Say_hello-EA4335?style=for-the-badge\&logo=gmail\&logoColor=white)](mailto:taybomar@outlook.com)

</div>

## 👋 About me

I'm an **Artificial Intelligence student based in Austria**, interested in software development, artificial intelligence and electronics. I come from a strong Business Information Systems background.

I mainly learn by building projects, testing ideas and figuring things out when they inevitably break.

- ⚖️ Currently building **deterministic RL environments** for multi-country European VAT & e-invoicing (`IT / DE / UK`) and post-training open-weight LLMs
- 🔌 Developing **[AegisLab](https://github.com/Tayb0mar/AegisLab)**, an Arduino environmental monitoring system
- 🎯 Interested in **Computing, Data Science and Artificial Intelligence**
- 🌍 Italian native with **C1 English**
- 🐛 Debugging strategy: stare at the code until it confesses

---

## 🧰 Tech stack

### I build with

<div align="center">

[![Main technologies](https://skillicons.dev/icons?i=js,html,css,php,mysql,cpp,git,github,vscode&perline=7)](https://skillicons.dev)

</div>

### Currently exploring further

<div align="center">

[![Learning technologies](https://skillicons.dev/icons?i=py,c,arduino&perline=3)](https://skillicons.dev)

</div>

---

## 🚀 Featured projects

### ⚖️ [Multi-Country EU VAT & E-Invoicing RL Environment](https://github.com/Tayb0mar/vat-eu-rl-eval-demo) *(Commercial / Evaluation Pack)*

A deterministic reinforcement learning environment and verifiable benchmark covering **430 structured accountancy task templates** and **5,000 deterministic variants** across **Italy (FatturaPA / SDI)**, **Germany (XRechnung / ZUGFeRD / UStG)**, and the **UK (VAT returns / CIS / construction reverse charge)**.

[![Demo repo](https://img.shields.io/badge/GitHub-vat--eu--rl--eval--demo-6d28d9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tayb0mar/vat-eu-rl-eval-demo)

- **430 canonical templates**: IT 142 / DE 144 / UK 144; 52 Easy / 274 Medium / 104 Hard
- **5,000 deterministic variants**, template-level splits: train **3,880** (338 templates) / val **560** (46) / test **560** (46)
- **Locked evaluation bank**: **92 distinct never-trained templates / 1,120 variants** (`val_dev`: 46 / 560; `test_hidden`: 46 / 560) with SHA-256 manifest and train-disjointness verification
- **4,930 deterministic checks** (1,477 requirements + 3,453 guards); **52 XML tasks** with original FatturaPA / XRechnung / ZUGFeRD builders + validators
- Strictly deterministic `Decimal`-only state and reward verification; zero floating-point drift; stateful tool/ledger simulation (`vat_world.py`, `vat_tools.py`, `vat_scorer.py`, `vat_validate.py`) and strict guards (guard violation → score 0.0)
- Covers domestic, intra-EU B2B reverse charge, non-EU import/export, VAT returns, ledger/payment entries, and XML/ledger error recovery
- Trained **Qwen/Qwen3.5-9B** for **25 GRPO steps** (full fine-tune, 128 rollouts/step):
  - Locked hidden test (560 unseen variants): pass@1 **70.9% → 79.3%** (**+8.4 pp**); mean score **78.4% → 84.6%**
  - Locked dev (560 variants): pass@1 **81.3% → 88.9%** (**+7.7 pp**); mean **86.6% → 91.7%**
  - Combined 1,120 locked variants: pass@1 **76.1% → 84.1%** (**+8.0 pp**)
  - n=1 deterministic evaluation, temperature 0; 0 errors on trained eval
- Clean-room provenance: **MIT** license for code / task data / docs / locked eval bank; fine-tuned checkpoint under **Apache-2.0** (derived from Qwen/Qwen3.5-9B; upstream notices retained)
- **Zero-friction demo repo**: [vat-eu-rl-eval-demo](https://github.com/Tayb0mar/vat-eu-rl-eval-demo) — `python demo.py`, stdlib-only, offline, no API key or GPU
- Full locked eval bank, complete 430/5,000 dataset, raw reports and trained checkpoint available privately on request: **taybomar@outlook.com**
- Synthetic benchmark/training asset — **not** tax advice, tax-filing software, or formally accountant-certified; rule snapshot 2026-12-27; see limitations report for caveats (n=1, DE hidden guard regression, training no-signal discards)

`Python` `Reinforcement Learning` `GRPO` `Qwen 3.5` `Decimal` `XML` `FatturaPA` `XRechnung` `ZUGFeRD` `VAT` `Accounting Automation`

---

### 📦 [ReproBox — Flight Recorder for Software Bugs](https://github.com/Tayb0mar/ReproBox)

A local-first debugging tool that records the context surrounding a software failure and packages it into a structured **Bug Capsule**.

Instead of trying to recreate a bug from memory, ReproBox captures useful evidence such as terminal output, Git state, commands and dependency information when the failure happens.

- Records commands and terminal output through a rolling buffer
- Captures incidents through the CLI, dashboard or Arduino controls
- Creates portable and checksummed `.rbx` Bug Capsules
- Generates failure fingerprints using Bug DNA
- Calculates a transparent Reproduction Score
- Supports controlled replay and GitHub issue drafts
- Redacts sensitive information before storing or analysing evidence

`TypeScript` `Node.js` `Express` `React` `Vite` `Python` `FastAPI` `SQLite` `Arduino` `C++`

---

### 🤖 [StudyAI — Study Assistant](https://github.com/Tayb0mar/StudyAiProject)

A full-stack study platform that turns uploaded notes and PDFs into summaries, quizzes and revision materials.

- React and Vite frontend
- Node.js and Express backend
- Google Gemini API integration
- File upload and PDF text extraction
- Revision based on weaker areas

`JavaScript` `React` `Vite` `Node.js` `Express` `Gemini API` `REST APIs`

---

### 🛡️ [AegisLab — Environmental Monitoring System](https://github.com/Tayb0mar/AegisLab)

An Arduino project that collects environmental readings and sends structured data to a Python dashboard.

- Temperature and humidity monitoring
- Light and motion detection
- LCD, LED and buzzer feedback
- JSON-formatted serial data
- Python dashboard and data visualisation

`Arduino` `C++` `Python` `FastAPI` `MySQL` `Sensors` `Serial Communication`

---

## 📍 Current status

```text
VAT RL Env / Eval Pack  ████████░░  Demo live — private package on request
ReproBox                █████████░  Active development
StudyAI                 ████████░░  In development
AegisLab                █████░░░░░  Building
Bug-free code           ░░░░░░░░░░  Research inconclusive
