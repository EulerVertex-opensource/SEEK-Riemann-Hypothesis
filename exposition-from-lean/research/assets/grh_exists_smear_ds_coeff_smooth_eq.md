---
type: lemma
title: "Every vector of the coefficient module is a smear of the coefficient"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_haar_u, lib_haar_measure_uniqueness, lib_uniqueness_invariant_measures, grh_right_deriv_smear, grh_integral_mul_ds_coeff_translate, grh_integral_conj_weight_minors_mul_ds_coeff, grh_gap_is_k_dominant_lowest_k_type, grh_k_type_norm_sq_pos, grh_ds_coeff_inv, grh_is_haar_measure_haar_u, grh_compact_dual_haar_measure]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_ds_module, grh_ds_coeff_smooth, grh_ds_coeff, grh_smooth_u, grh_haar_u, grh_hc_param_has_gap, grh_haar_k, grh_lowest_k_type, grh_weight_minors, grh_cayley_denom, grh_cayley_chart, grh_skew_of_real, grh_k_type_norm_sq]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_smear_dsCoeffSmooth_eq"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "64-79"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ a sign vector, $`A\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that has a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$. Put $`G=U(J_\varepsilon)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`dy`$, let $`\psi_\lambda\in C^\infty(G,\mathbb C)`$ be the [smooth Flensted–Jensen coefficient](../definitions/grh_ds_coeff_smooth.md), and let $`D_\lambda=\mathcal U(\mathfrak g)\psi_\lambda`$ be the [module it generates](../definitions/grh_ds_module.md). Write $`C^\infty_c(G)`$ for the complex subspace of [smooth functions](../definitions/grh_smooth_u.md) $`\beta\in C^\infty(G,\mathbb C)`$ with compact support in $`G`$. For $`\beta\in C^\infty_c(G)`$ put

```math
S(\beta)(g)=\int_G\beta(y^{-1})\,\psi_\lambda(gy)\,dy\qquad(g\in G).
```

Then for every $`f\in D_\lambda`$ there is $`\beta\in C^\infty_c(G)`$ with $`S(\beta)=f`$ as functions on $`G`$.

## Proof

Put $`N=|n|`$, $`J=J_\varepsilon`$, and write $`\psi=\psi_\lambda`$. We regard $`\psi`$ both as a function on $`G`$ and, through the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), as a function on complex $`n\times n`$ matrices. The two agree on $`G`$. Let $`K=\{k\in G:k^*k=I\}`$ be the maximal compact subgroup, with its [Haar probability measure](../definitions/grh_haar_k.md) $`dk`$. Let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, $`m_\Lambda`$ the [weight minors](../definitions/grh_weight_minors.md) of weight $`\Lambda`$, and $`c_\Lambda=\int_K|m_\Lambda(k)|^2\,dk`$. Norms of matrices are operator norms. Write $`\mu`$ for the measure $`dy`$ on $`G`$ and $`dR`$ for the complexified right-derivative action on $`C^\infty(G,\mathbb C)`$, as in the [definition](../definitions/grh_ds_module.md) of $`D_\lambda`$. By the definition of a [large gap](../definitions/grh_has_large_gap.md), $`l`$ is injective, $`l_i+N-1`$ is even for every $`i`$, and $`|l_i-l_j|\ge2(500N^3+A)`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. In particular $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h=500N^3+A`$.

**Step 1 (measure facts).** The relation $`g^*Jg=J`$ is a closed condition on $`M_n(\mathbb C)`$, and it forces $`|\det g|=1`$. Hence $`G`$ is a closed subset of $`M_n(\mathbb C)`$, so $`G`$ is a locally compact, second countable group, and bounded closed subsets of $`G`$ are compact. The matrix $`J=\mathrm{diag}(\varepsilon)`$ has real diagonal entries $`\pm1`$, so $`J^*=J`$ and $`J^2=I`$. In particular $`J^{-1}=J`$ and $`J^*J=I`$, so $`\|J\|=1`$ and $`|\det J|=1`$. Every closed subset of $`M_n(\mathbb C)`$ is a countable union of compact sets, so $`G`$ is $`\sigma`$-compact, and $`G`$ is Lindelöf.

*Claim 1.* With the topology on $`G`$ induced from $`M_n(\mathbb C)`$, $`\mu(C)<\infty`$ for every compact $`C\subseteq G`$ and $`\mu(V)>0`$ for every nonempty open $`V\subseteq G`$.

*Proof of Claim 1.* Let $`\mathrm{Leb}`$ be product Lebesgue measure on $`M_n(\mathbb R)`$. By the [definition](../definitions/grh_haar_u.md) of $`\mu`$, $`\mu=(C_J)_*\bigl(\iota_J^*(w_J\,d\mathrm{Leb})\bigr)`$, where $`B_J(y)=I-\tfrac12J^{-1}\mathrm{sk}(y)`$ is the [Cayley denominator](../definitions/grh_cayley_denom.md), $`\Omega_J=\{y\in M_n(\mathbb R):\det B_J(y)\ne0\}`$, and $`C_J(y)=2B_J(y)^{-1}-I\in G`$ is the [Cayley chart](../definitions/grh_cayley_chart.md) on $`\Omega_J`$. The set $`\Omega_J`$ is open, and $`C_J`$ is continuous on it, hence Borel measurable. So $`\mu(E)=\int_{\Omega_J\cap C_J^{-1}(E)}w_J\,d\mathrm{Leb}`$ for every Borel set $`E\subseteq G`$. For $`y\in\Omega_J`$ the density $`w_J(y)=(|\det B_J(y)|^{2})^{-d}/\mathrm{vol}U(d)`$, with $`d=N`$, is finite and strictly positive, because $`|\det J|=1`$, $`\det B_J(y)\ne0`$ and $`\mathrm{vol}U(d)>0`$.

(a) *$`\mu(G)>0`$.* We have $`\mu(G)=\int_{\Omega_J}w_J\,d\mathrm{Leb}`$. The set $`\Omega_J`$ is open and contains $`0`$, since $`B_J(0)=I`$, so it has positive Lebesgue measure. As $`w_J>0`$ on $`\Omega_J`$, the integral is positive.

(b) *$`\mu`$ is $`\sigma`$-finite.* This follows from [part 6 of the Cayley-chart facts](grh_compact_dual_haar_measure.md), since $`J^*=J`$ and $`J^2=I`$. We give the finite-measure cover explicitly. For $`y\in\Omega_J`$ and $`g=C_J(y)`$ we have $`g+I=2B_J(y)^{-1}`$, so $`g+I`$ is invertible with $`(g+I)^{-1}=\tfrac12B_J(y)`$. For $`m\ge1`$ let $`F_m`$ be the set of $`g\in G`$ with $`\|g\|\le m`$ and $`\|v\|\le m\|(g+I)v\|`$ for all $`v\in\mathbb C^n`$. It is closed in $`G`$, being an intersection of closed conditions, hence Borel. For $`g\in G`$, the condition on $`v`$ says exactly that $`g+I`$ is invertible with $`\|(g+I)^{-1}\|\le m`$. So $`\bigcup_mF_m=G_0:=\{g\in G:g+I\text{ invertible}\}`$, and $`G\setminus G_0`$ is closed. Since $`C_J(\Omega_J)\subseteq G_0`$, we get $`\mu(G\setminus G_0)=0`$. Now let $`y\in\Omega_J\cap C_J^{-1}(F_m)`$ and $`g=C_J(y)`$. Then $`\|B_J(y)\|=2\|(g+I)^{-1}\|\le2m`$. Since $`\mathrm{sk}(y)=2J(I-B_J(y))`$ and $`\|J\|=1`$, this gives $`\|\mathrm{sk}(y)\|\le2+4m`$. Put $`Y=\mathrm{sk}(y)`$. By the [defining entry formula](../definitions/grh_skew_of_real.md), $`Y_{aa}=i y_{aa}`$, so $`y_{aa}=\mathrm{Im}Y_{aa}`$. For $`a\ne b`$, we have $`Y_{ab}=\bigl((y_{ab}-y_{ba})+i(y_{ab}+y_{ba})\bigr)/\sqrt{2}`$, so $`y_{ab}=(\mathrm{Re}Y_{ab}+\mathrm{Im}Y_{ab})/\sqrt{2}`$. Cauchy–Schwarz gives $`|y_{ab}|\le |Y_{ab}|`$ off the diagonal, and equality holds on the diagonal. Since $`Y_{ab}=e_a^*Y e_b`$ for the standard unit vectors, $`|Y_{ab}|\le\|Y\|\le 2+4m`$. Thus $`y`$ lies in the box $`R_m=[-(2+4m),2+4m]^{n\times n}`$. Also $`|\det B_J(y)|^{-1}=|\det\tfrac12(g+I)|\le\bigl(\tfrac{m+1}2\bigr)^{d}`$, so $`w_J(y)\le\bigl(\tfrac{m+1}2\bigr)^{2d^2}/\mathrm{vol}U(d)`$. Hence $`\mu(F_m)\le\mathrm{Leb}(R_m)\bigl(\tfrac{m+1}2\bigr)^{2d^2}/\mathrm{vol}U(d)<\infty`$. Thus $`G`$ is covered by the countably many Borel sets $`G\setminus G_0`$ and $`F_m`$ ($`m\ge1`$), each of finite $`\mu`$-measure. By (a), some $`F_m`$ is a Borel set $`A`$ with $`0<\mu(A)<\infty`$.

(c) *$`\mu`$ is left invariant.* Let $`x\in G`$, and let $`\phi\colon G\to G`$, $`\phi(g)=xg`$. It is a bijection with inverse $`g\mapsto x^{-1}g`$. Apply [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with $`J'=J`$, $`a=x`$, $`b=I`$ and the real scalar $`1`$; the hypothesis $`b^*(1\cdot J)b=J`$ holds. It gives $`\phi_*\mu=\mu`$, that is, $`\mu(x^{-1}E)=\mu(E)`$ for every Borel $`E\subseteq G`$ and every $`x\in G`$.

(d) *Comparison with a Haar measure.* $`G`$ is a locally compact Hausdorff group, so by [existence and uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md) it carries a nonzero left-invariant Radon measure $`\nu`$. Since $`G`$ is a countable union of compact sets $`K_j`$ and $`\nu`$ is finite on compact sets, $`\nu`$ is $`\sigma`$-finite, and $`\nu(G)>0`$ forces $`0<\nu(K_j)<\infty`$ for some $`j`$. Equip $`G`$ with its Borel $`\sigma`$-algebra. Since $`G`$ is second countable, every open subset of $`G\times G`$ is a countable union of products of basic open sets, so the Borel $`\sigma`$-algebra of $`G\times G`$ equals the product of the Borel $`\sigma`$-algebras. Therefore the continuous multiplication $`G\times G\to G`$ and the continuous inversion are measurable. By (b) and (c), [uniqueness of invariant measures](../library/halmos_measure_theory/assets/lib_uniqueness_invariant_measures.md), applied with $`E_0=K_j`$, gives a constant $`c_0\in[0,\infty]`$ with $`\mu(E)=c_0\,\nu(E)`$ for every Borel set $`E`$. For the set $`A`$ from (b), $`c_0\nu(A)=\mu(A)\in(0,\infty)`$. This rules out $`c_0=0`$, and also $`c_0=\infty`$, since then $`c_0\nu(A)\in\{0,\infty\}`$. So $`0< c_0<\infty`$.

Now, if $`C\subseteq G`$ is compact, then $`\mu(C)=c_0\nu(C)<\infty`$, because the Radon measure $`\nu`$ is finite on compact sets. If $`V\subseteq G`$ is nonempty and open, pick $`v\in V`$. Every $`g\in G`$ lies in $`(gv^{-1})V`$, so the open sets $`xV`$ ($`x\in G`$) cover $`G`$. Since $`G`$ is Lindelöf, countably many of them, $`x_1V,x_2V,\dots`$, cover $`G`$. If $`\mu(V)=0`$, then by (c) $`\mu(G)\le\sum_i\mu(x_iV)=\sum_i\mu(V)=0`$, contradicting (a). Hence $`\mu(V)>0`$. These two conclusions also follow from [parts 1 and 2 of the Haar measure theorem for the Cayley chart](grh_is_haar_measure_haar_u.md), since $`J`$ is a Hermitian involution and $`G`$ has the induced matrix topology.

Consequently every continuous, compactly supported function $`u\colon G\to\mathbb C`$ is $`\mu`$-integrable. Indeed, $`u`$ is Borel measurable, and since $`G`$ is second countable its range is separable, so $`u`$ is strongly measurable. If $`C`$ is its compact closed support and $`M=\max_{C\cup\{I\}}|u|`$, then $`|u|\le M\,\mathbf 1_C`$ and $`\int_G|u|\,d\mu\le M\mu(C)<\infty`$.

**Step 2 (the bump $`\beta`$).** Choose a real-smooth function $`\chi\colon M_n(\mathbb C)\to[0,1]`$ with $`\chi(x)=1`$ for $`\|x\|\le1`$ and $`\chi(x)=0`$ for $`\|x\|\ge2`$. Such a function exists by the smooth Urysohn lemma on the finite-dimensional real vector space $`M_n(\mathbb C)`$ (Lee, *Introduction to Smooth Manifolds*, 2nd ed., Prop. 2.25), applied to the closed set $`\{\|x\|\le1\}`$ inside the open set $`\{\|x\|<2\}`$. By the definition of the [smooth coefficient](../definitions/grh_ds_coeff_smooth.md), there is a real-smooth $`P\colon M_n(\mathbb C)\to\mathbb C`$ with $`P(g)=\psi(g)`$ for all $`g\in G`$. The map $`x\mapsto xx^*`$ is real-polynomial, so $`Q(x)=\chi(xx^*)^2P(x)`$ is real-smooth on $`M_n(\mathbb C)`$. Its restriction

```math
\beta(y)=\chi(yy^*)^2\,\psi(y)\qquad(y\in G)
```

therefore lies in $`C^\infty(G,\mathbb C)`$ by the [definition of smooth functions](../definitions/grh_smooth_u.md) on $`G`$. If $`\beta(y)\ne0`$, then $`\chi(yy^*)\ne0`$, so $`\|yy^*\|<2`$. The C*-identity $`\|yy^*\|=\|y\|^2`$ for the operator norm then gives $`\|y\|<\sqrt2`$. Thus the closed support of $`\beta`$ lies in $`B=\{y\in G:\|y\|\le\sqrt2\}`$. This set is closed and bounded in $`G`$, hence compact by Step 1. So $`\beta\in C^\infty_c(G)`$.

**Step 3 (the subspace $`W`$).** Let $`\alpha\in C^\infty_c(G)`$ and $`g\in G`$. The function $`y\mapsto\alpha(y^{-1})\psi(gy)`$ is continuous, because $`\psi`$ is the restriction of the smooth $`P`$. Its support lies in the image of the compact closed support of $`\alpha`$ under inversion, which is compact. By Step 1 it is integrable. Linearity of the integral therefore makes $`S`$ a complex-linear map from $`C^\infty_c(G)`$ to functions on $`G`$. Put

```math
W=\{f\in C^\infty(G,\mathbb C):\ f=S(\alpha)\text{ for some }\alpha\in C^\infty_c(G)\}.
```

Since $`S`$ is linear and $`C^\infty_c(G)`$ is a complex subspace, $`W`$ is a complex linear subspace of $`C^\infty(G,\mathbb C)`$.

$`W`$ is stable under every $`dR(E_{ab})`$. Let $`f\in W`$ with $`f=S(\alpha)`$, and put $`\alpha'=dR(E_{ab})\alpha`$. Then $`\alpha'\in C^\infty(G,\mathbb C)`$, because $`dR`$ acts on $`C^\infty(G,\mathbb C)`$. If $`g`$ lies outside the closed support of $`\alpha`$, then $`\alpha`$ vanishes on a neighbourhood of $`g`$. For every $`Y`$ in the Lie algebra of $`G`$, the function $`t\mapsto\alpha(g\exp(tY))`$ then vanishes near $`t=0`$, so $`(dR(Y)\alpha)(g)=0`$, and by complex linearity $`\alpha'(g)=0`$. Hence $`\alpha'`$ vanishes on the open complement of the closed support of $`\alpha`$. Its closed support is therefore contained in that compact set, so $`\alpha'\in C^\infty_c(G)`$. Apply [the smear of a right derivative](grh_right_deriv_smear.md) with $`E=\mathbb C`$, the continuous function $`F=\psi`$, the bump $`\alpha`$, the function $`f`$ and $`X=E_{ab}`$. It gives $`S(\alpha')=dR(E_{ab})f`$. Since $`dR(E_{ab})f\in C^\infty(G,\mathbb C)`$, we get $`dR(E_{ab})f\in W`$.

**Step 4 ($`S(\beta)=c\,\psi`$).** Put $`w(y)=\beta(y^{-1})`$. This function is continuous with compact support (the inverse image of the support of $`\beta`$), so it is $`\mu`$-integrable by Step 1.

We check the $`K`$-hypothesis of the translation identity. Let $`g\in G`$ and $`k\in K`$. Since $`k`$ is a square matrix with $`k^*k=I`$, also $`kk^*=I`$. Now $`(k^{-1}g)^{-1}=g^{-1}k`$ and

```math
(g^{-1}k)(g^{-1}k)^*=g^{-1}kk^*(g^{-1})^*=g^{-1}(g^{-1})^*,
```

so $`w(k^{-1}g)=\chi\bigl(g^{-1}(g^{-1})^*\bigr)^2\,\psi(g^{-1}k\,I)`$. The weight $`\Lambda`$ is $`K`$-dominant for the order $`-l`$ by $`K`$-dominance [of the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type, since $`l`$ has gap $`h`$. Apply the [lowest](grh_integral_conj_weight_minors_mul_ds_coeff.md) $`K`$-type projection of the coefficient with gap $`h`$, left argument $`g^{-1}`$, right argument $`I`$ and $`\nu=\Lambda`$ (the matching case). We also need the value at the identity.

*Claim 2.* $`\psi(I)=1`$, for $`\psi`$ the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) on matrices.

*Proof of Claim 2.* The block-diagonal part $`a`$ of $`I`$ is $`I`$: its diagonal entries are those of $`I`$, since $`\varepsilon_i=\varepsilon_i`$, and its off-diagonal entries are $`0`$ either way. Hence $`a^{-1}I=I`$, and by definition

```math
\psi(I)=\frac{1}{c_\Lambda}\int_K\frac{m_\Lambda(Ik)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*Ik)}\,dk .
```

For $`k\in K`$ we have $`k^*Ik=k^*k=I`$. For every integer weight $`w`$, each factor in the finite product defining $`m_w(I)`$ is a principal minor of $`I`$, which equals $`1`$, divided by $`\det I=1`$ or by $`1`$. So every factor equals $`1`$ and $`m_w(I)=1`$. Hence the integrand equals $`m_\Lambda(k)\overline{m_\Lambda(k)}=|m_\Lambda(k)|^2`$, viewed as a complex number. The Bochner integral commutes with the inclusion $`\mathbb R\subseteq\mathbb C`$: it is a continuous real-linear map, and a real function is integrable exactly when its complex image is. So the integral equals $`\int_K|m_\Lambda(k)|^2\,dk=c_\Lambda`$. By [strict positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm, applied to the weight $`\Lambda`$, $`c_\Lambda>0`$. Therefore $`\psi(I)=c_\Lambda/c_\Lambda=1`$. This proves Claim 2.

Together with $`\psi(I)=1`$ (Claim 2), the projection lemma gives

```math
\int_K\overline{m_\Lambda(k)}\,\psi(g^{-1}kI)\,dk=c_\Lambda\,\psi(g^{-1})\,\psi(I)=c_\Lambda\,\psi(g^{-1}).
```

Multiplying by the constant $`\chi(g^{-1}(g^{-1})^*)^2`$, which passes through the Bochner integral unconditionally, we obtain

```math
\int_K\overline{m_\Lambda(k)}\,w(k^{-1}g)\,dk=c_\Lambda\,\chi\bigl(g^{-1}(g^{-1})^*\bigr)^2\psi(g^{-1})=c_\Lambda\,w(g)
```

for every $`g\in G`$.

The hypotheses on $`l`$ are exactly those of the [translation identity](grh_integral_mul_ds_coeff_translate.md) under lowest-$`K`$-type convolution. Apply it to $`w`$ with $`x=g`$ and $`a=I`$, and set

```math
c=\int_G w(y)\,\psi(y)\,d\mu(y)\in\mathbb C.
```

For every $`g\in G`$ this gives

```math
S(\beta)(g)=\int_G w(y)\,\psi(gyI)\,d\mu(y)=\psi(g)\int_G w(y)\,\psi(yI)\,d\mu(y)=c\,\psi(g).
```

**Step 5 ($`c\neq0`$).** By [inversion conjugates the coefficient](grh_ds_coeff_inv.md) (gap $`h`$), $`\psi(y^{-1})=\overline{\psi(y)}`$ for $`y\in G`$. Hence

```math
w(y)\psi(y)=\chi\bigl(y^{-1}(y^{-1})^*\bigr)^2\,\overline{\psi(y)}\,\psi(y)=\varphi(y),\qquad \varphi(y)=\chi\bigl(y^{-1}(y^{-1})^*\bigr)^2|\psi(y)|^2\ge0 .
```

The function $`\varphi`$ is real, continuous and compactly supported, hence integrable, and $`c=\int_G\varphi\,d\mu`$ as a real number. At $`y=I`$ we have $`II^*=I`$ and $`\|I\|\le1`$, so $`\chi(I)=1`$, and $`\psi(I)=1`$ by Claim 2; thus $`\varphi(I)=1`$. By continuity there is an open neighbourhood $`V`$ of $`I`$ in $`G`$, which we may take inside the relatively compact set $`\{\|y-I\|<1\}`$, with $`\varphi>\tfrac12`$ on $`V`$. By Step 1, $`0<\mu(V)<\infty`$. Since $`\varphi\ge0`$, we get $`c\ge\tfrac12\mu(V)>0`$. In particular $`c\ne0`$.

**Step 6 (conclusion).** By Steps 2, 4 and 5, $`c^{-1}\beta\in C^\infty_c(G)`$ and $`S(c^{-1}\beta)=c^{-1}S(\beta)=\psi`$. Since $`\psi\in C^\infty(G,\mathbb C)`$, it follows that $`\psi\in W`$. By Step 3, $`W`$ is a complex linear subspace of $`C^\infty(G,\mathbb C)`$ that contains $`\psi`$ and is stable under $`dR(E_{ab})`$ for all $`a,b\in n`$. Hence $`W`$ is one of the subspaces in the intersection that defines $`D_\lambda=\mathcal U(\mathfrak g)\psi_\lambda`$, and so $`D_\lambda\subseteq W`$. Thus every $`f\in D_\lambda`$ equals $`S(\beta)`$ for some $`\beta\in C^\infty_c(G)`$. $`\square`$

## Formalization

```lean
/-- For n ≥ 1 and l = 2λ of gap 500n³ + A, every element of D_λ = U(𝔤)ψ_λ has the form g ↦ ∫
β(y⁻¹) ψ_λ(gy) dy for some smooth compactly supported function β on U(diag ε). -/
lemma exists_smear_dsCoeffSmooth_eq (f : l.DsModule) : ∃ β, (smear l.dsCoeffSmooth.1) β = f := by
```
