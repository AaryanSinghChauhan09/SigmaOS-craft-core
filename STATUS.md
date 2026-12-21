# SigmaOS-craft-core — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-craft-core` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** Shared creative project manifests, path-safe asset metadata, and format plugin registry
- **Working State:** **Implemented & Tested**
- **Component Metadata:** Name `SigmaOS-craft-core` · Version `0.1.0` · Kind `craft_core` · Category `Creative & Design`
- **Declared Maturity:** `Implemented` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** No
- **Test Evidence:** 5 unit tests passing with cargo test --offline
- **Next Milestone:** Hardware and runtime integration
- **Primary Language & Build:** `Rust` (`Cargo.toml`)
- **Codebase Footprint:** 2 source file(s), 512 non-empty LOC, 0 dedicated test file(s), Unit/Inline Tests: Yes
- **Rust Safety Guard:** Yes (`#![forbid(unsafe_code)]` present)
- **CI Workflows:** `ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-craft-core.git` · Last Commit: `b65ee5e (2026-12-07) style: clippy map_or -> is_some_and` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** None declared
- **Consolidation / Suite Status:** Canonical suite `craft` (`SigmaOS-craft-core`)
- **Consolidated Constituents (22):** `SigmaOS-craft-3d`, `SigmaOS-craft-ani`, `SigmaOS-craft-animation`, `SigmaOS-craft-art`, `SigmaOS-craft-cad`, `SigmaOS-craft-craftlibs`, `SigmaOS-craft-libs`, `SigmaOS-craft-deck`, `SigmaOS-craft-design`, `SigmaOS-craft-effect`, `SigmaOS-craft-fig`, `SigmaOS-craft-film` ...
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present (WARNING: contains unreplaced `$comp` placeholder)
- **Reverse Dependents (0):** None
- **Declared Dependencies (1, 0 unresolved):**
- `SigmaOS-core` -> Resolved to sibling `SigmaOS-core` (Maturity: `Unspecified`, LOC: 627)

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Enforce `#![forbid(unsafe_code)]` in crate root (`src/lib.rs` / `src/main.rs`).
  - Run `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo build`, and `cargo test`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Craft Creative Suite, 3D, CAD, EDA & Media Editing)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** Blender & Krita (non-destructive node graphs & undo stacks); Inkscape & KiCad (precision vector/EDA geometry & DRC); Audacity & FFmpeg (timeline processing & codec pipelines).

- Model edits as reversible commands (Command pattern) to guarantee deterministic multi-level undo/redo.
- Keep color-space, geometry, and DSP math deterministic and isolated from GUI toolkit bindings.
- Stream large media/mesh assets rather than duplicating whole buffers in memory.
- Add golden-output regression tests for filters, geometry exports, and DRC/validation passes.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Replace `$comp` template placeholders in `wiki/` and sync to the SigmaOS GitHub Wiki.
- [ ] Deliver declared next milestone: Hardware and runtime integration.

### 4.2 Architecture & Feature Roadmap (Craft Creative Suite, 3D, CAD, EDA & Media Editing)

1. Build a non-destructive command/node evaluation graph with deterministic multi-level undo/redo (Blender/Krita pattern).
2. Isolate DSP, color-management, and geometry/DRC kernels from GUI toolkits with golden-output regression tests.
3. Connect shared asset pipelines with `SigmaOS-craft-core`.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Implemented`
- **Next milestone:** Hardware and runtime integration
- **Test evidence:** 5 unit tests passing with cargo test --offline
- Declared next milestone: Hardware and runtime integration
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
