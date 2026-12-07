---
type: definition
title: "Bessel functions of a unit frequency at a place"
status: draft
depends_on: [grh_is_bounded_measurable, grh_simple_root_sum, grh_place_2, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.IsBessel"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "40-41"
  statement_hash: "14d8d84faf99"
  proof_hash: "6e2fef359ed9"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Write $`\psi\colon A\to\mathbb C`$ for the unitary additive character of $`P`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. On the full index set, ordered in three blocks $`(e_1,\ldots,e_\varrho)`$, $`\kappa\sqcup\{z\}`$, and $`(e_1^*,\ldots,e_\varrho^*)`$, put
```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix},\qquad G_T=\{g\text{ invertible over }A:g^*J_Tg=J_T\},
```
where $`g^*`$ is the conjugate transpose. Let $`\mathsf U`$ be the [block unitriangular subgroup](grh_bessel_u.md) of $`G_T`$, consisting of block upper triangular matrices with identity diagonal blocks for the natural-number levels $`i`$ on the first copy of $`\{0,\ldots,\varrho-1\}`$, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last copy of $`\{0,\ldots,\varrho-1\}`$, using zero-based indices $`i\in\{0,\ldots,\varrho-1\}`$ in both copies. Write $`(f_0,\ldots,f_\varrho)=(e_1,\ldots,e_\varrho,z)`$ and let $`\sigma_T`$ be the [sum of the superdiagonal entries on this frame](grh_simple_root_sum.md),
```math
\sigma_T(u)=\sum_{a=0}^{\varrho-1}u_{f_a,f_{a+1}},
```
with the empty sum equal to $`0`$ when $`\varrho=0`$.

Let $`I`$ be a finite index set, let $`W\colon G_T\to\mathbb C^I`$ be a function, with the Euclidean norm on the target, and let $`\eta\in A^\times`$ be a unit. We say that $`W`$ is a Bessel function of frequency $`\eta`$ if the following three conditions hold. The function $`W`$ is strongly measurable with respect to the measurable structure on $`G_T`$. There exists a real constant $`C`$ such that $`\|W(y)\|_2\le C`$ for every $`y\in G_T`$. (Together, these two conditions say that $`W`$ is [boundedly strongly measurable](grh_is_bounded_measurable.md).) For every $`u\in\mathsf U`$ and every $`x\in G_T`$,
```math
W(ux)=\psi\bigl(\eta\,\sigma_T(u)\bigr)\,W(x),
```
where $`\eta`$ is viewed as an element of $`A`$ in the argument of $`\psi`$, and the right-hand side uses complex scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L40-L41)

```lean
/-- W is a Bessel function of frequency η: bounded, measurable, with W(ux) = ψ(η σ(u))W(x) for u
in 𝖴, σ the superdiagonal sum of the frame block. -/
structure Place.IsBessel (η : Aˣ) : Prop extends IsBoundedMeasurable W where
  law : ∀ u ∈ T.besselU, ∀ x, W (u * x) = ψ (η * simpleRootSum u) • W x
```
