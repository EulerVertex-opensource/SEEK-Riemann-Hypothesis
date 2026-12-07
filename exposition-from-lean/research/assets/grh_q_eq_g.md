---
type: lemma
title: "Absolute norm of a finite place above a designated prime"
status: draft
source:
  kind: note
depends_on: [grh_q_eq_of_mod_eq_one]
uses_definitions: [grh_data_e, grh_parameters_2, grh_data_2, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.q_eq_g"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "62-63"
  statement_hash: "9ef134306037"
  proof_hash: "b6bafc5392db"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$, the cyclotomic extension of $`K`$ of order $`N_1(s)`$ specified by the data, where $`s`$ is the tower exponent of $`D`$, and let $`g_0,g_1`$ be the two primes of $`D`$. For every $`i\in\{0,1\}`$ and every finite place $`w\in\Sigma_f`$ of $`E`$, let $`\mathfrak p_w`$ be the corresponding nonzero prime ideal of $`\mathcal O_E`$. If the image of the natural number $`g_i`$ in $`\mathcal O_E`$ belongs to $`\mathfrak p_w`$, then the absolute norm $`q_w=\#(\mathcal O_E/\mathfrak p_w)`$ equals $`g_i`$.

## Proof

Fix $`i`$ and $`w`$, and assume that the image of $`g_i`$ in $`\mathcal O_E`$ belongs to $`\mathfrak p_w`$. Set $`p=g_i`$. The conditions on $`D`$ give that $`p`$ is prime and that

```math
p\equiv 1\pmod{N_1(s)\,d}.
```

By definition, $`E`$ is the cyclotomic field of order $`N_1(s)`$ over $`K`$ attached to $`P`$ and $`s`$, so $`w`$ is a finite place of that field. By [the residue field size at primes congruent to one modulo](grh_q_eq_of_mod_eq_one.md) $`N_1d`$, for a natural prime $`p`$ satisfying this congruence, a finite place of this field whose prime ideal contains the image of $`p`$ has absolute norm $`p`$. The primality and congruence come from the two conditions on $`D`$, and the ideal membership is the hypothesis on $`w`$. Applying this result gives $`q_w=p=g_i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L62-L63)

```lean
/-- If a finite place w of E lies above the prime g_i of the data, then its absolute norm equals
g_i; that is, w has residue degree one. -/
lemma q_eq_g {i} {w : FinPlace D.E} : ↑(D.g i) ∈ w.1 → w.q = D.g i :=
  q_eq_of_modEq_one (g_modEq_one ..)
```
