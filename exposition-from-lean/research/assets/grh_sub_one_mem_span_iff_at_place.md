---
type: lemma
title: "Local valuation criterion for an entry of an integral unitary matrix minus the identity"
status: draft
source:
  kind: note
depends_on: [grh_mem_kf]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sub_one_mem_span_iff_atPlace"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "19-21"
  statement_hash: "39bf4d25f73b"
  proof_hash: "8643c117e776"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles, $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place, and $`\iota\colon\mathcal O_E\to\mathbb A_{E,f}`$ for the canonical map. Let $`n`$ be a finite index set, and let $`K_0(E,n)=G_f(E,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`G_f(E,n)`$ is the [unitary group of the identity matrix](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) over $`\mathbb A_{E,f}`$ with its CM involution. For a finite place $`u`$, write $`\mathfrak p_u`$ for its prime ideal, $`g_u`$ for the component of $`g`$ in $`\mathrm{GL}_n(E_u)`$, $`v_u`$ for the multiplicative valuation on the completion $`E_u`$, and $`v_u^{\mathrm{int}}`$ for the multiplicative valuation on $`\mathcal O_E`$ at $`u`$.

For every $`a\in\mathcal O_E`$, $`g\in G_f(E,n)`$, and $`i,j\in n`$, if $`g\in K_0(E,n)`$, then

```math
(g-I)_{ij}\in\widehat{\mathcal O}_E\cdot\iota(a)
\quad\Longleftrightarrow\quad
\forall u\text{ finite},\quad a\in\mathfrak p_u\ \Longrightarrow\ v_u\bigl((g_u-I)_{ij}\bigr)\le v_u^{\mathrm{int}}(a).
```

The span on the left is taken in $`\mathbb A_{E,f}`$ as a module over $`\widehat{\mathcal O}_E`$. The criterion includes $`a=0`$, with the multiplicative valuations taking the value $`0`$ at zero.

## Proof

Since $`g\in K_0(E,n)`$, the entry $`y=(g-I)_{ij}`$ lies in $`\widehat{\mathcal O}_E`$, and its $`u`$-component is $`(g_u-I)_{ij}`$. Divisibility of an integral finite adele by $`\iota(a)`$ in $`\widehat{\mathcal O}_E=\prod_u\mathcal O_u`$ is checked place by place, and at a place $`u`$ it is automatic when $`a\notin\mathfrak p_u`$ (then $`a`$ is a unit) and is the valuation inequality $`v_u(y_u)\le v_u^{\mathrm{int}}(a)`$ otherwise; with valuations $`0`$ at zero this also covers $`a=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L19-L21)

```lean
lemma sub_one_mem_span_iff_atPlace {g i j} (hg : g ∈ Kf E n) :
  (g.1.1 - 1) i j ∈ Ô E ∙ algebraMap _ _ a ↔ ∀ u, a ∈ u.1 → v (((g.atPlace u).1 - 1) i j) ≤
  u.intValuation a := mem_span_iff_valuation_le.trans (by aesop (add simp mem_Kf))
```
