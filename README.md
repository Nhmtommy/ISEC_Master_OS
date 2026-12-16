# ISEC: Integrated Software Engineering Curriculum

## Overview

A public, verifiable record of a self-taught software engineering independent study. It documents the execution of a first-principles curriculum focused on the core skills required to design, build, test, and ship reliable software.

The goal is not to cover everything. It is to become hireable and able to ship real products — depth in a core spine, one specialty, one shipped system.

## Lesson Standard

Every lesson follows the same five-step loop. Inside each lesson's folder (e.g., `Phase-1-Foundations/Day-051-Hash-Tables/`), you will find:

1. **`task.py`** — the first attempt, written before any explanation. Includes what broke.
2. **`notes.md`** — the mechanism trace (line by line, one concrete example) and the closed-book recall line.
3. **`build.py`** — the minimal correct solution, runnable, with the expected-output assertion the learner verified.
4. **`break/`** — 3–5 broken variants plus `diagnosis.md`: predicted failure, run result, root cause, fix.
5. **`transfer.py`** — a new problem in an unfamiliar context, solved without guidance.

**Modes** (recorded in `notes.md`): Full (all 5) · Brief (mechanism + transfer) · Drill (break + transfer) · Debug (break expanded to 8–10 bugs) · Deep dive (mechanism expanded + hard transfer).

**Rule:** no lesson is complete without §1 (the attempt) and §4 (the break). Those two build the skill.

## Lesson Numbering

Folder numbers are anchors to the original syllabus day tags (`Day-051`, `Day-116`), so any lesson can be requested by its original number. Skipped topics simply have no folder — the path is not contiguous on purpose.

## Curriculum Architecture

- **Phase 1 — Foundations** (~45 lessons, tags 1–90)
  Python fundamentals, Git, algorithmic math, systems awareness, data structures, algorithms, OS & concurrency concepts.
- **Phase 2 — Design, Data & Web** (~55 lessons, tags 91–238)
  Requirements, SOLID, architecture & patterns, web stack, databases, networking core, testing, security.
- **Phase 3 — Cloud, Ops & Specialty** (~25 lessons, tags 171–353)
  DevOps & SRE basics, one cloud provider deeply, career, and **one** chosen specialization.
- **Phase 4 — Capstone** (~60 lessons, tags 271–330)
  One real product, from requirements to production: design, sprint, test, harden, deploy, launch.

**Cut from the core path:** deep formal methods, proof-writing, calculus depth, CPU design & assembly, kernel-depth OS, big-org process (SAFe, CMMI), economics/entrepreneurship, and niche verticals as obligations (graphics, robotics, blockchain, quantum, bioinformatics, GPU/HPC).

## Repo Layout

```

ISEC/
├── Phase-1-Foundations/
│   ├── Day-001-What-SE-Really-Is/
│   ├── Day-002-Conditionals-Booleans/
│   ├── Day-051-Hash-Tables/
│   └── ...
├── Phase-2-Design-Data-Web/
├── Phase-3-Cloud-Ops-Specialty/
├── Phase-4-Capstone/
└── README.md

```

Each lesson folder:
```

Day-051-Hash-Tables/
├── task.py
├── notes.md
├── build.py
├── transfer.py
└── break/
├── variant_silent_bug.py
├── variant_edge_case.py
├── variant_perf.py
├── variant_boundary.py
└── diagnosis.md

```

## Professional Standards

- **Code quality:** PEP 8 compliant, modular, documented with WHY-only comments.
- **Version control:** Conventional Commits, meaningful messages, one commit per completed lesson.
- **Testing:** edge cases deliberately tested and documented; no code trusted until it has been run.
- **Documentation:** every lesson includes `notes.md` and a diagnosis pass.
- **Integrity:** core logic is written and understood by you. AI may explain, review, and suggest — never generate the logic for you.

## Environment

- **OS:** WSL2 (Ubuntu) / Linux Mint
- **Languages:** Python 3.11+, TypeScript/JavaScript, C (reading)
- **Editor:** Visual Studio Code

---

_"Correctness before cleverness. Readability before brevity. Test before trusting."_