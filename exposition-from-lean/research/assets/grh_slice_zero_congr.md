---
type: lemma
title: "Equality of archimedean slices at zero under reindexing of the isotropic frame"
status: draft
source:
  kind: note
depends_on: [grh_is_adapted_hom_source, grh_eq_of_integrated_zero_term_eq, grh_gap_zero_term_congr, grh_is_unit_j, grh_conj_transpose_j, grh_gap_mixed_model]
uses_definitions: [grh_splitting, grh_is_base_adapted, grh_real_slice, grh_weil_data, grh_space_2, grh_pair_fock, grh_proj_real, grh_space_hom, grh_splitting_zero_term, grh_adapted_hom_basis, grh_mixed_model, grh_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "slice_zero_congr"
  module: "New.Exchange.EqualRankValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/EqualRankValue.lean"
  lines: "31-33"
  statement_hash: "3c31cda5cc08"
  proof_hash: "99680fb0a9d8"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r,p,b`$ be finite index sets, and let $`s\colon n\to\mathbf Z^\times`$, $`s'\colon n'\to\mathbf Z^\times`$, and $`u\colon b\to\mathbf Z^\times`$ be sign functions. Let $`W`$, $`W'`$, and $`U`$ be Hermitian spaces with the respective index and sign data $`(n,s)`$, $`(n',s')`$, and $`(b,u)`$, each with its specified adelic frame as in the definition of a [Hermitian space](../definitions/grh_space_2.md).

Fix a base-adapted splitting $`A`$ of $`W'`$ over $`W`$ with isotropic frame indexed by $`p`$. For any splitting $`B`$ of $`W'`$ over $`W`$ with isotropic frame indexed by $`r`$, and any function $`e\colon r\to p`$, assume that $`i_B=i_A`$ and that $`(k_B)_{aj}=(k_A)_{a,e(j)}`$ for all $`a\in n'`$ and $`j\in r`$. If $`B`$ is base-adapted, then

```math
S_{A,U}(0)=S_{B,U}(0)
```

as continuous complex-linear maps from $`\mathcal F_{s',u}`$ to $`\mathcal F_{s,u}`$, where $`S_{D,U}`$ is the [archimedean slice](../definitions/grh_real_slice.md) and $`\mathcal F_{a,u}`$ is the [Fock space of the pair](../definitions/grh_pair_fock.md). Here base-adapted means that the combined adelic frame $`(l,k,i)`$ has orthonormal columns at every infinite place and integral entries at every finite place. The two zeros are the zero adelic matrices with row set $`b`$ and column sets $`p`$ and $`r`$, respectively. The source and target Fock spaces use the signs of $`\mathrm{Hom}(W',U)`$ and $`\mathrm{Hom}(W,U)`$, respectively, repeated at each infinite place.

## Proof

Write $`J=J_{W'}`$. For each $`j\in r`$ and $`m\in p`$, the hypothesis $`(k_B)_{aj}=(k_A)_{a,e(j)}`$ for all $`a\in n'`$ gives

```math
(k_B^*Jk_A)_{jm}=\sum_{a,c\in n'}\overline{(k_B)_{aj}}\,J_{ac}\,(k_A)_{cm}=\sum_{a,c\in n'}\overline{(k_A)_{a,e(j)}}\,J_{ac}\,(k_A)_{cm}=(k_A^*Jk_A)_{e(j),m}=0,
```

where $`*`$ denotes conjugate transpose and the last equality is the isotropy identity $`k_A^*Jk_A=0`$ of the [splitting](../definitions/grh_splitting.md) $`A`$. Thus $`k_B^*Jk_A=0`$. Set $`X=\mathrm{Hom}(W',U)`$ and $`Y=\mathrm{Hom}(W,U)`$. For $`D\in\{A,B\}`$, let $`p_D`$ be its hyperbolic index set ($`p_A=p`$ and $`p_B=r`$), and let $`Z_D\colon\mathcal S(X)\to\mathcal S(Y)`$ be the adelic [zero-term operator](../definitions/grh_splitting_zero_term.md) of the induced splitting $`\mathrm{Hom}(D,U)`$ of $`X`$ over $`Y`$, indexed by $`b\times p_D`$. By [invertibility of the Gram matrix](grh_is_unit_j.md) and [Hermitianness of the Gram matrix](grh_conj_transpose_j.md), the Gram matrices $`J`$, $`J_W`$, and $`J_U`$ are invertible and Hermitian; in particular $`(J_U^{-1})^*=(J_U^*)^{-1}=J_U^{-1}`$. The induced splitting $`\mathrm{Hom}(D,U)`$ has rational isotropic frame $`K_D=J_U^{-1}\otimes(k_D^*J)^{\mathsf T}`$ and inclusion $`H_D=I_b\otimes(J_W^{-1}i_D^*J)^{\mathsf T}`$, where $`\mathsf T`$ denotes ordinary transpose. Thus $`H_B=H_A`$ since $`i_B=i_A`$. The [Hermitian Hom space](../definitions/grh_space_hom.md) $`X`$ has Gram matrix $`J_X=J_U\otimes(J^{-1})^{\mathsf T}`$. Using $`(P\otimes Q)^*=P^*\otimes Q^*`$ and $`(M^{\mathsf T})^*=(M^*)^{\mathsf T}`$, we have $`K_A^*=J_U^{-1}\otimes(J^*k_A)^{\mathsf T}=J_U^{-1}\otimes(Jk_A)^{\mathsf T}`$. Multiplying the Kronecker factors and using $`(M_1M_2M_3)^{\mathsf T}=M_3^{\mathsf T}M_2^{\mathsf T}M_1^{\mathsf T}`$ gives

```math
K_A^*J_XK_B=\bigl(J_U^{-1}J_UJ_U^{-1}\bigr)\otimes\bigl((k_B^*J)J^{-1}(Jk_A)\bigr)^{\mathsf T}=J_U^{-1}\otimes(k_B^*Jk_A)^{\mathsf T}=0.
```

The induced splittings $`\mathrm{Hom}(A,U)`$ and $`\mathrm{Hom}(B,U)`$ therefore have orthogonal isotropic frames and the same inclusion, so [zero-term congruence](grh_gap_zero_term_congr.md) gives $`Z_A=Z_B`$.

For each $`D\in\{A,B\}`$, since $`D`$ is [base-adapted](../definitions/grh_is_base_adapted.md), [the adaptedness of the induced splitting on Hom](grh_is_adapted_hom_source.md) supplies an adaptedness witness $`h_D`$ showing that $`\mathrm{Hom}(D,U)`$ is adapted at the identity of the adelic unitary group of $`X`$ to the [adapted Hom basis](../definitions/grh_adapted_hom_basis.md) $`t_D=(x_U^{-1})^*\otimes I_{p_D}\in\mathrm{GL}_{b\times p_D}(\mathbb A_E)`$, where $`x_U`$ is the adelic frame of $`U`$. Write $`S_D=S_{D,U}(0)`$. By definition of the [archimedean slice](../definitions/grh_real_slice.md), $`S_{D,U}`$ evaluates the slice family $`S_{h_D}`$ of the fixed [mixed Schrödinger–Fock model](../definitions/grh_mixed_model.md) $`\mathcal M^{\mathrm{mix}}_{h_D}`$ between $`\mathcal F_{s',u}`$ and $`\mathcal F_{s,u}`$ attached to $`h_D`$ by [the mixed Schrödinger–Fock model of an adapted splitting](grh_gap_mixed_model.md) (the archimedean Fock spaces of $`X`$ and $`Y`$ are $`\mathcal F_{s',u}`$ and $`\mathcal F_{s,u}`$, since their sign vectors are $`u\otimes s'`$ and $`u\otimes s`$, repeated at every infinite place). For the zero adelic matrix $`0\in\mathrm{Mat}_{b\times p_D}(\mathbb A_E)`$, every archimedean entry vanishes, so the corresponding slice parameter $`q_0\in\mathbb C^{V_E^\infty\times(b\times p_D)}`$ is identically $`0`$. Hence $`S_D=S_{h_D}(0)`$ is the zero slice of the fixed model $`\mathcal M^{\mathrm{mix}}_{h_D}`$.

Let $`I_X`$ and $`I_Y`$ denote the [integrated archimedean Heisenberg actions](../definitions/grh_integrated.md) on $`\mathcal S(X)`$ and $`\mathcal S(Y)`$, and let $`P_X=P^\infty_X`$ be the [real vacuum projection](../definitions/grh_proj_real.md) on $`\mathcal S(X)`$. By the zero-slice specification in [the mixed Schrödinger–Fock model of an adapted splitting](grh_gap_mixed_model.md), applied to $`\mathrm{Hom}(D,U)`$ at the identity with basis $`t_D`$ and adaptedness witness $`h_D`$, the zero slice $`S_D`$ of $`\mathcal M^{\mathrm{mix}}_{h_D}`$ satisfies

```math
Z_D\bigl(I_X(v)f\bigr)=I_Y(S_Dv)\bigl(Z_D(P_X f)\bigr)
```

for every $`v\in\mathcal F_{s',u}`$ and every $`f\in\mathcal S(X)`$.

Fix $`v\in\mathcal F_{s',u}`$. Using $`Z_A=Z_B`$ together with the zero-slice identities for $`A`$ and $`B`$ gives, for every $`f\in\mathcal S(X)`$,

```math
I_Y(S_Av)\bigl(Z_A(P_Xf)\bigr)=Z_A\bigl(I_X(v)f\bigr)=Z_B\bigl(I_X(v)f\bigr)=I_Y(S_Bv)\bigl(Z_B(P_Xf)\bigr)=I_Y(S_Bv)\bigl(Z_A(P_Xf)\bigr).
```

[The separation property of integrated zero terms](grh_eq_of_integrated_zero_term_eq.md), applied to the splitting $`\mathrm{Hom}(A,U)`$ and the adapted basis $`t_A`$ at the identity (using $`h_A`$), yields $`S_Av=S_Bv`$. Since $`v\in\mathcal F_{s',u}`$ was arbitrary, the two continuous complex-linear maps $`S_{A,U}(0)`$ and $`S_{B,U}(0)`$ are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/EqualRankValue.lean#L31-L33)

```lean
lemma slice_zero_congr {B : W'.Splitting W r} {e} (k : B.k = A.k.submatrix id e ∧ B.i =
  A.i) [IsBaseAdapted B] : realSlice A U 0 = realSlice B U 0 := by simp [realSlice, ← Pi.zero_def,
  IsAdapted.mixedModel, A.zeroTerm_homSource_congr U (k.1 ▸ congr(submatrix $A.gram_kk e _)) k.2]
```
