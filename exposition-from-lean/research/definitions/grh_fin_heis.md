---
type: definition
title: "Heisenberg datum on finite adelic vectors"
status: draft
depends_on: [grh_heisenberg_2, grh_std_lattice_psi0, grh_std_lattice_half, grh_trace_one_adele, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.finHeis"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "80-82"
  statement_hash: "76fa1fb90fa1"
  proof_hash: "9eb193dea9cd"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ be a finite index set, possibly empty. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles and equip $`W=A^\iota`$ with pointwise addition and the product topology. Write $`\bar a`$ for the involution on $`A`$ induced by CM conjugation on $`E`$. Let $`j\in E`$ and $`\alpha\in A^\times`$ be the corresponding elements of the Weil datum. In the formula below, $`j`$ and $`\tfrac12`$ are mapped diagonally from $`E`$ into $`A`$, and $`\alpha`$ is viewed as an element of $`A`$.

We write $`\mathsf H_f`$ for the [Heisenberg datum](grh_heisenberg_2.md) on $`W`$ given by the complex-valued function $`\beta:W\times W\to\mathbb C`$,

```math
\beta(x,y)=\psi_f\!\left(\frac12 j\alpha\bar\alpha\sum_{i\in\iota}\overline{y_i}\,x_i\right).
```

Here $`\psi_f:A\to S^1\subset\mathbb C`$ is the standard additive character of the finite adeles. For $`u\in A`$, its value is $`\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ such that $`u-a`$ is integral at every finite place. The sum over an empty index set is zero.

It is required that $`\beta`$ is multiplicative in each additive argument, so for all $`x,x',y,y'\in W`$,

```math
\beta(x+x',y)=\beta(x,y)\beta(x',y),\qquad
\beta(x,y+y')=\beta(x,y)\beta(x,y').
```

It is also required that $`\beta(x,x)=1`$ for every $`x\in W`$, that $`|\beta(x,y)|=1`$ for every $`x,y\in W`$, and that $`(x,y)\mapsto\beta(x,y)`$ is jointly continuous on $`W\times W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L80-L82)

```lean
/-- The Heisenberg datum on finite adelic vectors indexed by ι with bicharacter β(x,y) =
ψ_f(½ȷαᾱ y*x). -/
def finHeis : Heisenberg (ι → 𝔸f E) := by refine ⟨fun x y ↦ psi₀ E (half * star y ⬝ᵥ x), ?_, ?_,
  fun x ↦ (psi₀ E).2 ▸ psi₀_congr (traceOneAdele * half * star x ⬝ᵥ x) (zero_mem
  _) ?_, ?_, by fun_prop⟩ <;> simp [mul_add, map_add_eq_mul, half, ← star_dotProduct, ← add_mul]
```
