---
type: definition
title: "Joint highest vector for a Fock dual pair"
status: draft
depends_on: [grh_fock_dual_pair_swap, grh_is_harmonic, grh_osc_rows, grh_fock_dual_pair, grh_hc_param_2, grh_gl_op, grh_var_sign, grh_fock_dual_pair_eta]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "FockDualPair.IsJointHighest"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "104-105"
  statement_hash: "07efae66ab49"
  proof_hash: "f775eeb98a84"
uses_definitions: []
---

## Statement

A polynomial $`\Phi`$ is a joint highest weight vector of weights $`(\nu,\nu')`$ for the dual pair $`T`$ and parameters $`(l,l')`$ if it is nonzero, is harmonic for both $`T`$ and $`T^{\mathrm{swap}}`$, and is a $`K`$-highest vector of weight $`\nu`$ for the row module and of weight $`\nu'`$ for the swapped (column) module.

**Scope.** $`R,C,\iota`$ are finite sets. $`\varepsilon:R\to\mathbb{Z}^\times`$, $`\varepsilon':C\to\mathbb{Z}^\times`$. $`T`$ is a [Fock dual pair](grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon')`$ with variables indexed by $`\iota`$, with sign $`\sigma\in\mathbb{Z}^\times`$, constants $`\gamma,\gamma'`$, and bijection $`v_T:R\times C\to\iota`$. $`l`$ is a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$, $`l'`$ is one for $`\varepsilon'`$, $`\Phi\in\mathbb{C}[x_i]_{i\in\iota}`$, $`\nu:R\to\mathbb{Z}`$, $`\nu':C\to\mathbb{Z}`$.

**Definition.** We say that $`\Phi`$ is a joint highest weight vector of weights $`(\nu,\nu')`$ if the following five conditions hold, in this order:

```math
\Phi\ne0,\quad \Phi\ \text{is }{K}\text{-highest of weight }{\nu'}\text{ for }{l'}\text{ in}\ \rho_{T^{\mathrm{swap}}},\quad \Phi\ \text{is harmonic for}\ T,\quad \Phi\ \text{is }{K}\text{-highest of weight }{\nu}\text{ for }{l}\text{ in}\ \rho_T,\quad \Phi\ \text{is harmonic for}\ T^{\mathrm{swap}}.
```

For a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$ and a parameter $`l`$, a vector $`x`$ is $`K`$-highest of weight $`\nu`$ for $`l`$ if

```math
\big(\forall a,\ \rho(E_{aa})\,x=\nu_a x\big)\ \text{ and }\ x\ \text{is compact primitive for}\ l,
```

where compact primitive for $`l`$ with sign family $`s`$ means that $`\rho(E_{ab})x=0`$ for all indices $`a,b`$ with $`s(a)=s(b)`$ and $`l_b< l_a`$. For the row action take $`s=\varepsilon`$ and parameter $`l`$. For the swapped action take $`s=\varepsilon'`$ and parameter $`l'`$. The polynomial $`\Phi`$ is [harmonic](grh_is_harmonic.md) for $`T`$ if

```math
\forall a,b\in R,\ \forall c\in C,\ \varepsilon_a\ne\varepsilon_b\Rightarrow \partial_{v_T(a,c)}\big(\partial_{v_T(b,c)}\Phi\big)=0.
```

The [swapped pair](grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}=(-\sigma,\gamma',\gamma,v_{T^{\mathrm{swap}}})`$, with $`v_{T^{\mathrm{swap}}}(c,r)=v_T(r,c)`$, is a dual pair on $`(C,R)`$ with $`\varepsilon,\varepsilon'`$ exchanged. Hence

```math
\Phi\ \text{is harmonic for}\ T^{\mathrm{swap}} \iff \forall a,b\in C,\ \forall c\in R,\ \varepsilon'_a\ne\varepsilon'_b\Rightarrow \partial_{v_T(c,a)}\big(\partial_{v_T(c,b)}\Phi\big)=0.
```

The [row oscillator action](grh_osc_rows.md) $`\rho_T`$ is the $`\mathfrak{gl}_R(\mathbb C)`$-module structure on $`\mathbb{C}[x_i]_{i\in\iota}`$ whose matrix-indexed operators are

```math
U_{ab}=\big(\text{if }\varepsilon_a=\varepsilon_b\text{ then }1\text{ else }\sigma\big)\sum_{c}A_{v_T(a,c)}\circ B_{v_T(b,c)}+\delta_{ab}\gamma,
```

where $`A_i`$ and $`B_i`$ denote the raising and lowering operators, respectively, as in the row oscillator action, for the [variable signs](grh_var_sign.md) of $`T`$. The [composition](grh_gl_op.md) $`A_i\circ B_j`$ applies the lowering operator first. The action $`\rho_{T^{\mathrm{swap}}}`$ is the same construction for the dual pair $`T^{\mathrm{swap}}`$, using $`-\sigma`$, $`\gamma'`$ and the index map $`(c,r)\mapsto v_T(r,c)`$. It is a $`\mathfrak{gl}_C(\mathbb C)`$-module structure.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L104-L105)

```lean
def IsJointHighest ν ν' := Φ ≠ 0 ∧ l'.IsKHighest T.swap.oscRows ν' Φ ∧ T.IsHarmonic Φ ∧
  l.IsKHighest T.oscRows ν Φ ∧ T.swap.IsHarmonic Φ
```
