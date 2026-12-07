---
type: definition
title: "The Kisin module with all Frobenius iterates of the chart element inverted"
status: draft
depends_on: [grh_value_field_points, grh_kisin_loc_ainf, grh_chart_s, grh_value_field, grh_bicommutant, grh_kisin_ainf, grh_ainf_lattice, grh_hodge_fil, grh_chart_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.kisinLoc"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "257-257"
  statement_hash: "48423a772c33"
  proof_hash: "0a48e42e6fbe"
uses_definitions: []
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for this group. Write $`\Gamma'`$ for the subgroup specified by $`k`$ and $`S\subseteq A_{\inf}`$ for the [image of the power-series map](grh_chart_s.md) of its chart. Let $`O`$ be coefficient data for $`k`$ and $`L`$ a jump lattice over $`O`$. The coefficient data consist of a $`p`$-adic integer ring with a chosen element $`\zeta`$ satisfying $`\zeta^{p^f-1}=1`$, where $`f`$ is the chart parameter. Write $`T`$ for the underlying finite free coefficient module of $`L`$ and $`\rho`$ for its $`\Gamma`$-representation. Set $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$, using the underlying $`\mathbb Z_p`$-module of $`T`$.

Let $`\mathcal F`$ be the set of $`A_{\inf}`$-linear maps $`\mu\colon V\to B_{\mathrm{dR}}`$ such that, for every $`t\in T`$ and every $`g\in\Gamma'`$, one has $`\mu(1\otimes\rho(g)t)=j(g)\cdot\mu(1\otimes t)`$. Let $`\mathcal K_0`$ be the [de Rham value field](grh_value_field.md) of $`k`$ at index $`0`$. This is the subfield of $`B_{\mathrm{dR}}`$ generated over the fixed field of $`j(\Gamma')`$ by the products of the images of $`b`$ and $`s`$ under the respective structure maps to $`B_{\mathrm{dR}}`$, for $`b`$ in the [chart bicommutant](grh_bicommutant.md) $`S_B`$ and $`s\in S`$.

Write $`\mathfrak M_{\inf}=\mathfrak M_{\inf}(L)`$ for the [Kisin submodule](grh_kisin_ainf.md) over $`A_{\inf}`$. Precisely, $`y\in V`$ belongs to $`\mathfrak M_{\inf}`$ if and only if some $`r\in\mathbb N`$ satisfies $`\tau^r\cdot y\in A_{\inf}\otimes_{\mathbb Z_p}T`$, the $`A_{\inf}`$-span [of the lattice](grh_ainf_lattice.md), and, for every $`n\in\mathbb N`$ and every $`\mu\in\mathcal F`$, one has $`\mu(\varphi^{n+1}\cdot y)\in\mathrm{Fil}^0B_{\mathrm{dR}}\subseteq B_{\mathrm{dR}}`$, the zeroth step of the [de Rham filtration](grh_hodge_fil.md), with Frobenius acting on $`V`$ through the Witt-vector factor.

We write $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L)`$ for the $`S`$-submodule of $`V`$ whose underlying set is

```math
\left\{x\in V\ \middle|\ \left(\exists m\in\mathbb N\;\exists a_1,\ldots,a_m\in\mathbb N,\quad \Bigl(\prod_{i=1}^{m}\varphi^{a_i}(E)\Bigr)\cdot x\in \mathfrak M_{\inf}\right)\ \land\ \left(\forall\mu\in\mathcal F,\ \mu(x)\in\mathcal K_0\right)\right\}.
```

Here $`E`$ is the [element](grh_chart_e.md) $`E`$ of the chart of $`k`$, the iterates $`\varphi^{a_i}(E)`$ are formed in $`S`$ and viewed in $`A_{\inf}`$, and the empty product is $`1`$. The first condition says that $`x`$ lies in the [saturation of the Kisin module by the Frobenius iterates](grh_kisin_loc_ainf.md) of $`E`$, and the second that $`x`$ is a [point with values](grh_value_field_points.md) in $`\mathcal K_0`$. The zero and addition are inherited from $`V`$, and $`S`$ acts through its inclusion in $`A_{\inf}`$ by multiplication on the Witt-vector factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L257-L257)

```lean
/-- The Kisin module N with all φ^a E inverted: the x in W(C^♭) ⊗ L that some product of the φ^a
E multiplies into N. -/
def kisinLoc := L.valueFieldPoints kisinLocAinf
```
