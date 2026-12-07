---
type: lemma
title: "Integrality of jets of products of translated CM theta functions"
status: draft
source:
  kind: note
depends_on: [grh_exists_log_theta, grh_deriv_mem_phi_series_ring, grh_taylor_via_translated_wp_mem_phi_series_ring, grh_rescale_translate_eq_theta_pow_mul, grh_cm_lattice_norm_le_one_of_isogeny, grh_exists_is_isogeny_of_mul_mem_lattice, lib_weierstrass_wp_prime_zeros]
uses_definitions: [lib_fischer_pairing, grh_cm_lattice, grh_twisted_translate, grh_cm_lattice_theta, grh_linear_series, grh_translated_wp, grh_translated_wp_deriv, grh_is_isogeny]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.jet_theta_prod_integral"
  module: "New.Curve.FormalParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FormalParameter.lean"
  lines: "27-55"
---

## Statement

Let $`d`$ be a prime congruent to $`7`$ modulo $`8`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with period lattice $`\Lambda_C`$ (period lattice) and theta function $`\theta_C`$ ([normalized twisted sigma translate](../definitions/grh_cm_lattice_theta.md)), let $`p`$ be a prime with a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and let $`I`$ and $`\sigma`$ be finite index sets. Let $`\delta\in\mathcal O_{K_d}`$ (integers of $`K_d`$ in $`\mathbb C`$) with $`\delta\ne0`$, let $`y\in\mathbb C^I`$ with $`\delta y_i\in\Lambda_C`$ for every $`i`$, and let $`c_{i,x}\in\mathbb C_p`$ ($`i\in I`$, $`x\in\sigma`$) satisfy

```math
\Bigl|\iota_p(\bar\delta)^{-1}\,c_{i,x}/d\Bigr|_p\le1\qquad\text{for all }i,x .
```

Let $`Q`$ be a polynomial in the variables $`(X_x)_{x\in\sigma}`$ with coefficients in $`\iota_p^{-1}(\mathcal O_{\mathbb C_p})\subseteq\mathbb C`$, where $`\mathcal O_{\mathbb C_p}`$ is the valuation ring. For $`i\in I`$ let $`F_i\in\mathbb C_p[[X_x]]_{x\in\sigma}`$ be the power series obtained by applying $`\iota_p`$ to the coefficients of the Taylor series at $`0`$ of the [twisted translate](../definitions/grh_twisted_translate.md) $`\mathrm{sh}^{(1)}_{y_i}\theta_C`$ and substituting the [linear form](../definitions/grh_linear_series.md) $`\sum_{x}c_{i,x}X_x`$. Then the [jet](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md)

```math
\iota_p(Q)(\partial)\Bigl(\prod_{i\in I}F_i\Bigr)\Big|_0
```

lies in $`\mathcal O_{\mathbb C_p}`$, where $`\iota_p(Q)`$ is $`Q`$ with $`\iota_p`$ applied to its coefficients.

## Proof

**Step 0 (notation and standing facts).** Write $`\mathfrak o=\mathcal O_{\mathbb C_p}`$, $`\iota=\iota_p`$, and $`\Lambda=\Lambda_C`$. For $`f\colon\mathbb C\to\mathbb C`$ let $`T(f)\in\mathbb C_p[[X]]`$ be its Taylor series at $`0`$ read through $`\iota`$, so $`[X^n]T(f)=\iota(f^{(n)}(0)/n!)`$. Put $`\Theta=T(\theta_C)`$, $`\Xi=T(\xi_C)`$ and $`\Phi=T(\eta_C)`$, where $`\xi_C`$ is the [translated Weierstrass function](../definitions/grh_translated_wp.md) and $`\eta_C`$ the [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md). Let $`D=d/dX`$ on $`\mathbb C_p[[X]]`$ and $`\partial_x=\partial/\partial X_x`$ on $`\mathbb C_p[[X_x]]_{x\in\sigma}`$. Then $`F_i=G_i(\ell_i)`$, where $`G_i=T(\mathrm{sh}^{(1)}_{y_i}\theta_C)`$ and $`\ell_i=\sum_xc_{i,x}X_x`$ is the [linear form](../definitions/grh_linear_series.md).

(a) *The constant coefficient of $`\Phi`$ vanishes.* We have $`\xi_C(0)=\wp(t)-\wp(t)=0`$, so $`\eta_C(0)=\wp'(t)/2`$. Since $`t\notin\Lambda`$ and $`2t\in\Lambda`$, the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ give $`\wp'(t)=0`$. Hence $`[X^0]\Phi=\iota(\eta_C(0))=0`$.

(b) *The ring $`B`$.* By (a), substitution $`g\mapsto g(\Phi)`$ is a ring homomorphism $`\mathfrak o[[X]]\to\mathbb C_p[[X]]`$ which is the identity on constants. Its image $`B=\mathfrak o[[\Phi]]`$ is therefore a subring of $`\mathbb C_p[[X]]`$ containing $`\mathfrak o`$ and closed under multiplication by elements of $`\mathfrak o`$. Every $`f=g(\Phi)\in B`$ has constant coefficient $`[X^0]f=g(0)\in\mathfrak o`$, again by (a). By [stability under differentiation](grh_deriv_mem_phi_series_ring.md), $`f\in B`$ implies $`Df\in B`$. By [integrality of the translated Weierstrass series](grh_taylor_via_translated_wp_mem_phi_series_ring.md), $`\Xi\in B`$.

(c) *The logarithm.* By [the formal logarithm of theta](grh_exists_log_theta.md) there are $`L\in\mathbb C_p[[X]]`$ and $`L_2\in\mathbb C_p`$ with $`[X^0]L=[X^1]L=0`$, $`\Theta=\exp(-L)`$, $`D^2L=L_2+\Xi`$ and $`|\iota(i\sqrt d)L_2|_p\le1`$. We use only these four properties.

(d) *Facts about $`\mathcal O_{K_d}`$.* The number $`i\sqrt d`$ lies in $`K_d`$ and is a root of $`X^2+d\in\mathbb Z[X]`$, so $`i\sqrt d\in\mathcal O_{K_d}`$. Complex conjugation restricts to the nontrivial automorphism of $`K_d`$ and maps algebraic integers to algebraic integers, so $`\bar\delta\in\mathcal O_{K_d}`$. Because $`d\ne0`$, the definition of a [CM lattice](../definitions/grh_cm_lattice.md) gives $`i\sqrt d\,\Lambda\subseteq\Lambda`$ and $`\bar\delta\Lambda\subseteq\Lambda`$. By [integrality of multipliers](grh_cm_lattice_norm_le_one_of_isogeny.md) with $`C'=C`$ and $`a=i\sqrt d`$, we get $`|\iota(i\sqrt d)|_p\le1`$.

(e) *The substitutions.* Since $`\delta\ne0`$ and a ring homomorphism out of a field is injective, $`\beta:=\iota(\bar\delta)\ne0`$. Put $`s_i=\beta^{-1}\ell_i=\sum_x\beta^{-1}c_{i,x}X_x`$ for $`i\in I`$. This series is homogeneous of degree $`1`$. So for $`f=\sum_nf_nX^n\in\mathbb C_p[[X]]`$ the sum $`f(s_i)=\sum_nf_ns_i^n`$ has in each total degree $`n`$ the single term $`f_ns_i^n`$. Hence $`f\mapsto f(s_i)`$ is a ring homomorphism, $`\mathbb C_p`$-linear, with $`[X^0]f(s_i)=f_0`$. Differentiating degree by degree, $`\partial_x(s_i^n)=ns_i^{n-1}\beta^{-1}c_{i,x}`$, gives the chain rule

```math
\partial_x\bigl(f(s_i)\bigr)=\beta^{-1}c_{i,x}\,(Df)(s_i)=\kappa_{i,x}\,(d\,Df)(s_i),\qquad \kappa_{i,x}:=\beta^{-1}c_{i,x}/d .
```

Here $`d\ne0`$ in $`\mathbb C_p`$, which has characteristic $`0`$. By hypothesis $`|\kappa_{i,x}|_p\le1`$, that is $`\kappa_{i,x}\in\mathfrak o`$. Also, for $`f\in\mathbb C_p[[X]]`$ we have $`f(\beta X)(s_i)=\sum_nf_n\beta^ns_i^n=f(\beta s_i)=f(\ell_i)`$.

(f) *Formal exponential.* For $`A\in\mathbb C_p[[X]]`$ with $`[X^0]A=0`$, the series $`\exp(A)=\sum_nA^n/n!`$ has constant coefficient $`1`$ and satisfies $`D\exp(A)=(DA)\exp(A)`$. Both follow coefficient by coefficient from the definition, since each coefficient involves finitely many $`n`$. In particular $`[X^0]\Theta=1`$ and $`D\Theta=-(DL)\,\Theta`$.

**Step 1 (the algebra $`S`$).** Let $`S\subseteq\mathbb C_p[[X_x]]_{x\in\sigma}`$ be the $`\mathfrak o`$-subalgebra generated by the set

```math
\mathcal G=\{f(s_i): i\in I,\ f\in B\cup\{DL,\ \Theta\}\}.
```

*Claim 1.* Every $`F\in S`$ satisfies $`[X^0]F\in\mathfrak o`$ and $`\partial_xF\in S`$ for every $`x\in\sigma`$.

*Proof.* Let $`S'`$ be the set of $`F\in S`$ with both properties. Then $`S'`$ contains the constants $`a\in\mathfrak o`$, which have constant coefficient $`a`$ and derivative $`0`$. It is closed under sums, because both the constant coefficient and $`\partial_x`$ are additive. It is closed under products: $`[X^0](FG)=[X^0]F\cdot[X^0]G\in\mathfrak o`$, and $`\partial_x(FG)=(\partial_xF)G+F\,\partial_xG\in S`$. So $`S'`$ is an $`\mathfrak o`$-subalgebra, and it suffices to show $`\mathcal G\subseteq S'`$. Let $`f\in B\cup\{DL,\Theta\}`$ and $`i\in I`$. By Step 0(e), $`[X^0]f(s_i)=[X^0]f`$ and $`\partial_x f(s_i)=\kappa_{i,x}(d\,Df)(s_i)`$ with $`\kappa_{i,x}\in\mathfrak o`$. So it suffices to check that $`[X^0]f\in\mathfrak o`$ and $`(d\,Df)(s_i)\in S`$.

- If $`f\in B`$, then $`[X^0]f\in\mathfrak o`$ and $`Df\in B`$ by Step 0(b). Since $`d\in\mathbb Z\subseteq\mathfrak o`$, also $`d\,Df\in B`$. Hence $`(d\,Df)(s_i)\in\mathcal G\subseteq S`$.
- If $`f=DL`$, then $`[X^0]f=[X^1]L=0`$. By Step 0(c), $`d\,Df=dL_2+d\,\Xi`$. Since $`\iota`$ is a ring homomorphism and $`(\mathrm{i}\sqrt d)^2=-d`$, where $`\mathrm{i}`$ denotes the imaginary unit, we get $`dL_2=-\iota(\mathrm{i}\sqrt d)\cdot\iota(\mathrm{i}\sqrt d)L_2`$. This has absolute value at most $`1`$ by Steps 0(c) and 0(d), so $`dL_2\in\mathfrak o\subseteq B`$. Also $`d\,\Xi\in B`$ by Step 0(b), so $`d\,Df\in B`$ and $`(d\,Df)(s_i)\in\mathcal G`$.
- If $`f=\Theta`$, then $`[X^0]f=1`$ and $`d\,Df=-d\,(DL)\Theta`$ by Step 0(f). Since substitution is a ring homomorphism, $`(d\,Df)(s_i)=-d\,(DL)(s_i)\,\Theta(s_i)`$. This is a product of an element of $`\mathfrak o`$ and two elements of $`\mathcal G`$, so it lies in $`S`$. $`\square`$

**Step 2 (jets of elements of $`S`$).** Let $`R=\iota^{-1}(\mathfrak o)\subseteq\mathbb C`$. We claim: for every polynomial $`Q\in R[X_x]_{x\in\sigma}`$ and every $`F\in S`$, the [jet](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) $`\langle\iota(Q),F\rangle=\iota(Q)(\partial)F|_0`$ lies in $`\mathfrak o`$. We argue by induction on $`Q`$, proving the statement for all $`F\in S`$ at once.

- If $`Q=a\in R`$ is constant, then $`\langle\iota(a),F\rangle=\iota(a)\,[X^0]F\in\mathfrak o`$ by Claim 1.
- If $`Q=Q_1+Q_2`$ and the claim holds for $`Q_1,Q_2`$, then it holds for $`Q`$, because the pairing is additive in the polynomial and $`\iota(Q_1+Q_2)=\iota(Q_1)+\iota(Q_2)`$.
- Suppose $`Q=Q_1X_x`$ and the claim holds for $`Q_1`$. Then $`\iota(Q)=\iota(Q_1)X_x`$. For any polynomial $`P`$, $`(PX_x)(\partial)=P(\partial)\circ\partial_x`$: for monomials $`P=X^m`$ this is $`\partial^m\partial_x`$, and both sides are linear in $`P`$. Hence $`\langle\iota(Q),F\rangle=\langle\iota(Q_1),\partial_xF\rangle`$. This lies in $`\mathfrak o`$ by the induction hypothesis, since $`\partial_xF\in S`$ by Claim 1.

Every polynomial is built from constants by sums and multiplication by variables, so the claim holds for all $`Q`$.

**Step 3 (each factor lies in $`S`$).** Fix $`i\in I`$. By Step 0(d), $`\bar\delta x\in\Lambda`$ for every $`x\in\Lambda`$. So by [the isogeny degree lemma](grh_exists_is_isogeny_of_mul_mem_lattice.md), applied with both period pairs equal to the period pair of $`C`$, there is $`N\in\mathbb N`$ such that multiplication by $`\bar\delta`$ is an [isogeny](../definitions/grh_is_isogeny.md) of degree $`N`$ from that period pair to itself. Since $`\delta\ne0`$ and $`\delta y_i\in\Lambda`$, [the integral factorization of rescaled translates](grh_rescale_translate_eq_theta_pow_mul.md) gives $`u_i\in B`$ with $`G_i(\beta X)=\Theta^Nu_i`$. Substituting $`s_i`$ and using Step 0(e),

```math
F_i=G_i(\ell_i)=\bigl(G_i(\beta X)\bigr)(s_i)=\Theta(s_i)^N\,u_i(s_i).
```

Both $`\Theta(s_i)`$ and $`u_i(s_i)`$ lie in $`\mathcal G`$, so $`F_i\in S`$.

**Step 4 (conclusion).** $`S`$ is a subalgebra and $`I`$ is finite, so $`\prod_{i\in I}F_i\in S`$ by Step 3; the empty product $`1`$ lies in $`S`$. The coefficients of $`Q`$ lie in $`\iota^{-1}(\mathcal O_{\mathbb C_p})=R`$. So Step 2 applied to $`Q`$ and $`F=\prod_iF_i`$ gives

```math
\iota_p(Q)(\partial)\Bigl(\prod_{i\in I}F_i\Bigr)\Big|_0\in\mathcal O_{\mathbb C_p}. \qquad\blacksquare
```

## Formalization

```lean
lemma CMLattice.jet_theta_prod_integral {d} [PrimeSevenModEight d] (C : CMLattice d) {p} [Fact
  p.Prime] [PadicPlace p] {I σ} [Fintype I] [Fintype σ] {c : I → σ → _} {δ} (k : ∀ i x, ‖(ιₚ (conj
  δ))⁻¹ * c i x / d‖ ≤ 1) (u : δ ∈ quadInt d) (h0 : δ ≠ 0) {y : I → ℂ} (w : ∀ i, δ * y i ∈ C.Λ) Q :
  jet _ (.map ιₚ (.map ((valRingCp p).comap ιₚ).subtype Q)) (∏ i, (taylorVia ιₚ (C.twistedTranslate
  1 (y i) C.θ)).subst (linearSeries (c i))) ∈ valRingCp p :=
```
