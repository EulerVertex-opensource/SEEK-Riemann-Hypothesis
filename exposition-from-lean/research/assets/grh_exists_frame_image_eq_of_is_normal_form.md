---
type: lemma
title: "Matching frame images with prescribed tail coefficients in normal form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_normal_form, grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_frameImage_eq_of_isNormalForm"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "38-44"
  statement_hash: "0cf83db83784"
  proof_hash: "264e7a0c3ffb"
---

## Statement

Let $`F`$ be a commutative ring with involution $`c\mapsto c^*`$, and let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{z\}`$ and $`B=\mathrm{Fin}(\rho)\sqcup M\sqcup\mathrm{Fin}(\rho)`$, where $`\mathrm{Fin}(m)=\{0,\ldots,m-1\}`$. Let $`T\in F^{M\times M}`$ and let $`J`$ be its split Gram matrix on $`B`$, with middle block $`T`$ and identity blocks pairing the first and last summands. Let $`\gamma\in\mathrm{GL}_B(F)`$ satisfy $`\gamma^*J\gamma=J`$, where the star on matrices denotes conjugate transpose.

Write $`A=\mathrm{Fin}(\rho+1)`$, and let $`P`$ be the matrix whose columns, indexed by $`A`$, are the coordinate vectors for the first summand of $`B`$ in order, followed by the coordinate vector for $`z`$. Thus $`P=1[\ast,f]`$ and $`\gamma P=\gamma[\ast,f]`$ are the [frame images](../definitions/grh_frame_image.md) of the identity matrix and of $`\gamma`$, where $`f\colon A\to B`$ is the Bessel frame sending $`a<\rho`$ to $`a`$ in the first summand and $`\rho`$ to $`z`$. Let $`j\in\mathrm{Fin}(\rho+2)`$ and suppose $`\gamma`$ is in [normal form from index](../definitions/grh_is_normal_form.md) $`j`$. This means there exists $`c\in F`$ with $`cc^*=1`$ such that for every $`a\in A`$ with $`j\le a`$, there exist $`X_a,Y_a\in F^A`$ satisfying $`PX_a=\gamma P Y_a`$, $`X_a(a)=c`$, $`Y_a(a)=1`$, and $`X_a(b)=Y_a(b)=0`$ for every $`b\in A`$ with $`b>a`$. All index comparisons use the underlying natural numbers.

Then for every $`y\in F^A`$ there exist $`x,y'\in F^A`$ such that $`y'(a)=y(a)`$ for every $`a\in A`$ with $`j\le a`$, and $`Px=\gamma P y'`$.

## Proof

Fix $`y\in F^A`$ and a witness $`c`$ to normal form. For each $`a\in A`$ with $`a\ge j`$, fix a pair $`X_a,Y_a`$ with the stated properties. We prove by descending induction on the integers $`k`$ from $`\rho+1`$ to $`j`$ that there are $`x,w\in F^A`$ with $`Px=\gamma P w`$ and $`w(b)=y(b)`$ for every $`b\in A`$ with $`b\ge k`$.

For $`k=\rho+1`$, take $`x=w=0`$. Both matrix-vector products are zero, and the coefficient condition is vacuous because every index in $`A`$ is at most $`\rho`$.

For the induction step, let $`j\le k\le\rho`$ and take $`x,w`$ from the assertion at $`k+1`$. Then $`k\in A`$, so the fixed pair $`X_k,Y_k`$ is available. Put $`d=y(k)-w(k)`$ and set $`\widetilde x=x+dX_k`$ and $`\widetilde w=w+dY_k`$. By linearity of matrix-vector multiplication over $`F`$ and the two equalities $`Px=\gamma P w`$ and $`PX_k=\gamma P Y_k`$,

```math
P\widetilde x=Px+dPX_k=\gamma P w+d\gamma P Y_k=\gamma P\widetilde w.
```

At $`k`$, the equality $`Y_k(k)=1`$ gives $`\widetilde w(k)=w(k)+d=y(k)`$. For every $`b\in A`$ with $`b>k`$, we have $`Y_k(b)=0`$ and $`b\ge k+1`$, so $`\widetilde w(b)=w(b)=y(b)`$. This proves the assertion at $`k`$. At $`k=j`$, the pair provided by the induction satisfies the conclusion with $`y'=w`$. When $`j=\rho+1`$, the base case already gives the conclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L38-L44)

```lean
lemma Filling.exists_frameImage_eq_of_isNormalForm {j : Fin (𝔰.ϱ + 2)} (h : IsNormalForm j γ) (y :
  _ → F) : ∃ x y', (∀ a, ↑j ≤ a.1 → y' a = y a) ∧ frameImage 1 *ᵥ x = frameImage γ.1.1 *ᵥ y' := by
  choose! _ _ X Y _ using h
  induction' j using reverseInduction with j i
  use 0, 0, by grind, by simp
  choose x z _ using i (by grind)
  use x + (y - z) j • X j, z + (y - z) j • Y j; simp; grind
```
