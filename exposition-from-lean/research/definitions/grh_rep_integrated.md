---
type: definition
title: "Integrated form of a Heisenberg representation on the vacuum model"
status: draft
depends_on: [grh_kernel_integral, grh_is_vacuum_model, grh_heisenberg_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.Rep.integrated"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "176-176"
  statement_hash: "905852d74f04"
  proof_hash: "a4f066948d49"
uses_definitions: []
---

## Statement

Let $`W`$ be a second-countable topological abelian group, written additively, with its Borel measurable structure. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous function $`\beta\colon W\times W\to\mathbb C`$ that is multiplicative in each variable with respect to addition in $`W`$, satisfies $`|\beta(x,y)|=1`$ for all $`x,y\in W`$, and satisfies $`\beta(x,x)=1`$ for every $`x\in W`$.

Let $`\mu`$ be a measure on $`W`$ and let $`e\colon W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. This means that $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, and $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$. For every $`y\in W`$ and every $`x\in W`$, it also satisfies

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

Write $`M=\mathcal S(H)`$ for the [vacuum model](grh_is_vacuum_model.md) associated with $`H`$, $`\mu`$, and $`e`$. Its elements are the $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying the pointwise identity

```math
v(x)=\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)\qquad\text{for every }x\in W.
```

The space $`M`$ has pointwise complex vector space operations and norm $`\|v\|_M=\int_W |v(y)|\,d\mu(y)`$.

Let $`X`$ be a complex normed space and let $`R`$ be a [representation](grh_heisenberg_rep.md) of $`H`$ on $`X`$. Its operator family $`\rho\colon W\to\mathcal L_{\mathbb C}(X,X)`$ takes values in the space of bounded complex-linear maps with the operator norm. It satisfies $`\rho(x)(\rho(y)f)=\beta(x,y)\,\rho(x+y)f`$ and $`\|\rho(x)f\|=\|f\|`$ for all $`x,y\in W`$ and $`f\in X`$, and the evaluation map $`(x,f)\mapsto\rho(x)f`$ is jointly continuous. The definition allows any $`\mu`$ and $`X`$ satisfying the stated hypotheses.

We write $`I_R`$ for the integrated form of $`R`$, the bounded complex-linear map $`M\to\mathcal L_{\mathbb C}(X,X)`$ defined for every $`v\in M`$ and every $`f\in X`$ by

```math
\bigl(I_R(v)\bigr)(f)=\int_W v(y)\,\rho(y)f\,d\mu(y).
```

Here $`v(y)`$ acts by complex scalar multiplication, and the integral is the Bochner integral with values in $`X`$. By definition, $`I_R`$ is the [kernel integral](grh_kernel_integral.md) $`I^\sigma_K`$ with $`\sigma`$ the identity endomorphism of $`\mathbb C`$ and $`K=\rho`$. Joint continuity gives continuity of $`y\mapsto\rho(y)f`$ for each $`f`$, and norm preservation gives the required contraction bound. The resulting bilinear evaluation satisfies $`\|\bigl(I_R(v)\bigr)(f)\|\leq\|v\|_M\|f\|`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L176-L176)

```lean
/-- For a Heisenberg representation R on a Banach space X, the bounded bilinear map (v, f) ↦ ∫
v(y) R(y)f dμ(y), v in the reproducing space, f in X. -/
def Rep.integrated := he.kernelIntegral (.id _) R.ρ (by fun_prop) (by simp)
```
