---
type: definition
title: "Congruence of terms over a pair of classes"
status: draft
depends_on: [grh_filling_classes, grh_filling_g_2, grh_terms_over, grh_term_position, grh_rat_to_fin, grh_filling_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.CongruentTerms"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "97-98"
  statement_hash: "ccfbec166a4a"
  proof_hash: "9722bdec379d"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a filling $`S`$ of shape $`\mathfrak s`$ over $`E`$, with prime $`N`$. Take $`c,c'\in\mathcal C_S`$, the [double-coset space](grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ for the standard Hermitian form on $`E^\kappa`$, where $`G_f`$ is its finite adelic unitary group, $`\Gamma_f`$ is the image of its rational unitary group, and $`K_c`$ is the column level of $`S`$. Take $`\gamma,\gamma'\in G_S(E)`$, the [unitary group](grh_filling_g_2.md) over $`E`$ of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$.

Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of $`G^{\mathrm{lat}}_f`$ consisting of matrices invertible over the ring of integral finite adeles of $`E`$. For $`\eta\in G_S(E)`$, put $`p(\eta)=\mathrm{pos}_S(c,c',\eta)=h_c^{-1}\eta_f h_{c'}\in G^{\mathrm{lat}}_f`$, the [finite adelic position](grh_term_position.md) of $`\eta`$, where $`\eta_f`$ is the [finite adelic image in lattice coordinates](grh_rat_to_fin.md) and $`h_a`$ is the [image of a fixed representative](grh_filling_h.md) of a class $`a`$. For $`k\in K^{\mathrm{lat}}`$, let $`\mathrm{red}(k)`$ be its componentwise matrix reduction in the finite group
```math
\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{2\varrho+|\kappa|+1}(k_w),
```
where $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime and $`k_w`$ is the residue field at the finite place $`w`$.

We say that $`\gamma`$ and $`\gamma'`$ are congruent terms over the ordered pair $`(c,c')`$ if
```math
\exists s\in\mathsf G_S\;\bigl[(\exists k\in K^{\mathrm{lat}}\;\; \mathrm{red}(k)=s\ \land\ k=p(\gamma))\ \land\ (\exists k'\in K^{\mathrm{lat}}\;\; \mathrm{red}(k')=s\ \land\ k'=p(\gamma'))\bigr].
```
The equalities involving $`p`$ are taken in $`G^{\mathrm{lat}}_f`$, using the subgroup inclusion $`K^{\mathrm{lat}}\subseteq G^{\mathrm{lat}}_f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L97-L98)

```lean
/-- γ and γ' are congruent terms: both lie over (c, s, c') for one and the same s in the finite
group 𝖦. -/
def Filling.CongruentTerms (c' : S.Classes) (γ γ' : S.G E) := ∃ s, γ ∈ S.termsOver c s c' ∧
  γ' ∈ S.termsOver c s c'
```
