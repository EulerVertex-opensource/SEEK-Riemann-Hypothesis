---
type: lemma
title: "Positivity of a vacuum coefficient of a determinant-twisted Weil operator"
status: draft
source:
  kind: note
depends_on: [grh_fock_matrix_coeff_eq_real_inner]
uses_definitions: [grh_det_twist, grh_poly_vector, grh_fock_space, grh_real_inner, grh_real_weil, grh_principal_minor, grh_hol_coord, lib_fischer_pairing]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "realInner_detTwist_pos"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "109-119"
---

## Statement

Let $`R`$ and $`C`$ be finite index sets with sign functions $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$, let $`f\colon U(J_\varepsilon)\to U(J_{\varepsilon'})`$ be a monoid homomorphism between the indefinite unitary groups, let $`\gamma\in\mathbb Z`$, and let $`\pi=(\det)^\gamma\,\omega^\infty\circ f`$ be the [determinant twist](../definitions/grh_det_twist.md). Let $`\kappa`$ be a set and $`d\colon C\to\kappa`$ a map, let $`P\in\mathbb C[X_c\mid c\in C]`$ and $`z\in U(J_\varepsilon)`$, and assume:

- $`P\ne0`$;
- the matrices of $`z`$ and of $`f(z)`$ are positive definite;
- $`f(z)_{ij}=0`$ for all $`i,j\in C`$ with $`d(i)\ne d(j)`$;
- $`\partial_i\partial_jP=0`$ for all $`i,j\in C`$ with $`d(i)=d(j)`$ and $`\varepsilon'(i)\ne\varepsilon'(j)`$.

Then $`\langle v_P,\pi(z)v_P\rangle_{\mathcal F}`$ is a positive real number, where $`v_P\in\mathcal F_{\varepsilon'}`$ is the [polynomial vector](../definitions/grh_poly_vector.md) of $`P`$ in the [Fock space](../definitions/grh_fock_space.md) and $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ its [sesquilinear form](../definitions/grh_real_inner.md).

## Proof

**Notation.** Write $`u=f(z)\in U(J_{\varepsilon'})`$, a matrix indexed by $`C`$. For a square complex matrix $`M`$ indexed by $`C`$ let $`L_M`$ be the $`\mathbb C`$-algebra endomorphism of $`\mathbb C[X_c\mid c\in C]`$ with $`L_M(X_b)=\sum_{t\in C}M_{tb}X_t`$. For a polynomial $`F`$ let $`\overline F`$ have the complex conjugate coefficients, and $`\bar M`$ the entrywise conjugate of a matrix $`M`$. Write $`\langle F,G\rangle=\sum_\alpha\alpha!\,[X^\alpha]F\,[X^\alpha]G`$ for the [Fischer pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) on polynomials; it is bilinear (not sesquilinear). Let $`\Pi_\pm`$ be the diagonal matrices with $`(\Pi_\pm)_{cc}=1`$ if $`\varepsilon'(c)=\pm1`$ and $`0`$ otherwise, $`C_\pm=\{c:\varepsilon'(c)=\pm1\}`$, and

```math
A=\Pi_+\,u\,\Pi_++\Pi_-\,\bar u\,\Pi_- .
```

**Claim 1 (Fock form on polynomial vectors).** For all polynomials $`F,G`$, $`\langle v_F,v_G\rangle_{\mathcal F}=\langle\overline F,G\rangle`$.

*Proof.* By definition $`v_F(x)=F(\zeta(x))\,e^{-|x|^2/2}`$, where $`\zeta=\zeta_{\varepsilon'}`$ is the [holomorphic coordinate map](../definitions/grh_hol_coord.md) ($`\zeta(x)_c=\overline{x_c}`$ if $`\varepsilon'(c)=1`$ and $`x_c`$ otherwise). Write $`\mu_C`$ and $`\mu_{\{1\}}`$ for the [scaled Lebesgue measures](../definitions/grh_real_measure.md) on $`\mathbb C^C`$ and $`\mathbb C`$, respectively. The integrand below is a polynomial times a Gaussian, hence integrable, and

```math
\langle v_F,v_G\rangle_{\mathcal F}=\int_{\mathbb C^C}\overline{F(\zeta(x))}\,G(\zeta(x))\,e^{-|x|^2}\,d\mu_C(x)=\int_{\mathbb C^C}\overline{F(w)}\,G(w)\,e^{-|w|^2}\,d\mu_C(w) ,
```

because $`\zeta`$ is an $`\mathbb R`$-linear involution conjugating some coordinates, so it preserves Lebesgue measure and $`|x|`$. The last integral is Bargmann's inner product of the polynomials $`F,G`$, which equals $`\langle\overline F,G\rangle`$, as recorded in the [Fischer pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) (Bargmann 1961, §1). Directly: by sesquilinearity it suffices to take monomials, and by Fubini over the coordinates and polar coordinates $`w=re^{i\theta}`$, $`\int_{\mathbb C}\bar w^a w^b e^{-|w|^2}\,d\mu_{\{1\}}(w)=\delta_{ab}\int_0^\infty 2r^{2a+1}e^{-r^2}\,dr=\delta_{ab}\,a!`$. Hence $`\langle v_{X^\alpha},v_{X^\beta}\rangle_{\mathcal F}=\delta_{\alpha\beta}\,\alpha!`$, which is the Fischer pairing of $`\overline{X^\alpha}=X^\alpha`$ with $`X^\beta`$. $`\square`$

**Claim 2 (substitution identities).** For square matrices $`M,N`$ indexed by $`C`$ and a polynomial $`F`$: $`L_{MN}F=L_M(L_NF)`$ and $`\overline{L_MF}=L_{\bar M}\overline F`$.

*Proof.* Both sides of the first identity are $`\mathbb C`$-algebra maps, so it suffices to check $`X_b`$: $`L_M(\sum_tN_{tb}X_t)=\sum_t N_{tb}\sum_sM_{st}X_s=\sum_s(MN)_{sb}X_s`$. For the second, $`F\mapsto\overline{L_MF}`$ and $`F\mapsto L_{\bar M}\overline F`$ are ring homomorphisms that send a constant $`a`$ to $`\bar a`$ and $`X_b`$ to $`\sum_t\overline{M_{tb}}X_t`$; such a map is determined by these values. $`\square`$

**Claim 3 (adjointness of substitution).** For every square matrix $`z`$ indexed by $`C`$ and all polynomials $`F,G`$, $`\langle F,L_zG\rangle=\langle L_{z^{\mathsf T}}F,G\rangle`$.

*Proof.* Two facts. (i) $`\langle X_iF,G\rangle=\langle F,\partial_iG\rangle`$: take $`F=X^\alpha`$ and $`G=X^\beta`$, and write $`\mathbf e_i`$ for the unit multi-index in coordinate $`i`$. The first pairing is $`\beta!\,\delta_{\alpha+\mathbf e_i,\beta}`$. If $`\beta_i=0`$, the derivative and the first pairing both vanish. For $`\beta_i>0`$, the second pairing is $`\beta_i\langle X^\alpha,X^{\beta-\mathbf e_i}\rangle=\beta!\,\delta_{\alpha,\beta-\mathbf e_i}=\beta!\,\delta_{\alpha+\mathbf e_i,\beta}`$; extend bilinearly. (ii) $`L_zG`$ is $`G`$ evaluated at $`Y_a=\sum_tz_{ta}X_t`$, and $`\partial_iY_a=z_{ia}`$, so by the chain rule $`\partial_i(L_zG)=\sum_az_{ia}\,L_z(\partial_aG)`$. Also $`L_z`$ maps each monomial of degree $`k`$ to a homogeneous polynomial of degree $`k`$, so $`L_zG`$ and $`G`$ have the same constant term. Now induct on $`F`$; both sides are linear in $`F`$. For a constant $`F=a`$: $`\langle a,L_zG\rangle=a\,[X^0]L_zG=a\,[X^0]G=\langle L_{z^{\mathsf T}}a,G\rangle`$. If the claim holds for $`F`$ (and all $`G`$), then for $`X_iF`$, using (i), (ii), the induction hypothesis, (i) again, and $`L_{z^{\mathsf T}}X_i=\sum_az_{ia}X_a`$:

```math
\langle X_iF,L_zG\rangle=\sum_az_{ia}\langle F,L_z\partial_aG\rangle=\sum_az_{ia}\langle L_{z^{\mathsf T}}F,\partial_aG\rangle=\Bigl\langle\Bigl(\sum_az_{ia}X_a\Bigr)L_{z^{\mathsf T}}F,G\Bigr\rangle=\langle L_{z^{\mathsf T}}(X_iF),G\rangle .
```

$`\square`$

**Claim 4 (positivity on conjugate pairs).** For every polynomial $`R\ne0`$, $`\langle\overline R,R\rangle=\sum_\alpha\alpha!\,\bigl|[X^\alpha]R\bigr|^2`$, a positive real number, since some coefficient is nonzero and all $`\alpha!>0`$. $`\square`$

**Claim 5 (positivity of $`A`$ and of the minor).** $`A`$ is Hermitian positive definite, $`A^{-1}=bb^*`$ for some complex matrix $`b`$, and $`\Delta_{\varepsilon'=-1}(u)>0`$.

*Proof.* By hypothesis $`u`$ is Hermitian positive definite. Its principal blocks $`u_{++}=(u_{ij})_{i,j\in C_+}`$ and $`u_{--}`$ are Hermitian positive definite, since $`x^*u_{++}x=\tilde x^*u\tilde x`$ with $`\tilde x`$ the extension of $`x`$ by zero. The conjugate $`\overline{u_{--}}`$ is Hermitian positive definite as well, since $`x^*\overline{u_{--}}x=\overline{\bar x^*u_{--}\bar x}`$. Ordering $`C_+`$ before $`C_-`$, $`A`$ is block diagonal with blocks $`u_{++}`$ and $`\overline{u_{--}}`$ (an empty block contributes nothing), so $`A`$ is Hermitian positive definite, hence invertible with Hermitian positive definite inverse. Taking $`b`$ to be the positive square root of $`A^{-1}`$ (Horn and Johnson, *Matrix Analysis*, Thm. 7.2.6) gives $`A^{-1}=bb^*`$. Finally $`\Delta_{\varepsilon'=-1}(u)=\det u_{--}`$ is the determinant of a Hermitian positive definite matrix, a product of positive eigenvalues (and $`1`$ if $`C_-=\emptyset`$), so it is positive. $`\square`$

**Step 1 (reduction).** By the definition of the [determinant twist](../definitions/grh_det_twist.md), $`\pi(z)v_P=(\det z)^\gamma\,\omega^\infty_{\varepsilon'}(u)v_P`$, with $`\omega^\infty_{\varepsilon'}`$ the [Weil representation](../definitions/grh_real_weil.md). Since $`z`$ is Hermitian positive definite, $`\det z>0`$, so $`(\det z)^\gamma`$ is a positive real number for every $`\gamma\in\mathbb Z`$. As the form is linear in its second slot,

```math
\langle v_P,\pi(z)v_P\rangle_{\mathcal F}=(\det z)^\gamma\,\langle v_P,\omega^\infty_{\varepsilon'}(u)v_P\rangle_{\mathcal F}.
```

**Step 2 (matrix-coefficient formula).** Apply [the matrix-coefficient formula](grh_fock_matrix_coeff_eq_real_inner.md) with index set $`C`$, signs $`\varepsilon'`$, the element $`u\in U(J_{\varepsilon'})`$, the map $`d`$ and $`Q=P`$. Its hypotheses hold: $`u_{ij}=0`$ whenever $`d(i)\ne d(j)`$, and $`P`$ lies in the set $`K`$ of that statement because $`\partial_i\partial_jP=0`$ whenever $`d(i)=d(j)`$ and $`\varepsilon'(i)\ne\varepsilon'(j)`$. The matrix $`A`$ there is the $`A`$ above. Hence

```math
\langle v_P,\omega^\infty_{\varepsilon'}(u)v_P\rangle_{\mathcal F}=\Delta_{\varepsilon'=-1}(u)^{-1}\,\langle v_{L_{A^{-1}}P},v_P\rangle_{\mathcal F}.
```

**Step 3 (rewriting the Fock form).** Let $`b`$ be as in Claim 5 and put $`R=L_{b^*}P`$. By Claim 2, $`L_{A^{-1}}P=L_{bb^*}P=L_bR`$. By Claim 1 and then Claim 2,

```math
\langle v_{L_bR},v_P\rangle_{\mathcal F}=\langle\overline{L_bR},P\rangle=\langle L_{\bar b}\overline R,P\rangle .
```

Apply Claim 3 with $`z=b^*`$, whose transpose is $`z^{\mathsf T}=\bar b`$, and $`F=\overline R`$, $`G=P`$: $`\langle L_{\bar b}\overline R,P\rangle=\langle\overline R,L_{b^*}P\rangle=\langle\overline R,R\rangle`$.

**Step 4 (nonvanishing).** If $`R=0`$, then by Claim 2, $`P=L_{AA^{-1}}P=L_A(L_b(L_{b^*}P))=L_A(L_bR)=0`$, contradicting $`P\ne0`$. So $`R\ne0`$, and $`\langle\overline R,R\rangle`$ is a positive real number by Claim 4.

**Step 5 (conclusion).** Combining Steps 1 to 4,

```math
\langle v_P,\pi(z)v_P\rangle_{\mathcal F}=(\det z)^\gamma\,\Delta_{\varepsilon'=-1}(u)^{-1}\,\langle\overline R,R\rangle ,
```

a product of three positive real numbers (the middle one by Claim 5). Hence $`\langle v_P,\pi(z)v_P\rangle_{\mathcal F}`$ is a positive real number. $`\blacksquare`$

## Formalization

```lean
lemma realInner_detTwist_pos {κ} (d : C → κ) {P z} : P ≠ 0 ∧ z.1.1.PosDef ∧ (f z).1.1.PosDef ∧ (∀ i
  j, d i ≠ d j → (f z).1 i j = 0) ∧ (∀ i j, d i = d j ∧ ε' i ≠ ε' j → pderiv i (pderiv j P) = 0) →
  0 < realInner (polyVector _ P) (detTwist f γ z P) :=
```
