---
type: lemma
title: "Factorization of the determinant idele over a finite set of places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_det_on_2, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detOn_eq_prod"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "70-72"
  statement_hash: "501d38453f59"
  proof_hash: "0cdda0b7cac9"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite index set. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles and $`\mathbb A_E`$ the full adele ring. For every $`g\in G_f(E,n)`$, the subgroup of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ defined by $`g^*g=I`$ using the involution induced by CM conjugation, and every finite subset $`S`$ of the finite places of $`E`$, one has the following equality in $`\mathbb A_E^\times`$.

```math
\det\nolimits_S(g)=\prod_{w\in S}\bigl[\det(g_w)\bigr]_w^{\mathbb A}.
```

Here $`g_w\in\mathrm{GL}_n(E_w)`$, the component of $`g`$ at $`w`$, is obtained by evaluating the matrix of $`g`$ at the completion $`E_w`$, and its determinant is taken as a unit of $`E_w`$. The idele $`[u]_w^{\mathbb A}`$, the image of $`u\in E_w^\times`$ under the local-to-global idele homomorphism, has component $`u`$ at $`w`$ and component $`1`$ at every other finite or infinite place. The [determinant idele supported](../definitions/grh_det_on_2.md) on $`S`$, $`\det_S`$, takes the determinant of the matrix obtained from the underlying finite adelic matrix of $`g`$ by keeping its components at $`S`$ and using the identity matrix elsewhere, then gives that determinant infinite components all equal to $`1`$. The product for $`S=\varnothing`$ is the identity idele.

## Proof

Compare components. At the infinite places both sides are $`1`$. At a finite place $`v`$, the left-hand side has component $`\det(g_v)`$ if $`v\in S`$ and $`1`$ otherwise, and the factor $`[\det(g_w)]_w^{\mathbb A}`$ has component $`\det(g_w)`$ at $`v=w`$ and $`1`$ elsewhere, so the finite product has the same components (the empty product is the identity idele).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L70-L72)

```lean
lemma detOn_eq_prod (S : Finset _) : detOn S g.1 = ∏ w ∈ S, locFullIdele w (g.atPlace w).det := by
  ext v <;> simp [locFullIdele, fst_prod, snd_prod, ← evalAt_apply]
  simp_all [S.prod_eq_ite v, eq_comm]
```
