---
type: lemma
title: "Multiplicativity of the edge-character product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_edge_char_prod, grh_m_fold_twist, grh_grid_index, grh_grid_modulus, grh_edge_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.edgeCharProd_mul"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "129-130"
  statement_hash: "f1172f495a1f"
  proof_hash: "04bad35141b3"
---

## Statement

Fix parameters $`P`$, admissible data $`D'`$ for $`P`$, and an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta'\in\mathrm{Twist}^{(m)}(D')`$. Let $`N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$ be the node set. For $`p=(z,i,j)\in N`$, let $`I_p=I_z(i,j)`$ be its [basis index set](../definitions/grh_grid_index.md). Set $`R=\mathcal O_E/\mathfrak m_{\vartheta'}`$, where $`E`$ is the CM field of $`D'`$ and $`\mathfrak m_{\vartheta'}`$ is the ideal of the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta'`$.

Let $`g=(g_p)_{p\in N}`$ be a family with $`g_p\in\mathrm{GL}_{I_p}(R)`$, and let $`W\subseteq N\times N`$ be any finite set of ordered pairs of nodes. For $`e=(p,q)`$, let $`\chi_e^\times:R^\times\to\mathbb C^\times`$ be the homomorphism on units induced by the [edge character](../definitions/grh_edge_char.md) $`\chi_e`$ of $`\vartheta'`$. The [edge-character product](../definitions/grh_edge_char_prod.md) is

```math
\chi_W(g)=\prod_{e=(p,q)\in W}\chi_e^\times\!\left(\frac{\det g_q}{\det g_p}\right)\in\mathbb C,
```

where division takes place in $`R^\times`$ and the character values are viewed in $`\mathbb C`$. Then for every family $`g'=(g'_p)_{p\in N}`$ with $`g'_p\in\mathrm{GL}_{I_p}(R)`$, the pointwise product $`(gg')_p=g_pg'_p`$ satisfies

```math
\chi_W(gg')=\chi_W(g)\,\chi_W(g').
```

## Proof

Fix $`e=(p,q)\in W`$. The determinant on a general linear group takes values in $`R^\times`$ and is multiplicative. Since $`R`$ is a commutative quotient ring, its units commute, so

```math
\frac{\det(g_qg'_q)}{\det(g_pg'_p)}
=\frac{\det g_q\,\det g'_q}{\det g_p\,\det g'_p}
=\left(\frac{\det g_q}{\det g_p}\right)
 \left(\frac{\det g'_q}{\det g'_p}\right).
```

The second equality follows by writing division as multiplication by an inverse and regrouping the factors. Applying $`\chi_e^\times`$, which is a homomorphism, gives the product of the two character values for $`g`$ and $`g'`$. The inclusion of $`\mathbb C^\times`$ in $`\mathbb C`$ preserves multiplication, so the same equality holds for the complex factors in $`\chi_W`$. Multiplying these equalities over $`W`$ and separating the product of products into two products gives $`\chi_W(gg')=\chi_W(g)\,\chi_W(g')`$. This also covers $`W=\varnothing`$, since each empty product is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L129-L130)

```lean
lemma edgeCharProd_mul g' : edgeCharProd (g * g') w =
  edgeCharProd g w * edgeCharProd g' w := by simp [edgeCharProd, field]
```
