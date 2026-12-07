---
type: lemma
title: "Principal-level forms are spanned by simultaneous Hecke eigenspaces"
status: draft
source:
  kind: note
depends_on: [grh_inner_form_rep, grh_max_compact_at_le_level_of, grh_hecke_split_comm, grh_hecke_split_adjoint, grh_exists_eigenvector_of_commute, grh_is_unitary_le_span_hecke_eigenvectors, grh_level_space_anti]
uses_definitions: [grh_eigen_part, grh_hecke_operator, grh_is_split_off_level, grh_data_chosen, grh_data_e, grh_fin_place, grh_form_rep, grh_hecke_split, grh_level_of_2, grh_principal_forms, grh_row_index, grh_space_2, grh_data_2, grh_kf, grh_parameters_2, grh_space_form, grh_star_stable]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.iSup_eigenPart"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "192-197"
  statement_hash: "7c81a735d87e"
  proof_hash: "52c9c1846618"
---

## Statement

Let $`P`$ be parameters, $`D`$ be an admissible datum for $`P`$, $`s : I_{Y_0}\to\mathbb Z^\times`$, and $`V`$ be an adelic Gram point for the standard form over $`E_D`$ with index set $`I_{Y_0}`$ and sign function $`s`$. Suppose that the complex vector space $`U=\mathcal F_D(V)`$ is finite-dimensional. Put $`I=\Sigma_f(E_D)\times\mathbb N`$, where $`\Sigma_f(E_D)`$ is the height-one spectrum of the ring of integers of $`E_D`$, and let $`T_x=(T_{w,j})_V\in\mathrm{End}_{\mathbb C}(U)`$ be the $`V`$-component of the value at $`x=(w,j)`$ of the indexed Hecke algebra map $`\bigl((u,i)\mapsto T_{u,i}\bigr)`$. For each function $`p:I\to\mathbb C`$, define

```math
U_p=\{u\in U:\ \forall x\in I,\ T_xu=p(x)u\}=\mathcal F_D^{\mathrm{eig}}(V,p).
```

Then

```math
\bigvee_{p:I\to\mathbb C}U_p=U.
```

Here the supremum is taken in the lattice of complex linear subspaces of $`U`$: every vector of $`U`$ is a finite sum of vectors belonging to simultaneous eigenspaces. The indexing functions $`p`$ are unrestricted. By definition, $`T_{(w,j)}=0`$ whenever $`w`$ is not split off the level, meaning that either $`\overline w=w`$ or $`w`$ belongs to the closure of $`\mathrm{range}\mathop{w_D^{\mathrm{ch}}}`$ under conjugation.

## Proof

Set $`E=E_D`$ and $`n=I_{Y_0}`$. By [Definitions A.351](../definitions/grh_data_e.md) and [A.311](../definitions/grh_row_index.md), $`E`$ is a CM number field and $`n`$ is finite. Let $`e`$ be the type kernel defining the principal forms and let $`W=\mathcal A(V,e)`$ be the ambient space of bounded automorphic forms. By [Definitions A.432](../definitions/grh_principal_forms.md) and [A.158](../definitions/grh_form_rep.md), the finite adelic unitary group $`G_f(E,n)`$ of [Definition A.132](../definitions/grh_kf.md) acts on $`W`$ by the right-translation representation $`\pi=R_{V,e}`$, and $`U=\mathcal F_D(V)`$ is the subspace fixed by $`K=K^{\mathrm{cong}}(w_D^{\mathrm{ch}},\bot)`$, the subgroup with identity reduction at every chosen place. Write $`\iota:U\hookrightarrow W`$ for the inclusion. By hypothesis, $`U`$ is finite-dimensional.

The Petersson inner product $`B`$ on $`W`$ is positive definite, conjugate-linear in its first argument, and complex-linear in its second, as in Complex vector space of adelic automorphic forms of type $`e`$ [↗](../definitions/grh_space_form.md). By [Lemma A.159](grh_inner_form_rep.md), $`B(\pi(k)y,\pi(k)y')=B(y,y')`$ for every $`k\in G_f(E,n)`$ and $`y,y'\in W`$. Since $`\pi(k)`$ has inverse $`\pi(k^{-1})`$, $`\pi`$ is unitary for $`B`$.

Let $`C=\mathrm{range}(w_D^{\mathrm{ch}})`$ and $`\overline C=\{w\in\Sigma_f(E):\overline w\in C\}`$. The definition Split finite places of $`E_D`$ away from the chosen places and their conjugates [↗](../definitions/grh_is_split_off_level.md) gives the predicate

```math
Q(w)\quad\Longleftrightarrow\quad \overline w\ne w\ \text{ and }\ w\notin C\cup\overline C.
```

Conjugation on finite places is induced by the involution of $`\mathcal O_E`$, as in [Definition A.115](../definitions/grh_star_stable.md), so $`\overline{\overline w}=w`$. Thus $`C\cup\overline C`$ is stable under conjugation, and $`Q(w)`$ implies both splitness and $`Q(\overline w)`$.

For $`w`$ satisfying $`Q(w)`$, let $`K_w`$ be the integral subgroup supported at $`w`$ and $`\overline w`$. Applying [Inclusion of the local integral subgroup away from the level places and their conjugates](grh_max_compact_at_le_level_of.md) to the family $`w_D^{\mathrm{ch}}`$ and the trivial subgroup of the residue-field product gives $`K_w\subseteq K`$. By [Fixed-vector submodules reverse subgroup inclusion](grh_level_space_anti.md), we have $`W^K\subseteq W^{K_w}`$. Hence every vector in $`\iota(U)=W^K`$ is fixed by $`K_w`$. For every $`j\in\mathbb N`$, the definition [Hecke operator at a split place away from the level](../definitions/grh_hecke_operator.md) identifies $`T_{(w,j)}`$ with the restriction to $`U`$ of the ambient split Hecke operator $`A_{w,j}=T_{\mathrm{split}}(\pi,w,j)`$. In particular, $`A_{w,j}`$ preserves $`\iota(U)`$ and $`A_{w,j}\iota=\iota T_{(w,j)}`$. For $`w`$ failing $`Q(w)`$, the same definition gives $`T_{(w,j)}=0`$.

Put $`J=\{(w,j)\in I:Q(w)\}`$. If $`J=\varnothing`$, all $`T_x`$ are zero and $`U_p=U`$ for the zero function $`p:I\to\mathbb C`$, so the conclusion holds. Otherwise, applying [Joint eigenvector spanning for spherical Hecke operators](grh_is_unitary_le_span_hecke_eigenvectors.md) to $`(W,\pi,B,Q,\iota(U))`$ gives $`\iota(U)\subseteq\mathrm{span}_{\mathbb C}S`$ in $`W`$, where

```math
S=\left\{\iota(z): z\in U,\ \exists c:J\to\mathbb C,\
 A_{w,j}\iota(z)=c(w,j)\iota(z)\ \text{for all }(w,j)\in J\right\}.
```

For $`\iota(z)\in S`$, take such a $`c`$ and define $`p:I\to\mathbb C`$ by $`p|_J=c`$ and $`p(x)=0`$ for $`x\in I\setminus J`$. For $`x=(w,j)\in J`$, the restriction identity gives $`\iota(T_xz)=A_{w,j}\iota(z)=\iota(p(x)z)`$, so $`T_xz=p(x)z`$ by injectivity. For $`x\in I\setminus J`$, the equality holds because $`T_x=0`$ and $`p(x)=0`$. Thus $`z\in U_p`$ by [Definition A.554](../definitions/grh_eigen_part.md).

Let $`L=\bigvee_{p:I\to\mathbb C}U_p`$ in the lattice of subspaces of $`U`$. The subspace $`\iota(L)`$ of $`W`$ contains $`S`$, hence contains $`\mathrm{span}_{\mathbb C}S`$ and therefore $`\iota(U)`$. Since $`L\subseteq U`$ and $`\iota`$ is injective, this gives $`L=U`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L192-L197)

```lean
lemma Data.iSup_eigenPart : ⨆ p, D.eigenPart V p = ⊤ := (_root_.map_eq_top_iff (mapIic _)).1
  (top_unique ((IsUnitary.le_span_hecke_eigenvectors (B := innerₛₗ ℂ) ⟨by simp_all,
  V.inner_formRep⟩ (p := D.IsSplitOffLevel) (by grind [IsSplitOffLevel, star_star]) (fun _ h ↦
  levelSpace_anti (maxCompactAt_le_levelOf h.2)) fun w h j ↦ by simpa [heckeOperator, h] using
  ((D.heckeOperator (w, j)).1 V · |>.2)).trans (span_le.2 fun z ⟨h, c, a⟩ ↦ ⟨⟨z, h⟩, mem_iSup_of_mem
  (∑ᶠ h, c ⟨⟨·, h⟩, ·⟩).uncurry (by aesop (add simp [eigenPart, heckeOperator])), rfl⟩)))
```
