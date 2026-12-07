---
type: lemma
title: "Square of the finite Weil multiplier ratio"
status: draft
source:
  kind: note
depends_on: [grh_fin_multiplier_ne_zero, grh_map_fin_multiplier_mul_conj, grh_weil_multiplier_neg]
uses_definitions: [grh_multiplier_ratio, grh_upsilon_u1, grh_weil_data, grh_fin_multiplier, grh_gl_multiplier, grh_g_neg, grh_weil_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "multiplierRatio_sq"
  module: "Lib.CM.Reciprocity.SemilinearWeilLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Reciprocity/SemilinearWeilLaw.lean"
  lines: "28-30"
  statement_hash: "1c79fbd18c7b"
  proof_hash: "d2b009b96f88"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set. Write $`G_f(E,n)`$ for the group of invertible $`n\times n`$ matrices $`g`$ over the finite adeles $`\mathbb A_{E,f}`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose for the CM involution on the finite adeles. Write $`\Delta_f(g)`$ for the [finite adelic multiplier](../definitions/grh_fin_multiplier.md), the value $`\Delta_{\mathrm{GL}}(g)`$ of the [multiplier of an invertible finite adelic matrix](../definitions/grh_gl_multiplier.md) on the underlying invertible matrix, and $`\upsilon_{U(1)}`$ for the [splitting character restricted to the norm-one ideles](../definitions/grh_upsilon_u1.md), viewed as complex-valued. For every unital ring homomorphism $`\sigma\colon\mathbb C\to\mathbb C`$ and every $`g\in G_f(E,n)`$, let $`\det_f(g)`$ be the norm-one adelic determinant of $`(1,g)`$ in the adelic unitary group with all archimedean signs positive. Then the [multiplier ratio](../definitions/grh_multiplier_ratio.md) $`\delta_\sigma(g)=\sigma(\Delta_f(g))/\Delta_f(g)`$ satisfies

```math
\left(\frac{\sigma(\Delta_f(g))}{\Delta_f(g)}\right)^2
=\frac{\upsilon_{U(1)}(\det_f(g))}{\sigma(\upsilon_{U(1)}(\det_f(g)))}.
```

## Proof

Put $`d=\Delta_f(g)`$ and $`u=\upsilon_{U(1)}(\det_f(g))`$. Let $`h_+=(1,g)`$ in the adelic unitary group with all signs positive and let $`h_-=h_+^-`$ be its image under the [identification with the group with all signs negative](../definitions/grh_g_neg.md). This identification carries each archimedean identity to the identity and leaves the finite component $`g`$ unchanged. In the formula for the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) $`\Delta_{\mathbb A}`$, each archimedean factor for either point is the conjugate of the determinant of the identity block on the negative coordinates. This factor is $`1`$, including for the empty block. Thus the Weil multiplier of each point is $`d`$.

Since reversing all signs preserves the underlying adelic matrix, the adelic matrices of $`h_-`$ and $`h_+`$ agree. Their sign vectors are pointwise negatives of one another. Apply the [conjugation of the Weil multiplier under reversal of signs](grh_weil_multiplier_neg.md) with $`h_-`$ as its first point and $`h_+`$ as its second. The determinant in that identity is the determinant of the second point, which is $`\det_f(g)`$ by definition. Substituting the two multiplier values gives $`\overline d=u d`$.

By [invariance of the product of the finite multiplier and its conjugate](grh_map_fin_multiplier_mul_conj.md), $`\sigma(d)\sigma(\overline d)=d\overline d`$. Since $`\sigma`$ preserves multiplication, substituting $`\overline d=u d`$ gives

```math
\sigma(u)\,\sigma(d)^2=u d^2.
```

By the [nonvanishing of the finite multiplier](grh_fin_multiplier_ne_zero.md), $`d\ne 0`$. Also $`u`$ lies on the unit circle, so $`u\ne 0`$. A unital ring homomorphism from a field to a field sends nonzero elements to nonzero elements, since it sends a multiplicative inverse to a multiplicative inverse. Hence $`\sigma(u)\ne 0`$. Dividing the displayed identity by $`\sigma(u)d^2`$ yields the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Reciprocity/SemilinearWeilLaw.lean#L28-L30)

```lean
/-- For an embedding σ of ℂ into itself and a finite point g of the unitary group, the square of
the factor σΔ(g)/Δ(g) (`multiplierRatio`) equals υ(det g)/σ(υ(det g)). -/
lemma multiplierRatio_sq : multiplierRatio σ g ^ 2 = upsilonU1.1 (detFin 1 g) / σ (upsilonU1.1
  (detFin 1 g)) := by grind [multiplierRatio, finMultiplier_ne_zero, map_finMultiplier_mul_conj,
  map_eq_zero, by simpa using weilMultiplier_neg (g := (1, g)) rfl (G.mat_neg (s := 1) (1, g))]
```
