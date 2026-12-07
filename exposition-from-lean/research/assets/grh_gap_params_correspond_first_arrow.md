---
type: lemma
title: "Parameter correspondences for the first arrow of a grid triangle"
status: draft
source:
  kind: note
depends_on: [grh_params_correspond_grid, grh_card_grid_index_mod_two]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_phi, grh_grid_index, grh_grid_weight, grh_grid_param, grh_grid_signs, grh_params_correspond, grh_data_k, grh_data_w, grh_is_match_2, grh_row_parameter]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.paramsCorrespond_first_arrow"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "167-176"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts and set $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of its CM field. Let $`z`$ be a Boolean and $`i,j\in\mathbb N`$ with $`i+j< m`$. For $`n\in\mathbb N`$ and $`\tau\in\Phi`$ put

```math
\delta_n(\tau)=|I_z(0,n)|-\mathrm{wt}_{\neg z,i}\bigl(I_z(0,n)\bigr)(\tau),
```

where $`I_z(0,n)`$ is the [grid index set](../definitions/grh_grid_index.md) and $`\mathrm{wt}`$ is the [grid weight](../definitions/grh_grid_weight.md). For $`o,j_1,o',j_2\in\mathbb N`$ let $`C(o,j_1;o',j_2)`$ be the statement that $`-l^{o}_{z,0,j_1}`$ and $`-l^{o'}_{z,0,j_2}`$ [correspond](../definitions/grh_params_correspond.md) for the signs $`\epsilon^{o}_{z,0,j_1}`$, $`\epsilon^{o'}_{z,0,j_2}`$ and the weights $`\delta_{j_1}`$, $`\delta_{j_2}`$, where $`l^{o}_{z,0,j}`$ is the [grid parameter](../definitions/grh_grid_param.md) and $`\epsilon^{o}_{z,0,j}`$ the [grid signs](../definitions/grh_grid_signs.md). Then

```math
C(i+1,j;\ i,j+1)\qquad\text{and}\qquad C(i,j+1;\ i+1,j)
```

both hold.

## Proof

Fix $`\tau\in\Phi`$; all statements below are at this place. Write $`r`$ for the row rank, $`t=5r`$, $`h_2=r^8`$, $`h=2h_2`$, $`k=\max(r+1-m,0)\le r+1`$ for the [column rank](../definitions/grh_data_k.md), $`v=1`$ if $`z`$ is true and $`v=0`$ otherwise, $`w_a=w_a(\tau)`$ for the [weights](../definitions/grh_data_w.md), so that $`w_a\ge h_2`$ and $`w_a-w_b=(a-b)h`$, and $`W=w_{i+1}`$. Since $`r\ge3`$ is a power of $`3`$, $`h`$ is much larger than $`t+k`$. Put $`N_n=|I_z(0,n)|`$; then $`N_{j+1}-N_j=t-v`$, the size of the block added in passing from $`(0,j)`$ to $`(0,j+1)`$.

**Gap conditions.** For every offset $`o`$, [the correspondence along grid steps](grh_params_correspond_grid.md) with $`d=\mathrm{false}`$ and the step from $`(z,0,j)`$ to $`(z,0,j+1)`$ (allowed since $`j+1\le m`$ and the new first coordinate is $`0`$) shows that $`l^o_{z,0,j+1}`$ and $`-l^o_{z,0,j}`$ have gap $`500(N_j+N_{j+1})^3`$ for the signs $`\epsilon^o_{z,0,j+1}`$ and $`\epsilon^o_{z,0,j}`$. A gap is preserved under negation. Taking $`o=i`$ and $`o=i+1`$, this gives the two gap requirements of the [matching condition](../definitions/grh_is_match_2.md) in both assertions, since in each of them the size bound is $`500(N_j+N_{j+1})^3`$.

**The centred parameters.** Write $`Y^o_n`$ for the integer vector on $`I_z(0,n)`$ before the final shift in the [grid parameter](../definitions/grh_grid_param.md): its value is $`2\rho_e`$ at the base label $`e`$, with $`\rho_e`$ the [row parameter](../definitions/grh_row_parameter.md), and $`t-1-2(w_{p+1+o}+v)-2f`$ at position $`f< t-v`$ of block $`p< n`$ of the negative family (there are no positive blocks at first coordinate $`0`$). The final shift adds $`1`$ if $`z`$ is true and subtracts $`n\bmod2`$ if $`z`$ is false. By the [grid weight](../definitions/grh_grid_weight.md), $`\delta_n=N_n-\lfloor(N_n+\mathbf 1_z)/2\rfloor+W`$; by [the parity of the grid index sets](grh_card_grid_index_mod_two.md), $`N_n`$ is even if $`z`$ is true and $`N_n\equiv n+1\pmod2`$ if $`z`$ is false. Hence

```math
-2\delta_n+N_n=-2W-(1-v)\,(N_n\bmod2),\qquad 2\delta_n-N_n=2W+(1-v)\,(N_n\bmod2).
```

In the first assertion, $`C(i+1,j;i,j+1)`$, the rows are $`J=I_z(0,j+1)`$ and the columns $`I=I_z(0,j)`$, and by the [definition of correspondence](../definitions/grh_params_correspond.md) the centred entries are $`X=-l^i_{z,0,j+1}-2\delta_j+N_j`$ and $`Y=l^{i+1}_{z,0,j}+2\delta_{j+1}-N_{j+1}`$. Inserting the shifts and the parities, the parity terms cancel in both grids and

```math
X=-(Y^i_{j+1}+v)-2W,\qquad -Y=-(Y^{i+1}_j+v)-2W .
```

In the second assertion, $`C(i,j+1;i+1,j)`$, the rows are $`I_z(0,j)`$ and the columns $`I_z(0,j+1)`$, and the same computation gives $`X=-(Y^{i+1}_j+v)-2W`$ and $`-Y=-(Y^i_{j+1}+v)-2W`$. So in both assertions a row and a column have $`X=-Y`$ exactly when the vectors $`Y^i_{j+1}`$ and $`Y^{i+1}_j`$ take the same value at them.

**Identification.** Identify a base label of $`I_z(0,j)`$ with the same base label of $`I_z(0,j+1)`$, and position $`f`$ of block $`p`$ of $`I_z(0,j)`$ with position $`f`$ of block $`p+1`$ of $`I_z(0,j+1)`$. Since $`Y^{i+1}_j`$ at block $`p`$ involves $`w_{p+2+i}`$, as does $`Y^i_{j+1}`$ at block $`p+1`$, the two vectors agree at identified indices. The only indices of $`I_z(0,j+1)`$ not in the image are those of block $`0`$, of size $`t-v=|N_{j+1}-N_j|`$. For an index $`\xi`$ of $`I_z(0,j+1)`$ put $`Z(\xi)=-(Y^i_{j+1}(\xi)+v)-2W`$; this is the row entry $`X`$ at $`\xi`$ in the first assertion, and the row entry $`X`$ at the identified index in the second. Let $`\eta`$ be the product of the [grid signs](../definitions/grh_grid_signs.md) $`\epsilon^i_{z,0,j+1}`$ and $`\epsilon^{i+1}_{z,0,j}`$ at a pair of identified indices. It remains to show $`\eta Z>t-v`$ at every identified pair, and $`|Z|< t-v`$ on block $`0`$.

*Block $`0`$.* At position $`f`$, $`Z=2(w_{i+1}-W)-(t-1-v-2f)=-(t-1-v-2f)`$, so $`|Z|\le t-1-v< t-v`$. This gives the row alternative in the first assertion and the column alternative in the second (where the column entry is $`Y=-Z`$ there).

*Old blocks.* The signs are $`+1`$, so $`\eta=1`$, and at position $`f`$ of block $`p+1`$, $`Z=2(w_{p+2+i}-w_{i+1})-(t-1-v-2f)\ge2h-t>t-v`$.

*Base labels.* At base label $`e`$ put $`a_0=\max(e+1-k,0)`$. The two signs are $`(-1)^{i+a_0+\min(\max(a_0-i,0),j+1)}`$ and $`(-1)^{i+1+a_0+\min(\max(a_0-i-1,0),j)}`$, and a direct check of the cases $`a_0\le i`$, $`i< a_0\le i+j+1`$ and $`a_0>i+j+1`$ gives $`\eta=-1`$ if $`a_0\le i`$ and $`\eta=1`$ if $`a_0>i`$. Here $`Z=-2\rho_e-v-2W`$. If $`e+1< k`$, then $`a_0=0`$, $`\eta=-1`$ and $`2\rho_e=2\lfloor k/2\rfloor-2-2e\ge-k`$, so $`\eta Z\ge2W-k\ge h-k>t`$. If $`e+1\ge k`$, then $`\rho_e=h_2-w_{a_0+1}`$ and $`Z=2(a_0-i)h-h-v`$. For $`a_0>i`$ this gives $`\eta Z\ge h-v>t`$, and for $`a_0\le i`$ it gives $`\eta Z\ge h+v>t`$.

Thus in both assertions every column is matched to the row at its identified index or (in the second assertion) lies in block $`0`$ with $`|Y|< N_{j+1}-N_j`$, and every row is matched to the column at its identified index or (in the first assertion) lies in block $`0`$ with $`|X|< N_{j+1}-N_j`$. Together with the gap conditions, these are the conditions of matching at $`\tau`$, and $`\tau`$ was arbitrary.

## Formalization

```lean
lemma paramsCorrespond_first_arrow z (h : i + j < D.m) :
    let δ n τ := card (D.GridIndex z 0 n) - D.gridWeight (!z) (0 + i) (D.GridIndex z 0 n) τ
    let P o j o' j' := ParamsCorrespond (δ j) (δ j') (-D.gridParam z o 0 j) (-D.gridParam z o' 0 j')
      (D.gridSigns z o 0 j)
      (D.gridSigns z o' 0 j'); P (i + 1) j i (j + 1) ∧ P i (j + 1) (i + 1) j :=
```
