---
type: definition
title: "Semicharacter on finite adelic vectors"
status: draft
depends_on: [grh_std_lattice_psi0, grh_trace_one_adele, grh_std_lattice_half, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.semichar"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "70-70"
  statement_hash: "98abee536c3c"
  proof_hash: "9f2758867a78"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set and let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$. Write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the corresponding entries of the Weil datum, and put $`c_0=(1-j^{-1})/2`$. Write $`\overline{u}`$ for the involution on finite adeles induced by CM conjugation on $`E`$. In the formula below, elements of $`E`$ are viewed as finite adeles through the diagonal embedding, and $`\alpha`$ is viewed as its underlying adele.

We write $`\mathrm{sc}\colon (\mathbb A_{E,f})^I\to\mathbb C`$ for the semicharacter on finite adelic vectors, defined by

```math
\mathrm{sc}(x)=\psi_f\!\left(c_0\,\frac12\,j\alpha\overline{\alpha}\sum_{i\in I}\overline{x_i}x_i\right).
```

Here $`\psi_f`$ is the standard additive character of the finite adeles, viewed as complex-valued. For $`u\in\mathbb A_{E,f}`$ its value is $`\exp(2\pi\mathrm{i}\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ such that $`u-a`$ is integral at every finite place. If $`I`$ is empty, the sum is zero and $`\mathrm{sc}(x)=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L70-L70)

```lean
/-- For a finite adelic vector x, the complex number sc(x) = ψ_f(½c₀ȷαᾱ x*x). -/
def semichar (x : ι → _) := psi₀ E (traceOneAdele * half * star x ⬝ᵥ x)
```
