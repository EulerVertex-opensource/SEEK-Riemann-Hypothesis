---
type: definition
title: "Dual lattice with respect to the Riemann form"
status: draft
depends_on: [grh_lattice_form_2, grh_riemann_form, grh_real_complex_form, grh_real_complex_form_pull_form, grh_theta_shift, grh_theta_space, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm.dualLattice"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "91-95"
  statement_hash: "b32a0525e643"
  proof_hash: "c362e1b58c05"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed space](grh_fin_complex_space.md), let $`L`$ be a $`\mathbb Z`$-submodule of $`V`$, and let $`B\colon V\times V\to\mathbb C`$ be a continuous form that is real-linear in its first argument and complex-linear in its second, a [real–complex form tagged](grh_lattice_form_2.md) by $`L`$. The tag imposes no additional conditions on $`B`$ or $`L`$. The real bilinear [Riemann form](grh_riemann_form.md) associated with $`B`$ is

```math
E_B(u,v)=\frac{\mathrm{Im}\bigl(B(u,v)-B(v,u)\bigr)}{2\pi}\qquad(u,v\in V).
```

We write $`L^\perp`$ for the dual lattice of $`L`$ with respect to $`B`$: the $`\mathbb Z`$-submodule of $`V`$ with underlying set

```math
L^\perp=\bigl\{v\in V\mid \forall \ell\in L,\ \exists n\in\mathbb Z,\ E_B(v,\ell)=n\text{ in }\mathbb R\bigr\}.
```

The integer is viewed in $`\mathbb R`$ and may depend on both $`v`$ and $`\ell`$. The submodule contains zero and is closed under addition and integer scalar multiplication, with both operations inherited from $`V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L91-L95)

```lean
/-- The dual of L for the Riemann form E of B: the subgroup of all v in V with E(v, l) an
integer for every l in L. -/
def RealComplexForm.dualLattice (B : LatticeForm L) := (B.riemannForm.dualSubmodule L).copy
  {v | ∀ l ∈ L, ∃ n : ℤ, B.riemannForm v l = n} (by simp [BilinForm.dualSubmodule, eq_comm])
```
