---
type: definition
title: "Level places attached to admissible data and a tame character"
status: draft
depends_on: [grh_level_places, grh_data_chosen, grh_is_conj_apart, grh_is_chosen, grh_data_tame_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.levelPlaces"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "40-42"
  statement_hash: "ee526e96a70e"
  proof_hash: "7fdbcbd48d90"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, and $`\vartheta`$ a [tame character](grh_data_tame_char.md) of $`D`$. Let $`E`$ be the CM number field of $`D`$, the field of $`P`$ at the exponent $`s`$ of $`D`$, and let $`Q`$ be the finite set of places of $`\vartheta`$. A finite place of $`E`$ is a nonzero prime ideal of $`\mathcal O_E`$; write $`\Sigma_f`$ for the set of finite places of $`E`$. Write $`g_0,g_1`$ for the level primes of $`D`$, and let $`\overline{\pi_G}`$ be the complex conjugate of the image of the level element $`\pi_G`$ of $`D`$ under the map $`\mathcal O_K\to\mathcal O_E`$, where $`K`$ is the imaginary quadratic field of $`P`$.

We write $`\mathsf P_\vartheta`$ for the following [datum of chosen and twist places](grh_level_places.md) of $`E`$. Its index sets of chosen places and of twist places are, respectively,
```math
I_{\mathrm{ch}}=\{(i,w):i\in\{0,1\},\ w\in\Sigma_f,\ \overline{\pi_G}\in w,\ g_i\in w\},
\qquad I_{\mathrm{tw}}=\{w\in\Sigma_f:w\in Q\},
```
where $`g_i`$ is viewed as an element of $`\mathcal O_E`$. The set $`I_{\mathrm{ch}}`$ is finite because the two families of chosen places are finite, and $`I_{\mathrm{tw}}`$ is finite because $`Q`$ is finite. The chosen place $`w^{\mathrm{ch}}_{(i,w)}`$ is the [underlying finite place](grh_data_chosen.md) $`w`$, and the twist place $`w^{\mathrm{tw}}_j`$ of $`j\in I_{\mathrm{tw}}`$ is $`j`$ itself.

Let $`u:I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}\to\Sigma_f`$ be the map given by the chosen places on $`I_{\mathrm{ch}}`$ and the twist places on $`I_{\mathrm{tw}}`$. The required property that the places are apart holds: $`u`$ [is injective, and for every](grh_is_conj_apart.md) $`a,b\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ the complex conjugate of $`u(a)`$ differs from $`u(b)`$. This condition includes $`a=b`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L40-L42)

```lean
/-- The system of places (`LevelPlaces`) formed by the chosen places above g₀, g₁ and the places of
the modulus Q of ϑ. -/
def levelPlaces := LevelPlaces.mk _ ϑ.Q D.chosen (↑) (by
  use D.isConjApart_chosen.1.sumElim (by simp) ?_ <;> grind [D.isConjApart_chosen.2, →
    levelNorm_mem_and_notMem_of_mem_Q, chosen, ϑ.6, star_star])
```
