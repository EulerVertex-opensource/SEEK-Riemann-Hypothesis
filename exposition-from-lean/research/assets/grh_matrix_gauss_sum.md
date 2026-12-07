---
type: lemma
title: "Fourier transform and Gauss sum identity for determinant-equivariant matrix functions"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "matrix_gauss_sum"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "73-85"
  statement_hash: "8006d4262a54"
  proof_hash: "6103873804b5"
---

## Statement

Let $`R`$ be a finite commutative ring with identity, let $`a`$ be a finite index set, and put $`M=\mathrm{Mat}_{a\times a}(R)`$. Write $`I`$ for the identity matrix and $`\mathrm{GL}_a(R)`$ for the group of invertible matrices in $`M`$. Let $`\psi`$ be a complex-valued additive character of $`R`$ that is primitive, meaning that for every $`a\ne0`$ in $`R`$ the character $`b\mapsto\psi(ab)`$ is nontrivial. Let $`\chi`$ be a complex-valued multiplicative character of $`R`$, so it is multiplicative, satisfies $`\chi(1)=1`$, and vanishes on nonunits. Assume that $`\chi`$ is primitive: for every nonzero $`r\in R`$ there is a $`c\in R`$ such that $`\chi(1+cr)\ne 0`$ and $`\chi(1+cr)\ne 1`$. Write $`\chi^{-1}`$ for the inverse character, which takes the reciprocal value on units and is zero on nonunits.

For $`T\colon M\to\mathbb C`$ let $`\widehat T=\widehat T_\psi`$ be the finite Fourier transform,
```math
\widehat T(y)=\sum_{d\in M}T(d)\,\psi(\mathrm{tr}(yd)),\qquad y\in M,
```
and set $`D(d)=\chi(\det d)`$. For every $`S\colon M\to\mathbb C`$ satisfying $`S(gd)=\chi(\det g)S(d)`$ for every $`g\in\mathrm{GL}_a(R)`$ and every $`d\in M`$, both of the following hold:
```math
\forall y\in M,\qquad \widehat S(y)=\chi^{-1}(\det y)\widehat S(I),
```
```math
\overline{\widehat D(I)}\,\widehat S(I)=S(I)\,|M|,
```
where $`|M|`$ is viewed as a complex number.

## Proof

Put $`F=\widehat S`$. For $`y\in M`$ and $`g\in\mathrm{GL}_a(R)`$, equivariance and the bijective change of variables $`d\mapsto gd`$ give
```math
\begin{aligned}
\chi(\det g)F(yg)
&=\sum_{d\in M}\chi(\det g)S(d)\,\psi(\mathrm{tr}(y(gd)))\\
&=\sum_{d\in M}S(gd)\,\psi(\mathrm{tr}(y(gd)))\\
&=F(y).
\end{aligned}
```
If $`y`$ is invertible, apply this identity with base point $`I`$ and $`g=y`$. Since $`\det y`$ is a unit, division by $`\chi(\det y)`$ gives $`F(y)=\chi^{-1}(\det y)F(I)`$.

To handle noninvertible $`y`$, suppose $`F(y)\ne 0`$. We show that $`yv=0`$ forces $`v=0`$ for $`v\in M`$. If some entry $`v_{ij}`$ is nonzero, choose $`c\in R`$ by primitivity of $`\chi`$ so that $`\chi(1+cv_{ij})`$ is neither zero nor one. Let $`g=I+c(v e_j)e_i^{\mathsf T}`$, where $`e_i`$ and $`e_j`$ are the indicated coordinate columns. Only column $`i`$ of $`I`$ is changed, by addition of $`c v e_j`$. By multilinearity of the determinant in that column, only the $`i`$th coordinate of the added column contributes, since every other coordinate would duplicate an unchanged column. Hence $`\det g=1+cv_{ij}`$. The nonzero character value implies this determinant is a unit, since $`\chi`$ vanishes exactly on nonunits, so $`g`$ is invertible because its determinant is a unit. Since $`yv=0`$, we have $`yg=y`$. The identity above now gives $`\chi(1+cv_{ij})F(y)=F(y)`$, which contradicts the choice of $`c`$ and $`F(y)\ne 0`$.

Thus left multiplication by $`y`$ has zero kernel. It is injective, since $`yv=yw`$ implies $`y(v-w)=0`$, and therefore surjective on the finite set $`M`$. Choose $`w\in M`$ with $`yw=I`$. Then $`y(wy)=y=yI`$, so injectivity also gives $`wy=I`$. This proves that $`F(y)\ne 0`$ implies $`y`$ is invertible. For noninvertible $`y`$, both $`F(y)`$ and $`\chi^{-1}(\det y)`$ vanish, the latter because $`\det y`$ is a nonunit. This completes the first identity.

We next evaluate $`\widehat F(-I)`$ by expanding the double transform. Using additivity of $`\psi`$, the cyclic property $`\mathrm{tr}(xd)=\mathrm{tr}(dx)`$, linearity of trace, and exchanging the finite sums,
```math
\widehat F(-I)
=\sum_{x\in M}\sum_{d\in M}S(d)\,\psi(\mathrm{tr}(xd))\,\psi(\mathrm{tr}((-I)x))
=\sum_{d\in M}S(d)\sum_{x\in M}\psi(\mathrm{tr}((d-I)x)).
```
For any $`\rho\in M`$, writing $`\mathrm{tr}(\rho x)=\sum_{i,j\in a}\rho_{ij}x_{ji}`$ and using additivity of $`\psi`$, the sum over $`x\in M`$ factors over the independent entries $`x_{ji}\in R`$ as
```math
\sum_{x\in M}\psi(\mathrm{tr}(\rho x))=\prod_{i,j\in a}\sum_{r\in R}\psi(\rho_{ij}r).
```
If $`\rho_{ij}=0`$, the inner sum equals $`|R|`$. If $`\rho_{ij}\ne 0`$, primitivity of $`\psi`$ yields $`b\in R`$ with $`\psi(\rho_{ij}b)\ne 1`$; shifting $`r\mapsto r+b`$ gives $`\psi(\rho_{ij}b)\sum_{r\in R}\psi(\rho_{ij}r)=\sum_{r\in R}\psi(\rho_{ij}r)`$, so the inner sum vanishes. Hence $`\sum_{x\in M}\psi(\mathrm{tr}(\rho x))`$ equals $`|R|^{|a|^2}=|M|`$ if $`\rho=0`$ and $`0`$ otherwise. Applying this with $`\rho=d-I`$ leaves only the term $`d=I`$, giving $`\widehat F(-I)=S(I)|M|`$.

On the other hand, substituting the first identity into the defining sum of $`\widehat F(-I)`$ and using $`\mathrm{tr}((-I)d)=-\mathrm{tr}(d)`$ gives
```math
\widehat F(-I)=F(I)\sum_{d\in M}\chi^{-1}(\det d)\,\psi(-\mathrm{tr}(d)).
```
For the complex-valued character $`\chi`$, one has $`\chi^{-1}(t)=\overline{\chi(t)}`$ for all $`t\in R`$, including nonunits. For the additive character $`\psi`$, one has $`\psi(-t)=\overline{\psi(t)}`$. Complex conjugation commutes with finite sums and products, so the sum is $`\overline{\widehat D(I)}`$. Equating the two expressions for $`\widehat F(-I)`$ proves the second identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L73-L85)

```lean
/-- Matrix Gauss sums over a finite ring: let ψ and χ be primitive, and S(gd) = χ(det g)S(d) on
square matrices d for invertible g. Then Ŝ(y) = χ⁻¹(det y)Ŝ(1), and Ŝ(1) times the conjugate
of ∑_v χ(det v)ψ(tr v) equals S(1)·#{matrices}.

Known result: Gauss sums of a character of the determinant over matrix rings. -/
lemma matrix_gauss_sum (hχ : IsPrimitiveMulChar χ) S (h : ∀ (g : GL a R) d, S (g.1 * d) =
  χ g.1.det * S d) : (∀ y, matrixFourier ψ S y = χ⁻¹ y.det * matrixFourier ψ S 1) ∧
  star (matrixFourier ψ (a := a) (χ ·.det) 1) * matrixFourier ψ S 1 = S 1 * Fintype.card (Matrix a a
  R) := have h y (g : GL a R) : χ g.det * matrixFourier ψ S (y * g) = matrixFourier ψ S y :=
    .trans (by simp_all [matrixFourier, mul_sum, mul_assoc]) (g.mulLeft_bijective.sum_comp
    _); (⟨·, by simpa [matrixFourier, sum_mul, mul_right_comm, ← χ.star_eq_inv,
    ψ.map_neg_eq_conj] using (funext ‹_› ▸ matrixFourier_matrixFourier hψ S (-1) :)⟩) fun y ↦ by
  by_contra
  obtain ⟨y, rfl⟩ := (isLeftRegular_of_non_zero_divisor y fun v _ ↦ Matrix.ext fun i j ↦ by_contra
    (hχ _ · |>.elim fun u _ ↦ by specialize h y (.mk'' (1 + v * single j () (1 : R) * single () i
    u) ?_) <;> simp_all [mul_add, det_one_add_mul_comm, ← y.mul_assoc, MulChar.apply_eq_zero_iff,
    mul_left_eq_self₀, ← isUnit_iff_isUnit_det, IsUnit.mul_right_eq_zero])).isUnit_of_finite
  simp_all [χ.inv_apply, ← h y y⁻¹]
```
