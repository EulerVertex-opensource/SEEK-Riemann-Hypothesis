---
type: definition
title: "Finite adelic unitary multiplier action with trivial cocycle"
status: draft
depends_on: [grh_fin_heis, grh_lattice_measure, grh_fin_vac, lib_unitary_group_hermitian_adelic, grh_fin_proj_action, grh_weil_data, grh_trace_one, grh_fin_multiplier, grh_gl_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finAction"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "120-121"
  statement_hash: "1e44f7b3968d"
  proof_hash: "bb1b11b505fc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place, and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ be a finite index set, possibly empty. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles, $`W=\mathbb A_{E,f}^\iota`$ for the additive group of finite adelic vectors with its product topology and Borel measurable structure, and $`L=\widehat{\mathcal O}_E^\iota`$ for the standard lattice. Let $`\mu_f`$ be the [additive Haar measure](grh_lattice_measure.md) on $`W`$ normalized by $`\mu_f(L)=1`$. The [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f`$ consists of the invertible $`\iota\times\iota`$ matrices over $`\mathbb A_{E,f}`$ satisfying $`g^*g=1`$, where $`*`$ is conjugate transpose for the involution induced by CM conjugation. It acts on $`W`$ by $`g\cdot x=gx`$.

Let $`\psi_f`$ denote the finite adelic additive character of $`E`$. Let $`j`$ and $`\alpha`$ be the element of $`E`$ and the finite idele supplied by the Weil datum, and let $`\tau_{\mathcal W}=(1-j^{-1})/2`$ be its [trace-one element](grh_trace_one.md). View $`j`$ and $`\tau_{\mathcal W}`$ in $`\mathbb A_{E,f}`$. For $`x,y\in W`$, write $`y^*x=\sum_{i\in\iota}\overline{y_i}x_i`$. The bicharacter of the [finite Heisenberg datum](grh_fin_heis.md) $`\mathsf H_f`$ and the [finite vacuum](grh_fin_vac.md) $`\varphi^\circ_f`$ are

```math
\beta_f(x,y)=\psi_f\!\left(\tfrac12 j\alpha\overline\alpha\,y^*x\right),\qquad
\varphi^\circ_f(x)=\begin{cases}
\psi_f\!\left(\tfrac12 \tau_{\mathcal W} j\alpha\overline\alpha\,x^*x\right),&x\in L,\\
0,&x\notin L.
\end{cases}
```

We write $`\mathcal A_f`$ for the finite adelic unitary multiplier action with trivial cocycle: the multiplier action for $`\mathsf H_f`$, $`\mu_f`$, $`\varphi^\circ_f`$ and the matrix action of $`G_f`$, with cocycle identically $`1`$. Its data are those of the multiplier action $`\widetilde{\mathcal A}_f`$ of the [finite adelic unitary multiplier action for the standard lattice vacuum](grh_fin_proj_action.md):

- For every $`g\in G_f`$ and $`x,y\in W`$, $`\beta_f(g\cdot x,g\cdot y)=\beta_f(x,y)`$.
- For every $`g\in G_f`$, the map $`x\mapsto g\cdot x`$ is measurable and its pushforward of $`\mu_f`$ is $`\mu_f`$.
- The multiplier $`\Delta_f:G_f\to\mathbb C`$ is the [finite multiplier](grh_fin_multiplier.md), the value $`\Delta_{\mathrm{GL}}`$ of the [multiplier of an invertible finite adelic matrix](grh_gl_multiplier.md) on the underlying invertible matrix of $`g`$.
- The function $`\Delta_f`$ is continuous on $`G_f`$.
- $`\Delta_f(1)=1`$, where $`1`$ in the argument denotes the identity matrix.
- For every $`g\in G_f`$, $`\Delta_f(g^{-1})=\overline{\Delta_f(g)}`$.

The cocycle requirement states that for every $`g\in G_f`$ and then every $`h\in G_f`$,

```math
\Delta_f(g)\,\Delta_f(h)\,\Delta_f((gh)^{-1})
\int_W\left[\int_W \varphi^\circ_f(h\cdot x)\,\varphi^\circ_f((gh)\cdot y)\,\beta_f(x,y)\,\varphi^\circ_f(x+y)\,d\mu_f(y)\right]d\mu_f(x)=1.
```

The integrals are complex Bochner integrals, with the convention that the integral of a nonintegrable function is zero. If $`c_f`$ is the cocycle of $`\widetilde{\mathcal A}_f`$, its defining formula identifies the displayed left-hand side with $`c_f(g,h)`$. [Every](../assets/grh_mem_cocycle_radical.md) $`h\in G_f`$ lies in the radical of $`c_f`$, that is, $`c_f(k,h)=1`$ for every $`k\in G_f`$, and taking $`k=g`$ gives the equality at $`(g,h)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L120-L121)

```lean
/-- The matrix action of the finite adelic unitary group on the finite Heisenberg datum with
multiplier Δ_f, packaged with the fact that its cocycle is identically 1. -/
def finAction : (stdLattice.finHeis E ι).MultiplierAction (latticeMeasure ..) stdLattice.finVac
  (Gf E ι) := {stdLattice.finProjAction.2 with cocycle g _ := stdLattice.mem_cocycleRadical g}
```
