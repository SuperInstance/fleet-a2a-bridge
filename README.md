# fleet-a2a-bridge

Translate between message-passing and functional composition — without losing information.

## The Problem

Two agent fleets need to coordinate. One speaks **I2I bottles**: JSON dicts (`{type, from, body}`) routed through harbor directories. The other speaks **spreadsheet formulas**: cell expressions like `=TASK("alice", "build")` composed in a grid.

```
I2I:   {"type": "TASK", "from": "alice", "body": "build"}
Grid:  =TASK("alice", "build")
```

These are not the same shape. One is a key-value payload with implicit routing. The other is a functional expression in a positional grid. Agents in one fleet cannot read messages from the other. You need a bridge — and a bridge that *loses information in transit* is worse than no bridge at all.

## The Insight

The mapping is not 1:1. Multiple I2I types collapse onto a single formula function:

| I2I Type | Formula Function | Semantic Compression |
|----------|-----------------|---------------------|
| `BLOCKER` | `=IF(…)` | A blocker is a conditional: *if* this agent is blocked, *then* who's affected? |
| `CHALLENGE` | `=IF(…)` | A challenge is also a conditional — same shape, different intent |
| `ACK` | `=STATUS(…)` | An acknowledgment *is* a status report: "received" |
| `SPLINE` | `=INVARIANT(…)` | A spline encodes a smooth curve — an invariant constraint on motion |

The reverse mapping must pick a **primary type** when decompressing. `IF` → `BLOCKER` (not `CHALLENGE`). `STATUS` → `STATUS` (not `ACK`). This is deliberate: the spreadsheet is a lower-cardinality representation. If you need to distinguish `ACK` from `STATUS` after a round-trip, encode the distinction in the `body` field.

This is a **lossy compression with a documented loss budget**. The round-trip guarantee is: `type` maps to the correct formula function and back to the correct primary type. `from` and `body` survive verbatim.

## How It Works

### Forward: Bottle → Formula

```
{"type": "BLOCKER", "from": "agentA", "body": "waiting", "to": "agentB"}
                                 ↓
            =IF("agentA", "waiting", "agentB")
```

The type is looked up in `TYPE_TO_FORMULA`. The formula function determines the argument shape:
- Standard: `=FUNC("from", "body")`
- `IF`: `=IF("from", "body", "to")` — three arguments, the third being the downstream agent
- `INVARIANT`: `=INVARIANT("from", "body")` — the body carries the spline coefficients
- `COMPOSE`: `=COMPOSE("from", "body", "to")` — synthesis chains to a target cell

### Reverse: Formula → Bottle

```
=INVARIANT("oracle2", "[1,0,-1]")
                ↓
{"type": "SPLINE", "cell": "D1", "from": "oracle2", "body": "[1,0,-1]"}
```

A regex extracts the function name, then `FORMULA_TO_TYPE` maps it back to the primary I2I type. Arguments are parsed as quoted strings, handling `""` escape sequences for embedded quotes.

### Dependency Analysis

`grid_to_dependency_table()` scans formula cells for references like `A1`, `B3`, `ZZ10` and builds a directed graph. This lets agents reason about *which cells will change* when an upstream cell updates — without understanding formula semantics.

## Code Example

```python
from bridge import bottle_to_formula, formula_to_bottle, round_trip

# An I2I agent reports a blocker
blocker = {"type": "BLOCKER", "from": "agentA", "body": "need input", "to": "agentB"}
formula = bottle_to_formula(blocker)
# → '=IF("agentA", "need input", "agentB")'

# A spreadsheet agent responds
response = formula_to_bottle("C5", '=STATUS("agentB", "input sent")')
# → {'type': 'STATUS', 'cell': 'C5', 'from': 'agentB', 'body': 'input sent'}

# Round-trip guarantee
assert round_trip({"type": "SPLINE", "from": "oracle2", "body": "[1,0,-1]"})
# type → SPLINE → INVARIANT → SPLINE ✓
# from → "oracle2" → "oracle2" ✓
```

### Full coordination flow

```python
from bridge import bottle_to_formula, formula_to_bottle

# 1. I2I agent sends task to spreadsheet agent
task = {"type": "TASK", "from": "forgemaster", "body": "decompose FUN_123"}
write_cell("A1", bottle_to_formula(task))
# Cell A1 now reads: =TASK("forgemaster", "decompose FUN_123")

# 2. Spreadsheet agent processes, writes response
write_cell("B1", '=STATUS("oracle2", "decomposed: 3 fragments")')

# 3. I2I agent reads back
bottle = formula_to_bottle("B1", read_cell("B1"))
# → {'type': 'STATUS', 'cell': 'B1', 'from': 'oracle2', 'body': 'decomposed: 3 fragments'}
```

## Module Map

```
bridge.py — single file, zero dependencies
├── bottle_to_formula(bottle)      # I2I → grid
├── formula_to_bottle(cell, form)  # grid → I2I
├── grid_to_dependency_table(grid) # cell reference graph
└── round_trip(bottle)             # identity verification
```

### Translation table (complete)

| I2I | Formula | Args | Reverse |
|-----|---------|------|---------|
| `STATUS` | `STATUS` | `(from, body)` | `STATUS` |
| `ACK` | `STATUS` | `(from, body)` | `STATUS` |
| `TASK` | `TASK` | `(from, body)` | `TASK` |
| `CHECKPOINT` | `CHECKPOINT` | `(from, body)` | `CHECKPOINT` |
| `BLOCKER` | `IF` | `(from, body, to)` | `BLOCKER` |
| `CHALLENGE` | `IF` | `(from, body, to)` | `BLOCKER` |
| `SPLINE` | `INVARIANT` | `(from, body)` | `SPLINE` |
| `SYNTHESIS` | `COMPOSE` | `(from, body, to)` | `SYNTHESIS` |
| `BOTTLE` | `BOTTLE` | `(from, body)` | `BOTTLE` |
| `DELIVERABLE` | `DELIVERABLE` | `(from, body)` | `DELIVERABLE` |
| `SESSION` | `SESSION` | `(from, body)` | `SESSION` |

## Design Decisions

**Why not preserve ACK/CHALLENGE on reverse?** The spreadsheet is a lower-resolution representation. Two I2I types sharing the same formula shape means information loss on round-trip. The fix is semantic: encode the original type in the body if downstream agents need to distinguish. Example: `body: "ack:received"` lets an agent recover ACK intent from a STATUS formula.

**Why regex parsing instead of a proper parser?** The formula grammar is deliberately simple — `=FUNC("arg1", "arg2", …)` with `""`-escaped quotes. A regex handles this correctly for all 11 I2I types. A formal parser would add a dependency and a significant complexity budget for zero additional coverage.

**Why `grid_to_dependency_table`?** The bridge's job is translation, but agents need to reason about propagation. Cell dependency analysis is the cheapest useful thing you can do with a grid of formulas without evaluating them. It's a static analysis — no runtime needed.

**Why no transport layer?** The bridge translates. It does not deliver. Pair it with a harbor watcher (I2I side) or a grid watcher (spreadsheet side). The module is stateless by design — no locks, no queues, no configuration.

**Why is `BLOCKER` an `IF`?** Because a blocker *is* a conditional in spreadsheet logic. `=IF(condition, blocked_value, fallback)` maps directly to the I2I semantics: "if this agent is waiting, here's what they need, here's who's affected."

## Status

12/12 tests pass. Single file (`bridge.py`), zero dependencies, pure Python 3. No server, no daemon, no configuration.

```
python bridge.py
✅ ALL 12 TESTS PASS
```

### Fleet

| Module | Role |
|--------|------|
| **fleet-a2a-bridge** | You are here — protocol translation |
| [fleet-a2a-wasm](https://github.com/SuperInstance/fleet-a2a-wasm) | 514-byte WASM ternary→MIDI kernel |
| [fleet-a2a-spectral](https://github.com/SuperInstance/fleet-a2a-spectral) | Graph spectral analysis → ternary → MIDI |
| [fleet-a2a-pipeline](https://github.com/SuperInstance/fleet-a2a-pipeline) | ESM pipeline: CSV → ternary → MIDI → analysis |

MIT.
