---
type: lemma
title: "Rapid decay and principal-level invariance of good forms on $W_j$"
status: draft
source:
  kind: note
depends_on: [grh_is_cusp_kernel_param_w, grh_principal_level_le_chosen_level, grh_card_row_index, grh_exists_norm_mul_height_pow_le, grh_has_gap_param_w, grh_space_mem_level_space_form_rep_iff]
uses_definitions: [grh_pi_g_bar, grh_rapid_of_level, grh_space_w, grh_chosen_level, grh_chosen_place, grh_data_2, grh_data_e, grh_data_e0, grh_data_h, grh_data_h2, grh_form_rep, grh_good_forms, grh_hc_param_has_gap, grh_is_cusp_kernel, grh_param_w, grh_parameters_2, grh_principal_forms, grh_principal_level, grh_rapid_functions, grh_signs_w, grh_space_height, grh_space_is_form, grh_type_kernel]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.goodForms_mem_rapidOfLevel"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "163-165"
  statement_hash: "bff68c5b9b1c"
  proof_hash: "26197e52a7ff"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be an admissible datum over $`P`$, and write $`E=E_D`$. Let $`j\in\mathbb N`$ satisfy $`1\le j\le m_D`$, and set $`W_j=W^{(D)}(j)`$. Write $`G=G_\infty\times G_f`$ for the adelic unitary group in the coordinates of $`W_j`$. Take $`F\in \mathcal F_D^{\mathrm{good}}(W_j)`$ and write $`f:G\to\mathbb C`$ for its underlying function. The good-form space is the image of the action of $`{e^{\mathrm{good}}}_0`$ on the forms of type $`e_j=e^{\mathrm{type}}(l_W,\varepsilon_{\bullet}(j))`$ fixed by the chosen level subgroup. This subgroup consists of the elements of the standard integral subgroup $`K_0\subseteq G_f`$ whose reductions at all the chosen places are the identity.

For every $`a\in\mathcal O_E`$ such that $`\overline{\pi_G}\mid a`$, where $`\overline{\pi_G}`$ is the complex conjugate of the image of $`\pi_G`$ in $`\mathcal O_E`$, the function $`f`$ belongs to $`R^{\mathrm{lev}}(W_j,a)`$. That is, $`f`$ is automorphic for $`W_j`$, and for every $`B\in\mathbb N`$ there is a real constant $`C`$ such that

```math
|f(g)|\,\mathrm{ht}_{W_j}(g)^B\le C\qquad\text{for all }g\in G.
```

Here $`\mathrm{ht}_{W_j}(g)`$ is the reciprocal of the first minimum of the lattice for $`W_j`$ with its adelic frame right-translated by $`g`$, with the minimum capped at $`1`$ before inversion. Moreover, for every $`k\in K(a)`$ and every $`g\in G`$, one has $`f(g(1,k))=f(g)`$. Here $`K(a)`$ is the subgroup of $`K_0`$ for which every entry of $`k-I`$ lies in $`a\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of everywhere integral finite adeles. The case $`a=0`$ is included and gives $`K(0)=\{1\}`$.

## Proof

Put $`I=I_{Y_0}`$ and $`\varepsilon_j=\varepsilon_\bullet(j)`$, and let $`K_{\mathrm{ch}}`$ be the chosen level subgroup. By [Definition A.435](../definitions/grh_good_forms.md), the good-form space is the image of an endomorphism of $`\mathcal F_D(W_j)`$. Thus $`F`$ has an underlying principal form $`y\in\mathcal F_D(W_j)`$, whose underlying function $`f`$ is a bounded automorphic form of type $`e_j`$ on $`W_j`$ by [Definition A.432](../definitions/grh_principal_forms.md).

Set $`h_2=r_D^8`$ and $`h_D=2h_2`$ by the definition [Gap of the admissible data](../definitions/grh_data_h.md). At each infinite place $`v`$ of $`E`$, the doubled parameter $`l_W(v,\cdot)`$ has gap $`h_D`$ for $`\varepsilon_j`$ by the result on [the weight gap for the lift-space signs](grh_has_gap_param_w.md). By [Definition A.577](../definitions/grh_hc_param_has_gap.md) and the equality $`|I|=r_D`$ of [Lemma A.312](grh_card_row_index.md), the parameter $`l_W(v,\cdot)`$ is injective, $`l_W(v,i)+r_D-1`$ is even for every $`i\in I`$, and

```math
|l_W(v,i)-l_W(v,i')|\ge 2h_D
\qquad\text{whenever }\varepsilon_j(i)\ne\varepsilon_j(i').
```

These are the hypotheses of [Lemma A.402](grh_is_cusp_kernel_param_w.md) with sign function $`\varepsilon_j`$. Thus $`e_j`$ is a cusp kernel of order $`h_2`$.

The estimate [Uniform decay in height for forms of fixed cusp-kernel type and level](grh_exists_norm_mul_height_pow_le.md) applies to a Hermitian space $`V`$ with a chosen adelic point over a field $`E`$ with CM type, a finite index set $`n`$, and a sign vector $`s`$. Write $`G_\infty`$ for the corresponding archimedean unitary group and $`G=G_\infty\times G_f(E,n)`$. Fix a natural number $`q`$ and a cusp kernel $`e`$ of order $`q`$ on $`G_\infty`$. For every open subgroup $`U\le G_f(E,n)`$ and every $`B\in\mathbb N`$, there exists $`R\in\mathbb R`$ such that any bounded automorphic form $`\phi`$ of type $`e`$ on $`V`$ satisfying $`|\phi(g)|\le c`$ for all $`g\in G`$ and $`\phi(g(1,u))=\phi(g)`$ for all $`u\in U`$ and $`g\in G`$ obeys

```math
|\phi(g)|\,\mathrm{ht}_V(g)^B\le cR\qquad(g\in G).
```

The order $`q`$ and the exponent $`B`$ are quantified independently.

Take $`V=W_j`$, $`n=I`$, $`s=\varepsilon_j`$, and $`q=h_2`$. The datum supplies the CM type, and [Definition A.430](../definitions/grh_space_w.md) gives $`W_j`$ as the signed diagonal Hermitian space with its chosen adelic point and the required Gram identity. Since $`f`$ is a bounded automorphic form of type $`e_j`$ (see Bounded automorphic form of type $`e`$ [↗](../definitions/grh_space_is_form.md)), choose an open subgroup $`U\le G_f`$ and a constant $`c\in\mathbb R`$ such that $`f(g(1,u))=f(g)`$ for all $`u\in U`$ and $`g\in G`$ and $`|f(g)|\le c`$ for all $`g\in G`$. Use this same $`U`$ and $`c`$ for every $`B`$. For each $`B\in\mathbb N`$, the estimate gives a constant $`R_B`$, so the desired height bound holds with $`C=cR_B`$. Together with automorphy, this gives $`f\in\mathcal A^{\mathrm{rd}}(W_j)`$ by the definition [Subrepresentation of rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md).

By [Definition A.432](../definitions/grh_principal_forms.md), the character defining the principal-form space is trivial on $`K_{\mathrm{ch}}`$. Since $`y`$ belongs to this level space, the result [The level subspace of forms consists of the right-invariant forms](grh_space_mem_level_space_form_rep_iff.md) gives $`f(g(1,k))=f(g)`$ for all $`k\in K_{\mathrm{ch}}`$ and $`g\in G`$. If $`\overline{\pi_G}\mid a`$, then $`K(a)\le K_{\mathrm{ch}}`$ by the result Principal congruence level of any multiple of $`\overline{\pi_G}`$ lies in the chosen level [↗](grh_principal_level_le_chosen_level.md), including when $`a=0`$. Thus right translation by every element of $`K(a)`$ fixes $`f`$. By [Definition A.247](../definitions/grh_rapid_of_level.md), the intersection of the $`K(a)`$-fixed subspace with the rapid-function subspace is $`R^{\mathrm{lev}}(W_j,a)`$. Hence $`f\in R^{\mathrm{lev}}(W_j,a)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Separation.lean#L163-L165)

```lean
lemma goodForms_mem_rapidOfLevel {a} (d : D.piGBar ∣ a := by simp) :
  F.1.1.1 ∈ rapidOfLevel (D.spaceW j) a := ⟨F.1.1.2.mem_rapidFunctions D.isCuspKernel_paramW,
  (funext <| Space.mem_levelSpace_formRep_iff.1 F.1.2 _ <| D.principalLevel_le_chosenLevel d ·.2)⟩
```
