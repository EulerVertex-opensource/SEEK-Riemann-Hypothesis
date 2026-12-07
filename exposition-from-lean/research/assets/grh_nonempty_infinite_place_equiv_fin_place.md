---
type: lemma
title: "Bijection between infinite places and finite places containing both a and p"
status: draft
source:
  kind: note
depends_on: [grh_star_mem_iff, grh_smul_ne_star, grh_exists_nat_cast_mem, grh_frob_iff_eq_frob_elem_pow, grh_frob_elem_eq_one]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_e, grh_parameters_phi, grh_fin_place, grh_gal_of_place_int, grh_gal_of_place, grh_to_cyclo_field]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.nonempty_infinitePlace_equiv_finPlace"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "178-183"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`s\in\mathbb N`$. Write $`N_1=N_1(P,s)`$ for the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$, $`E=E(P,s)`$ for the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K(P)=\mathbb Q(i\sqrt d)`$, and $`\Phi=\Phi(P,s)`$ for its [set of infinite places](../definitions/grh_parameters_phi.md). Let $`p`$ be a prime number with $`p\equiv 1\pmod{N_1d}`$, and let $`a\in\mathcal O_E`$ be such that there is $`c\in\mathbb N`$ with $`\gcd(p,c)=1`$ and $`a\bar a=pc`$ in $`\mathcal O_E`$, where $`\bar a`$ is the complex conjugate of $`a`$. Then there exists a bijection from $`\Phi`$ onto the set of finite places $`w`$ of $`E`$ whose prime ideal contains both $`a`$ and the image of $`p`$ in $`\mathcal O_E`$.

## Proof

By [existence of a finite place above a rational prime](grh_exists_nat_cast_mem.md), applied to the number field $`E`$ and the prime $`p`$, fix a place $`w`$ with $`p\in\mathfrak p_w`$. Under the [isomorphism](../definitions/grh_gal_of_place.md) $`v\mapsto\sigma_v`$ from $`\Phi`$ to $`\mathrm{Gal}(E/K)`$, where $`K=K(P)`$, the ideal of $`v\cdot q`$ is the inverse image of $`\mathfrak p_q`$ under the [action](../definitions/grh_gal_of_place_int.md) of $`\sigma_v`$ on integers. The places $`v\cdot q`$ and $`\overline q`$ contain $`p`$ whenever $`q`$ does, since the maps defining them fix $`p`$. For a place $`q`$ containing $`p`$, [the dichotomy](grh_star_mem_iff.md) for $`a`$ and $`\bar a`$ together with the description of the conjugate place gives $`a\in\mathfrak p_{\overline q}\iff\bar a\in\mathfrak p_q\iff a\notin\mathfrak p_q`$. So exactly one of $`q`$ and $`\overline q`$ contains $`a`$. Define $`F(v)`$ to be the member of $`\{v\cdot w,\overline{v\cdot w}\}`$ that contains $`a`$; it contains $`a`$ and $`p`$.

Injectivity: suppose $`F(u)=F(v)`$, and put $`U=u\cdot w`$ and $`t=u^{-1}v`$, so that $`v\cdot w=t\cdot U`$. Since conjugation of places is an involution and $`F(u)\in\{U,\overline U\}`$, $`F(v)\in\{v\cdot w,\overline{v\cdot w}\}`$, we get $`t\cdot U\in\{U,\overline U\}`$, and $`t\cdot U\ne\overline U`$ by [the fact](grh_smul_ne_star.md) that $`\Phi`$ does not map a place above $`p`$ to its conjugate. Thus $`t\cdot U=U`$, so $`\sigma_t`$ induces an automorphism of the finite residue field $`\mathcal O_E/\mathfrak p_U`$. This field has characteristic $`p`$ since $`U`$ lies above $`p`$, so the induced automorphism is $`x\mapsto x^{p^n}`$ for some $`n\geq 0`$. The congruence $`p\equiv1\pmod{N_1d}`$ implies $`p\nmid N_1d`$, since otherwise $`p\mid p-1`$. Applying the [characterization of Frobenius powers](grh_frob_iff_eq_frob_elem_pow.md) to the residue map with the identity automorphism and sign $`+1`$ gives $`(t,1)=\mathrm{Frob}_p^n`$. By [triviality of the Frobenius pair](grh_frob_elem_eq_one.md) under the same congruence, $`t=1`$, hence $`u=v`$.

For surjectivity, let $`q`$ contain $`a`$ and $`p`$. Both $`\mathfrak p_q`$ and $`\mathfrak p_w`$ contract to $`(p)`$ in $`\mathbb Z`$, since $`(p)`$ is maximal. The [cyclotomic embedding](../definitions/grh_to_cyclo_field.md) identifies $`E`$ with a subfield of the abelian Galois extension $`\mathbb Q(\zeta_{N_1d})/\mathbb Q`$, so $`E/\mathbb Q`$ is Galois. By transitivity on primes above $`(p)`$, there is $`g\in\mathrm{Gal}(E/\mathbb Q)`$ with $`g^{-1}(\mathfrak p_w)=\mathfrak p_q`$. Its restriction to the imaginary quadratic field $`K`$ is either the identity or conjugation. In the first case $`g=\sigma_v`$ for some $`v\in\Phi`$, so $`q=v\cdot w`$. In the second case $`g\circ\iota`$ fixes $`K`$, where $`\iota`$ is complex conjugation on $`E`$. Thus $`g=\sigma_v\circ\iota`$ for some $`v\in\Phi`$, and taking inverse images gives $`q=\overline{v\cdot w}`$. Since $`q`$ contains $`a`$, it is the member of this pair selected by $`F`$, so $`F(v)=q`$. Thus $`F`$ is the required bijection.

## Formalization

```lean
/-- Let p ≡ 1 mod N₁d be prime and a ∈ O_E with aā = pc, c a natural number prime to p. Then the
infinite places of E are in bijection with the finite places containing both a and p. -/
lemma nonempty_infinitePlace_equiv_finPlace : Nonempty (P.Φ s ≃ {w : FinPlace _ // a ∈ w.1 ∧
  ↑p ∈ w.1})
```
