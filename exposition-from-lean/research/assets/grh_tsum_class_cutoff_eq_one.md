---
type: lemma
title: "The class cutoff sums to one over the rational unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_is_box_partition_epsilon, grh_exists_cutoff_class_unip]
uses_definitions: [grh_class_unip, grh_class_cutoff, grh_rat_to_inf, grh_filling_is_admissible, grh_filling_classes, grh_rat_to_fin, grh_class_unip0, grh_is_box_partition]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_classCutoff_eq_one"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "507-508"
  statement_hash: "13ad4439d90c"
  proof_hash: "d8e85f7c7cc7"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and suppose that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be filling data over $`E`$ of shape $`\mathfrak s`$ that is [admissible](../definitions/grh_filling_is_admissible.md).

For every $`c\in \mathcal C_S`$ and every $`y\in Y:=\prod_{v\in V_E^\infty}G_1(\mathfrak s)`$, one has

```math
\sum_{u\in \mathsf U_c(g)}\beta_c\bigl(u_\infty y\bigr)=1.
```

Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) of the finite adelic unitary group of the standard form on $`\kappa`$, modulo the image of its rational unitary group on the left and the column level of $`S`$ on the right. The [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_c(g)`$ consists of the rational Bessel unipotent elements $`u`$ such that $`h_c^{-1}\,u_f\,h_c\in K(g)`$, the principal congruence subgroup, where $`u_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`u`$ in the lattice basis and $`h_c`$ is the image of the chosen representative of $`c`$ in the finite adelic unitary group of the full space. The group $`G_1(\mathfrak s)`$ is the complex unitary group for the form with $`\varrho`$ hyperbolic planes and middle block $`\mathrm{diag}(I_\kappa,-1)`$. The [homomorphism](../definitions/grh_rat_to_inf.md) $`u\mapsto u_\infty`$ sends a rational element to its rescaled archimedean components, and multiplication in $`Y`$ is pointwise. The function $`\beta_c\colon Y\to[0,\infty]`$ is the [class cutoff](../definitions/grh_class_cutoff.md) of $`c`$. The sum is taken in the extended nonnegative reals.

## Proof

Fix $`c`$ and $`y`$. Let $`\mathsf U_c^0(g)`$ be the subgroup of $`\mathsf U_c(g)`$ fixing every vector of the Bessel frame. This is the [frame-fixing subgroup](../definitions/grh_class_unip0.md) regarded as a subgroup of $`\mathsf U_c(g)`$. By the definition of the class cutoff, we have $`\beta_c(x)=\eta_c(x)\omega_c(x)`$ for all $`x\in Y`$, where $`\eta_c`$ is the cutoff chosen by [the existence of a counting-measure cutoff](grh_exists_cutoff_class_unip.md) for $`\mathsf U_c^0(g)`$ and $`\omega_c`$ is the function selected by the box-partition predicate. The cutoff normalization gives, for every $`x\in Y`$,

```math
\sum_{v\in \mathsf U_c^0(g)}\eta_c\bigl(v_\infty x\bigr)=1.
```

Define $`a\colon \mathsf U_c(g)\to[0,\infty]`$ by $`a(\gamma)=\eta_c(\gamma_\infty)`$. Since $`u\mapsto u_\infty`$ is a homomorphism, for each $`\gamma\in \mathsf U_c(g)`$ the preceding identity at $`x=\gamma_\infty`$ yields

```math
\sum_{v\in \mathsf U_c^0(g)}a(v\gamma)
=\sum_{v\in \mathsf U_c^0(g)}\eta_c\bigl(v_\infty\gamma_\infty\bigr)=1.
```

[The epsilon selection of a box-partition weight](grh_is_box_partition_epsilon.md) ensures that the selected $`\omega_c`$ is a [box partition](../definitions/grh_is_box_partition.md) for $`c`$ under the stated hypotheses. Its weighted normalization therefore applies to $`a`$ and gives

```math
\sum_{\gamma\in \mathsf U_c(g)}a(\gamma)\,\omega_c\bigl(\gamma_\infty y\bigr)=1.
```

This weighting alone places $`\eta_c`$ at $`\gamma_\infty`$. To obtain the desired summands, use the same normalization with the weight $`a_y(\gamma):=\eta_c(\gamma_\infty y)`$. For each $`\gamma\in \mathsf U_c(g)`$, associativity and the homomorphism property give $`a_y(v\gamma)=\eta_c(v_\infty(\gamma_\infty y))`$. Thus the cutoff identity at $`x=\gamma_\infty y`$ gives $`\sum_{v\in \mathsf U_c^0(g)}a_y(v\gamma)=1`$. Applying the weighted normalization at $`y`$ with $`a_y`$ now gives

```math
1=\sum_{\gamma\in \mathsf U_c(g)}a_y(\gamma)\,\omega_c\bigl(\gamma_\infty y\bigr)
=\sum_{\gamma\in \mathsf U_c(g)}\beta_c\bigl(\gamma_\infty y\bigr),
```

where the last equality holds term by term by the definition of $`\beta_c`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L507-L508)

```lean
lemma tsum_classCutoff_eq_one : ∑' u : S.classUnip c, S.classCutoff c (S.ratToInf u * y) = 1 := by
  simp [classCutoff, (isBoxPartition_epsilon c).2, (S.exists_cutoff_classUnip _).choose_spec.2.1]
```
