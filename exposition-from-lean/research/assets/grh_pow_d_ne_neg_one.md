---
type: lemma
title: "No natural power of $d$ is congruent to $-1$ modulo $N_0$"
status: draft
source:
  kind: note
depends_on: [grh_lt_d]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.pow_d_ne_neg_one"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "212-215"
  statement_hash: "868dbb3ac76c"
  proof_hash: "d8ccbbeea439"
---

## Statement

Let $`N_0,d\in\mathbb N`$ satisfy $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Then for every $`n\in\mathbb N`$, including $`n=0`$, the class $`\bar d`$ of $`d`$ in $`\mathbb Z/N_0\mathbb Z`$ satisfies $`\bar d^{\,n}\ne -1`$.

## Proof

Since $`N_0`$ divides the positive integer $`2(d+1)`$, we have $`N_0>0`$. Thus $`18480\mid N_0`$ gives $`N_0\ge 18480`$. Also $`4\mid N_0`$, so we can write $`N_0=2M`$ with $`M`$ even. From $`N_0\mid 2(d+1)`$ there is a natural number $`k`$ such that $`2(d+1)=2Mk`$. Cancelling $`2`$ gives $`d+1=Mk`$. As $`M`$ is even, $`d+1`$ is even, so $`d-1`$ is also even. Write $`d-1=2\ell`$ with $`\ell\in\mathbb N`$, using $`d\ge 2`$ from primality. Then

```math
d^2-1=(d+1)(d-1)=Mk\cdot 2\ell=N_0k\ell.
```

Reducing modulo $`N_0`$ gives $`\bar d^2=1`$. If $`n=2j`$ for some $`j\in\mathbb N`$, then $`\bar d^{\,n}=(\bar d^2)^j=1`$. Here $`1\ne -1`$, since equality would imply $`N_0\mid 2`$, contrary to $`N_0\ge 18480`$. If $`n=2j+1`$ for some $`j\in\mathbb N`$, then $`\bar d^{\,n}=(\bar d^2)^j\bar d=\bar d`$. Equality to $`-1`$ would imply $`N_0\mid d+1`$, contrary to the hypothesis. Both divisibility implications use the fact that a natural number has zero class in $`\mathbb Z/N_0\mathbb Z`$ exactly when $`N_0`$ divides it. The two parity cases cover all natural exponents.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L212-L215)

```lean
/-- No power dⁿ, n ≥ 0, is congruent to −1 modulo N₀. -/
lemma Parameters.pow_d_ne_neg_one n : (P.d : ZMod P.N₀) ^ n ≠ -1 := by
  obtain ⟨⟨⟩⟩ := P.4.odd_iff.2 (by grind [lt_d]), P.5
  simp_all [← natCast_eq_zero_iff]
  induction n using Nat.twoStepInduction <;> grind
```
