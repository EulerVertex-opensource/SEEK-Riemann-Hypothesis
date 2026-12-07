---
type: definition
title: "The complex reproducing subspace associated with a vacuum"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.modelSubmodule"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "29-31"
  statement_hash: "8c873856659e"
  proof_hash: "2663d7e6830f"
---

## Statement

Let $`W`$ be a second-countable topological abelian group, written additively and equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$. Its data consist of a jointly continuous map $`\beta=\beta_H\colon W\times W\to\mathbb C`$ satisfying, for all $`a,a',b,b'\in W`$,

```math
\begin{aligned}
\beta(a+a',b)&=\beta(a,b)\beta(a',b),\\
\beta(a,b+b')&=\beta(a,b)\beta(a,b'),\\
\beta(a,a)&=1,\\
|\beta(a,b)|&=1.
\end{aligned}
```

Let $`\mu`$ be a measure on $`W`$ and let $`e\colon W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. This means that $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, and for every $`x\in W`$ one has $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$. The vacuum also satisfies, for every $`y\in W`$ and then every $`x\in W`$,

```math
\int_W e(z)\Bigl(\beta(z,y)\bigl(\beta(z+y,x)e(x-(z+y))\bigr)\Bigr)\,d\mu(z)=e(y)e(x).
```

We write $`\mathcal S(H)`$ (with $`\mu`$ and $`e`$ understood) for the reproducing subspace: the complex subspace of the vector space of all functions $`W\to\mathbb C`$ with underlying set

```math
\left\{v\colon W\to\mathbb C\ \middle|\ v\text{ is }\mu\text{-integrable and }\forall x\in W,\quad \int_W v(y)\bigl(\beta(y,x)e(x-y)\bigr)\,d\mu(y)=v(x)\right\}.
```

The equality is pointwise at every $`x`$. For each $`\mu`$-integrable $`v`$ and each $`x\in W`$, [the integrand in this formula](../assets/grh_integrable_mul_kernel.md) is $`\mu`$-integrable, so the formula uses its complex-valued Bochner integral. The set contains the zero function and is closed under pointwise addition and pointwise multiplication by any complex scalar.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L29-L31)

```lean
/-- The complex subspace of integrable functions v on W satisfying the reproducing identity v(x)
= ∫ v(y) β(y,x) e(x−y) dμ(y) for every x. -/
def IsVacuum.modelSubmodule : Submodule ℂ (W → ℂ) := by
  use! {v | Integrable v μ ∧ ∀ x, ∫ y, v y * (H.β y x * e (x - y)) ∂μ = v x} <;> simp_all
    [add_mul, integrable_mul_kernel, mul_assoc, Integrable.smul]
```
