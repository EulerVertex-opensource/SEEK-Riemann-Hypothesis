---
type: lemma
title: "The space of rows has the same complex dimension as the space of good forms on $W_j$"
status: draft
source:
  kind: note
depends_on: [grh_trace_hecke_on_good_eq, grh_has_rigid_labels_space_y_zero, grh_has_rigid_labels_space_w, grh_exists_label_idem_eq_off_irreducible, grh_has_gap_signs_y_param_w, grh_has_gap_param_w, grh_card_row_index, grh_finite_level_space, grh_is_cusp_kernel_param_w, grh_is_open_level_of]
uses_definitions: [grh_lift_index, grh_row_dim, grh_good_forms, grh_space_w, grh_data_2, grh_row_index, grh_principal_rep, grh_data_g, grh_principal_forms, grh_data_e0, grh_data_rows, grh_space_y, grh_signed_space, grh_signs_w, grh_pos_rank, grh_data_k, grh_basis_number, grh_to_hc_param, grh_param_w, grh_hc_param_has_gap, grh_hecke_on_good, grh_data_hecke_algebra, grh_has_rigid_labels, grh_occurring_labels, grh_data_h, grh_data_h2, grh_data_w, grh_data_y, grh_grid_block_equiv, grh_row_parameter, grh_signs_y, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.finrank_rows_eq_finrank_goodForms"
  module: "New.Trace.GoodFormTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodFormTransfer.lean"
  lines: "116-118"
  statement_hash: "0a5a0b1b08eb"
  proof_hash: "1153c8369f05"
---

## Statement

Let $`P`$ be a parameter set, let $`D`$ be admissible data for $`P`$, and let $`j\in J_{\mathrm{lift}}`$. By definition $`J_{\mathrm{lift}}=\{j\in\mathbb N : 1\le j\le m_D\}`$, a subtype of $`\mathbb N`$.

The notation below follows the definitions.

- For a space $`V`$ of sign type $`s`$ over $`E_D`$ with basis index set $`I_{Y_0}`$ of the initial row Hermitian space, write $`\rho_V=\rho_D^{\mathrm{pr}}\,V`$. This is a $`\mathbb C`$-linear representation of $`\mathsf G`$ on $`\mathcal F_D\,V`$.
- Write $`\rho_V:\mathbb C[\mathsf G]\to\mathrm{End}_{\mathbb C}(\mathcal F_D\,V)`$ for its extension to the group algebra.
- $`\mathcal F_D^{\mathrm{good}}\,V=\mathrm{range}\,\rho_V({e^{\mathrm{good}}}_0)`$. This is a $`\mathbb C`$-submodule of $`\mathcal F_D\,V`$.
- $`\mathcal R_D=\mathcal F_D^{\mathrm{good}}(Y^{(D)}\,0)`$.
- The row dimension is $`\dim_{\mathbb C}\mathcal R_D`$, taken as a natural number.
- $`W^{(D)}\,j`$ is the diagonal Hermitian space over $`E_D`$ with the chosen adelic point and sign function $`\varepsilon_{\bullet}\,j`$. Here $`\varepsilon_{\bullet}(j)(i)=-1`$ if $`\bigl(t\mapsto\max\{k+t-1,0\}\bigr)(j)\le \beta_{\mathrm{row}}\,i`$, and $`+1`$ otherwise, where $`k`$ is the column rank of $`D`$ and $`\beta_{\mathrm{row}}=\beta_{D,\mathrm{row}}`$ is the chosen numbering of the row basis indices.

Then

```math
\dim_{\mathbb C}\mathcal R_D\;=\;\dim_{\mathbb C}\bigl(\mathcal F_D^{\mathrm{good}}(W^{(D)}\,j)\bigr)
```

in $`\mathbb N`$, with both dimensions taken to be zero in infinite dimension.

## Proof

Fix $`P`$, admissible data $`D`$ for $`P`$ (Definition 2.11 of the paper), and $`j\in J_{\mathrm{lift}}`$. Put $`Y_0=Y^{(D)}(0)`$, $`W_j=W^{(D)}(j)`$, $`E=E_D`$, and $`I=I_{Y_0}`$. By [Definition A.313](../definitions/grh_data_y.md), $`I_{Y,D}(0)=I`$. By [Definitions A.429](../definitions/grh_space_y.md) and [A.430](../definitions/grh_space_w.md), both spaces are over $`E`$ on $`I`$ with chosen adelic points in the sense of [Definition A.120](../definitions/grh_space_2.md). Write $`s_0`$ and $`s_j`$ for their signs. For $`p\in\mathcal H_D`$, let $`H_V(p)`$ be the restriction of the Hecke operator $`p`$ to $`\mathcal F_D^{\mathrm{good}}(V)`$, as in [Definition A.560](../definitions/grh_hecke_on_good.md).

**Rigidity.** [Lemma A.456](grh_has_rigid_labels_space_y_zero.md) gives rigidity for $`Y_0`$. Since $`1\le j\le m_D`$ by [Definition A.309](../definitions/grh_lift_index.md), [Lemma A.455](grh_has_rigid_labels_space_w.md) gives rigidity for $`W_j`$. For each space, at every chosen-place index in every simultaneous Hecke eigenspace of the principal forms, the set of occurring primitive labels has at most one element, as required by [Definition A.454](../definitions/grh_has_rigid_labels.md).

**Signed gaps.** Write $`r=r_D`$ and $`m=m_D`$. [Definitions A.353](../definitions/grh_data_k.md) and [A.355](../definitions/grh_data_h2.md) give $`k=\max\{r+1-m,0\}`$ and $`h_2=r^8`$. The [Gap of the admissible data](../definitions/grh_data_h.md) is $`h=2h_2`$. By [Definition A.373](../definitions/grh_data_2.md), $`m`$ is a positive power of two with $`m\ge 2`$ and $`r`$ is an odd power of three with $`r\ge 3`$. Hence $`0\le k\le r-1`$ and $`h>r-2`$. By [Lemma A.312](grh_card_row_index.md) and [Definition A.314](../definitions/grh_param_w.md), the chosen numbering is a bijection $`\beta\colon I\to\{0,\ldots,r-1\}`$ and $`l_W(v,x)=2l^{\mathrm{row}}_v(\beta(x))`$.

Fix any infinite place $`v`$ of $`E`$. By [Definition A.360](../definitions/grh_data_w.md), $`w_n(v)=B_v+nh+h_2`$, where $`B_v`$ is the nonnegative base weight for that place. The formula for the [Row parameter at an infinite place](../definitions/grh_row_parameter.md) gives

```math
l^{\mathrm{row}}_v(p)=
\begin{cases}
\lfloor k/2\rfloor-1-p, & p+1<k,\\
-B_v-(p+2-k)h, & p+1\ge k.
\end{cases}
```

In the second branch, $`p+2-k\ge 1`$, so the truncated weight index equals $`p+2-k`$. Substitution of this index and $`h=2h_2`$ gives the displayed second value. For distinct labels $`p<q`$ in the same branch, the difference $`l^{\mathrm{row}}_v(p)-l^{\mathrm{row}}_v(q)`$ is $`q-p`$ in the first branch and $`(q-p)h`$ in the second. Across the branches, the first value is at least $`1-k\ge 2-r`$ and the second is at most $`-h`$. The difference is therefore at least $`2-r+h>0`$. This proves injectivity of the row parameter and hence of $`l_W(v,\cdot)`$. The doubled entries and $`|I|-1=r-1`$ are even, giving the required parity.

At the grid node with flag $`\mathrm{false}`$ and coordinates $`(0,0)`$, the block numbering sends $`x`$ to the double left injection of $`\beta(x)`$ by the [Bijection for the block indices of a grid node](../definitions/grh_grid_block_equiv.md). The formula for the Signs on the basis indices of $`Y_j`$ [↗](../definitions/grh_signs_y.md) therefore gives $`s_0(x)=-1`$ only if $`\beta(x)\ge k`$. For $`W_j`$, the negative signs have $`\beta(x)\ge\max\{k+j-1,0\}\ge k`$, since $`j\ge 1`$. For either sign family, take an opposite-sign pair and call the labels of its positive and negative indices $`p`$ and $`q`$, respectively. Thus $`p\ne q`$ and $`q\ge k`$. If $`p+1\ge k`$, both labels are in the second branch and the undoubled separation is $`|q-p|h\ge h`$. If $`p+1<k`$, the first value is at least $`2-r`$, while $`q+2-k\ge 2`$ gives $`l^{\mathrm{row}}_v(q)\le-2h`$. The undoubled separation is then at least $`2-r+2h>h`$. Doubling yields separation at least $`2h`$ in both cases.

The map in [Definition A.576](../definitions/grh_to_hc_param.md) leaves the vector unchanged. The injectivity, parity, and separation checks prove the gap condition at $`h`$ in Definition 8.3 of the paper at every infinite place for both sign families.

**Finite-dimensionality and trace transfer.** The space and gap conditions in the setup of Proposition 4.15 of the paper now hold for $`V=Y_0`$ and $`V'=W_j`$. For each $`V\in\{Y_0,W_j\}`$, the gap makes the type kernel a cusp kernel of order $`h_2`$ by [Lemma A.402](grh_is_cusp_kernel_param_w.md). The principal level is open by [Lemma A.148](grh_is_open_level_of.md), applied to the trivial residue subgroup at the chosen places. The [Finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md) gives $`\dim_{\mathbb C}\mathcal F_D(V)<\infty`$. Since $`\mathcal F_D^{\mathrm{good}}(V)=\mathrm{range}\rho_V({e^{\mathrm{good}}}_0)`$ is a linear subspace of $`\mathcal F_D(V)`$ by [Definition A.435](../definitions/grh_good_forms.md), both good-form spaces are finite-dimensional. The two rigidity conditions also hold, so Proposition 4.15 of the paper gives

```math
\mathrm{tr}_{\mathbb C}\bigl(H_{Y_0}(p)\bigr)
=\mathrm{tr}_{\mathbb C}\bigl(H_{W_j}(p)\bigr)
\qquad (p\in\mathcal H_D).
```

Take $`p=1`$. The action on good forms sends $`1`$ to the identity. For $`V\in\{Y_0,W_j\}`$, set $`d_V=\dim_{\mathbb C}\mathcal F_D^{\mathrm{good}}(V)\in\mathbb N`$. In a basis of this finite-dimensional space, the identity has $`d_V`$ diagonal entries equal to $`1`$, so its trace is the image of $`d_V`$ in $`\mathbb C`$, with the empty sum giving $`0`$ in dimension zero. Trace equality and injectivity of $`\mathbb N\to\mathbb C`$ give $`d_{Y_0}=d_{W_j}`$ in $`\mathbb N`$. By [Definitions A.439](../definitions/grh_data_rows.md) and [A.442](../definitions/grh_row_dim.md), this is the asserted equality

```math
\dim_{\mathbb C}\mathcal R_D=\dim_{\mathbb C}\mathcal F_D^{\mathrm{good}}(W_j)
\qquad\text{in }\mathbb N.\qquad\blacksquare
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodFormTransfer.lean#L116-L118)

```lean
lemma finrank_rows_eq_finrank_goodForms (j : D.LiftIndex) : D.rowDim =
    finrank ℂ (D.goodForms (D.spaceW j)) := by
  simpa using D.trace_heckeOnGood_eq D.hasRigidLabels_spaceY_zero (D.hasRigidLabels_spaceW j) 1
```
