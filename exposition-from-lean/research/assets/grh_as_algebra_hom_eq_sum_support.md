---
type: lemma
title: "The group algebra action as a sum over coefficient support"
status: draft
source:
  kind: note
  location: "Appendix A, item A.199 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "asAlgebraHom_eq_sum_support"
  module: "Lib.Shimura.HeckeTower.GroupRingOperators"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/HeckeTower/GroupRingOperators.lean"
  lines: "23-24"
---

## Statement

Let $`G`$ be a group, let $`k`$ be a commutative ring, and let $`W`$ be an additive commutative group equipped with a $`k`$-module structure. For every $`a\in k[G]`$ and every representation $`\pi:G\to\mathrm{End}_k(W)`$ (a monoid homomorphism),

```math
\pi^{\mathrm{alg}}(a)=\sum_{g\in\mathrm{supp}(c_a)}c_a(g)\,\pi(g)
```

as an equality in $`\mathrm{End}_k(W)`$. Here $`c_a:G\to k`$ is the finitely supported coefficient function of $`a`$, its support is $`\{g\in G:c_a(g)\ne0\}`$, and $`\pi^{\mathrm{alg}}:k[G]\to\mathrm{End}_k(W)`$ is the unique $`k`$-algebra homomorphism extending $`\pi`$, which sends the basis element of $`k[G]`$ at each $`g\in G`$ to $`\pi(g)`$. Each summand denotes scalar multiplication of a $`k`$-linear endomorphism.

## Proof

For each $`g\in G`$, let $`\delta_g\in k[G]`$ denote the group-algebra basis element whose coefficient function $`c_{\delta_g}:G\to k`$ takes the value $`1`$ at $`g`$ and $`0`$ at every $`h\in G\setminus\{g\}`$. By definition, $`\pi^{\mathrm{alg}}:k[G]\to\mathrm{End}_k(W)`$ is the unique $`k`$-algebra homomorphism sending $`\delta_g`$ to $`\pi(g)`$ for every $`g\in G`$. Let $`S=\mathrm{supp}(c_a)=\{g\in G:c_a(g)\ne0\}`$, which is a finite subset of $`G`$ because $`c_a`$ is finitely supported.

We first expand $`a`$ in terms of the basis elements $`\delta_g`$:

```math
a=\sum_{g\in S}c_a(g)\,\delta_g.
```

Indeed, elements of $`k[G]`$ are determined by their coefficient functions on $`G`$, with addition and $`k`$-scalar multiplication acting pointwise on coefficients. For any $`h\in G`$, the coefficient of the finite sum $`\sum_{g\in S}c_a(g)\,\delta_g`$ at $`h`$ is

```math
\sum_{g\in S}c_a(g)\,c_{\delta_g}(h).
```

Since $`c_{\delta_g}(h)=1`$ for $`g=h`$ and $`c_{\delta_g}(h)=0`$ for $`g\ne h`$, this sum equals $`c_a(h)\cdot 1=c_a(h)`$ if $`h\in S`$, and equals $`0=c_a(h)`$ if $`h\notin S`$ (by definition of $`S=\mathrm{supp}(c_a)`$). Thus both sides have the same coefficient function on $`G`$, establishing the expansion of $`a`$.

Because $`\pi^{\mathrm{alg}}:k[G]\to\mathrm{End}_k(W)`$ is a $`k`$-algebra homomorphism—in particular, a $`k`$-linear map—it preserves finite sums (including the empty sum) and $`k`$-scalar multiples. Applying $`\pi^{\mathrm{alg}}`$ to the expansion of $`a`$ and substituting $`\pi^{\mathrm{alg}}(\delta_g)=\pi(g)`$ for each $`g\in S`$, we obtain

```math
\pi^{\mathrm{alg}}(a)=\pi^{\mathrm{alg}}\!\left(\sum_{g\in S}c_a(g)\,\delta_g\right)=\sum_{g\in S}c_a(g)\,\pi^{\mathrm{alg}}(\delta_g)=\sum_{g\in\mathrm{supp}(c_a)}c_a(g)\,\pi(g).
```

In particular, when $`S=\varnothing`$, we have $`a=0`$ and both sides equal the zero endomorphism in $`\mathrm{End}_k(W)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/HeckeTower/GroupRingOperators.lean#L23-L24)

```lean
lemma asAlgebraHom_eq_sum_support (π : Representation k G W) :
    π.asAlgebraHom a = ∑ g ∈ a.coeff.support, a.coeff g • π g := rfl
```
