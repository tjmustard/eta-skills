---
name: hacf-handoff-packager
description: Generate a complete, multi-file HACF software factory handoff suite (Master Handoff, Living Master Plan, and individual v0.1.0 through v1.0.0 milestone and point-release specifications) and package all files into a downloadable ZIP archive. Use when the user asks to create handoff documents for their HACF rig, turn a research or engineering plan into versioned implementation specs (v0.1.0, v0.2.0, v0.9.x, v1.0.0), or zip up markdown handoff specifications.
---

# HACF Handoff Packager

Generate a self-contained, zero-ambiguity suite of Markdown engineering specifications for an autonomous HACF software factory rig and package them into a single downloadable ZIP file.

## When to Use

- The user asks for handoff documents, implementation specs, or a versioned build roadmap for their HACF coding rig or multi-agent software factory.
- The user asks to break a project design or research discussion into `v0.1.0`, `v0.2.0`, `v0.9.x`, and `v1.0.0` subversions and point releases.
- The user wants a downloadable `.zip` archive of Markdown specification files ready to drop into `docs/handoff/`.

## Core Principles & Guardrails

1. **Zero Ambiguity ("Treat the Rig Like It Needs Explicit Specs"):** Never leave placeholders, "TBD", or vague instructions. Specify exact file paths, module names, class/function signatures, data schemas, units, licensing boundaries, and verifiable acceptance tests for every milestone.
2. **Strict License & Clean-Room Hygiene:** Always enforce permissive licensing (`MIT` or `Apache-2.0`) and explicitly prohibit copyleft dependencies (`ASE`, `GPL`, `AGPL`, `LGPL`) unless the user states otherwise. When reusing patterns from sibling repositories, specify external runtime invocation or clean-room boundaries so copyleft code is never bundled.
3. **Never Nest Triple-Backtick Code Fences Inside Markdown Documents:** Inside individual `.md` files, use 4-space indentation for directory trees and code blocks rather than triple backticks so outer Markdown renderers and parsers never break prematurely.
4. **No Em Dashes or Unverified Citations:** Use commas, colons, or parentheses instead of em dashes, and never invent references or DOIs.

## Workflow Steps

### Step 1: Confirm Scope & Version Cadence (Only If Ambiguous)
If the user has not already specified the target repository name, license, external dependencies/calculators, and milestone cadence, ask at most 4 concise questions before generating the suite. When the user has already provided the architecture and version cadence in the conversation, proceed immediately to Step 2.

### Step 2: Design the File Suite Structure
Produce a complete set of standalone Markdown files tailored to the project:

1. **`<Repo-Name>_Master_Handoff.md`:**
   - Executive summary & mission.
   - Hard engineering, licensing, and clean-room constraints.
   - Complete ASCII repository directory tree (4-space indented).
   - Full version roadmap table mapping every version (`v0.1.0` through `v1.0.0`, including `v0.9.x` point releases if benchmarking/evaluation is part of the project).
   - Embedded template for `<Repo-Name>_Living_Master_Plan.md`.
2. **`<Repo-Name>_Living_Master_Plan.md`:**
   - Project Objectives, Current Hypotheses & Architecture, Actionable Steps, Known Constraints & Open Questions, The Graveyard, Custom Commands, and Change Log.
3. **Individual Milestone Files (`v0.1.0.md`, `v0.2.0.md`, ..., `v1.0.0.md`):**
   - Each milestone file must include:
     - **Objective:** Concrete deliverable and scope boundary.
     - **Reuse / Dependency Boundaries:** Explicit rules on what to borrow or isolate.
     - **Files to Create / Update:** Exact relative paths.
     - **Detailed Module & Algorithmic Specifications:** Formulas, schemas, state machines, edge-case guards, and CLI/API signatures.
     - **Acceptance Criteria:** Runnable `pytest` or CLI verification gates with quantitative thresholds.
   - If the project includes benchmarking, create dedicated point-release files (`v0.9.0.md` harness, `v0.9.1.md` through `v0.9.x.md` per-method runs and stress tests, statistical synthesis, and publication/preprint draft) leading into `v1.0.0.md` (production router/selector and downstream integration).

### Step 3: Package Into a Downloadable ZIP via Python
Use Python (via your available code interpreter or local shell) to write every Markdown file cleanly into `<Repo-Name>_HACF_Handoff_Suite.zip` using `zipfile.ZipFile(..., "w", zipfile.ZIP_DEFLATED)` and verify the exact file count and byte sizes in stdout. Where to write it:

- **Gemini / code-interpreter clients**: Write to the sandbox working directory and expose the downloadable archive.
- **Claude Code / local workspaces**: Write `<Repo-Name>_HACF_Handoff_Suite.zip` (and/or unpacked files under `docs/handoff/` if requested) in the target working directory.
- **Claude.ai**: Write to `/mnt/user-data/outputs/<Repo-Name>_HACF_Handoff_Suite.zip` and share with `present_files`.

### Step 4: Present the Downloadable Archive
Provide the downloadable archive link (or local file path / `present_files` attachment, depending on your client) and a concise manifest summary of the included files without repeating the entire contents of all files in chat.

## Gotchas

- **Nested Code Fences:** Putting triple backticks inside a Markdown file that will later be displayed or parsed inside a Markdown code block breaks rendering. Always use 4-space indented blocks inside generated `.md` files.
- **Missing Point-Release Files:** When a roadmap defines `v0.9.1`, `v0.9.2`, etc., always generate a dedicated `.md` file for every single point version rather than lumping them together.
- **Bundling Heavy/Copyleft Runtimes:** Always specify lazy runtime imports or CLI subprocess wrappers for external simulation engines (`xtb`, `fairchem-core`, DFT codes) so the core library installs cleanly with permissive dependencies only.
