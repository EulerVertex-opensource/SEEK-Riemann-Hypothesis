---
type: definition
title: "The finite adele of the trace-one algebraic integer"
status: draft
depends_on: [grh_trace_one, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.traceOneAdele"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "27-27"
  statement_hash: "b5e85f63b42e"
  proof_hash: "f1cc1e1aa580"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$, and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ for the element specified by the Weil datum and $`\bar{\quad}`$ for CM conjugation. We write $`\tau_{\mathcal W}`$ for the finite adele of the [trace-one element](grh_trace_one.md) $`c_0`$:

```math
\tau_{\mathcal W}=\bigl(\iota_w(c_0)\bigr)_{w\text{ finite}}\in\mathbb A_{E,f}=\prod_{w\text{ finite}}' E_w,
\qquad c_0=\frac{1-j^{-1}}{2},
```

where $`\iota_w:E\to E_w`$ is the canonical map to the completion and the restricted product is taken with respect to the local integer rings. The Weil datum requires $`c_0`$ to be integral over $`\mathbb Z`$, so every component lies in its local integer ring. The positivity condition $`\mathrm{Im}\Phi_w(j)>0`$ ensures $`j\ne0`$. The identity $`\bar j=-j`$ gives $`\bar c_0=(1+j^{-1})/2`$, hence $`c_0+\bar c_0=1`$.

The Weil datum comprises the existence in $`E`$ of a primitive $`5040`$th root of unity, the element $`j`$ with the conjugation, positivity, and integrality conditions above, a finite idèle $`\alpha\in\mathbb A_{E,f}^{\times}`$, and a splitting character $`\upsilon`$. The condition on $`\alpha`$ is that at every finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ equals $`\mathrm{exp}(\mathrm{mult}_{\mathfrak p_w}(\mathfrak D_{E/\mathbb Q}))`$, where $`\mathfrak p_w`$ is the prime ideal at $`w`$, $`\mathfrak D_{E/\mathbb Q}`$ is the different, and $`\mathrm{exp}(m)`$ denotes the integer $`m`$ written multiplicatively in the value group. The character $`\upsilon`$ is a continuous unitary character of the idèles, trivial on the diagonal $`E^\times`$. It satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ for every idèle $`x`$, and $`\upsilon(x)=\prod_{w\text{ infinite}}x_w/|x_w|`$ whenever the finite part of $`x`$ is a unit of the product of local integer rings. At each finite place fixed by conjugation, its finite part takes the value $`-1`$ on the local idèle given by the chosen uniformizer.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L27-L27)

```lean
/-- The integer c₀ of the Weil data (c₀ + c̄₀ = 1), viewed as a finite adele of E. -/
def traceOneAdele : 𝔸f E := (WeilData.traceOne : E)
```
