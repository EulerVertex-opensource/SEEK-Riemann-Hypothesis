---
type: lemma
title: "Integrating a finite linear combination against a common factor"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_rapid_of_level, grh_space_quot_measure, grh_is_cutoff, grh_principal_level, grh_rapid_functions, grh_space_2, grh_space_gamma, grh_space_height, grh_space_is_rapid, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "integral_mul_sum_const_mul"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "99-102"
  statement_hash: "3fa1562d1e9b"
  proof_hash: "c4d3cde98010"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite set and $`s\colon n\to\mathbb Z^\times`$ a choice of signs. Let $`V=(J,x_0)`$ be an adelic Gram point for the standard form determined by $`E`$, $`n`$ and $`s`$ ([Definition A.120](../definitions/grh_space_2.md)), with $`J`$ an $`n\times n`$ matrix over $`E`$ and $`x_0`$ an invertible adelic matrix such that $`x_0^*Jx_0`$, using the adelic image of $`J`$, is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Write $`G=G(E,s)=G_\infty\times G_f`$ for the corresponding adelic unitary group, with one copy of $`U(\mathrm{diag}(s))`$ per infinite place and with $`G_f`$ the finite adelic unitary group of the identity matrix. Let $`\Gamma_V`$ be the image of the rational unitary group of $`J`$ under conjugation by $`x_0^{-1}`$. Write $`\mu_V`$ for the measure on $`G`$ obtained by weighting Haar measure by the chosen cutoff for counting measure on $`\Gamma_V`$.

Let $`a\in\mathcal O_E`$, let $`I`$ be a finite index set, and let $`F\colon G\to\mathbb C`$, $`(f_i\colon G\to\mathbb C)_{i\in I}`$ and $`(c_i\in\mathbb C)_{i\in I}`$ be given. Suppose that for every $`i\in I`$ the pointwise product $`H_i=Ff_i`$ belongs to $`R^{\mathrm{lev}}(V,a)`$. This means that $`H_i`$ is continuous, left $`\Gamma_V`$-invariant, and invariant under right multiplication by $`(1,k)`$ for every $`k`$ in some open subgroup of $`G_f`$ and for every $`k`$ in the principal congruence subgroup $`K(a)`$. Here $`K(a)`$ consists of the $`k\in G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ whose entries in $`k-1`$ lie in $`a\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. The product $`H_i`$ also has rapid decay, meaning that for every $`B\in\mathbb N`$ there exists $`C\in\mathbb R`$ such that $`|H_i(x)|\,\mathrm{ht}_V(x)^B\le C`$ for every $`x\in G`$, where $`\mathrm{ht}_V`$ is the height function associated with $`V`$. Then

```math
\int_G F(x)\left(\sum_{i\in I}c_i f_i(x)\right)\,d\mu_V(x)
=\sum_{i\in I}c_i\int_G F(x)f_i(x)\,d\mu_V(x).
```

## Proof

The cutoff-weighted measure $`\mu_V`$ is the quotient measure of [Definition A.155](../definitions/grh_space_quot_measure.md). The *finite-volume result* applies to the given $`E,n,s,V`$, including when $`n=\varnothing`$, and gives $`\mu_V(G)<\infty`$. Weighting the product Haar measure leaves its measurable structure intact, so $`\mu_V`$ is defined on the Borel $`\sigma`$-algebra of $`G`$ with its product topology (see *Complex vector space of adelic automorphic forms of type $`e`$*).

For each $`i\in I`$, put $`H_i=Ff_i`$. [Definition A.247](../definitions/grh_rapid_of_level.md) with parameters $`V,a`$ puts $`H_i`$ in $`\mathcal A^{\mathrm{rd}}(V)`$. The continuous, invariant, rapidly decaying functions form a complex subspace, so their span has the same properties (see *Subrepresentation of rapidly decreasing automorphic functions*). In particular, $`H_i`$ is continuous and has rapid decay. Taking $`B=0`$ in the decay bound of *Rapid Decay with Respect to the Adelic Height* gives $`|H_i(x)|\le C_i`$ for every $`x\in G`$, since $`\mathrm{ht}_V(x)^0=1`$.

Continuity makes $`H_i`$ Borel measurable, and separability of $`\mathbb C`$ gives strong measurability. Moreover,

```math
\int_G |H_i(x)|\,d\mu_V(x)\le C_i\mu_V(G)<\infty.
```

Thus $`H_i`$ is integrable, and constant multiplication makes $`c_iH_i`$ integrable as well.

For every $`x\in G`$, distributivity and commutativity give

```math
F(x)\left(\sum_{i\in I}c_i f_i(x)\right)=\sum_{i\in I}c_iH_i(x).
```

This is a finite sum of integrable functions. Linearity and scalar homogeneity of the complex integral give

```math
\begin{aligned}
\int_G F(x)\left(\sum_{i\in I}c_i f_i(x)\right)\,d\mu_V(x)
&=\sum_{i\in I}c_i\int_G H_i(x)\,d\mu_V(x)\\
&=\sum_{i\in I}c_i\int_G F(x)f_i(x)\,d\mu_V(x).
\end{aligned}
```

When $`I=\varnothing`$, both sides are zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L99-L102)

```lean
lemma integral_mul_sum_const_mul (h : ∀ i, F * f i ∈ rapidOfLevel V a) : ∫ x, F x * ∑ i,
  c i * f i x ∂V.quotMeasure = ∑ i, c i * ∫ x, F x * f i x ∂V.quotMeasure := by
  simpa [mul_sum, mul_left_comm, ← integral_const_mul] using
              integral_finsetSum _ fun i _ ↦ ((h i).1.2.integrable (h i).1.1.1).const_mul _
```
