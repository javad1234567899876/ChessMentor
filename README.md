# ChessMentor

**An AI chess coach focused on helping beginners understand the game.**

ChessMentor aims to turn engine analysis into clear, practical lessons: what went wrong, what is threatened, which pieces are undefended, and what to consider next.

> **Project status:** early public preview. This repository currently contains project documentation and a Windows bootstrap package, not a complete, verified application source tree. The bootstrap package downloads/builds components on first run and requires internet access. A successful end-to-end Windows build has not yet been independently verified.

## Product direction

- Keep the chessboard at the center of the experience.
- Explain mistakes and threats in plain language.
- Recommend moves with a short explanation of the idea.
- Adapt lessons and exercises to the learner's level.
- Avoid overwhelming beginners with engine lines and technical metrics.

## Proposed architecture

- **Chess rules and engine:** legal-move validation and position analysis using established chess tooling such as Stockfish.
- **Coach logic:** converts verified position facts into teaching priorities and exercises.
- **Language layer:** explains those facts in natural, beginner-friendly language; it must not invent chess facts.
- **User interface:** a simple board-first experience.

The exact implementation and dependency versions are subject to repository audit and licensing review.

## Repository contents

- `README.md` — project overview and current limitations.
- `PROJECT_STATUS.md` — what exists and what remains unverified.
- `ROADMAP.md` — proposed development milestones.
- `CONTRIBUTING.md` — how to contribute.
- `docs/RECRUITMENT.md` — volunteer recruitment text.
- `docs/OUTREACH_PLAYBOOK.md` — researched contributor channels, community rules, and outreach log.

## Getting involved

Start at the [volunteer contributor call](https://github.com/javad1234567899876/ChessMentor/issues/7), or choose a concrete [starter task](https://github.com/javad1234567899876/ChessMentor/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22). Read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting code. Before contributing substantial changes, please discuss them in an issue.

## Licensing

This repository's documentation and bootstrap materials should not be interpreted as relicensing upstream software or bundled dependencies. The upstream ChessGpt project has been identified as AGPL-3.0-only in an earlier review, and Stockfish is GPL-3.0; exact versions, notices, model terms, and distribution obligations must be verified before redistributing a combined product. See [PROJECT_STATUS.md](PROJECT_STATUS.md).

## Current honesty note

Do not describe ChessMentor as production-ready or fully tested. The project is seeking contributors for engineering review, chess pedagogy, UI/UX, packaging, and QA.
