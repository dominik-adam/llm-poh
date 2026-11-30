# AGENTS.md — `llm-poh` (LLM Pilot's Operating Handbook)

Build brief for coding agents. Read fully before starting.

## Goal

An interactive learning site about large language models, written and structured like an aircraft
**Pilot's Operating Handbook (POH)**: easy to read, precise, scannable, with checklists and warnings.
It covers the history, how a chatbot works today, where and how to run models, and the commercial and
open options. Readers: developers and technical people new to LLMs. Language: English.

URL: `https://learn.dominikadam.sk`. Static Astro + MDX site; shares design tokens with the gallery.

## Portfolio rules (shared by every repo)

This repo is one piece of Dominik Adam's AI-engineering portfolio (github.com/dominik-adam). The goal of
the whole portfolio is to get hired as an **AI engineer (applications)**: show that the author can build,
**measure** and ship AI systems. Repos are loosely connected: each one must build, run and be useful on
its own; integrations with sibling repos are optional and documented.

**Sibling repos:** `infra` (VPS, Caddy, deploy workflow, status page), `dominikadam.sk` (gallery),
`race-control` (RAG), `pit-wall` (agent, Java), `scrutineer` (eval tool), `model-gateway` (LLM gateway),
`suspect-lm` (fine-tuned model), `interrogation` (game), `llm-poh` (learning site), `dominik-adam` (profile).

### Hard constraints
- **0 EUR running cost.** Use open-source models, Ollama, or free API tiers (Gemini, Groq, Mistral
  "Experiment", GitHub Models, OpenRouter `:free` models). Never require a paid key. A Claude Pro
  subscription is **not** an API key and must never be wired into an app.
- **Runs locally without any API key** (Ollama or a local model), so a reviewer can clone and run it.
- Free-tier limits are real: cache responses, rate-limit public endpoints, degrade gracefully.
- Before relying on any external API, model licence or free tier, **verify its current terms, limits and
  licence at build time** and record what you found (with the date) in `docs/decisions/`.
- Local dev GPU is an RTX 3050 Ti laptop (4 GB VRAM). Heavy training goes to free Kaggle/Colab.
- Production host: a single VPS with **4 GB RAM**, apps on `*.dominikadam.sk`. Every container has a
  memory limit. No LLM inference on the VPS except the small quantized model served by `model-gateway`.
- Public demos call LLMs through `model-gateway` (OpenAI-compatible) when deployed; locally they call
  Ollama directly. The LLM base URL / model / key come from environment variables.

### Engineering standards
- **README sells the project:** problem, live link or GIF, architecture diagram (Mermaid), results with
  real numbers, trade-offs considered, how to run. Many reviewers only read the README. Keep it honest:
  never invent numbers; placeholders stay visibly marked `TBD` until measured.
- **Evals and tests are the differentiator.** Every AI behaviour has a measured metric. Unit tests for
  deterministic code. CI on GitHub Actions runs lint, type checks and tests on every push and PR.
- Python: 3.12+, `uv`, `ruff` (lint + format), `mypy --strict` or `pyright`, `pytest`.
  TypeScript: `strict`, ESLint, Prettier, Vitest. Java: Gradle, JUnit 5, Spotless.
- Config via environment variables; commit `.env.example`, never `.env` or secrets.
- Docker images are built in CI **for `linux/arm64` (the VPS is ARM)** and pushed to GHCR; the VPS never builds. Deployment goes through the
  reusable workflow in the `infra` repo.
- `portfolio.json` at the repo root stays up to date (feeds the gallery card; schema in the
  `dominikadam.sk` repo). Update `headline_metric` when real results exist.
- Architecture decisions go in `docs/decisions/NNNN-title.md` (short ADRs).
- Licence: MIT for code unless the brief says otherwise. Respect data/model licences and say so in the README.
- Commits: small, conventional-commit style messages. Never add `Co-Authored-By` or "Generated with" lines.

### How to work in this repo
1. Read this whole file first. Work milestone by milestone, in order.
2. A milestone is done only when **all** its acceptance criteria pass and CI is green.
3. When a decision is not covered here, pick the simplest option that keeps the constraints above,
   write a short ADR, and continue. Ask the owner only for things that are genuinely theirs to decide
   (accounts, secrets, spending, public posting).
4. Keep the README in sync with what actually exists.

## Structure (fixed: the nine POH sections)

| § | Section | Contents |
|---|---|---|
| 1 | General | What an LLM is; history: ELIZA → statistical NLP → word2vec → seq2seq/attention → Transformer (2017) → GPT/BERT → scaling → instruction tuning/RLHF → today's frontier and open models; glossary entry point |
| 2 | Limitations | Context windows, knowledge cutoff, hallucination, non-determinism, arithmetic/counting, bias, cost |
| 3 | Emergency procedures | Hallucination, prompt injection, data leakage, runaway agents, jailbreaks — each as a checklist: *recognise → contain → fix* |
| 4 | Normal procedures | Prompting, structured output, RAG, tool use, agents, MCP. Worked examples: race-control (RAG), pit-wall (agent) |
| 5 | Performance | Benchmarks and their limits, evals, LLM judges and calibration, latency and cost. Worked example: scrutineer |
| 6 | Weight & balance | Parameters, precision and quantization, KV cache, VRAM/RAM math. **VRAM calculator** |
| 7 | Systems description | Tokenizer, embeddings, attention, transformer block, pre-training, fine-tuning/LoRA, RLHF/DPO, decoding; **how a chatbot answers one message** |
| 8 | Handling & servicing | Running locally (Ollama, llama.cpp, LM Studio, WebGPU), serving (vLLM, TGI, llama.cpp server), gateways, monitoring. Worked examples: model-gateway, suspect-lm |
| 9 | Supplements | Commercial APIs and open-weight families, licences, pricing models, data-privacy and EU AI Act basics — **every fact dated and sourced** |

Plus: quick-reference cards (one-page summaries per section, printable), glossary, "about this handbook".

## Writing style (enforced in review)

- Numbered paragraphs (`7.3.2`), short sentences, defined terms on first use, one idea per paragraph.
- Callout components: **WARNING** (can cause failure/harm), **CAUTION** (can cause poor results),
  **NOTE** (useful context) — used as in real POHs, not decoration.
- Checklists with challenge–response layout ("Context window ......... CHECK fits prompt + output").
- Technically precise: formulas where useful (e.g. VRAM ≈ params × bytes/param + KV cache), no hype.
- **Freshness:** any fast-changing fact (models, prices, limits, licences) uses a `<Fact verified="2026-12-01"
  source="https://...">` component. CI flags facts older than 6 months and checks links.
- Content may be drafted with AI help but every technical claim is checked against a primary source
  (papers, official docs); sources listed per page.

## Interactive widgets (v1 ships all four; all in-browser, no server)

1. **Tokenizer playground:** type text, see tokens + IDs for 3–4 real tokenizers (via transformers.js /
   tiktoken WASM); token count comparison, incl. how Czech or other languages cost more tokens than English.
2. **Sampling lab:** a tiny real model (transformers.js, e.g. a ~100M-parameter model) shows the
   next-token probability distribution; sliders for temperature, top-p, top-k; sample step by step.
3. **VRAM calculator:** parameters, precision/quantization, context length, batch → weights + KV cache +
   overhead; "fits on" presets (4/8/12/16/24/80 GB) and common models. Formulas shown and unit tested.
4. **Chatbot request trace:** animated, step-by-step walkthrough of one message: chat template →
   tokenize → embed → N transformer blocks (attention visualised) → logits → sample → detokenize →
   stream. Scroll- or step-driven, works without WebGPU (precomputed data is fine).

Widgets are islands (lazy-loaded), keyboard accessible, with a text fallback describing what they show.

## Design

Aviation-manual look: off-white paper / dark cockpit mode, monospace section numbers, condensed
headings, thin rules, tabbed section edges in the nav, printable CSS for quick-reference cards.
Lighthouse ≥ 95; WCAG AA.

## Milestones

1. **Skeleton:** Astro + MDX, design tokens, layout, nav with section tabs, callout/checklist/Fact
   components, CI (build, link check, freshness check, Lighthouse).
2. **VRAM calculator + §6** (smallest complete vertical slice). Deploy early.
3. **§7 + tokenizer playground + chatbot request trace.**
4. **§1, §2, §3** + glossary.
5. **Sampling lab + §4, §5, §8** with links to the portfolio projects.
6. **§9** (dated facts), quick-reference cards, OG images, README with screenshots.
