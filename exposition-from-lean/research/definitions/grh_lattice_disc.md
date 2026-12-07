---
type: definition
title: "Discriminant of a Class Lattice Restricted to a Subspace"
status: draft
depends_on: [grh_sublattice_disc, grh_filling_classes, grh_lat_middle, grh_sublattice_basis, grh_gen_index_2, grh_class_coord_x0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.latticeDisc"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "331-331"
  statement_hash: "999eeee38993"
  proof_hash: "f77764914cfa"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak{s}`$ be a shape with finite index set $`\kappa`$, let $`S`$ be a filling of shape $`\mathfrak{s}`$ over $`E`$, and write $`X_0=E^\kappa`$. For each $`c\in\mathcal C_S`$, the [class set](grh_filling_classes.md) (the double-coset space for the standard unitary group on $`X_0`$ and the column level of $`S`$), the definition gives a real-valued function on all $`E`$-linear subspaces $`V\subseteq X_0`$.

Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles and $`\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place. Let $`g_c`$ be the chosen finite adelic unitary representative of $`c`$. The [class coordinate matrix](grh_class_coord_x0.md) on $`X_0`$, $`H_c=B_c^{-1}|_{X_0}`$, expresses the standard basis of $`X_0`$ in the middle lattice basis of $`c`$. Its rows are indexed by $`\kappa\sqcup\{z\}`$ and its columns by $`\kappa`$. Write $`p=\bar\pi\in A^\times`$ for the filling idele, with CM conjugate $`\overline p`$ and $`p\overline p=N`$, where $`N`$ is the split prime of $`S`$ viewed in $`A`$. Let $`k_0`$ be the distinguished index of the shape, $`e_{k_0}`$ the corresponding standard coordinate column, and $`D`$ the diagonal matrix with entry $`\overline p`$ at $`k_0`$ and $`1`$ elsewhere. Then

```math
H_c=M g_c^{-1},
\qquad
M=\begin{pmatrix}D\\-p^{-1}e_{k_0}^{\mathsf T}\end{pmatrix}.
```

Let $`J=T^{\mathrm{lat}}_{S,A}`$ be the [Gram matrix in the middle lattice basis](grh_lat_middle.md), and let $`*`$ denote conjugate transpose for the finite adelic involution. The columns of $`M`$ away from $`k_0`$ are standard coordinate columns, orthonormal for $`J`$ and orthogonal to the $`k_0`$ column. On the rows $`k_0`$ and $`z`$, that column has entries $`\overline p`$ and $`-p^{-1}`$ and the corresponding block of $`J`$ is $`\begin{pmatrix}0&-1\\-1&-N\end{pmatrix}`$. Its self-pairing is $`1+1-N/(p\overline p)=1`$. Thus $`M^*JM=I_\kappa`$, and the unitarity of $`g_c`$ gives $`(H_c^*J)H_c=I_\kappa`$, the [Gram identity for the class coordinates](../assets/grh_gram_class_coord_x0.md) of $`X_0`$. Hence $`H_c^*J`$ is the left inverse used in the construction.

Write $`\iota`$ for the diagonal embedding of $`E`$ into $`A`$, applied entrywise to vectors and matrices. In $`X_0`$ coordinates the class lattice is $`L_c=\{x\in X_0\mid H_c\iota(x)\in\widehat{\mathcal O}_E^{\kappa\sqcup\{z\}}\}`$.

For a subspace $`V`$, set $`d=\dim_E V`$ and let $`m=B_{H_c}(V)`$ be the [chosen adelic basis matrix](grh_sublattice_basis.md) of $`V`$, whose existence follows from that left-inverse identity. It has rows indexed by $`\kappa`$ and columns indexed by $`\{0,\ldots,d-1\}`$. It has the form $`m=\iota(y)a`$, where $`y`$ is a basis matrix of $`V`$ over $`E`$ and $`a\in\mathrm{GL}_d(A)`$. The matrix $`H_c m`$ has entries in $`\widehat{\mathcal O}_E`$ and has a left inverse with entries in the same ring.

The value of the function, denoted $`\mathrm{disc}(L_c\cap V)`$, is the [discriminant of the sublattice](grh_sublattice_disc.md)

```math
\mathrm{disc}(L_c\cap V)=\sqrt{\mathrm{ind}_A\!\left(\det(m^*m)\right)}.
```

Here the [generalised index](grh_gen_index_2.md) $`\mathrm{ind}_A`$ sends an adelic unit $`t`$ to $`c_t^{-1}`$, where $`\mu(tU)=c_t\mu(U)`$ for additive Haar measure $`\mu`$ and measurable $`U\subseteq A`$, and sends a nonunit to $`0`$. The square root is the real square root. For $`V=0`$ the Gram matrix is empty, its determinant is $`1`$, and the value is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L331-L331)

```lean
/-- For a class c, the function sending a subspace V of X₀ to the discriminant
`Filling.sublatticeDisc` of L_c ∩ V, L_c the part in X₀ of the lattice of c. -/
def latticeDisc := sublatticeDisc (S.gram_classCoordX₀ c)
```
