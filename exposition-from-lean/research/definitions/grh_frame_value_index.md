---
type: definition
title: "Relative index of the frame-value modules"
status: draft
depends_on: [grh_lat_middle, grh_frame_middle, grh_class_coord_x0, grh_sublattice_basis, grh_filling_classes, grh_filling_g_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameValueIndex"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "335-337"
  statement_hash: "9fbc98ed6966"
  proof_hash: "c71f2c990557"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Write $`A=\mathbb A_{E,f}`$ for its finite adele ring and $`O=\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a filling datum $`S`$ over $`E`$ of shape $`\mathfrak s`$, with prime parameter $`N`$.

Set $`I=\kappa\sqcup\{z\}`$ and $`F=\{0,\ldots,\rho\}`$. Let $`T=T^{\mathrm{lat}}_{S,A}`$ be the [middle Gram matrix in the lattice basis](grh_lat_middle.md) on $`I`$. Its $`\kappa\times\kappa`$ block is diagonal with diagonal entries $`1`$ except for a $`0`$ at $`k_0`$. The entries $`T_{k_0,z}`$ and $`T_{z,k_0}`$ are $`-1`$, the other entries between $`\kappa`$ and $`z`$ are zero, and $`T_{z,z}=-N`$. Let $`J`$ be the full split Gram matrix with middle block $`T`$ and identity blocks pairing the first and last $`\rho`$ basis vectors. Write $`f=(e_1,\ldots,e_\rho,z)`$ for the ordered frame indexed by $`F`$. The superscript $`^*`$ denotes conjugate transpose for the CM involution on $`A`$.

Take $`c\in\mathcal C_S=\Gamma_f\backslash G_f/K_c`$, the [class set](grh_filling_classes.md), where $`G_f=\{g\in\mathrm{GL}_{\kappa}(A):g^*g=1\}`$, $`\Gamma_f`$ is the finite adelic image of the rational unitary group of the standard form on $`E^\kappa`$, and $`K_c`$ is the column level from $`S`$. Take $`k\in G^{\mathrm{lat}}_f=\{g\in\mathrm{GL}(A):g^*Jg=J\}`$, the [finite adelic unitary group](grh_filling_g_fin.md) on the full split coordinate space, then $`a\in A^\times`$ and an $`E`$-linear subspace $`V\subseteq E^\kappa`$. Let $`C=B_c^{-1}|_{X_0}`$ be the [class coordinates restricted](grh_class_coord_x0.md) to $`X_0`$. This is the middle base-change matrix for the conjugate generator $`\bar\pi`$ of the filling multiplied on the right by the inverse matrix of the chosen representative of $`c`$. Writing $`p=\bar\pi`$, the base-change matrix has the standard coordinate column at each $`i\in\kappa\setminus\{k_0\}`$ and has entries $`\bar p`$ at row $`k_0`$ and $`-p^{-1}`$ at row $`z`$ in column $`k_0`$, with all other entries in that column zero.

Let $`B=B_C(V)`$ be the [chosen adelic basis matrix](grh_sublattice_basis.md) of $`V`$ for $`C`$, which uses the left-inverse identity $`C^*TC=1`$. With $`d=\dim_E V`$, this is the chosen $`\kappa\times\{0,\ldots,d-1\}`$ matrix over $`A`$ such that $`CB`$ has entries in $`O`$ and a left inverse over $`O`$, and $`B=\iota(Y)U`$ for a basis matrix $`Y`$ of $`V`$ over $`E`$ and $`U\in\mathrm{GL}_d(A)`$. Here $`\iota`$ embeds the entries of $`Y`$ into $`A`$.

Let $`P=k_{I,f}`$ be the submatrix of $`k`$ with middle rows and frame columns, that is, the [middle coordinates](grh_frame_middle.md) $`(kf)_{\mathrm{mid}}`$ of the frame image. Let $`Q`$ be the first $`\rho`$ rows of $`(Jk)_{f,f}`$, with all frame columns retained. For a matrix $`D`$ with row set $`F`$, write $`\mathrm{col}_O(D)`$ for the $`O`$-span of its columns in $`A^F`$, its column lattice. Define

```math
M=\mathrm{col}_O(P^*TCB),\qquad M'=\mathrm{col}_O(Q^*).
```

The frame-value index, denoted $`o_c(k,a,V)`$, is the additive-group index

```math
o_c(k,a,V)=[M:M\cap aM'].
```

Here $`aM'`$ is obtained by multiplying each vector in $`M'`$ by $`a`$. The value is the cardinality of the additive quotient $`M/(M\cap aM')`$ when finite and is $`0`$ when that quotient is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L335-L337)

```lean
/-- The index [M : M ∩ aM'] (0 if infinite): M consists of the (h(kf_l, y))_l for integral y in
h_c⁻¹(V ⊗ 𝔸_f), V ⊂ X₀; M' is spanned by the (h(kf_l, e_i))_l. -/
def frameValueIndex (a : (𝔸f E)ˣ) V := submoduleIndex (a • colLattice _
  (xRows ((S.latMiddle _).frameGram k))ᴴ) (colLattice (Ô E) ((frameMiddle k.1.1)ᴴ * S.latMiddle
  (𝔸f E) * (S.classCoordX₀ c * (sublatticeBasis (gram_classCoordX₀ c) V).1)))
```
