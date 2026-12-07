---
type: definition
title: "Pairing kernels with twisted equivariance and uniform integral bounds"
status: draft
depends_on: [grh_upper_pairing, grh_simple_root_sum, grh_upper_measure, grh_is_near, grh_place_2, grh_split_gram, grh_level_2, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.IsPairingKernel"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "248-255"
  statement_hash: "c57ac7c90775"
  proof_hash: "22e55dd03962"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Write $`\psi\colon(A,+)\to\mathbb C^\times`$ for the continuous unitary additive character of $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs and middle index set $`\kappa\sqcup\{z\}`$, and let $`T`$ be a matrix over $`A`$ indexed by that middle set. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, formed by adjoining the $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)=\{u\in\mathrm{GL}(A):u^*J_Tu=J_T\}`$ on the full basis indexed by $`\mathfrak s`$. Fix $`m,j\in\mathbb N`$, a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, a kernel $`k\colon G\times G\to\mathbb C`$, and $`w\in G`$. Denote the unit of $`F`$ by $`a_F\in A^\times`$ and the box of $`F`$ by $`B_{\mathrm{box}}\subseteq G`$.

Let $`H_j`$ consist of the elements of $`G`$ fixing each basis vector whose floor is less than $`j`$. The floors of $`e_{a+1}`$ and $`e^*_{a+1}`$ are $`a`$ for $`0\le a<\varrho`$, the floor of $`z`$ is $`\varrho`$, and the other middle basis vectors have floor $`\varrho+1`$. The [index level](grh_fi_level.md) $`d`$ is $`a`$ on the first summand, $`\varrho`$ on the middle summand, and $`2\varrho-a`$ on the last summand, using the zero-based index $`a`$ in each outer summand. The subgroup $`\mathcal N_{<\ell}`$ consists of the elements of $`G`$ that are block upper triangular with identity diagonal blocks for the index levels obtained from $`d`$ by assigning level $`\varrho`$ to every index of floor at least $`\ell`$. Write $`Q_\ell`$ for the subgroup unitriangular on the first $`\ell`$ frame vectors. Its elements are the matrices in $`G`$ whose $`(p,q)`$ entry equals $`\delta_{pq}`$ whenever $`d(q)\le d(p)`$ and either $`\max\{\mathrm{floor}(q),d(q)\}<\ell`$ or $`\varrho+1<\ell`$. An element $`g\in G`$ is [near](grh_is_near.md) at $`\ell`$ if there is a $`\xi\in Q_\ell`$ with $`\xi g\in B_{\mathrm{box}}`$.

For the frame $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$, let $`\sigma_T(u)=\sum_{r=1}^{\varrho}u_{f_r,f_{r+1}}`$ be the [sum of the superdiagonal frame entries](grh_simple_root_sum.md), with the empty sum equal to zero. Let $`\theta_{\ge\ell}`$ be the [upper measure](grh_upper_measure.md) of $`F`$, the convolution of the floor measures $`\theta_l`$ in descending order from $`\varrho+1`$ through $`\ell`$, with $`\theta_{\ge\ell}=\delta_1`$ for $`\ell>\varrho+1`$. Define the [averaged kernel](grh_upper_pairing.md) by

```math
(\mathrm{av}_{\ge\ell}k)(g,y)=\int_G k(xg,xy)\,d\theta_{\ge\ell}(x).
```

This is the Bochner integral, with the convention that it is zero when the integrand is not integrable.

We say that $`k`$ is a pairing kernel for $`(j,w)`$ if the following five conditions hold.

1. The map $`(g,y)\mapsto k(g,y)`$ is jointly measurable on $`G\times G`$.
2. For every $`\ell\in\mathbb N`$, all $`n,n'\in\mathcal N_{<\ell}`$, and all $`g,y\in G`$,

   $`\displaystyle (\mathrm{av}_{\ge\ell+1}k)(ng,n'y)=\psi\!\left(a_F^{-1}\bigl[\sigma_T(wn'w^{-1})-\sigma_T(n)\bigr]\right)(\mathrm{av}_{\ge\ell+1}k)(g,y),`$

   where $`a_F^{-1}`$ in the character argument is the inverse unit viewed in $`A`$.
3. For every $`s\in H_j`$, one has $`wsw^{-1}=s`$.
4. For every $`\ell\in\mathbb N`$, there exists $`c\in[0,\infty]`$ with $`c<\infty`$ such that for all $`g,y\in G`$,

   $`\displaystyle \int_G \|k(xg,xy)\|_{\mathrm e}\,d\theta_{\ge\ell}(x)\le c.`$

   Here the norm is viewed in the extended nonnegative reals and the integral is the nonnegative Lebesgue integral.
5. For every $`\ell\in\mathbb N`$ and all $`g,y\in G`$, if $`(\mathrm{av}_{\ge\ell}k)(g,y)\ne0`$, then $`g`$ is near at $`\ell`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L248-L255)

```lean
/-- A measurable kernel k twisted by w commuting with H_j: its averages k_l (`Level.upperPairing`)
converge boundedly, satisfy k_{l+1}(nx, n'y) = ψ((fw(wn'w⁻¹) − fw(n))/g) k_{l+1}(x, y) on
𝒩_{<l}, fw being `simpleRootSum`, and vanish unless x is near at l. -/
structure IsPairingKernel where
  measurable : Measurable ↿k
  law {l n n'} : n ∈ unipotentBelow l → n' ∈ unipotentBelow l → ∀ g y,
    F.upperPairing (l + 1) k (n * g) (n' * y) =
    ψ (F.g⁻¹.1 * (simpleRootSum (w * n' * w⁻¹) - simpleRootSum n)) * F.upperPairing (l + 1) k g y
  conj_eq_self : ∀ s ∈ GT j, w * s * w⁻¹ = s
  exists_lintegral_le l : ∃ c < ∞, ∀ g y, ∫⁻ x, ‖k (x * g) (x * y)‖ₑ ∂F.upperMeasure l ≤ c
  isNear_of_upperPairing_ne_zero : ∀ {l g y}, F.upperPairing l k g y ≠ 0 → F.IsNear l g
```
