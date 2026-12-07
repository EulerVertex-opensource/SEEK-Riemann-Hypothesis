---
type: definition
title: "The signed diagonal space Wⱼ with its adelic frame"
status: draft
depends_on: [grh_data_e, grh_signs_w, grh_signed_space, grh_row_index, grh_basis_number, grh_norm_neg_one, grh_norm_neg_one_idele, grh_space_2, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.spaceW"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "101-101"
  statement_hash: "6b9c04eea41e"
  proof_hash: "10717608a161"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, and $`j\in\mathbb N`$, we write $`W_j`$ for the signed diagonal space over the [CM number field](grh_data_e.md) $`E`$ of $`D`$ with the matrix and adelic frame specified below.

Let $`I_Y`$ be the [row index set](grh_row_index.md), let $`r`$ be the row rank and $`k`$ the column rank of $`D`$, and let $`\beta`$ be the [chosen numbering](grh_basis_number.md) of $`I_Y`$, the bijection to $`\{0,\ldots,r-1\}`$ given by $`|I_Y|=r`$, with $`\beta(i)`$ viewed as a natural number. Define the [signs](grh_signs_w.md)
```math
p_j=(k+j)\mathbin{\dot{-}}1,
\qquad
\varepsilon_j(i)=
\begin{cases}
-1,&p_j\le \beta(i),\\
1,&p_j>\beta(i),
\end{cases}
\qquad \varepsilon_j:I_Y\to\mathbb Z^\times,
```
where $`a\mathbin{\dot{-}}1=\max\{a-1,0\}`$ denotes truncated natural-number subtraction. Let $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ be the [chosen unit of norm](grh_norm_neg_one.md) $`-1`$, and let
```math
\varepsilon_{\mathbb A}=(1,\varepsilon)\in\mathbb A_E^\times
```
be the [chosen idele with finite part of norm](grh_norm_neg_one_idele.md) $`-1`$: the image of $`\varepsilon`$ under the map on units induced by $`a\mapsto(1,a)`$, from $`\widehat{\mathcal O}_E`$ to $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`a`$ is included in the finite adeles. In particular, $`\varepsilon_{\mathbb A}`$ has infinite component $`1`$.

The exact definition is the [signed diagonal space](grh_signed_space.md) with signs $`\varepsilon_j`$,
```math
W_j=I_{\varepsilon_j},
```
a [Hermitian space with an adelic point](grh_space_2.md) over $`E`$ on $`I_Y`$ with signs $`\varepsilon_j`$. Its matrix $`J\in\mathrm{Mat}_{I_Y\times I_Y}(E)`$ and adelic point $`x\in\mathrm{GL}_{I_Y}(\mathbb A_E)`$ are
```math
J_{il}=\begin{cases}
\varepsilon_j(i),&i=l,\\
0,&i\ne l,
\end{cases}
\qquad
x=\mathrm{diag}(a_i),
\qquad
a_i=\begin{cases}
1,&\varepsilon_j(i)=1,\\
\varepsilon_{\mathbb A},&\varepsilon_j(i)\ne1.
\end{cases}
```
The signs in $`J`$ are interpreted in $`E`$, and the units $`a_i`$ are interpreted as adelic matrix entries. The required Gram condition holds:
```math
x^{\mathrm H}\,\iota(J)\,x
=J_{\varepsilon_j,\mathbb A},
```
where $`\mathrm H`$ denotes conjugate transpose, the [diagonal embedding](grh_to_adele_2.md) $`\iota:E\to\mathbb A_E`$ is applied entrywise, and $`J_{\varepsilon_j,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L101-L101)

```lean
abbrev spaceW := signedSpace D.E (D.signsW j)
```
