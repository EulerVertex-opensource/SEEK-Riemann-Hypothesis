---
type: definition
title: "Finite adelic multiplier on the unitary group"
status: draft
depends_on: [grh_gl_multiplier, grh_weil_data, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finMultiplier"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "169-169"
  statement_hash: "31771cfbd9ee"
  proof_hash: "a07bcfb41c59"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ as specified below, and let $`\iota`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. The finite adelic unitary group $`G_f(E,\iota)`$ consists of the matrices $`g_0\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ satisfying $`g_0^*g_0=I`$, where $`*`$ is conjugate transpose for the involution induced by CM conjugation.

For $`g\in G_f(E,\iota)`$, let $`g_0`$ be its underlying invertible matrix. Let $`u_{g_0}\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ be the [chosen saturating matrix](grh_saturating_elem.md) for $`g_0`$. Both $`u_{g_0}`$ and $`g_0u_{g_0}`$ have entries in $`\widehat{\mathcal O}_E`$, and there exist matrices $`L,M`$ with entries in $`\widehat{\mathcal O}_E`$ such that $`u_{g_0}^{-1}=L+Mg_0`$. If $`\widetilde{x}`$ denotes a finite idele $`x`$ extended by $`1`$ at every infinite place, then we write $`\Delta_f(g)`$ for the finite adelic multiplier, the complex number

```math
\Delta_f(g)=\Delta_{\mathrm{GL}}(g_0)=\chi_f(\det u_{g_0})=\upsilon(\widetilde{\det u_{g_0}})\,|\widetilde{\det u_{g_0}}|_{\mathbb A}^{-1/2}.
```

Here $`\Delta_{\mathrm{GL}}`$ is the [finite adelic multiplier of an invertible matrix](grh_gl_multiplier.md), $`\chi_f`$ is the norm-normalized character of the finite ideles, and $`|\cdot|_{\mathbb A}`$ is the idelic norm. The Weil datum requires that $`E`$ contain a primitive $`5040`$th root of unity. It specifies a continuous unitary Hecke character $`\upsilon`$ on the ideles of $`E`$, trivial on the diagonally embedded $`E^\times`$, with $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ for every idele $`x`$. Whenever the finite component of $`x`$ lies in $`\widehat{\mathcal O}_E^\times`$, the value $`\upsilon(x)`$ is $`\prod_{w\mid\infty}x_w/|x_w|`$. For every finite place fixed by CM conjugation, $`\upsilon`$ takes the value $`-1`$ on the idele with the chosen local uniformizer at that place and $`1`$ elsewhere.

The Weil datum also specifies $`j\in E`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. It specifies a finite idele $`\alpha\in\mathbb A_{E,f}^\times`$ satisfying, at every finite place $`w`$,

```math
v_w\bigl((j\alpha\bar\alpha)_w\bigr)=\mathrm{exp}\bigl(\mathrm{mult}_{\mathfrak p_w}(\mathfrak D_{E/\mathbb Q})\bigr).
```

In this formula $`j`$ is embedded diagonally in the finite adeles, $`\mathfrak p_w`$ is the prime ideal corresponding to $`w`$, $`\mathfrak D_{E/\mathbb Q}`$ is the different ideal, and $`\mathrm{exp}(m)`$ is the prime-ideal multiplicity $`m`$ written multiplicatively in the value group of $`v_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L169-L169)

```lean
/-- For g in the finite adelic unitary group, the number Δ_f(g) = `glMultiplier` of its underlying
invertible matrix. -/
def finMultiplier := glMultiplier g.1
```
