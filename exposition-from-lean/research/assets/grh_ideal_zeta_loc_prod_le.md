---
type: lemma
title: "Ideal zeta bound for a finite product of local integer rings"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ideal_zeta, grh_eval_places, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "idealZeta_locProd_le"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "57-63"
  statement_hash: "6fd78280bbd3"
  proof_hash: "e3a1ac1af01d"
---

## Statement

Let $`E`$ be a number field, let $`S`$ be a finite set of finite places of $`E`$, and let $`\mu\in\mathbb N`$. For each finite place $`w`$, let $`E_w`$ be the completion of $`E`$ at $`w`$ and let $`\mathcal O_w`$ be its valuation ring. Put $`R_S=\prod_{w\in S}\mathcal O_w\subseteq\prod_{w\in S}E_w`$, and let $`\widehat{\mathcal O}_E`$ be the subring of the finite adele ring $`\mathbb A_{E,f}`$ consisting of the adeles whose $`w`$-component belongs to $`\mathcal O_w`$ at every finite place $`w`$.

For a commutative ring $`R`$, write $`\zeta_R`$ for the [ideal zeta sum](../definitions/grh_ideal_zeta.md)

```math
\zeta_R(\mu)=\sum_{\substack{I\subseteq R\text{ an ideal}\\R/I\text{ finite}}}\bigl(|R/I|^{-1}\bigr)^\mu\in[0,\infty].
```

The sum includes the unit ideal; it runs over the ideals of finite index, an infinite quotient being recorded as having cardinality $`0`$ and excluded. Then

```math
\zeta_{R_S}(\mu)\leq\zeta_{\widehat{\mathcal O}_E}(\mu).
```

The empty set $`S`$ gives the one-element product ring, and $`\mu=0`$ gives weight $`1`$ to every ideal in the sum.

## Proof

The projection $`a\mapsto a_S`$ restricts to a surjective ring homomorphism $`\widehat{\mathcal O}_E\to R_S`$, since a tuple in $`R_S`$ extended by zero outside $`S`$ is an integral adele. Pulling back along a surjection sends ideals of $`R_S`$ injectively to ideals of $`\widehat{\mathcal O}_E`$ with isomorphic quotients, so each term of $`\zeta_{R_S}(\mu)`$ occurs as a distinct term of $`\zeta_{\widehat{\mathcal O}_E}(\mu)`$; since all terms are nonnegative, the inequality follows.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L57-L63)

```lean
lemma idealZeta_locProd_le : @idealZeta (LocProd S) _ O μ ≤
  idealZeta (Ô E) μ := let f := (evalPlaces S).restrict (Ô E) O (by grind [mem_Ô_iff])
  have s :
    Surjective f.toAddMonoidHom := by aesop (add simp [Surjective, locProd_O_eq_map_evalPlaces])
  have e (I : Ideal _) := I.toAddSubgroup.index_comap_of_surjective s
  .trans_eq' (tsum_comp_le_tsum_of_injective (Subtype.map_injective (e · |>.trans_ne) (f := .comap
    f) (Ideal.comap_injective_of_surjective f s)) _) (tsum_congr (congr($(e ·).cast⁻¹ ^ μ)))
```
