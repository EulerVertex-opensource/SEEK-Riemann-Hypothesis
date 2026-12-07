---
type: definition
title: "Hermitian space with an adelic frame at a grid node"
status: draft
depends_on: [grh_space_2, grh_data_e, grh_grid_signs, grh_space_y, grh_signed_space, grh_data_2, grh_row_index, grh_grid_index, grh_grid_block_equiv, grh_entry_sign, grh_to_adele_2, grh_std_form_2, grh_norm_neg_one_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridSpace"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "68-71"
  statement_hash: "e8257189e566"
  proof_hash: "e35724b20dc8"
uses_definitions: []
---

## Statement

Fix parameters $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$. Let $`E`$ be the [CM field attached](grh_data_e.md) to $`D`$, the field of $`P`$ at the exponent $`s`$ of $`D`$, with the CM type specified by $`P`$. The definition takes, in order, an offset $`o\in\mathbb N`$, a grid selector $`z\in\{\mathrm{false},\mathrm{true}\}`$, and node coordinates $`i,j\in\mathbb N`$. Write $`\delta=0`$ for $`z=\mathrm{false}`$ and $`\delta=1`$ for $`z=\mathrm{true}`$. The operation $`a\mathbin{\dot{-}} b`$ denotes natural-number subtraction truncated at zero.

Let $`R=I_Y`$ be the [row index set](grh_row_index.md), the basis index set of $`Y_0`$, and put $`t=5r`$, where $`r`$ is the row rank of $`D`$. Write $`B_q(S,T)`$ for the iterated disjoint union defined by $`B_0(S,T)=S`$ and $`B_{q+1}(S,T)=B_q(S,T)\sqcup T`$. With $`[q]=\{0,\ldots,q-1\}`$, the finite [index set of the grid node](grh_grid_index.md) is

```math
I=I_z(i,j)=B_j\!\left(B_i\!\left(B_\delta(R,\{*\}),[t+\delta]\right),[t\mathbin{\dot{-}}\delta]\right).
```

The [sign family](grh_grid_signs.md) $`\sigma=\epsilon^{o}_{z,i,j}`$ takes values in $`\mathbb Z^\times=\{1,-1\}`$. Under the [block numbering](grh_grid_block_equiv.md) $`\beta_{z,i,j}`$, the base indices are labelled by $`p\in[r+\delta]`$, and the other indices lie in $`i`$ blocks of size $`t+\delta`$ and $`j`$ blocks of size $`t\mathbin{\dot{-}}\delta`$. A base index labelled by $`p`$ has sign

```math
(-1)^{o+a+\min(a\mathbin{\dot{-}} o,j)},\qquad a=(p+1)\mathbin{\dot{-}} k,\qquad k=(r+1)\mathbin{\dot{-}} m,
```

with $`p`$ read as a natural number and $`m`$ the number of theta lifts of $`D`$. All indices in the added blocks have sign $`1`$. At $`j=0`$, the [entry sign](grh_entry_sign.md) $`\mathrm{sgn}_{o,j}`$ implements the same formula by negating the sign each time the offset increases by one.

We write $`V^{(o)}_z(i,j)`$ for the resulting [Hermitian space with a chosen adelic point](grh_space_2.md), and $`V_z(i,j)=V^{(0)}_z(i,j)`$. It has a matrix $`J\in\mathrm{Mat}_{I\times I}(E)`$ and an adelic frame $`x\in\mathrm{GL}_I(\mathbb A_E)`$, and it is required that

```math
x^*\,\iota(J)\,x=J_{\sigma,\mathbb A}.
```

Here $`\iota`$ applies the [diagonal embedding](grh_to_adele_2.md) $`E\hookrightarrow\mathbb A_E`$ to each entry, using the chosen complex embedding at each infinite place and the canonical map to the finite adeles. The symbol $`*`$ denotes conjugate transpose. The right-hand side is the [standard form](grh_std_form_2.md), $`\mathrm{diag}(\sigma)`$ at every infinite place and the identity at the finite places.

Let $`Y_j`$ denote the [chosen framed space](grh_space_y.md) on the indices of $`Y`$, chosen from an existence statement. Let $`\varepsilon_{\mathbb A}=(1,\varepsilon)`$ denote the [chosen idele of norm](grh_norm_neg_one_idele.md) $`-1`$, whose infinite components are $`1`$ and whose integral finite part $`\varepsilon`$ satisfies $`\bar\varepsilon\varepsilon=-1`$. The matrix and frame of $`V^{(o)}_z(i,j)`$ are specified by the following cases.

- If $`(o,z,i,j)=(0,\mathrm{true},0,0)`$, take the direct sum of $`Y_0`$ and the one-point space with matrix and frame both $`[1]`$. Thus $`J=\mathrm{diag}(J_{Y_0},1)`$ and $`x=\mathrm{diag}(x_{Y_0},1)`$. The index bijection is the identity on $`R\sqcup\{*\}`$, and the [signs at the zero-offset grid node](../assets/grh_grid_signs_zero.md) $`Z_{0,0}`$ identify the concatenated sign family with the required grid signs.
- If $`o=0`$, $`z=\mathrm{false}`$ and $`i=0`$, take $`Y_j`$ with its matrix and adelic frame.
- If $`o=q+1`$ and $`i=j=0`$, for either value of $`z`$, take $`(J,x)=(-J_q,\varepsilon_{\mathbb A}x_q)`$, where $`(J_q,x_q)`$ is the matrix and frame at $`(q,z,0,0)`$. This operation negates the sign family.
- In every remaining case, take the [signed diagonal space](grh_signed_space.md) $`I_\sigma`$: $`J=\mathrm{diag}(\sigma)`$, and let $`x`$ be diagonal with entry $`1`$ at an index of sign $`1`$ and entry $`\varepsilon_{\mathbb A}`$ at an index of sign $`-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L68-L71)

```lean
/-- The hermitian space at node (i, j) of grid z, offset o: for o = 0, Y_j at (0, j) in V and Y₀
⊕ ⟨1⟩ at (0, 0) in Z; for o > 0, at (0, 0) the opposite of that for o − 1; otherwise
`signedSpace`. -/
def gridSpace : ∀ o z i j, Space D.E _ (D.gridSigns z o i j)
  | 0, true, 0, 0 => ((D.spaceY 0).sum (signedSpace ..)).reindex (.refl _) D.gridSigns_zero.symm
  | 0, false, 0, j => D.spaceY j | _ + 1, _, 0, 0 => (gridSpace ..).neg | _, _, _, _ =>
    signedSpace ..
```
