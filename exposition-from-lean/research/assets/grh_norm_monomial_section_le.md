---
type: lemma
title: "A p-adic norm bound for a monomial section"
status: draft
source:
  kind: note
depends_on: [grh_naive_height_spec]
uses_definitions: [grh_monomial_section, grh_naive_height, grh_monomial_deg, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.norm_monomialSection_le"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "181-182"
  statement_hash: "1bd0a9a578ca"
  proof_hash: "e6f9ada1de3e"
---

## Statement

Let $`d\in\mathbb N`$ be prime with $`d\equiv 7\pmod 8`$, and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) with parameter $`d`$. Let $`p\in\mathbb N`$ be prime and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, meaning a ring homomorphism into the completed algebraic closure of $`\mathbb Q_p`$. Write $`\Lambda`$ for the period lattice of $`C`$, $`A`$ for its area, $`t`$ and $`a_1`$ for the distinguished point and coefficient of $`C`$, and $`\sigma_C`$ for its chosen sigma function. The normalized twisted translate $`\theta_C`$ is

```math
(U_t\sigma_C)(z)=\exp\!\left(-\frac{\pi}{A}\left(z\overline t+\frac{|t|^2}{2}\right)\right)\sigma_C(z+t),
\qquad
\theta_C(z)=\frac{(U_t\sigma_C)(z)}{(U_t\sigma_C)(0)},
```

with complex division by zero taken to be zero. Recall the sigma–theta expression $`G_C`$ and the [naive](../definitions/grh_naive_height.md) $`p`$-adic height $`h_{C,\iota_p}`$:

```math
G_C(z)=\sigma_C(z)\left[\sigma_C'(z)\theta_C(z)-\sigma_C(z)\left(\theta_C'(z)+\frac{a_1}{2}\theta_C(z)\right)\right],
\qquad
h_{C,\iota_p}(z)=\max\bigl\{|\iota_p(\sigma_C(z))|_p,\,|\iota_p(\theta_C(z))|_p\bigr\}.
```

Then for every $`(a,b,c)\in\mathbb N\times(\mathbb N\times\mathbb N)`$ and every $`w\in\mathbb C`$, the [monomial section](../definitions/grh_monomial_section.md) $`M_{a,b,c}=\theta_C^a\sigma_C^{2b}G_C^c`$ satisfies, with the [weighted degree](../definitions/grh_monomial_deg.md) $`\deg(a,b,c)=a+2b+3c`$,

```math
\left|\iota_p\!\left(\theta_C(w)^a\sigma_C(w)^{2b}G_C(w)^c\right)\right|_p
\le h_{C,\iota_p}(w)^{a+2b+3c}.
```

## Proof

Write $`H=h_{C,\iota_p}(w)`$. Then $`|\iota_p(\theta_C(w))|_p\le H`$ and $`|\iota_p(\sigma_C(w))|_p\le H`$ by definition of the maximum, and $`|\iota_p(G_C(w))|_p\le H^3`$ by the specification of the naive height. Since $`\iota_p`$ is a ring homomorphism and the norm is multiplicative, multiplying these bounds gives $`H^aH^{2b}(H^3)^c=H^{a+2b+3c}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IntegralParameter.lean#L181-L182)

```lean
/-- For d a prime ≡ 7 mod 8, a ring map ι : ℂ → ℂ_p and x = (a, b, c), the monomial θ^a·σ^{2b}·G^c,
G = `CMLattice.phiThetaCube`, satisfies |ι(value at w)| ≤ h(w)^{a+2b+3c}, with h the height
`CMLattice.naiveHeight`. -/
lemma CMLattice.norm_monomialSection_le x w : ‖ιₚ (C.monomialSection x w)‖ ≤
  C.naiveHeight w ^ monomialDeg x := by simp [pow_add, pow_mul']; bound [C.naiveHeight_spec w]
```
