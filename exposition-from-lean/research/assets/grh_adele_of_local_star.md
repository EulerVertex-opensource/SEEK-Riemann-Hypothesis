---
type: lemma
title: "Extension by zero commutes with complex conjugation"
status: draft
source:
  kind: note
depends_on: [grh_adele_of_local_eval_places]
uses_definitions: [grh_adele_of_local, grh_cm_type_2, grh_eval_places, grh_fin_place, grh_loc_prod_2, grh_star_stable]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleOfLocal_star"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "107-110"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md). For each infinite place of $`E`$, this specifies a complex embedding of $`E`$ inducing that place. Let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$ that is [stable under complex conjugation](../definitions/grh_star_stable.md). Then for every $`x \in \mathrm{LocProd}(S)`$,

```math
\mathrm{adeleOfLocal}_S(\bar{x}) = \overline{\mathrm{adeleOfLocal}_S(x)}.
```

The identity at the finite places is independent of the chosen embeddings.

## Proof

CM conjugation on $`E`$ carries the $`v`$-adic valuation to the $`\bar{v}`$-adic valuation for each finite place $`v`$, so it extends by continuity to a ring isomorphism $`c_v \colon E_v \to E_{\bar{v}}`$ carrying the local valuation ring $`\mathcal{O}_{E_v}`$ onto $`\mathcal{O}_{E_{\bar{v}}}`$. On both the finite adeles $`\mathbb{A}_E^f`$ and the local product $`\mathrm{LocProd}(S)`$, conjugation therefore sends a tuple $`a`$ to the tuple whose $`w`$-coordinate is $`c_{\bar{w}}(a_{\bar{w}})`$ (which is well-defined on $`\mathrm{LocProd}(S)`$ because $`S`$ is conjugation-stable, so $`w \in S \implies \bar{w} \in S`$). In particular, for any $`y \in \mathbb{A}_E^f`$ and $`w \in S`$, both $`(\mathrm{evalPlaces}_S(\bar{y}))_w`$ and $`(\overline{\mathrm{evalPlaces}_S(y)})_w`$ equal $`c_{\bar{w}}(y_{\bar{w}})`$, so $`\mathrm{evalPlaces}_S(\bar{y}) = \overline{\mathrm{evalPlaces}_S(y)}`$. By the same coordinate rule, the indicator idempotent $`1_S \in \mathbb{A}_E^f`$ satisfies $`(\overline{1_S})_w = c_{\bar{w}}((1_S)_{\bar{w}})`$, which is $`1`$ if $`\bar{w} \in S`$ and $`0`$ otherwise; since $`S`$ is conjugation-stable and conjugation is an involution, $`\bar{w} \in S \iff w \in S`$, hence $`\overline{1_S} = 1_S`$.

Now put $`y = \mathrm{adeleOfLocal}_S(x)`$, so that $`x = \mathrm{evalPlaces}_S(y)`$. Using $`\mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(z)) = 1_S \cdot z`$ ([restriction and extension by zero](../assets/grh_adele_of_local_eval_places.md)), we obtain

```math
\mathrm{adeleOfLocal}_S(\bar{x}) = \mathrm{adeleOfLocal}_S(\overline{\mathrm{evalPlaces}_S(y)}) = \mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(\bar{y})) = 1_S \cdot \bar{y},
```

while

```math
\overline{\mathrm{adeleOfLocal}_S(x)} = \overline{\mathrm{adeleOfLocal}_S(\mathrm{evalPlaces}_S(y))} = \overline{1_S \cdot y} = \overline{1_S} \cdot \bar{y} = 1_S \cdot \bar{y},
```

giving equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L107-L110)

```lean
lemma adeleOfLocal_star x : adeleOfLocal S (star x) = star (adeleOfLocal S x) :=
  evalPlaces_adeleOfLocal S x ▸ by
  simp [↓star_evalPlaces, ↓adeleOfLocal_evalPlaces, star_idem]; congr; grind [Fact, star_star,
    mem_star]
```
