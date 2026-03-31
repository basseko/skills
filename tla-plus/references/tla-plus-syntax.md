# TLA+ Complete Syntax Reference

## Logic Operators

| Typeset | ASCII | Meaning |
|---------|-------|---------|
| `/\` | `/\` or `\land` | Conjunction (AND) |
| `\/` | `\/` or `\lor` | Disjunction (OR) |
| `~` | `~` or `\lnot` or `\neg` | Negation (NOT) |
| `=>` | `=>` | Implication (FALSE only when LHS true, RHS false) |
| `<=>` | `<=>` or `\equiv` | Equivalence (biconditional) |
| `TRUE` | `TRUE` | Boolean true |
| `FALSE` | `FALSE` | Boolean false |
| `BOOLEAN` | `BOOLEAN` | The set `{TRUE, FALSE}` |
| `\A x \in S : P` | `\A` | Universal quantifier (for all) |
| `\E x \in S : P` | `\E` | Existential quantifier (there exists) |
| `CHOOSE x \in S : P` | `CHOOSE` | Hilbert's epsilon -- some x in S satisfying P |

### Bulleted Conjunction/Disjunction

Eliminates parentheses via indentation. The `/\` or `\/` must align exactly:

```tla
/\ A
/\ \/ B
   \/ C
/\ D
```

Equals `A /\ (B \/ C) /\ D`.

### Quantifier Abbreviations

```tla
\A x, y \in S : P         \* means \A x \in S : \A y \in S : P
\A x \in S, y \in T : P   \* means \A x \in S : \A y \in T : P
```

**Edge cases:** `\A x \in {} : P` is always TRUE. `\E x \in {} : P` is always FALSE.

## Set Operators

| Operator | Meaning |
|----------|---------|
| `x \in S` | Membership |
| `x \notin S` | Non-membership |
| `=` | Equality |
| `#` or `/=` | Inequality |
| `{e1, ..., en}` | Set enumeration |
| `{x \in S : P(x)}` | Set filter (elements satisfying predicate) |
| `{e(x) : x \in S}` | Set map (image under expression) |
| `\cup` or `\union` | Union |
| `\cap` or `\intersect` | Intersection |
| `\subseteq` | Subset-or-equal |
| `\` | Set difference |
| `SUBSET S` | Power set (all subsets) |
| `UNION S` | Generalized union of all elements |

## Function Operators

| Operator | Meaning |
|----------|---------|
| `f[e]` | Function application |
| `DOMAIN f` | Domain of function |
| `[x \in S \|-> e]` | Function constructor |
| `[S -> T]` | Set of all functions from S to T |
| `[f EXCEPT ![c] = e]` | Override function at c |
| `[f EXCEPT ![c] = e1, ![d] = e2]` | Multiple overrides (left to right) |
| `[f EXCEPT ![c].d[e] = v]` | Nested override |

### Function vs Type Set (common confusion)

```tla
[x \in S |-> expr]     \* VALUE: a specific function (uses |->)
[S -> T]               \* TYPE SET: all functions from S to T (uses ->)
```

### Records (functions with string domains)

```tla
[field1 |-> val1, field2 |-> val2]     \* Record value
[field1 : Set1, field2 : Set2]        \* Set of all records with fields in sets
r.field                                \* Field access (sugar for r["field"])
[r EXCEPT !.field = val]               \* Record update
```

### TLC Utility Functions

```tla
d :> e           \* Single-valued function: f[d] = e
f @@ g           \* Merge functions (f takes priority on overlap)
```

Requires `EXTENDS TLC`.

## Tuple/Sequence Operators

| Operator | Meaning |
|----------|---------|
| `<<e1, ..., en>>` | n-tuple (sequence) |
| `e[i]` | i-th component (**1-indexed**) |
| `S1 \X S2 \X ... \X Sn` | Cartesian product |

A sequence of length n is a function with domain `1..n`.

## Standard Module: Sequences

Requires `EXTENDS Sequences`.

| Operator | Meaning |
|----------|---------|
| `Seq(S)` | Set of all finite sequences over S |
| `Head(s)` | First element |
| `Tail(s)` | All but first element |
| `Append(s, e)` | Append e to end |
| `s \o t` | Concatenation |
| `Len(s)` | Length |
| `SubSeq(s, i, j)` | Subsequence from i to j |
| `SelectSeq(s, Test)` | Filter by predicate |

## Standard Module: Naturals/Integers

| Operator | Meaning |
|----------|---------|
| `+`, `-`, `*` | Arithmetic |
| `^` | Exponentiation |
| `\div` | Integer division |
| `%` | Modulo |
| `..` | Range: `a..b` = `{a, a+1, ..., b}` |
| `<`, `>`, `<=`, `>=` | Comparison |
| `Nat` | Set of natural numbers |
| `Int` | Set of integers (Integers module) |

## Standard Module: FiniteSets

| Operator | Meaning |
|----------|---------|
| `IsFiniteSet(S)` | TRUE if S is finite |
| `Cardinality(S)` | Number of elements |

## Action Operators

| Operator | Meaning |
|----------|---------|
| `e'` | Value of e in next state (prime) |
| `UNCHANGED e` | `e' = e` |
| `UNCHANGED <<x, y, z>>` | All three unchanged |
| `[A]_e` | `A \/ (e' = e)` — A or stuttering |
| `<<A>>_e` | `A /\ (e' # e)` — A and non-stuttering |
| `ENABLED A` | An A step is possible from current state |
| `A \cdot B` | Composition of actions |

## Temporal Operators

| Operator | Name | Meaning |
|----------|------|---------|
| `[]F` | Always (Box) | F true in every state |
| `<>F` | Eventually (Diamond) | F true in at least one state |
| `<>[]F` | Eventually Always | F becomes permanently true |
| `[]<>F` | Always Eventually | F recurs infinitely often |
| `F ~> G` | Leads-to | `[](F => <>G)` |
| `WF_e(A)` | Weak Fairness | Continuously enabled => eventually taken |
| `SF_e(A)` | Strong Fairness | Repeatedly enabled => eventually taken |

**Weak vs Strong Fairness:**
- WF: "If this action stays enabled forever, it must eventually happen"
- SF: "If this action keeps getting re-enabled, it must eventually happen"
- Strong implies weak. Use SF when actions can be transiently disabled by other processes.

## Module-Level Constructs

| Construct | Purpose |
|-----------|---------|
| `EXTENDS M1, M2` | Import declarations and definitions |
| `CONSTANTS C1, C2` | Declare constant parameters |
| `VARIABLES x, y` | Declare state variables |
| `ASSUME P` | Assert assumption |
| `THEOREM P` | Assert provable theorem |
| `LOCAL def` | Make definition local to module |
| `F(x1,...,xn) == exp` | Define operator |
| `f[x \in S] == exp` | Define recursive function |
| `INSTANCE M WITH p1 <- e1` | Import with substitutions |
| `N == INSTANCE M WITH ...` | Named instantiation (creates `N!F`) |

## Control Expressions

```tla
IF p THEN e1 ELSE e2                  \* Conditional (ELSE required)
CASE p1 -> e1 [] p2 -> e2             \* Case expression
CASE ... [] OTHER -> e                 \* Case with default
LET d1 == e1  d2 == e2  IN e          \* Local definitions
```

## TLA+2 Additions

### Recursive Operators

```tla
RECURSIVE fact(_)
fact(n) == IF n = 0 THEN 1 ELSE n * fact(n-1)
```

Requires `RECURSIVE` declaration before use. Supports mutual recursion.

### LAMBDA

```tla
F(LAMBDA a, b : a + 2*b)
```

### Proofs (for TLAPS)

```tla
THEOREM Thm == ...
PROOF
  <1>1. Step1
    BY DEF Init
  <1>2. Step2
    <2>1. SubStep
      OBVIOUS
    <2>2. QED
      BY <2>1
  <1>3. QED
    BY <1>1, <1>2
```

Keywords: `BY`, `OBVIOUS`, `OMITTED`, `QED`, `HAVE`, `TAKE`, `WITNESS`, `PICK`, `SUFFICES`, `USE`, `HIDE`, `CASE`, `ASSUME`/`PROVE`, `NEW`.

## Operator Precedence (low to high)

| Level | Operators |
|-------|-----------|
| 1 | `=>` |
| 2 | `<=>`, `\equiv`, `~>` |
| 3 | `/\`, `\/` |
| 5 | `=`, `#`, `<`, `>`, `\in`, `\notin`, `\subseteq` and other comparisons |
| 8 | `\`, `\cap`, `\cup` |
| 9 | `..` |
| 10 | `+`, `-` |
| 13 | `*`, `/`, `\div` |
| 14 | `^` |
| 15 | `'` (prime) |

## Expression Levels

TLA+ categorizes expressions into four levels:

1. **Constant** — only constants and constant-level operators
2. **State** — variables and `ENABLED`
3. **Action** — primed operators (`'`) and action composition
4. **Temporal** — `[]`, `<>`, `~>`, `\EE`, `\AA`

Restrictions: primed expressions only accept state/constant arguments. In `[][A]_f`: A must be action-level, f must be state-level.

## ASCII Symbol Quick-Lookup

| Want | Type |
|------|------|
| `\in` | Set membership |
| `\notin` | Non-membership |
| `\A` | For all |
| `\E` | There exists |
| `\AA` | Temporal universal |
| `\EE` | Temporal existential |
| `<<` `>>` | Angle brackets (tuples) |
| `[]` | Always (box) |
| `<>` | Eventually (diamond) |
| `~>` | Leads-to |
| `\|->` | Maps-to (in function/record constructors) |
| `->` | Function arrow (in type sets) |
| `==` | Definition |
| `'` | Prime (next state) |
| `\cup` / `\union` | Set union |
| `\cap` / `\intersect` | Set intersection |
| `\subseteq` | Subset-or-equal |
| `\X` / `\times` | Cartesian product |
| `\o` / `\circ` | Sequence concatenation |
| `\div` | Integer division |
| `\cdot` | Action composition |
| `WF_` | Weak fairness |
| `SF_` | Strong fairness |
| `--------` | Module separator (4+ dashes) |
| `========` | Module end (4+ equals) |
