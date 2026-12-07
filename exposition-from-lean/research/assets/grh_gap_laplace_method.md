---
type: lemma
title: "Laplace method for a two-factor discrete-series integral"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_near_one, grh_gap_ds_coeff_gaussian_shape, grh_norm_ds_coeff_le_one, grh_norm_ds_coeff_le_pow, grh_norm_ds_coeff_sq_mul_det_pow_le_one, grh_gap_norm_ds_coeff_sub_le, grh_ds_coeff_one, grh_ds_coeff_neg, grh_has_gap_neg, grh_lowest_k_type_neg, grh_gap_analytic_at_ds_coeff]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_is_steep, grh_sub_one_pair, grh_laplace_integrand, grh_ds_coeff, grh_lowest_k_type, grh_hc_param_has_gap, grh_gap_threshold, grh_incl_matrix, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTwoFactor.laplace_method"
  module: "New.DiscreteSeries.RestrictionLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/RestrictionLemma.lean"
  lines: "134-192"
---

## Statement

Let $`n,m,X`$ be finite index sets with $`n,m`$ nonempty, $`M,L,h\in\mathbb N`$, $`B,\beta\in\mathbb R`$, and let $`e\colon X\sqcup\{0,\ldots,M-1\}\simeq n`$ be a bijection. Let $`S`$ be a group equipped with a topology and its Borel $`\sigma`$-algebra, and assume that $`s\mapsto as`$ and $`s\mapsto sa`$ are measurable for every fixed $`a\in S`$. Let $`\nu`$ be a right-invariant measure on $`S`$ that is finite on compact sets. Let $`\varepsilon`$ and $`\eta`$ be signs on $`n`$ and $`m`$, let $`l`$ and $`k`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\eta`$, let $`\tau\colon X\to m`$ be an index map, $`\varphi\colon S\to\mathbb C`$, and let $`j=(j_1,j_2)\colon S\to U(J_\varepsilon)\times U(J_\eta)`$ be a group homomorphism into the indefinite unitary groups. Assume that $`(l,k,j,\tau,B,e,\varphi)`$ satisfies the two-factor hypotheses: $`l`$ is [steep](../definitions/grh_is_steep.md) for $`B`$ and $`e`$; $`\varphi`$ is additive, purely imaginary and equals the phase of $`(l,k)`$ at $`j(s)-1`$; $`\mathrm{tr}(j_1(s)-1)=\mathrm{tr}(j_2(s)-1)`$ for all $`s`$; $`\eta(\tau x)=1`$ and the lowest $`K`$-type $`\Lambda_k`$ of $`k`$ vanishes at $`\tau x`$ for all $`x\in X`$. Assume $`\Lambda_k(i)\ge0`$ for every $`i\in m`$. Assume also that $`\Lambda_k(i)\le3B`$ whenever some $`i'\in m`$ satisfies $`\eta(i')\ne\eta(i)`$. Finally, for every unitary $`X\times X`$ matrix $`u`$, assume there is an $`s\in S`$ such that

```math
j(s)-1=\bigl(P(u-I_X)P^*,\,Q(u-I_X)Q^*\bigr),
```

where $`P`$ and $`Q`$ are the [matrices associated with the index maps](../definitions/grh_incl_matrix.md) $`e\circ\iota_X`$ and $`\tau`$, respectively. Here $`\iota_X`$ includes $`X`$ into the first summand, so the columns of $`P`$ and $`Q`$ at $`x`$ are the standard basis vectors indexed by $`e(\iota_X(x))`$ and $`\tau(x)`$. Assume moreover:

1. $`l`$ and $`k`$ both have [large gap](../definitions/grh_has_large_gap.md) relative to $`h`$, and $`|l_a|\le L`$, $`|k_a|\le L`$ for all indices;
2. $`1\le B`$, $`10^{12}\le\beta`$, $`|n|+|m|+L\le\beta`$, and $`10^{30}\bigl((|n|+|m|)^2\log\beta\bigr)^3\le h`$;
3. $`j_1`$ is a proper map and $`j_2`$ is continuous;
4. for every $`s\in S`$ with $`\lVert j_1(s)-1\rVert\le1`$ one has $`\lVert j_2(s)\rVert\le\beta+1`$, with operator norms, where $`j(s)-1`$ is the [pair with the identity subtracted](../definitions/grh_sub_one_pair.md).

Then

```math
\nu\bigl(\{s\in S:\lVert j_1(s)-1\rVert\le1\}\bigr)\le\beta^{20(|n|+|m|)^2}\,\Bigl|\int_S\Theta_{j,\varphi}(s)\,d\nu(s)\Bigr|,
```

where $`\Theta_{j,\varphi}`$ is the [Laplace integrand](../definitions/grh_laplace_integrand.md) and the measure on the left is taken as a real number.

## Proof

**Step 0 (notation and standing facts).** Write $`\psi=\psi_{l/2}`$ and $`\psi'=\psi_{k/2}`$ for the [Flensted–Jensen coefficients](../definitions/grh_ds_coeff.md) of $`l`$ and $`k`$, $`\Lambda_l,\Lambda_k`$ for their [lowest](../definitions/grh_lowest_k_type.md) $`K`$-types, and $`(g_s,g'_s)=j(s)`$. By the definition of the [Laplace integrand](../definitions/grh_laplace_integrand.md), $`\Theta(s)=\Theta_{j,\varphi}(s)=\psi(g_s)\,\overline{\psi'(g'_s)}\,e^{-\varphi(s)}`$. Since $`\mathrm{Re}\varphi=0`$, $`|e^{-\varphi(s)}|=1`$ and $`|\Theta(s)|=|\psi(g_s)|\,|\psi'(g'_s)|`$. Unadorned norms of matrices are operator norms, $`\lVert\cdot\rVert_F`$ is the Frobenius norm, and for signs $`\sigma`$ and a matrix $`g`$, $`a_\sigma(g)`$ is the block-diagonal part (entries $`g_{ab}`$ with $`\sigma_a=\sigma_b`$ kept, the others set to $`0`$). Put

```math
N=(|n|+|m|)^2,\qquad T=N\log\beta,\qquad G(s)=\frac{2}{\lVert g_s\rVert}.
```

Since $`\beta\ge10^{12}>e`$ we have $`\log\beta\ge1`$ and $`\beta\ge16`$; as $`|n|,|m|\ge1`$, $`N\ge4`$ and $`T\ge N\ge4`$. From $`|n|+|m|+L\le\beta`$ we get $`|n|+L+1\le\beta`$ and $`|m|+L+1\le\beta`$. The hypothesis on $`h`$ reads $`h\ge10^{30}T^3`$; in particular $`h\ge10^{30}N^3\ge16N`$. By the definition of a [large gap](../definitions/grh_has_large_gap.md), $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`500|n|^3+h`$ (the [gap threshold](../definitions/grh_gap_threshold.md)) and $`k`$ has gap $`500|m|^3+h`$; by [negation preserves gaps](grh_has_gap_neg.md), $`-k`$ also has a large gap relative to $`h`$, and $`|(-k)_a|\le L`$. By [the coefficient](grh_ds_coeff_neg.md) of $`-k`$, $`\psi_{-k/2}(y)=\overline{\psi'(y)}`$ for $`y\in U(J_\eta)`$, and by [the lowest](grh_lowest_k_type_neg.md) $`K`$-type of $`-k`$, $`\Lambda_{-k}=-\Lambda_k`$.

*Continuity.* $`j_1`$ is proper, hence continuous, and $`j_2`$ is continuous by hypothesis. By [analyticity of the coefficient](grh_gap_analytic_at_ds_coeff.md), $`\psi`$ and $`\psi'`$ are complex analytic, hence continuous, on a neighbourhood of every point of $`U(J_\varepsilon)`$, resp. $`U(J_\eta)`$. The function $`\varphi(s)=\mathrm{ph}(j(s)-1)`$, with $`\mathrm{ph}(x_1,x_2)=\mathrm{tr}(\mathrm{diag}(\Lambda_l)x_1)-\mathrm{tr}(\mathrm{diag}(\Lambda_k)x_2)`$, is the composite of the continuous map $`s\mapsto j(s)-(I_n,I_m)`$ with the continuous linear functional $`\mathrm{ph}`$ on matrix pairs. So $`\Theta`$ is continuous, and so is $`G`$ (note $`\lVert g_s\rVert\ge1`$ for $`g_s\in U(J_\varepsilon)`$, since $`\lVert g_s\rVert\,\lVert g_s^{-1}\rVert\ge1`$ and $`g_s^{-1}=J_\varepsilon g_s^*J_\varepsilon`$ has the same norm). Continuous functions on $`S`$ are Borel measurable, hence $`\nu`$-a.e. strongly measurable as $`\mathbb C`$ is second countable.

*Finiteness of the left side.* Let $`E=\{s:\lVert g_s-1\rVert\le1\}`$. The set $`\{y\in U(J_\varepsilon):\lVert y-1\rVert\le1\}`$ is closed and bounded in the matrix space ($`U(J_\varepsilon)`$ is closed there), hence compact; $`E`$ is its preimage under the proper map $`j_1`$, so $`E`$ is compact and $`\nu(E)<\infty`$ because $`\nu`$ is finite on compact sets. Thus $`\nu_{\mathbb R}(E)`$ is the finite mass $`\nu(E)`$ viewed in $`\mathbb R`$, by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

**Claim 1 (pointwise decay).** For every $`c\in\mathbb N`$ with $`c\le16N`$ and every $`s`$, $`|\Theta(s)|\le G(s)^c`$.

*Proof.* By [the uniform bound](grh_norm_ds_coeff_le_one.md) applied to $`k`$ (which has a gap), $`|\psi'(g'_s)|\le1`$. Since $`c\le16N\le h\le500|n|^3+h`$, [the decay bound](grh_norm_ds_coeff_le_pow.md) for $`l`$ with gap $`500|n|^3+h`$ and $`n`$ nonempty gives $`|\psi(g_s)|\le(2/\lVert g_s\rVert)^c`$. Multiply, using $`|e^{-\varphi(s)}|=1`$. $`\square`$

**Claim 2 (lower bound at the identity).** If $`y\in U(J_\varepsilon)`$ satisfies $`\lVert y-1\rVert\le(200\beta^5)^{-1}`$, then $`|\psi(y)|\ge\tfrac12`$; likewise $`|\psi'(y')|\ge\tfrac12`$ for $`y'\in U(J_\eta)`$ with $`\lVert y'-1\rVert\le(200\beta^5)^{-1}`$.

*Proof.* By [the Lipschitz bound](grh_gap_norm_ds_coeff_sub_le.md) with $`x=1`$ ($`l`$ has a large gap relative to $`h\in\mathbb N`$, $`|l_a|\le L`$, $`n\ne\varnothing`$) and $`\psi(1)=1`$ ([value at the identity](grh_ds_coeff_one.md)),

```math
|\psi(y)-1|\le100(|n|+L+1)^5\lVert y-1\rVert\le\frac{100\beta^5}{200\beta^5}=\frac12,
```

so $`|\psi(y)|\ge1-\tfrac12`$. The same argument applies to $`k`$ on $`m`$, using $`|m|+L+1\le\beta`$. $`\square`$

**Claim 3 (phase of the logarithm).** For $`Y`$ with $`\lVert Y\rVert_F\le\frac12`$ put $`\log(1+Y)=\int_0^1(1+rY)^{-1}Y\,dr`$. If $`t\in S`$ satisfies $`\lVert g_t-1\rVert_F\le\frac12`$ and $`\lVert g'_t-1\rVert_F\le\frac12`$, then

```math
\mathrm{ph}\bigl(\log g_t,\ \log g'_t\bigr)=\varphi(t),\qquad \log g_t:=\log(1+(g_t-1)),\ \log g'_t:=\log(1+(g'_t-1)).
```

*Proof.* Products and powers of pairs are taken componentwise; $`\mathrm{ph}`$ is linear. Write $`Z_u=j(u)-1`$. We show by induction on $`i\ge0`$ that $`\mathrm{ph}(Z_t^{\,i}Z_t(1+Z_u))=0^i\varphi(t)`$ for every $`u\in S`$. For $`i=0`$: $`Z_t(1+Z_u)=j(t)j(u)-j(u)=Z_{tu}-Z_u`$, since $`j`$ is a homomorphism, so $`\mathrm{ph}=\varphi(tu)-\varphi(u)=\varphi(t)`$ by additivity of $`\varphi`$ and $`\mathrm{ph}(Z_v)=\varphi(v)`$. For $`i+1`$: $`Z_t^{\,i+1}Z_t(1+Z_u)=Z_t^{\,i}Z_t\bigl((1+Z_{tu})-(1+Z_u)\bigr)`$, so by the induction hypothesis at $`tu`$ and at $`u`$ the phase is $`0^i\varphi(t)-0^i\varphi(t)=0`$. Taking $`u=1`$ ($`Z_1=0`$): $`\mathrm{ph}(Z_t)=\varphi(t)`$ and $`\mathrm{ph}(Z_t^{\,p})=0`$ for $`p\ge2`$. For $`r\in[0,1]`$ each component of $`rZ_t`$ has Frobenius norm at most $`\frac12`$, so by submultiplicativity the Neumann series gives $`(1+rZ_t)^{-1}Z_t=\sum_{i\ge0}(-r)^iZ_t^{\,i+1}`$, convergent in each component; applying the continuous linear map $`\mathrm{ph}`$ termwise, $`\mathrm{ph}((1+rZ_t)^{-1}Z_t)=\mathrm{ph}(Z_t)=\varphi(t)`$. The integrand $`r\mapsto(1+rZ_t)^{-1}Z_t`$ is continuous on $`[0,1]`$, so $`\mathrm{ph}`$ commutes with the integral, and $`\mathrm{ph}(\log g_t,\log g'_t)=\int_0^1\varphi(t)\,dr=\varphi(t)`$. $`\square`$

**Claim 4 (fourth-power bound).** Let $`p`$ be a parameter for signs $`\sigma`$ on a finite set $`I`$ with a large gap relative to $`h`$. Then for $`y\in U(J_\sigma)`$, $`|\psi_{p/2}(y)|^4\le(1+\lVert y-a_\sigma(y)\rVert_F^2)^{-h}`$.

*Proof.* Write $`J=J_\sigma`$, $`a=a_\sigma(y)=\frac12(y+JyJ)`$, $`b=y-a=\frac12(y-JyJ)`$. Then $`Ja=aJ`$ and $`Jb=-bJ`$. In $`y^*Jy=J`$ the terms $`a^*Ja+b^*Jb`$ are block diagonal and $`a^*Jb+b^*Ja`$ is off-diagonal, so $`a^*Ja+b^*Jb=J`$, i.e. $`J(a^*a-b^*b)=J`$, whence $`a^*a=1+b^*b`$. The matrix $`b^*b`$ is positive semidefinite with eigenvalues $`\mu_i\ge0`$, so

```math
|\det a|^2=\det(1+b^*b)=\prod_i(1+\mu_i)\ge1+\sum_i\mu_i=1+\mathrm{tr}(b^*b)=1+\lVert b\rVert_F^2 .
```

By [the determinant decay estimate](grh_norm_ds_coeff_sq_mul_det_pow_le_one.md) with exponent $`c=h\le500|I|^3+h`$, $`|\psi_{p/2}(y)|^2|\det a|^h\le1`$. As $`|\det a|\ge1`$, $`|\psi_{p/2}(y)|^4\le(|\det a|^2)^{-h}\le(1+\lVert b\rVert_F^2)^{-h}`$. $`\square`$

**Claim 5 (key inequality).** For every $`s\in S`$,

```math
4|\Theta(s)|\le8\Bigl(\mathrm{Re}\Theta(s)+16\beta^{-50N}G(s)^{8N}\Bigr).\qquad\text{(A)}
```

*Proof.* Since $`\mathrm{Re}\Theta\ge-|\Theta|`$, (A) follows from $`12|\Theta(s)|\le128\beta^{-50N}G(s)^{8N}`$.

*Case 1: $`G(s)^{8N}\le\beta^{-50N}`$.* By Claim 1 with $`c=16N`$, $`|\Theta(s)|\le G(s)^{8N}G(s)^{8N}\le\beta^{-50N}G(s)^{8N}`$, and (A) follows.

*Case 2: $`\beta^{-50N}\le G(s)^{8N}`$.* Then $`128\beta^{-50N}G(s)^{8N}\ge128\beta^{-100N}=128e^{-100T}`$, so it suffices to prove

```math
4|\Theta(s)|\le8\mathrm{Re}\Theta(s)+128e^{-100T}.\qquad(A')
```

Put $`r_0=10^{-13}/T\in(0,1/100]`$ and $`x=\lVert g_s-a_\varepsilon(g_s)\rVert_F^2+\lVert g'_s-a_\eta(g'_s)\rVert_F^2`$.

*Case 2a (far): $`x\ge r_0^2`$.* By Claim 4 for $`l`$ and for $`k`$ (both with large gap relative to $`h`$),

```math
|\Theta(s)|^4\le\bigl((1+\lVert g_s-a_\varepsilon(g_s)\rVert_F^2)(1+\lVert g'_s-a_\eta(g'_s)\rVert_F^2)\bigr)^{-h}\le(1+x)^{-h}\le(1+r_0^2)^{-h}.
```

For $`y\ge0`$, $`\log(1+y)=\int_0^y\frac{du}{1+u}\ge\frac{y}{1+y}`$. With $`r_0^2=10^{-26}T^{-2}\le10^{-26}`$ and $`h\ge10^{30}T^3`$,

```math
h\log(1+r_0^2)\ge\frac{h\,r_0^2}{1+10^{-26}}\ge\frac{10^4T}{2}\ge400T,
```

so $`|\Theta(s)|^4\le e^{-400T}`$, $`|\Theta(s)|\le e^{-100T}`$, and $`12|\Theta(s)|\le128e^{-100T}`$, which gives (A$`'`$).

*Case 2b (near): $`x\le r_0^2`$.* By [the near-identity lemma](grh_gap_exists_near_one.md) (two-factor hypotheses, $`1\le B`$, $`0< r_0\le1/100`$) there is $`t\in S`$ with $`\Theta(s)=\Theta(t)`$, $`\lVert g_t-1\rVert_F\le10r_0`$ and $`\lVert g'_t-1\rVert_F\le10r_0`$. Put $`\delta=10r_0`$, so $`\delta T=10^{-12}`$ and $`\delta\le\frac12`$. We have $`T\ge1`$, $`T\ge N\ge|n|^2,|m|^2`$, and $`T\ge|n|^2\log(|n|+L+1)`$, $`T\ge|m|^2\log(|m|+L+1)`$ because $`|n|+L+1,|m|+L+1\le\beta`$. By [the Gaussian shape lemma](grh_gap_ds_coeff_gaussian_shape.md) for $`l`$ at $`g_t`$ and for $`-k`$ at $`g'_t`$ (with $`A=h`$ and the bound $`L`$), there are $`a,c\in[0,1]`$ such that, with

```math
E_1=\exp\mathrm{tr}\bigl(\mathrm{diag}(\Lambda_l)\log g_t\bigr),\qquad E_2=\exp\mathrm{tr}\bigl(\mathrm{diag}(-\Lambda_k)\log g'_t\bigr),
```

the numbers $`u=\psi(g_t)/E_1-a`$ and $`v=\overline{\psi'(g'_t)}/E_2-c`$ (using $`\psi_{-k/2}=\overline{\psi'}`$ and $`\Lambda_{-k}=-\Lambda_k`$) satisfy $`|u|\le a/10+e^{-100T}`$ and $`|v|\le c/10+e^{-100T}`$. Since $`E_1,E_2\ne0`$, $`\psi(g_t)=E_1(a+u)`$ and $`\overline{\psi'(g'_t)}=E_2(c+v)`$. By Claim 3 at $`t`$, $`E_1E_2e^{-\varphi(t)}=\exp\bigl(\mathrm{ph}(\log g_t,\log g'_t)-\varphi(t)\bigr)=1`$. Hence

```math
\Theta(s)=\Theta(t)=(a+u)(c+v)=ac+R_0,\qquad R_0=uc+av+uv .
```

Write $`\epsilon=e^{-100T}\le1`$ and $`R=|u|c+a|v|+|u||v|`$. Then $`|u|c\le ac/10+\epsilon`$, $`a|v|\le ac/10+\epsilon`$ and $`|u||v|\le ac/100+\epsilon(a+c)/10+\epsilon^2\le ac/100+2\epsilon`$, so $`R\le\frac{21}{100}ac+4\epsilon`$. Since $`ac\ge0`$, $`\mathrm{Re}\Theta(s)\ge ac-R`$ and $`|\Theta(s)|\le ac+R`$, so

```math
8\mathrm{Re}\Theta(s)+128\epsilon-4|\Theta(s)|\ge4ac-12R+128\epsilon\ge\Bigl(4-\frac{252}{100}\Bigr)ac+80\epsilon\ge0,
```

which is (A$`'`$). $`\square`$

**Claim 6 (packing covering bound).** Let $`q\colon S\to U(J)`$ be a continuous group homomorphism into the indefinite unitary group of a Hermitian involution $`J`$ of size $`d\ge1`$, and let $`D,R,K\ge1`$ satisfy $`3DR^2\le K`$. Then

```math
\nu\bigl(\{s\in S:\lVert q(s)\rVert\le R\}\bigr)\le K^{2d^2}\,\nu\bigl(\{s\in S:\lVert q(s)-I\rVert\le D^{-1}\}\bigr).
```

*Proof.* Set $`A=\{s\in S:\lVert q(s)\rVert\le R\}`$ and $`B=\{s\in S:\lVert q(s)-I\rVert\le D^{-1}\}`$; both are closed, hence Borel measurable by continuity of $`q`$. By Zorn's lemma, choose a maximal subset $`C\subseteq A`$ such that $`\lVert q(s)-q(t)\rVert\ge(DR)^{-1}`$ for all distinct $`s,t\in C`$. In the real normed vector space of $`d\times d`$ complex matrices (real dimension $`2d^2`$), the open operator-norm balls of radius $`\rho=(2DR)^{-1}`$ centered at the points $`q(s)`$ ($`s\in C`$) are pairwise disjoint and all lie inside the closed ball of radius $`R+\rho`$. Comparing Lebesgue volumes in $`\mathbb R^{2d^2}`$ (where every norm ball scales as the $`2d^2`$-th power of its radius) yields

```math
|C|\le\left(\frac{R+\rho}{\rho}\right)^{2d^2}=(1+2DR^2)^{2d^2}\le(3DR^2)^{2d^2}\le K^{2d^2},
```

so $`C`$ is finite with $`|C|\le K^{2d^2}`$. Given any $`s\in A`$, maximality of $`C`$ supplies $`t\in C`$ with $`\lVert q(s)-q(t)\rVert<(DR)^{-1}`$ (taking $`t=s`$ if $`s\in C`$). Because $`q(t)\in U(J)`$ satisfies $`q(t)^{-1}=Jq(t)^*J`$ and $`J`$ is a Hermitian involution (hence unitary in the Euclidean norm), $`\lVert q(t)^{-1}\rVert=\lVert q(t)\rVert\le R`$. Therefore

```math
\lVert q(st^{-1})-I\rVert=\lVert(q(s)-q(t))q(t)^{-1}\rVert\le\lVert q(s)-q(t)\rVert\,\lVert q(t)^{-1}\rVert\le(DR)^{-1}R=D^{-1},
```

so $`st^{-1}\in B`$, i.e., $`s\in Bt`$. Hence $`A\subseteq\bigcup_{t\in C}Bt`$. Each right translation $`s\mapsto st^{-1}`$ is measurable by hypothesis, and right invariance of $`\nu`$ gives $`\nu(Bt)=\nu(B)`$ for every $`t\in C`$. Subadditivity therefore gives $`\nu(A)\le|C|\,\nu(B)\le K^{2d^2}\nu(B)`$. $`\square`$

**Step 6 (integrability).** Apply Claim 6 to the continuous homomorphism $`j_1\colon S\to U(J_\varepsilon)`$ ($`d=|n|\ge1`$) with $`D=1`$, $`R\ge1`$, and $`K=3R^2`$: for every $`R\ge1`$,

```math
\nu\bigl(\{s\in S:\lVert g_s\rVert\le R\}\bigr)\le(3R^2)^{2d^2}\nu(E)=3^{2d^2}R^{4d^2}\nu(E).
```

Put $`c=8N`$. Since $`|m|\ge1`$, we have $`d=|n|<|n|+|m|`$, so $`4d^2<4N=c/2`$ and $`c-4d^2>c/2>0`$, whence $`c/(c-4d^2)<2`$. Since $`\lVert g_s\rVert\ge1`$ everywhere (Step 0), we have $`G(s)^c=2^c\lVert g_s\rVert^{-c}=2^c\int_1^\infty c R^{-c-1}\mathbf 1_{\{\lVert g_s\rVert\le R\}}\,dR`$. Because $`(s,R)\mapsto\mathbf 1_{\{\lVert g_s\rVert\le R\}}`$ is nonnegative and measurable (as $`s\mapsto\lVert g_s\rVert`$ is continuous) and $`\nu`$ is $`\sigma`$-finite on $`S`$ (the compact preimages $`\{\lVert g_s\rVert\le k\}`$ for $`k\in\mathbb N`$ cover $`S`$ by properness of $`j_1`$ and have finite $`\nu`$-measure), Tonelli's theorem gives

```math
\int_S G(s)^c\,d\nu(s)=2^c\int_1^\infty c R^{-c-1}\,\nu\bigl(\{s:\lVert g_s\rVert\le R\}\bigr)\,dR\le 2^c 3^{2d^2}\nu(E)\int_1^\infty c R^{4d^2-c-1}\,dR=2^c 3^{2d^2}\frac{c}{c-4d^2}\,\nu(E).
```

Here $`2d^2< c/4`$ and $`c=8N\ge32`$, so $`3^{2d^2}\cdot 2\le 3^{c/4}\cdot 2\le 2^{c/2}\cdot 2^{c/2}=2^c<8^c`$, giving $`2^c\cdot 3^{2d^2}\cdot\frac{c}{c-4d^2}\le 16^c`$. Since $`\nu(E)<\infty`$ (Step 0) and $`G^{8N}`$ is continuous (hence $`\nu`$-a.e. strongly measurable), $`G^{8N}`$ is $`\nu`$-integrable and

```math
\int_S G^{8N}\,d\nu\le16^{8N}\nu_{\mathbb R}(E)=16^{8N}\nu(E).
```

By Claim 1 with $`c=8N`$, $`|\Theta|\le G^{8N}`$; $`\Theta`$ is measurable (Step 0), hence integrable, and so are $`\mathrm{Re}\Theta`$ and $`F=8(\mathrm{Re}\Theta+16\beta^{-50N}G^{8N})`$, with $`\int\mathrm{Re}\Theta\,d\nu=\mathrm{Re}\int\Theta\,d\nu\le\bigl|\int\Theta\,d\nu\bigr|`$.

**Step 7 (Markov).** Let $`E_0=\{s:\lVert g_s-1\rVert\le(200\beta^5)^{-1}\text{ and }\lVert g'_s-1\rVert\le(200\beta^5)^{-1}\}`$, a closed, hence measurable, set. By (A), $`F\ge4|\Theta|\ge0`$ everywhere, and on $`E_0`$ Claim 2 gives $`|\Theta|=|\psi(g_s)||\psi'(g'_s)|\ge\frac14`$, so $`F\ge1`$ there. Hence $`\mathbf 1_{E_0}\le F`$ and

```math
\nu(E_0)\le\int_SF\,d\nu\le8\Bigl(\Bigl|\int_S\Theta\,d\nu\Bigr|+16^{8N+1}\beta^{-50N}\nu(E)\Bigr).
```

**Step 8 (covering).** Let $`J=\mathrm{diag}(J_\varepsilon,J_\eta)`$ on $`n\sqcup m`$, a Hermitian involution, and $`\hat\jmath(s)=\mathrm{diag}(g_s,g'_s)\in U(J)`$, a group homomorphism. Since $`\hat\jmath`$ is continuous (both $`j_1`$ and $`j_2`$ are continuous), Claim 6 applies to $`\hat\jmath`$ ($`d=|n|+|m|`$) with $`D=200\beta^5\ge1`$, $`R=\beta+1\ge1`$ and $`K=\beta^8`$; the condition $`3DR^2\le K`$ reads $`600\beta^5(\beta+1)^2\le\beta^8`$, true since $`(\beta+1)^2\le2\beta^2`$ and $`1200\le\beta`$. The operator norm of a block-diagonal matrix is the maximum of the norms of its blocks, so $`\{\lVert\hat\jmath(s)-1\rVert\le D^{-1}\}=E_0`$ and $`\{\lVert\hat\jmath(s)\rVert\le R\}=\{\lVert g_s\rVert\le\beta+1,\ \lVert g'_s\rVert\le\beta+1\}`$. With the index set of size $`|n|+|m|`$, $`K^{2(|n|+|m|)^2}=\beta^{16N}`$. For $`s\in E`$, $`\lVert g_s\rVert\le1+\lVert g_s-1\rVert\le2\le\beta+1`$, and $`\lVert g'_s\rVert\le\beta+1`$ by hypothesis 4. Therefore

```math
\nu(E)\le\nu\{\lVert\hat\jmath(s)\rVert\le\beta+1\}\le\beta^{16N}\nu(E_0).
```

**Step 9 (conclusion).** Since $`16\le\beta\le\beta^{4N}`$, $`\beta^{16N}\le\beta^{20N}/16`$; since $`16^{8N+1}\le\beta^{8N+1}\le\beta^{30N}`$, $`16^{8N+1}\beta^{-50N}\le\beta^{-20N}`$. Combining Steps 7 and 8,

```math
\nu(E)\le\frac{\beta^{20N}}{16}\cdot8\Bigl(\Bigl|\int_S\Theta\,d\nu\Bigr|+\beta^{-20N}\nu(E)\Bigr)=\frac{\beta^{20N}}2\Bigl|\int_S\Theta\,d\nu\Bigr|+\frac{\nu(E)}2 .
```

As $`\nu(E)<\infty`$ (Step 0), $`\nu_{\mathbb R}(E)=\nu(E)\le\beta^{20(|n|+|m|)^2}\bigl|\int_S\Theta_{j,\varphi}\,d\nu\bigr|`$. $`\blacksquare`$

## Formalization

```lean
lemma IsTwoFactor.laplace_method {n m X S} [Fintype n] [Fintype m] [Fintype X] [Group S]
  [TopologicalSpace S] [MeasurableSpace S] [MeasurableMul S] [BorelSpace S] (ν : Measure S)
  [ν.IsMulRightInvariant] [IsFiniteMeasureOnCompacts ν] {ε l η k τ} {B β : ℝ} {L M h : ℕ} [Nonempty
  n] [Nonempty m] {e : X ⊕ Fin M ≃ n} {j : S →* USign ε × _} {φ} (H : IsTwoFactor l k j τ B e φ)
  (hg : l.HasLargeGap h) (hg' : @HasLargeGap m _ η k h) (hB : 1 ≤ B) (hL : ∀ a, |l a| ≤ L) (hK :
  ∀ a, |k a| ≤ L) (hβ : 10 ^ 12 ≤ β) (hn : card n + card m + L ≤ β) (hh : 10 ^ 30 * ((card n + card
  m) ^ 2 * β.log) ^ 3 ≤ h) (hj : IsProperMap (j · |>.1)) (hj' : Continuous (j · |>.2)) (lip :
  ∀ s, ‖(subOnePair j s).1‖ ≤ 1 → ‖(j s).2.1.1‖ ≤ β + 1) : ν.real {s | ‖(subOnePair j s).1‖ ≤ 1} ≤
  β ^ (20 * (card n + card m) ^ 2) * ‖∫ s, l.laplaceIntegrand k j φ s ∂ν‖ :=
```
