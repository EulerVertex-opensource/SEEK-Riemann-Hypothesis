---
type: definition
title: "Uniform bound on normalized Selmer cocycle length"
status: draft
depends_on: [grh_crude_unit, grh_coeff_ring, grh_selmer_module, grh_places_above_g, grh_crys_rels, grh_data_f, grh_data_2, grh_chosen_group_order, grh_is_lattice_in]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SelmerLengthLe"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "34-38"
  statement_hash: "07230ff112a2"
  proof_hash: "6b8ff0281d07"
uses_definitions: [grh_cyc_char, grh_int_qp_bar, grh_places_dividing]
---

## Statement

Let $`\ell`$ be a prime, let $`P`$ be the fixed parameters, and let $`D`$ be [admissible data](grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$ and $`G=\mathrm{Gal}(\Omega/E)`$, using the embedding of $`E`$ into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ supplied by $`D`$. Let $`n`$ be a finite index set, $`\psi:G\to\overline{\mathbb Q}_\ell`$ a multiplicative monoid homomorphism, and $`R:G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ a group homomorphism. Take any set $`Q`$ of finite places of $`E`$, any $`m\in\mathbb N`$, any $`\gamma\in G`$, and any $`z`$ in the valuation ring $`\mathcal O_{\overline{\mathbb Q}_\ell}`$.

We say that the normalized Selmer length of $`(\psi,R)`$ is bounded at $`(Q,m,\gamma,z)`$ if, for every sufficiently large [coefficient ring](grh_coeff_ring.md) $`O\in\mathrm{Coef}_\ell`$, there exist a monoid homomorphism $`u:G\to\mathrm{Mat}_n(O)`$, a multiplicative monoid homomorphism $`\psi':G\to O`$, and an element $`y\in O`$ satisfying the following conditions. The coefficient rings are the rings of integers of finite Galois extensions of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$, ordered by inclusion. Thus the condition must hold for every such $`O`$ containing some fixed coefficient ring $`O_0`$.

- The image of $`y`$ in $`\overline{\mathbb Q}_\ell`$ is $`z`$.
- The homomorphism $`u`$ is an integral form of $`R`$. There is a single $`A\in\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ such that, for every $`g\in G`$, the entrywise image of $`u(g)`$ in $`\overline{\mathbb Q}_\ell`$ equals $`A^{-1}R(g)A`$.
- For every $`g\in G`$, the image of $`\psi'(g)`$ in $`\overline{\mathbb Q}_\ell`$ equals $`\psi(g)`$.
- With $`\rho=\psi'\otimes u`$, the twist $`\rho(g)=\psi'(g)u(g)`$, one has $`\rho(\gamma)=yI_n`$, the element $`y-1`$ is a unit of $`O`$, and the $`\ell`$-adic cyclotomic character $`\chi_\ell`$ of $`G`$ takes the value $`1`$ at $`\gamma`$.
- The $`O`$-module $`M`$ defined below satisfies

  $`\displaystyle v_\ell(\varpi_O)\,\mathrm{length}_O(M) \;\le\;10\,f\,|n|\,\mathrm{cr}_\ell+\mathrm{cr}_\ell.`$

  Here $`\varpi_O`$ is a uniformizer of $`O`$, $`v_\ell`$ is normalized by $`v_\ell(\ell)=1`$, and the length is taken in the extended nonnegative integers, so the normalized length may be infinite. The number $`f`$ counts the infinite places of $`E`$, and the [crude unit](grh_crude_unit.md) is $`\mathrm{cr}_\ell=v_\ell(\#\mathcal G_{rt})+2^{-\ell}`$. The integer $`\#\mathcal G_{rt}`$ is the [chosen group order](grh_chosen_group_order.md): the product, over the places chosen by $`D`$ above its two level primes $`g_0,g_1`$, of the orders of the general linear groups of rank $`rt`$ over their residue fields, where $`r`$ and $`t=5r`$ are the parameters of $`D`$.

Set $`B=O/\ell^m O`$, the quotient by a principal ideal, and let $`S`$ be the union of the finite places dividing $`\ell`$, the set $`\mathcal P_{g_0g_1}`$ of [finite places above](grh_places_above_g.md) $`g_0`$ or $`g_1`$, and $`Q\cup\overline Q`$, where $`\overline Q`$ is the set of complex conjugates of the places in $`Q`$. The module $`M`$ is the [Selmer module](grh_selmer_module.md) $`\mathrm{Sel}`$ consisting of the locally constant functions $`c:G\to B^n`$ satisfying all of the following conditions.

- For every $`g,h\in G`$, one has $`c(gh)=c(g)+\rho(g)c(h)`$, where the matrices act through $`O\to B`$.
- The function $`c`$ vanishes on the inertia group of every place of $`\Omega`$ lying over a finite place of $`E`$ outside $`S`$.
- For each finite place $`v`$ of $`E`$ above $`\ell`$, let $`H_v`$ be the decomposition group of the chosen place of $`\Omega`$ above $`v`$. For every finitely supported function $`F:H_v\to\mathrm{Mat}_n(O)`$ such that $`\sum_{h\in H_v}F(h)a(h)=0`$ in $`O^n`$ for every $`O^n`$-valued crystalline cocycle $`a`$ of $`H_v`$ for the restricted action of $`\rho`$, one has $`\sum_{h\in H_v}F(h)c(h)=0`$ in $`B^n`$. These are the [crystalline relations](grh_crys_rels.md) $`\mathrm{Rel}_f(\rho)`$.
- One has $`c(\gamma)=0`$.

The exponent $`m`$ is the input to this predicate. At $`m=0`$ the quotient $`B`$ is the zero ring and $`M`$ is the zero module. The other conditions still apply.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L34-L38)

```lean
/-- For all large O: z ∈ O, z − 1 is a unit, and on some lattice in ψR the element γ ∈ ker cyc
acts by z, and the continuous cocycles mod ℓ^m unramified off ℓg₀g₁, Q, Q̄, obeying
`crysRels`, zero at γ, have normalised length ≤ (10fn + 1)·`crudeUnit`, n the
rank. -/
def SelmerLengthLe Q m γ (z : intQpBar ℓ) := ∀ᶠ O : CoeffRing ℓ in .atTop, ∃ u ψ' y, y.1 = ↑z ∧
  IsLatticeIn R u ∧ (∀ g, ψ' g = ψ g) ∧ let ρ := twistRep (.id O) ψ' u; ρ γ = (y : ↑O) • 1 ∧
    IsUnit (y - 1) ∧ cycChar Ω ℓ γ = 1 ∧ O.normLength (Module.length O ↥(selmerModule ρ
    (placesDividing _ ℓ ∪ placesAboveG D ∪ .conjClosure Q) (crysRels ρ) (QuotSpan (ℓ ^ m : ↑O)) ⊓
    (LinearMap.proj γ).ker)) ≤ 10 * D.f * Fintype.card n * crudeUnit ℓ D + crudeUnit ℓ D
```
