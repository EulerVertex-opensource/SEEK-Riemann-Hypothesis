---
type: lemma
title: "Heisenberg covariance of the dual-pair Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_space_omega_u3f1, grh_on_hom_mul_vec]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_a, grh_space_2, grh_aut_char, grh_g, grh_g_mat, grh_space_hom, grh_u1d4ae, grh_pair_weil, grh_hom_heis_op, grh_rat_coord_matrix, grh_hom_at_point, grh_space_omega, grh_pair_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "pairWeil_homHeisOp"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "32-34"
---

## Statement

Let $`E`$ be a CM number field with a chosen [CM type](../definitions/grh_cm_type_2.md), given by one complex embedding inducing each infinite place, and a fixed [Weil datum](../definitions/grh_weil_data.md). Write $`\mathbb A_E`$ for its [adele ring](../definitions/grh_a.md). Let $`n,n_0`$ be finite index sets with sign functions $`t\colon n\to\{\pm1\}`$ and $`t_0\colon n_0\to\{\pm1\}`$. Take [Hermitian spaces with chosen adelic frames](../definitions/grh_space_2.md) $`U`$ for $`(E,n,t)`$ and $`V_0`$ for $`(E,n_0,t_0)`$, with frames $`x_U`$ and $`x_{V_0}`$, respectively.

Let $`a,b\in\mathrm{AutChar}(E)`$ be [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles, trivial on rational points, and take $`g\in G(E,t)`$ and $`g_0\in G(E,t_0)`$ in the corresponding [adelic unitary groups](../definitions/grh_g.md). For either space $`V=U,V_0`$ and an element $`h`$ of its corresponding group, write $`\widetilde h`$ for the [underlying adelic matrix](../definitions/grh_g_mat.md). Its [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) is $`M_V(h)=V.\mathrm{ratCoordMatrix}(h)=x_V\widetilde h x_V^{-1}`$.

Let $`w\in\mathrm{Mat}_{n_0\times n}(\mathbb A_E)`$ be arbitrary. In rational coordinates it represents one adelic linear map from $`U`$ to $`V_0`$. Let $`H=\mathrm{Hom}(U,V_0)`$ be the [Hermitian Hom space](../definitions/grh_space_hom.md) and take any $`f\in\mathcal S(H)`$, the [vacuum model](../definitions/grh_u1d4ae.md) of its Weil representation. The [dual-pair Weil representation](../definitions/grh_pair_weil.md) $`\mathrm{pairWeil}_{U,V_0,a,b}`$ (written $`\omega_{a,b}`$ in the linked definition) and the [Heisenberg operator](../definitions/grh_hom_heis_op.md) (writing $`\mathrm{homHeisOp}(y)=\varrho_{U\to V_0}(y)`$ for every rational-coordinate matrix $`y\in\mathrm{Mat}_{n_0\times n}(\mathbb A_E)`$) satisfy

```math
\mathrm{pairWeil}_{U, V_0, a, b}(g, g_0)\bigl(\mathrm{homHeisOp}(w)(f)\bigr) = \mathrm{homHeisOp}\bigl(V_0.\mathrm{ratCoordMatrix}(g_0) \cdot w \cdot U.\mathrm{ratCoordMatrix}(g^{-1})\bigr)\bigl(\mathrm{pairWeil}_{U, V_0, a, b}(g, g_0)(f)\bigr).
```

## Proof

The Heisenberg operator uses the [frame coordinates](../definitions/grh_hom_at_point.md) of $`w`$, given by the entries of $`x_{V_0}^{-1}wx_U`$. By [Heisenberg covariance of the Weil representation](../assets/grh_space_omega_u3f1.md), moving the [Weil operator](../definitions/grh_space_omega.md) for the induced Hom-space action of the given pair past the Heisenberg operator applies that action to these frame coordinates. By [the matrix formula for the Hom-space action](../assets/grh_on_hom_mul_vec.md), the resulting coordinates are the entries of

```math
\widetilde{g_0}\,(x_{V_0}^{-1}wx_U)\,\widetilde{g^{-1}}
= x_{V_0}^{-1}\bigl(M_{V_0}(g_0)\,w\,M_U(g^{-1})\bigr)x_U.
```

This is the frame-coordinate matrix of the parameter on the right-hand side. The [determinant-character scalar](../definitions/grh_pair_char.md) $`a(\det g_0)b(\det g)^{-1}`$ in the dual-pair Weil operator commutes with the complex-linear Heisenberg operator, giving the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L32-L34)

```lean
lemma pairWeil_homHeisOp [WeilData E] a b w f : pairWeil U _ a b (g, g₀) (homHeisOp w f) =
  homHeisOp (V₀.ratCoordMatrix g₀ * w * U.ratCoordMatrix g⁻¹) (pairWeil U V₀ a b
  (g, g₀) f) := by simp [pairWeil, homHeisOp, ω_ϱ, homAtPoint, ↓G.onHom_mulVec]
```
