---
type: lemma
title: "Siegel's formula for representing one number by a sum of norms"
status: draft
source:
  kind: note
depends_on: [lib_siegel_weil_unitary_convergent, lib_fourier_inversion_l1, grh_abs_discr_eq_discr_sq, lib_adele_fundamental_domain_volume, lib_adele_ring_self_dual, lib_finite_adele_character_annihilator_inverse_different, lib_module_local_field, lib_adeles_base_change_galois_invariants, lib_finite_class_number_definite_groups]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_class_sum, grh_std_space_2, grh_volud4, grh_stably_unram, lib_self_dual_haar_measure_adeles, lib_standard_additive_character_adeles, lib_unitary_group_hermitian_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "classSum_norm_eq"
  module: "Lib.SiegelWeil.OneVector.OneVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/OneVector/OneVector.lean"
  lines: "41-161"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) $`(\Phi_v)_v`$, $`v`$ running over the infinite places of $`E`$, carrying a [Weil datum](../definitions/grh_weil_data.md), and let $`\kappa`$ be a finite index set with $`k=|\kappa|\ge 3`$. Write $`\mathbb A_{E,f}`$ for the finite adeles, $`\widehat{\mathcal O}_E`$ for the integral finite adeles, $`D_E`$ for the discriminant, and $`\psi_f`$ for the standard additive character of $`\mathbb A_{E,f}`$, $`\psi_f(x)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}a)`$ for any $`a\in E`$ with $`x-a\in\widehat{\mathcal O}_E`$. Equip $`\mathbb A_{E,f}`$ with the Haar measure giving $`\widehat{\mathcal O}_E`$ the [volume](../definitions/grh_volud4.md) $`2^{r_2}/\sqrt{|D_E|}`$, and $`\mathbb A_{E,f}^\kappa`$ with the product measure. Let $`\mathbb A^+=\{z\in\mathbb A_{E,f}:\bar z=z\}`$ carry the Haar measure for which the subgroup $`\{z\in\mathbb A^+:\psi_f(zx)=1\text{ for all }x\in\widehat{\mathcal O}_E\}`$ has measure $`1`$.

Let $`G_f=\{g\in\mathrm{GL}_\kappa(\mathbb A_{E,f}):g^{\mathrm H}g=1\}`$, let $`\Gamma\le G_f`$ be the image of the unitary group $`\{\gamma\in\mathrm{GL}_\kappa(E):\gamma^{\mathrm H}\gamma=1\}`$ of the [standard definite space](../definitions/grh_std_space_2.md), and let $`K\le G_f`$ be a level: an open subgroup contained in $`G_f\cap\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$. Let $`\Phi_0\colon\mathbb A_{E,f}^\kappa\to[0,\infty)`$ be locally constant with compact support and $`\Phi_0(kx)=\Phi_0(x)`$ for all $`k\in K`$ and $`x`$. Let $`\alpha\in E`$ with $`\bar\alpha=\alpha`$ and $`\mathrm{Re}\Phi_v(\alpha)>0`$ for every infinite place $`v`$. Put, for $`z\in\mathbb A^+`$, $`h\in G_f`$ and $`x\in E^\kappa`$,

```math
F(z)=\int_{\mathbb A_{E,f}^\kappa}\psi_f\bigl(\tfrac12 z\,(x^{\mathrm H}x-\alpha)\bigr)\,\Phi_0(x)\,dx,\qquad
\sigma_h(x)=\begin{cases}\Phi_0(h^{-1}x)&\text{if }x^{\mathrm H}x=\alpha,\\0&\text{otherwise.}\end{cases}
```

Then for every $`h\in G_f`$ the family $`(\sigma_h(x))_{x\in E^\kappa}`$ is summable, and, with $`\Sigma_{\Gamma\backslash G_f/K}`$ the [class sum](../definitions/grh_class_sum.md),

```math
\Sigma_{\Gamma\backslash G_f/K}\Bigl(h\mapsto\sum_{x\in E^\kappa}\sigma_h(x)\Bigr)
=\Sigma_{\Gamma\backslash G_f/K}(1)\,|D_E|^{1/4}\prod_v\frac{\pi^k}{(k-1)!}\bigl(\mathrm{Re}\Phi_v(\alpha)\bigr)^{k-1}\int_{\mathbb A^+}F(z)\,dz
```

in $`\mathbb C`$, where the last integral is the Bochner integral (zero when $`F`$ is not integrable).

## Proof

Write $`k=|\kappa|\ge3`$. The proof applies the Siegel–Weil formula to a Gaussian at the infinite places times $`\Phi_0`$, then compares the $`\alpha`$-th Fourier coefficients of both sides in the unipotent variable.

**Step 0 (conventions).** Let $`F=E^+`$ be the maximal real subfield of $`E`$, and write $`a\mapsto\bar a`$ for complex conjugation on $`E`$ and for its extensions to $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$. Since $`E`$ is CM, $`\Phi_v(\bar a)=\overline{\Phi_v(a)}`$ for every infinite place $`v`$ of $`E`$ and every $`a\in E`$. The infinite places $`v`$ of $`E`$ correspond bijectively to the real places of $`F`$, and all are complex; let $`n`$ be their number, so $`n=r_2(E)=[F:\mathbb Q]`$. Since $`\bar\alpha=\alpha`$ we have $`\alpha\in F`$, and $`\alpha_v:=\Phi_v(\alpha)=\mathrm{Re}\Phi_v(\alpha)>0`$. In particular $`\alpha\ne0`$.

(0a) *Adeles of $`F`$.* By [the result on adeles of an extension and Galois invariants](../library/cassels_global_fields/assets/lib_adeles_base_change_galois_invariants.md), applied to $`E/F`$ with group $`\{1,c\}`$, the fixed ring of conjugation in $`\mathbb A_E`$ is $`\mathbb A_F`$, as topological rings. Conjugation preserves the decomposition $`\mathbb A_E=E_\infty\times\mathbb A_{E,f}`$, as does the embedding $`\mathbb A_F=F_\infty\times\mathbb A_{F,f}\subset\mathbb A_E`$, so $`\mathbb A^+=\{z\in\mathbb A_{E,f}:\bar z=z\}=\mathbb A_{F,f}`$. Put $`\mathrm{tr}(x)=x+\bar x`$. It maps $`\mathbb A_E`$ to $`\mathbb A_F`$ and $`\mathbb A_{E,f}`$ to $`\mathbb A_{F,f}`$, extends $`\mathrm{tr}_{E/F}`$, and maps $`\widehat{\mathcal O}_E`$ into $`\widehat{\mathcal O}_F`$: conjugation permutes the primes of $`E`$ and maps $`\mathcal O_{E,w}`$ onto $`\mathcal O_{E,\bar w}`$, so it preserves $`\widehat{\mathcal O}_E`$, and an element of $`\widehat{\mathcal O}_E`$ fixed by conjugation lies in $`\widehat{\mathcal O}_E\cap\mathbb A_{F,f}=\widehat{\mathcal O}_F`$.

(0b) *Characters.* Let $`\psi_E,\psi_F`$ be the [standard additive characters](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) of $`\mathbb A_E,\mathbb A_F`$, with finite parts $`\psi_{E,f}=\psi_f`$ (the character of the statement) and $`\psi_{F,f}`$. Then $`\psi_E=\psi_F\circ\mathrm{tr}`$. Indeed, write $`x\in\mathbb A_{E,f}`$ as $`x=a+u`$ with $`a\in E`$ and $`u\in\widehat{\mathcal O}_E`$. Then $`\mathrm{tr}x=\mathrm{tr}a+\mathrm{tr}u`$ with $`\mathrm{tr}a\in F`$ and $`\mathrm{tr}u\in\widehat{\mathcal O}_F`$, so $`\psi_{F,f}(\mathrm{tr}x)=\exp(2\pi i\mathrm{Tr}_{F/\mathbb Q}\mathrm{tr}_{E/F}a)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}a)=\psi_{E,f}(x)`$. At an infinite place, with $`E_v=\mathbb C`$ and $`F_v=\mathbb R`$, we have $`\psi_{E,v}(x)=\exp(-2\pi i(x+\bar x))=\psi_{F,v}(x+\bar x)`$. Consequently $`\psi_E(\bar x)=\psi_E(x)`$. Moreover, for $`z,u\in\mathbb A_{F,f}`$ we get $`\psi_f(\tfrac12zu)=\psi_{F,f}(\mathrm{tr}(\tfrac12zu))=\psi_{F,f}(zu)`$. Hence, writing $`x^{\mathrm H}x=\sum_i\bar x_ix_i\in\mathbb A_{F,f}`$ for $`x\in\mathbb A_{E,f}^\kappa`$,

```math
F_\alpha(z)=\int_{\mathbb A_{E,f}^\kappa}\psi_{F,f}\bigl(z(x^{\mathrm H}x-\alpha)\bigr)\,\Phi_0(x)\,d\nu(x)\qquad(z\in\mathbb A_{F,f}),
```

where $`F_\alpha`$ denotes the function $`F`$ of the statement, and $`\nu=\nu_1^{\otimes\kappa}`$ is the measure of the statement, with $`\nu_1(\widehat{\mathcal O}_E)=2^{n}/\sqrt{|D_E|}`$.

(0c) *Measures.* Let $`\mu_E,\mu_F`$ be the [self-dual Haar measures](../library/tate_fourier_analysis/definitions/lib_self_dual_haar_measure_adeles.md) on $`\mathbb A_E,\mathbb A_F`$. They are products of $`2\,dx\,dy`$ at each infinite place of $`E`$ (resp. Lebesgue measure at each real place of $`F`$) and of finite parts $`\mu_{E,f},\mu_{F,f}`$ with $`\mu_{E,f}(\widehat{\mathcal O}_E)=|D_E|^{-1/2}`$ and $`\mu_{F,f}(\widehat{\mathcal O}_F)=|D_F|^{-1/2}`$. Since $`\nu_1`$ and $`\mu_{E,f}`$ are Haar measures on $`\mathbb A_{E,f}`$, comparing the volumes of $`\widehat{\mathcal O}_E`$ gives $`\nu_1=2^n\mu_{E,f}`$, so

```math
\nu=2^{nk}\,\mu_{E,f}^{\otimes\kappa}.
```

Let $`\lambda`$ denote the measure of the statement on $`\mathbb A^+=\mathbb A_{F,f}`$.

**Step 1 (finiteness and summability).** Fix $`h\in G_f`$. The support $`S`$ of $`\Phi_0`$ is compact, so $`hS`$ is compact. Since $`\mathbb A_{E,f}^\kappa`$ is the increasing union of the open subgroups $`(N!)^{-1}\widehat{\mathcal O}_E^\kappa`$, there is $`N\ge1`$ with $`hS\subseteq N^{-1}\widehat{\mathcal O}_E^\kappa`$. Let $`x\in E^\kappa`$ with $`x^{\mathrm H}x=\alpha`$ and $`\Phi_0(h^{-1}x)\ne0`$. Then $`x\in hS`$, so $`Nx_i\in E\cap\widehat{\mathcal O}_E=\mathcal O_E`$. Also, for every infinite place $`v`$,

```math
\sum_{i\in\kappa}|\Phi_v(x_i)|^2=\Phi_v\Bigl(\sum_i\bar x_ix_i\Bigr)=\alpha_v,
```

so $`|\Phi_v(Nx_i)|\le N\alpha_v^{1/2}`$. Every complex embedding of $`E`$ is $`\Phi_v`$ or $`\overline{\Phi_v}`$ for some $`v`$. So the $`Nx_i`$ are algebraic integers of degree at most $`[E:\mathbb Q]`$ whose conjugates are all bounded by a constant. Their characteristic polynomials over $`\mathbb Q`$ then have bounded integer coefficients, so there are finitely many such $`Nx_i`$. Hence the set $`\{x\in E^\kappa:\sigma_h(x)\ne0\}`$ is finite. Therefore $`(\sigma_h(x))_x`$ is summable, which is the first assertion, and $`\Theta(h):=\sum_x\sigma_h(x)\in[0,\infty)`$ is a finite sum.

**Step 2 (invariance of $`\Theta`$).** Let $`\Gamma_0=\{\gamma\in\mathrm{GL}_\kappa(E):\gamma^{\mathrm H}\gamma=1\}`$, whose image in $`G_f`$ is $`\Gamma`$. For $`\gamma\in\Gamma_0`$, the map $`x\mapsto\gamma x`$ is a bijection of $`E^\kappa`$ preserving $`x^{\mathrm H}x`$. So $`\Theta(\gamma h)=\sum_{x^{\mathrm H}x=\alpha}\Phi_0(h^{-1}\gamma^{-1}x)=\Theta(h)`$. For $`u\in K`$ we have $`u^{-1}\in K`$, so the hypothesis on $`\Phi_0`$ gives $`\Phi_0((hu)^{-1}x)=\Phi_0(u^{-1}h^{-1}x)=\Phi_0(h^{-1}x)`$, hence $`\Theta(hu)=\Theta(h)`$.

**Step 3 (class sums as integrals).** Let $`G=U(I_\kappa)`$ be the [unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of the standard form, an algebraic group over $`F`$. Then $`G(F)=\Gamma_0`$, $`G(\mathbb A_{F,f})=G_f`$, and $`G_\infty:=G(F\otimes\mathbb R)=\prod_vU(k)`$, which is compact. Also $`G(\mathbb A)=G_\infty\times G_f`$, and $`G(F)`$ embeds diagonally. It is discrete, because $`E`$ is discrete in $`\mathbb A_E`$ ([fundamental domain](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md)). The level $`K`$ is an open, hence closed, subgroup of the compact group $`G_f\cap\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$, so it is compact open. By [finite class numbers for definite groups](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md), $`\Gamma\backslash G_f/K`$ is finite and every $`\Gamma_g=\Gamma\cap gKg^{-1}`$ is finite. Let $`g_c`$ ($`c\in\Gamma\backslash G_f/K`$) be the representatives used in the [class sum](../definitions/grh_class_sum.md), so $`a_c=|\Gamma_{g_c}|\ge1`$.

By part 7 of [the Siegel–Weil theorem](../library/weil_formule_siegel/assets/lib_siegel_weil_unitary_convergent.md), $`G(\mathbb A)`$ is unimodular (this part concerns the group $`G`$ alone). Let $`dh=dh_\infty\,dh_f`$ be a Haar measure, and let $`d\dot h`$ be the quotient measure on $`[G]=G(F)\backslash G(\mathbb A)`$, characterized by $`\int_{G(\mathbb A)}u\,dh=\int_{[G]}\sum_{\gamma\in G(F)}u(\gamma h)\,d\dot h`$ for measurable $`u\ge0`$. It is a $`G(\mathbb A)`$-invariant Radon measure.

*Claim.* Let $`f\colon G_f\to\mathbb C`$ be left $`\Gamma`$-invariant and right $`K`$-invariant, and put $`\tilde f(h)=f(h_f)`$. Then

```math
\int_{[G]}\tilde f\,d\dot h=\mathrm{vol}(G_\infty)\mathrm{vol}(K)\,\Sigma_{\Gamma\backslash G_f/K}(f).
```

*Proof.* Put $`U_c=\{h\in G(\mathbb A):h_f\in\Gamma g_cK\}`$. These sets are open, left $`G(F)`$-invariant, and partition $`G(\mathbb A)`$, and $`U_c=G(F)(G_\infty\times g_cK)`$. Fix $`h\in U_c`$ and choose $`\gamma_0`$ with $`\gamma_0h\in G_\infty\times g_cK`$, say $`(\gamma_0h)_f=g_ck_0`$. Then $`\gamma h\in G_\infty\times g_cK`$ if and only if $`\gamma\gamma_0^{-1}g_ck_0\in g_cK`$, that is, $`\gamma\gamma_0^{-1}\in\Gamma_{g_c}`$. So exactly $`a_c`$ elements $`\gamma`$ qualify. Apply the defining identity to $`u=\tilde f\cdot\mathbf 1_{G_\infty\times g_cK}`$, which equals $`f(g_c)`$ on $`G_\infty\times g_cK`$. This gives $`\sum_\gamma u(\gamma h)=a_cf(g_c)\mathbf 1_{U_c}(h)`$, and so $`a_c\int_{[G]}f(g_c)\mathbf 1_{U_c}\,d\dot h=f(g_c)\mathrm{vol}(G_\infty)\mathrm{vol}(g_cK)`$. By left invariance $`\mathrm{vol}(g_cK)=\mathrm{vol}(K)`$. On $`U_c`$ we have $`\tilde f=f(g_c)`$. Summing over the finitely many $`c`$ gives the claim. $`\square`$

With $`f=1`$ we get $`\mathrm{vol}[G]=\mathrm{vol}(G_\infty)\mathrm{vol}(K)\,\Sigma(1)`$, which is finite and positive. By Step 2 the claim applies to $`f=\Theta`$, so

```math
\frac1{\mathrm{vol}[G]}\int_{[G]}\Theta(h_f)\,d\dot h=\frac{\Sigma_{\Gamma\backslash G_f/K}(\Theta)}{\Sigma_{\Gamma\backslash G_f/K}(1)}.\qquad\text{(3.1)}
```

**Step 4 (the theta function).** Let $`V=E^\kappa`$ with $`\langle x,y\rangle=x^{\mathrm H}y`$. It is anisotropic, since $`\Phi_v(x^{\mathrm H}x)=\sum_i|\Phi_v(x_i)|^2>0`$ for $`x\ne0`$, and $`\dim V=k\ge3`$. Its unitary group is the $`G`$ of Step 3, and $`V(\mathbb A)=\mathbb A_E^\kappa`$.

The Haar measure on $`V(\mathbb A)`$ that is self-dual for $`\psi_F(\mathrm{tr}\langle x,y\rangle)=\psi_E(\sum_i\bar x_iy_i)`$ (Step 0b) is $`\mu_E^{\otimes\kappa}`$. Indeed, conjugation is a topological automorphism of $`\mathbb A_E`$ of order $`2`$, so it multiplies $`\mu_E`$ by a constant whose square is $`1`$; thus it preserves $`\mu_E`$. For $`\mathcal F_cf(y)=\int f(x)\psi_E(\bar xy)\,d\mu_E(x)`$ we get $`\mathcal F_cf(\bar y)=\int f(x)\psi_E(\bar x\bar y)\,dx=\int f(x)\psi_E(xy)\,dx=\widehat f(y)`$, using $`\psi_E(\bar u)=\psi_E(u)`$. Hence $`\mathcal F_c\mathcal F_cf=\widehat{\widehat f}=f(-\,\cdot)`$, the last equality being the self-duality of $`\mu_E`$. The Fourier transform of a product function factors, so the product measure is self-dual for the product pairing.

Let $`\varphi_\infty(y)=\prod_v\exp(-2\pi\sum_i|y_{i,v}|^2)`$ on $`V_\infty=\prod_v\mathbb C^\kappa`$, and $`\varphi=\varphi_\infty\otimes\Phi_0\in\mathcal S(V(\mathbb A))`$; $`\Phi_0`$ is locally constant with compact support. Each $`h_\infty\in G_\infty`$ is unitary at every $`v`$, so $`\varphi_\infty(h_\infty^{-1}y)=\varphi_\infty(y)`$. By parts 1, 2 and 5 of the Siegel–Weil theorem, for $`z\in\mathbb A_F`$ and $`h=(h_\infty,h_f)\in G(\mathbb A)`$,

```math
\theta(n(z),h;\varphi)=\sum_{x\in E^\kappa}\psi_F(z\,x^{\mathrm H}x)\,\varphi_\infty(x)\,\Phi_0(h_f^{-1}x),
```

absolutely convergent. For $`x\in E^\kappa`$ with $`x^{\mathrm H}x=\alpha`$, Step 1 gives $`\varphi_\infty(x)=e^{-2\pi\sum_v\alpha_v}`$.

**Step 5 (the $`\alpha`$-th coefficient of theta).** Let $`D\subset\mathbb A_F`$ be the fundamental domain of [the fundamental domain result](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md): $`\mathbb A_F=\bigsqcup_{b\in F}(D+b)`$, $`\mu_F(D)=1`$, and $`\overline D`$ is compact. By translation invariance, (P1) $`\int_{\mathbb A_F}v\,d\mu_F=\int_D\sum_{b\in F}v(z+b)\,dz`$ for measurable $`v\ge0`$, and hence for integrable $`v`$.

(P2) Let $`u`$ be bounded, measurable and $`F`$-periodic, and let $`t\in\mathbb A_F`$. Apply (P1) to $`v(z)=u(z)\mathbf 1_D(z-t)`$; exactly one $`b\in F`$ has $`z+b-t\in D`$. This gives $`\int_Du(z+t)\,dz=\int_Du(z)\,dz`$.

(P3) For $`\beta\in F`$, $`\int_D\psi_F(\beta z)\,dz`$ equals $`1`$ if $`\beta=0`$ and $`0`$ otherwise. For $`\beta\ne0`$, the function $`u=\psi_F(\beta\,\cdot)`$ is $`F`$-periodic and nontrivial by [self-duality of the adele ring](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md), part 2. Choose $`t`$ with $`\psi_F(\beta t)\ne1`$; then (P2) gives $`I=\psi_F(\beta t)I`$ for the integral $`I`$, so $`I=0`$.

Fix $`h\in G(\mathbb A)`$. We have $`\sum_x\int_D|\psi_F(\cdot)\varphi_\infty(x)\Phi_0(h_f^{-1}x)|\,dz=\theta(1,h;\varphi)<\infty`$, so the sum and the integral may be interchanged. Since $`x^{\mathrm H}x-\alpha\in F`$, (P3) and Step 4 give

```math
\int_D\theta(n(z),h;\varphi)\,\psi_F(-\alpha z)\,dz=\sum_{x^{\mathrm H}x=\alpha}\varphi_\infty(x)\Phi_0(h_f^{-1}x)=e^{-2\pi\sum_v\alpha_v}\,\Theta(h_f).\qquad\text{(5.1)}
```

**Step 6 (integration over $`[G]`$).** By part 5 of the Siegel–Weil theorem, $`(z,h)\mapsto\theta(n(z),h;\varphi)`$ is continuous and left $`G(F)`$-invariant in $`h`$, so it is continuous on $`\mathbb A_F\times[G]`$. Its modulus is bounded by $`\theta(1,h;\varphi)`$, a continuous function on the compact space $`[G]`$, hence bounded. So Fubini applies on $`D\times[G]`$. Integrate (5.1) over $`[G]`$ and use (3.1). On the other side, apply the Siegel–Weil formula (part 7, with $`g=n(z)`$). This gives

```math
e^{-2\pi\sum_v\alpha_v}\,\frac{\Sigma(\Theta)}{\Sigma(1)}=\int_DE(n(z),\varphi)\,\psi_F(-\alpha z)\,dz.\qquad\text{(6.1)}
```

**Step 7 (the $`\alpha`$-th coefficient of the Eisenstein series).** *Bruhat decomposition:* $`G'(F)=P(F)\sqcup\bigsqcup_{b\in F}P(F)\,w\,n(b)`$. Let $`g=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in G'(F)`$. From $`g^*Jg=J`$ we get $`g^{-1}=J^{-1}g^*J`$, hence $`gJg^*=J`$, whose $`(2,2)`$ entry gives $`c\bar d=d\bar c`$. If $`c=0`$ then $`g\in P(F)`$. If $`c\ne0`$, then $`t=d/c=d\bar c/(c\bar c)\in F`$. Since $`(wn(t))^{-1}=\begin{pmatrix}-t&-1\\1&0\end{pmatrix}`$, the lower left entry of $`g(wn(t))^{-1}`$ is $`d-ct=0`$, so $`g\in P(F)wn(t)`$. Conversely, $`wn(s)w^{-1}=\begin{pmatrix}1&0\\-s&1\end{pmatrix}`$ lies in $`P`$ only for $`s=0`$, and $`wn(t)\notin P`$. So the cosets listed are distinct.

Write $`\Phi=\Phi_\varphi`$ and $`f(z)=\Phi(wn(z))`$. Since $`n(b)n(z)=n(b+z)`$, part 6 gives $`E(n(z),\varphi)=\Phi(n(z))+\sum_{b\in F}f(z+b)`$, and $`\Phi(n(z))=(\omega(n(z))\varphi)(0)=\varphi(0)`$ by part 2. By (P3) with $`\beta=\alpha\ne0`$, the constant term contributes nothing to (6.1). The sum $`\sum_\gamma|\Phi(\gamma n(z))|`$ converges uniformly on the compact set $`\{n(z):z\in\overline D\}`$ (part 6), and its terms are continuous (part 4). So $`\sum_b|f(z+b)|\le M`$ on $`\overline D`$, and (P1) gives $`\int_{\mathbb A_F}|f|\,d\mu_F\le M<\infty`$. Since $`\psi_F(\alpha b)=1`$ for $`b\in F`$, dominated convergence and (P1) give

```math
\int_DE(n(z),\varphi)\psi_F(-\alpha z)\,dz=\int_{\mathbb A_F}f(z)\,\psi_F(-\alpha z)\,d\mu_F(z),\qquad f\in L^1(\mathbb A_F).\qquad\text{(7.1)}
```

**Step 8 (factorization of $`f`$).** By parts 2 and 3 (applied to $`\omega(n(z))\varphi\in\mathcal S`$) and Step 4,

```math
f(z)=\int_{V(\mathbb A)}\psi_F(z\langle x,x\rangle)\,\varphi(x)\,d\mu_E^{\otimes\kappa}(x).
```

The integrand has modulus $`\varphi`$, which is integrable, and it factors over the infinite places and the finite part. So $`f(z)=\prod_vI_v(z_v)\cdot I_f(z_f)`$, where $`I_f(z_f)=\int\psi_{F,f}(z_fx^{\mathrm H}x)\Phi_0(x)\,d\mu_{E,f}^{\otimes\kappa}(x)`$ and

```math
I_v(t)=\prod_{i\in\kappa}\int_{\mathbb C}e^{-2\pi i t|w|^2}e^{-2\pi|w|^2}\,2\,dx\,dy=\Bigl(\frac{2\pi}{2\pi(1+it)}\Bigr)^k=(1+it)^{-k}.
```

Here we used $`\int_{\mathbb C}e^{-c|w|^2}dx\,dy=2\pi\int_0^\infty e^{-cr^2}r\,dr=\pi/c`$ for $`\mathrm{Re}c>0`$. By (0b) and (0c), $`\psi_{F,f}(-\alpha z_f)I_f(z_f)=2^{-nk}F_\alpha(z_f)`$. Since $`\psi_{F,v}(-\alpha_vt)=e^{2\pi i\alpha_vt}`$,

```math
f(z)\psi_F(-\alpha z)=\prod_v g_v(z_v)\cdot2^{-nk}F_\alpha(z_f),\qquad g_v(t)=(1+it)^{-k}e^{2\pi i\alpha_vt}.
```

$`F_\alpha`$ is continuous, by dominated convergence with the integrable majorant $`\Phi_0`$. We have $`|g_v(t)|=(1+t^2)^{-k/2}`$, so $`0<\|g_v\|_1<\infty`$. By Tonelli, $`\int|f|\,d\mu_F=2^{-nk}\prod_v\|g_v\|_1\int|F_\alpha|\,d\mu_{F,f}`$, so (7.1) shows that $`F_\alpha`$ is $`\mu_{F,f}`$-integrable. Fubini then gives

```math
\int_{\mathbb A_F}f(z)\psi_F(-\alpha z)\,d\mu_F=2^{-nk}\prod_v\int_{\mathbb R}g_v(t)\,dt\cdot\int_{\mathbb A_{F,f}}F_\alpha\,d\mu_{F,f}.\qquad\text{(8.1)}
```

**Step 9 (the archimedean integral).** For $`a>0`$ and $`k\ge2`$,

```math
\int_{\mathbb R}(1+it)^{-k}e^{2\pi iat}\,dt=\frac{(2\pi)^ka^{k-1}e^{-2\pi a}}{(k-1)!}.
```

Let $`u(s)=s^{k-1}e^{-s}/(k-1)!`$ for $`s>0`$ and $`u(s)=0`$ otherwise. It is integrable and, since $`k\ge2`$, continuous. Integrating by parts $`k-1`$ times reduces $`\int_0^\infty s^{k-1}e^{-cs}ds`$ to $`(k-1)!\int_0^\infty e^{-cs}ds`$, so $`\int_0^\infty s^{k-1}e^{-cs}ds=(k-1)!/c^k`$ for $`\mathrm{Re}c>0`$. Hence $`\widehat u(\xi)=(1+2\pi i\xi)^{-k}`$, which is integrable since $`k\ge2`$. By [Fourier inversion](../library/folland_real_analysis/assets/lib_fourier_inversion_l1.md) (the continuous representative is $`u`$ itself), $`u(a)=\int(1+2\pi i\xi)^{-k}e^{2\pi i\xi a}d\xi`$. Substituting $`\xi=t/2\pi`$ gives $`\int(1+it)^{-k}e^{iat}dt=2\pi a^{k-1}e^{-a}/(k-1)!`$, and replacing $`a`$ by $`2\pi a`$ gives the formula. With $`a=\alpha_v`$:

```math
\int_{\mathbb R}g_v=\frac{(2\pi)^k\alpha_v^{k-1}e^{-2\pi\alpha_v}}{(k-1)!}.
```

**Step 10 (the measure on $`\mathbb A^+`$).** Let $`C=\{z\in\mathbb A_{F,f}:\psi_f(zx)=1\ \forall x\in\widehat{\mathcal O}_E\}`$, so $`\lambda(C)=1`$. By (0b), $`\psi_f(zx)=\psi_{F,f}(z\mathrm{tr}x)`$. Moreover $`\mathrm{tr}\widehat{\mathcal O}_E=\widehat{\mathcal O}_F`$. The inclusion $`\subseteq`$ is (0a). For $`\supseteq`$, the [Weil datum](../definitions/grh_weil_data.md) gives $`j`$ with $`\bar j=-j`$ and $`\tau=(1-j^{-1})/2`$ integral, so $`\tau\in\mathcal O_E`$ and $`\mathrm{tr}\tau=\frac{1-j^{-1}}2+\frac{1+j^{-1}}2=1`$; then $`y=\mathrm{tr}(y\tau)`$ for $`y\in\widehat{\mathcal O}_F`$. Hence $`C=\{z:\psi_{F,f}(zy)=1\ \forall y\in\widehat{\mathcal O}_F\}=\prod_{\mathfrak p}\mathfrak D_{\mathfrak p}^{-1}`$ by [the annihilator result](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md). Write $`\mathfrak D_{\mathfrak p}=\varpi^{d}\mathcal O_{\mathfrak p}`$. By [the module on a local field](../library/weil_basic_number_theory/assets/lib_module_local_field.md), $`\mathrm{vol}(\varpi^{-d}\mathcal O_{\mathfrak p})=q^d\mathrm{vol}(\mathcal O_{\mathfrak p})=\mathfrak N(\mathfrak D_{\mathfrak p})^{1/2}`$. Since $`\prod_{\mathfrak p}\mathfrak N(\mathfrak D_{\mathfrak p})=|D_F|`$, we get $`\mu_{F,f}(C)=|D_F|^{1/2}`$, so $`\mu_{F,f}=|D_F|^{1/2}\lambda`$.

**Step 11 (assembly).** Combine (6.1), (7.1), (8.1), Step 9 and Step 10:

```math
e^{-2\pi\sum_v\alpha_v}\frac{\Sigma(\Theta)}{\Sigma(1)}=2^{-nk}\prod_v\frac{(2\pi)^k\alpha_v^{k-1}e^{-2\pi\alpha_v}}{(k-1)!}\cdot|D_F|^{1/2}\int_{\mathbb A^+}F_\alpha\,d\lambda.
```

Here $`(2\pi)^{nk}2^{-nk}=\pi^{nk}`$ and the exponentials cancel. Since $`E`$ carries a Weil datum, it contains a primitive $`5040`$th root of unity, so by [the discriminant lemma](grh_abs_discr_eq_discr_sq.md) $`|D_E|=D_F^2`$, i.e. $`|D_F|^{1/2}=|D_E|^{1/4}`$. Multiplying by $`\Sigma(1)`$, and recalling $`\alpha_v=\mathrm{Re}\Phi_v(\alpha)`$, $`\Theta(h)=\sum_x\sigma_h(x)`$ and that $`F_\alpha`$ is integrable (so the Bochner integral is the ordinary one), we obtain

```math
\Sigma_{\Gamma\backslash G_f/K}\Bigl(h\mapsto\sum_x\sigma_h(x)\Bigr)=\Sigma_{\Gamma\backslash G_f/K}(1)\,|D_E|^{1/4}\prod_v\frac{\pi^k}{(k-1)!}(\mathrm{Re}\Phi_v(\alpha))^{k-1}\int_{\mathbb A^+}F_\alpha(z)\,dz
```

in $`\mathbb C`$. Both class sums are of real-valued functions, and the cast to $`\mathbb C`$ commutes with the finite sum. $`\blacksquare`$

## Formalization

```lean
lemma classSum_norm_eq {E κ : Type} [Field E] [CMType E] [WeilData E] [Fintype κ]
  (hk : 3 ≤ card κ) (K : Subgroup (Gf E κ)) [ho : IsLevel K] (Φ₀ : LocallyConstant _ NNReal)
  (hi : ∀ k ∈ K, ∀ x, Φ₀ (↑k *ᵥ x) = Φ₀ x) (b : HasCompactSupport Φ₀) {α : E} (hα : star α = α)
  (hα' : ∀ v, 0 < (Φ v α).re) : let F (z : selfAdjoint _) := ∫ x,
    (ψf E ((2⁻¹ : E) * (z.1 * (star x ⬝ᵥ x - α))) : ℂ) ∂volume.withDensity (Φ₀ ·)
  let σ (h : Gf E κ) x := if star x ⬝ᵥ x = α then Φ₀ (h⁻¹.1.1 *ᵥ (x ·)) else 0
  (∀ h, Summable (σ h)) ∧ ((classSum stdRatPoints K fun h ↦ ↑(tsum (σ h)) : ℝ) : ℂ) =
  (classSum stdRatPoints K 1 * √√|NumberField.discr E| *
  ∏ v, π ^ card κ / (card κ - 1)! * (Φ v α).re ^ (card κ - 1) : ℝ) * ∫ z, F z
```
