<div align="center">

# ✨ Awesome Gemini & Google AI Guide

**Bookmark this one and you're set: from Gemini App, AI Studio, and NotebookLM to Gemini CLI, Antigravity, Veo / Genie, and Gemma.**

A curated, continuously maintained guide to the entire Google AI ecosystem — consumer tools, multimodal creation, coding agents, APIs, and local open weights. Every entry carries a verification date; hands-on tested vs. untested is always separated.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/ai919/Awesome-Gemini?style=flat-square)](https://github.com/ai919/Awesome-Gemini)
[![GitHub last commit](https://img.shields.io/github/last-commit/ai919/Awesome-Gemini?style=flat-square)](https://github.com/ai919/Awesome-Gemini/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

[🇨🇳 中文版](README.md) · [🔥 Daily Radar](docs/radar.md) · [🚀 Getting Started (zh)](docs/getting-started.md) · [📖 Prompt Library (zh)](docs/prompts.md)

</div>

> ℹ️ The full guide is maintained in Chinese; this page is the English overview with the same curated picks. Issues and PRs in English are always welcome.
>
> 🆕 **Last updated 2027-01-01 (fact audit)**: verified Gemini 4 family naming, Genie 4, the NotebookLM → Gemini Notebook rename, and US subscription prices against Google official pages — added the previously missing **Gemini 4 Argon**, Nano Banana 3 (Dec 8) and Lyria 4 (Dec 15); Carbon announced Oct 28, generally available Nov 10; Plus $4.99 / Pro $19.99 (5 TB) / Ultra 5x $99.99 · 20x $199.99 per month (check official page).

---

## 🔥 This Week's Picks (2026-12-31 Launch Issue)

Theme: foundational Google AI open-source repos and ecosystem staples (star counts and licenses verified 2026-12-31, not individually hands-on tested):

- ⭐️⭐️⭐️ **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** `☁️ Official` `🔓 Open Source` `💻 Coding/Agent` — 110,474 stars, Apache-2.0. Google's official open-source terminal coding agent.
- ⭐️⭐️⭐️ **[google/langextract](https://github.com/google/langextract)** `☁️ Official` `🔓 Open Source` — 40,159 stars, Apache-2.0. Python library for structured extraction from unstructured text with source grounding.
- ⭐️⭐️⭐️ **[a2aproject/A2A](https://github.com/a2aproject/A2A)** `🔓 Open Source` `💻 Coding/Agent` — 27,143 stars, Apache-2.0. Agent2Agent open protocol for multi-agent interoperability (complements MCP).
- ⭐️⭐️⭐️ **[google/adk-python](https://github.com/google/adk-python)** `☁️ Official` `🔓 Open Source` `💻 Coding/Agent` — 22,904 stars, Apache-2.0. Google's code-first Agent Development Kit.
- ⭐️⭐️ **[teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py)** `🔓 Open Source` — 20,698 stars, MIT. Unofficial Python API and agentic skill for Gemini Notebook (note compliance and upstream-change risks).
- ⭐️⭐️ **[MODSetter/SurfSense](https://github.com/MODSetter/SurfSense)** `🔓 Open Source` `📱 Local` — 17,717 stars, Apache-2.0. Open-source, private NotebookLM alternative for confidential documents.

---

## 🧭 Start Here, by Audience

| You are | Start with |
| :--- | :--- |
| 🌱 New to Google AI | [Getting started (zh)](docs/getting-started.md): Free / AI Plus / Pro / Ultra tiers, AI Studio privacy, avoiding fake sites |
| 📚 Research & knowledge worker | [Gemini Notebook & Workspace AI (zh)](docs/notebooklm-workspace.md) + [Prompt library (zh)](docs/prompts.md) |
| 💻 Developer / agent builder | [Coding & agents (zh)](docs/coding-and-agents.md) + [Dev & deploy (zh)](docs/dev-and-deploy.md) |
| 🎨 Creator (image/video/music/worlds) | [Multimodal guide (zh)](docs/multimodal.md): Nano Banana 3 / Imagen 4, Veo 3.1, Lyria 4, Genie 4 |
| 🔓 Local / on-device builder | [Gemma & local deployment (zh)](docs/gemma-and-local.md): Gemma 4, Ollama, `gemma.cpp`, LiteRT |
| 🔭 Trend watcher | [Daily radar (zh)](docs/radar.md) + [Official news archive (zh)](docs/news.md) |

---

## ⭐ Highlights by Section

### 🌐 Official Entry Points
- **[Gemini](https://gemini.google.com/)** · **[Google AI Studio](https://aistudio.google.com/)** · **[Gemini Notebook (NotebookLM)](https://notebook.google.com/)** · **[Gemini API Docs](https://ai.google.dev/)** · **[Google Antigravity](https://antigravity.google/)** · **[Google Jules](https://jules.google/)** · **[Vertex AI](https://cloud.google.com/vertex-ai)** · **[Gemma](https://ai.google.dev/gemma)**

### 🛠️ Unified SDKs & Flagship Open Source
- **[googleapis/python-genai](https://github.com/googleapis/python-genai)** (4,176 stars, Apache-2.0) & **[googleapis/js-genai](https://github.com/googleapis/js-genai)** (1,746 stars, Apache-2.0) — Use the unified `google-genai` SDKs instead of the deprecated `google-generativeai`.
- **[google-gemini/cookbook](https://github.com/google-gemini/cookbook)** (18,355 stars, Apache-2.0) — Official API recipes and notebooks.
- **[google-antigravity/antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python)** (4,877 stars, Apache-2.0) — Official Antigravity Python SDK.
- **[firebase/genkit](https://github.com/firebase/genkit)** (6,766 stars, Apache-2.0) — Agentic app framework for JS, Go, Dart, and Python.
- **[google-deepmind/gemma](https://github.com/google-deepmind/gemma)** (5,988 stars, Apache-2.0) & **[google/gemma.cpp](https://github.com/google/gemma.cpp)** (7,126 stars, Apache-2.0) & **[google-ai-edge/LiteRT](https://github.com/google-ai-edge/LiteRT)** (3,802 stars, Apache-2.0).

### 🔭 Official Sources & Peer Lists
- Official feeds: [Google Blog](https://blog.google/) · [Google DeepMind](https://deepmind.google/) · [Google Cloud Blog](https://cloud.google.com/blog)
- Peer awesome lists: [Piebald-AI/awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli) (867 stars) · [ZeroLu/awesome-gemini-ai](https://github.com/ZeroLu/awesome-gemini-ai) (812 stars) · [langgptai/awesome-gemini-prompts](https://github.com/langgptai/awesome-gemini-prompts) (516 stars)
