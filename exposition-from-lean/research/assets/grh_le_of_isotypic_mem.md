---
type: lemma
title: "Containment of a Hecke-stable subspace from its isotypic vectors"
status: draft
source:
  kind: note
depends_on: [grh_le_span_is_spherical_off, grh_alg_form_rep_eq_self_of_mem, grh_inf_trivial_on_le_level_of, grh_exists_isotypic_of_is_spherical_off, grh_is_open_level_of, grh_exists_is_compact_finite_part, grh_gap_finite_form_translation_level_space, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_form_v, grh_hecke_poly_on_forms, grh_isotypic_2, grh_to_smooth_form, grh_aux_pair_det_exp, grh_place_at, grh_level_of_2, grh_is_spherical_off, grh_weyl_index, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "le_of_isotypic_mem"
  module: "New.Selmer.HeckeStableSubspaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeStableSubspaces.lean"
  lines: "119-126"
  statement_hash: "dfdd51edc784"
  proof_hash: "d7f9b00cc305"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be an admissible datum for $`P`$, and let $`E`$ be its CM field with its prescribed CM type. Let $`r`$ and $`n`$ be finite index sets, let $`O`$ be an auxiliary pair over $`E`$ with these index sets, and put $`d_n=|n|`$. Write $`A=\mathcal A_{\kappa_O,e_O}`$ for the space of smooth algebraic forms on the standard definite Hermitian space $`I_n`$ of weight $`(\kappa_O,e_O)`$, where $`e_O`$ is the [determinant exponent](../definitions/grh_aux_pair_det_exp.md). Write $`\mathcal F_V`$ for the space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md), the forms in $`A`$ on which the auxiliary level of $`O`$ acts through its auxiliary character, and let $`\iota:\mathcal F_V\hookrightarrow A`$ be the [inclusion of level forms into smooth forms](../definitions/grh_to_smooth_form.md). Let $`S`$ be the set of chosen and twist places of $`O`$. Write $`\bar w`$ for the conjugate of a finite place $`w`$ and $`\bar S=\{\bar w:w\in S\}`$.

At a split finite place $`w`$, let $`T_{w,j}`$, for $`j\in\mathbb N`$, be the split Hecke operators on $`A`$. A form is spherical at $`w`$ if it is fixed under right translation by the elements of the standard integral subgroup $`K_0`$ whose components away from $`w`$ and $`\bar w`$ are the identity. An [isotypic subspace](../definitions/grh_isotypic_2.md) $`L\subseteq A`$ is a complex subspace for which there exists a family of complex scalars $`(t_{w,j})`$, indexed by all finite places $`w`$ and all $`j\in\mathbb N`$, with the following property. For every $`f\in A`$, membership $`f\in L`$ is equivalent to $`f`$ being spherical at all but finitely many split places $`w`$ and satisfying $`T_{w,j}f=t_{w,j}f`$ for every $`j`$ at each of those places. The finite exceptional set may depend on $`f`$.

Let $`Z,N\subseteq \mathcal F_V`$ be complex linear subspaces. Suppose that for every finite place $`w`$ with $`\bar w\ne w`$ and $`w\notin S\cup\bar S`$, and every $`X\in\mathbb C`$, the restriction to $`\mathcal F_V`$ of the operator
```math
\mathcal H_{w}(X)=\sum_{j=0}^{d_n}(-X)^j q_w^{\binom{j}{2}}T_{w,j}
```
preserves $`Z`$, where $`q_w`$ is the size of the residue field at $`w`$. Suppose also that for every isotypic subspace $`L\subseteq A`$ and every $`v\in Z`$, if $`\iota(v)\in L`$ and $`\iota(v)\ne 0`$, then $`v\in N`$. Then $`Z\subseteq N`$.

## Proof

Set $`M=\iota(Z)\subseteq A`$. Let $`K=K(\mathbf w,H)`$ be the auxiliary level of $`O`$, where $`\mathbf w`$ lists its chosen and twist places and $`H`$ is its subgroup of the product of the reduction groups. Since $`\mathbf w`$ is finite, $`K`$ is [open](grh_is_open_level_of.md). Part 7 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) makes $`K`$ a level subgroup for this finite family of reductions and its subgroup $`H`$. Write $`\Gamma_f`$ for the finite adelic image of the rational unitary group of $`I_n`$. All signs of $`I_n`$ are $`+1`$, so part 6 gives finitely many representatives $`g_i`$ for $`\Gamma_f\backslash G_f/K`$. Indeed, [cocompactness of the finite adelic image](grh_exists_is_compact_finite_part.md) gives a compact set meeting every left orbit, and finitely many open cosets $`g_iK`$ cover that set. Evaluation at the $`g_i`$ is therefore injective on $`\mathcal F_V`$: left rational equivariance and right transformation by the auxiliary character determine a form throughout $`\Gamma_f g_iK`$ from its value at $`g_i`$. Each value lies in the space of complex functions on the [families of standard fillings](../definitions/grh_weyl_index.md), a finite index set because there are finitely many infinite places and finitely many chosen fillings at each. Thus evaluation embeds $`\mathcal F_V`$ linearly into a finite product of finite-dimensional spaces, as in the [finite-dimensionality result for forms of fixed level and character](grh_gap_finite_form_translation_level_space.md). Its subspace $`Z`$ and the linear image $`M=\iota(Z)`$ are consequently finite dimensional. Let $`K_S=K_0\cap G_f^S`$, where $`G_f^S`$ is the subgroup of $`G_f`$ trivial at the places of $`S`$; thus $`K_S`$ is the subgroup of integral finite adelic unitary elements with identity component at every place in $`S`$. Since $`S`$ is the image of the finite index set of the [combined family of level places](../definitions/grh_place_at.md) $`\mathbf w=(w_i)_{i\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}}`$, [the containment of integral elements trivial at the specified places in the congruence level](grh_inf_trivial_on_le_level_of.md) gives $`K_S\subseteq K(\mathbf w,\{1\})`$, the [congruence level subgroup](../definitions/grh_level_of_2.md). Here $`\{1\}`$ is the trivial subgroup of the product of the residue-field general linear groups. By [the principal congruence invariance of algebraic level forms](grh_alg_form_rep_eq_self_of_mem.md), every form in $`\mathcal F_V`$ is fixed by this congruence subgroup. On the underlying smooth forms, the representations $`R_{\kappa_O,e_O}`$ and $`R_{I_n,(\kappa_O,e_O)}`$ both act by right translation. Thus every form in $`M`$ is fixed by $`K_S`$ for the representation used in [the spanning by Hecke eigenforms at split places off a finite set](grh_le_span_is_spherical_off.md).

Fix a split finite place $`w`$ with $`w,\bar w\notin S`$ and a form $`f\in M`$. Choose $`v\in Z`$ with $`\iota(v)=f`$. Since conjugation is an involution, $`w\notin S\cup\bar S`$. By definition, the [Hecke polynomial operator on auxiliary-pair forms](../definitions/grh_hecke_poly_on_forms.md) $`H_{O,w}(X)`$ is the restriction of the ambient operator $`\mathcal H_w(X)`$ to $`\mathcal F_V`$. The stability hypothesis therefore gives $`\mathcal H_w(X)f\in M`$ for every $`X\in\mathbb C`$. Consider the complex subspace of endomorphisms
```math
\mathcal L_f=\{B\in\mathrm{End}_{\mathbb C}(A):B(f)\in M\}.
```
It is the inverse image of $`M`$ under the linear evaluation map $`B\mapsto B(f)`$. In the quotient $`\mathrm{End}_{\mathbb C}(A)/\mathcal L_f`$, every value of $`\mathcal H_w(X)`$ is zero. Evaluate at $`d_n+1`$ distinct complex numbers $`x_0,\ldots,x_{d_n}`$. The Vandermonde matrix $`(x_i^j)_{0\le i,j\le d_n}`$ is invertible, so each coefficient $`(-1)^j q_w^{\binom{j}{2}}T_{w,j}`$ has zero image in the quotient. Since $`q_w>0`$, the scalar is nonzero and $`T_{w,j}\in\mathcal L_f`$ for $`0\le j\le d_n`$. For $`j>d_n`$, a matrix in the valuation locus defining the [split Hecke operator](../definitions/grh_hecke_split.md) would have a reduction whose kernel has dimension $`j`$ in a $`d_n`$-dimensional residue vector space. The locus is therefore empty, its indicator is zero, and $`T_{w,j}=0\in\mathcal L_f`$. Hence $`T_{w,j}f\in M`$ for every such $`w`$, every $`j`$, and every $`f\in M`$.

Apply the [spanning by Hecke eigenforms at split places off a finite set](./grh_le_span_is_spherical_off.md) to $`M`$ and the finite set $`S`$. The fixed-vector condition, finite dimensionality, and split Hecke stability established above give
```math
M\subseteq\mathrm{span}_{\mathbb C}\{f\in M:\exists Q:\Sigma_f(E)\to\mathbb C[Y]\text{ such that }f\text{ is spherical outside }S\text{ with Hecke polynomials }Q\}.
```
Here $`\Sigma_f(E)`$ is the set of finite places of $`E`$, and the condition that $`f`$ [is spherical outside](../definitions/grh_is_spherical_off.md) $`S`$ with Hecke polynomials $`Q`$ is applied to the underlying function of $`f`$. It means that $`f`$ is nonzero, is fixed by $`K_S`$, and has Hecke polynomial $`Q(w)`$ at every split $`w`$ with $`w,\bar w\notin S`$.

For each generator $`f`$ of this span, [a spherical Hecke eigenform away from a finite set lies in an isotypic subspace](grh_exists_isotypic_of_is_spherical_off.md), which gives an isotypic subspace $`L\subseteq A`$ with $`f\in L`$ and $`f\ne 0`$. Since $`f\in M`$, choose $`v\in Z`$ with $`\iota(v)=f`$. The isotypic-vector hypothesis gives $`v\in N`$, so $`f\in\iota(N)`$. Because $`\iota(N)`$ is a subspace, it contains the whole span and therefore contains $`M=\iota(Z)`$. Injectivity of $`\iota`$ now gives $`Z\subseteq N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeStableSubspaces.lean#L119-L126)

```lean
/-- A space Z of forms stable under all Hecke polynomials off the level lies in N if its nonzero
isotypic vectors do. -/
lemma le_of_isotypic_mem {N : Submodule ℂ O.FormV} (hT : ∀ w hw hS X,
  Z ∈ (O.heckePolyOnForms (w := w) hw hS X).invtSubmodule) (h : ∀ᵉ (x : Isotypic ..) (v ∈ Z),
  v.toSmoothForm ∈ x.1 ∧ v.toSmoothForm ≠ 0 → v ∈ N) : Z ≤ N := (gciMapComap (f := toSmoothForm)
  Subtype.val_injective).l_le_l_iff.1 (.trans (le_span_isSphericalOff _ (S := .image O.placeAt ⊤)
  (by simp [LE.le]; intros; use algFormRep_eq_self_of_mem _ (inf_trivialOn_le_levelOf (by aesop)))
  fun w h _ _ i _ ⟨y, m, e⟩ ↦ e ▸ heckeSplit_mem_of_heckePolyOp ((Submodule.map ..).comap
  (.applyₗ _)) (⟨_, hT w h (by aesop) · m, rfl⟩) i) (span_le.2 fun _ ⟨⟨v, _⟩, _, k⟩ ↦
  ⟨v, (exists_isotypic_of_isSphericalOff k).rec (by aesop)⟩))
```
