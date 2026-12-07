---
type: lemma
title: "Valuation of a prime away from the level and quadratic parameter"
status: draft
source:
  kind: note
depends_on: [grh_nat_cast_not_mem_sq]
uses_definitions: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.intValuation_p"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "100-101"
  statement_hash: "f940d8f4df75"
  proof_hash: "e5d7359cf78d"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, set $`N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Let $`E_s`$ be the cyclotomic extension of $`\mathbb Q(i\sqrt d)`$ obtained by adjoining a primitive $`N_1(s)`$-th root of unity.

Let $`p\in\mathbb N`$ be prime and let $`w`$ be a finite place of $`E_s`$, with corresponding nonzero prime ideal $`\mathfrak p_w`$ of $`\mathcal O_{E_s}`$. If the image of $`p`$ in $`\mathcal O_{E_s}`$ lies in $`\mathfrak p_w`$ and $`p\nmid N_1(s)d`$, then the multiplicative $`w`$-adic valuation $`\lvert\cdot\rvert_w`$ on the ring of integers satisfies

```math
\lvert p\rvert_w=\mathrm{exp}(-1),
```

where $`\mathrm{exp}`$ is the map from additive integer exponents to the multiplicative value group, and the valuation is evaluated at the image of $`p`$.

## Proof

Write $`R=\mathcal O_{E_s}`$ and $`I=pR`$, with $`p`$ viewed in $`R`$. The first hypothesis gives $`p\in\mathfrak p_w`$. By [the fact that a prime avoiding](grh_nat_cast_not_mem_sq.md) $`N_1(s)d`$ lies outside the square of a prime ideal above it, the primality of $`p`$ and the two stated hypotheses give $`p\notin\mathfrak p_w^2`$.

For any ideal $`J`$ of $`R`$, the containment $`I\subseteq J`$ is equivalent to $`p\in J`$, since $`p`$ generates $`I`$. In the Dedekind domain $`R`$, divisibility of nonzero ideals is reverse inclusion, as follows by comparing their prime-ideal exponents. Here $`I`$ is nonzero because $`p`$ is prime and $`R`$ has characteristic zero. Thus $`\mathfrak p_w\mid I`$ and $`\mathfrak p_w^2\nmid I`$. Hence $`\mathfrak p_w`$ occurs in $`I`$ with multiplicity exactly $`1`$.

The multiplicative valuation at $`w`$ of an element is the exponential of the negative of the multiplicity of $`\mathfrak p_w`$ in the ideal it generates. Substituting $`1`$ gives $`\lvert p\rvert_w=\mathrm{exp}(-1)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L100-L101)

```lean
/-- If p is a prime not dividing N₁d and w is a finite place of E above p, then p has order
exactly 1 at w (multiplicative valuation exp(−1)); so p is unramified at w. -/
lemma intValuation_p : w.intValuation p = .exp (-1) := by simp [*, natCast_notMem_sq,
  intValuation_eq_exp_neg_multiplicity, multiplicity_eq_of_dvd_of_not_dvd (k := 1)]
```
