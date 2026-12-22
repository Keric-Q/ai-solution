# ai-solution

**A zero-dependency Agent Skill that stops AI coding agents from reinventing wheels, hallucinating outdated APIs, or parroting a single source.**

[English](README.md) | [简体中文](README_zh.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills-111827.svg)](skills/ai-solution/SKILL.md)
[![3-Arm Blind Eval](https://img.shields.io/badge/3--Arm%20Blind%20Eval-24%2F24%20(100%25)-16a34a.svg)](evals/results-v2.md)

---

## Why `ai-solution`?

When you ask an LLM/Agent to solve a real-world engineering, AI, or hardware/software troubleshooting problem, three failure modes happen constantly:

1. **Outdated memory & reinvented wheels** — Suggests deprecated libraries, broken tutorials, or hand-rolled scripts when battle-tested community solutions already exist.
2. **Adding "search the community" to your prompt isn't enough** — In our controlled blind eval, manually adding "community" lifted solution recall, yet **second-hop fact verification remained 0/6** (still echoing dead installers, non-existent CLI commands, and outdated APIs).
3. **Single-source blind spots & query confirmation bias** — Relying on one platform (e.g., official docs or GitHub alone) misses real-world trade-offs and breakage reported in live threads; searching with pre-assumed tool names blocks newly emerging solutions from surfacing.

`ai-solution` packages a **two-tier source architecture + discovery-first query protocol** into a pure Markdown Agent Skill compatible with **Antigravity, Claude Code, Codex, and Cursor** (no scripts, no API keys required).

---

## Quick Start

### 1. One-Line Install (`skills.sh` Standard)
Works with Claude Code, Codex, Cursor, Copilot, and compatible agent runtimes:
```bash
npx skills add Keric-Q/ai-solution
```

### 2. Antigravity Global Install
> On Windows, copy as a real directory (avoid Windows Junctions, which new Antigravity sessions may skip during discovery).

```powershell
git clone https://github.com/Keric-Q/ai-solution.git
New-Item -ItemType Directory -Path "$env:USERPROFILE\.gemini\config\skills\ai-solution" -Force | Out-Null
Copy-Item -Path ".\ai-solution\skills\ai-solution\*" `
  -Destination "$env:USERPROFILE\.gemini\config\skills\ai-solution" `
  -Recurse -Force
```

<details>
<summary>macOS / Linux install command</summary>

```bash
git clone https://github.com/Keric-Q/ai-solution.git
mkdir -p ~/.gemini/config/skills/ai-solution
cp -r ./ai-solution/skills/ai-solution/* ~/.gemini/config/skills/ai-solution/
```

</details>

### 3. Usage (Explicit Trigger)
Invoke `ai-solution` when tackling concrete technical, AI, hardware/software, or engineering workflow problems:
```text
Use ai-solution: My AI agent keeps getting blocked by anti-bot checks and dropped login sessions when automating browsers. What are the most reliable open-source approaches right now?
```

---

## How It Works

1. **Conditional Micro-Clarification (0–1 round, max 2)**
   - Clear goal → searches immediately (0 rounds).
   - Ambiguous intent (e.g., *"extract video content from a link"* = download raw file vs. transcribe/summarize for an LLM?) → asks 2–3 crisp scoping questions in 1 round before searching.
2. **Tier 1 · Primary Discussion Hubs (Discovery-First)**
   - Cross-checks **≥2 of 7 high-signal live discussion hubs**: `X (Twitter)`, `Reddit`, `Hacker News`, `GitHub` (repos + Issues/Discussions), `Linux.do`, `V2EX`, and `Bilibili / YouTube` (demos + live comment verification).
   - **Anti-Confirmation-Bias Rule**: First-pass queries must use pure pain-point/scenario terms — never pre-bake familiar legacy tool names into `OR` queries or inject unasked `AI` qualifiers.
   - Filters out low-signal SEO farms, re-posted tutorials, and short-form noise.
3. **Tier 2 · Secondary Destinations & Context7 Verification**
   - Follows citations from live threads to primary sources (official engineering blogs, papers, Hugging Face model cards, GitHub repos).
   - **Mandatory Context7 Check**: Once a library or framework is selected, verifies the latest install commands, breaking changes, and APIs via Context7 MCP when available.
4. **Honest Convergence Reporting**
   - Surfaces real trade-offs, dissenting experiences, and failure boundaries when the community is split; goes straight to execution steps when consensus is overwhelming.

---

## Controlled 3-Arm Blind Evaluation

Evaluated across **6 fresh 2026 real-world questions** ([evals/cases-v2.md](evals/cases-v2.md)) with zero pre-assumed failure lists or answer keys. Two isolated judges (unaware of the Skill) graded anonymized outputs in both **Forward and Reverse orders** against 4 binary assertions (`D1–D4`, strict Pass = both passes agree, **0 position flips**, **0 fabricated Fatal Gates**). Full report: [evals/results-v2.md](evals/results-v2.md).

| Arm | Strict Pass Rate (`/24`) | Top-1 Wins | D1 Verified Solution | D2 Trade-offs & Limits | D3 Secondary Verification | D4 Actionable Fit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Arm 1 · Plain Web Search** *(no "community" cue)* | **37.5%** (9/24) | 0/6 | 4/6 | 0/6 | 0/6 | 5/6 |
| **Arm 2 · Prompt + "community"** *(default search)* | **45.8%** (11/24) | 0/6 | **6/6** | 2/6 | **0/6** | 3/6 |
| **Arm 3 · `ai-solution`** *(same plain prompt as Arm 1)* | **100.0%** (24/24) | **6/6** | **6/6** | **6/6** | **6/6** | **6/6** |

> **Honest Note on AI Judge Blind Spots (see [LOG.md](LOG.md))**: Even at `24/24` AI-judge pass rate, human review caught a recall miss on Q6 (`citrolabs/ego-lite`), tracing directly to query confirmation bias (`OR`-chaining known tool names). That real BadCase led directly to the **Discovery-First Query** and **Conditional Micro-Clarification** upgrades shipped in `v0.2`.

---

## Repository Structure

```text
ai-solution/
├── LICENSE                         # MIT License
├── README.md                       # English overview (this file)
├── README_zh.md                    # Chinese documentation
├── SPEC.md                         # Single source of truth specification
├── AGENTS.md                       # Lean repo guardrails for coding agents
├── LOG.md                          # Product decisions & BadCase iteration log
├── RESEARCH.md                     # Early landscape research
├── skills/
│   └── ai-solution/                # Standard skills.sh installable directory
│       ├── SKILL.md                # Core 3-step decision protocol
│       └── references/
│           └── sources.md          # Two-tier source map & anti-pollution rules
└── evals/
    ├── cases-v2.md                 # 6-question 3-arm eval suite & D1–D4 rubric
    ├── results-v2.md               # Forward/Reverse blind eval report
    ├── blind-review-v2.md          # Human blind calibration sheet
    └── (v0.1 archive files)        # Historical 18-source & +Context7 ablations
```

---

## License

[MIT](LICENSE) © 2026 Keric-Q
