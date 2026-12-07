---
type: lemma
title: "Finite component of the adelic unitary determinant"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.det_snd"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "119-119"
  statement_hash: "cf072d0dbefb"
  proof_hash: "339d16271fec"
---

## Statement

Let $`E`$ be a CM number field, let $`n'`$ be a finite index set, and let $`s'\colon n'\to\mathbb Z^\times=\{\pm1\}`$ be a sign function. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and set $`\mathbb A_E=\bigl(\prod_{w\in V_E^\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. For every $`g=(g_\infty,g_f)\in G(E,s')`$, the archimedean components of $`g`$ are unitary for $`\mathrm{diag}(s')`$, and $`g_f`$ is unitary for the identity form over $`\mathbb A_{E,f}`$ with the involution induced by CM conjugation. Let $`D(g)`$ be the underlying adelic scalar of the determinant $`\det g`$, let $`M_f`$ be the matrix underlying $`g_f`$, and let $`\pi_f\colon\mathbb A_E\to\mathbb A_{E,f}`$ be the second projection. Then the following equality holds in $`\mathbb A_{E,f}`$.

```math
\pi_f(D(g))=\det(M_f).
```

## Proof

The determinant of $`g`$ is the ordinary determinant of its [underlying adelic matrix](../definitions/grh_g_mat.md) $`M`$, whose entries project under $`\pi_f`$ to those of $`M_f`$. Since $`\pi_f`$ is a unital ring homomorphism, it commutes with the Leibniz formula, so $`\pi_f(\det M)=\det(M_f)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L119-L119)

```lean
@[simp↓] lemma G.det_snd : g.det.1.2 = g.2.1.1.det := map_det (.snd ..) g.mat
```
