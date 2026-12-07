---
type: lemma
title: "The norm of a finite place is a prime power with exponent equal to the Frobenius order"
status: draft
source:
  kind: note
depends_on: [grh_frob_iff_eq_frob_elem_pow]
uses_definitions: [grh_parameters_n1, grh_frob_elem, grh_gal_of_place_int, grh_place_of_int, grh_gal_of_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.q_eq_pow"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "88-91"
  statement_hash: "6c720588e086"
  proof_hash: "b8dee9ef389d"
---

## Statement

Let $`P`$ be a parameter record with $`N_0,d\in\mathbb N`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, let $`p\in\mathbb N`$ be prime, and let $`w`$ be a finite place of $`E=E(P,s)`$. Here $`E`$ is the cyclotomic field of order $`N_1=N_1(P,s)`$ over $`\mathbb Q(i\sqrt d)`$, with $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ and $`\lfloor\log_3 0\rfloor`$ read as $`0`$. Write $`\mathfrak w`$ for the nonzero prime ideal of $`\mathcal O_E`$ corresponding to $`w`$, and $`q_w=\#(\mathcal O_E/\mathfrak w)`$ for its absolute norm. Let $`F=\mathrm{Frob}_p`$ be the [Frobenius pair](../definitions/grh_frob_elem.md) at $`p`$ at level $`s`$. This is the pair $`(\mathrm{cyc}^{-1}(\chi_d(p)p),\chi_d(p))`$ in the multiplicative monoid $`\Phi_P(s)\times\mathbb Z`$, where $`\Phi_P(s)`$ is the group of infinite places identified with $`\mathrm{Gal}(E/\mathbb Q(i\sqrt d))`$, $`\chi_d(p)`$ is the Legendre symbol modulo $`d`$, and $`\mathrm{cyc}^{-1}(\nu)`$ is the [infinite place attached to the integer](../definitions/grh_place_of_int.md) $`\nu`$: the place indexed by the residue class of $`\nu`$ modulo $`N_1`$ when that class is a unit, and the identity place otherwise. If the image of $`p`$ in $`\mathcal O_E`$ lies in $`\mathfrak w`$ and $`p\nmid N_1d`$, then

```math
q_w=p^{\mathrm{ord}(F)},
```

where $`\mathrm{ord}(F)`$ is its multiplicative order (with $`\mathrm{ord}(F)=0`$ if $`F`$ has infinite order).

## Proof

Put $`k=\mathcal O_E/\mathfrak w`$ and let $`\pi:\mathcal O_E\to k`$ be the quotient map. The ring of integers is a Dedekind domain, so its nonzero prime ideal $`\mathfrak w`$ is maximal and $`k`$ is a field. Since $`p\in\mathfrak w`$, the characteristic of the quotient at a finite place gives $`\mathrm{char}(k)=p`$. By the residue-field cardinality and Frobenius divisibility criterion, there is an $`f\in\mathbb N`$ with $`q_w=p^f`$ such that for every $`n\in\mathbb N`$,

```math
f\mid n\quad\Longleftrightarrow\quad \pi(x)^{p^n}=\pi(x)\text{ for every }x\in\mathcal O_E.
```

For each such $`n`$, apply [the characterization of powers of the Frobenius element](grh_frob_iff_eq_frob_elem_pow.md) with target domain $`k`$, ring homomorphism $`\pi`$, place $`v=1`$, ring automorphism $`c=\mathrm{id}_{\mathcal O_E}`$, and sign $`e=1`$. These choices satisfy the identity branch of its hypothesis on $`(c,e)`$, and the required nondivisibility is $`p\nmid N_1d`$. The [isomorphism](../definitions/grh_gal_of_place.md) $`v\mapsto\sigma_v`$ from infinite places to the Galois group sends $`v=1`$ to the identity automorphism, so the [action](../definitions/grh_gal_of_place_int.md) $`\sigma_v`$ on $`\mathcal O_E`$ at $`v=1`$ fixes every $`x\in\mathcal O_E`$. The criterion therefore identifies the condition $`\pi(x)^{p^n}=\pi(x)`$ for every $`x`$ with $`F^n=(1,1)`$.

The latter condition is equivalent to $`\mathrm{ord}(F)\mid n`$. Thus $`f\mid n`$ if and only if $`\mathrm{ord}(F)\mid n`$ for every natural number $`n`$. Taking $`n=f`$ and then $`n=\mathrm{ord}(F)`$ gives divisibility in both directions, so $`f=\mathrm{ord}(F)`$ by antisymmetry of divisibility on $`\mathbb N`$. Substituting into $`q_w=p^f`$ proves the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L88-L91)

```lean
/-- For a place w of E above a prime p ∤ N₁d, the norm of w is p^o, with o the order of the
Frobenius element `Parameters.frobElem` at p. -/
lemma q_eq_pow (hw : ↑p ∈ w.1) (hc : ¬p ∣ P.N₁ s * P.d) : w.q = p ^ orderOf (P.frobElem s p) := by
  obtain ⟨_, ⟨⟩⟩ := w.charP_quotient hw, w.exists_q_eq_pow hw
  simp [*, galOfPlaceInt, p.pow_right_inj Fact.out, ← Nat.dvd_right_iff_eq, eq_comm,
    -frobElem, orderOf_dvd_iff_pow_eq_one, ← frob_iff_eq_frobElem_pow (Ideal.Quotient.mk w.1)]
```
