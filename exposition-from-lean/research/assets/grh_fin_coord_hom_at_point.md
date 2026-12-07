---
type: lemma
title: "Finite adelic coordinates of a matrix in the chosen frames"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_coord, grh_hom_at_point, grh_mat_to_vec, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finCoord_homAtPoint"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "37-39"
  statement_hash: "6f4e70eaf526"
  proof_hash: "a65c7efd63e1"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\iota`$ and $`\iota'`$ be finite index sets, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$. Take Hermitian spaces with a chosen adelic point $`V`$ for $`(E,\iota,\varepsilon)`$ and $`V'`$ for $`(E,\iota',\varepsilon')`$, with distinguished adelic frames $`x_V`$ and $`x_{V'}`$. Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, with finite idele $`\alpha\in\mathbb A_{E,f}^\times`$. Write $`\pi_f\colon\mathbb A_E\to\mathbb A_{E,f}`$ for the projection to the finite adeles and $`x_{V,f},x_{V',f}`$ for the entrywise finite projections of $`x_V,x_{V'}`$. For every $`X\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$, the following equality holds as functions from $`\iota'\times\iota`$ to $`\mathbb A_{E,f}`$.

```math
c_f\bigl(\mathrm{vec}_{V,V'}(X)\bigr)
=\mathrm{vec}\bigl(\alpha^{-1}\cdot(x_{V',f}^{-1}\,\pi_f(X)\,x_{V,f})\bigr).
```

Here $`c_f`$ is the [finite coordinate map](../definitions/grh_fin_coord.md), $`\mathrm{vec}_{V,V'}`$ gives the [adelic coordinates of a homomorphism in the chosen frames](../definitions/grh_hom_at_point.md), $`\pi_f(X)`$ is taken entrywise, $`\alpha^{-1}`$ acts by entrywise multiplication using its underlying finite adele, and the [vectorization](../definitions/grh_mat_to_vec.md) $`\mathrm{vec}`$ reads a matrix as a function of its row and column.

## Proof

Entrywise, $`c_f`$ applies $`z\mapsto\alpha^{-1}\pi_f(z)`$ to the matrix $`x_{V'}^{-1}Xx_V`$. Since $`\pi_f`$ is a ring homomorphism, it commutes with matrix products and inverses, so $`\pi_f(x_{V'}^{-1}Xx_V)=x_{V',f}^{-1}\,\pi_f(X)\,x_{V,f}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L37-L39)

```lean
lemma Space.finCoord_homAtPoint : finCoord (V.homAtPoint V' x) =
  matToVec (A.α⁻¹.1 • (V'.xFin⁻¹.1 * x.map Prod.snd * V.xFin.1)) :=
  funext (by simp [homAtPoint, matToVec, xFin, Matrix.mul_apply, Prod.snd_sum, ← map_inv])
```
