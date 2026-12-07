---
type: definition
title: "Finite evaluation for a pair of consecutive lifts"
status: draft
depends_on: [grh_arrow_tensor, grh_zero_term_fin, grh_arrow_pair_splitting, grh_fin_heis_op, grh_stacked_t_fin, grh_arrow_pair_2, grh_flip_sum, grh_string_map, grh_real_weil, grh_integrated, grh_arrow_product]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair.finEval"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "168-169"
  statement_hash: "79b68621e9ed"
  proof_hash: "dfd0bad360d8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and Weil data, and write $`\alpha`$ for the finite idele in those data. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite index sets. Let $`V,V',V''`$ be framed Hermitian spaces on $`\iota,\iota',\iota''`$ with respective sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ taking values in $`\mathbb Z^\times=\{\pm1\}`$. For a common parameter $`N\in E`$ and $`s,s',s''\in\mathbb N`$, take gradings $`Y`$ of $`V`$ by $`(X,s)`$, $`Y'`$ of $`V'`$ by $`(X',s')`$, and $`Y''`$ of $`V''`$ by $`(X_0,s'')`$, all with parameter $`N`$. Let $`\mathsf A`$ be an [arrow pair](grh_arrow_pair_2.md) for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$.

Write $`I_A`$ for the standard definite space on $`A`$, with identity Gram matrix and identity adelic frame. Put $`W=V^-\oplus V''`$, the [orthogonal sum with the opposite of the first space](grh_flip_sum.md) with its adelic frame, and set $`H=\mathrm{Hom}(V',W)`$ and $`H_0=\mathrm{Hom}(I_{X'},I_X^-\oplus I_{X''})`$. For a framed Hermitian space $`S`$, write $`\mathcal S(S)`$ for its adelic Heisenberg Banach model and $`\mathcal W_f(S)`$ for the complex span in $`\mathcal S(S)`$ of the finite Heisenberg translates of its vacuum. We write $`\mathrm{ev}_{\mathsf A}`$ for the finite evaluation of $`\mathsf A`$, the complex-linear map

```math
\mathrm{ev}_{\mathsf A}\colon \mathcal S(H)\longrightarrow
\mathcal W_f(\mathrm{Hom}(I_X,I_{X'}))\otimes_{\mathbb C}
\mathcal W_f(\mathrm{Hom}(I_{X'},I_{X''})),
```

where the tensor product is algebraic.

Let $`T=\mathsf T_{Y,Y'}`$ and $`T'=\mathsf T_{Y',Y''}`$ be the [adelic string maps](grh_string_map.md), and let $`T^*`$ be the Hermitian adjoint of $`T`$ for $`V`$ and $`V'`$. If $`x_W`$ and $`x_{V'}`$ are the adelic frames of $`W`$ and $`V'`$, define the finite adelic vector $`u=\mathbf t_{Y,Y',Y''}`$, the [rescaled finite coordinates of the stacked map](grh_stacked_t_fin.md), by

```math
u=\alpha^{-1}\left(x_W^{-1}\begin{pmatrix}T^*\\ T'\end{pmatrix}x_{V'}\right)_f.
```

Here the finite component is taken entrywise and the matrix is read as a vector on $`(\iota\sqcup\iota'')\times\iota'`$. The [finite Heisenberg operator](grh_fin_heis_op.md) on $`\mathcal S(H)`$ is $`\varrho_f(u)=\mathrm{sc}(u)\,\varrho_H((0,\alpha u))`$, where $`\mathrm{sc}`$ is the standard lattice semicharacter and $`\varrho_H`$ is the adelic Heisenberg action.

Let $`\Sigma=\Sigma_{\mathsf A}`$ be the [splitting of the arrow pair](grh_arrow_pair_splitting.md). This is the composite of the splitting over the degree-zero part and the target splitting that removes the hyperbolic planes indexed by $`q`$, leaving $`H_0`$. The first splitting uses the positive-degree matrix indices, with degree given by target grade minus source grade. The second has hyperbolic index set $`q\times X'`$. Let $`g_\Sigma`$ be the fixed element adapted to $`\Sigma`$ with the frame equality at the identity frame parameter, as in the [finite zero-term map](grh_zero_term_fin.md). Let $`v_\Sigma`$ be the Fock vacuum acted on by the [Weil representation](grh_real_weil.md) on the archimedean Fock model of $`H`$ at the block-diagonal matrix formed from the archimedean components of $`g_\Sigma`$. Thus the finite zero-term map is $`Z^{\mathrm{fin}}_\Sigma(h)=Z_\Sigma(I_H(v_\Sigma)(h))`$, with $`I_H`$ the [integrated archimedean Heisenberg action](grh_integrated.md) and $`Z_\Sigma`$ the zero-term operator along $`\Sigma`$.

On the standard triple $`(I_X,I_{X'},I_{X''})`$, let $`\star_\otimes`$ be the [arrow tensor map](grh_arrow_tensor.md), the linear map induced by the bilinear [arrow product](grh_arrow_product.md) $`\star`$ on the two finite parts in the displayed tensor product, with values in $`\mathcal S(H_0)`$. For each standard triple, write $`L`$ for the [fixed complex-linear left inverse](../assets/grh_left_inverse_arrow_tensor.md) of its arrow tensor map on all of $`\mathcal S(H_0)`$. The [standard admissibility theorem](../assets/grh_exists_is_admissible_eval_std.md) uses this same $`L`$ for its triple, applied after the finite Weil operator. For every $`f\in\mathcal S(H)`$, the defining formula is

```math
\mathrm{ev}_{\mathsf A}(f)=L\!\left(Z^{\mathrm{fin}}_\Sigma\!\left(\varrho_f(u)f\right)\right).
```

The continuous linear composite inside $`L`$ is taken as its underlying complex-linear map.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L168-L169)

```lean
/-- The finite evaluation on data for Hom(V', V⁻ ⊕ V''): translate by α⁻¹(T*, T'), take the
finite zero term along `ArrowPair.splitting`, and apply a left inverse of `arrowTensor`. -/
def ArrowPair.finEval :=
  arrowTensor.leftInverse ∘ₗ (zeroTermFin D.splitting ∘L finHeisOp _ (stackedTFin Y Y' Y'')).1
```
