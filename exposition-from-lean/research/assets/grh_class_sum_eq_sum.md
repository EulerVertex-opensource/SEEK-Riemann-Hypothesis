---
type: lemma
title: "The column-level class sum is an unweighted sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_sum, grh_filling_classes, grh_shape_2, grh_filling_2, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classSum_eq_sum"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "74-75"
  statement_hash: "7be002b9af05"
  proof_hash: "eaa8c249bc46"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, at each infinite place, of a complex embedding inducing that place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`G_f=\{g\in\mathrm{GL}_{\kappa}(\mathbb A_{E,f}):g^{\dagger}g=I\}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$ and $`\dagger`$ denotes conjugate transpose. Let $`\Gamma=\Gamma_{I_\kappa,f}`$ be the image in $`G_f`$ of the unitary group of the standard form over $`E`$, and let $`K=K_c`$ be the column level of $`S`$. For each $`c`$ in the finite [double-coset set](../definitions/grh_filling_classes.md) $`\mathcal C_S=\Gamma\backslash G_f/K`$, write $`g_c`$ for a fixed representative of $`c`$. Then for every function $`f\colon G_f\to\mathbb R`$,

```math
\Sigma_{\Gamma\backslash G_f/K}(f)=\sum_{c\in \mathcal C_S} f(g_c).
```

## Proof

The definition of the [stabilizer-weighted sum](../definitions/grh_class_sum.md) $`\Sigma_{\Gamma\backslash G_f/K}`$ uses the quotient $`\Gamma\backslash G_f/K`$. This is the same quotient that defines $`\mathcal C_S`$, since $`\Gamma_{I_\kappa,f}`$ is the finite adelic image of the rational points of the [standard space](../definitions/grh_std_space_2.md) $`I_\kappa`$. Both sides therefore use the same representative $`g_c`$ for each class. This quotient is finite, so the defining finite-support sum is the ordinary finite sum

```math
\Sigma_{\Gamma\backslash G_f/K}(f)
=\sum_{c\in \mathcal C_S}
\bigl(|\Gamma\cap g_cKg_c^{-1}|\bigr)^{-1}f(g_c),
```

where each cardinality is cast to $`\mathbb Q`$ before inversion and the resulting rational acts on $`\mathbb R`$ by scalar multiplication. For each $`c`$, the stabilizer of the class of $`g_c`$ is $`\Gamma\cap g_cKg_c^{-1}`$, since the preimage of $`K`$ under conjugation by $`g_c^{-1}`$ is $`g_cKg_c^{-1}`$. The defining requirements of the filling datum say that this subgroup is the trivial subgroup for every $`g_c`$. Its cardinality is one, so its inverse weight is one and the summand is exactly $`f(g_c)`$. Substituting this into the finite sum proves the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L74-L75)

```lean
lemma classSum_eq_sum f : classSum stdRatPoints S.columnLevel f = (∑ c : S.Classes,
  f c.out : ℝ) := by simp [classSum, aut_columnLevel, ← finsum_eq_sum_of_fintype]; rfl
```
