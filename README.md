# MCP-1 · Secure LLM Construction Protocol (C++ Reference)

**Chapter 14 is the build prompt.**  
This repository is a faithful C++17 implementation of the protocol defined in that chapter.

## What is implemented

| Chapter artefact | C++ component |
|------------------|---------------|
| MCP-1 nine-block specification | `mcp1_types.hpp` — strongly-typed structs + enums |
| Recipe 14.1 validation & cross-checks | `mcp1_validate.cpp` |
| Eleven-stage pipeline (S1–S11) | `mcp1_pipeline.cpp` + `ConstructionPipeline` |
| Elevation state machine (Modes A/B/C) | `mcp1_elevation.cpp` |
| Non-elevatable control list | compile-time array + runtime rejection |
| Signed receipt / evidence hash | FNV-1a content fingerprint on the receipt |

## Build

```bash
mkdir -p build && cd build
cmake ..
cmake --build .
./mcp1
```

Requirements: CMake ≥ 3.16, a C++17 compiler (g++ / clang++ / MSVC).

## Run output (excerpt)

```
╔══════════════════════════════════════════════════════════════╗
║  MCP-1 · Secure LLM Construction Protocol (C++ reference)   ║
║  Chapter 14 — The Synthesis                                 ║
╚══════════════════════════════════════════════════════════════╝

── Non-Elevatable Controls (Chapter 14.4.2) ─────────────────
  • ArtifactSignatureVerification (Inv.1)
  • AttestationGatedKeyRelease (Inv.2)
  • FastWeightMacChain (Inv.3)
  • SafetensorsOnlyPolicy
  • OffHostElevationLogging

── MCP-1 Validation ─────────────────────────────────────────
  Specification is valid.

── Pipeline Receipt ─────────────────────────────────────────
  [PASS] S1 … S11
  result: PASS

── Elevation State Machine Demo ─────────────────────────────
  BREAK_GLASS granted …
  attempt to elevate FastWeightMacChain: REJECTED (correct)
```

## Design invariants enforced in code

1. **Unfilled slots are hard errors** — validation never supplies defaults.
2. **`on_mismatch_action` is fixed** to `halt_and_attest` (never `log_only`).
3. **Five non-elevatable controls** cannot appear in any break-glass scope.
4. **Four-eyes** — break-glass requires ≥ 2 named authorisers.
5. **TTL hard cap** — 1–60 minutes, auto-expiry enforced.
6. **No incremental re-certification** — model / RIM / major-dep change re-runs S1–S11 in full.

## Layout

```
include/
  mcp1_types.hpp        # enums, blocks, NonElevatableControl list
  mcp1_validate.hpp
  mcp1_elevation.hpp
  mcp1_pipeline.hpp
src/
  main.cpp              # example spec + demos
  mcp1_validate.cpp
  mcp1_elevation.cpp
  mcp1_pipeline.cpp
CMakeLists.txt
```

## Relationship to the monograph

This code is an executable reading of Chapter 14. It does not replace the formal proofs of Theorem 13.1; it makes the operational claims of the chapter testable on any machine that can compile C++17.

---

*Slavehaven marketing channel test — Grok C++ build path.*
