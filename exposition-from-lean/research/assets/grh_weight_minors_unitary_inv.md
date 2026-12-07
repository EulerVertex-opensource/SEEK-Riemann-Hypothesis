---
type: lemma
title: "Weighted principal minors of a sign-unitary inverse"
status: draft
source:
  kind: note
depends_on: [grh_principal_minor_of_forall, grh_conj_weight_minors]
uses_definitions: [grh_weight_minors]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightMinors_unitary_inv"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean"
  lines: "16-17"
  statement_hash: "b2759cf41a7e"
  proof_hash: "d24bee7cad17"
---

## Statement

Let $`I`$ be a finite index set and let $`\varepsilon\colon I\to\mathbb Z^\times`$. View the signs $`\varepsilon_i\in\{1,-1\}`$ as complex numbers and set $`J=\mathrm{diag}(\varepsilon_i)`$. For every $`g\in\mathrm{GL}_I(\mathbb C)`$ satisfying $`g^*Jg=J`$ and every $`w\colon I\to\mathbb Z`$, one has

```math
m_w(g^{-1})=\overline{m_w(g)}.
```

Here $`g^*`$ denotes the conjugate transpose. For an invertible matrix $`A`$, put $`S_t=\{i\in I:w(i)\ge t\}`$ and recall the [weight minor](../definitions/grh_weight_minors.md)

```math
m_w(A)=\prod_{t\in\mathbb Z}\frac{\det A_{S_t,S_t}}{d_t(A)},\qquad
d_t(A)=\begin{cases}\det A,&t\le 0,\\1,&t>0.\end{cases}
```

The product takes the factors that differ from $`1`$, and the determinant of the empty principal submatrix is $`1`$.

## Proof

Since $`J^2=1_I`$, we have $`g^{-1}=Jg^*J`$, so $`(g^{-1})_{S,S}=J_S(g^*)_{S,S}J_S`$ for every $`S\subseteq I`$. As $`(\det J_S)^2=1`$, this gives $`\det(g^{-1})_{S,S}=\det(g^*)_{S,S}=\overline{\det g_{S,S}}`$. Applying this to each numerator and to the full determinants in the denominators of the finitely many nontrivial factors gives $`m_w(g^{-1})=\overline{m_w(g)}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean#L16-L17)

```lean
lemma weightMinors_unitary_inv w : weightMinors w g.1.1⁻¹ = conj (weightMinors w
  g) := by simp [↓conj_weightMinors, weightMinors, ← principalMinor_of_forall (p := ⊤)]
```
