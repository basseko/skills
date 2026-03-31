---
name: tla-plus
description: Use when writing, reading, or debugging TLA+ specifications or PlusCal algorithms. Also use when modeling concurrent systems, distributed protocols, state machines, or verifying safety/liveness properties with TLC model checker. Triggers on TLA+ syntax, temporal logic, model checking, formal verification of system designs.
license: MIT
metadata:
  author: basseko
  version: "1.0.0"
---

# TLA+

TLA+ (Temporal Logic of Actions) is a formal specification language by Leslie Lamport for modeling concurrent and distributed systems as state machines. It finds bugs no other technique can find — especially concurrency bugs that only manifest in rare event orderings.

## When to Use

- Modeling distributed protocols, consensus algorithms, or concurrent systems
- Verifying safety ("bad things don't happen") and liveness ("good things eventually happen")
- Writing PlusCal algorithms that compile to TLA+
- Debugging TLC model checker errors or counterexamples
- Understanding temporal logic operators and fairness

## Core Concepts

**Everything is a state machine** with two parts:
1. **Init** — possible starting states
2. **Next** — allowed state transitions

**Canonical spec form:** `Spec == Init /\ [][Next]_vars`

**Properties:**
- **Safety/Invariants** — true in every reachable state (`[]P`)
- **Liveness** — something eventually happens (`<>P`, `P ~> Q`)
- **Fairness** — enabled actions eventually execute (`WF`/`SF`)

## Module Structure

```tla
---- MODULE Name ----
EXTENDS Naturals, Sequences, FiniteSets
CONSTANTS N, MaxVal
VARIABLES state, pc

vars == <<state, pc>>

\* Operator definitions, Init, Next, Spec, properties
====
```

- 4+ dashes before `MODULE`, 4+ equals to end
- File must match module name (`Name.tla`)
- One `EXTENDS` line with comma-separated modules

## Quick Reference

| Category | Key Syntax |
|----------|-----------|
| Define operator | `F(x) == expr` |
| Define function | `f == [x \in S \|-> expr]` |
| Apply function | `f[x]` |
| Record | `[field1 \|-> val1, field2 \|-> val2]` |
| Record type set | `[field1 : Set1, field2 : Set2]` |
| Update (EXCEPT) | `[f EXCEPT ![k] = v]` or `[r EXCEPT !.field = v]` |
| Next-state value | `x'` (prime) |
| Unchanged | `UNCHANGED <<x, y>>` |
| Stutter-allow | `[][Next]_vars` |
| Always | `[]P` |
| Eventually | `<>P` |
| Leads-to | `P ~> Q` (equiv `[](P => <>Q)`) |
| Weak fairness | `WF_vars(Action)` |
| Strong fairness | `SF_vars(Action)` |

## Standard Modules

| Module | Provides |
|--------|---------|
| `Naturals` | `+`, `-`, `*`, `\div`, `%`, `..`, `<`, `>`, `Nat` |
| `Integers` | Everything in Naturals + unary `-`, `Int` |
| `Sequences` | `Seq(S)`, `Head`, `Tail`, `Append`, `\o`, `Len`, `SubSeq`, `SelectSeq` |
| `FiniteSets` | `IsFiniteSet(S)`, `Cardinality(S)` |
| `TLC` | `:>`, `@@`, `Print`, `Assert`, `Permutations`, `SortSeq` |

## Common Mistakes

1. **`=` vs `==`** — Use `==` for definitions, `=` for equality tests. Parser error "Was expecting ===== or more Module Body" usually means wrong one.
2. **1-indexed sequences** — `seq[1]` is the first element, not `seq[0]`.
3. **`|->` vs `->`** — Values use `|->` (`[k |-> v]`), type sets use `->` (`[S -> T]`).
4. **`\subseteq` vs `\in SUBSET`** — Always use `\subseteq` for subset check (much more efficient).
5. **Missing fairness** — Liveness properties fail without `fair` on processes (everything can stutter forever).
6. **Bullet indentation** — `/\` and `\/` alignment changes meaning. Misaligned = wrong formula.
7. **CHOOSE on empty set** — `CHOOSE x \in S : P(x)` errors if nothing satisfies P.
8. **Quantifier self-match** — `\A i, j \in S : s[i] # s[j]` is wrong; need `i # j => s[i] # s[j]`.

## Detailed References

For complete syntax and operators, see `references/tla-plus-syntax.md`.
For PlusCal algorithm language, see `references/pluscal-reference.md`.
For common specification patterns, see `references/common-patterns.md`.

## Tools

| Tool | Purpose |
|------|---------|
| **TLC** | Explicit-state model checker (exhaustive BFS or simulation) |
| **TLAPS** | Proof system for mechanically verifying TLA+ proofs |
| **Apalache** | Symbolic model checker using Z3 SMT solver |
| **SANY** | Parser/syntax checker |
| **PlusCal translator** | Compiles PlusCal to TLA+ |
| **VS Code extension** | Recommended IDE (`vscode-tlaplus`) |

**TLC CLI:**
```bash
java -jar tla2tools.jar -workers auto ModuleName.tla
```

## Industrial Track Record

- **AWS**: Routinely used since 2011, finds bugs no other technique can
- **Microsoft Azure/Xbox**: Found chip deadlock bug, Cosmos DB correctness bugs, lock-free data structure violations
- **Intel**: Zero coherence bugs on silicon in verified areas
- **Elastic, Kafka, Dropbox**: Found production data-loss scenarios before they happened
