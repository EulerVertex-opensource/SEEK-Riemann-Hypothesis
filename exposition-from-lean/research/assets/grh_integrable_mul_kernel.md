---
type: lemma
title: "Multiplication by the vacuum kernel preserves integrability"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_2, grh_heisenberg_is_vacuum]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.integrable_mul_kernel"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "24-25"
---

## Statement

Let $`W`$ be a second-countable topological abelian group, written additively, with its Borel $`\sigma`$-algebra. Let $`H`$ be a [Heisenberg structure](../definitions/grh_heisenberg_2.md) on $`W`$ with bicharacter $`\beta_H\colon W\times W\to\mathbb C`$, let $`\mu`$ be a measure on $`W`$, and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. For every $`x\in W`$ and every $`\mu`$-integrable function $`f\colon W\to\mathbb C`$, the function

```math
y\longmapsto f(y)\bigl(\beta_H(y,x)\,e(x-y)\bigr)
```

is $`\mu`$-integrable.

## Proof

First, $`|e(x)|\le1`$ for every $`x\in W`$. Indeed, the twisted convolution identity of the [vacuum](../definitions/grh_heisenberg_is_vacuum.md) at $`y=x=0`$ reads $`\int_W e(z)e(-z)\,d\mu(z)=1`$, using $`\beta_H(z,0)=1`$; since the value is not zero, the integrand is integrable, and as $`e`$ is even and real-valued this says $`\int_W|e|^2\,d\mu=1`$. At $`y=x`$ the identity gives, using $`|\beta_H|=1`$ and evenness,

```math
|e(x)|^2=\Bigl|\int_W e(z)\beta_H(z,x)\beta_H(z+x,x)e(-z)\,d\mu(z)\Bigr|\le\int_W|e(z)|^2\,d\mu(z)=1.
```

Now fix $`x`$ and an integrable $`f`$. The function $`k_x(y)=\beta_H(y,x)e(x-y)`$ is continuous, since $`\beta_H`$ is jointly continuous and $`e`$ is continuous, hence Borel measurable, and $`|k_x(y)|=|e(x-y)|\le1`$. So $`fk_x`$ is almost everywhere strongly measurable and $`|f(y)k_x(y)|\le|f(y)|`$, which gives integrability by domination.

## Formalization

```lean
lemma IsVacuum.integrable_mul_kernel x {f} : Integrable f μ → Integrable (fun y ↦
  f y * (H.β y x * e (x - y))) μ
```
