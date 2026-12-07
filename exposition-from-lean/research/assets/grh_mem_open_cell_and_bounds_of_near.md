---
type: lemma
title: "Open-cell membership and explicit bounds near a frame matrix with controlled discriminant"
status: draft
source:
  kind: note
depends_on: [grh_mem_open_cell_iff, grh_gram_disc_real_eq, lib_hadamard_inequality]
uses_definitions: [grh_shape_n, grh_shape_frame_mat, grh_gram_disc_real, grh_shape_open_cell, grh_corner_defect, grh_inv_corner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "mem_openCell_and_bounds_of_near"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "138-163"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape and $`n=\varrho+1`$ its [number of frame vectors](../definitions/grh_shape_n.md). Let $`M,P\in\mathbb R`$ and let $`Z,Z'`$ be [complex](../definitions/grh_shape_frame_mat.md) $`n\times n`$ frame matrices. Write $`\mathfrak d_1`$ for the [real Gram discriminant](../definitions/grh_gram_disc_real.md), $`\mathbb D_{\mathfrak s}`$ for the [open cell](../definitions/grh_shape_open_cell.md), $`\xi(Y)=(Y^{-1})_{\varrho,\varrho}`$ for the [corner entry of the inverse](../definitions/grh_inv_corner.md), $`\delta(Y)=1-|\xi(Y)|^2`$ for the [corner defect](../definitions/grh_corner_defect.md), and $`\|\cdot\|`$ for the operator norm of a matrix on the Euclidean space $`\mathbb C^n`$. Assume
```math
M^{-1}\le\mathfrak d_1(Z),\qquad 8(\varrho+1)\le M,\qquad |Z_{ab}|\le M^2\ \text{for all }a,b,\qquad M^{9n}\le P,\qquad \|Z'-Z\|<(P^6)^{-1}.
```
Then $`\mathfrak d_1(Z)/2\le\mathfrak d_1(Z')`$, and $`Z'`$ is bounded in the cell with constant $`P`$:
```math
Z'\in\mathbb D_{\mathfrak s},\qquad \|Z'^{-1}\|\le P,\qquad \|Z'\|\le P,\qquad \bigl(\sqrt{\delta(Z')}\bigr)^{-1}\le P.
```

## Proof

Throughout, $`\|A\|`$ denotes the operator norm of a complex $`k\times k`$ matrix $`A`$ acting on the Euclidean space $`\mathbb C^k`$, for whatever size $`k`$ is at hand. For $`0\le l\le n`$ let $`D_l(Y)`$ be the determinant of the upper-left $`l\times l`$ submatrix of $`Y\in M_n(\mathbb C)`$, with $`D_0(Y)=1`$; thus $`D_n(Y)=\det Y`$. By the definition of the [real Gram discriminant](../definitions/grh_gram_disc_real.md),

```math
\mathfrak d_1(Y)=|D_{\varrho+1}(Y)|^2-|D_\varrho(Y)|^2 .
```

We use three standard facts about complex matrices.

- (F1) For a $`k\times k`$ matrix $`A`$ and all $`a,b`$, $`|A_{ab}|=|\langle e_a,Ae_b\rangle|\le\|A\|`$.
- (F2) If $`|A_{ab}|\le C`$ for all $`a,b`$, then $`\|A\|\le k^2C`$. Indeed $`A=\sum_{a,b}A_{ab}E_{ab}`$ with matrix units $`E_{ab}`$ of operator norm $`1`$, and the triangle inequality applies.
- (F3) $`|\det A|\le\|A\|^k`$. Indeed $`A^*A`$ is Hermitian positive semidefinite with diagonal entries $`(A^*A)_{bb}=\|Ae_b\|^2\le\|A\|^2`$. [Hadamard's determinant inequality](../library/horn_matrix_analysis/assets/lib_hadamard_inequality.md) gives $`|\det A|^2=\det(A^*A)\le\prod_b\|Ae_b\|^2\le\|A\|^{2k}`$. For $`k=0`$ both sides equal $`1`$.

**Step 1 (elementary consequences).** Since $`n=\varrho+1\ge1`$, the hypothesis $`8n\le M`$ gives $`n\le M`$ and $`M\ge8\ge2`$. As $`M\ge1`$, powers of $`M`$ increase with the exponent. Hence $`M^k\le M^{9n}\le P`$ for every $`0\le k\le 9n`$. In particular $`M\le P`$ and $`1\le P`$, so $`(P^6)^{-1}\le1`$ and

```math
\varepsilon:=\|Z'-Z\|<(P^6)^{-1}\le1 .
```

**Step 2 (entry bound near $`Z`$).** Let $`Y\in M_n(\mathbb C)`$ with $`\|Y-Z\|<1`$. By (F1) applied to $`Y-Z`$, for all $`a,b`$,

```math
|Y_{ab}|\le|Z_{ab}|+|(Y-Z)_{ab}|\le M^2+\|Y-Z\|\le M^2+1\le M^3,
```

the last step because $`M^3-M^2=M^2(M-1)\ge4`$. By Step 1 this applies to $`Y=Z'`$.

**Step 3 (minor bound on the unit ball).** Let $`l\in\{\varrho,\varrho+1\}`$, so $`0\le l\le n`$, and let $`\|Y-Z\|<1`$. The upper-left $`l\times l`$ submatrix $`S`$ of $`Y`$ has entries bounded by $`M^3`$ (Step 2). So $`\|S\|\le l^2M^3`$ by (F2), and $`|D_l(Y)|\le(l^2M^3)^l`$ by (F3). Since $`0\le l\le n\le M`$, we get $`l^{4l}\le M^{4l}`$. Since $`4l\le9n`$ and $`6l\le9n`$, Step 1 gives

```math
|D_l(Y)^2|=|D_l(Y)|^2\le l^{4l}M^{6l}\le M^{4l}\,M^{6l}\le P\cdot P=P^2 .
```

**Step 4 (Schwarz step).** Fix $`l\in\{\varrho,\varrho+1\}`$ and put $`f(Y)=D_l(Y)^2`$, a polynomial in the entries of $`Y`$. We claim $`|f(Z')-f(Z)|\le2P^2\varepsilon`$. If $`\varepsilon=0`$ this is trivial. Otherwise put $`U=(Z'-Z)/\varepsilon`$, so $`\|U\|=1`$, and $`\varphi(t)=f(Z+tU)`$ for $`t\in\mathbb C`$. This is a polynomial in $`t`$, hence holomorphic. For $`|t|<1`$ we have $`\|(Z+tU)-Z\|=|t|<1`$, so $`|\varphi(t)|\le P^2`$ by Step 3. The function $`g(t)=(\varphi(t)-\varphi(0))/(2P^2)`$ is holomorphic on the open unit disc, satisfies $`|g|\le1`$ there, and $`g(0)=0`$. By the Schwarz lemma (Rudin, *Real and Complex Analysis*, Theorem 12.2), $`|g(t)|\le|t|`$ for $`|t|<1`$. Taking $`t=\varepsilon<1`$, and using $`Z+\varepsilon U=Z'`$, gives the claim. (This is the Lipschitz form of the Schwarz lemma on a ball, with bound $`P^2`$ and radius $`1`$.)

With Step 1 and the reverse triangle inequality,

```math
\bigl||D_l(Z')|^2-|D_l(Z)|^2\bigr|=\bigl||f(Z')|-|f(Z)|\bigr|\le|f(Z')-f(Z)|\le2P^2\varepsilon\le\frac{2P^2}{P^6}=\frac{2}{P^4}\le\frac{M^{-1}}4 .
```

The last inequality is $`8M\le P^4`$. It holds because $`P^4\ge M^4=M^3\cdot M\ge8M`$, using $`M\le P`$ and $`M\ge2`$.

**Step 5 (discriminant comparison and the open cell).** Apply Step 4 with $`l=\varrho+1`$ and with $`l=\varrho`$ and subtract. Using the formula for $`\mathfrak d_1`$ and the hypothesis $`M^{-1}\le\mathfrak d_1(Z)`$,

```math
\mathfrak d_1(Z')\ge\mathfrak d_1(Z)-\frac{M^{-1}}4-\frac{M^{-1}}4=\mathfrak d_1(Z)-\frac{M^{-1}}2\ge\mathfrak d_1(Z)-\frac{\mathfrak d_1(Z)}2=\frac{\mathfrak d_1(Z)}2 .
```

This is the first conclusion. Moreover $`\mathfrak d_1(Z')\ge\mathfrak d_1(Z)/2\ge M^{-1}/2>0`$. By the [open-cell criterion](grh_mem_open_cell_iff.md), $`Z'\in\mathbb D_{\mathfrak s}`$. By the definition of the [open cell](../definitions/grh_shape_open_cell.md), $`\det Z'\ne0`$ and $`|\xi(Z')|<1`$. Hence the [corner defect](../definitions/grh_corner_defect.md) satisfies $`0<\delta(Z')\le1`$, and $`0<\sqrt{\delta(Z')}\le1`$.

**Step 6 (lower bounds for $`|\det Z'|`$ and $`\sqrt{\delta(Z')}`$).** Since $`\mathfrak d_1(Z')>0`$ and $`M\ge2`$, Step 5 gives $`M^{-1}\le\mathfrak d_1(Z)\le2\mathfrak d_1(Z')\le M\,\mathfrak d_1(Z')`$, so $`M^{-2}\le\mathfrak d_1(Z')`$. Since $`\det Z'\ne0`$, the [factorization of the real Gram discriminant](grh_gram_disc_real_eq.md) gives $`\mathfrak d_1(Z')=|\det Z'|^2\delta(Z')=(|\det Z'|\sqrt{\delta(Z')})^2`$. Taking positive square roots and inverting,

```math
\bigl(|\det Z'|\sqrt{\delta(Z')}\bigr)^{-1}\le M .
```

Since $`\sqrt{\delta(Z')}\le1`$, this gives $`|\det Z'|^{-1}\le M`$. Writing the left side as $`|\det Z'|^{-1}\sqrt{\delta(Z')}^{-1}`$, it also gives $`\sqrt{\delta(Z')}^{-1}\le M|\det Z'|`$.

**Step 7 (the three norm bounds).** By Step 2 every entry of $`Z'`$ has modulus at most $`M^3`$. Recall $`n\le M`$.

- *Bound on $`\|Z'\|`$.* By (F2), $`\|Z'\|\le n^2M^3\le M^5\le P`$, using Step 1 with $`5\le9n`$.
- *Bound on $`\sqrt{\delta(Z')}^{-1}`$.* By Step 6, (F3) and the previous bound, $`\sqrt{\delta(Z')}^{-1}\le M|\det Z'|\le M\|Z'\|^n\le M\cdot M^{5n}=M^{5n+1}\le P`$, using Step 1 with $`5n+1\le9n`$.
- *Bound on $`\|Z'^{-1}\|`$.* Since $`\det Z'\ne0`$, $`Z'^{-1}=(\det Z')^{-1}\mathrm{adj}Z'`$. Each entry of the adjugate is $`(\mathrm{adj}Z')_{ij}=(-1)^{i+j}\det R_{ji}`$, where $`R_{ji}`$ is the $`\varrho\times\varrho`$ matrix obtained from $`Z'`$ by deleting row $`j`$ and column $`i`$. For $`\varrho=0`$ the adjugate is the $`1\times1`$ matrix $`(1)`$. The entries of $`R_{ji}`$ are entries of $`Z'`$, so (F2) gives $`\|R_{ji}\|\le\varrho^2M^3\le M^5`$, using $`\varrho\le n\le M`$. Then (F3) gives $`|(\mathrm{adj}Z')_{ij}|\le M^{5\varrho}`$, also when $`\varrho=0`$. Applying (F2) to $`\mathrm{adj}Z'`$ gives $`\|\mathrm{adj}Z'\|\le n^2M^{5\varrho}\le M^{5\varrho+2}`$. With Step 6,

  $`\displaystyle \|Z'^{-1}\|=|\det Z'|^{-1}\,\|\mathrm{adj}Z'\|\le M\cdot M^{5\varrho+2}=M^{5\varrho+3}\le P,`$

  using Step 1 with $`5\varrho+3\le9\varrho+9=9n`$.

Together with $`Z'\in\mathbb D_{\mathfrak s}`$ from Step 5, these are the four assertions $`Z'\in\mathbb D_{\mathfrak s}`$, $`\|Z'^{-1}\|\le P`$, $`\|Z'\|\le P`$, $`(\sqrt{\delta(Z')})^{-1}\le P`$. With the first conclusion from Step 5, this proves the lemma. $`\blacksquare`$

## Formalization

```lean
lemma mem_openCell_and_bounds_of_near {𝔰 M P Z Z'} (hg : M⁻¹ ≤
  @gramDiscReal 𝔰 Z) (hM : 8 * (𝔰.ϱ + 1) ≤ M) (hZ : ∀ a b, ‖Z a b‖ ≤ M ^ 2) (hP : M ^ (9 * 𝔰.n) ≤
  P) (h : Z' ∈ ball Z (P ^ 6)⁻¹) : gramDiscReal Z / 2 ≤ gramDiscReal Z' ∧ IsBoundedInCell Z' P :=
```

Here `IsBoundedInCell Z' P` unfolds to `Z' ∈ openCell ∧ ‖Z'⁻¹‖ ≤ P ∧ ‖Z'‖ ≤ P ∧ (√(cornerDefect Z'))⁻¹ ≤ P`, with operator norms.
