---
type: lemma
title: "Finite product formula for weighted principal minors"
status: draft
source:
  kind: note
depends_on: [grh_principal_minor_of_forall]
uses_definitions: [grh_weight_minors, grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weightMinors_eq_det_zpow_mul_prod"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "35-40"
  statement_hash: "1c655cf22c0b"
  proof_hash: "41c6c903dad3"
---

## Statement

Let $`n`$ be a finite index set, let $`w:n\to\mathbb Z`$, and let $`x`$ be a complex matrix indexed by $`n\times n`$ with $`\det x\ne0`$. For each integer $`t`$, let $`\Delta_{S_t}(x)`$ be the [principal minor](../definitions/grh_principal_minor.md)
```math
\Delta_{S_t}(x)=\det\bigl(x|_{S_t\times S_t}\bigr),\qquad S_t=\{i\in n:t\le w(i)\},
```
where the determinant of the empty matrix is $`1`$. Let $`m_w(x)`$ be the [weight minors](../definitions/grh_weight_minors.md)
```math
m_w(x)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\Delta_{S_t}(x)}{\begin{cases}\det x,&t\le0,\\1,&t>0.\end{cases}}
```
Here the finite-support product multiplies the factors different from $`1`$; under the stated hypotheses only finitely many factors differ from $`1`$.

For every $`a,b\in\mathbb Z`$, if $`a\le w(i)\le b`$ for every $`i\in n`$, then
```math
m_w(x)=(\det x)^a\prod_{\substack{t\in\mathbb Z\\a< t\le b}}\Delta_{S_t}(x).
```
The exponent $`a`$ is an integer exponent, with negative exponents interpreted using the inverse of the nonzero determinant. An empty product is $`1`$.

## Proof

If $`n=\varnothing`$, then $`\det x=1`$, every minor is $`1`$, and both sides equal $`1`$. Otherwise $`a\le b`$, and $`S_t=n`$ for $`t\le a`$ while $`S_t=\varnothing`$ for $`t>b`$, so the factors equal $`1`$ outside a window $`(L,U]`$ with $`L\le\min(a,0)`$ and $`U\ge\max(b,0)`$. On that window the numerators give $`(\det x)^{a-L}\prod_{a< t\le b}\Delta_{S_t}(x)`$ and the denominators give $`(\det x)^{-L}`$, and their quotient is the right-hand side because $`\det x\ne0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L35-L40)

```lean
lemma weightMinors_eq_det_zpow_mul_prod a b (h : ∀ i, a ≤ w i ∧ w i ≤ b) : weightMinors w x =
  x.det ^ a * ∏ t ∈ Ioc a b, principalMinor x (t ≤ w ·) := by rw [weightMinors,
  finprod_eq_prod_of_mulSupport_subset (s := Ioc (-|a|) (|a| ⊔ b)), prod_div_distrib,
  ← (Ioc a b).prod_sdiff, ← (Ioc (-|a|) a).prod_subset, prod_eq_pow_card, mul_div_right_comm,
  ← (Ioc (-|a|) 0).prod_subset, prod_eq_pow_card, ← zpow_natCast_sub_natCast₀ hx] <;>
  norm_num <;> grind [principalMinor_of_forall, principalMinor_of_forall_not]
```
