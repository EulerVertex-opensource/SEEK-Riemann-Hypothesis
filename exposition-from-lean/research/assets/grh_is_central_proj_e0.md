---
type: lemma
title: "The good idempotent has conjugation-invariant coefficients"
status: draft
source:
  kind: note
depends_on: [grh_tuple_idem_orthogonal, grh_dvd_card_res_field_sub_one, grh_is_central_proj_sum_tuple_idem]
uses_definitions: [grh_data_2, grh_data_e0, grh_parameters_2, grh_data_g, grh_good_tuple_families, grh_row_index, grh_is_central_proj, grh_label_idem, grh_tuple_idem]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.isCentralProj_e₀"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "166-166"
  statement_hash: "12b960511d64"
  proof_hash: "041cca436f4a"
---

## Statement

For every admissible parameter choice $`P`$ and every admissible data set $`D`$ for $`P`$, let $`I_{Y_0}`$ be the finite basis index set of the initial row Hermitian space $`Y_0`$, let $`G`$ be the product of general linear groups on $`I_{Y_0}`$ over the residue fields at the chosen places, and define the element of the complex group algebra $`\mathbb C[G]`$

```math
e_0=\sum_{c\in \mathcal T^{\mathrm{good}}}e^{\otimes}(I_{Y_0},c).
```

Then $`e_0`$ is idempotent and its coefficient function is invariant under conjugation:

```math
e_0e_0=e_0,\qquad
\forall g\in G\;\forall x\in G,\quad
\mathrm{coeff}_{e_0}(xgx^{-1})=\mathrm{coeff}_{e_0}(g).
```

These two properties are precisely the conditions for the good idempotent to be a central projection.

## Proof

Fix $`P`$ and $`D`$ as in the statement. Put $`I=I_{Y_0}`$, which is finite, and $`J=\coprod_{i\in\{0,1\}}\mathcal P^D(i)`$. The factor of $`G`$ indexed by the chosen place with tag $`(i,w)\in J`$ is $`\mathrm{GL}_I(k_w)`$, where $`k_w`$ is the residue field at $`w`$.

For each $`i\in\{0,1\}`$, put $`R_i=\mathcal O_{E_D}/g_i\mathcal O_{E_D}`$, where $`g_i`$ is the $`i`$-th level prime. An integral basis identifies the additive group of $`R_i`$ with $`(\mathbb Z/g_i\mathbb Z)^{[E_D:\mathbb Q]}`$, so $`R_i`$ is finite. For every $`w\in\mathcal P^D(i)`$, the underlying prime ideal $`\mathfrak p_w`$ contains $`g_i\mathcal O_{E_D}`$ and corresponds to a prime ideal of $`R_i`$. A finite ring has only finitely many ideals, so each $`\mathcal P^D(i)`$ is finite and hence $`J`$ is finite. Localization at $`\mathfrak p_w`$ and completion preserve the residue field, so $`k_w\cong\mathcal O_{E_D}/\mathfrak p_w`$, as in the proof of [Lemma A.507](grh_dvd_card_res_field_sub_one.md). This quotient is an image of $`R_i`$, so $`k_w`$ is finite.

By [Definition A.322](../definitions/grh_good_tuple_families.md), $`S=\mathcal T^{\mathrm{good}}`$ is a finite subset of $`\prod_{(i,w)\in J}k_w[X]`$, with the same tagged coordinates as $`G`$. Write $`e_c=e^{\otimes}(I,c)`$. [Lemma A.182](grh_tuple_idem_orthogonal.md) gives $`e_c^2=e_c`$ for every $`c\in S`$ and $`e_ce_d=0`$ for distinct $`c,d\in S`$. Thus

```math
e_0^2=\sum_{c\in S}\sum_{d\in S}e_ce_d
=\sum_{c\in S}e_c^2
=\sum_{c\in S}e_c=e_0.
```

For $`u\in\mathbb C[G]`$, write $`\mathrm{coeff}_u(g)`$ for the coefficient of the basis element $`g`$, and use the same convention in each factor group. In [Definition A.180](../definitions/grh_label_idem.md), the coefficient of a local label idempotent depends on the matrix only through its similarity class, or vanishes identically. By [Definition A.181](../definitions/grh_tuple_idem.md), the coefficient of $`e_c`$ is the product of the local coefficients. Conjugation in $`G`$ acts componentwise, so $`\mathrm{coeff}_{e_c}(xgx^{-1})=\mathrm{coeff}_{e_c}(g)`$ for every $`g,x\in G`$. By additivity,

```math
\mathrm{coeff}_{e_0}(xgx^{-1})
=\sum_{c\in S}\mathrm{coeff}_{e_c}(xgx^{-1})
=\sum_{c\in S}\mathrm{coeff}_{e_c}(g)
=\mathrm{coeff}_{e_0}(g).
```

Both identities also hold when $`S=\varnothing`$, since then $`e_0=0`$. They are the two conditions for a central projection in [Definition A.39](../definitions/grh_is_central_proj.md). The same conclusion follows by specializing the lemma that finite sums of tuple idempotents are central idempotents in the group algebra of a product of finite general linear groups to the finite index sets $`J`$ and $`I`$, the fields $`(k_w)_{(i,w)\in J}`$, and the summation set $`S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L166-L166)

```lean
lemma Data.isCentralProj_e₀ {P} (D : Data P) : IsCentralProj D.e₀ := isCentralProj_sum_tupleIdem
```
