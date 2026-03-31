# PlusCal Reference

PlusCal is a DSL for writing algorithms (especially concurrent/distributed) that compiles to TLA+. Two syntaxes exist: **C-syntax** (more common) and **P-syntax** (Pascal-like). This reference covers C-syntax.

## Basic Structure

```tla
---- MODULE Name ----
EXTENDS Naturals, Sequences, TLC

CONSTANTS N

(*
--algorithm AlgorithmName {
  variables
    x = 0,
    y \in 1..N;      \* nondeterministic: TLC checks ALL values

  define {
    TypeOK == x \in 0..100 /\ y \in 1..N
  }

  {
    Label1:
      x := x + 1;
    Label2:
      while (x < N) {
        x := x + 1;
      };
      print x;
  }
}
*)
\* BEGIN TRANSLATION
\* ... (auto-generated TLA+ -- do not edit)
\* END TRANSLATION
====
```

The PlusCal code lives inside a `(* ... *)` comment. Running the translator generates TLA+ between the translation markers.

## Variable Declarations

```tla
variables
  x = 24,                              \* specific value
  y \in 1..N,                          \* nondeterministic (checks all)
  arr = [i \in 1..N |-> FALSE],        \* array/function
  seq = <<>>,                           \* empty sequence
  rec = [name |-> "a", val |-> 0];     \* record
```

## Labels and Atomicity

Labels define **atomic steps** -- everything in one label executes without interruption:

```tla
\* One atomic step:
Atomic:
  x := x + 1;
  y := y - 1;

\* Two steps (other processes can interleave):
Step1:
  x := x + 1;
Step2:
  y := y - 1;
```

### Label Rules

- First statement must be labeled
- `while` loop must be preceded by a label
- After `call`, `return`, `goto`: next statement must be labeled
- If any branch of `if`/`either` has a label, a label must follow the block
- `with` body and `macro` body cannot contain labels
- **A variable can only be assigned ONCE per label** (use `||` for simultaneous)

## Assignment

```tla
x := expr;                        \* Simple
x := 1 || y := 2;                 \* Simultaneous (same label, different vars)
seq[1] := "new";                  \* Component assignment
rec.field := 42;                  \* Record field assignment
arr[i][j] := val;                 \* Nested assignment
```

## Control Flow

### If/Elsif/Else

```tla
if (condition) {
  \* ...
} elsif (condition2) {
  \* ...
} else {
  \* ...
};
```

### While Loop

```tla
Loop:                              \* MUST be labeled
  while (condition) {
    \* body
  };
```

### Either/Or (nondeterministic choice)

```tla
either {
  \* branch 1
} or {
  \* branch 2
} or {
  \* branch 3
};
```

TLC explores ALL branches.

### With (nondeterministic selection)

```tla
with (item \in Set) {
  \* use item
};
```

### Await/When (blocking)

```tla
await condition;                   \* Blocks until condition is TRUE
```

If ALL processes are blocked and none are Done, TLC reports **deadlock**.

### Other Statements

```tla
skip;                              \* No-op
assert expr;                       \* Fails model check if false (needs TLC)
print expr;                        \* Print value (needs TLC)
goto LabelName;                    \* Jump to label
```

## Processes

### Single Process

```tla
process (Writer = 1)
variables local = 0;
{
  Start:
    \* body
}
```

### Process Set

```tla
process (Worker \in 1..N)
variables local = 0;
{
  Start:
    \* self = current process identifier
    while (TRUE) {
      Work:
        \* ...
    };
}
```

- `self` keyword gives current process's ID
- All process IDs must be distinct and comparable
- Different processes **cannot share label names**
- Implicit labels: `Done` (process finished), `Error` (fell through procedure)

### The `pc` Variable

The translator creates `pc` to track control state:
- Single process: `pc` is a string (`pc = "Label1"`)
- Multiple processes: `pc` is a function (`pc[self] = "Label1"`)
- Finished: `pc[self] = "Done"`

## Procedures

```tla
procedure ProcName(param1, param2 = defaultVal)
variables localVar = 0;
{
  Label1:                          \* Body must start with label
    \* ...
    return;                        \* Return to caller
}

\* Usage:
  call ProcName(arg1, arg2);
  ReturnLabel:                     \* Must label after call
    \* continues here
```

- Requires `EXTENDS Sequences` (for the implicit call stack)
- Parameters are mutable (can be assigned to)
- No return values -- use a global variable convention
- Reaching end of body without `return` goes to implicit `Error` label (halts)

## Macros

```tla
macro Name(param1, param2) {
  await param1 >= param2;
  param1 := param1 - param2;
}

\* Usage:
  Name(sem, y + 17);
```

- Expanded at translation time (textual substitution)
- **Cannot contain**: labels, while, call, return, goto
- Useful for atomic multi-statement patterns

## define Block

```tla
define {
  TypeOK == x \in 0..100
  Max(a, b) == IF a > b THEN a ELSE b
}
```

Pure TLA+ definitions that can reference algorithm variables. Placed after `variables`, before body.

## Fairness

```tla
fair algorithm Name { ... }            \* Weak fairness for entire algorithm
fair process (P \in 1..N) { ... }      \* Weak fairness for all actions
fair+ process (P \in 1..N) { ... }     \* Strong fairness for all actions
```

### Per-Label Modifiers

```tla
label:+                                \* Strong fairness for this action
label:-                                \* No fairness for this action
```

### Translator Options

| Flag | Effect |
|------|--------|
| `-wf` | Weak fairness (default with `fair`) |
| `-sf` | Strong fairness |
| `-nof` | No fairness |
| `-wfNext` | Weak fairness of entire Next action |
| `-termination` | Add `Termination == <>(\A self \in ProcSet : pc[self] = "Done")` |

## Translation Output

The PlusCal translator generates these TLA+ definitions:

| Name | Purpose |
|------|---------|
| `vars` | Tuple of all variables |
| `ProcSet` | Set of all process identifiers |
| `Init` | Initial predicate |
| `Next` | Next-state action (disjunction of all label actions) |
| `Spec` | `Init /\ [][Next]_vars /\ fairness` |
| `Termination` | `<>(\A self \in ProcSet : pc[self] = "Done")` |
| Per-label | `LabelName(self)` for process sets, `LabelName` for single |

## Complete Example: Mutex with Peterson's Algorithm

```tla
---- MODULE Peterson ----
EXTENDS Integers

CONSTANTS N
ASSUME N = 2

(*
--algorithm Peterson {
  variables
    flag = [i \in 0..1 |-> FALSE],
    turn = 0;

  fair process (proc \in 0..1)
  variables other;
  {
    P1: other := 1 - self;
        flag[self] := TRUE;
    P2: turn := other;
    P3: await ~flag[other] \/ turn = self;
    CS: skip;  \* critical section
    P4: flag[self] := FALSE;
    P5: goto P1;
  }
}
*)
\* BEGIN TRANSLATION
\* ...
\* END TRANSLATION

MutualExclusion == \A i, j \in 0..1 :
  (i # j) => ~(pc[i] = "CS" /\ pc[j] = "CS")

Liveness == \A i \in 0..1 : (pc[i] = "P1") ~> (pc[i] = "CS")
====
```

Check `MutualExclusion` as an invariant, `Liveness` as a temporal property.
