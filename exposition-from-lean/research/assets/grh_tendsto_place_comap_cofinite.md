---
type: lemma
title: "Contraction of finite places is cofinite-to-cofinite"
status: draft
source:
  kind: note
depends_on: [lib_ideal_theory_ring_of_integers]
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "tendsto_place_comap_cofinite"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "184-187"
---

## Statement

Let $`f \colon K \to L`$ be a ring homomorphism between number fields. The contraction map $`\mathrm{comap}_f`$ from [finite places](../definitions/grh_fin_place.md) of $`L`$ to finite places of $`K`$ (sending a prime ideal $`w`$ of $`\mathcal{O}_L`$ to its preimage in $`\mathcal{O}_K`$) sends the cofinite filter on finite places of $`L`$ into the cofinite filter on finite places of $`K`$.

## Proof

The unital field homomorphism $`f`$ fixes the integers, so it preserves monic equations over $`\mathbb Z`$ and restricts to a map $`\mathcal O_K\to\mathcal O_L`$. For a finite place $`w`$ of $`L`$, its preimage under this restriction is prime. To see that the preimage is nonzero, choose $`0\ne\alpha\in w`$. Since $`\alpha`$ is an algebraic integer, its monic minimal polynomial over $`\mathbb Q`$ has integer coefficients. Its constant term $`a_0`$ is nonzero since $`\alpha\ne0`$ and the polynomial is irreducible. Writing the polynomial as $`a_0+Xq(X)`$ gives $`a_0=-\alpha q(\alpha)\in w`$. As $`f(a_0)=a_0`$, the preimage contains the nonzero integer $`a_0`$ and thus defines a finite place of $`K`$.

It now suffices to show that each singleton has finite preimage, since the preimage of a finite set is the union of the corresponding singleton preimages. For any finite place $`u`$ of $`K`$, the extended ideal $`u\mathcal{O}_L`$ is nonzero because $`u`$ is nonzero and $`f`$ is injective. Every finite place $`w`$ of $`L`$ contracting to $`u`$ satisfies $`u\mathcal{O}_L \subseteq w`$, so $`w`$ divides $`u\mathcal{O}_L`$. Since $`\mathcal{O}_L`$ is a Dedekind domain, $`u\mathcal{O}_L`$ has only finitely many prime factors by [unique ideal factorization, part 1](../library/neukirch_algebraic_number_theory/assets/lib_ideal_theory_ring_of_integers.md), so the preimage of $`\{u\}`$ is finite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L184-L187)

```lean
lemma tendsto_place_comap_cofinite :
  Tendsto (FinPlace.comap f) cofinite cofinite := let := f.toAlgebra
  .cofinite_of_finite_preimage_singleton (map_ne_bot_of_ne_bot ·.3 |> finite_factors |>.subset
                           fun _ ↦ (· ▸ dvd_iff_le.2 map_comap_le))
```
