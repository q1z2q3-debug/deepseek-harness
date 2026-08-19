# BTCU Harness × DeepSeek Harness — Integration

This directory is the **balanced-ternary cognitive unit (BTCU) harness**, vendored
into the DeepSeek Harness repository from
<https://github.com/q1z2q3-debug/btcu-harness> (MIT), **version 1.2.1** — the
current upstream release (dual-system cognitive architecture). It is the
reference implementation of the BTCU cognitive architecture: the
nine-dimensional balanced-ternary state space of 3^9 = **19683 states**, built
on the core identity `-1 + 1 = 0` (opposites entering EMPTY as the gateway to
third-choice generation), plus the Kahneman-style **System 1 / System 2**
fast/slow decision engine (`btcu_harness/cognition/`).

The upstream history is preserved in `versions/` (v0.3 → v1.0 → v1.1 → v1.2 →
v1.2.1, per `VERSIONS.md` — "删除旧版本就是删除进化历史").

## How the two harnesses are fused

The DeepSeek Harness is a Cordis/Node agent harness; BTCU Harness is a Python
cognitive layer. The fusion is two-sided:

### 1. This vendored Python package (`python/btcu-harness`)

The complete 1.2.1 project — `core/`, `mapping/`, `memory/`, `decision/`,
`cognition/` (dual-system), `npl/`, `llm/`, `storage/`, `mcp/`,
`langchain_integration/`, `api.py`/`cli.py`, `versions/` archives — lives here
so the cognitive core can be studied, run, and evolved independently:

```bash
pip install -e python/btcu-harness          # core deps: pydantic only
python -m pytest python/vendored/btcu-harness/tests  # 336 passed, 1 skipped
```

### 2. The `btcu` agent preset (`$DSH_HOME/.agent-presets/btcu`)

The harness-side face of the fusion. A locally authored agent preset that mounts
an import-free Cordis plugin (`btcu.mjs`) implementing a **pure JavaScript port
of the 1.2.1 core + System 1 pattern library** and registers it as
model-facing tools (`btcu_*`) on the host tool registry, together with a persona
teaching the ternary cognitive framework and the dual-system protocol.

Any DeepSeek Harness session that selects the `btcu` preset (new session →
preset picker, or `agent-presets.default` in `$DSH_HOME/settings.yaml`) runs as
a full coding agent plus the BTCU cognitive layer — six tools:

- `btcu_interpret` — map a cognitive state (9-trit vector **or** index) into
  the 19683-state space: index, symbol, polarity, region, per-dimension labels.
- `btcu_ternary` — balanced-ternary vector algebra (add/sub/mul, similarity,
  hamming distance, polarity).
- `btcu_state` — state-space navigation: mirror/opposite, neighbors, distance,
  shortest path, and the path through the void (the creative reset).
- `btcu_third_choice` — conflict analysis and third-choice candidates (void the
  conflicting dimensions, preserve agreement).
- `btcu_decide` — **the dual system**. System 1 cascade: exact hash (O(1)) →
  k-NN in 9D (Euclidean) → fuzzy text (bag-of-words cosine), mirroring
  `System1PatternLibrary`; a confident S1 hit answers instantly. A miss returns
  `needs_s2: true` — the model itself deliberates as System 2, then feeds the
  outcome back through `feedback` (`state`/`action`/`success`), which is learned
  into System 1 (Bayesian success-rate update, exactly like
  `System1PatternLibrary.learn`). The library is persisted to
  `$DSH_HOME/btcu/patterns.json`, so knowledge survives restarts and
  accumulates across sessions — the school → internalize → graduate curve.
- `btcu_patterns` — the graduation meter: pattern count, state coverage of the
  19683 space, reuse/success stats, average confidence.

The port mirrors the Python API 1:1 (56 parity assertions against the 1.2.1
reference, see Verification); the Python package remains the source of truth.

### Token economics (measured)

The model sees each tool's `name + description + parameters` schema on every
request, plus the persona section. Measured against the shipped `standard`
preset on this deployment (script: `verify/measure-tokens.mjs`):

| | tool schemas | persona | fixed per-request |
|---|---|---|---|
| `standard` baseline (24 tools) | ~5,766 tok | ~22 tok | ~5,788 tok |
| `btcu` (30 tools, 6 cognitive) | ~6,797 tok | ~249 tok | ~7,046 tok |
| **fusion delta** | **+1,031 tok** | **+227 tok** | **+1,258 tok (~+22%)** |

The dual-system surface costs about **+1,260 tokens per request** (~22% over
baseline). That is the *tuition*: each System 1 hit later **saves** the model
re-deriving the same state/decision in context (typically far more than 1,260
tokens per saved deliberation). All of it sits in the request prefix, which is
**KV-cache prefix-stable** — within one session the cost is paid once per
prefix, not per turn. The marginal per-turn cost is only the data-dependent
tool arguments/results when a `btcu_*` tool is actually invoked.

Design choices that keep it lean: the four core tools have one-line
descriptions; `btcu_encode`/`btcu_decode` were merged into `btcu_interpret`
(fully redundant); the dual-system is one tool (`btcu_decide`) with the S2→S1
feedback folded in rather than a separate `learn` tool; output schemas are
registry-only and never model-visible.

## Layout notes

- `btcu_harness/` — the 1.2.1 Python package (reference implementation),
  including `cognition/` (system1, dual_system, defense, audit).
- `tests/`, `examples/`, `docs/`, `versions/` — the project's own test suite,
  runnable demos, design documents, and full version archives.
- `INTEGRATION.md` — this file.

## Verification

The fusion is verified in three independent ways:

- **Python reference suite** — `python -m pytest tests` from this directory:
  **336 passed, 1 skipped** (includes cognition/dual-system and MCP tests).
- **Preset mount + parity** — `$DSH_HOME/profiles/verify/` holds the scripts:
  `parity-check.mjs` (**56 assertions**: the 1.2.1 core + System 1 library
  reproduce the Python reference values exactly — encode/decode/interpret,
  ternary algebra, state navigation, third choice, plus
  learn/exact/k-NN/fuzzy/coverage/reinforcement), `mount-verify-full.mjs`
  (mounts the complete `btcu` preset through the real `dsh-agent-presets`
  roster against the installed profile packages, asserts the standard surface
  plus all six `btcu_*` tools register, and exercises the dual system
  end-to-end: learn via feedback → System 1 exact hit → graduation stats), and
  `measure-tokens.mjs` (the token table above).
