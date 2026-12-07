---
type: lemma
title: "Schur bounds for a Bessel function reproduced by a discrete-series coefficient"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_haar_u, grh_integral_comp_frame_equiv, lib_haar_measure_uniqueness, grh_is_unimodular_haar_of_free_entries, grh_mem_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_injective_free_entries_bessel_u, grh_measure_preserving_free_entries_bessel_haar, grh_continuous_convolve, grh_is_idempotent_kernel_psi_in_frame, grh_norm_ds_coeff_le_one, grh_formal_degree_pos, grh_gap_to_l2_spec, grh_exists_smear_ds_coeff_smooth_eq, grh_gap_is_unitary_casimir_ge_ds_action, grh_is_k_highest_ds_generator, grh_self_mem_filtration, grh_norm_apply_le_of_mem_filtration, grh_right_deriv_smear, grh_has_deriv_at_smear, grh_lintegral_sq_convolve_convolve_le, grh_is_haar_measure_haar_u]
uses_definitions: [grh_frame_2, grh_hc_param_2, grh_has_large_gap, grh_is_bessel_function, grh_bessel_quot_measure, grh_formal_degree, grh_psi_in_frame, grh_has_schur_bound, grh_shape_r, grh_shape_n, grh_haar_u, grh_frame_equiv_2, grh_ds_coeff, grh_smooth_u, grh_ds_action, grh_ds_module, grh_ds_generator, grh_filtration, grh_shape_j1, grh_bessel_u, grh_fi_level, grh_is_free_entry, grh_bessel_haar, grh_orbit_measure, grh_is_unitary_casimir_ge, grh_lowest_k_type, grh_simple_root_sum, grh_wave, grh_embed_h, grh_schur_le]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsBesselFunction.hasSchurBound_of_convolve_eq"
  module: "New.RealPlace.BesselCut"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/BesselCut.lean"
  lines: "27-64"
---

## Statement

Let $`\mathfrak s`$ be a shape with rank $`r`$ ([rank](../definitions/grh_shape_r.md)) and $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)), let $`\varepsilon`$ be signs with a [unitary sign frame](../definitions/grh_frame_2.md) $`p`$, let $`I`$ be a finite index set and $`\pi\colon U(\kappa)\to U(I)`$ a monoid homomorphism. Let $`A,L\in\mathbb N`$ and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that has a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$ and satisfies $`|l_a|\le L`$ for every index $`a`$; write $`l=2\lambda`$. Let $`F\colon G_1\to\mathbb C^I`$ be a [Bessel function](../definitions/grh_is_bessel_function.md) for $`\pi`$ that is integrable for the [quotient measure](../definitions/grh_bessel_quot_measure.md) $`d\dot g_{\mathfrak s}`$, and let $`B\in\mathbb R`$. Put $`e(g)=\deg_\lambda\,\psi^p_l(g)`$, where $`\deg_\lambda`$ is the [formal degree](../definitions/grh_formal_degree.md) and $`\psi^p_l`$ the [discrete-series coefficient in the frame](../definitions/grh_psi_in_frame.md). If the convolution satisfies $`F*e=F`$ and

```math
(r+1)^4\bigl(L+r+1+2n^2\bigr)\le B,
```

then $`F`$ [has Schur bounds](../definitions/grh_has_schur_bound.md) for $`\pi`$ with constants $`B`$ and

```math
\deg_\lambda^{-1}\int\lVert F(y)\rVert^2\,d\dot g_{\mathfrak s}(y)\in[0,\infty].
```

## Proof

**Notation.** Keep $`I`$ for the coefficient space $`\mathbb C^I`$. Let $`J`$ be the Bessel basis index set, so the signs are $`(\varepsilon_a)_{a\in J}`$, $`|J|=r`$, and $`z\in J`$. Put $`G_1=U(J_1)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu`$, and $`G_\varepsilon=U(J_\varepsilon)`$, $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, with its Cayley-chart measure $`\mu_\varepsilon`$. Let $`\Phi\colon G_1\to G_\varepsilon`$, $`\Phi(g)=p^{-1}gp`$, be the [frame isomorphism](../definitions/grh_frame_equiv_2.md). Write $`\nu=d\dot g_{\mathfrak s}`$, $`\deg=\deg_\lambda`$, and $`\psi_\lambda`$ for the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) on $`G_\varepsilon`$, so $`e=\deg\cdot\psi_\lambda\circ\Phi`$. For $`H\colon G_1\to E`$ ($`E=\mathbb C`$ or $`\mathbb C^I`$) and $`x\colon G_1\to\mathbb C`$ the convolution is $`(H*x)(y)=\int x(a^{-1})H(ya)\,d\mu(a)`$ (Bochner, $`0`$ if the integrand is not integrable). Let $`C^\infty_c(G_\varepsilon)`$ be the compactly supported elements of the space of [smooth functions](../definitions/grh_smooth_u.md) $`C^\infty(G_\varepsilon,\mathbb C)`$; for continuous $`H\colon G_\varepsilon\to E`$ and $`\alpha\in C^\infty_c(G_\varepsilon)`$ put $`S_H(\alpha)(g)=\int\alpha(y^{-1})H(gy)\,d\mu_\varepsilon(y)`$. Let $`dR`$ be the complexified right-derivative action, as in the definition of the [action](../definitions/grh_ds_action.md). Let $`D_\lambda`$ be the [module generated](../definitions/grh_ds_module.md) by $`\psi_\lambda`$, with the inner product $`\langle y,z\rangle=\deg\int\overline{y}\,z\,d\mu_\varepsilon`$ of [unitarity of the coefficient module](grh_gap_is_unitary_casimir_ge_ds_action.md), and let $`(M_s)_s`$ be the [filtration](../definitions/grh_filtration.md) of $`(dR|_{D_\lambda},\varepsilon,\psi_\lambda)`$. Since $`l`$ has a large gap, $`\deg>0`$ by [positivity of the formal degree](grh_formal_degree_pos.md).

**Step 0: measure-theoretic facts.**

(a) *The groups $`G_1`$, $`G_\varepsilon`$.* $`J_1`$ is real symmetric with $`J_1^2=1`$ (block computation from the [Gram matrix](../definitions/grh_shape_j1.md)), and $`J_\varepsilon`$ is diagonal with entries $`\pm1`$, so both are Hermitian involutions. By [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md), applied to $`g\mapsto yg`$ and $`g\mapsto gy`$ (with $`b=1`$, resp. $`b=y`$, $`b^*J_1b=J_1`$), $`\mu`$ is left and right invariant, and likewise $`\mu_\varepsilon`$. Applied with $`a=p^{-1}`$, $`b=p`$ and scalar $`1`$, using $`p^*J_1p=J_\varepsilon`$ from the [frame](../definitions/grh_frame_2.md), it shows that $`\Phi`$ is measurable with $`\Phi_*\mu=\mu_\varepsilon`$; the inverse $`h\mapsto php^{-1}`$ is measurable by the same lemma. Hence for every $`f\colon G_\varepsilon\to E`$, $`f\circ\Phi`$ is $`\mu`$-integrable if and only if $`f`$ is $`\mu_\varepsilon`$-integrable, and $`\int f\circ\Phi\,d\mu=\int f\,d\mu_\varepsilon`$ ([change of variables under the frame isomorphism](grh_integral_comp_frame_equiv.md)). Since $`J_1`$ and $`J_\varepsilon`$ are Hermitian involutions, the [Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md) applies to both. In each chart, a sufficiently small open ball about zero has closure in the chart domain, where the density is continuous and positive. Its image is an identity neighbourhood of finite positive mass. Every compact set is covered by finitely many left translates of this neighbourhood, each of the same finite mass. On these locally compact second countable groups they are Radon. Since $`g^*J_1g=J_1`$ forces invertibility, $`G_1`$ is closed in the matrix space, hence a locally compact, second countable, Polish group; likewise $`G_\varepsilon`$.

(b) *Inversion.* Let $`\iota(g)=g^{-1}`$ on $`G_1`$. For a Borel set $`A`$ and $`y\in G_1`$, $`(\iota_*\mu)(yA)=\mu(A^{-1}y^{-1})=\mu(A^{-1})=(\iota_*\mu)(A)`$ by right invariance, and $`\iota_*\mu`$ is a nonzero Radon measure since $`\iota`$ is a homeomorphism. By [existence and uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), $`\iota_*\mu=c\mu`$ with $`c>0`$; applying $`\iota`$ again, $`\mu=c\,\iota_*\mu=c^2\mu`$, so $`c=1`$. Thus $`\mu`$ is inversion invariant: $`\int f(a^{-1})\,d\mu(a)=\int f\,d\mu`$, and $`\check x(a)=x(a^{-1})`$ is integrable with $`\lVert\check x\rVert_1=\lVert x\rVert_1`$ whenever $`x`$ is.

(c) *The Bessel unipotent group.* Apply [unimodular Haar measures from free entries](grh_is_unimodular_haar_of_free_entries.md) with $`S=\mathsf U`$ the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), $`P(i,j):\iff\mathrm{lev}(j)\le\mathrm{lev}(i)`$ for the [level](../definitions/grh_fi_level.md), $`P_{\mathrm{free}}`$ the [free positions](../definitions/grh_is_free_entry.md), and $`\nu_{\mathsf U}=du_{\mathfrak s}`$ the [measure](../definitions/grh_bessel_haar.md) on $`\mathsf U`$. The hypotheses hold. First, $`u\in\mathsf U`$ iff $`u_{ij}=\delta_{ij}`$ whenever $`P(i,j)`$, by [membership in the Bessel unipotent group](grh_mem_bessel_u.md) over $`\mathbb C`$ with middle block $`\mathrm{diag}(I_\kappa,-1)`$. Second, $`P_{\mathrm{free}}(a,i)\iff a<\mathrm{lev}(i)<2\varrho-a`$, case by case for $`0\le a<\varrho`$: for $`i=e_b`$, $`\mathrm{lev}(i)=b<\varrho<2\varrho-a`$, so the condition is $`a< b`$; for $`i=e_b^*`$, $`\mathrm{lev}(i)=2\varrho-b>\varrho>a`$, and $`2\varrho-b<2\varrho-a\iff a< b`$; for a middle index, $`\mathrm{lev}(i)=\varrho`$ and $`a<\varrho<2\varrho-a`$ always holds. These are exactly the free positions. Third, the Bessel subgroup lies in the normalizer of $`\mathsf U`$ by [the Bessel subgroup normalizes the unipotent group](grh_bessel_s_le_normalizer_bessel_u.md). Fourth, $`\mathsf U\le\mathsf U`$. Fifth, the free-entry map is injective on $`\mathsf U`$ by [injectivity of the free entries](grh_injective_free_entries_bessel_u.md). Sixth, it carries $`du_{\mathfrak s}`$ to Lebesgue measure by [the free entries carry](grh_measure_preserving_free_entries_bessel_haar.md) $`du_{\mathfrak s}`$ to Lebesgue measure. Hence $`du_{\mathfrak s}`$ is $`\sigma`$-finite (so s-finite) and inversion invariant, and the left multiplication action of $`\mathsf U`$ on $`G_1`$ admits a cutoff for $`du_{\mathfrak s}`$. By definition of the [quotient measure](../definitions/grh_bessel_quot_measure.md), $`\nu`$ is the [orbit measure](../definitions/grh_orbit_measure.md) $`\beta\,\mu`$; as a measure with a density with respect to the $`\sigma`$-finite measure $`\mu`$, it is s-finite.

(d) *Convolution facts.* Let $`H\colon G_1\to E`$ be boundedly strongly measurable with $`\lVert H\rVert\le C`$, and let $`x,z\in L^1(\mu)`$.
- (d1) For each $`y`$, $`a\mapsto x(a^{-1})H(ya)`$ is integrable, being bounded by $`C|\check x|`$, which is integrable by (b). So $`\lVert(H*x)(y)\rVert\le C\lVert x\rVert_1`$. For a continuous linear $`T\colon E\to E'`$, $`T((H*x)(y))=((T\circ H)*x)(y)`$, and $`(cH)*x=c\,(H*x)`$ for $`c\in\mathbb C`$.
- (d2) $`H*x`$ is continuous by [continuity of convolutions](grh_continuous_convolve.md), whose hypotheses hold by (a). Being continuous on a second countable metrizable space and bounded by (d1), it is boundedly strongly measurable.
- (d3) $`x*z`$ is integrable. The function $`(y,a)\mapsto z(a^{-1})x(ya)`$ is a.e. strongly measurable for $`\mu\otimes\mu`$, because $`(y,a)\mapsto(ya,a^{-1})`$ preserves $`\mu\otimes\mu`$ by right invariance and (b). Moreover by Tonelli, right invariance and (b), $`\iint|z(a^{-1})||x(ya)|\,dy\,da=\lVert z\rVert_1\lVert x\rVert_1<\infty`$. Fubini's theorem then shows that $`y\mapsto\int z(a^{-1})x(ya)\,da`$ is integrable.
- (d4) $`(H*x)*z=H*(x*z)`$. Fix $`y`$. The substitution $`a\mapsto b^{-1}a`$ (left invariance) gives $`((H*x)*z)(y)=\int z(b^{-1})\int x(a^{-1}b)H(ya)\,da\,db`$. The integrand $`(a,b)\mapsto z(b^{-1})x(a^{-1}b)H(ya)`$ is a.e. strongly measurable for $`\mu\otimes\mu`$ (the map $`(a,b)\mapsto(a^{-1}b,b^{-1})`$ preserves $`\mu\otimes\mu`$ by (b) and left invariance, and $`H`$ is strongly measurable), with norm at most $`C|z(b^{-1})||x(a^{-1}b)|`$. By Tonelli, (b) and left invariance, the latter has integral $`C\lVert z\rVert_1\lVert x\rVert_1`$. By Fubini the order may be exchanged, which gives $`\int\bigl(\int z(b^{-1})x(a^{-1}b)\,db\bigr)H(ya)\,da`$. The inner integral is $`(x*z)(a^{-1})`$ by definition, so this equals $`(H*(x*z))(y)`$.

**Step 1: the kernel $`e`$.** By [idempotence of the framed kernel](grh_is_idempotent_kernel_psi_in_frame.md) (for the Gram matrix $`J_1`$, with $`J\ne\varnothing`$ and $`l`$ with large gap), $`e`$ is continuous and integrable, and it satisfies $`e(g^{-1})=\overline{e(g)}`$, $`e(1)\ne0`$ and $`\int e(z)e((zx)^{-1}y)\,dz=e(x^{-1})e(y)/e(1)`$. By the [uniform bound](grh_norm_ds_coeff_le_one.md), $`|e|\le\deg`$; so $`e`$ is boundedly strongly measurable (it is continuous on a second countable space). Moreover $`e(1)=\deg`$: by [the embedding into the regular representation](grh_gap_to_l2_spec.md), part 2 with $`y=\psi_\lambda`$, $`g=1`$, we get $`\psi_\lambda(1)=\langle\iota\psi_\lambda,\iota\psi_\lambda\rangle=\deg\int|\psi_\lambda|^2\,d\mu_\varepsilon`$. This is $`1`$ by the definition of the [formal degree](../definitions/grh_formal_degree.md), because $`\deg>0`$ forces $`0<\int|\psi_\lambda|^2<\infty`$. Hence $`e(1)=\deg\,\psi_\lambda(\Phi(1))=\deg`$. Finally $`e*e=e`$: by (b),
```math
(e*e)(g)=\int e(a^{-1})e(ga)\,da=\int e(a)\,e\bigl((ag^{-1})^{-1}\cdot1\bigr)\,da=\frac{e(g)}{e(1)}\,e(1)=e(g).
```

**Step 2: continuity of $`F`$.** By conditions 1–2 of a [Bessel function](../definitions/grh_is_bessel_function.md), $`F`$ is boundedly strongly measurable. Since $`F=F*e`$ with $`e`$ integrable, $`F`$ is continuous by (d2). Hence $`\widetilde F=F\circ\Phi^{-1}\colon G_\varepsilon\to\mathbb C^I`$ is continuous.

**Step 3: the generator.** By [every vector](grh_exists_smear_ds_coeff_smooth_eq.md) of $`D_\lambda`$ is a smear, applied to $`f=\psi_\lambda`$ (the [generator](../definitions/grh_ds_generator.md)), there is $`\beta\in C^\infty_c(G_\varepsilon)`$ with $`S_{\psi_\lambda}(\beta)=\psi_\lambda`$. By [unitarity of the coefficient module](grh_gap_is_unitary_casimir_ge_ds_action.md), $`dR`$ on $`D_\lambda`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$, and $`\lVert\psi_\lambda\rVert=1`$.

**Step 4: the words.** For $`X\in M_J(\mathbb C)`$ write $`X'=p^{-1}Xp`$, and $`E'_{ab}=p^{-1}E_{ab}p`$. For $`\alpha\in C^\infty_c(G_\varepsilon)`$ and any $`X`$, $`dR(X)\alpha`$ is smooth and again compactly supported. Outside the closed support of $`\alpha`$, the function vanishes on a neighbourhood of each point, so $`dR(X)\alpha`$ vanishes there as well. Its closed support is therefore contained in the closed support of $`\alpha`$. Define $`\alpha_w\in C^\infty_c(G_\varepsilon)`$ for words $`w`$ in letters $`(a,b)\in J\times J`$ by $`\alpha_\varnothing=\beta`$ and $`\alpha_{(a,b)w}=dR(E'_{ab})\alpha_w`$. Since $`X\mapsto dR(X')`$ is complex linear and $`X'=\sum_{a,b}X_{ab}E'_{ab}`$,
```math
dR(X')\alpha_w=\sum_{a,b}X_{ab}\,\alpha_{(a,b)w}.
```
Put $`X_w(g)=\deg\cdot S_{\psi_\lambda}(\alpha_w)(\Phi(g))`$ and $`V_w=F*X_w`$.

**Step 5: properties of $`X_w`$ and $`V_w`$.** Let $`b_w=\alpha_w\circ\Phi`$. Since $`\alpha_w`$ is continuous with compact support and $`\mu_\varepsilon`$ is finite on compacts, $`\alpha_w`$ is $`\mu_\varepsilon`$-integrable, so $`b_w`$ is $`\mu`$-integrable by (a).
- (5a) $`e*b_w=X_w`$. Using $`\Phi(a^{-1})=\Phi(a)^{-1}`$, $`\Phi(ya)=\Phi(y)\Phi(a)`$ and (a),

  $`\displaystyle (e*b_w)(y)=\deg\int\alpha_w(\Phi(a)^{-1})\,\psi_\lambda(\Phi(y)\Phi(a))\,d\mu(a)=\deg\int\alpha_w(h^{-1})\,\psi_\lambda(\Phi(y)h)\,d\mu_\varepsilon(h)=X_w(y).`$

- (5b) $`X_w`$ is integrable, by (d3).
- (5c) $`e*X_w=X_w`$: by (5a), (d4) with $`H=e`$, and Step 1, $`e*X_w=e*(e*b_w)=(e*e)*b_w=e*b_w=X_w`$.
- (5d) $`V_w=S_{\widetilde F}(\alpha_w)\circ\Phi`$. By (d4) with $`H=F`$ and $`F*e=F`$, $`V_w=F*(e*b_w)=(F*e)*b_w=F*b_w`$. As in (5a), $`(F*b_w)(y)=\int\alpha_w(\Phi(a)^{-1})\widetilde F(\Phi(y)\Phi(a))\,d\mu(a)=S_{\widetilde F}(\alpha_w)(\Phi(y))`$.
- (5e) $`V_w`$ is continuous and boundedly strongly measurable, by (d2) and (5b).
- (5f) $`V_\varnothing=F`$: $`S_{\psi_\lambda}(\alpha_\varnothing)=\psi_\lambda`$ gives $`X_\varnothing=e`$, so $`V_\varnothing=F*e=F`$.

**Step 6: norm bound.** *Claim:* for every word $`w`$ there is $`x_w\in M_{|w|}`$ with $`S_{\psi_\lambda}(\alpha_w)=x_w`$ as functions on $`G_\varepsilon`$, and $`\lVert x_w\rVert\le K_w^{|w|}`$, where $`K_w=(r+1)^4(L+r+1+|w|)`$.

Preliminaries. (i) By [the generator](grh_is_k_highest_ds_generator.md) is $`K`$-highest (gap $`500r^3+A`$), $`\psi_\lambda\in D_\lambda`$ is $`K`$-highest of weight $`\Lambda`$, the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type: $`dR(E_{aa})\psi_\lambda=\Lambda_a\psi_\lambda`$, and $`dR(E_{ab})\psi_\lambda=0`$ when $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$.

(ii) $`|\Lambda_a|\le L+r`$ for every $`a`$. Let $`c^<,c^>`$ (resp. $`s^<,s^>`$) count the $`j`$ with $`\varepsilon_j=\varepsilon_a`$ (resp. $`\varepsilon_j\ne\varepsilon_a`$) and $`l_j< l_a`$, resp. $`l_j>l_a`$. Then $`2\rho_\top(a)=(c^<+s^<)-(c^>+s^>)`$ and $`2\rho_{r_\varepsilon}(a)=c^<-c^>`$. By injectivity of $`l`$, $`c^<+c^>+s^<+s^>=r-1`$, so $`2\rho_\top(a)\equiv r-1\pmod2`$. By the parity condition, $`l_a+2\rho_\top(a)`$ is even, so $`2(\lambda+\rho)_a=l_a+2\rho_\top(a)`$. Hence $`2\Lambda_a=l_a+(s^<-s^>)-(c^<-c^>)`$ and $`2|\Lambda_a|\le L+r-1`$.

(iii) $`\lVert E'_{ab}\rVert=1`$, because $`p`$ is unitary (frame), so conjugation by $`p`$ preserves the Euclidean operator norm, and $`E_{ab}`$ maps $`e_b\mapsto e_a`$ and kills the other basis vectors.

Induction on $`w`$. For $`w=\varnothing`$ take $`x_\varnothing=\psi_\lambda`$. It lies in $`M_0`$ by [the generator lies in every stage](grh_self_mem_filtration.md), $`S_{\psi_\lambda}(\beta)=\psi_\lambda`$, and $`\lVert\psi_\lambda\rVert=1=K_\varnothing^0`$. For $`w'=(a,b)w`$ with $`s=|w|`$, put $`x_{w'}=dR(E'_{ab})x_w\in D_\lambda`$. Apply [linear growth along the filtration](grh_norm_apply_le_of_mem_filtration.md) with $`H=D_\lambda`$, $`\rho=dR|_{D_\lambda}`$, $`|J|=r`$, $`x=\psi_\lambda`$, weight $`\nu=\Lambda`$ with bound $`L+r`$ (by (i)–(ii)), the Casimir bound of Step 3, $`y=x_w\in M_s`$ and $`X=E'_{ab}`$. It gives $`x_{w'}\in M_{s+1}`$ and, by (iii),
```math
\lVert x_{w'}\rVert\le(r+1)^4(L+r+1+s)\lVert x_w\rVert\le K_{w'}\,K_{w'}^{\,s}=K_{w'}^{\,s+1},
```
since $`0\le K_w\le K_{w'}`$. By [smears commute with right derivatives](grh_right_deriv_smear.md) (with $`F=\psi_\lambda`$, $`f=x_w`$), $`S_{\psi_\lambda}(\alpha_{w'})=S_{\psi_\lambda}(dR(E'_{ab})\alpha_w)=dR(E'_{ab})x_w=x_{w'}`$.

**Step 7: the Schur bounds.** We show that the family $`(V_w)`$ witnesses that $`F`$ [has Schur bounds](../definitions/grh_has_schur_bound.md) with constants $`B`$ and $`D=\max(\deg^{-1},0)\int^-\lVert F\rVert^2\,d\nu`$. Each $`V_w`$ is continuous by (5e), and $`V_\varnothing=F`$ by (5f). Fix a word $`w`$.

(7.1) *$`V_w`$ is a Bessel function.* It is boundedly strongly measurable by (5e). For $`u\in\mathsf U`$, Bessel condition 3 for $`F`$ and (d1) give
```math
V_w(uy)=\int X_w(a^{-1})\mathrm{wave}(\sigma(u))F(ya)\,da=\mathrm{wave}(\sigma(u))V_w(y),
```
with $`\sigma`$ the [simple root sum](../definitions/grh_simple_root_sum.md) and $`\mathrm{wave}`$ the [wave function](../definitions/grh_wave.md). For $`h\in U(\kappa)`$ and the [embedding](../definitions/grh_embed_h.md) $`\iota_{\mathfrak s,1}`$, condition 4 and (d1) with $`T=\pi(h)`$ give $`V_w(\iota_{\mathfrak s,1}(h)y)=\pi(h)V_w(y)`$.

(7.2) *Derivatives.* Let $`\gamma\colon\mathbb R\to G_1`$, $`X`$ and $`t`$ be such that the matrix curve $`\gamma`$ has derivative $`\gamma(t)X`$ at $`t`$. Then $`\delta=\Phi\circ\gamma`$ has matrix derivative $`p^{-1}\gamma(t)Xp=\delta(t)X'`$ at $`t`$. By [derivatives of a smear](grh_has_deriv_at_smear.md), applied to the continuous $`\widetilde F`$ of Step 2 and $`\alpha_w`$, the map $`s\mapsto S_{\widetilde F}(\alpha_w)(\delta(s))`$, which is $`V_w\circ\gamma`$ by (5d), has derivative $`S_{\widetilde F}(dR(X')\alpha_w)(\delta(t))`$ at $`t`$. The map $`\alpha\mapsto S_{\widetilde F}(\alpha)(g)`$ is linear on $`C^\infty_c(G_\varepsilon)`$, as the integrands are integrable (continuous with compact support). So by Step 4 and (5d) for the words $`(a,b)w`$, this derivative equals
```math
\sum_{a,b}X_{ab}\,S_{\widetilde F}(\alpha_{(a,b)w})(\Phi(\gamma(t)))=\sum_{a,b}X_{ab}\,V_{(a,b)w}(\gamma(t)).
```

(7.3) *Schur bound.* Assume $`|w|\le2n^2`$ and let $`\phi\in L^1(\mu)`$. With $`\check\phi(a)=\phi(a^{-1})`$, the integrands agree pointwise, so $`\int\phi(y)V_w(\gamma y)\,dy=((F*X_w)*\check\phi)(\gamma)`$ for every $`\gamma`$. Apply the [Schur bound for convolutions of reproduced functions](grh_lintegral_sq_convolve_convolve_le.md) with $`G=G_1`$, $`E=\mathbb C^I`$, $`S=\mathsf U`$ with $`du_{\mathfrak s}`$, the measure $`\nu`$, $`c(s)=\mathrm{wave}(\sigma(s))`$, $`F`$, $`x=X_w`$, $`\psi=e`$, $`d=\deg`$ and $`z=\phi`$. The hypotheses hold:
- the conditions on $`G_1`$ and $`\mu`$, by (a);
- the conditions on $`\mathsf U`$, $`du_{\mathfrak s}`$ and $`\nu`$, by (c);
- $`|c(s)|=|\exp(2i\mathrm{Im}\sigma(s))|=1`$ for all $`s\in G_1`$;
- $`F`$ is boundedly strongly measurable with $`F(sy)=c(s)F(y)`$ for $`s\in\mathsf U`$ (Bessel conditions 1–3), and $`F`$ is $`\nu`$-integrable by hypothesis;
- $`X_w`$ is integrable by (5b);
- the kernel properties of $`e`$, its bounded strong measurability, and $`e(1)=\deg`$, by Step 1;
- $`F*e=F`$ by hypothesis, and $`e*X_w=X_w`$ by (5c).

It yields
```math
\int^-\Bigl\lVert\int\phi(y)V_w(\gamma y)\,dy\Bigr\rVert^2d\nu(\gamma)\le\max\Bigl(\frac{\int|X_w|^2\,d\mu}{\deg},0\Bigr)\cdot D\cdot\int^-|\phi|^2\,d\mu .
```
By (a), $`\int|X_w|^2\,d\mu=\deg^2\int|x_w\circ\Phi|^2\,d\mu=\deg^2\int|x_w|^2\,d\mu_\varepsilon=\deg\,\lVert x_w\rVert^2`$, using Step 6 and the inner product on $`D_\lambda`$. Hence the first factor is $`\lVert x_w\rVert^2\le K_w^{2|w|}`$. Since $`|w|\le2n^2`$ and by hypothesis, $`0\le K_w\le(r+1)^4(L+r+1+2n^2)\le B`$, so $`K_w^{2|w|}\le B^{2|w|}=\max(B^{2|w|},0)`$. Multiplication in $`[0,\infty]`$ is monotone, so $`V_w`$ satisfies the [Schur bound](../definitions/grh_schur_le.md) with constant $`\max(B^{2|w|},0)\,D`$.

Thus $`(V_w)_w`$ satisfies all three conditions for every word $`w`$, and $`V_\varnothing=F`$. So $`F`$ has Schur bounds for $`\pi`$ with constants $`B`$ and $`\deg^{-1}\int^-\lVert F\rVert^2\,d\dot g_{\mathfrak s}`$, where $`\deg^{-1}`$ is read as $`\max(\deg^{-1},0)=\deg^{-1}`$ since $`\deg>0`$. $`\square`$

## Formalization

```lean
lemma IsBesselFunction.hasSchurBound_of_convolve_eq (hg : l.HasLargeGap A) (hL : ∀ a, |l a| ≤ L) {F}
  (hW : IsBesselFunction (I := I) rep F) (h2 : Integrable F besselQuotMeasure) (B : ℝ) : let e :=
    (l.formalDegree * l.psiInFrame ·); convolve F e = F → (𝔰.r + 1) ^ 4 * (L +
    𝔰.r + 1 + (2 * 𝔰.n ^ 2 : ℕ)) ≤ B →
    HasSchurBound F rep B (.ofReal l.formalDegree⁻¹ * ∫⁻ y, ‖F y‖ₑ ^ 2 ∂besselQuotMeasure) := by
  intro e fx H; obtain ⟨⟨β, hβ⟩, ⟨o, u, -⟩, k⟩ :=
```
