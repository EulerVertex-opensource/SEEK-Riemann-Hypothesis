---
type: lemma
title: "Weierstrass equation for the translated coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_translated_wp_deriv, grh_translated_wp, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.weierstrass_equation"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "319-321"
  statement_hash: "9b45ae1298a0"
  proof_hash: "529c2f542202"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with underlying period pair $`L`$, period lattice $`\Lambda_C\subseteq\mathbb C`$, and distinguished complex numbers $`t`$ and $`a_1`$. Write $`\wp_L`$ for the associated Weierstrass function and $`\wp_L'`$ for its derivative. For every $`z\in\mathbb C`$ with $`z+t\notin\Lambda_C`$, let $`\xi_C`$ be the [translated Weierstrass function](../definitions/grh_translated_wp.md) and $`\eta_C`$ the [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md):
```math
\xi_C(z)=\wp_L(z+t)-\wp_L(t),\qquad
\eta_C(z)=\frac{\wp_L'(z+t)-a_1\xi_C(z)}{2}.
```
Then
```math
\eta_C(z)^2+a_1\xi_C(z)\eta_C(z)=\xi_C(z)^3+\xi_C(z).
```

## Proof

Put $`e=\wp_L(t)`$ and $`X=\xi_C(z)`$. Since $`t\notin\Lambda_C`$ and $`2t\in\Lambda_C`$, we have $`\wp_L'(t)=0`$. Subtracting the Weierstrass differential equation at $`t`$ from the one at $`z+t`$ gives $`\wp_L'(z+t)^2=4X^3+12eX^2+(12e^2-g_2)X`$, which is $`4X^3+a_1^2X^2+4X`$ because $`g_2=12e^2-4`$ and $`a_1^2=12e`$. Substituting $`\wp_L'(z+t)=2\eta_C(z)+a_1X`$ gives $`4(\eta_C(z)^2+a_1X\eta_C(z))=4(X^3+X)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L319-L321)

```lean
/-- For z with z − t ∉ Λ, the functions ξ and φ satisfy the Weierstrass equation φ(z)² +
a₁ξ(z)φ(z) = ξ(z)³ + ξ(z). -/
lemma weierstrass_equation (hz : z + C.t ∉ C.Λ) :
    C.translatedWpDeriv z ^ 2 + C.a₁ * C.translatedWp z * C.translatedWpDeriv z =
  C.translatedWp z ^ 3 + C.translatedWp z := by grind [translatedWpDeriv]
```
