---
type: lemma
title: "A valuation upper bound is equivalent to a norm lower bound"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ell_val]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "ellVal_le_iff"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "26-27"
  statement_hash: "744ad71229bf"
  proof_hash: "3bc0b32e7a30"
---

## Statement

Let $`\ell`$ be a prime natural number, and equip the fixed algebraic closure $`\overline{\mathbb Q_\ell}`$ of $`\mathbb Q_\ell`$ with its $`\ell`$-adic norm. For every $`x\in\overline{\mathbb Q_\ell}`$ and every nonnegative real number $`c`$, one has

```math
v_\ell^+(x)\le c
\quad\Longleftrightarrow\quad
\ell^{-c}\le\|x\|.
```

Here $`c`$ on the left is embedded in $`[0,\infty]`$, and the power on the right is a real power with $`\ell`$ viewed as a real number. The [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation $`v_\ell^+\colon\overline{\mathbb Q_\ell}\to[0,\infty]`$ is defined by

```math
v_\ell^+(x)=
\begin{cases}
\infty,&\|x\|=0,\\
\max\{-\log_\ell\|x\|,0\},&\|x\|\ne0.
\end{cases}
```

## Proof

Suppose $`x\ne 0`$, so $`\|x\|>0`$. By the definition of the valuation and the hypothesis $`c\ge 0`$,
```math
v_\ell^+(x)\le c
\quad\Longleftrightarrow\quad
\max\{-\log_\ell\|x\|,0\}\le c
\quad\Longleftrightarrow\quad
-c\le\log_\ell\|x\|.
```
Since $`\ell>1`$, exponentiating both sides in base $`\ell`$ gives the equivalent inequality $`\ell^{-c}\le\|x\|`$.

At $`x=0`$, the left side is false because $`v_\ell^+(0)=\infty`$ and $`c`$ is finite. The right side is also false because $`\|0\|=0`$ and $`\ell>0`$ implies $`\ell^{-c}>0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L26-L27)

```lean
lemma ellVal_le_iff : ellVal x ≤ c ↔
  ℓ ^ (-c.toReal) ≤ ‖x‖ := by simpa using ellVal_le_add_iff norm_one.le
```
