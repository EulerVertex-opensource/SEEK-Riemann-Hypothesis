---
type: lemma
title: "Matrix-unit formula for the column oscillator action"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fock_dual_pair, grh_fock_dual_pair_swap, grh_osc_rows, grh_fock_dual_pair_eta, grh_raise_op, grh_lower_op, grh_pair_sign]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "FockDualPair.swap_oscRows_E"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "111-114"
---

## Statement

Let $`R`$, $`C`$ and $`\iota`$ be finite index sets, and let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions. Let $`T=(\sigma,\gamma,\gamma',v)`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',\iota)`$, let $`T^{\mathrm{swap}}`$ be the [swapped dual pair](../definitions/grh_fock_dual_pair_swap.md), and let $`\rho_{T^{\mathrm{swap}}}`$ be its [row oscillator action](../definitions/grh_osc_rows.md) on $`P=\mathbb C[X_i\mid i\in\iota]`$. Let $`\eta_T`$ be the [sign function of the variables](../definitions/grh_fock_dual_pair_eta.md) of $`T`$, and let $`A_i`$ and $`L_i`$ be the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators on $`P`$ for the signs $`\eta_T`$. Then for all $`a,b\in C`$,

```math
\rho_{T^{\mathrm{swap}}}(E_{ab})=s_{ab}\Bigl(-\sum_{r\in R}L_{v(r,a)}\circ A_{v(r,b)}\Bigr)+\gamma'\,\delta_{ab}\mathrm{id}_P,
\qquad
s_{ab}=\begin{cases}1,&\varepsilon'(a)=\varepsilon'(b),\\ \sigma,&\varepsilon'(a)\ne\varepsilon'(b),\end{cases}
```

where $`\delta_{ab}`$ is the Kronecker delta and $`s_{ab}`$, $`\gamma'`$ act through their images in $`\mathbb C`$.

## Proof

By the definition of the [swapped pair](../definitions/grh_fock_dual_pair_swap.md), $`T^{\mathrm{swap}}=(-\sigma,\gamma',\gamma,v\circ\tau)`$ has row signs $`\varepsilon'`$, overall sign $`-\sigma`$, diagonal shift $`\gamma'`$, and the variable of the pair $`(c,r)`$ is $`v(r,c)`$. Write $`\widetilde\eta`$ for the [sign function of the variables](../definitions/grh_fock_dual_pair_eta.md) of $`T^{\mathrm{swap}}`$, and $`\widetilde R_i`$, $`\widetilde L_i`$ for the raising and lowering operators for the signs $`\widetilde\eta`$. The definition of the [row oscillator action](../definitions/grh_osc_rows.md), applied to $`T^{\mathrm{swap}}`$, gives

```math
\rho_{T^{\mathrm{swap}}}(E_{ab})=\widetilde s_{ab}\sum_{r\in R}\widetilde R_{v(r,a)}\circ\widetilde L_{v(r,b)}+\gamma'\,\delta_{ab}\mathrm{id}_P,
```

where $`\widetilde s_{ab}=1`$ if $`\varepsilon'(a)=\varepsilon'(b)`$ and $`\widetilde s_{ab}=-\sigma`$ otherwise.

For every variable, $`\widetilde\eta(v(r,c))=(-\sigma)\varepsilon'(c)\varepsilon(r)=-\eta_T(v(r,c))`$, and $`v`$ is surjective, so $`\widetilde\eta=-\eta_T`$. Comparing the definitions of the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators in the two cases $`\eta_T(i)=\pm1`$ gives $`\widetilde R_i=-\eta_T(i)L_i`$ and $`\widetilde L_i=\eta_T(i)R_i`$: if $`\eta_T(i)=1`$, then $`\widetilde R_i=-\partial_i=-L_i`$ and $`\widetilde L_i=X_i\cdot{}=R_i`$; if $`\eta_T(i)=-1`$, then $`\widetilde R_i=X_i\cdot{}=L_i`$ and $`\widetilde L_i=\partial_i=-R_i`$. Since $`\sigma^2=\varepsilon(r)^2=1`$, each summand becomes

```math
\widetilde R_{v(r,a)}\circ\widetilde L_{v(r,b)}=-\eta_T(v(r,a))\,\eta_T(v(r,b))\,L_{v(r,a)}\circ R_{v(r,b)}=-\varepsilon'(a)\varepsilon'(b)\,L_{v(r,a)}\circ R_{v(r,b)}.
```

The coefficient $`\widetilde s_{ab}\cdot\varepsilon'(a)\varepsilon'(b)`$ does not depend on $`r`$. It equals $`1=s_{ab}`$ when $`\varepsilon'(a)=\varepsilon'(b)`$, and $`(-\sigma)(-1)=\sigma=s_{ab}`$ otherwise. Substituting gives the stated formula.

## Formalization

```lean
/-- In the column action (row action of the swap of T), E_ab acts by −s·Σ_r B_(r,a) A_(r,b) +
γ'δ_ab, with A, B the operators `raiseOp`, `lowerOp` for the signs of the
variables, s = 1 if ε'_a = ε'_b, else σ. -/
lemma swap_oscRows_E a b : T.swap.oscRows.E a b = (ite (ε' a = ε' b) 1 T.σ : ℂ) • -∑ r,
  lowerOp T.η (T.varEquiv (r, a)) * raiseOp T.η (T.varEquiv (r, b)) + ite (a = b) ↑T.γ' 0
```
