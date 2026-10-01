# R&D Idea Engine

**MainbyteLabs | mr.mainbytelabs@gmail.com | github.com/MR-MainbyteLabs**

Execution-focused R&D research and stress-test tool. Point it at any company or product, generate improvement ideas from publicly available information, select the ones worth pursuing, and run them through an aggressive stress test before committing any time to them.

---

Option C (Ollama — Local) is the recommended starting point. Options A and B are functional implementations but have not been run through full end-to-end validation. Feedback and test reports welcome."
## Package Structure

```
rd-idea-engine/
├── README.md                  ← This file
├── DISCLAIMER.md              ← Read before choosing a version
│
├── option-a-openai/           ← Browser app — OpenAI API
│   ├── app.html
│   ├── proxy.py
│   ├── README.md
│   └── START.md
│
├── option-b-cli/              ← Terminal CLI — Anthropic API
│   ├── cli.py
│   ├── requirements.txt
│   ├── README.md
│   └── START.md
│
└── option-c-ollama/           ← Browser app — fully local, no cost
    ├── app.html
    ├── proxy.py
    ├── README.md
    └── START.md
```

---

## Start Here

**Read `DISCLAIMER.md` first.** It explains the differences between all three versions, which require third-party accounts, what each costs, and which to choose based on your situation.

Then go into the folder for your chosen version and follow its `START.md`.

---

## What the Tool Does

**Phase 1 — Research**
Pulls publicly available information on a target company or product (Research Mode), or accepts research you paste in yourself (Paste Mode).

**Phase 2 — Idea Generation**
Generates 8–15 distinct R&D improvement ideas scoped to focus areas you select. Each idea includes difficulty, time estimate, scope risk, and smallest working version.

**Phase 3 — Stress Test**
Evaluates selected ideas with BUILD NOW / DELAY / DROP verdicts, scores, friction ratings, hidden complexity analysis, and ranked output.

---
## Origin
This tool was converted from the Guided Build Framework (github.com/BleedingCodes/guided-build-framework) — a prompt-based system for idea generation and execution-focused evaluation. The framework defined the evaluation logic and stress test criteria. This repo is the full implementation: browser UI, local proxy, CLI, and three deployment options built from that foundation.

## Built by MainbyteLabs
Technical documentation and Python tooling for electronics labs and hardware teams — developed with AI, directed and tested by a working electronics technician.
https://github.com/MR-MainbyteLabs
