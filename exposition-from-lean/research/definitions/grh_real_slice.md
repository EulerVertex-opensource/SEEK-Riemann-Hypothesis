---
type: definition
title: "Archimedean slice operator for a dual pair"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_is_base_adapted, grh_a, grh_pair_fock, grh_mat_to_vec, grh_mixed_model, grh_space_hom, grh_adapted_hom_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realSlice"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "16-19"
  statement_hash: "4192bb10d362"
  proof_hash: "899adb831432"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](grh_cm_type_2.md), given by a chosen complex embedding inducing each infinite place, and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for the set of infinite places, so that the [adele ring](grh_a.md) is $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Let $`n,a,b,m`$ be finite index sets and let $`s:n\to\{\pm1\}`$, $`t:a\to\{\pm1\}`$, and $`r:m\to\{\pm1\}`$. Let $`X`$ and $`W_1`$ be the [framed Hermitian spaces](grh_space_2.md) with index sets and signs $`(m,r)`$ and $`(n,s)`$, respectively. Take a [splitting](grh_splitting.md) $`D`$ of $`X`$ over $`W_1`$ with isotropic frames indexed by $`b`$, and a framed Hermitian space $`V`$ with index set and signs $`(a,t)`$. Assume $`D`$ is [base-adapted](grh_is_base_adapted.md), meaning that the columns of its combined adelic frame $`(l_{\mathrm{ad}},k_{\mathrm{ad}},i_{\mathrm{ad}})`$ are orthonormal at every infinite place and all its finite adelic entries are integral. For each framed space, its adelic frame puts the Gram matrix into the diagonal form given by its signs at every infinite place and the identity at the finite places.

Using the [framed Hermitian Hom construction](grh_space_hom.md), form the framed Hermitian spaces $`\mathrm{Hom}(X,V)`$ and $`\mathrm{Hom}(W_1,V)`$ with index sets $`a\times m`$ and $`a\times n`$, signs $`t\otimes r`$ and $`t\otimes s`$, and Gram matrices $`J_{\mathrm{Hom}(X,V)}=J_V\otimes(J_X^{-1})^{\mathsf T}`$ and $`J_{\mathrm{Hom}(W_1,V)}=J_V\otimes(J_{W_1}^{-1})^{\mathsf T}`$, respectively, where $`J_X,J_{W_1},J_V`$ denote the rational Gram matrices of $`X,W_1,V`$ and $`^{\mathsf T}`$ denotes ordinary transpose. For each framed space $`U\in\{X,W_1,V\}`$ with adelic frame $`F_U`$ and sign vector $`\sigma_U`$, its adelic Gram relation $`F_U^*\iota(J_U)F_U=J_{\sigma_U,\mathbb A}`$ (where $`\iota\colon E\to\mathbb A_E`$ is the diagonal embedding and $`J_{\sigma_U,\mathbb A}`$ is the diagonal standard adelic sign form, with entries $`\pm1`$ at infinite places and $`1`$ at finite places) implies that $`\iota(J_U)=(F_U^{-1})^*J_{\sigma_U,\mathbb A}F_U^{-1}`$ is invertible and Hermitian over $`\mathbb A_E`$. Since $`\iota`$ is an injective $`*`$-homomorphism, $`\iota(\det J_U)=\det\iota(J_U)\in\mathbb A_E^\times`$ forces $`\det J_U\ne 0`$, so $`J_U`$ is invertible over $`E`$ and satisfies $`J_U^*=J_U`$ (hence $`(J_U^{-1})^*=J_U^{-1}`$), where $`^*`$ denotes conjugate transpose for the CM involution. Writing $`D=(k,l,i)`$ with $`k,l\in\mathrm{Mat}_{m\times b}(E)`$ and $`i\in\mathrm{Mat}_{m\times n}(E)`$, define the rational dual-coordinate projections

```math
q_k=l^*J_X,\qquad q_l=k^*J_X,\qquad q_i=J_{W_1}^{-1}i^*J_X.
```

Using $`J_X^*=J_X`$ and the splitting identities for $`D`$ (which also give $`k^*J_Xl=(l^*J_Xk)^*=I_b`$, $`k^*J_Xi=(i^*J_Xk)^*=0`$, and $`l^*J_Xi=(i^*J_Xl)^*=0`$), one sees that $`q_k,q_l,q_i`$ are the row blocks of $`[k\mid l\mid i]^{-1}`$ (since $`q_kk=I_b`$, $`q_ll=I_b`$, $`q_ii=I_n`$, all off-diagonal products vanish, and $`|m|=|n|+2|b|`$). Let $`D_V=\mathrm{Hom}(D,V)`$ be the induced [splitting](grh_splitting.md) of $`\mathrm{Hom}(X,V)`$ over $`\mathrm{Hom}(W_1,V)`$ indexed by $`a\times b`$, with rational blocks

```math
k_{D_V}=J_V^{-1}\otimes q_l^{\mathsf T}=J_V^{-1}\otimes(k^*J_X)^{\mathsf T},\qquad
l_{D_V}=I_a\otimes q_k^{\mathsf T}=I_a\otimes(l^*J_X)^{\mathsf T},\qquad
i_{D_V}=I_a\otimes q_i^{\mathsf T}=I_a\otimes(J_{W_1}^{-1}i^*J_X)^{\mathsf T}.
```

Since $`(M^{\mathsf T})^*=(M^*)^{\mathsf T}`$ for any matrix $`M`$ over $`E`$, we have $`(q_\alpha^{\mathsf T})^*(J_X^{-1})^{\mathsf T}q_\beta^{\mathsf T}=(q_\beta J_X^{-1}q_\alpha^*)^{\mathsf T}`$ for $`\alpha,\beta\in\{k,l,i\}`$, with $`J_X^{-1}q_k^*=l`$, $`J_X^{-1}q_l^*=k`$, and $`J_X^{-1}q_i^*=iJ_{W_1}^{-1}`$. Tensoring with the left factors (using $`J_V^*=J_V`$ and $`(J_V^{-1})^*=J_V^{-1}`$) gives the six Gram identities of a splitting: $`k_{D_V}^*J_{\mathrm{Hom}(X,V)}k_{D_V}=J_V^{-1}\otimes(k^*J_Xk)^{\mathsf T}=0`$, $`l_{D_V}^*J_{\mathrm{Hom}(X,V)}l_{D_V}=J_V\otimes(l^*J_Xl)^{\mathsf T}=0`$, $`l_{D_V}^*J_{\mathrm{Hom}(X,V)}k_{D_V}=(I_aJ_VJ_V^{-1})\otimes(k^*J_Xl)^{\mathsf T}=I_a\otimes I_b=I_{a\times b}`$, $`i_{D_V}^*J_{\mathrm{Hom}(X,V)}i_{D_V}=J_V\otimes(J_{W_1}^{-1}i^*J_XiJ_{W_1}^{-1})^{\mathsf T}=J_V\otimes(J_{W_1}^{-1})^{\mathsf T}=J_{\mathrm{Hom}(W_1,V)}`$, $`i_{D_V}^*J_{\mathrm{Hom}(X,V)}k_{D_V}=I_a\otimes(k^*J_XiJ_{W_1}^{-1})^{\mathsf T}=0`$, and $`i_{D_V}^*J_{\mathrm{Hom}(X,V)}l_{D_V}=J_V\otimes(l^*J_XiJ_{W_1}^{-1})^{\mathsf T}=0`$, together with the cardinality identity $`|a\times m|=|a|(|n|+2|b|)=|a\times n|+2|a\times b|`$.

Since $`X`$, $`W_1`$, and $`V`$ are framed Hermitian spaces over $`E`$ and $`D`$ is base-adapted, the result on [adaptedness of the splitting induced on the source of a Hom space](../assets/grh_is_adapted_hom_source.md) supplies a witness $`h`$ that $`D_V`$ is adapted at the identity to the [adapted Hom basis](grh_adapted_hom_basis.md) $`B=(F_V^{-1})^*\otimes I_b`$, where $`^*`$ denotes conjugate transpose for the adelic involution and $`I_b`$ is the identity on the coordinates indexed by $`b`$. From this adaptedness witness $`h`$ for $`(D_V,1,B)`$, [the archimedean mixed Schrödinger–Fock model construction](../assets/grh_gap_mixed_model.md) fixes one [mixed Schrödinger–Fock model](grh_mixed_model.md) $`\mathcal M^{\mathrm{mix}}_h`$ between $`\mathcal F_{r,t}`$ and $`\mathcal F_{s,t}`$ (the same fixed model is used for every matrix $`x`$ below). By definition of a [mixed Schrödinger–Fock model](grh_mixed_model.md), its slice family $`S_h`$ assigns to each $`q\in\mathbb C^{V_E^\infty\times(a\times b)}`$ a continuous complex-linear map from $`\mathcal F_{r,t}`$ to $`\mathcal F_{s,t}`$. These are the [Fock spaces of the pair](grh_pair_fock.md) with signs $`(w,(u,v))\mapsto t(u)r(v)`$ on $`V_E^\infty\times(a\times m)`$ and $`(w,(u,v'))\mapsto t(u)s(v')`$ on $`V_E^\infty\times(a\times n)`$, respectively, with the signs repeated at every infinite place.

For any matrix $`x\in\mathrm{Mat}_{a\times b}(\mathbb A_E)`$, reading $`x`$ as a function $`\mathrm{vec}(x)\colon a\times b\to\mathbb A_E`$ via the [matrix-to-vector map](grh_mat_to_vec.md) and writing $`x_{ij}=\mathrm{vec}(x)(i,j)=(x_{ij,\infty},x_{ij,f})`$, define $`q_x(w,(i,j))=x_{ij,\infty}(w)`$ for $`w\in V_E^\infty`$, $`i\in a`$, and $`j\in b`$. We write $`S_{D,V}(x)`$ for the archimedean slice operator, the continuous complex-linear map defined by

```math
S_{D,V}(x)\colon\mathcal F_{r,t}\longrightarrow\mathcal F_{s,t},\qquad f\longmapsto S_h(q_x)(f).
```

The slice parameter uses the complex entry at each infinite place directly.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ThetaIntegralLaws.lean#L16-L19)

```lean
/-- The slice of a real datum for (X,V) at the real part of the adelic matrix x: its value in the
mixed model of D, a real datum for (W₁,V). -/
noncomputable def realSlice {E} [Field E] [CMType E] [WeilData E] {n a b m} [Fintype n]
  [Fintype a] [Fintype b] [Fintype m] {s t r} {X : Space E m r} {W₁ : Space E n s}
  (D : X.Splitting W₁ b) (V : Space E a t) [IsBaseAdapted D] (x : Matrix a b (𝔸 E)) : PairFock E r t
  →L[ℂ] PairFock E s t := (isAdapted_homSource D V).mixedModel.slice fun p ↦ (matToVec x p.2).1 p.1
```
