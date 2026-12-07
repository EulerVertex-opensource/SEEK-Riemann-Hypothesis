---
type: definition
title: "Symmetric bound on the Hodge–Tate jumps of a jump lattice"
status: draft
depends_on: [grh_jump, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.jumpBound"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "296-297"
  statement_hash: "4bdc1ae20691"
  proof_hash: "fbbc5a277efa"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](grh_kummer_chart.md) for $`\Gamma`$. Write $`\Gamma'\le\Gamma`$ for the distinguished subgroup specified by $`k`$ and $`j'=j|_{\Gamma'}`$ (whose image is open in $`G_p`$, as $`j`$ has open image and $`j^{-1}(V)\subseteq\Gamma'`$ for some neighborhood $`V`$ of $`1`$ in $`G_p`$). Let $`O`$ be a [coefficient datum](grh_kummer_chart_coeffs.md) for $`k`$ and let $`L`$ be a [jump lattice](grh_jump_lattice.md) over $`O`$, with underlying module $`T`$ and $`O`$-linear representation $`\rho`$ of $`\Gamma`$ on $`T`$. Let $`\rho'`$ be the $`\mathbb Z_p`$-linear representation of $`\Gamma'`$ on $`T`$ obtained from $`\rho`$ by restricting scalars to $`\mathbb Z_p`$ and restricting the action to $`\Gamma'`$.

For each $`u\in\mathbb Z`$, let $`H_u`$ be the $`\overline{\mathbb Q}_p`$-vector space of $`\mathbb Z_p`$-linear maps $`f\colon T\to\mathbb C_p`$, where the target uses the canonical $`\mathbb Z_p`$-algebra map to $`\mathbb C_p`$, satisfying the following condition. For every $`x\in T`$, for all $`g\in\Gamma'`$ sufficiently near the identity along the pullback by $`j'`$ of the neighborhood filter of $`1`$ in $`G_p`$,

```math
f(\rho'(g)x)=\chi(g)^{-u}\,j'(g)(f(x)),
```

where $`\chi(g)`$ is the cyclotomic character of $`j'(g)`$. The neighborhood may depend on $`x`$. Let $`m(u)`$ be the dimension of $`H_u`$ over $`\overline{\mathbb Q}_p`$ when finite and $`0`$ when infinite, as for the [multiplicity of a Hodge–Tate jump](grh_jump.md). We write $`w_{\max}(L)`$ for the symmetric bound on the Hodge–Tate jumps of $`L`$:

```math
w_{\max}(L)=\inf_{\mathbb N}\bigl\{a\in\mathbb N\mid \forall u\in\mathbb Z,\ m(u)\ne 0\ \Longrightarrow\ -a\le u\le a\bigr\}.
```

The inequalities use the image of $`a`$ in $`\mathbb Z`$. This infimum is the least natural number in the displayed set when it is nonempty and is $`0`$ when it is empty. If every $`m(u)`$ is zero, the bound is also $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L296-L297)

```lean
/-- The least natural number a such that all Hodge–Tate jumps of L, as a Z_p-representation of
Γ', lie in [−a, a]; it is 0 if there is none. -/
def jumpBound :=
  sInf {a : ℕ | ∀ u, jump ((overZp L.ρ).comp k.Γ'.subtype) (ofId ..) u ≠ 0 → -a ≤ u ∧ u ≤ a}
```
