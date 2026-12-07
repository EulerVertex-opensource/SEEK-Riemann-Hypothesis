---
type: lemma
title: "Divisibility in the integral ℓ-adic algebraic closure and additive valuation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_int_qp_bar, grh_ell_val]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "dvd_iff_ellVal_le"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "29-31"
  statement_hash: "07bb2fc58c0b"
  proof_hash: "44335fbb177e"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`K=\overline{\mathbb Q_\ell}`$ carry its extended $`\ell`$-adic norm, and let
```math
\mathcal O=\{z\in K:\|z\|\le 1\}.
```
For $`z\in K`$, define the extended nonnegative valuation
```math
v_\ell^+(z)=
\begin{cases}
\infty,&\|z\|=0,\\
\max\{-\log_\ell\|z\|,0\},&\|z\|\ne0,
\end{cases}
```
with values in $`[0,\infty]`$. Then for every $`x,y\in\mathcal O`$,
```math
x\mid y\text{ in }\mathcal O
\quad\Longleftrightarrow\quad
v_\ell^+(x) \le v_\ell^+(y).
```
Here divisibility means that there exists $`a\in\mathcal O`$ with $`y=xa`$, and the valuations are evaluated on the underlying elements of $`K`$.

## Proof

First, divisibility in $`\mathcal O`$ is equivalent to $`\|y\|\le\|x\|`$. Indeed, if $`y=xa`$ with $`a\in\mathcal O`$, multiplicativity of the norm gives
```math
\|y\|=\|x\|\|a\|\le\|x\|.
```
Conversely, suppose $`\|y\|\le\|x\|`$. If $`x=0`$, this inequality forces $`y=0`$, so $`y=x\cdot0`$. If $`x\ne0`$, set $`a=y/x`$ in $`K`$. Since $`\|x\|>0`$, multiplicativity of the field norm gives
```math
\|a\|=\frac{\|y\|}{\|x\|}\le1.
```
Thus $`a\in\mathcal O`$ and $`y=xa`$. This is the valuation-ring divisibility criterion for the ring of integers, expressed in terms of the norm.

For nonzero $`z\in\mathcal O`$, we have $`0<\|z\|\le1`$. Since $`\ell>1`$, the function $`t\mapsto-\log_\ell t`$ is nonnegative and strictly decreasing on $`(0,1]`$. Thus the [truncated valuation](../definitions/grh_ell_val.md) equals $`-\log_\ell\|z\|`$ there, and for nonzero $`x,y\in\mathcal O`$ we obtain
```math
v_\ell^+(x)\le v_\ell^+(y)
\quad\Longleftrightarrow\quad
\|y\|\le\|x\|.
```
If $`y=0`$, both inequalities hold because $`v_\ell^+(y)=\infty`$ and $`\|y\|=0`$. If $`x=0`$ and $`y\ne0`$, both fail because $`v_\ell^+(x)=\infty>v_\ell^+(y)`$ and $`\|x\|=0<\|y\|`$. Combining the two equivalences proves the assertion. In particular, $`v_\ell^+(0)=\infty`$, every element divides zero, and zero divides only zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L29-L31)

```lean
lemma dvd_iff_ellVal_le {x y : intQpBar ℓ} : x ∣ y ↔ ellVal x.1 ≤ ellVal y.1 :=
  (Valuation.integer.integers
  _).dvd_iff_le.trans (by simpa [-ellVal] using! (ellVal_le_add_iff (c := 0) y.2).symm)
```
