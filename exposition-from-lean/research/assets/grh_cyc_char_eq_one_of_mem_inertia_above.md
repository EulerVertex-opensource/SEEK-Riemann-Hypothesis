---
type: lemma
title: "The ℓ-adic cyclotomic character is trivial on inertia at places away from ℓ"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_inertia_above, grh_places_dividing, grh_cyc_char, grh_is_place_over_2, grh_closure_place, grh_fin_place, grh_inertia_group, grh_the_prime]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "cycChar_eq_one_of_mem_inertiaAbove"
  module: "Lib.ClassField.Places.Conjugation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/Conjugation.lean"
  lines: "66-68"
  statement_hash: "795be90597f8"
  proof_hash: "d92868a6d9d7"
---

## Statement

Let $`\ell`$ be a [prime](../definitions/grh_the_prime.md), let $`E`$ be a number field with a chosen embedding into $`\Omega=\overline{\mathbb Q}`$, and let $`\Gamma=\mathrm{Gal}(\Omega/E)`$ with its profinite topology. Let $`\Sigma_f(E)`$ be the set of [finite places](../definitions/grh_fin_place.md) of $`E`$ and write $`\mathfrak p_v`$ for the prime ideal of $`v`$ in the ring of integers $`\mathcal O_E`$. We use $`\ell`$ also for its images in $`\mathcal O_E`$ and $`\Omega`$.

Let $`S=\mathrm{places\,dividing}(E,\ell)^c`$ be the complement in $`\Sigma_f(E)`$ of the [finite places dividing](../definitions/grh_places_dividing.md) $`\ell`$, so $`v\in S`$ exactly when $`\ell\notin\mathfrak p_v`$. Write $`I(S)`$ for the [union of the inertia groups above](../definitions/grh_inertia_above.md) $`S`$. For a [valuation subring](../definitions/grh_closure_place.md) $`A`$ of $`\Omega`$, write $`I_A(\Gamma)`$ for the [inertia group](../definitions/grh_inertia_group.md) of $`A`$ in $`\Gamma`$. Thus $`g\in I(S)`$ means that there are $`v\in S`$ and a valuation subring $`A\subseteq\Omega`$ that [lies over](../definitions/grh_is_place_over_2.md) $`v`$ with $`g\in I_A(\Gamma)`$.

The map $`\chi_{\Omega,\ell}\colon\Gamma\to\mathbb Z_\ell^\times`$ is the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) of $`\Omega`$ composed with the action homomorphism $`\Gamma\to\mathrm{Aut}(\Omega)`$. For every $`g\in\Gamma`$ we have

```math
g\in I(S)\ \Longrightarrow\ \chi_{\Omega,\ell}(g)=1\quad\text{in }\mathbb Z_\ell^\times.
```

## Proof

Suppose $`g\in I(S)`$. Choose $`v\in S`$ and a valuation subring $`A\subseteq\Omega`$ lying over $`v`$ such that $`g\in I_A(\Gamma)`$. By the definition of the finite places dividing $`\ell`$,

```math
\mathrm{places\,dividing}(E,\ell)=\{v\in\Sigma_f(E)\mid\ell\in\mathfrak p_v\}.
```

Since $`v`$ lies in the complement, $`\ell\notin\mathfrak p_v`$.

Write $`v_A`$ for the multiplicative valuation associated with $`A`$. We claim that

```math
v_A(\ell)=1\iff\ell\notin\mathfrak p_v.
```

Indeed, because $`A`$ lies over $`v`$, an element $`x\in\mathcal O_E`$ satisfies $`v_A(x)<1`$ exactly when $`x\in\mathfrak p_v`$, with $`x`$ viewed in $`\Omega`$ when evaluating $`v_A`$. Since $`v_A(\ell)\le 1`$, the valuation equals $`1`$ exactly when $`\ell\notin\mathfrak p_v`$. Thus $`v_A(\ell)=1`$, or equivalently, $`\ell`$ is a unit of $`A`$.

Fix $`n\ge 1`$ and put $`m=\ell^n`$, so $`v_A(m)=1`$. Every $`m`$-th root of unity $`y`$ has $`v_A(y)=1`$, since $`v_A(y)^m=1`$. If two such roots $`x,y`$ have the same residue, then $`d=x-y`$ belongs to the maximal ideal of $`A`$. The binomial expansion gives

```math
0=(y+d)^m-y^m=d\bigl(m y^{m-1}+d b\bigr)\qquad\text{for some }b\in A.
```

The factor in parentheses reduces to the nonzero residue of the unit $`m y^{m-1}`$, so it is a unit and $`d=0`$. Thus reduction is injective on the $`m`$-th roots of unity.

For each such root $`\zeta`$, the root $`g(\zeta)`$ has the same residue as $`\zeta`$ because $`g\in I_A(\Gamma)`$. Hence $`g(\zeta)=\zeta`$. In particular, $`g`$ fixes a primitive $`m`$-th root, so its cyclotomic exponent is $`1`$ modulo $`m`$. These exponents are the reductions of $`\chi_{\Omega,\ell}(g)`$ modulo $`\ell^n`$. Since they equal $`1`$ for every $`n\ge 1`$, we have $`\chi_{\Omega,\ell}(g)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/Conjugation.lean#L66-L68)

```lean
lemma cycChar_eq_one_of_mem_inertiaAbove : g ∈ inertiaAbove (placesDividing E ℓ)ᶜ →
  cycChar Ω ℓ g = 1 := by grind [inertiaAbove, cycChar_of_mem_inertiaGroup,
  IsPlaceOver.valuation_natCast_eq_one_iff, placesDividing]
```
