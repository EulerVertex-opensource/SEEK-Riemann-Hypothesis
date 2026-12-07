---
type: definition
title: "Vacuum for a Heisenberg pairing and a measure"
status: draft
depends_on: [grh_heisenberg_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "322-328"
  statement_hash: "6df3fbc898f6"
  proof_hash: "28eee14f4991"
uses_definitions: []
---

## Statement

Let $`W`$ be an abelian group written additively, equipped with a topology and a measurable structure. Let $`H`$ be a [Heisenberg structure](grh_heisenberg_2.md) on $`W`$, with a pairing $`\beta_H\colon W\times W\to\mathbb C`$ that is jointly continuous, is multiplicative in each argument with respect to addition in $`W`$, has modulus one, and satisfies $`\beta_H(x,x)=1`$ for every $`x\in W`$. Let $`\mu`$ be a measure on $`W`$ and $`e\colon W\to\mathbb C`$ a function. We say that $`e`$ is a vacuum for $`(H,\mu)`$ if all six conditions below hold.

- $`e`$ is continuous.
- $`e(0)=1`$.
- For every $`x\in W`$, $`e(-x)=e(x)`$.
- For every $`x\in W`$, $`\overline{e(x)}=e(x)`$, so $`e`$ is real-valued as a complex-valued function.
- For every $`y\in W`$ and then every $`x\in W`$, the twisted convolution identity holds

  $`\displaystyle \int_W e(z)\,\bigl(\beta_H(z,y)\,\bigl(\beta_H(z+y,x)\,e(x-(z+y))\bigr)\bigr)\,d\mu(z)=e(y)e(x).`$

  The integral is the Bochner integral, with the convention that it has value zero when the integrand is not integrable.
- $`e`$ is integrable with respect to $`\mu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L322-L328)

```lean
/-- The function e: W → ℂ is a vacuum for β and μ: continuous, integrable, even, real-valued,
e(0) = 1, and ∫ e(z)e(x−y−z)β(z,y)β(z+y,x) dμ(z) = e(y)e(x). -/
class IsVacuum where
  cont : Continuous e
  apply_zero : e 0 = 1
  apply_neg x : e (-x) = e x
  conj_apply x : conj (e x) = e x
  twisted_conv y x : ∫ z, e z * (β H z y * (β H (z + y) x * e (x - (z + y)))) ∂μ = e y * e x
  integrable : Integrable e μ
```
