---
type: lemma
title: "Complex conjugation interchanges chosen and unchosen places above each distinguished prime"
status: draft
source:
  kind: note
depends_on: [grh_star_mem_iff, grh_exists_cofactor]
uses_definitions: [grh_is_chosen, grh_parameters_2, grh_data_2, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isChosen_star_iff"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "46-47"
  statement_hash: "be9e5ccabc33"
  proof_hash: "23e52dd8cc97"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$, with exponent $`s`$. Write $`E=E(P,s)`$ for the field of $`D`$ and $`K=\mathbb Q(i\sqrt d)`$ for the quadratic field of $`P`$. For a finite place $`v`$ of $`E`$, let $`\mathfrak p_v`$ be the corresponding nonzero prime ideal of $`\mathcal O_E`$. Write $`\bar x`$ for complex conjugation on $`\mathcal O_E`$ and $`\bar v`$ for the place whose ideal is the inverse image of $`\mathfrak p_v`$ under this conjugation. Put $`a=\overline{\pi_G}=\overline{\iota(\pi_G)}`$, the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$, where $`\pi_G\in\mathcal O_K`$ is the level element of $`D`$ and $`\iota:\mathcal O_K\to\mathcal O_E`$ is the canonical map. A place $`v`$ is [chosen](../definitions/grh_is_chosen.md) for $`D`$ if $`a\in\mathfrak p_v`$.

For every finite place $`w`$ of $`E`$ and every $`j\in\{0,1\}`$, if the image of the $`j`$-th level prime $`g_j`$ of $`D`$ in $`\mathcal O_E`$ lies in $`\mathfrak p_w`$, then $`\bar w`$ is chosen for $`D`$ if and only if $`w`$ is unchosen.

## Proof

Fix $`w`$ and $`i`$, and put $`p=g_i`$. Assume $`p\in\mathfrak p_w`$, interpreting membership via the natural-number map to $`\mathcal O_E`$. The requirements on $`D`$ make $`p`$ prime and give $`p\equiv 1\pmod{N_1(P,s)\,d}`$. For $`a=\overline{\pi_G}`$, [the existence of a coprime cofactor](grh_exists_cofactor.md) gives a natural number $`c`$ with $`a\bar a=pc`$ in $`\mathcal O_E`$ and $`\gcd(p,c)=1`$. These facts supply the hypotheses of [the fact that a finite place above](grh_star_mem_iff.md) $`p`$ contains exactly one of an algebraic integer and its conjugate, with exponent $`s`$, prime $`p`$, place $`w`$, and element $`a`$. It follows that

```math
\bar a\in\mathfrak p_w\quad\Longleftrightarrow\quad a\notin\mathfrak p_w.
```

By the definition of the action on finite places, $`\mathfrak p_{\bar w}=\{x\in\mathcal O_E:\bar x\in\mathfrak p_w\}`$. Thus $`a\in\mathfrak p_{\bar w}`$ is equivalent to $`\bar a\in\mathfrak p_w`$. Substituting this into the displayed equivalence and using the definition of a chosen place gives the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L46-L47)

```lean
lemma isChosen_star_iff {i} : ↑(D.g i) ∈ w.1 → (D.IsChosen (star w) ↔ ¬D.IsChosen w) :=
    (Parameters.star_mem_iff (g_modEq_one ..) · D.exists_cofactor)
```
