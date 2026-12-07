---
type: lemma
title: "Parameter correspondence for a single step in either grid"
status: draft
source:
  kind: note
depends_on: [grh_has_gap_grid_param, grh_card_grid_index_le, grh_le_of_has_log_bound, grh_card_grid_index_mod_two, grh_entry_sign_eq]
uses_definitions: [grh_params_correspond, grh_grid_weight, grh_grid_index, grh_grid_param, grh_grid_signs, grh_grid_block_equiv, grh_data_w, grh_fock_dual_pair_std, grh_is_match_2, grh_row_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.paramsCorrespond_grid"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "154-165"
  statement_hash: "c1611b7bbd77"
  proof_hash: "12831707d45f"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Let $`m`$ be the number of theta lifts of $`D`$ and $`t`$ its natural number $`t`$. For every pair of Booleans $`d,z`$ and every $`o,i,j\in\mathbb N`$, let $`c`$ be a Boolean and let $`\ell,i',j'\in\mathbb N`$. Assume

```math
(c,\ell,i',j')=
\begin{cases}
(z,i,i+1,j),&d=\mathrm{true},\\
(\neg z,j+o,i,j+1),&d=\mathrm{false},
\end{cases}
\qquad i'\le m,\qquad j'\le m,\qquad o=0\ \text{or}\ i'=0.
```

Put $`I=I_z(i,j)`$ and $`J=I_z(i',j')`$, the [index sets of the grid nodes](../definitions/grh_grid_index.md), with $`N=|I|`$ and $`M=|J|`$. At each infinite place $`\tau`$ of the CM field $`E`$ of $`D`$, put $`W=w_{\ell+1}(\tau)`$, the [weight](../definitions/grh_data_w.md) at $`\tau`$. For $`q\in\{N,M\}`$ the [grid weight](../definitions/grh_grid_weight.md) $`\mathrm{wt}_{c,\ell}`$ of the index set of size $`q`$ is $`\gamma_q=\lfloor(q+\mathbf 1_{\neg c})/2\rfloor-W`$, with the subtraction taken in $`\mathbb Z`$. Let $`L_I=l^{o}_{z,i,j}(\tau)`$ and $`L_J=l^{o}_{z,i',j'}(\tau)`$ be the integer-valued [doubled grid parameters](../definitions/grh_grid_param.md) at the two nodes, using the common grid $`z`$ and offset $`o`$. Let $`s_I=\epsilon^{o}_{z,i,j}`$ and $`s_J=\epsilon^{o}_{z,i',j'}`$ be their [grid signs](../definitions/grh_grid_signs.md), valued in $`\{1,-1\}`$. Put $`u=-1`$ if $`d`$ is true and $`u=1`$ otherwise, so that $`uL=(-1)^dL`$ is the conditional negation.

Then the two grid parameters $`uL_I`$ and $`uL_J`$, with weights $`\gamma_N,\gamma_M`$ and signs $`s_I,s_J`$, [correspond](../definitions/grh_params_correspond.md). Explicitly, at every such $`\tau`$, the row parameter $`uL_J`$ on $`J`$ and the column parameter $`-uL_I`$ on $`I`$ both have gap $`500(M+N)^3`$. Here an integer vector $`A`$ on a finite signed set of size $`q`$ has gap $`g`$ if it is injective, each $`A(x)+q-1`$ is even, and $`|A(x)-A(y)|\ge 2g`$ whenever the signs at $`x,y`$ differ. Define the centered row and column entries by

```math
U(y)=uL_J(y)-2\gamma_N+N,\qquad V(x)=-uL_I(x)+2\gamma_M-M\qquad(y\in J,\ x\in I).
```

A row $`y`$ and a column $`x`$ are matched if $`U(y)=-V(x)`$ and $`s_J(y)s_I(x)U(y)>|M-N|`$. Every row $`y\in J`$ has a matched column or satisfies $`|U(y)|< M-N`$, and every column $`x\in I`$ has a matched row or satisfies $`|V(x)|< N-M`$. The rank differences in these conditions are integers.

## Proof

Fix an infinite place $`\tau`$ of $`E`$. The [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) in the definition of correspondence has rows $`J`$, columns $`I`$, Fock sign $`+1`$, and shifts $`\gamma_N`$ and $`-\gamma_M+M`$. Thus its centered entries are exactly $`U`$ and $`V`$ in the statement. By the definition of [matched parameters](../definitions/grh_is_match_2.md), it suffices to prove the two gap conditions and the two row and column conditions.

Let $`r`$ be the natural number $`r`$ of $`D`$, and write $`k=\max(r+1-m,0)`$ for its rank $`k`$, $`h=2r^8`$ for its gap, $`X=\log x`$ for its stored logarithm, and $`v=\mathbf 1_z`$, the numerical value of $`z`$. By the [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{z,a,b}`$, the indices at any node $`(a,b)`$ are identified with the disjoint union of a base of size $`r+v`$, a positive block family of $`a`$ blocks of size $`t+v`$, and a negative block family of $`b`$ blocks of size $`t-v`$. The block size $`t-v`$ is positive since $`t=5r`$ and $`r\ge3`$ since the data conditions make $`r`$ a positive power of $`3`$. Identify the old and new base indices by their numbers and each old block index with the index in the same family having the same block number and position in the new node. This identifies $`I`$ with the subset of $`J`$ consisting of the base and all old blocks. The remaining block has size $`\Delta=M-N=t+v`$ if $`d`$ is true and $`\Delta=t-v`$ otherwise. In particular, $`0<\Delta\le t+1`$.

The target coordinate bounds imply the source bounds because neither coordinate decreases. The offset condition for the source follows as well, since $`i\le i'`$. Therefore the [Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md) gives gap $`h`$ for both $`L_I`$ and $`L_J`$. Since negating a parameter preserves its gap, this also holds for $`-uL_I`$ and $`uL_J`$. To lower the gap to the required value, note that the data condition expressing $`s`$ as $`22`$ times a positive integer gives $`s\ge22`$, so the bound $`s\le32\log x`$ gives $`X\ge22/32`$. From the bound $`x^5\le r`$ we obtain $`r\ge\exp(5X)\ge\exp(55/16)>27`$. The last strict inequality follows already from the sum of the exponential series through degree six at $`55/16`$. Since $`r`$ is a positive power of three, $`r\ge81`$. From the bound $`m\le2\sqrt x`$, $`m\le 2\exp(X/2)\le 2\exp X`$. The block cardinalities and the coordinate bounds now give

```math
M+N\le 2(r+1)+4m(t+1)\le 48r\exp X.
```

Indeed, $`2(r+1)\le4r`$, $`t+1\le 11r/2`$, and $`\exp X\ge1`$. Using $`\exp(3X)\le\exp(5X)\le r`$ gives

```math
500(M+N)^3\le 500\cdot48^3r^4\le 2r^8=h,
```

where the last inequality follows from $`500\cdot48^3\le 2\cdot81^4`$. Since a gap $`h`$ implies every smaller gap, both required gap conditions follow.

For the matching, abbreviate $`w_a=w_a(\tau)`$ and $`\rho_b=l^{\mathrm{row}}_\tau(b)`$, the [row parameter](../definitions/grh_row_parameter.md). The definition of the weight gives $`w_a\ge h/2`$ and $`w_a-w_b=(a-b)h`$, with the differences taken in $`\mathbb Z`$. On a node $`(a,b)`$ write $`Y`$ for the integer vector before the final shift in the definition of the doubled grid parameter. Its value is $`2\rho_e`$ at base index $`e`$. At position $`f`$ in block $`p`$, with block numbers and positions starting at zero, its value is $`2w_{p+1}+t-1-2f`$ in the positive family and $`t-1-2(w_{p+1+o}+v)-2f`$ in the negative family. The final shift adds $`1`$ if $`z`$ is true and subtracts $`(a+b)\bmod 2`$ otherwise.

Set $`\delta(q)=q-2\lfloor(q+\mathbf 1_{\neg c})/2\rfloor`$, so $`\delta(q)=q\bmod 2`$ for $`c`$ true and $`\delta(q)=-(q\bmod 2)`$ for $`c`$ false. Then $`U=uL_J+2W+\delta(N)`$ and $`-V=uL_I+2W+\delta(M)`$. We claim that on their respective nodes these are both given by the formula $`u(Y+v)+2W`$. If $`z`$ is true, the [parity of the grid index cardinality](grh_card_grid_index_mod_two.md) makes both cardinalities even, so the two $`\delta`$ terms vanish and the grid shift is $`+1`$. If $`z`$ is false, put $`p=(i+j)\bmod 2`$. The parities of $`N,M`$ are $`1-p,p`$, respectively, and the grid parameters subtract $`p`$ on the source and $`1-p`$ on the target. The step rule gives $`c=\neg d`$ in this grid, so $`\delta(q)=u(q\bmod 2)`$. Thus the subtraction in $`uL_J`$ is canceled by $`\delta(N)`$ and the subtraction in $`uL_I`$ by $`\delta(M)`$. This proves the formula in both grids. In particular, every common index has $`U=-V`$ under the identification above because its $`Y`$ value is unchanged.

Consider first a row in the new block. If $`d`$ is true, the block is positive with number $`i=\ell`$, and its position $`f`$ has $`U=-(t+v-1)+2f`$ for $`0\le f< t+v`$. If $`d`$ is false, the block is negative with number $`j`$, so its weight index is $`j+1+o=\ell+1`$. Its position $`f`$ has $`U=t-v-1-2f`$ for $`0\le f< t-v`$. In either case $`|U|\le\Delta-1`$, which gives the required row alternative.

Next consider an old block. Its signs on both nodes are $`+1`$ by the definition of the grid signs. In the positive family, $`Y+v`$ equals $`2w_{p+1}`$ plus a term of absolute value at most $`t+v-1`$. In the negative family, it equals $`-2w_{p+1+o}`$ plus a term of absolute value at most $`t-v-1`$. Both error bounds are at most $`t`$. When $`d`$ is true, the expression $`u(Y+v)+2W`$ has weight part $`2(W-w_{p+1})`$ in an old positive block and $`2(W+w_{p+1+o})`$ in an old negative block. The first is at least $`2h`$ because $`p< i`$ and $`W=w_{i+1}`$. The second is at least $`2h`$ because both weights are at least $`h/2`$. When $`d`$ is false, the weight part is $`2(W+w_{p+1})`$ in an old positive block and $`2(W-w_{p+1+o})`$ in an old negative block. The sum gives the same lower bound, and the difference gives it because $`p< j`$ and $`W=w_{j+1+o}`$. Thus every old block has $`U\ge 2h-t>\Delta`$, so its identified row and column are matched.

Finally, at a common base index $`e`$, set $`a_0=\max(e+1-k,0)`$. By the [parity formula for the entry sign](grh_entry_sign_eq.md), its sign at second coordinate $`b`$ is

```math
(-1)^{o+a_0+\min(\max(a_0-o,0),b)}.
```

If $`d`$ is true, $`j'=j`$ and the two signs have product $`+1`$. The formula for $`\rho_e`$ gives $`2\rho_e\le k`$. In its first branch this follows from $`\rho_e=\lfloor k/2\rfloor-1-e`$, and in its second branch it follows from $`\rho_e=h/2-w_{e+2-k}\le0`$. Hence $`U=2W-2\rho_e-v\ge h-k-1>\Delta`$.

If $`d`$ is false, $`j'=j+1`$. The product of the signs is $`-1`$ exactly when $`a_0>o+j`$, since that is exactly when the minimum in the sign exponent increases by one. In the branch $`e+1< k`$, we have $`a_0=0`$ and $`2\rho_e\ge-k`$, since $`e\le k-2`$. Thus the sign product is $`+1`$ and $`U=2W+2\rho_e+v\ge h-k>\Delta`$. In the branch $`e+1\ge k`$, we have $`e+2-k=a_0+1`$, so

```math
U=2W+h-2w_{a_0+1}+v=h+2(j+o-a_0)h+v.
```

If $`a_0\le o+j`$ then $`U\ge h`$ and the sign product is $`+1`$. If $`a_0>o+j`$ then $`U\le-h+v`$ and the sign product is $`-1`$. In both cases the product of the signs times $`U`$ is at least $`h-1>\Delta`$. All strict numerical comparisons used for old indices follow from $`h=2r^8`$, $`k\le r+1`$, $`\Delta\le 5r+1`$, and $`r\ge81`$.

Every column now has a matched row at its identified index. Each row either has the matched column at its common index or belongs to the new block, where $`|U|< M-N`$. These are the two remaining conditions of matching at $`\tau`$. Since $`\tau`$ was arbitrary, the two parameters correspond.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L154-L165)

```lean
/-- Every step of either grid is an edge (`ParamsCorrespond`): from (i,j) to (i+1,j) with both
parameters negated, or to (i,j+1) with them unchanged, provided the target indices i', j'
are at most m and o = 0 or i' = 0. -/
lemma paramsCorrespond_grid d z o i j {c l i' j'} (e : (c, l, i', j') = bif d then (z, i, i + 1,
  j) else (!z, j + o, i, j + 1)) (hi : i' ≤ D.m := by lia) (hj : j' ≤ D.m := by lia) (H : o = 0 ∨
  i' = 0 := by lia) : ParamsCorrespond (D.gridWeight c l (D.GridIndex z i j))
  (D.gridWeight c l (D.GridIndex z i' j')) (negIf d (D.gridParam z o i j))
  (negIf d (D.gridParam z o i' j')) (D.gridSigns z o i j) (D.gridSigns z o i' j') := fun τ ↦ by
  refine ⟨?_, .neg ?_, ?_, ?_⟩
  iterate 2 exact .mono (d.rec id .neg (D.hasGap_gridParam τ _ _ _ _ (by lia))) (by
    grw [card_gridIndex_le, card_gridIndex_le] <;> first | lia | use D.le_of_hasLogBound)
  all_goals cases d <;> cases e <;> simp_rw [reindex_equiv D.gridBlockEquiv.symm] <;> use Sum.rec
              (Sum.rec (.inl ⟨.inl <| .inl ·, ?_⟩) fun (l, y) ↦ (em _).imp (⟨.inl <| .inr
    ⟨⟨l, ·⟩, y⟩, ?_⟩) ?_) (fun (l, y) ↦ (em _).imp (⟨.inr ⟨⟨l, ·⟩, y⟩, ?_⟩) ?_) <;> push_cast
    [typevec, apply_ite Units.val] <;> grind -linarith [D.card_gridIndex_mod_two z i j]
```
