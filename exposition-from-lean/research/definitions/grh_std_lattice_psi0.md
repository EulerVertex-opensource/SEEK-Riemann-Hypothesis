---
type: definition
title: "The complex-valued additive character attached to the Weil data"
status: draft
depends_on: [lib_standard_additive_character_adeles, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.psi₀"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "22-22"
  statement_hash: "a690490b7ef5"
  proof_hash: "9275b5c31bc8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a CM type, given by a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_{E,f}`$ for its finite adele ring, $`\iota\colon E\to\mathbb A_{E,f}`$ for the diagonal map, and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Write $`\bar{\quad}`$ for CM conjugation and its induced involutions on places, adeles, and ideles.

Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. It includes the hypothesis that $`E`$ contains a primitive $`5040`$th root of unity and a splitting character $`\upsilon`$, a continuous unitary character of the ideles trivial on $`E^\times`$. For every idele $`x`$ it satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. If the finite part of $`x`$ belongs to $`\widehat{\mathcal O}_E^\times`$, its value is $`\prod_{w\mid\infty}x_w/|x_w|`$. At the local idele of the chosen uniformizer at each finite place $`w=\bar w`$, its value is $`-1`$. The Weil datum also specifies $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At each finite place $`w`$, the multiplicative valuation of the $`w`$-component of $`\iota(j)\alpha\bar\alpha`$ is the multiplicity of the prime ideal of $`w`$ in the different ideal of $`E/\mathbb Q`$, written multiplicatively in the value group.

We write $`\psi_0\colon\mathbb A_{E,f}\to\mathbb C`$ for the additive character attached to the Weil datum, with $`\psi_0(0)=1`$ and $`\psi_0(u+v)=\psi_0(u)\psi_0(v)`$. Its value at every $`u\in\mathbb A_{E,f}`$ is

```math
\psi_0(u)=\psi_f\!\left(\iota(j)\alpha\bar\alpha\,u\right),
```

where the unit $`\alpha`$ is viewed as a finite adele and the value of $`\psi_f`$ on the complex unit circle is included in $`\mathbb C`$. For $`x\in\mathbb A_{E,f}`$, the [standard character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_f`$ is given by $`\psi_f(x)=\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ such that $`x-\iota(a)\in\widehat{\mathcal O}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L22-L22)

```lean
/-- The complex-valued additive character u ↦ ψ_f(ȷαᾱu) of the finite adeles of E, with ȷ and α
from the Weil data. -/
def psi₀ := coeHom.compAddChar ((ψf E).mulShift (algebraMap E _ j * α.1 * star α.1))
```
