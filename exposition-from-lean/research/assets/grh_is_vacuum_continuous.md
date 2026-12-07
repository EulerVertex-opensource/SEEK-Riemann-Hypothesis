---
type: lemma
title: "Continuity of functions in the vacuum model"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_is_vacuum, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.continuous"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "77-78"
  statement_hash: "a225d98062f8"
  proof_hash: "02590dc3abb1"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$, given by a jointly continuous function $`\beta\colon W\times W\to\mathbb C`$ that is multiplicative in each variable with respect to addition on $`W`$ and satisfies $`\beta(x,x)=1`$ and $`|\beta(x,y)|=1`$ for all $`x,y\in W`$.

Let $`\mu`$ be a measure on $`W`$, and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous and $`\mu`$-integrable, satisfies $`e(0)=1`$, and has $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$. For every $`y\in W`$ and every $`x\in W`$, it satisfies

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e(x-(z+y))\,d\mu(z)=e(y)e(x).
```

If $`v\colon W\to\mathbb C`$ is $`\mu`$-integrable and satisfies

```math
\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)=v(x)
\qquad\text{for every }x\in W,
```

then $`v`$ is continuous.

## Proof

We first show that $`|e(t)|\le 1`$ for every $`t\in W`$. For every $`z\in W`$, multiplicativity of $`\beta`$ in its second variable gives $`\beta(z,0)=\beta(z,0+0)=\beta(z,0)^2`$, and since $`|\beta(z,0)|=1`$ we have $`\beta(z,0)\neq 0`$, hence $`\beta(z,0)=1`$. Evaluating the vacuum identity at $`y=x=0`$, using $`\beta(z,0)=1`$, evenness $`e(-z)=e(z)`$, real-valuedness $`\overline{e(z)}=e(z)`$ (so $`e(z)^2=e(z)\overline{e(z)}=|e(z)|^2`$), and $`e(0)=1`$, yields

```math
\int_W |e(z)|^2\,d\mu(z)=1.
```

Since the inclusion $`\mathbb R\hookrightarrow\mathbb C`$ preserves integrability and commutes with the Bochner integral, this equality holds for the real-valued integrand $`|e|^2`$ as well; because the integral is nonzero, $`|e|^2`$ is $`\mu`$-integrable by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Now fix $`t\in W`$ and evaluate the vacuum identity at $`y=x=t`$:

```math
\int_W e(z)\,\beta(z,t)\,\beta(z+t,t)\,e(t-(z+t))\,d\mu(z)=e(t)^2.
```

The integrand $`g_t(z)=e(z)\,\beta(z,t)\,\beta(z+t,t)\,e(t-(z+t))`$ is continuous on $`W`$ (as $`e`$ and $`\beta`$ are continuous and the group operations on $`W`$ are continuous), hence Borel measurable and strongly measurable because $`W`$ carries its Borel $`\sigma`$-algebra and $`\mathbb C`$ is second countable. Since $`t-(z+t)=-z`$, $`e(-z)=e(z)`$, and $`|\beta|=1`$, we have $`|g_t(z)|=|e(z)|^2`$ for every $`z\in W`$; as $`|e|^2`$ is $`\mu`$-integrable, so is $`g_t`$. The triangle inequality for the Bochner integral therefore gives

```math
|e(t)|^2=|e(t)^2|=\left|\int_W g_t(z)\,d\mu(z)\right|\le\int_W |g_t(z)|\,d\mu(z)=\int_W |e(z)|^2\,d\mu(z)=1,
```

whence $`|e(t)|\le 1`$.

By hypothesis, $`v(x)=\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)`$ for every $`x\in W`$. For each $`x\in W`$, the map $`y\mapsto\beta(y,x)\,e(x-y)`$ is continuous and hence Borel measurable (and strongly measurable since $`\mathbb C`$ is second countable), so $`y\mapsto v(y)\,\beta(y,x)\,e(x-y)`$ is $`\mu`$-a.e. strongly measurable because $`v`$ is $`\mu`$-integrable. For each $`y\in W`$, the integrand $`x\mapsto v(y)\,\beta(y,x)\,e(x-y)`$ is continuous in $`x`$, since $`\beta`$ is jointly continuous, $`e`$ is continuous, and subtraction on $`W`$ is continuous. Moreover, for all $`x,y\in W`$ we have $`|v(y)\,\beta(y,x)\,e(x-y)|=|v(y)|\,|e(x-y)|\le |v(y)|`$ because $`|\beta|=1`$ and $`|e|\le 1`$, and $`|v|`$ is $`\mu`$-integrable since $`v`$ is $`\mu`$-integrable. Because $`W`$ is second countable (hence first countable), continuity of $`v`$ is equivalent to sequential continuity, which follows immediately from the dominated convergence theorem.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L77-L78)

```lean
@[fun_prop] lemma continuous : Continuous v := v.2.elim (continuous_of_dominated (he.rec
  (by fun_prop)) (by simp [he.norm_le_one]) ·.norm (.of_forall (he.rec (by fun_prop))) |>.congr)
```
