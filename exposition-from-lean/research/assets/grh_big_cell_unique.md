---
type: lemma
title: "Uniqueness of the big-cell parameters and unipotent factors"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply, grh_mem_bessel_u, grh_eq_one_of_mem_bessel_u_of_fix]
uses_definitions: [grh_weyl_elem, grh_e_star, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.big_cell_unique"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "545-554"
  statement_hash: "9a5bd87a69ad"
  proof_hash: "13b579b11e57"
---

## Statement

Let $`A`$ be a field with a ring involution $`x\mapsto\bar x`$. Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\rho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Use the three basis blocks $`(e_a)_{a\in R}`$, $`\kappa\sqcup\{z\}`$, and $`(e_a^*)_{a\in R}`$, where $`R=\{0,\ldots,\rho-1\}`$. In this basis set
```math
J_T=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix},\qquad U(J_T)=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\},
```
where $`g^*`$ is the conjugate transpose and the general linear group is indexed by the full basis. Let $`\mathsf U`$ be the Bessel unipotent subgroup of $`U(J_T)`$. Its matrices satisfy $`u_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, where the [level](../definitions/grh_fi_level.md) is $`\mathrm{lev}(e_a)=a`$, every middle index has level $`\rho`$, and $`\mathrm{lev}(e_a^*)=2\rho-a`$. Let $`H_\rho`$ be the subgroup of $`U(J_T)`$ fixing every $`e_a`$ and $`e_a^*`$. For $`r:\mathbb N\to A^\times`$, write $`w_{T,\rho}(r)`$ for the [Weyl element](../definitions/grh_weyl_elem.md) sending $`e_a`$ to $`r(a)e_a^*`$ and $`e_a^*`$ to $`\overline{r(a)}^{-1}e_a`$, and fixing the middle basis vectors.

Let $`\sigma\in U(J_T)`$ and $`p,q:\mathbb N\to A^\times`$, and assume $`\sigma\in H_\rho`$. For every $`v=(v_1,v_2)`$ and $`w=(w_1,w_2)`$ in $`\mathsf U\times\mathsf U`$, if
```math
v_1(w_{T,\rho}(p)\sigma)v_2^{-1}=w_1(w_{T,\rho}(q)\sigma)w_2^{-1},
```
then $`p(a)=q(a)`$ for every $`a\in R`$, with $`a`$ viewed as a natural number, and $`v=w`$.

## Proof

Put $`P=w_{T,\rho}(p)\sigma`$, $`Q=w_{T,\rho}(q)\sigma`$, $`u=v_1^{-1}w_1`$, and $`u'=v_2^{-1}w_2`$. Both $`u`$ and $`u'`$ lie in $`\mathsf U`$ because $`\mathsf U`$ is a subgroup. Multiplying the assumed equality on the left by $`v_1^{-1}`$ and on the right by $`w_2`$ gives $`Pu'=uQ`$.

Fix $`b\in R`$. By the [entrywise criterion for membership](grh_mem_bessel_u.md) in $`\mathsf U`$, the column of $`u'`$ indexed by $`e_b`$ agrees with the identity column in every row of level at least $`b`$. The rows of smaller level are precisely those indexed by $`e_a`$ with $`a< b`$. Thus there are scalars $`c_a\in A`$ such that
```math
u'e_b=e_b+\sum_{a< b}c_a e_a.
```
By the [identity entries](grh_floor_group_apply.md) of $`H_l`$ in the low-floor columns, $`\sigma`$ fixes each $`e_a`$. The action of the Weyl element on these vectors therefore gives, on applying $`Pu'=uQ`$ to $`e_b`$,
```math
p(b)e_b^*+\sum_{a< b}c_a p(a)e_a^*=q(b)u e_b^*.
```
Here the units act through their underlying field elements. The $`e_b^*`$ coordinate of $`u e_b^*`$ is $`1`$ by the [entrywise criterion for membership](grh_mem_bessel_u.md) in $`\mathsf U`$, so the $`e_b^*`$ coordinate of this equality gives $`p(b)=q(b)`$ in $`A`$ and hence in $`A^\times`$. For each $`a< b`$, one has $`\mathrm{lev}(e_a^*)=2\rho-a>2\rho-b=\mathrm{lev}(e_b^*)`$. The same membership criterion makes the $`e_a^*`$ coordinate of $`u e_b^*`$ zero. Comparing that coordinate gives $`c_a p(a)=0`$, so $`c_a=0`$ because $`p(a)`$ is a unit. The vector equality now reduces to $`p(b)e_b^*=q(b)u e_b^*`$. Since the two scalars agree and are nonzero, $`u e_b^*=e_b^*`$.

Let $`B`$ be the matrix whose column indexed by $`b`$ is $`e_b^*`$. Its first and middle row blocks are zero and its last row block is $`I_\rho`$. The preceding computation gives $`uB=B`$. Thus $`u\in\mathsf U`$, $`uB=B`$, and $`B`$ has identity last row block, which are the hypotheses of the fact that [a Bessel unipotent element fixing a normalized frame is the identity](grh_eq_one_of_mem_bessel_u_of_fix.md). It follows that $`u=1`$.

The formulas for $`w_{T,\rho}(p)`$ and $`w_{T,\rho}(q)`$ on all three basis blocks now give $`w_{T,\rho}(p)=w_{T,\rho}(q)`$, since $`p(b)=q(b)`$ for every $`b\in R`$. Hence $`P=Q`$, and $`Pu'=uQ=P`$ gives $`u'=1`$ by cancellation. The definitions of $`u`$ and $`u'`$ yield $`v_1=w_1`$ and $`v_2=w_2`$, so $`v=w`$. When $`\rho=0`$, the parameter equality is vacuous and all basis indices have level $`0`$, so the [entrywise criterion for membership](grh_mem_bessel_u.md) in $`\mathsf U`$ forces $`\mathsf U`$ to consist of the identity and the pair equality holds as well.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L545-L554)

```lean
lemma big_cell_unique {v w : besselU × besselU} (e : v.1.1 * (weylElem 𝔰.ϱ p * σ) * v.2.1⁻¹ =
    w.1.1 * (weylElem 𝔰.ϱ q * σ) * w.2.1⁻¹) : (∀ a : Fin 𝔰.ϱ, p a = q a) ∧ v = w := by
  obtain ⟨⟨⟨u, hu⟩, u', hu'⟩, rfl⟩ := mul_left_surjective v w
  simp [↓eq_mul_inv_iff_mul_eq] at e
  have k b : (∀ i, u.1 i (eStar b) = ite (i = eStar b) 1 0) ∧ p b = q b := by
    replace e i := congr($e.1 i (inl b))
    simp [weylElem, Units.ext_iff, floorGroup_apply hσ, mem_besselU] at *
    simp [*] at e; grind [Units.ne_zero]
  cases eq_one_of_mem_besselU_of_fix hu (B := fromRows 0 (fromRows 0 1)) (by simp [k]) rfl
  simp_all [show weylElem 𝔰.ϱ q * σ = weylElem 𝔰.ϱ p * σ by ext; simp [weylElem, *]]
```
