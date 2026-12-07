---
type: lemma
title: "Heisenberg transformation of the constant term under a positive-degree shift"
status: draft
source:
  kind: note
depends_on: [grh_exists_splitting_const_term, grh_k_adelic_mul_vec, grh_x_inv_mul_vec_mat_to_vec, grh_zero_term_rho_k_adelic]
uses_definitions: [grh_grade_of, grh_grading_const_term, grh_hom_bicharacter, grh_mat_to_vec, grh_space_2, grh_grading_2, grh_weil_data, grh_space_hom, grh_string_reversal, grh_hom_at_point, grh_quot_mean, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.constTerm_eq_homBicharacter_mul"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "185-189"
  statement_hash: "90ee0a2be3df"
  proof_hash: "3a9b3a9dcb4c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\mathbb A_E`$ for its adeles. Let $`\iota,\iota',X`$ be finite index sets and let $`X'`$ be an arbitrary set. Fix $`s\in\mathbb N`$, $`N\in E`$, sign functions $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$, and [spaces](../definitions/grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$ and $`V'`$ with index set $`\iota'`$ and signs $`\varepsilon'`$. These are spaces with a rational Gram matrix and an adelic frame that carries the Gram matrix to the standard form of the given signs.

Fix a [grading](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$, a weight function $`d\colon\iota'\to\mathbb Z`$, and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Put $`U=\mathrm{Hom}(V,V')`$, the [Hom space](../definitions/grh_space_hom.md), and let $`f\in\mathcal S(U)`$, its adelic Weil model. Take a grading $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$ and assume that $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ for every $`b\in\iota'`$. Here the [string reversal](../definitions/grh_string_reversal.md) $`\mathrm{rev}_{Y'}`$ fixes the indices from $`X'`$ and reverses the string. Write $`\mathrm{gr}_Y(a)`$ for the [grade](../definitions/grh_grade_of.md), which is zero on the indices from $`X`$ and is the integer $`s-1-2i`$ on string index $`i\in\{0,\dots,s-1\}`$.

Write $`C_{Y,d}(f;w)`$ for the [constant term](../definitions/grh_grading_const_term.md) along the coordinates $`(b,a)`$ with $`d(b)>\mathrm{gr}_Y(a)`$. Concretely, put $`I=\iota'\times\iota`$, $`P=\{(b,a)\in I:d(b)>\mathrm{gr}_Y(a)\}`$, and let $`\mathrm{vec}_{V,V'}(u)=\mathrm{vec}(x_{V'}^{-1}u x_V)`$ be the [frame coordinates](../definitions/grh_hom_at_point.md), where $`x_V,x_{V'}`$ are the adelic frames and $`\mathrm{vec}(u)(b,a)=u_{ba}`$. With $`\rho`$ and $`\beta`$ the Heisenberg operators and bicharacter of $`U`$ in its frame coordinates, $`C_{Y,d}(f;w)`$ is the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md) of
```math
y\longmapsto \bigl(\rho(\mathrm{vec}_{V,V'}(w))f\bigr)\bigl(\mathrm{vec}_{V,V'}(\mathrm{vec}^{-1}(\mathbf 1_P y))\bigr)
```
on $`\mathbb A_E^I`$ modulo the diagonal image of $`E^I`$. Here $`\mathbf 1_P y`$ retains the coordinates in $`P`$ and sets the others to zero. Evaluation of a model vector $`v`$ at $`z`$ means $`\theta^{\mathrm{raw}}_U(\rho(z)v)`$, where $`\theta^{\mathrm{raw}}_U`$ is the [raw theta functional](../definitions/grh_raw_theta.md). The mean uses the chosen coset representatives and Haar probability measure, with the integral taken to be zero for a nonintegrable integrand.

For every $`w,w'\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$ such that $`(w-w')_{ba}=0`$ whenever $`d(b)<\mathrm{gr}_Y(a)+1`$, one has
```math
C_{Y,d}(f;w')=\beta\bigl(\mathrm{vec}_{V,V'}(w),\mathrm{vec}_{V,V'}(w')\bigr)\,C_{Y,d}(f;w).
```
The factor $`\beta(\mathrm{vec}_{V,V'}(w),\mathrm{vec}_{V,V'}(w'))`$ is the [Hom-space bicharacter](../definitions/grh_hom_bicharacter.md) $`\beta_{V,V'}(w,w')`$.

## Proof

Apply [the splitting of the Hom space along positive degrees](grh_exists_splitting_const_term.md) using the assumption on $`d`$ under string reversal. It gives a space $`U_0`$ and a splitting $`D`$ of $`U`$ over $`U_0`$ indexed by $`P`$, whose rational isotropic frame $`k`$ has column $`e_p`$ for each $`p\in P`$. If $`Z_D\colon\mathcal S(U)\to\mathcal S(U_0)`$ is the zero term along $`D`$ and $`\theta_{U_0}`$ is the theta functional of $`U_0`$, the same result gives, for every adelic matrix $`u`$,
```math
C_{Y,d}(f;u)=\theta_{U_0}\bigl(Z_D(\rho(\mathrm{vec}_{V,V'}(u))f)\bigr).
```

Fix $`w,w'`$ satisfying the entrywise vanishing condition and put $`y=\mathrm{vec}(w-w')`$. For $`(b,a)\notin P`$ we have $`d(b)\le \mathrm{gr}_Y(a)`$, hence $`d(b)<\mathrm{gr}_Y(a)+1`$ and $`y(b,a)=0`$. Thus extending $`y|_P`$ by zero recovers $`y`$. Let $`\tilde k=x_U^{-1}k_{\mathbb A}`$ be the isotropic frame in standard adelic coordinates, obtained by mapping $`k`$ entrywise into the adeles and multiplying on the left by $`x_U^{-1}`$. Since the columns of $`k`$ are the coordinate vectors indexed by $`P`$, [the adelic action of the splitting frame on positive-weight vectors](grh_k_adelic_mul_vec.md) gives $`\tilde k(y|_P)=x_U^{-1}y`$. By [the formula for the inverse adelic frame on vectorized Hom matrices](grh_x_inv_mul_vec_mat_to_vec.md), this last vector is $`\mathrm{vec}_{V,V'}(w-w')`$. The map $`\mathrm{vec}_{V,V'}`$ is additive, so, setting $`z=\mathrm{vec}_{V,V'}(w)`$, $`z'=\mathrm{vec}_{V,V'}(w')`$, and $`t=z-z'`$, we obtain $`\tilde k(y|_P)=t`$.

Since $`I`$, $`P`$, and the index set of $`U_0`$ are finite and $`y|_P\in\mathbb A_E^P`$ satisfies $`\tilde k(y|_P)=t`$, [invariance of the zero term under Heisenberg translation along the isotropic frame](grh_zero_term_rho_k_adelic.md) applies to the splitting $`D`$ of $`U`$ over $`U_0`$, giving $`Z_D(\rho(t)v)=Z_D(v)`$ for every $`v\in\mathcal S(U)`$. Apply this to $`v=\rho(z')f\in\mathcal S(U)`$. The Heisenberg multiplication law gives
```math
\rho(t)\rho(z')f=\beta(t,z')\,\rho(t+z')f=\beta(t,z')\,\rho(z)f.
```
Since $`Z_D`$ and $`\theta_{U_0}`$ are complex-linear, the constant-term formula now yields
```math
C_{Y,d}(f;w')=\theta_{U_0}\bigl(Z_D(\rho(t)\rho(z')f)\bigr)=\beta(t,z')C_{Y,d}(f;w).
```
Finally, multiplicativity of $`\beta`$ in its first argument and $`\beta(z',z')=1`$ give
```math
\beta(z,z')=\beta(t+z',z')=\beta(t,z')\beta(z',z')=\beta(t,z').
```
Substitution gives the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L185-L189)

```lean
lemma constTerm_eq_homBicharacter_mul w w' (hy : HasDegreeGe d Y.gradeOf 1 (w - w')) :
  Y.constTerm d f w' = V.homBicharacter V' w w' * Y.constTerm d f
  w := by choose _ _ _ _ H _ L using Y.exists_splitting_constTerm hd; rw [L, ← zeroTerm_rho_kAdelic,
  kAdelic_mulVec _ H, x_inv_mulVec_matToVec
  (w - w')] <;> simp_all [HasDegreeGe, matToVec, sub_eq_add_neg, add_left]
```
