# Project status

Last updated: 2026-12-30

## Current state

This repository is a public project home and early contributor entry point. It is not yet a complete application source repository.

The earlier Windows ZIP package is a bootstrapper/launcher. It contains scripts and notes that fetch/build dependencies and the upstream project during first run; it is not a self-contained executable and is not the full source tree.

## Confirmed limitations

- End-to-end installation and execution on a clean Windows machine have not been independently verified.
- The current launcher was previously reviewed as using a fixed Qwen3.5-4B GGUF Q4_K_M model choice; automatic 4B/9B selection based on available RAM was not implemented in that reviewed version.
- Internet access and substantial disk space are required for first-run downloads/builds.
- No claim is made here that a working integrated Stockfish + language-model coach is already delivered.

## Proposed technical direction

1. Use a chess engine and rules library for factual position analysis and legal moves.
2. Build a deterministic coach layer that identifies teachable moments.
3. Pass only validated facts to the language model for plain-language explanation.
4. Keep beginner-facing UI simple and board-first.
5. Add tests for tactical facts, explanations, and lesson selection.

## Licensing and provenance review required

Earlier project review identified:
- upstream ChessGpt as AGPL-3.0-only;
- Stockfish as GPL-3.0;
- Qwen model weights as requiring separate model-license verification.

These are preliminary identifiers, not a completed legal audit. Before distributing binaries or model weights, verify the exact upstream commits, dependency versions, notices, model license, and obligations for modified/combined distribution. Preserve upstream attribution and license files. Do not remove or replace upstream license terms.

## Immediate work needed

- [ ] Import and audit the actual application source tree.
- [ ] Pin exact upstream commit and dependency versions.
- [ ] Complete license and NOTICE inventory.
- [ ] Verify clean Windows installation and runtime.
- [ ] Add automated tests and CI.
- [ ] Document supported hardware and model requirements.
- [ ] Implement beginner-oriented coach explanations and exercises.
