---
type: lemma
title: "Determinant twists of Green label characters"
status: draft
source:
  kind: note
depends_on: [grh_green_tau_eq, grh_is_cuspidal_green_cuspidal, grh_exists_charpoly_eq_pow, lib_roots_irreducible_polynomial_finite_field, lib_irreducible_divides_x_qn_minus_x]
uses_definitions: [grh_label_char, grh_char_name, grh_hall_green_cuspidal, grh_theta_char_2, grh_green_tau, grh_hall, grh_hall_is_cuspidal, grh_brauer_lift, grh_moebius]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "labelChar_mul_det"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "39-57"
  statement_hash: "ac864e1256f9"
  proof_hash: "1f1a78c0f6f6"
---

## Statement

Let $`k`$ be a finite field of cardinality $`q`$, let $`K`$ be an algebraically closed field with a specified $`k`$-algebra structure, and let $`T:K^\times\to\mathbb C^\times`$ be an injective multiplicative character, so that $`T`$ is a faithful multiplicative character of $`K`$. Let $`I`$ be any finite index set, possibly empty, and let $`c\in k[X]`$ be monic and squarefree of degree $`r\in\mathbb N`$ with $`c(0)\ne 0`$, that is, a label of degree $`r`$. Write $`\Xi_f(g)`$ for the value of the [label character](../definitions/grh_label_char.md) $`\Xi_f`$ of $`f\in k[X]`$, formed with $`T`$, on the similarity class of the endomorphism represented by $`g`$.

For every multiplicative character $`\chi:k^\times\to\mathbb C^\times`$, let $`a=\mathrm{name}_T(\chi)\in k^\times`$ be its [name](../definitions/grh_char_name.md). This is the unique unit for which the restriction to $`k^\times`$ of the [multiplicative character](../definitions/grh_theta_char_2.md) $`\theta_a`$ formed from $`T`$ and $`q`$ is $`\chi`$, using the specified embedding $`k\to K`$. Put $`c^{(a)}(X)=a^r c(a^{-1}X)`$, the monic polynomial whose roots are those of $`c`$ multiplied by $`a`$. Then for every $`g\in\mathrm{GL}_I(k)`$,
```math
\Xi_{c}(g)\,\chi(\det g)=\Xi_{c^{(a)}}(g).
```

## Proof

**Notation.** Write $`\iota\colon k\to K`$ for the structure map. It is an injective ring homomorphism, so $`K`$ is an extension field of $`k`$ through $`\iota`$, and polynomials over $`k`$ are evaluated in $`K`$ through $`\iota`$. Put $`a=\mathrm{name}_T(\chi)\in k^\times`$ and $`\alpha=\iota(a)\in K^\times`$. For $`Q\in\mathbb N`$ and $`y\in K`$, write $`\theta^{(Q)}_y`$ for the [multiplicative character from a chosen exponent](../definitions/grh_theta_char_2.md) formed with $`T`$, $`Q`$ and $`y`$, and put $`\zeta_Q=\exp(2\pi i/(Q-1))`$ for $`Q\ge2`$. For a class function $`F\in\mathrm{Hall}(k)`$ (a [function on similarity classes](../definitions/grh_hall.md)) and an endomorphism $`h`$ of a finite-dimensional $`k`$-space $`V`$, write $`F(h)`$ for the value of $`F`$ on the class of $`h`$. Write $`\chi_h\in k[X]`$ for the characteristic polynomial of $`h`$, and

```math
N(h)=\prod_{\lambda}\lambda\in K,
```

the product over the multiset of roots $`\lambda\in K`$ of $`\chi_h`$, mapped to $`K[X]`$, counted with multiplicity. For a $`h`$-stable subspace $`W\le V`$, write $`h|_W`$ for the restriction and $`h_{V/W}`$ for the induced endomorphism of $`V/W`$. Recall from the definitions that the [induction product](../definitions/grh_label_char.md) is $`(F*H)(h)=\sum_{W}F(h|_W)\,H(h_{V/W})`$, the sum running over the $`h`$-stable subspaces $`W\le V`$. The unit $`e`$ of $`*`$ is $`1`$ on the zero-dimensional class and $`0`$ elsewhere.

**Step 1: facts about the characters $`\theta^{(Q)}_y`$.**

*Claim 1.1.* Let $`Q\ge2`$ and let $`y,z\in K`$ with $`y^{Q-1}=z^{Q-1}=1`$. Then there is $`b\in\mathbb N`$ with $`T(z)=\zeta_Q^b`$. For every such $`b`$, $`\theta^{(Q)}_y(z)=T(y)^b`$.

*Proof.* Since $`Q-1\ge1`$, $`\zeta_Q`$ is a primitive $`(Q-1)`$-th root of unity in $`\mathbb C`$, so every $`(Q-1)`$-th root of unity is a power $`\zeta_Q^m`$ with $`m\in\mathbb N`$. Now $`T(z)^{Q-1}=T(z^{Q-1})=T(1)=1`$, which gives $`b`$. In the same way $`T(y)^{Q-1}=1`$, so the predicate $`T(y)=\zeta_Q^m`$ has a witness, and the chosen exponent $`a_y`$ satisfies $`T(y)=\zeta_Q^{a_y}`$. Since $`z\ne0`$, the definition gives $`\theta^{(Q)}_y(z)=T(z)^{a_y}=\zeta_Q^{ba_y}=(\zeta_Q^{a_y})^b=T(y)^b`$. $`\square`$

*Claim 1.2.* Let $`Q\ge2`$ and let $`y,y',z\in K`$ with $`y^{Q-1}=y'^{Q-1}=z^{Q-1}=1`$. Then $`\theta^{(Q)}_{yy'}(z)=\theta^{(Q)}_y(z)\,\theta^{(Q)}_{y'}(z)`$.

*Proof.* Also $`(yy')^{Q-1}=1`$. Take $`b`$ with $`T(z)=\zeta_Q^b`$ (Claim 1.1). By Claim 1.1 applied three times, $`\theta^{(Q)}_{yy'}(z)=T(yy')^b=T(y)^bT(y')^b=\theta^{(Q)}_y(z)\theta^{(Q)}_{y'}(z)`$. $`\square`$

*Claim 1.3.* Let $`d\ge1`$, $`Q=q^d`$ and $`S=\sum_{i=0}^{d-1}q^i`$. Let $`z\in K`$ with $`z^{Q-1}=1`$. Then $`\theta^{(Q)}_\alpha(z)=\theta^{(q)}_\alpha(z^S)`$.

*Proof.* We have $`q\ge2`$, so $`Q\ge2`$, and $`(q-1)S=Q-1`$. Since $`a^{q-1}=1`$ in $`k^\times`$, $`\alpha^{q-1}=1`$, and hence $`\alpha^{Q-1}=1`$. Also $`(z^S)^{q-1}=z^{Q-1}=1`$. Take $`b`$ with $`T(z)=\zeta_Q^b`$. Then $`T(z^S)=\zeta_Q^{bS}=\zeta_q^b`$, because $`\zeta_Q^S=\exp(2\pi iS/(Q-1))=\exp(2\pi i/(q-1))=\zeta_q`$. By Claim 1.1 at level $`q`$ (for $`\alpha`$ and $`z^S`$, exponent $`b`$) and at level $`Q`$ (for $`\alpha`$ and $`z`$, exponent $`b`$), $`\theta^{(q)}_\alpha(z^S)=T(\alpha)^b=\theta^{(Q)}_\alpha(z)`$. $`\square`$

**Step 2: scaling of roots.** For $`f\in k[X]`$ of degree $`m`$, put $`f^{(a)}=a^mf(a^{-1}X)=\sum_if_ia^{m-i}X^i`$, and $`0^{(a)}=0`$. For $`f=c`$ this is the polynomial $`c^{(a)}`$ of the statement.

*Claim 2.1.* (i) $`f^{(a)}`$ has the same degree and leading coefficient as $`f`$, and constant coefficient $`a^mf_0`$. (ii) $`(fg)^{(a)}=f^{(a)}g^{(a)}`$ for all $`f,g\in k[X]`$. (iii) $`(f^{(a)})^{(a^{-1})}=f`$. (iv) If $`P`$ is monic irreducible, so is $`P^{(a)}`$. (v) If $`\xi\in K`$ is a root of $`P`$, then $`\alpha\xi`$ is a root of $`P^{(a)}`$.

*Proof.* (i) The coefficient of $`X^i`$ in $`f^{(a)}`$ is $`f_ia^{m-i}`$; take $`i=m`$ and $`i=0`$. (ii) This is trivial if $`f`$ or $`g`$ is $`0`$. Otherwise $`\deg(fg)=\deg f+\deg g=m+n`$ and $`a^{m+n}(fg)(a^{-1}X)=a^mf(a^{-1}X)\cdot a^ng(a^{-1}X)`$. (iii) By (i) both scalings use the degree $`m`$, so $`(f^{(a)})^{(a^{-1})}=a^{-m}\cdot a^mf(a^{-1}aX)=f`$. (iv) $`P^{(a)}`$ is monic of degree $`\deg P\ge1`$ by (i), so it is not a unit. If $`P^{(a)}=AB`$, then $`P=A^{(a^{-1})}B^{(a^{-1})}`$ by (ii) and (iii). So one factor, say $`A^{(a^{-1})}`$, is a unit, that is, of degree $`0`$. By (i) $`A`$ has degree $`0`$ and is a unit. (v) With $`m=\deg P`$, $`P^{(a)}(\alpha\xi)=\sum_i\iota(P_i)\alpha^{m-i}\alpha^i\xi^i=\alpha^mP(\xi)=0`$. $`\square`$

**Step 3: the eigenvalue product.**

*Claim 3.1.* If $`\dim V=0`$ then $`N(h)=1`$. If $`W\le V`$ is $`h`$-stable, then $`\chi_h=\chi_{h|_W}\chi_{h_{V/W}}`$, and $`N(h)=N(h|_W)\,N(h_{V/W})`$.

*Proof.* In dimension $`0`$, $`\chi_h=1`$ has no roots and the empty product is $`1`$. For the second part, choose a basis of $`W`$ and extend it to a basis of $`V`$. The matrix of $`h`$ is then block upper triangular with diagonal blocks the matrices of $`h|_W`$ and $`h_{V/W}`$. The determinant of the block triangular matrix $`X-h`$ is the product of the determinants of its diagonal blocks, which gives the factorization of $`\chi_h`$. All three polynomials are monic and split over the algebraically closed field $`K`$. The multiset of roots of a product of nonzero polynomials is the sum of the multisets, so the products of roots multiply. $`\square`$

Put $`\theta=\theta^{(q)}_\alpha`$. It is a multiplicative character of $`K`$: $`\theta(uv)=\theta(u)\theta(v)`$, $`\theta(1)=1`$ and $`\theta(0)=0`$. Claim 3.1 gives, for every $`h`$-stable $`W`$,

```math
\theta(N(h))=\theta(N(h|_W))\,\theta(N(h_{V/W})).
```

**Step 4: the irreducible step.**

*Claim 4.1.* Let $`P\in k[X]`$ be monic irreducible with $`P(0)\ne0`$. Then for every endomorphism $`h`$ of every finite-dimensional $`k`$-space $`V`$,

```math
\tau_{P^{(a)}}(h)=\tau_P(h)\,\theta(N(h)),
```

where $`\tau`$ denotes [Green's class function](../definitions/grh_green_tau.md) formed with $`T`$.

*Proof.* Put $`d=\deg P\ge1`$, $`Q=q^d`$ and $`S=\sum_{i< d}q^i`$. Since $`K`$ is algebraically closed, $`P`$ has a root $`\xi\in K`$. As $`P(0)\ne0`$, $`\xi\ne0`$. By [irreducible polynomials dividing](../library/lidl_finite_fields/assets/lib_irreducible_divides_x_qn_minus_x.md) $`x^{q^n}-x`$ with $`n=d`$, $`\xi^{Q}=\xi`$, hence $`\xi^{Q-1}=1`$. By Claim 2.1, $`P^{(a)}`$ is irreducible of degree $`d`$, has constant coefficient $`a^dP(0)\ne0`$, and has the root $`\alpha\xi`$. Put $`\eta=\theta^{(Q)}_\xi`$ and $`\eta'=\theta^{(Q)}_{\alpha\xi}`$. Applying [Green's class function from any root](grh_green_tau_eq.md) to $`P`$ at $`\xi`$ and to $`P^{(a)}`$ at $`\alpha\xi`$ gives

```math
\tau_P=(-1)^d[C_\eta]_d,\qquad\tau_{P^{(a)}}=(-1)^d[C_{\eta'}]_d,
```

with $`C`$ [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md). If $`\dim V\ne d`$, both sides of the claim are $`0`$. Let $`\dim V=d`$ and put $`A=\theta(N(h))`$. It remains to show

```math
C_{\eta'}(h)=A\,C_\eta(h).
```

If $`C_\eta(h)=C_{\eta'}(h)=0`$ there is nothing to prove. Otherwise one of the two values is nonzero. Both functions are [cuspidal](../definitions/grh_hall_is_cuspidal.md) by [Green's cuspidal function is cuspidal](grh_is_cuspidal_green_cuspidal.md). So [support of cuspidal functions](grh_exists_charpoly_eq_pow.md) gives an irreducible $`R\in k[X]`$ and $`j\in\mathbb N`$ with $`\chi_h=R^j`$. Let $`\ell`$ be the leading coefficient of $`R`$ and $`R_0=\ell^{-1}R`$, which is monic irreducible. Comparing leading coefficients in $`\chi_h=\ell^jR_0^j`$ gives $`\ell^j=1`$, so $`\chi_h=R_0^j`$. Let $`e=\deg R_0\ge1`$. Then $`je=d`$.

*Claim 4.2.* Every root $`\lambda\in K`$ of $`\chi_h`$ satisfies $`N(h)=\lambda^S`$ and $`\lambda^Q=\lambda`$.

*Proof.* $`\lambda`$ is a root of $`R_0`$. By [roots of an irreducible polynomial over a finite field](../library/lidl_finite_fields/assets/lib_roots_irreducible_polynomial_finite_field.md), the roots of $`R_0`$ in $`K`$ are the $`e`$ distinct elements $`\lambda^{q^i}`$, $`0\le i< e`$, all simple. By [irreducible polynomials dividing](../library/lidl_finite_fields/assets/lib_irreducible_divides_x_qn_minus_x.md) $`x^{q^n}-x`$, $`\lambda^{q^n}=\lambda`$ exactly when $`e\mid n`$. So $`i\mapsto\lambda^{q^i}`$ has period $`e`$, and $`\lambda^Q=\lambda`$ because $`e\mid d`$. Since each root of $`R_0`$ is simple, the multiset of roots of $`\chi_h=R_0^j`$ consists of each $`\lambda^{q^i}`$, $`i< e`$, with multiplicity $`j`$. By the periodicity this equals the multiset $`\{\lambda^{q^i}:0\le i< je=d\}`$. Hence $`N(h)=\prod_{i< d}\lambda^{q^i}=\lambda^S`$. $`\square`$

*Claim 4.3.* For every root $`\lambda\in K`$ of $`\chi_h`$, $`\eta'(\lambda)=A\,\eta(\lambda)`$.

*Proof.* If $`\lambda=0`$, both sides vanish because $`\eta,\eta'`$ are multiplicative characters. Let $`\lambda\ne0`$. By Claim 4.2, $`\lambda^{Q-1}=1`$ and $`A=\theta(\lambda^S)`$. We have $`Q\ge2`$, $`\xi^{Q-1}=1`$, and $`\alpha^{Q-1}=1`$ (proof of Claim 1.3). Claim 1.2 with $`y=\alpha`$, $`y'=\xi`$, $`z=\lambda`$, and then Claim 1.3 with $`z=\lambda`$, give

```math
\eta'(\lambda)=\theta^{(Q)}_{\alpha\xi}(\lambda)=\theta^{(Q)}_\alpha(\lambda)\,\theta^{(Q)}_\xi(\lambda)=\theta^{(q)}_\alpha(\lambda^S)\,\eta(\lambda)=A\,\eta(\lambda).
```

$`\square`$

Now use the formula from the definition of $`C`$:

```math
C_\eta(h)=\sum_{W}\beta_\eta(h|_W)\,\mu(h|_W),
```

over the $`h`$-stable subspaces $`W`$. Here $`\beta_\eta`$ is the [Brauer lift](../definitions/grh_brauer_lift.md), the sum of $`\eta`$ over the roots in $`K`$ of the characteristic polynomial, and $`\mu`$ is the [Hall Möbius function](../definitions/grh_moebius.md); the same formula holds for $`\eta'`$. For each stable $`W`$, $`\chi_{h|_W}`$ divides $`\chi_h`$ (Claim 3.1), so every root of $`\chi_{h|_W}`$ is a root of $`\chi_h`$. Claim 4.3 then gives $`\beta_{\eta'}(h|_W)=A\,\beta_\eta(h|_W)`$ termwise. Summing over $`W`$ gives $`C_{\eta'}(h)=A\,C_\eta(h)`$, which proves Claim 4.1. $`\square`$

**Step 5: induction over the factors.**

*Claim 5.1.* Let $`c\in k[X]`$ be monic with $`c(0)\ne0`$. Then for every endomorphism $`h`$ of every finite-dimensional $`k`$-space $`V`$,

```math
\Xi_{c^{(a)}}(h)=\Xi_c(h)\,\theta(N(h)).
```

*Proof.* By strong induction on $`\deg c`$. Squarefreeness is not needed.

If $`\deg c=0`$ then $`c=1=c^{(a)}`$, and $`\Xi_1=e`$ is the unit of $`*`$. If $`\dim V\ne0`$ both sides are $`0`$. If $`\dim V=0`$ then $`\theta(N(h))=\theta(1)=1`$ by Claim 3.1. So the claim holds.

If $`\deg c\ge1`$, choose a monic irreducible factor $`P`$ of $`c`$ and write $`c=Pc'`$. Then $`c'`$ is monic with $`\deg c'<\deg c`$, and $`P(0)c'(0)=c(0)\ne0`$, so $`P(0)\ne0`$ and $`c'(0)\ne0`$. The map $`f\mapsto\Xi_f`$ is a monoid homomorphism. For a monic irreducible polynomial $`R`$, the multiset of monic irreducible factors of $`R`$ is $`\{R\}`$, so $`\Xi_R=\tau_R`$ (definition of the [label character](../definitions/grh_label_char.md)). By Claim 2.1(ii),(iv), $`c^{(a)}=P^{(a)}c'^{(a)}`$ with $`P^{(a)}`$ monic irreducible. Hence

```math
\Xi_c=\tau_P*\Xi_{c'},\qquad\Xi_{c^{(a)}}=\tau_{P^{(a)}}*\Xi_{c'^{(a)}}.
```

Evaluating at $`h`$, and then using Claim 4.1 for $`h|_W`$, the induction hypothesis for $`c'`$ at $`h_{V/W}`$, and the multiplicativity at the end of Step 3:

```math
\Xi_{c^{(a)}}(h)=\sum_W\tau_{P^{(a)}}(h|_W)\,\Xi_{c'^{(a)}}(h_{V/W})=\sum_W\tau_P(h|_W)\,\theta(N(h|_W))\,\Xi_{c'}(h_{V/W})\,\theta(N(h_{V/W}))=\theta(N(h))\sum_W\tau_P(h|_W)\,\Xi_{c'}(h_{V/W}).
```

The last sum is $`(\tau_P*\Xi_{c'})(h)=\Xi_c(h)`$. $`\square`$

**Step 6: the determinant.** Let $`g\in\mathrm{GL}_I(k)`$ and let $`h`$ be the endomorphism of $`k^I`$ represented by $`g`$, so that $`\chi_h=\chi_g`$. By the definition of the [name](../definitions/grh_char_name.md), $`\chi=\Phi(a)`$, and $`\Phi(a)`$ is the restriction of $`\theta=\theta^{(q)}_{\iota(a)}`$ along $`\iota`$. Since $`\det g\in k`$,

```math
\chi(\det g)=\theta(\iota(\det g)).
```

The determinant and the characteristic polynomial are polynomial expressions in the matrix entries with integer coefficients. So, writing $`\iota(g)`$ for the matrix with entries mapped by $`\iota`$, $`\iota(\det g)=\det\iota(g)`$, and the characteristic polynomial of $`\iota(g)`$ is $`\chi_g`$ with coefficients mapped to $`K`$. Over the algebraically closed field $`K`$ this polynomial, of degree $`n=|I|`$, factors as $`\prod_\lambda(X-\lambda)`$ over its roots with multiplicity. Comparing constant coefficients in $`\det(X-\iota(g))=\prod_\lambda(X-\lambda)`$ gives $`(-1)^n\det\iota(g)=(-1)^n\prod_\lambda\lambda`$. Therefore $`\iota(\det g)=N(h)`$; for $`I`$ empty both sides are $`1`$. With Claim 5.1, which applies because the label $`c`$ is monic with $`c(0)\ne0`$:

```math
\Xi_c(g)\,\chi(\det g)=\Xi_c(h)\,\theta(N(h))=\Xi_{c^{(a)}}(h)=\Xi_{c^{(a)}}(g).
```

This is the asserted identity, since $`c^{(a)}=a^rc(a^{-1}X)`$ with $`r=\deg c`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L39-L57)

```lean
/-- For T injective, a label c (of any degree r, not tied to n) and a multiplicative character χ of
k, Ξ_c(g)·χ(det g) = Ξ_{c'}(g) on GL_n(k), where the roots of c' are x_χ times those of c. -/
lemma labelChar_mul_det [Algebra k K] {n} [Fintype n] {T} [IsFaithfulMulChar K T] (hc :
  IsLabel r c) χ (g : GL n k) :
  (labelChar T c).evalGL g * χ g.1.det = (labelChar T (c.scaleRoots (charName T χ))).evalGL g := by
  erw [← thetaChar_charName T, RingHom.map_det, det_eq_prod_roots_charpoly, charpoly_map,
    ← charpoly_toLin', ← charpoly_simClassOf]
  exact ((hc.induction_irreducible_mul K (by simp_all [simClassOf_eq_of_dim_zero]) fun P _ _ _ _ i o
    h _ ↦ congrFun (Hall.ext fun _ _ ↦ by
    have := i.map (scaleRootsEquiv (charName T χ))
    simp_all [map_mul, scaleRootsEquiv, Monic.def, mul_simClassOf, Finset.sum_mul]; congr with W
    simp [*, greenTau_eq _ _ (scaleRoots_aeval_eq_zero h), greenTau_eq i _ h,
      aroots_mul, ↓mul_left_comm, ← charpoly_endOnSub_mul_endOnQuot _ W,
      (LinearMap.charpoly_monic _).ne_zero, mul_comm, mul_assoc]
    congr!; rw [mul_comm (greenCuspidal ..)]
    exact greenCuspidal_congr _ _ fun z ↦ by by_cases z = 0 <;> simp_all [thetaChar_mul,
      root_pow_card_pow_pred_eq_one i o h, ← Finset.range_val, MulChar.map_zero,
      thetaChar_eq_apply_norm_pow T one_lt_card _ _ rfl (pow_one _), mul_comm,
      Finset.prod_pow_eq_pow_sum, root_pow_card_pow_eq_self_iff (irreducible_X_sub_C _)]) : ∀ x,
    labelChar T (scaleRootsEquiv _ c) x =
    labelChar T c x * thetaChar T _ _ (x.charpoly.aroots K).prod) _).symm
```
