---
type: definition
title: "The trace-one element of the Weil data"
status: draft
depends_on: [grh_splitting_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeilData.traceOne"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "56-56"
  statement_hash: "8181f752c508"
  proof_hash: "eb0e0b695e66"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a CM type, meaning a choice of complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w`$. Assume $`E`$ is equipped with Weil data $`\mathcal W`$. These include the requirement that $`E`$ contains a primitive $`5040`$th root of unity, and a [splitting character](grh_splitting_char.md) $`\upsilon`$, a continuous unitary character of the ideles of $`E`$ that is trivial on $`E^\times`$. The character satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ for every idele $`x`$ and equals $`\prod_w x_w/|x_w|`$, over the infinite places, whenever the finite component of $`x`$ is a unit of the ring of integral finite adeles.

The remaining Weil data consist of an element $`\jmath\in E`$ with $`\bar\jmath=-\jmath`$ and $`\mathrm{Im}\Phi_w(\jmath)>0`$ at every infinite place $`w`$, and a finite idele $`\alpha\in\mathbb A_{E,f}^\times`$. At every finite place $`w`$, the local valuation $`v`$ of the $`w`$-component of $`\jmath\alpha\bar\alpha`$ is $`\mathrm{exp}(m_w)`$, where $`m_w`$ is the multiplicity of the prime ideal for $`w`$ in the different ideal over $`\mathbb Z`$, and $`\mathrm{exp}`$ is the multiplicative value-group notation used by the valuation. The data also require $`(1-\jmath^{-1})/2`$ to be integral over $`\mathbb Z`$ and the value of the finite part of $`\upsilon`$ on the local idele of the chosen uniformizer at $`w`$ to be $`-1`$ whenever $`\bar w=w`$.

Using the $`\jmath`$ supplied by these data, we write $`\tau_{\mathcal W}\in E`$ for the trace-one element

```math
\tau_{\mathcal W}=\frac{1-\jmath^{-1}}{2}.
```

Both inversion and division are taken in $`E`$, with the convention $`0^{-1}=0`$. The denominator is nonzero because $`E`$ is a number field.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L56-L56)

```lean
/-- The element c₀ = (1 − ȷ⁻¹)/2 of E, ȷ from the Weil data; it is an algebraic integer with c₀
+ c̄₀ = 1. -/
def traceOne : E := (1 - j⁻¹) / 2
```
