---
type: lemma
title: "Archimedean specialization preserves the frame-fixing Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_agree_with_one_on, grh_rat_to_inf_apply, grh_basis_scale_ne_zero]
uses_definitions: [grh_rat_to_inf, grh_fi_level, grh_bessel_index, grh_bessel_frame, grh_basis_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratToInf_mem_besselU0"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "238-239"
  statement_hash: "f6f12619f7ca"
  proof_hash: "e357e643bee3"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ for the middle summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`S`$ be a filling datum for $`E`$ and $`\mathfrak{s}`$. Write $`G_S(E)`$ for the unitary group of the split form with middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, and $`G_1`$ for the complex unitary group of the split form with middle Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$, where the prime $`N`$ of $`S`$ is viewed in $`E`$. In each group, let $`\mathsf U^0`$ be the frame-fixing Bessel unipotent subgroup: the subgroup of matrices that are block upper triangular with identity diagonal blocks for the [levels](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ and that fix each vector of the frame $`(e_1,\ldots,e_\varrho,z)`$. Denote the two subgroups by $`\mathsf U^0_S(E)`$ and $`\mathsf U^0_1(\mathbb C)`$, respectively. If $`u\in \mathsf U^0_S(E)`$, then for every infinite place $`v`$ of $`E`$ the $`v`$-component of the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) $`u_\infty`$ satisfies

```math
(u_\infty)_v\in \mathsf U^0_1(\mathbb C).
```

## Proof

Let $`I_{\mathrm{Bessel}}`$ be the common [basis index set](../definitions/grh_bessel_index.md), and let $`F\subseteq I_{\mathrm{Bessel}}`$ be the image of the [Bessel frame](../definitions/grh_bessel_frame.md) $`f_{\mathfrak s}`$. In either ambient unitary group, membership in $`\mathsf U^0`$ amounts to agreement with the identity on each of the two relations

```math
r_1(i,j)\iff \mathrm{lev}(i)\ge\mathrm{lev}(j),\qquad r_2(i,j)\iff j\in F.
```

Indeed, the first condition makes the entries below the diagonal blocks zero and the entries within each diagonal block those of the identity. The second makes each column indexed by $`F`$ the corresponding identity column, which is precisely the condition that the associated basis vector be fixed.

The [entrywise membership criterion](grh_mem_agree_with_one_on.md) applies over both $`E`$ and $`\mathbb C`$ because $`I_{\mathrm{Bessel}}`$ is finite and each relation satisfies $`r(i,j)\Rightarrow r(i,k)\lor r(k,j)`$ for every $`k`$. For $`r_1`$, suppose $`\mathrm{lev}(i)\ge\mathrm{lev}(j)`$. If $`\mathrm{lev}(i)\ge\mathrm{lev}(k)`$, the first alternative holds. Otherwise $`\mathrm{lev}(k)>\mathrm{lev}(i)\ge\mathrm{lev}(j)`$, so the second holds. For $`r_2`$, the assumption $`j\in F`$ immediately gives $`r_2(k,j)`$.

Fix an infinite place $`v`$ and a pair $`(i,j)`$ satisfying either relation. Since $`u\in\mathsf U^0_S(E)`$, its entry $`u_{ij}`$ equals the identity entry $`\delta_{ij}`$. Let $`\Phi_v`$ be the chosen embedding at $`v`$ and $`\lambda_v(i)`$ the [normalized basis scale](../definitions/grh_basis_scale.md) at $`i`$. The [entry formula](grh_rat_to_inf_apply.md) for $`u\in G_S(E)`$ gives

```math
\bigl((u_\infty)_v\bigr)_{ij}
=\Phi_v(\delta_{ij})\,\frac{\lambda_v(j)}{\lambda_v(i)}.
```

If $`i\ne j`$, this entry is zero since $`\Phi_v(0)=0`$. If $`i=j`$, then $`\Phi_v(1)=1`$ and the ratio is one by [nonvanishing of the basis scale](grh_basis_scale_ne_zero.md) at $`v`$ and $`i`$. Thus $`(u_\infty)_v`$ agrees with the identity on both relations and belongs to $`\mathsf U^0_1(\mathbb C)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L238-L239)

```lean
lemma ratToInf_mem_besselU0 (h : u ∈ besselU0) v : S.ratToInf u v ∈ besselU0 :=
  ⟨h.1.ratToInf_mem_unitriangularOn v, h.2.ratToInf_mem_unitriangularOn v⟩
```
