---
type: definition
title: "Commuting Row and Column Oscillator Representations on a Fock Space"
status: draft
depends_on: [grh_oscillator_rep, grh_fock_dual_pair_swap, grh_fock_dual_pair, grh_fock_space, grh_real_inner, grh_poly_vector, grh_osc_rows, grh_is_harmonic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "OscillatorPair"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "134-136"
  statement_hash: "1f7b50a14ec3"
  proof_hash: "01ce36a3a31e"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be finite index sets, and fix sign functions $`\varepsilon:R\to\{\pm1\}`$, $`\varepsilon':C\to\{\pm1\}`$, and $`\eta:\iota\to\{\pm1\}`$. Let $`T=(\sigma,\gamma,\gamma',\nu)`$ be a [Fock dual pair](grh_fock_dual_pair.md), where $`\sigma\in\{\pm1\}`$, $`\gamma,\gamma'\in\mathbb Z`$, and $`\nu:R\times C\xrightarrow{\sim}\iota`$ is a bijection. Its [swap](grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}`$ exchanges the row and column sign functions and has data $`(-\sigma,\gamma',\gamma,(c,r)\mapsto\nu(r,c))`$.

For a sign function $`\delta`$ on a finite index set $`D`$, put $`J_\delta=\mathrm{diag}(\delta)`$ and $`U(J_\delta)=\{g\in\mathrm{GL}_D(\mathbb C):g^*J_\delta g=J_\delta\}`$. Let $`\mathcal F_\eta`$ denote the [Fock space](grh_fock_space.md). Write $`d\mu_\iota=\pi^{- |\iota|}\,d\mathrm{vol}`$, with $`\mathrm{vol}`$ the Lebesgue measure on $`\mathbb C^\iota`$ and $`\pi`$ in this normalization the circle constant. The Fock space consists of the integrable functions $`u:\mathbb C^\iota\to\mathbb C`$ satisfying, at every $`x\in\mathbb C^\iota`$,

```math
u(x)=\int_{\mathbb C^\iota}u(y)\exp\!\left(\frac{x^*J_\eta y-y^*J_\eta x}{2}\right)\exp\!\left(-\frac{\lVert x-y\rVert_2^2}{2}\right)\,d\mu_\iota(y),
```

with the $`L^1(\mu_\iota)`$ norm. Let $`\langle u,v\rangle_{\mathcal F}=\int\overline{u(x)}v(x)\,d\mu_\iota(x)`$ be the [bounded sesquilinear form](grh_real_inner.md) on $`\mathcal F_\eta`$. For $`P\in\mathbb C[X_i\mid i\in\iota]`$, write $`v_P\in\mathcal F_\eta`$ for its [polynomial vector](grh_poly_vector.md), so $`v_P(x)=P(\zeta_\eta(x))\exp(-\lVert x\rVert_2^2/2)`$, where $`\zeta_\eta(x)_i=\overline{x_i}`$ if $`\eta_i=1`$ and $`\zeta_\eta(x)_i=x_i`$ if $`\eta_i=-1`$.

Fix monoid homomorphisms $`\Pi:U(J_\varepsilon)\to\mathrm{End}_{\mathbb C}^{\mathrm{cont}}(\mathcal F_\eta)`$ and $`\Pi':U(J_{\varepsilon'})\to\mathrm{End}_{\mathbb C}^{\mathrm{cont}}(\mathcal F_\eta)`$, where multiplication of endomorphisms is composition. We say that $`(\Pi,\Pi')`$ is an oscillator pair for $`T`$ if the following three conditions hold.

1. $`\Pi`$ is an [oscillator representation](grh_oscillator_rep.md) for $`T`$ (the rows).
2. $`\Pi'`$ is an oscillator representation for $`T^{\mathrm{swap}}`$ (the columns).
3. For every $`g\in U(J_\varepsilon)`$ and $`h\in U(J_{\varepsilon'})`$,

```math
\Pi(g)\circ\Pi'(h)=\Pi'(h)\circ\Pi(g).
```

In each of the first two conditions, write $`(S,\Phi,\delta)`$ for $`(T,\Pi,\varepsilon)`$ or $`(T^{\mathrm{swap}},\Pi',\varepsilon')`$, respectively. That $`\Phi`$ is an oscillator representation for $`S`$ means the following three conditions.

- $`\Phi`$ is a unitary representation: $`g\mapsto\Phi(g)u`$ is continuous for every $`u\in\mathcal F_\eta`$, $`\langle\Phi(g)u,\Phi(g)v\rangle_{\mathcal F}=\langle u,v\rangle_{\mathcal F}`$ for every $`g\in U(J_\delta)`$ and $`u,v\in\mathcal F_\eta`$, $`\overline{\langle u,v\rangle_{\mathcal F}}=\langle v,u\rangle_{\mathcal F}`$ for all $`u,v`$, and $`\mathrm{Re}\langle u,u\rangle_{\mathcal F}>0`$ for every nonzero $`u`$. There is also a real constant $`c`$ such that for every $`g\in U(J_\delta)`$,

  $`\displaystyle \lVert\Phi(g)\rVert_{\mathrm{op}}\le c\,\lVert g\rVert_{2\to2}^{|\iota|}.`$

- The row oscillator action is the derivative of $`\Phi`$: for every $`Y`$ in the Lie algebra of $`U(J_\delta)`$ and every polynomial $`P`$, the map $`t\mapsto\Phi(\exp(tY))v_P`$ for $`t\in\mathbb R`$ has derivative $`v_{\rho_S(Y)P}`$ at $`0`$ in the Fock-space norm. Here $`\rho_S`$ is the [row oscillator action](grh_osc_rows.md) of $`S`$ on polynomials.
- Positivity: for every polynomial $`P`$ and every $`z\in U(J_\delta)`$, if $`P\ne0`$, $`P`$ is [harmonic](grh_is_harmonic.md) for $`S`$, and the underlying matrix of $`z`$ is positive definite, then $`\langle v_P,\Phi(z)v_P\rangle_{\mathcal F}`$ is a strictly positive real number. Writing $`\nu_S`$ for the variable bijection of $`S`$, the harmonicity condition means that for all row indices $`a,b`$ of $`S`$ and all column indices $`k`$ of $`S`$ with $`\delta(a)\ne\delta(b)`$,

```math
\frac{\partial}{\partial X_{\nu_S(a,k)}}\left(\frac{\partial P}{\partial X_{\nu_S(b,k)}}\right)=0.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/OscillatorPair.lean#L134-L136)

```lean
/-- Commuting representations π of U(ε) and π′ of U(ε′) on one Fock space, each a `OscillatorRep`:
π for the rows of T, π′ for the columns (`FockDualPair.swap`). -/
structure OscillatorPair π' extends OscillatorRep T π where
  column_rep : OscillatorRep T.swap π'
  commute g h : Commute (π g) (π' h)
```
