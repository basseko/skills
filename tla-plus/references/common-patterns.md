# TLA+ Common Specification Patterns

## Canonical Specification Structure

```tla
---- MODULE SystemName ----
EXTENDS Naturals, Sequences, FiniteSets

CONSTANTS NumNodes, MaxMessages, NULL

VARIABLES state, messages, pc

vars == <<state, messages, pc>>

\* --- Type Invariant ---
TypeOK ==
  /\ state \in [1..NumNodes -> {"idle", "active", "done"}]
  /\ messages \in SUBSET [src: 1..NumNodes, dst: 1..NumNodes, type: {"req", "ack"}]
  /\ pc \in [1..NumNodes -> {"init", "working", "finished"}]

\* --- Initial State ---
Init ==
  /\ state = [n \in 1..NumNodes |-> "idle"]
  /\ messages = {}
  /\ pc = [n \in 1..NumNodes |-> "init"]

\* --- Actions ---
StartWork(n) ==
  /\ pc[n] = "init"
  /\ state' = [state EXCEPT ![n] = "active"]
  /\ pc' = [pc EXCEPT ![n] = "working"]
  /\ UNCHANGED messages

FinishWork(n) ==
  /\ pc[n] = "working"
  /\ state' = [state EXCEPT ![n] = "done"]
  /\ pc' = [pc EXCEPT ![n] = "finished"]
  /\ UNCHANGED messages

\* --- Next-State Relation ---
Next == \E n \in 1..NumNodes : StartWork(n) \/ FinishWork(n)

\* --- Specification ---
Spec == Init /\ [][Next]_vars /\ \A n \in 1..NumNodes : WF_vars(StartWork(n) \/ FinishWork(n))

\* --- Properties ---
Safety == \* at most one active at a time
  Cardinality({n \in 1..NumNodes : state[n] = "active"}) <= 1

Liveness == \* every node eventually finishes
  \A n \in 1..NumNodes : (pc[n] = "init") ~> (pc[n] = "finished")
====
```

## Pattern: Type Invariant

Always write one first. Catches most bugs immediately:

```tla
TypeOK ==
  /\ counter \in 0..MaxVal
  /\ lock \in Processes \cup {NULL}
  /\ queue \in Seq(Messages)
  /\ phase \in {"prepare", "commit", "abort"}
```

## Pattern: Message Passing

### Set-Based (unordered, no duplicates)

```tla
VARIABLES msgs

Send(m) == msgs' = msgs \cup {m}

Receive(m) ==
  /\ m \in msgs
  /\ msgs' = msgs \ {m}       \* remove after receiving
```

### Sequence-Based (ordered FIFO channel)

```tla
VARIABLES channel

Send(m) == channel' = Append(channel, m)

Receive ==
  /\ channel # <<>>
  /\ LET m == Head(channel)
     IN  /\ \* process m
         /\ channel' = Tail(channel)
```

### Multi-Channel (per-process mailboxes)

```tla
VARIABLES inbox   \* [Processes -> Seq(Messages)]

SendTo(dst, m) ==
  inbox' = [inbox EXCEPT ![dst] = Append(@, m)]

ReceiveFrom(self) ==
  /\ inbox[self] # <<>>
  /\ LET m == Head(inbox[self])
     IN  /\ \* process m
         /\ inbox' = [inbox EXCEPT ![self] = Tail(@)]
```

## Pattern: Mutex / Lock

```tla
VARIABLES lock   \* lock \in Processes \cup {NULL}

Acquire(self) ==
  /\ lock = NULL
  /\ lock' = self

Release(self) ==
  /\ lock = self
  /\ lock' = NULL

MutualExclusion == \A i, j \in Processes :
  (i # j) => ~(pc[i] = "cs" /\ pc[j] = "cs")
```

## Pattern: Resource Allocation

```tla
VARIABLES allocated   \* [Resources -> Processes \cup {NULL}]

Request(proc, res) ==
  /\ allocated[res] = NULL
  /\ allocated' = [allocated EXCEPT ![res] = proc]

Release(proc, res) ==
  /\ allocated[res] = proc
  /\ allocated' = [allocated EXCEPT ![res] = NULL]

NoDoubleAlloc == \A r \in Resources :
  allocated[r] # NULL =>
    Cardinality({r2 \in Resources : allocated[r2] = allocated[r]}) <= MaxPerProc
```

## Pattern: Nondeterministic Choice

```tla
\* TLA+: use existential quantification
Next == \E choice \in Choices : DoAction(choice)

\* For finite enumeration:
Next ==
  \/ ActionA
  \/ ActionB
  \/ ActionC
```

## Pattern: Refinement Mapping

Show that a low-level spec implements a high-level one:

```tla
\* In DetailedSpec module:
HighLevel == INSTANCE AbstractSpec
  WITH state <- AbstractState(detailedState),
       pc    <- AbstractPC(detailedPC)

THEOREM Spec => HighLevel!Spec
```

## Pattern: Deadlock Detection

By default TLC reports deadlock when no process can take a step. To check explicitly:

```tla
NoDeadlock == ENABLED Next   \* Some action is always possible

\* Or allow termination:
Termination == <>(\A self \in ProcSet : pc[self] = "Done")
```

## Pattern: Bounded Model Checking

Constrain state space for tractable TLC runs:

```tla
\* State constraint (in TLC config):
StateConstraint ==
  /\ Len(queue) <= MaxQueueLen
  /\ counter <= MaxCounter

\* Action constraint:
ActionConstraint == Len(queue') <= MaxQueueLen
```

## Pattern: Symmetry Sets

For interchangeable values, use symmetry to reduce state space:

```tla
\* In TLC model config, declare {n1, n2, n3} as symmetry set for Nodes
\* TLC treats all permutations as equivalent
```

**Do NOT combine symmetry with liveness checking.**

## Pattern: Correctness via Implication

Check properties only when precondition holds:

```tla
\* Only check result after algorithm completes:
Correct == pc = "Done" => result = ExpectedResult(input)

\* Only check if elected leader exists:
LeaderConsistency ==
  (\E n \in Nodes : leader[n] # NULL) =>
    \A i, j \in Nodes : leader[i] # NULL /\ leader[j] # NULL => leader[i] = leader[j]
```

## Pattern: Eventually Always / Always Eventually

```tla
\* System eventually stabilizes:
EventuallyStable == <>[](state = "stable")

\* Heartbeat keeps recurring:
HeartbeatRecurs == []<>(\E n \in Nodes : heartbeat[n])

\* Request always leads to response:
RequestResponse == \A r \in Requests : (r \in pending) ~> (r \in completed)
```

## TLC Model Configuration Tips

1. **Start small** -- use N=2 or N=3 before scaling up
2. **Check TypeOK first** -- it catches most bugs cheaply
3. **Safety before liveness** -- safety is fast, liveness is slow
4. **Use state constraints** to bound infinite state spaces
5. **Workers** -- use `-workers auto` for multi-core speedup
6. **Simulation mode** -- for huge state spaces, use random traces instead of exhaustive BFS
7. **Separate models** -- create one model for safety (large N, symmetry) and another for liveness (small N, no symmetry)

## Anti-Patterns to Avoid

### Forgetting UNCHANGED

```tla
\* BAD: Allows vars to change arbitrarily
Action == /\ guard
          /\ x' = newVal

\* GOOD: Explicitly constrain all vars
Action == /\ guard
          /\ x' = newVal
          /\ UNCHANGED <<y, z>>
```

### Underspecified Initial State

```tla
\* BAD: Allows arbitrary initial values
Init == x \in Int

\* GOOD: Bounded
Init == x \in 0..MaxVal
```

### Single-Step Atomicity Where Interleaving Matters

```tla
\* BAD: Hides concurrency bugs
DoEverything ==
  /\ read := shared
  /\ compute := f(read)
  /\ shared' = compute

\* GOOD: Separate into observable steps
Read == /\ local' = shared /\ UNCHANGED shared
Write == /\ shared' = f(local) /\ UNCHANGED local
```
