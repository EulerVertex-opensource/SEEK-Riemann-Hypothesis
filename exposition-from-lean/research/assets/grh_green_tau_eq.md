---
type: lemma
title: "Green's class function from any root"
status: draft
source:
  kind: note
depends_on: [grh_is_cuspidal_green_cuspidal, grh_exists_charpoly_eq_pow, lib_roots_irreducible_polynomial_finite_field, lib_irreducible_divides_x_qn_minus_x]
uses_definitions: [grh_green_tau, grh_hall_green_cuspidal, grh_theta_char_2, grh_hall, grh_brauer_lift, grh_moebius, grh_hall_is_cuspidal]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "greenTau_eq"
  module: "Lib.LocalGL.Green.GreenTau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/GreenTau.lean"
  lines: "58-63"
---

## Statement

Let $`k`$ be a finite field of cardinality $`q`$, let $`K`$ be an algebraically closed field with a $`k`$-algebra structure, and let $`T\colon K\to\mathbb C`$ be a multiplicative character that is injective (a faithful multiplicative character of $`K`$). Let $`P\in k[X]`$ be irreducible with nonzero constant coefficient, put $`d=\deg P`$ and $`Q=q^d`$, and let $`x\in K`$ be any root of $`P`$, with coefficients mapped to $`K`$ through the $`k`$-algebra structure.

Let $`\tau_P`$ be [Green's class function](../definitions/grh_green_tau.md) of $`P`$ formed with $`T`$, an element of the space $`\mathrm{Hall}(k)`$ of [complex-valued functions on similarity classes](../definitions/grh_hall.md). Let $`\theta^{(Q)}_x`$ be the [multiplicative character from a chosen exponent](../definitions/grh_theta_char_2.md) formed with $`T`$, $`Q`$ and $`x`$, and let $`C_{\theta^{(Q)}_x}`$ be [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md) of $`\theta^{(Q)}_x`$. For $`F\in\mathrm{Hall}(k)`$ write $`[F]_d`$ for its dimension-$`d`$ part, the function equal to $`F`$ on similarity classes of endomorphisms of $`d`$-dimensional spaces and to $`0`$ on all other classes. Then

```math
\tau_P=(-1)^d\,\bigl[C_{\theta^{(Q)}_x}\bigr]_d .
```

In words: in the definition of $`\tau_P`$, the root of $`P`$ selected by the choice operator may be replaced by any root of $`P`$.

## Proof

**Notation.** Write $`\iota\colon k\to K`$ for the structure map. It is a ring homomorphism out of a field, hence injective, so $`K`$ is an extension field of $`k`$ through $`\iota`$ and $`\mathrm{char}K=\mathrm{char}k=p`$, where $`q`$ is a power of the prime $`p`$. For $`Q'\in\mathbb N`$ and $`y\in K`$ write $`\theta^{(Q')}_y`$ for the [multiplicative character from a chosen exponent](../definitions/grh_theta_char_2.md). For $`F\in\mathrm{Hall}(k)`$ and an endomorphism $`h`$ of a finite-dimensional $`k`$-space $`V`$, write $`F(h)`$ for the value of $`F`$ at the class of $`h`$, and $`\chi_h\in k[X]`$ for the characteristic polynomial of $`h`$. For $`\eta\colon K\to\mathbb C`$, $`\beta_\eta`$ is the [Brauer lift](../definitions/grh_brauer_lift.md) and $`C_\eta`$ is [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md), so that, with $`\mu`$ the [Hall Möbius function](../definitions/grh_moebius.md),

```math
C_\eta(h)=\sum_{\substack{W\le V\\h(W)\subseteq W}}\beta_\eta(h|_W)\,\mu(h|_W).
```

In particular $`C_\eta`$ depends on $`\eta`$ only through the function $`\beta_\eta`$. Since $`P`$ is irreducible, $`d=\deg P\ge1`$; with $`q\ge2`$ this gives $`Q=q^d\ge2`$. Hence $`Q-1\ge1`$, the truncated subtraction in the definition of $`\theta^{(Q)}`$ is ordinary subtraction, and $`\zeta_Q=\exp(2\pi i/(Q-1))`$ is a primitive $`(Q-1)`$-th root of unity in $`\mathbb C`$. Every multiplicative character $`\theta`$ of $`K`$ satisfies $`\theta(uv)=\theta(u)\theta(v)`$, $`\theta(1)=1`$ and $`\theta(0)=0`$; for $`\theta^{(Q)}_y=T^{a_y}`$ this also gives $`\theta^{(Q)}_y(z)=T(z)^{a_y}`$ for $`z\ne0`$.

*Claim 1.* $`x\ne0`$ and $`x^{Q-1}=1`$.

*Proof.* If $`x=0`$, then $`0=P(x)=\iota(P(0))`$, so $`P(0)=0`$ by injectivity of $`\iota`$, contrary to the hypothesis. By [irreducible polynomials dividing](../library/lidl_finite_fields/assets/lib_irreducible_divides_x_qn_minus_x.md) $`x^{q^n}-x`$, applied to $`P`$ of degree $`d`$, its root $`x`$ in the extension $`K`$ and $`n=d`$, we get $`x^{Q}=x`$. Cancelling $`x\ne0`$ gives $`x^{Q-1}=1`$. $`\square`$

*Claim 2.* Let $`y_0=\varepsilon_{y\in K}[P(y)=0]`$ be the root chosen in the definition of [Green's class function](../definitions/grh_green_tau.md). Then $`P(y_0)=0`$, and there is $`j\in\mathbb N`$ with $`j< d`$ and $`y_0=x^m`$, where $`m=q^j\ge1`$. Moreover

```math
\tau_P=(-1)^d\bigl[C_{\theta^{(Q)}_{y_0}}\bigr]_d .
```

*Proof.* The predicate $`P(y)=0`$ has the witness $`y=x`$, so the choice operator returns a witness: $`P(y_0)=0`$. By [roots of an irreducible polynomial over a finite field](../library/lidl_finite_fields/assets/lib_roots_irreducible_polynomial_finite_field.md), applied to $`P`$ and its root $`x`$ in the extension field $`K`$, the roots of $`P`$ in $`K`$ are exactly $`x,x^q,\dots,x^{q^{d-1}}`$; so $`y_0=x^{q^j}`$ for some $`j< d`$. The displayed formula is the definition of $`\tau_P`$: it is $`(-1)^dC_{\theta^{(Q)}_{y_0}}`$ on classes of dimension $`d`$ and $`0`$ on all other classes. $`\square`$

*Claim 3.* Let $`y,z\in K`$ with $`y^{Q-1}=z^{Q-1}=1`$. Then there is $`b\in\mathbb N`$ with $`T(z)=\zeta_Q^b`$, and for every such $`b`$, $`\theta^{(Q)}_y(z)=T(y)^b`$.

*Proof.* $`T(z)^{Q-1}=T(z^{Q-1})=T(1)=1`$, and every $`(Q-1)`$-th root of unity in $`\mathbb C`$ is a power $`\zeta_Q^b`$ with $`b\in\mathbb N`$, because $`\zeta_Q`$ is primitive. In the same way $`T(y)^{Q-1}=1`$, so the predicate $`T(y)=\zeta_Q^{a}`$ has a witness $`a\in\mathbb N`$, and the chosen exponent $`a_y`$ in the definition of $`\theta^{(Q)}_y`$ satisfies $`T(y)=\zeta_Q^{a_y}`$. Since $`z\ne0`$, $`\theta^{(Q)}_y(z)=T(z)^{a_y}=\zeta_Q^{ba_y}=(\zeta_Q^{a_y})^b=T(y)^b`$. $`\square`$

Put $`\eta(z)=\theta^{(Q)}_x(z^m)`$ for $`z\in K`$.

*Claim 4.* For every $`z\in K`$ with $`z^Q=z`$, $`\theta^{(Q)}_{y_0}(z)=\eta(z)`$.

*Proof.* If $`z=0`$, both sides are $`0`$: the left side because $`\theta^{(Q)}_{y_0}`$ is a multiplicative character, the right side because $`0^m=0`$ (as $`m\ge1`$) and $`\theta^{(Q)}_x(0)=0`$. Let $`z\ne0`$; then $`z^{Q-1}=1`$. By Claim 1, $`x^{Q-1}=1`$, hence also $`y_0^{Q-1}=(x^{Q-1})^m=1`$. Take $`b`$ with $`T(z)=\zeta_Q^b`$ (Claim 3). Claim 3 for $`y_0`$ and for $`x`$, with the same $`b`$, and multiplicativity of $`T`$ and of $`\theta^{(Q)}_x`$ give

```math
\theta^{(Q)}_{y_0}(z)=T(x^m)^b=\bigl(T(x)^b\bigr)^m=\theta^{(Q)}_x(z)^m=\theta^{(Q)}_x(z^m)=\eta(z).
```

$`\square`$

*Claim 5.* If $`W`$ is an $`h`$-stable subspace of $`V`$, then $`\chi_h=\chi_{h|_W}\,\chi_{h_{V/W}}`$, where $`h_{V/W}`$ is the endomorphism induced on $`V/W`$. In particular every root in $`K`$ of $`\chi_{h|_W}`$ is a root of $`\chi_h`$.

*Proof.* Extend a basis of $`W`$ to a basis of $`V`$. The matrix of $`h`$ is block upper triangular, with diagonal blocks the matrices of $`h|_W`$ and of $`h_{V/W}`$ (in the images of the added basis vectors). The determinant of the block triangular matrix $`X\cdot1-h`$ over $`k[X]`$ is the product of the determinants of its diagonal blocks. Applying $`\iota`$ to coefficients is a ring homomorphism $`k[X]\to K[X]`$, so the factorization persists in $`K[X]`$. $`\square`$

*Claim 6.* For every endomorphism $`h`$ of a $`k`$-space $`V`$ with $`\dim_kV=d`$, $`C_{\theta^{(Q)}_{y_0}}(h)=C_\eta(h)`$.

*Proof.* If both values are $`0`$ there is nothing to prove, so assume one of them is nonzero. Both $`C_{\theta^{(Q)}_{y_0}}`$ and $`C_\eta`$ are [cuspidal](../definitions/grh_hall_is_cuspidal.md) by [cuspidality of the Green class function](grh_is_cuspidal_green_cuspidal.md), which holds for every function $`K\to\mathbb C`$. So [characteristic polynomials on the support of cuspidal Hall functions](grh_exists_charpoly_eq_pow.md) gives an irreducible $`R\in k[X]`$ and $`j'\in\mathbb N`$ with $`\chi_h=R^{j'}`$. Let $`\ell\in k^\times`$ be the leading coefficient of $`R`$ and $`R_0=\ell^{-1}R`$, a monic irreducible polynomial. Since $`\chi_h`$ is monic, comparing leading coefficients in $`\chi_h=\ell^{j'}R_0^{j'}`$ gives $`\ell^{j'}=1`$, so $`\chi_h=R_0^{j'}`$. Put $`e=\deg R_0\ge1`$. Comparing degrees, $`j'e=\deg\chi_h=d`$; in particular $`e\mid d`$.

Let $`\lambda\in K`$ be a root of $`\chi_h`$. Then $`\iota(R_0)(\lambda)^{j'}=0`$, so $`\lambda`$ is a root of $`R_0`$ in $`K`$. By [irreducible polynomials dividing](../library/lidl_finite_fields/assets/lib_irreducible_divides_x_qn_minus_x.md) $`x^{q^n}-x`$, applied to $`R_0`$ of degree $`e`$, its root $`\lambda`$ and $`n=d`$, the divisibility $`e\mid d`$ gives $`\lambda^{q^d}=\lambda`$, that is, $`\lambda^Q=\lambda`$.

Now let $`W`$ be an $`h`$-stable subspace. By Claim 5 every root $`\lambda`$ of $`\chi_{h|_W}`$ in $`K`$ is a root of $`\chi_h`$, so $`\lambda^Q=\lambda`$, and Claim 4 gives $`\theta^{(Q)}_{y_0}(\lambda)=\eta(\lambda)`$. Summing over the multiset of roots of $`\chi_{h|_W}`$ gives $`\beta_{\theta^{(Q)}_{y_0}}(h|_W)=\beta_\eta(h|_W)`$. Multiplying by $`\mu(h|_W)`$ and summing over the $`h`$-stable $`W`$, the formula for $`C`$ in the Notation gives $`C_{\theta^{(Q)}_{y_0}}(h)=C_\eta(h)`$. $`\square`$

*Claim 7.* $`\beta_\eta=\beta_{\theta^{(Q)}_x}`$ on every similarity class, and hence $`C_\eta=C_{\theta^{(Q)}_x}`$.

*Proof.* The map $`\varphi\colon K\to K`$, $`z\mapsto z^m`$ with $`m=q^j`$ a power of $`p=\mathrm{char}K`$, is a ring homomorphism: it is multiplicative with $`\varphi(1)=1`$, and it is additive because it is an iterate of $`z\mapsto z^p`$, which is additive in characteristic $`p`$ (the binomial coefficients $`\binom pi`$, $`0< i< p`$, are divisible by $`p`$). Every $`b\in k`$ satisfies $`b^q=b`$: for $`b\ne0`$ by Lagrange's theorem in the group $`k^\times`$ of order $`q-1`$, and trivially for $`b=0`$. Iterating, $`b^m=b`$, so $`\varphi(\iota(b))=\iota(b)`$ for $`b\in k`$.

Let $`c`$ be a similarity class, with characteristic polynomial $`f\in k[X]`$, and let $`R_c`$ be the multiset of roots in $`K`$ of $`\iota(f)`$, with multiplicity. Since $`K`$ is algebraically closed and $`f`$ is monic, $`\iota(f)=\prod_{r\in R_c}(X-r)`$ in $`K[X]`$. Apply $`\varphi`$ to the coefficients; this is a ring homomorphism $`K[X]\to K[X]`$ fixing $`X`$. The coefficients of $`\iota(f)`$ lie in $`\iota(k)`$ and are fixed by $`\varphi`$, so

```math
\iota(f)=\prod_{r\in R_c}\bigl(X-r^m\bigr).
```

The multiset of roots of a nonzero polynomial over a field is determined by the polynomial (unique factorization in $`K[X]`$), so the multiset $`\{r^m:r\in R_c\}`$ (image of $`R_c`$, with multiplicity) equals $`R_c`$. Therefore

```math
\beta_\eta(c)=\sum_{r\in R_c}\theta^{(Q)}_x(r^m)=\sum_{s\in R_c}\theta^{(Q)}_x(s)=\beta_{\theta^{(Q)}_x}(c).
```

As $`C_\eta`$ depends on $`\eta`$ only through $`\beta_\eta`$, $`C_\eta=C_{\theta^{(Q)}_x}`$. $`\square`$

**Conclusion.** On a class of dimension $`d`$, represented by $`h`$, Claims 6 and 7 give $`C_{\theta^{(Q)}_{y_0}}(h)=C_\eta(h)=C_{\theta^{(Q)}_x}(h)`$. Hence $`\bigl[C_{\theta^{(Q)}_{y_0}}\bigr]_d=\bigl[C_{\theta^{(Q)}_x}\bigr]_d`$, both sides being $`0`$ on classes of other dimensions. By Claim 2,

```math
\tau_P=(-1)^d\bigl[C_{\theta^{(Q)}_{y_0}}\bigr]_d=(-1)^d\bigl[C_{\theta^{(Q)}_x}\bigr]_d .
```

The injectivity of $`T`$ is not used. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/GreenTau.lean#L58-L63)

```lean
/-- For T injective, P irreducible of degree d over the finite field k with P(0) ≠ 0, and any
root x of P in the algebraically closed field K: τ_P = (−1)^d times the rank d part of
C_{θ_x}, θ_x taken for Q = |k|^d. -/
lemma greenTau_eq : let d := P.natDegree
  greenTau T P = (-1 : ℂ) ^ d • (greenCuspidal k (thetaChar T (.card k ^ d) x)).rankPart d := by
  rw [greenTau, ← (exists_pow_card_pow_eq_of_root hP hx (@epsilon_spec _ (P.aeval · = 0) ⟨x,
    hx⟩)).choose_spec.2, rankPart_greenCuspidal_pow hP h0 hx]
  delta greenCuspidal brauerLift; congr! 6
  open Fint in erw [← Multiset.map_map, ← aroots_map_frobenius_pow (.id k)] <;> simp [pow_card_pow]
```
