---
marp: true
theme: default
paginate: true
size: 16:9
title: Vibe Coding — An Intro
author: Romeo Kienzler
backgroundColor: "#fafafa"
style: |
  section {
    font-family: 'Inter', -apple-system, sans-serif;
  }
  h1 {
    color: #4f46e5;
  }
  h2 {
    color: #6366f1;
  }
  code {
    background: #eef2ff;
    padding: 0.1em 0.3em;
    border-radius: 4px;
  }
---

<!-- _class: lead -->

# Vibe Coding
### Building software at the speed of thought

**Romeo Kienzler**
STSM, Research Engineer — AI and Quantum for Optimization
IBM Research Europe, Zurich / Rüschlikon

---

## What is Vibe Coding?

> "Just describe what you want — let the AI write it."
> — Andrej Karpathy, 2025

- A new style of software creation
- Natural language replaces boilerplate
- The developer becomes a **director**, not a typist
- The IDE becomes a **conversation**

---

## The Old Loop

1. Read docs
2. Open editor
3. Type code
4. Run / debug
5. Repeat

⏱️ Hours of friction per feature.

---

## The Vibe Loop

1. **Describe** the intent
2. **Review** the diff
3. **Steer** with feedback
4. Ship

⚡ Minutes from idea to running code.

---

## Why now?

- LLMs are good enough to write *real* code
- Agentic harnesses can run tools, tests, browsers
- Tight feedback loops: edit → run → observe → correct
- Token costs are collapsing

---

## The Stack

| Layer       | Examples                                                              |
|-------------|-----------------------------------------------------------------------|
| Model       | Claude Opus 4.x, Fable 5, Granite 3.x, Granite Code                   |
| Harness     | Claude Code, Cursor, Aider, IBM Bob, Project Wisdom                   |
| Tools       | Bash, Edit, Web, MCP servers, Ansible Lightspeed                      |
| Governance  | CLAUDE.md, persistent notes, watsonx.governance, AI guardrails        |

---

## What you still own

- 🧭 **Taste** — what good looks like
- 🎯 **Intent** — what problem actually matters
- 🛡️ **Judgement** — when to push back on the model
- 🔍 **Review** — reading the diff, not skimming

The model writes; **you** decide.

---

## Anti-patterns

- Accepting code you don't understand
- Skipping tests because "it looked right"
- Letting the agent invent requirements
- No version control hygiene

Vibe ≠ vibes-only. The rigor stays.

---

## Next level: vibe your agent

From **vibing the app** → to **vibing the agent that builds it**.

- The agent generates code itself
- Runs the code, observes errors, lets the LLM fix them — and keeps track of what still needs to be achieved
- Needs clear **guardrails** (baked in, human-reviewed) so generated code doesn't misbehave
- Raises real **security and ethical** questions

---

![bg contain](images/agent-loop.png)

---

![bg contain](images/agent-loop-2.png)

---

<!-- _class: lead -->

> "If you look at what we've implemented so far, please suggest some directions we can improve the application for better optimization results."

---

![bg contain](images/result-1.png)
![bg contain](images/result-2.png)

---

<!-- _class: lead -->

> "Implement all, one by one, one commit/push per suggestion, run tests and evaluate performance per iteration, create a summary table at the end."

---

![bg contain](images/summary-table.png)

---

<!-- _class: lead -->

# Thanks

Questions? Ideas? Let's vibe.
