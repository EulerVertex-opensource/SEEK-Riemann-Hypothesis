---
type: lemma
title: "Neatness of congruence levels of large norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_is_signed_frame_for, grh_is_frame_for, grh_congruence_gl, grh_rat_conj]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsSignedFrameFor.eq_one_of_congr_large_norm"
  module: "Lib.Shimura.IntegralModel.NeatLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/IntegralModel/NeatLevel.lean"
  lines: "289-306"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding](../definitions/grh_cm_type_2.md) $`\Phi_w`$ for each infinite place $`w`$, with at least two infinite places and a distinguished infinite place $`v_0`$. Let $`n`$ be a nonempty finite index set, $`\widehat{\mathcal O}_E`$ the integral finite adeles, $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$, $`\ell\in\mathrm{Mat}_{n\times n}(\mathbb C)`$, $`\beta\in\mathrm{Mat}_{n\times n}(E)`$ and $`y\in\mathrm{GL}_n(E)`$. Let $`J`$ be an ideal of $`\widehat{\mathcal O}_E`$ and $`I`$ an ideal of $`\mathcal O_E`$. Write $`\iota_f(y)`$ for the diagonal image of $`y`$ in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ and $`k=x^{-1}\iota_f(y)x`$. Assume:

1. $`x`$ is a [signed frame](../definitions/grh_is_signed_frame_for.md) for $`(\ell,\beta)`$;
2. $`k^{-1}`$ is a [frame](../definitions/grh_is_frame_for.md) for the identity form $`I_n`$, meaning that $`(k^{-1})^*k^{-1}`$ is a scalar multiple of $`I_n`$ by the image of some profinite integer unit $`\varepsilon\in\widehat{\mathbb Z}^\times`$;
3. $`k`$ lies in the [congruence subgroup](../definitions/grh_congruence_gl.md) $`\Gamma(J\mathbb A)\le\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ of matrices congruent to $`1`$ modulo $`J\mathbb A`$, where $`J\mathbb A`$ denotes the image of $`J`$ under $`\widehat{\mathcal O}_E\hookrightarrow\mathbb A_{E,f}`$;
4. $`y`$ fixes $`\ell`$ under [conjugation through the distinguished embedding](../definitions/grh_rat_conj.md): $`y_{v_0}\,\ell\,y_{v_0}^{-1}=\ell`$;
5. $`(2|n|)^{[E:\mathbb Q]}<\mathrm N(I)`$;
6. $`J\cap\mathcal O_E\subseteq I`$, where $`J\cap\mathcal O_E`$ is the preimage of $`J`$ under $`\mathcal O_E\to\widehat{\mathcal O}_E`$.

Then $`y=1`$.

## Proof

**Notation.** Write $`\bar e`$ for CM conjugation on $`E`$ and $`M^*=\bar M^{\mathsf T}`$ for the conjugate transpose of a matrix over $`E`$. On $`\mathbb A_{E,f}`$, $`M^*`$ is the conjugate transpose for the involution induced by CM conjugation. For a matrix $`M`$ over $`E`$, $`M_f`$ is its entrywise image in $`\mathbb A_{E,f}`$, so $`\iota_f(y)=y_f`$. As in the [frame](../definitions/grh_is_frame_for.md) definition, $`\iota\colon\mathbb A_{\mathbb Q,f}\to\mathbb A_{E,f}`$ is the inclusion. The involution of $`\mathbb A_{E,f}`$ is a ring automorphism. It extends CM conjugation on the image of $`E`$ and is trivial on $`\iota(\mathbb A_{\mathbb Q,f})`$. Hence $`(AB)^*=B^*A^*`$, $`(M^*)_f=(M_f)^*`$, and scalars $`\iota(t)`$ pass through $`^*`$ unchanged. For an infinite place $`w`$ write $`Y_w=\Phi_w(y)\in\mathrm{GL}_n(\mathbb C)`$ (entrywise), and put $`d=[E:\mathbb Q]`$ and $`N=|n|\ge1`$. Recall that $`k=x^{-1}y_fx`$.

**Claim 0 (conjugation commutes with embeddings).** For every ring homomorphism $`\sigma\colon E\to\mathbb C`$ and every $`e\in E`$, $`\sigma(\bar e)=\overline{\sigma(e)}`$. Hence $`\Phi_w(M^*)=\Phi_w(M)^*`$ for every matrix $`M`$ over $`E`$.

*Proof.* $`E`$ is a totally imaginary quadratic extension of the totally real field $`E^+`$, so $`E=E^+(\sqrt\alpha)`$ for some $`\alpha\in E^+`$. For every $`\sigma`$, $`\sigma(\alpha)\in\mathbb R`$ and $`\sigma(\sqrt\alpha)\notin\mathbb R`$. Since $`\sigma(\sqrt\alpha)^2=\sigma(\alpha)`$, this forces $`\sigma(\alpha)<0`$, and $`\sigma(\sqrt\alpha)`$ is purely imaginary. Write $`e=u+v\sqrt\alpha`$ with $`u,v\in E^+`$, so that $`\bar e=u-v\sqrt\alpha`$. Then $`\sigma(u),\sigma(v)`$ are real and $`\overline{\sigma(e)}=\sigma(u)-\sigma(v)\sigma(\sqrt\alpha)=\sigma(\bar e)`$. $`\square`$

**Claim 1 (similitude over the finite adeles).** There is $`\varepsilon\in\widehat{\mathbb Z}^\times`$ with $`(y^*\beta y)_f=\iota(\varepsilon)^{-1}\beta_f`$.

*Proof.* By hypothesis 1, $`x`$ is a frame for $`\beta`$: $`x^*\beta_fx=\iota(\delta)I_n`$ with $`\delta\in\widehat{\mathbb Z}^\times`$. Since $`x`$ is invertible, this gives $`\beta_f=\iota(\delta)(x^{-1})^*x^{-1}`$. By hypothesis 2, $`(k^{-1})^*k^{-1}=\iota(\varepsilon)I_n`$ with $`\varepsilon\in\widehat{\mathbb Z}^\times`$. Multiply this on the left by $`k^*`$ and on the right by $`k`$, using $`(k^{-1})^*=(k^*)^{-1}`$: we get $`I_n=\iota(\varepsilon)k^*k`$, so $`k^*k=\iota(\varepsilon)^{-1}I_n`$. Now $`y_f=xkx^{-1}`$, hence

```math
(y^*\beta y)_f=(x^{-1})^*k^*\,(x^*\beta_fx)\,k\,x^{-1}=\iota(\delta)(x^{-1})^*k^*k\,x^{-1}=\iota(\delta)\iota(\varepsilon)^{-1}(x^{-1})^*x^{-1}=\iota(\varepsilon)^{-1}\beta_f .
```

$`\square`$

**Claim 2 (the multiplier is $`1`$).** $`y^*\beta y=\beta`$.

*Proof.* The setting has at least two infinite places, so fix an infinite place $`w\neq v_0`$. By hypothesis 1 ([signed frame](../definitions/grh_is_signed_frame_for.md)), $`P=\Phi_w(\beta)`$ is positive definite. Since $`n\ne\emptyset`$, $`P\neq0`$, so $`\beta\ne0`$; choose $`(i,j)`$ with $`\beta_{ij}\ne0`$. Put $`s=\varepsilon^{-1}\in\widehat{\mathbb Z}^\times`$ and $`e=(y^*\beta y)_{ij}/\beta_{ij}\in E`$. A nonzero element of $`E`$ is a unit of $`\mathbb A_{E,f}`$. So entry $`(i,j)`$ of Claim 1 gives $`e_f=\iota(s)`$ in $`\mathbb A_{E,f}`$.

Fix a prime $`p`$. Reading this at the places $`v\mid p`$ gives $`e=s_p`$ in $`E_v`$ for every $`v\mid p`$, where $`\mathbb Q_p\subseteq E_v`$ and $`s_p\in\mathbb Q_p`$ is the $`p`$-component of $`s`$. The canonical map $`E\otimes_{\mathbb Q}\mathbb Q_p\to\prod_{v\mid p}E_v`$ is an isomorphism (Neukirch, *Algebraic Number Theory*, Ch. II, Prop. 8.3). It sends $`e\otimes1`$ and $`1\otimes s_p`$ to the same element, so $`e\otimes1=1\otimes s_p`$. Choose a $`\mathbb Q`$-basis $`e_1=1,e_2,\dots,e_d`$ of $`E`$ and write $`e=\sum_iq_ie_i`$ with $`q_i\in\mathbb Q`$. Then $`E\otimes\mathbb Q_p`$ is free over $`\mathbb Q_p`$ on the $`e_i\otimes1`$, and comparing coordinates gives $`q_1=s_p`$ and $`q_i=0`$ for $`i\ge2`$. Thus $`e=q_1\in\mathbb Q`$ and $`s_p=e`$ for every prime $`p`$.

Since $`s_p\in\mathbb Z_p^\times`$ for all $`p`$, the rational number $`e`$ is a $`p`$-adic unit for every $`p`$, so $`e=\pm1`$. Claim 1 now reads $`(y^*\beta y)_f=e\,\beta_f`$, and since $`E\to\mathbb A_{E,f}`$ is injective, $`y^*\beta y=e\beta`$. Apply $`\Phi_w`$ and Claim 0: $`Y_w^*PY_w=eP`$. Take any $`u\in\mathbb C^n\setminus\{0\}`$. Then $`Y_wu\ne0`$, so $`0<(Y_wu)^*P(Y_wu)=e\,u^*Pu`$, and $`u^*Pu>0`$ gives $`e>0`$. Hence $`e=1`$. $`\square`$

**Claim 3 (eigenvalues on the unit circle).** For every infinite place $`w`$, every eigenvalue $`r`$ of $`Y_w`$ satisfies $`|r|=1`$.

*Proof.* Put $`P_w=\Phi_w(\beta)\ell`$ if $`w=v_0`$ and $`P_w=\Phi_w(\beta)`$ otherwise. By hypothesis 1, $`P_w`$ is positive definite (in particular Hermitian). Applying $`\Phi_w`$ to Claim 2 and using Claim 0 gives $`Y_w^*\Phi_w(\beta)Y_w=\Phi_w(\beta)`$. For $`w\ne v_0`$ this is $`Y_w^*P_wY_w=P_w`$. For $`w=v_0`$, hypothesis 4 (the [conjugation](../definitions/grh_rat_conj.md) $`Y_{v_0}\ell Y_{v_0}^{-1}=\ell`$) gives $`Y_{v_0}\ell=\ell Y_{v_0}`$, hence

```math
Y_{v_0}^*P_{v_0}Y_{v_0}=Y_{v_0}^*\Phi_{v_0}(\beta)Y_{v_0}\ell=\Phi_{v_0}(\beta)\ell=P_{v_0}.
```

Now let $`Y_wu=ru`$ with $`u\ne0`$. Then $`u^*P_wu=(Y_wu)^*P_w(Y_wu)=|r|^2u^*P_wu`$, and $`u^*P_wu>0`$, so $`|r|=1`$. $`\square`$

**Claim 4 (integrality).** Put $`a=\mathrm{tr}(y-1)=\mathrm{tr}y-N\in E`$. Then $`a\in\mathcal O_E`$ and $`a\in I`$.

*Proof.* By hypothesis 3, $`k`$ lies in the [congruence subgroup](../definitions/grh_congruence_gl.md) $`\Gamma(J\mathbb A)`$. So $`k`$ has entries in $`\widehat{\mathcal O}_E`$, and each diagonal entry $`(k-1)_{ii}`$ is the image of an element of $`J`$. Summing, $`\mathrm{tr}(k-1)`$ is the image of an element of $`J`$. Since $`k-1=x^{-1}(y_f-1)x`$ and the trace is invariant under conjugation,

```math
\mathrm{tr}(k-1)=\mathrm{tr}(y_f-1)=a_f .
```

If $`a=0`$, then $`a\in\mathcal O_E`$ and $`a\in I`$ immediately. Assume now that $`a\neq0`$. Since $`a_f`$ lies in $`\widehat{\mathcal O}_E`$, the element $`a`$ is integral at every finite place of $`E`$. By unique factorization of nonzero fractional ideals of the Dedekind domain $`\mathcal O_E`$, the nonzero fractional ideal $`a\mathcal O_E`$ has nonnegative exponents at all prime ideals, so $`a\mathcal O_E\subseteq\mathcal O_E`$ and hence $`a\in\mathcal O_E`$. Because $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ and $`a_f=\mathrm{tr}(k-1)`$ is the image of an element of $`J`$, the image of $`a`$ in $`\widehat{\mathcal O}_E`$ lies in $`J`$, so $`a\in J\cap\mathcal O_E\subseteq I`$ by hypothesis 6. $`\square`$

**Claim 5 ($`a=0`$).** $`\mathrm{tr}y=N`$.

*Proof.* Fix an infinite place $`w`$. The trace $`\Phi_w(\mathrm{tr}y)=\mathrm{tr}Y_w`$ is the sum of the $`N`$ eigenvalues of $`Y_w`$ counted with multiplicity. By Claim 3 each has modulus $`1`$, so $`|\Phi_w(\mathrm{tr}y)|\le N`$ and $`|\Phi_w(a)|\le N+N=2N`$. Since $`E`$ is totally complex, its $`d`$ complex embeddings are the pairs $`\Phi_w,\overline{\Phi_w}`$, one pair for each of the $`d/2`$ infinite places $`w`$. Hence

```math
|N_{E/\mathbb Q}(a)|=\prod_w|\Phi_w(a)|^2\le(2N)^{d}<\mathrm N(I)
```

by hypothesis 5. In particular $`\mathrm N(I)\ge1`$. Since $`a\in I`$ (Claim 4), $`a\mathcal O_E\subseteq I`$, so $`I`$ divides $`a\mathcal O_E`$. By multiplicativity of the absolute norm and $`\mathrm N(a\mathcal O_E)=|N_{E/\mathbb Q}(a)|`$, the integer $`\mathrm N(I)`$ divides $`N_{E/\mathbb Q}(a)`$ (trivially if $`a=0`$). An integer of absolute value less than $`\mathrm N(I)`$ that is divisible by $`\mathrm N(I)`$ is $`0`$. So $`N_{E/\mathbb Q}(a)=0`$, which gives $`a=0`$. $`\square`$

**Claim 6 (conclusion).** $`y=1`$.

*Proof.* Fix an infinite place $`w\ne v_0`$. Put $`Y=Y_w`$ and $`P=\Phi_w(\beta)`$. Then $`P`$ is positive definite, and $`Y^*PY=P`$ by the proof of Claim 3. By Claim 5, $`\mathrm{tr}Y=\Phi_w(\mathrm{tr}y)=N`$. From $`Y^*PY=P`$ we get $`Y^{-1}=P^{-1}Y^*P`$. Hence $`\mathrm{tr}Y^{-1}=\mathrm{tr}Y^*=\overline{\mathrm{tr}Y}=N`$, and also $`\mathrm{tr}(P^{-1}Y^*PY)=\mathrm{tr}I_n=N`$. Put $`Z=Y-1`$. Then

```math
\mathrm{tr}(P^{-1}Z^*PZ)=\mathrm{tr}(P^{-1}Y^*PY)-\mathrm{tr}(P^{-1}Y^*P)-\mathrm{tr}(Y)+\mathrm{tr}(I_n)=N-N-N+N=0 .
```

Let $`R=P^{1/2}`$ be the positive definite Hermitian square root of $`P`$ and put $`M=RZR^{-1}`$. Then $`M^*M=R^{-1}Z^*PZR^{-1}`$, so

```math
\sum_{i,j}|M_{ij}|^2=\mathrm{tr}(M^*M)=\mathrm{tr}(P^{-1}Z^*PZ)=0 .
```

Thus $`M=0`$, hence $`Z=0`$ and $`\Phi_w(y)=I_n`$. A ring homomorphism out of a field is injective, so $`y=1`$ entrywise, and therefore $`y=1`$ in $`\mathrm{GL}_n(E)`$. $`\square`$

## Formalization

```lean
lemma IsSignedFrameFor.eq_one_of_congr_large_norm (h : IsSignedFrameFor x ℓ β) {I} J (f :
  IsScalarFrame (x⁻¹ * toFinGL y * x)⁻¹ 1) (k : x⁻¹ * toFinGL y * x ∈
  congruenceGL (.map (Algebra.linearMap (Ô E) _) J) id) (hℓ : ratConj y ℓ = ℓ)
  (b : (2 * card n) ^ finrank ℚ E < absNorm I) (c : under (𝓞 E) J ≤ I) : y = 1 :=
```
