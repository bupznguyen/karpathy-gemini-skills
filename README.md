# Karpathy-Inspired Coding Guidelines for Gemini & Antigravity

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill_Ready-10b981.svg)](./skills/karpathy-gemini/SKILL.md)
[![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-GEMINI.md-4285f4.svg)](./GEMINI.md)

A focused `GEMINI.md` ruleset and **Antigravity Agent Skill** tailored specifically for **Gemini CLI**, **Antigravity IDE**, and stateless LLM code-review APIs, adapted from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls and [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills).

**English** | [Tiếng Việt](./README.vi.md)

---

## Why a Gemini & Antigravity Adaptation?

The original [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) ships `CLAUDE.md` (Claude Code) and `.cursor/rules/` (Cursor). Gemini coding agents and Antigravity IDE share the same four core LLM pitfalls—silent assumptions, overengineering, drive-by edits, and unverified "done" claims—plus two agent-specific failure modes:

1. **Unverified Extrapolation:** Guessing file contents, API signatures, or call sites instead of grounding every edit in read/search tool output.
2. **Context Window Bloat:** Sequentially dumping entire large files or noisy logs into the main thread, degrading reasoning across long sessions.

This repository adapts Karpathy's four principles into **five Gemini-native rules**:

| # | Principle | What It Prevents |
|---|---|---|
| **1** | **Grounded Reasoning Before Coding** | Silent assumptions, unseen-file guessing, hidden ambiguity |
| **2** | **Simplicity First** | Overengineered abstractions, speculative config flags, wrapper bloat |
| **3** | **Surgical Changes** | Orthogonal refactors, unintended formatting churn, broken dead-code deletions |
| **4** | **Evidence-First Goal-Driven Execution** | Claiming "fixed" without a failing repro + passing verification run |
| **5** | **Context & Tool Hygiene** | Dumping whole files into context, serial lookups, mixing local and live metrics |

See **[EXAMPLES.md](./EXAMPLES.md)** for concrete before-and-after cases across all five rules.

---

## Quick Install

### Option A: Antigravity IDE Skill (Global, Recommended)

Install the skill once so Antigravity discovers it across all workspaces:

**macOS / Linux:**
```bash
mkdir -p ~/.gemini/config/skills/karpathy-gemini
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/skills/karpathy-gemini/SKILL.md \
  -o ~/.gemini/config/skills/karpathy-gemini/SKILL.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\karpathy-gemini" | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/skills/karpathy-gemini/SKILL.md" `
  -OutFile "$env:USERPROFILE\.gemini\config\skills\karpathy-gemini\SKILL.md"
```

### Option B: Per-Project `GEMINI.md` (Gemini CLI & Antigravity Workspace)

**New project:**
```bash
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/GEMINI.md -o GEMINI.md
```

**Append to an existing `GEMINI.md`:**
```bash
printf "\n\n" >> GEMINI.md
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/GEMINI.md >> GEMINI.md
```

**Windows (PowerShell):**
```powershell
Invoke-WebRequest "https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/GEMINI.md" -OutFile "GEMINI.md"
```

### Option C: Stateless API System Prompt (~160 Tokens)

Calling Claude or Gemini over a stateless API for code reviews, architecture critiques, or refactoring? Append this compact block to your `system` prompt (skip it for pure vision/aesthetic tasks to save tokens):

```text
Apply Karpathy engineering discipline to every code or architecture review:
1. Think Before Coding: State assumptions explicitly, surface ambiguity/inconsistencies, and push back if a simpler approach exists.
2. Simplicity First: Prefer minimum code and zero speculative abstractions; if 200 lines can be 50 without losing clarity or speed, say so.
3. Surgical Changes: Scope proposed diffs strictly to the target bug or hot path; never touch working adjacent code, formatting, or unrelated dead code (flag it instead).
4. Goal-Driven Execution: Tie every recommendation to a concrete, reproducible verification check (repro test, exact invariant, or measured benchmark).
```

---

## Repository Layout

```text
karpathy-gemini-skills/
├── GEMINI.md                          # Drop-in workspace rule for Gemini CLI & Antigravity IDE
├── skills/
│   └── karpathy-gemini/
│       └── SKILL.md                   # Antigravity / Gemini Agent Skill package
├── EXAMPLES.md                        # Concrete before/after examples for all 5 principles
├── README.md                          # English documentation
├── README.vi.md                       # Vietnamese documentation
└── LICENSE                            # MIT License
```

---

## How to Tell It's Working

- **Smaller, cleaner diffs:** Every changed line maps directly to the request—no opportunistic reformatting.
- **Clarification before code:** Ambiguities and tradeoffs surface before files are modified.
- **No "trust me, it's fixed":** Every fix arrives with a concrete command and observed pass/fail evidence.
- **Sharper long sessions:** Targeted range reads and concise outputs keep reasoning accurate deep into a session.

---

## Tradeoff

These guidelines bias toward **precision and verifiability over raw speed**. For trivial one-line edits or obvious typos, use judgment—not every change needs a formal verification loop.

---

## Credits & License

- Inspired by [Andrej Karpathy's observations on LLM coding workflows](https://x.com/karpathy/status/2015883857489522876).
- Adapted from [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT License).
- Gemini CLI, Antigravity IDE Skill, and compact API adaptation maintained in [bupznguyen/karpathy-gemini-skills](https://github.com/bupznguyen/karpathy-gemini-skills).

Released under the [MIT License](./LICENSE).
