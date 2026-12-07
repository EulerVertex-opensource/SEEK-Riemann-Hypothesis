---
type: lemma
title: "Convolution by a central idempotent is an $\\ell^2$ contraction"
status: draft
source:
  kind: note
depends_on: [grh_self_adjoint]
uses_definitions: [grh_is_central_proj]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsCentralProj.sum_norm_conv_le"
  module: "Lib.General.Groups.CentralConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralConvolution.lean"
  lines: "22-28"
---

## Statement

Let $`G`$ and $`H`$ be finite groups, $`\varphi : G \to H`$ a group homomorphism, $`V`$ a complex inner product space, and $`e \in \mathbb{C}[G]`$ a [central idempotent](../definitions/grh_is_central_proj.md). Then for every function $`f : H \to V`$,
```math
\sum_{s \in H} \left\| \sum_{t \in G} e(t)\, f\bigl(\varphi(t)^{-1} s\bigr) \right\|^2 \le \sum_{s \in H} \|f(s)\|^2.
```

## Proof

Consider the unitary representation $`L`$ of $`G`$ on $`\ell^2(H, V)`$ given by left translation $`(L_t f)(s) = f(\varphi(t)^{-1} s)`$. Since $`e`$ is idempotent, the operator $`P = L(e) = \sum_{t \in G} e(t) L_t`$ is idempotent on $`\ell^2(H, V)`$. By [self-adjointness of central idempotents](grh_self_adjoint.md) applied to the $`G`$-invariant inner product on $`\ell^2(H, V)`$, $`P`$ is symmetric (self-adjoint). Therefore $`P`$ is the orthogonal projection onto a closed subspace $`K \subseteq \ell^2(H, V)`$, and orthogonal projections are contractions: $`\|P f\|_2 \le \|f\|_2`$. Squaring both sides gives the stated inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralConvolution.lean#L22-L28)

```lean
lemma IsCentralProj.sum_norm_conv_le (he : IsCentralProj e) {H} [Group H] [Fintype H] (φ : G →* H)
    (f : H → V) : ∑ s, ‖∑ t, e.coeff t • f ((φ t)⁻¹ * s)‖ ^ 2 ≤ ∑ s, ‖f s‖ ^ 2 := by
  let L t := LinearIsometryEquiv.piLpCongrLeft 2 ℂ V (.mulLeft (φ t))
  choose K _ h using LinearMap.isSymmetricProjection_iff_eq_coe_starProjection.1 ⟨he.1.map _,
    he.self_adjoint ⟨⟨(L · |>.1.1), by aesop⟩, by aesop⟩ 1 (innerₛₗ ℂ) (L · |>.inner_map_map)⟩
  simpa (disch := positivity) [PiLp.norm_eq_of_L2, asAlgebraHom_eq_sum, L] using
    congr(‖$h (.toLp 2 f)‖).trans_le (K.norm_starProjection_apply_le _)
```
