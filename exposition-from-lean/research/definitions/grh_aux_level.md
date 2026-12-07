---
type: definition
title: "Auxiliary level subgroup at chosen and twist places"
status: draft
depends_on: [grh_place_at]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "auxLevel"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "45-47"
  statement_hash: "94ed69634580"
  proof_hash: "c8c44479913b"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`u\colon r\hookrightarrow n`$ be an injection from an index set $`r`$. A level-place datum $`S`$ for $`E`$ consists of finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ and two maps to the finite places of $`E`$, one from $`I_{\mathrm{ch}}`$ giving the chosen places and one from $`I_{\mathrm{tw}}`$ giving the twist places. Write $`w_i`$ for the resulting [family of level places](grh_place_at.md) on $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$. This family is injective and satisfies $`\overline{w_i}\ne w_j`$ for all $`i,j\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, where the bar denotes complex conjugation on places. For each $`i`$, let $`k_{w_i}`$ be the residue field of the ring of integers of the completion $`E_{w_i}`$.

We write $`\bar K_{S,u}`$ for the auxiliary level, the subgroup of $`\prod_{i\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}}\mathrm{GL}_n(k_{w_i})`$ consisting of the families $`(g_i)_{i\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}}`$ that satisfy both conditions below. In each factor, $`e_b`$ denotes the standard basis vector with index $`b\in n`$, and matrices act on column vectors. For $`c\in I_{\mathrm{ch}}`$ and $`t\in I_{\mathrm{tw}}`$, $`g_c`$ and $`g_t`$ denote the components at the images of $`c`$ and $`t`$ in the disjoint union.

- For every $`c\in I_{\mathrm{ch}}`$ and every $`a\in r`$, $`g_c e_{u(a)}=e_{u(a)}`$. This is the stabilizer of the column family of the inclusion matrix $`P_u`$, whose $`a`$-th column is $`e_{u(a)}`$.
- For every $`t\in I_{\mathrm{tw}}`$, $`g_t`$ preserves the span of the vectors $`e_b`$ with $`b\in n\setminus u(r)`$. Equivalently, its entry in row $`a`$ and column $`b`$ is zero for every $`a\in u(r)`$ and $`b\in n\setminus u(r)`$. This factor is the parabolic subgroup $`Q_u`$, defined as the image under $`h\mapsto(h^{\mathsf T})^{-1}`$ of the block upper triangular subgroup for the level function $`b\mapsto(b\notin u(r))`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L45-L47)

```lean
/-- The group of families in ∏ GL_n(k_w) that at places of M fix the basis vectors indexed by u,
and at places of Q preserve the span of the other basis vectors. -/
def auxLevel : Subgroup (∀ i, GL n (ResField (S.placeAt i))) := pi .univ (rec
  (fun i ↦ MulAction.stabilizer _ (inclMatrix (ResField (S.placeAt (inl i))) u).col) fun _ ↦
  rangeParabolic u)
```
