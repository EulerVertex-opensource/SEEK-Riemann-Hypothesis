---
type: lemma
title: "Nonvanishing of the conjugate of $\\pi_G$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pi_g_bar, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piGBar_ne_zero"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "52-52"
  statement_hash: "4258be45b1cf"
  proof_hash: "f6d423eec2b4"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`K=\mathbb Q(i\sqrt{d})`$ and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, the cyclotomic extension of $`K`$ of order $`N_1(s)`$, where $`s`$ is the tower exponent of $`D`$. Let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$ and let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be the canonical algebra map. Then the [conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$, $`\overline{\pi_G}=\overline{\iota(\pi_G)}`$, is nonzero in $`\mathcal O_E`$, where the bar denotes the CM complex conjugation of $`E`$ restricted to $`\mathcal O_E`$.

## Proof

By [admissibility](../definitions/grh_data_2.md) of $`D`$, $`g(0)`$ and $`g(1)`$ are primes and $`\pi_G\,\mathrm{conj}_K(\pi_G)=g(0)g(1)`$ in $`\mathcal O_K`$, where $`\mathrm{conj}_K`$ is complex conjugation on $`K`$. The product $`g(0)g(1)`$ is a positive integer, so its image in the characteristic-zero ring $`\mathcal O_K`$ is nonzero. Hence $`\pi_G\ne 0`$, since otherwise the left-hand side would vanish. The field map $`K\to E`$ is unital, so its kernel is a proper ideal of the field $`K`$ and hence is zero. Its restriction to the rings of integers is $`\iota`$. This restriction is well defined because a monic polynomial over $`\mathbb Z`$ that annihilates an element of $`K`$ also annihilates its image in $`E`$. Thus $`\iota`$ is injective and $`\iota(\pi_G)\ne 0`$. Complex conjugation on $`\mathcal O_E`$ fixes zero and is involutive. If $`\overline{\iota(\pi_G)}=0`$, applying conjugation again gives $`\iota(\pi_G)=0`$, a contradiction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L52-L52)

```lean
lemma piGBar_ne_zero : D.piGBar ≠ 0 := by simp
```
