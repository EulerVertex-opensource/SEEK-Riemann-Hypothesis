---
type: lemma
title: "Discreteness and a counting-measure cutoff for the archimedean image of a class unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_finite_class_unip_inter_compact, grh_rat_to_inf_apply, grh_basis_scale_ne_zero, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_rat_to_inf, grh_class_unip, grh_is_cutoff, grh_has_cutoff, grh_shape_2, grh_filling_2, grh_filling_classes, grh_rat_to_fin, grh_filling_h, grh_bessel_index, grh_basis_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_cutoff_classUnip"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "343-352"
  statement_hash: "bf14dc9983ed"
  proof_hash: "772cd30283ef"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished element $`k_0\in\kappa`$. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`(E,\mathfrak s)`$, a [class](../definitions/grh_filling_classes.md) $`c\in\mathcal C_S`$, and a subgroup $`K\le\mathsf U_c(g)`$. Here the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_c(g)`$ consists of the rational Bessel unipotent elements $`u`$ for which $`h_c^{-1}u_fh_c\in K(g)`$, where $`u_f`$ is the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md), $`K(g)`$ is the principal congruence subgroup, and $`h_c`$ is the [image of the chosen representative](../definitions/grh_filling_h.md) of $`c`$.

Let $`G_1`$ be the complex unitary group for the form with $`\varrho`$ hyperbolic planes, the identity Gram matrix on $`X_0`$, and Gram entry $`-1`$ on the remaining line. Give $`G_\infty=\prod_{v\in V_E^\infty}G_1`$ its product topology and Borel measurable structure. Write $`r(\gamma)=\gamma_\infty`$ for the [homomorphism](../definitions/grh_rat_to_inf.md) from $`G_S(E)`$ to $`G_\infty`$ that takes the rescaled images at the infinite places, and let $`\Gamma=r(K)\le G_\infty`$.

There exists a measurable function $`\beta:G_\infty\to[0,\infty]`$ such that

```math
\sum_{u\in K}\beta(r(u)y)=1\qquad\text{for every }y\in G_\infty,
```

where the sum is the extended nonnegative sum, defined as the supremum of the finite subsums. Moreover, $`\Gamma`$ has the discrete subspace topology, and the same $`\beta`$ is a [cutoff](../definitions/grh_is_cutoff.md) for counting measure on $`\Gamma`$ acting by left multiplication. This means that $`\beta`$ is measurable and

```math
\int_\Gamma \beta(\gamma y)\,d\#_\Gamma(\gamma)=1\qquad\text{for every }y\in G_\infty.
```

## Proof

Let $`I_{\mathrm{Bessel}}`$ be the [Bessel index set](../definitions/grh_bessel_index.md), the finite index set of the whole space, and let $`M=\prod_{v\in V_E^\infty}\mathrm{Mat}_{I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}}(\mathbb C)`$. The map $`\iota:G_\infty\to M`$ taking the underlying matrix at each place is continuous and injective. Indeed, passage from an invertible matrix to its underlying matrix is continuous in the topology on matrix units, and its entries determine the unit. Both properties pass to the unitary subgroup and to products.

For a compact set $`C\subseteq G_\infty`$, its image $`\iota(C)`$ is compact in $`M`$. Apply the [finiteness of rescaled unipotent submatrices in compact sets](grh_finite_class_unip_inter_compact.md) with the identity map on $`I_{\mathrm{Bessel}}`$, so that the submatrix in that lemma is the whole matrix. The lemma gives finiteness of

```math
\iota(C)\cap\{\iota(r(u)):u\in\mathsf U_c(g)\}.
```

The image of $`C\cap\Gamma`$ under $`\iota`$ lies in this finite set. Injectivity of $`\iota`$ therefore makes $`C\cap\Gamma`$ finite.

The complex unitary group $`G_1`$ is a Hausdorff topological group with the topology inherited from matrix units. Complex unitary groups are locally compact and Polish, which gives local compactness and second countability, and their measurable structure is the Borel structure. Since $`E`$ has finitely many infinite places, $`G_\infty`$ is a locally compact, second-countable Hausdorff topological group with its Borel measurable structure. For each $`\gamma\in\Gamma`$, take a compact neighborhood $`C`$ of $`\gamma`$ in $`G_\infty`$. Removing the finite closed set $`(C\cap\Gamma)\setminus\{\gamma\}`$ from the interior of $`C`$ gives an open neighborhood of $`\gamma`$ whose intersection with $`\Gamma`$ is $`\{\gamma\}`$. Thus $`\Gamma`$ is discrete.

Apply [part 3 of Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) to the discrete subgroup $`\Gamma`$ of the locally compact, second-countable Hausdorff group $`G_\infty`$ with its Borel structure. This is the counting-measure case of part 1. The subgroup is closed, so its continuous left translation action is proper, and it is countable by discreteness and second countability. Its counting measure is therefore $`s`$-finite, is nonzero and right invariant, and is finite on compact subsets. To see the normalization, take a countable compact cover $`(C_n)`$ of $`G_\infty`$ and put $`a_n(y)=\#\{\gamma\in\Gamma:\gamma y\in C_n\}`$. Each count is finite by properness, measurable as a countable sum of Borel indicators, and constant on each orbit by right invariance. Since the cover contains $`y`$ in some $`C_n`$, the least index $`j(y)`$ with $`a_{j(y)}(y)>0`$ exists and is likewise measurable and constant on each orbit. Thus $`\beta(y)=\mathbf 1_{C_{j(y)}}(y)/a_{j(y)}(y)`$ is measurable. Summing along the orbit counts exactly $`a_{j(y)}(y)`$ terms of weight $`1/a_{j(y)}(y)`$, so the action [admits a cutoff](../definitions/grh_has_cutoff.md) with counting-measure integral one at every $`y`$.

To reindex this integral by $`K`$, first check that $`r`$ is injective. There is at least one infinite place $`v`$ because $`E`$ is a number field. At this place, the [entry formula for the rational-to-archimedean map](grh_rat_to_inf_apply.md) gives, for each $`a\in G_S(E)`$ and $`i,j\in I_{\mathrm{Bessel}}`$,

```math
(r(a)_v)_{ij}=\Phi_v(a_{ij})\,\frac{\lambda_v(j)}{\lambda_v(i)}.
```

The [normalized basis scales](../definitions/grh_basis_scale.md) $`\lambda_v`$ are nonzero by their [nonvanishing](grh_basis_scale_ne_zero.md). Thus if $`r(a)=r(a')`$, cancellation and injectivity of $`\Phi_v`$ give $`a_{ij}=a'_{ij}`$ for every $`i,j`$, hence $`a=a'`$. Restriction gives a bijection $`K\to\Gamma`$, $`u\mapsto r(u)`$, since $`\Gamma`$ is its image.

For every $`y\in G_\infty`$, reindex the nonnegative sum by this bijection and write the integral against counting measure as a sum. The cutoff identity then gives

```math
\sum_{u\in K}\beta(r(u)y)
=\sum_{\gamma\in\Gamma}\beta(\gamma y)
=\int_\Gamma\beta(\gamma y)\,d\#_\Gamma(\gamma)
=1.
```

This proves the normalization over $`K`$ for the same measurable cutoff.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L343-L352)

```lean
/-- The image of a subgroup K of 𝖴_c(g) at the infinite places is discrete and has a cutoff: a
measurable β with values in [0, ∞] and ∑_{u∈K} β(uy) = 1 for all y. -/
lemma exists_cutoff_classUnip {c}
  K : let Γ := Subgroup.map (S.ratToInf.domRestrict (S.classUnip c)) K; ∃ β, Measurable β
    ∧ (∀ y, ∑' u : K, β (S.ratToInf u * y) = 1) ∧ DiscreteTopology Γ ∧ IsCutoff (H := Γ) .count β :=
  have := Continuous.discrete_of_tendsto_cofinite_cocompact (by fun_prop)
    (tendsto_cofinite_cocompact_iff.2 fun _ ↦ .of_injOn (fun ⟨_, u, _, rfl⟩ ↦ (⟨·, u, rfl⟩))
    Units.val_injective.injOn.injective.comp_left.injOn.injective.injOn ∘
    S.finite_classUnip_inter_compact c id)
  (hasCutoff_count _).1.imp fun _ h ↦ ⟨h.1, ((((K.equivMapOfInjective _ fun _ ↦ by simp [funext_iff,
    ↓Subtype.ext_iff, ↓Units.ext_iff, ← ext_iff, (RingHom.injective _).eq_iff]).tsum_eq _).trans
  (lintegral_count _).symm).trans <| h.2 ·), this, h⟩
```
