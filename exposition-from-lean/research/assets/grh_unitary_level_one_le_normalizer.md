---
type: lemma
title: "Conjugation by level-one elements preserves the unitary congruence subgroup"
status: draft
source:
  kind: note
  location: "Appendix A, item A.51 of the paper"
depends_on: []
uses_definitions: [grh_is_int_matrix]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "unitaryLevel_one_le_normalizer"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "66-68"
---

## Statement

Let $`A`$ be a commutative ring with a star-ring structure, let $`R\subseteq A`$ be a subring, let $`n`$ be a finite index type, let $`u\in A^\times`$, and let $`J\in\mathrm{Mat}_{n\times n}(A)`$. Write $`U(J)\leq\mathrm{GL}_n(A)`$ for the unitary stabilizer of the matrix, and write $`G_R`$ for the image of $`\mathrm{GL}_n(R)`$ under the inclusion into $`\mathrm{GL}_n(A)`$. For $`v\in A^\times`$, put

```math
K_R(v,J)=\{g\in U(J):g\in G_R\text{ and every entry of }v^{-1}(g-I)\text{ belongs to }R\}.
```

Here scalar multiplication uses the image in $`A`$ of the unit $`v^{-1}`$. Matrices and their underlying general linear group elements are identified in this notation. For every $`x,y\in U(J)`$, if $`y\in K_R(1,J)`$, then

```math
x\in K_R(u,J)\quad\Longrightarrow\quad yxy^{-1}\in K_R(u,J).
```

## Proof

Fix $`x,y\in U(J)`$ and suppose first that $`y\in K_R(1,J)`$ and then that $`x\in K_R(u,J)`$. The definition of the congruence subgroups gives $`y,x\in G_R`$ and shows that the matrix

```math
B=u^{-1}(x-I)
```

has all entries in $`R`$.

Since $`G_R`$ is the image of a group homomorphism, it is a subgroup. Consequently $`yxy^{-1}\in G_R`$. Likewise, $`U(J)`$ is a subgroup, so $`yxy^{-1}\in U(J)`$.

Both $`y`$ and $`y^{-1}`$ have entries in $`R`$: an element of $`G_R`$ is the image of an invertible matrix over $`R`$, and its inverse is the image of that matrix's inverse. These are precisely the conclusions of the two results on subring entries of the matrix and of its inverse, respectively.

Using $`yy^{-1}=I`$ and the commutativity of $`A`$, we obtain

```math
u^{-1}(yxy^{-1}-I)
=u^{-1}\bigl(y(x-I)y^{-1}\bigr)
=y\bigl(u^{-1}(x-I)\bigr)y^{-1}
=yBy^{-1}.
```

With $`A,R,n`$ as above, let $`U,V\in\mathrm{Mat}_{n\times n}(A)`$ have all their entries in $`R`$. Thus $`U_{ik}\in R`$ and $`V_{kj}\in R`$ for all $`i,j,k\in n`$, or equivalently $`\mathrm{IsIntMatrix}(R,U)`$ and $`\mathrm{IsIntMatrix}(R,V)`$ by [Matrices with entries in a subring](../definitions/grh_is_int_matrix.md).

If $`n=\emptyset`$, there are no pairs $`(i,j)\in n\times n`$, so the assertion for $`UV`$ holds vacuously. Otherwise, fix arbitrary $`i,j\in n`$. By the definition of matrix multiplication over $`A`$ on the finite index type $`n`$, the $`(i,j)`$-entry of $`UV`$ is the finite sum

```math
(UV)_{ij}=\sum_{k\in n}U_{ik}V_{kj}.
```

For each $`k\in n`$, both $`U_{ik}`$ and $`V_{kj}`$ belong to $`R`$ by hypothesis. Since $`R`$ is a subring of $`A`$, it is closed under multiplication in $`A`$, so $`U_{ik}V_{kj}\in R`$ for every $`k\in n`$. Also, $`0\in R`$ and $`R`$ is closed under addition in $`A`$. Induction on the cardinality of a finite index set therefore shows that any finite sum of elements of $`R`$ lies in $`R`$. Consequently,

```math
(UV)_{ij}=\sum_{k\in n}U_{ik}V_{kj}\in R.
```

Since $`i,j`$ were arbitrary, every entry of $`UV`$ lies in $`R`$, so $`\mathrm{IsIntMatrix}(R,UV)`$ holds.

Applying this argument first to $`y`$ and $`B`$ gives that every entry of $`yB`$ lies in $`R`$. Applying it to $`yB`$ and $`y^{-1}`$ gives that every entry of $`yBy^{-1}`$ lies in $`R`$. Thus the conjugate satisfies both conditions defining $`K_R(u,J)`$, proving the conclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L66-L68)

```lean
lemma unitaryLevel_one_le_normalizer {y} : y ∈ unitaryLevel R 1 J → x ∈ unitaryLevel R u J →
  y * x * y⁻¹ ∈ unitaryLevel R u J
  | ⟨h, _⟩ => .imp (by aesop) (by simpa using h.isIntMatrix.mul · |>.mul h.isIntMatrix_inv)
```
