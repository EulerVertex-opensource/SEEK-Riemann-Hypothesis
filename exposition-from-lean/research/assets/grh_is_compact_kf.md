---
type: lemma
title: "Compactness of the integral subgroup $K_0$ of the finite adelic unitary group."
status: draft
source:
  kind: note
depends_on: [grh_card_res_field, lib_integral_finite_adeles_compact_open, grh_mem_int_gl]
uses_definitions: [grh_gf, grh_kf, grh_int_gl_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isCompact_Kf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "195-196"
---

## Statement

Let $`E`$ be a CM number field and let $`n`$ be a finite index set. The [integral subgroup](../definitions/grh_kf.md) $`K_f(E, n)`$ is a compact subset of the [finite adelic unitary group](../definitions/grh_gf.md) $`G_f(E, n)`$.

## Proof

Write $`R=\mathbb A_{E,f}`$ and $`O=\widehat{\mathcal O}_E`$. For each finite place $`w`$ of $`E`$, the completion $`E_w`$ is complete and discretely valued, and its [residue field has cardinality equal to the norm](grh_card_res_field.md) of $`w`$. Thus $`E_w`$ is proper by the properness criterion for complete discretely valued fields with finite residue field, and its closed unit ball $`\mathcal O_w`$ is compact. By Tychonoff’s theorem, $`\prod_w\mathcal O_w`$ is compact. Its natural inclusion into the restricted product $`R`$ is continuous and has image $`O`$, so $`O`$ is compact, as in part 1 of the [compact-open subring theorem for finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md).

Since $`n`$ is finite, the space $`M_n(O)`$ of integral matrices is compact in the entrywise topology. By the [entrywise membership criterion](grh_mem_int_gl.md) for the subring $`O\subseteq R`$, an element $`g`$ of $`\mathrm{GL}_n(R)`$ lies in the [integral general linear group](../definitions/grh_int_gl_2.md) exactly when both $`g`$ and $`g^{-1}`$ have entries in $`O`$. The units topology is induced by $`g\mapsto(g,g^{-1})`$, so this map identifies the integral group homeomorphically with the pairs $`(A,B)\in M_n(O)^2`$ satisfying $`AB=BA=I_n`$. These equations cut out a closed subset of the compact product because multiplication is continuous and $`M_n(R)`$ is Hausdorff. Hence the integral group is compact.

CM conjugation is a field automorphism of $`E`$, so it acts continuously on $`R`$ by part 3 of the [same theorem](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). Consequently $`g\mapsto g^\dagger g`$ is continuous, and its fiber over $`I_n`$ is the closed subgroup $`G_f(E,n)`$. Its intersection with the compact integral general linear group is closed in that compact group. With the topology inherited from $`G_f(E,n)`$, this intersection is precisely $`K_f(E,n)`$, so $`K_f(E,n)`$ is compact.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L195-L196)

```lean
lemma isCompact_Kf : IsCompact (SetLike.coe (Kf E n)) :=
  (isCompact_intGL isCompact_Ô).preimage_val (isClosed_U _)
```
