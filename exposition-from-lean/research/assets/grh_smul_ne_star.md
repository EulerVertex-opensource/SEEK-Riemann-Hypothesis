---
type: lemma
title: "No relative Galois element sends a place above a prime congruent to one to its complex conjugate"
status: draft
source:
  kind: note
depends_on: [grh_frob_elem_eq_one]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_e, grh_parameters_phi, grh_gal_of_place, grh_gal_of_place_int]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.smul_ne_star"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "151-152"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`s\in\mathbb N`$, and let $`p`$ be a prime number. Write $`N_1=N_1(P,s)`$ for the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$, $`E=E(P,s)`$ for the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K(P)`$, and $`\Phi=\Phi(P,s)`$ for its [set of infinite places](../definitions/grh_parameters_phi.md), identified with $`\mathrm{Gal}(E/K(P))`$ by the [isomorphism](../definitions/grh_gal_of_place.md) $`v\mapsto\sigma_v`$. The group $`\Phi`$ acts on the finite places of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$, by $`v\cdot w=\sigma_v^{-1}(w)`$, the inverse image under the [restriction](../definitions/grh_gal_of_place_int.md) of $`\sigma_v`$ to $`\mathcal O_E`$. Let $`v\in\Phi`$ and let $`w`$ be a finite place of $`E`$. If $`p\equiv 1\pmod{N_1d}`$ and the image of $`p`$ in $`\mathcal O_E`$ lies in $`w`$, then

```math
v\cdot w\ne\overline w,
```

where $`\overline w`$ is the inverse image of $`w`$ under complex conjugation on $`\mathcal O_E`$.

## Proof

Since $`16\mid N_0\mid 2(d+1)`$, we have $`d\equiv3\pmod4`$, so $`K(P)=\mathbb Q(i\sqrt d)`$ is contained in $`\mathbb Q(\zeta_d)`$ (by the quadratic Gauss sum, as in the Gauss sum embedding), and therefore $`E=K(P)(\zeta_{N_1})\subseteq\mathbb Q(\zeta_{N_1d})`$. The prime $`p\equiv1\pmod{N_1d}`$ splits completely in $`\mathbb Q(\zeta_{N_1d})`$, hence in $`E`$. So the decomposition group of $`w`$ in the abelian group $`\mathrm{Gal}(E/\mathbb Q)`$ is trivial: an automorphism mapping $`w`$ to itself is the identity.

Let $`c`$ be complex conjugation on $`E`$, so that $`\overline w=c^{-1}(w)`$. Suppose $`\sigma_v^{-1}(w)=c^{-1}(w)`$. Then $`c\,\sigma_v^{-1}`$ maps $`w`$ to itself, so $`c=\sigma_v\in\mathrm{Gal}(E/K(P))`$. This is impossible, since $`c`$ restricts to the nontrivial automorphism of the imaginary quadratic field $`K(P)`$. Hence $`v\cdot w\ne\overline w`$.

## Formalization

```lean
/-- If w is a place of E above a prime p ≡ 1 mod N₁d, then no element of Φ = Gal(E/K) sends w to
its complex conjugate w̄. -/
lemma smul_ne_star : v • w ≠ star
  w
```
