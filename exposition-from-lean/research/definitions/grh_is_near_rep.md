---
type: definition
title: "Near Elements Chosen as Double-Coset Representatives"
status: draft
depends_on: [grh_filling_is_near, grh_class_unip0, grh_filling_classes, grh_class_unip, grh_boxed_points, grh_frame_box, grh_box_size, grh_in_cut, grh_rat_to_inf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsNearRep"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "371-371"
  statement_hash: "3e783d17c5f7"
  proof_hash: "001302713cc8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a filling datum $`S`$ for $`(E,\mathfrak s)`$, with prime parameter $`N`$ and scale $`b`$. Write $`G_S(E)`$ for the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic pairs, the identity Gram matrix on the coordinates indexed by $`\kappa`$, and Gram entry $`-N`$ on $`z`$. Fix $`c,c'\in\mathcal C_S`$ and $`\gamma\in G_S(E)`$. Here the [class set](grh_filling_classes.md) $`\mathcal C_S`$ is the set of double cosets of the finite adelic unitary group of the standard form on $`\kappa`$, with the rational image on the left and the column level $`K_c`$ of $`S`$ on the right.

For $`d\in\mathcal C_S`$, let $`\mathsf U^0_d`$ be the [frame-fixing subgroup](grh_class_unip0.md) of the [class unipotent group](grh_class_unip.md) $`\mathsf U_d(g)`$, that is, the subgroup of $`\mathsf U_d(g)`$ fixing every vector of the frame $`(e_1,\ldots,e_{\varrho},z)`$. The subgroup $`\mathsf U_d(g)`$ consists of the rational Bessel unipotent elements whose finite adelic images, conjugated by $`h_d^{-1}`$, belong to the principal level $`K(g)`$ of $`S`$.

Let $`G_\infty^{\mathrm{box}}`$ be the set of [boxed archimedean points](grh_boxed_points.md): tuples $`y`$ indexed by the infinite places of $`E`$, with values in the complex unitary group $`G_1`$ of the corresponding form with Gram entry $`-1`$ on $`z`$. A tuple belongs to $`G_\infty^{\mathrm{box}}`$ exactly when, at each infinite place $`w`$, $`y_w\in\mathrm{Box}(b^{2n^2})`$, the [frame box](grh_frame_box.md) of [size](grh_box_size.md) $`b^{2n^2}`$ with $`n=\varrho+1`$, and $`y_w`$ [lies in the cut](grh_in_cut.md) for $`b`$. Write $`\gamma_\infty`$ for the tuple of [rescaled archimedean images](grh_rat_to_inf.md) of $`\gamma`$.

We say that $`\gamma`$ is a near representative for $`(c,c')`$ exactly when

```math
\bigl(\exists y\in G_\infty^{\mathrm{box}},\ \gamma_\infty^{-1}y\in G_\infty^{\mathrm{box}}\bigr)
\ \land\ 
\widetilde{[\gamma]}=\gamma.
```

The product and inverse in the first condition are taken componentwise; this condition says that $`\gamma`$ is [near](grh_filling_is_near.md). In the second condition, $`[\gamma]`$ is the class of the double coset $`\mathsf U^0_c\gamma\mathsf U^0_{c'}`$ in $`\mathsf U^0_c\backslash G_S(E)/\mathsf U^0_{c'}`$, and $`\widetilde{[\gamma]}`$ is the fixed representative of this class.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L371-L371)

```lean
/-- γ is near (`Filling.IsNear`) and is the chosen representative of its double coset 𝖴⁰_c(g) γ
𝖴⁰_c'(g). -/
def IsNearRep := S.IsNear γ ∧ (DoubleCoset.mk (S.classUnip₀ c) (S.classUnip₀ c') γ).out = γ
```
