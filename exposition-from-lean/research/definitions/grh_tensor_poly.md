---
type: definition
title: "Tensor polynomial map for an auxiliary pair"
status: draft
depends_on: [grh_weyl_index, grh_letter_poly, grh_aux_pair_2, grh_is_conj_apart, grh_has_weight, grh_is_std_tableau_set, grh_to_poly, grh_weyl_gram, grh_nabla_combination, grh_fock_letters]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.tensorPoly"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "119-121"
  statement_hash: "f556bae32af0"
  proof_hash: "f948ea83a332"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type that chooses, for each infinite place, a complex embedding inducing that place. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Its data and conditions are as follows.

- Two finite index sets, one for the chosen places and one for the twist places, each with a family of finite places of $`E`$. It is required that the combined family on the disjoint union be [conjugate-apart](grh_is_conj_apart.md). Write $`S_O`$ for the range of that family.
- A sign function $`s=\varepsilon_O\colon r\to\mathbb Z^\times=\{1,-1\}`$ and a space $`W`$ given by an $`r\times r`$ matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_r(\mathbb A_E)`$. The matrix $`x^*Jx`$, with $`J`$ viewed adelically and $`x^*`$ the conjugate transpose, equals the standard form with diagonal entries $`s(a)`$ at every infinite place and the identity matrix at every finite place.
- An injection $`r\hookrightarrow n`$, an order function $`\mathrm{ord}_O\colon r\to\mathbb N`$, and the condition $`|r|<|n|`$.
- Column multiplicity functions $`k^+_O,k^-_O\colon V_E^\infty\times\mathbb N\to\mathbb N`$.
- A continuous circle-valued character $`\mu`$ of the norm-one adeles of $`E`$, trivial on the norm-one elements from $`E`$, together with a weight $`\mathrm{wt}_O\colon V_E^\infty\to\mathbb Z`$ and a complex-valued multiplicative character $`\psi_w`$ of the residue field at each finite place $`w`$. It is required that $`\mu`$ have [weight](grh_has_weight.md) $`\mathrm{wt}_O`$ and tame residue characters $`\psi`$: $`\{w\mid\psi_w\ne 1\}`$ is finite and every norm-one adele $`u`$ with integral finite part satisfies

  $`\displaystyle \mu(u)=\left(\prod_{\tau\in V_E^\infty}u_\tau^{\mathrm{wt}_O(\tau)}\right)\prod_w^{\mathrm f}\psi_w(\mathrm{red}_w(u)).`$

  Here $`\mathrm{red}_w(u)`$ is the reduction at $`w`$ of the integral finite part of $`u`$. The second product is the finitary product over finite places. It multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ otherwise. The pair also requires $`\psi_w=1`$ for every $`w\notin S_O`$.

For a column multiplicity function $`\kappa\colon V_E^\infty\times\mathbb N\to\mathbb N`$, let $`I_{n,\kappa}`$ be the [set of families of chosen standard fillings](grh_weyl_index.md). An element of $`I_{n,\kappa}`$ chooses at each $`\tau\in V_E^\infty`$ a filling from a fixed chosen finite set that is a [standard tableau set](grh_is_std_tableau_set.md) with row set $`n`$ and multiplicities $`\kappa(\tau,\cdot)`$. A filling assigns an ordered $`h`$-tuple of elements of $`n`$ to each of the $`\kappa(\tau,h)`$ columns of height $`h`$, for every $`0\le h<|n|`$. Set $`I_+=I_{n,k^+_O}`$ and $`I_-=I_{n,k^-_O}`$. For $`p\in I_{n,\kappa}`$, let $`\delta_p\colon I_{n,\kappa}\to\mathbb C`$ take value $`1`$ at $`p`$ and $`0`$ elsewhere.

For $`c\in\{1,-1\}`$, let $`\mathrm{poly}^{s,c}_\kappa`$ be the [letter substitution map](grh_letter_poly.md) with sign function $`s`$ and order function $`\mathrm{ord}_O`$. On an input $`v\colon I_{n,\kappa}\to\mathbb C`$, it first forms the [polynomial](grh_to_poly.md) $`\mathrm{poly}_\kappa(v)`$ in variables $`Y_{\tau,i,h}`$ indexed by $`V_E^\infty\times n\times\mathbb N`$. This polynomial is $`\sum_{j\in I_{n,\kappa}}(G_{n,\kappa} v)_j b_j`$, where $`G_{n,\kappa}`$ is the [Weyl Gram matrix](grh_weyl_gram.md) with its integer entries viewed in $`\mathbb C`$, and $`b_j`$ are the basis minor products used in the [linear combination of indexed products of minors](grh_nabla_combination.md). It then applies the [Fock letters substitution](grh_fock_letters.md), the $`\mathbb C`$-algebra map given by
```math
Y_{\tau,i,h}\longmapsto\sum_{\substack{a\in r\mid s(a)=c,\ \mathrm{ord}_O(a)=h}}X_{\tau,i,a}.
```

We write $`P^{\otimes}_O`$ for the tensor polynomial map of $`O`$, the $`\mathbb C`$-linear map from the space of all functions $`I_+\times I_-\to\mathbb C`$ to the polynomial ring $`\mathbb C[X_{\tau,i,a}\mid(\tau,i,a)\in V_E^\infty\times n\times r]`$ given by
```math
P^{\otimes}_O(\xi)=\sum_{(p,q)\in I_+\times I_-}\xi(p,q)\,\mathrm{poly}^{s,1}_{k^+_O}(\delta_p)\,\mathrm{poly}^{s,-1}_{k^-_O}(\delta_q).
```
Every empty sum in these formulas has value $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L119-L121)

```lean
/-- The linear map from V_{k⁺} ⊗ V_{k⁻} (functions on pairs of indices) to polynomials sending a
⊗ b to the product of their Fock polynomials in the positive, resp. negative, variables. -/
def tensorPoly := Fintype.linearCombination ℂ fun p : WeylIndex n _ × WeylIndex n _ ↦
  letterPoly O.signs O.ord 1 O.colsPlus (Pi.single p.1 1) * letterPoly O.signs O.ord (-1)
  O.colsMinus (Pi.single p.2 1)
```
