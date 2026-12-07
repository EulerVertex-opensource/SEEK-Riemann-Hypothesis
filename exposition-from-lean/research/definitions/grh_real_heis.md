---
type: definition
title: "Heisenberg datum on a complex coordinate space with prescribed signs"
status: draft
depends_on: [grh_heisenberg_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realHeis"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "24-27"
  statement_hash: "2da8f9e5a85a"
  proof_hash: "6ae5824ad284"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ assign a sign $`\varepsilon_j\in\{1,-1\}`$ to each index. Put $`W=\mathbb C^\iota`$ with coordinatewise addition and the product topology. Let $`J_\varepsilon=\mathrm{diag}(\varepsilon_j)_{j\in\iota}`$ be the diagonal matrix of signs, with its entries viewed in $`\mathbb C`$. We write $`\mathrm{Heis}_\varepsilon`$ for the [Heisenberg structure](grh_heisenberg_2.md) on $`W`$ whose bicharacter $`\beta=\beta_{\mathrm{Heis}_\varepsilon}\colon W\times W\to\mathbb C`$ is given by

```math
\beta(x,y)=\exp\!\left(\frac{y^*J_\varepsilon x-x^*J_\varepsilon y}{2}\right)
=\exp\!\left(i\,\mathrm{Im}\sum_{j\in\iota}\overline{y_j}\,\varepsilon_j x_j\right),
```

where $`y^*`$ and $`x^*`$ denote conjugate transposes and $`i`$ is the imaginary unit. As a Heisenberg structure, it is required that $`\beta(x+x',y)=\beta(x,y)\beta(x',y)`$ for all $`x,x',y\in W`$, that $`\beta(x,y+y')=\beta(x,y)\beta(x,y')`$ for all $`x,y,y'\in W`$, that $`\beta(x,x)=1`$ for every $`x\in W`$, that $`|\beta(x,y)|=1`$ for all $`x,y\in W`$, and that $`(x,y)\mapsto\beta(x,y)`$ is jointly continuous on $`W\times W`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L24-L27)

```lean
/-- For signs ε, the Heisenberg datum on ℂ^ι given by the continuous unit-modulus bicharacter
β(x,y) = exp((y*εx − x*εy)/2) = exp(i Im y*εx). -/
def realHeis : Heisenberg (ι → ℂ) := by
  use fun x y ↦ ((star y ⬝ᵥ signMatrix ε *ᵥ x - star x ⬝ᵥ signMatrix ε *ᵥ y) / 2).exp
  repeat simp [← Complex.exp_add] <;> grind
  simp [signMatrix, dotProduct]; grind; fun_prop
```
