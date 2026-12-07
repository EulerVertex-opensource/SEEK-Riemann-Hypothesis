---
type: lemma
title: "The source term equals the mixed term in adapted Hom coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_adapted_hom_basis, grh_mat_to_vec, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sourceTerm_eq_adapted_mixedTerm"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "172-174"
  statement_hash: "a74db67c1b8d"
  proof_hash: "6972d54fc1d8"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n',r,p`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$, and $`t:r\to\mathbb Z^\times`$. Take $`W\in\mathrm{Space}(E,n,s)`$ and $`W'\in\mathrm{Space}(E,n',s')`$. Let $`A`$ be a splitting of $`W'`$ over $`W`$ indexed by $`p`$, and let $`T\in\mathrm{Space}(E,r,t)`$. Assume $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for the chosen CM type.

Write $`\mathbb A_E`$ for the adele ring, $`F=x_T`$ for the adelic frame of $`T`$, and $`B_T=(F^{-1})^H\otimes I_p`$ for the [adapted Hom basis matrix](../definitions/grh_adapted_hom_basis.md) on $`r\times p`$. Here $`H`$ denotes conjugate transpose and $`\otimes`$ denotes the Kronecker product. For every $`x\in\mathrm{Mat}_{r\times p}(\mathbb A_E)`$, write $`\mathrm{vec}(x)(i,j)=x_{ij}`$, as in [the vectorization of a matrix](../definitions/grh_mat_to_vec.md). Then, for every $`f\in\mathcal S(\mathrm{Hom}(W',T))`$,
```math
f[x]_{A,T}
=Z_{\mathrm{Hom}(A,T)}\!\left((B_T^{-1})^H\mathrm{vec}(x)\right)f,
```
an identity of continuous complex-linear maps from $`\mathcal S(\mathrm{Hom}(W',T))`$ to $`\mathcal S(\mathrm{Hom}(W,T))`$. Here $`\mathrm{Hom}`$ denotes the [Hermitian Hom space with its adelic frame](../definitions/grh_space_hom.md), $`\mathrm{Hom}(A,T)`$ the splitting of $`\mathrm{Hom}(W',T)`$ induced by $`A`$, $`\mathcal S`$ the corresponding [Banach Weil model](../definitions/grh_u1d4ae.md), $`f\mapsto f[x]_{A,T}`$ the [mixed-model term along the source splitting](../definitions/grh_theta_term.md), and $`Z_D(\cdot)`$ the mixed-model term along a splitting $`D`$ of $`V`$. For an adelic column $`y`$ indexed by the hyperbolic index set of $`D`$, set $`Z_D(y)=Z_D\circ\varrho_V(\tilde\ell_D y)`$, where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md), $`\varrho_V`$ is the [Heisenberg representation](../definitions/grh_heis_rep.md) on $`\mathcal S(V)`$, and $`\tilde\ell_D`$ is the second isotropic frame of $`D`$ in [standard adelic coordinates](../definitions/grh_frame_at.md).

## Proof

Both sides apply the zero term $`Z_D`$, with $`D=\mathrm{Hom}(A,T)`$, after a Heisenberg operator: the left at $`\mathrm{vec}(xK)`$, where $`K=\tilde k^{\vee}_A`$ is the $`k`$-coordinate of $`A`$, and the right at $`\tilde\ell_D(B_T^{-1})^H\mathrm{vec}(x)`$, where $`\tilde\ell_D=F^{-1}\otimes K^{\mathsf T}`$ is the isotropic frame of $`D`$ in standard coordinates. Since $`(B_T^{-1})^H=F\otimes I_p`$ and $`(P\otimes Q^{\mathsf T})\mathrm{vec}(X)=\mathrm{vec}(PXQ)`$, the second vector is $`\mathrm{vec}(F^{-1}FxK)=\mathrm{vec}(xK)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L172-L174)

```lean
lemma sourceTerm_eq_adapted_mixedTerm [WeilData E] x : A.sourceTerm T x =
  (A.homSource T).mixedTerm ((adaptedHomBasis p T)⁻¹.1ᴴ *ᵥ matToVec x) := by
  simp [mixedTerm, sourceTerm, kronecker_mulVec_eq_matToVec]
```
