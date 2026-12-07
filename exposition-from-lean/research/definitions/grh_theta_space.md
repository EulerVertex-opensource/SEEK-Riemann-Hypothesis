---
type: definition
title: "Theta space associated with a subgroup, a form, and a multiplier"
status: draft
depends_on: [grh_lattice_form_2, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm.thetaSpace"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "59-61"
  statement_hash: "a89aa57c9a0f"
  proof_hash: "951cde81809f"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), let $`L`$ be a $`\mathbb Z`$-submodule of $`V`$, and let $`\chi\colon V\to\mathbb C`$ be an arbitrary function. Let $`B`$ be a continuous real-linear map from $`V`$ to the space of continuous complex-linear maps $`V\to\mathbb C`$. Write $`B(u,v)=B(u)(v)`$. The form $`B`$ is a [real–complex form tagged](grh_lattice_form_2.md) by $`L`$; the tag imposes no additional condition on $`B`$. No discreteness or spanning condition is imposed on $`L`$.

We write $`\Theta_L(B,\chi)`$ for the theta space: the complex vector subspace of the space of all functions $`V\to\mathbb C`$ whose elements are the functions $`f`$ that are complex Fréchet differentiable at every point of $`V`$ and satisfy

```math
\forall\,\ell\in L,\quad \forall\,z\in V,\qquad f(z+\ell)=\chi(\ell)\exp\!\left(B(\ell,z)+\frac{B(\ell,\ell)}{2}\right)f(z).
```

Addition and complex scalar multiplication are pointwise, and the zero element is the zero function.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L59-L61)

```lean
/-- The complex vector space of entire functions f on V with f(z + l) = χ(l)·exp(B(l, z) + B(l,
l)/2)·f(z) for all l in L and all z. -/
def RealComplexForm.thetaSpace (B : LatticeForm L) :=
  ofLinearComb (R := ℂ) {f | Differentiable ℂ f ∧ ∀ l ∈ L, ∀ z, f (z +
  l) = χ l * (B l z + B l l / 2).exp * f z} ⟨0, by simp⟩ (by simp +contextual [field]; fun_prop)
```
