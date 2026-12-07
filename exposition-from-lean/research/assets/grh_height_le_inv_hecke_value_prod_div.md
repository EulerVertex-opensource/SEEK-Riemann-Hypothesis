---
type: lemma
title: "Height bound for the inverse ratios of Hecke value products"
status: draft
source:
  kind: note
depends_on: [grh_height_le_inv_ratio, grh_height_le_prod, grh_height_le_mul, grh_height_le_pow_2, grh_height_le_mono, grh_omega_zpow_ne_one, grh_le_m, grh_lower_point, grh_twist_one_spec, grh_level_norm_mem_and_not_mem_of_mem_q, grh_exists_comparison_forms, grh_pi_g_bar_mul_star, grh_k_even, grh_m_even]
uses_definitions: [grh_parameters_2, grh_data_2, grh_prime_padic_iso, grh_m_fold_twist, grh_m_fold_twist_pow_twist, grh_is_fit_family, grh_lift_index, grh_height_le, grh_data_x_2, grh_data_k, grh_data_b0, grh_dir_cost, grh_l_value_prod, grh_data_pair, grh_data_twist, grh_data_t, grh_data_w, grh_data_omega, grh_data_mu_0, grh_data_chi, grh_upsilon_u1, grh_is_rank_one, grh_rank_one_index, grh_is_chosen, grh_pi_g_bar, grh_aut_char_l, grh_data_tame_char, grh_line_pair, grh_data_n_2, grh_g_prod, grh_fin_place_q, grh_hecke_value_prod, grh_e_sign, grh_hecke_count]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.heightLe_inv_heckeValueProd_div"
  module: "New.Rows.HeckeValueHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/HeckeValueHeight.lean"
  lines: "223-237"
---

## Statement

Let $`P`$ be a parameter datum and $`D\in\mathrm{Data}(P)`$ an admissible datum. Write $`E=E_D`$, $`m=m_D`$, $`r=r_D`$, $`k=\max(r+1-m,0)`$, $`x=\exp(\log x^{(D)})`$, $`B_0=f\,a\,(\log b)^3/(mk)`$, and $`\mathsf U=\mathrm{cost}_{\mathrm{dir}}`$. Here $`\mathsf U`$ is the sum over the infinite places $`v`$ of $`E`$ of $`\mathrm{jet\,size}_D(w^{\mathrm{stage}}(0,v))-\mathrm{prime\,sum}_D(w^{\mathrm{nom}}(v),v)`$.

Let $`I`$ be the set of pairs $`\iota=(\ell,\tau)`$, with $`\ell`$ a rational prime and $`\tau:\mathbb C\simeq\overline{\mathbb Q}_\ell`$ a field isomorphism. A complex-valued family $`y`$ on $`I`$ satisfies $`\mathrm{height\,bound}(C,y)`$ if there exist $`H\in\mathbb C^\times`$, $`\alpha\in\mathbb R`$, and $`u:\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le e^\alpha`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`\|\tau(Hy(\iota))\|_\ell\le e^{u(\ell)}`$ for every $`\iota=(\ell,\tau)`$, and $`\alpha+\sum_{\ell<M,\ \ell\,\mathrm{prime}}u(\ell)\le C`$ for every sufficiently large natural number $`M`$.

Let $`\theta:I\to \mathrm{Twist}^{(m)}`$ be a family of $`m`$-fold twists. An $`m`$-fold twist is a tame twist whose residue character at each place of its level set $`Q`$ has nontrivial $`n`$th power for every natural $`1\le n\le m`$. For such an $`n`$, the power twist $`\theta(\iota)^{[n]}`$ has the $`n`$th power of the original automorphic character and residue characters and the same set $`Q`$. Assume $`\mathrm{is\,fit\,family}(\theta)`$. Its coprimality condition is $`\gcd(\ell,\mathrm{level\,norm}(\theta(\iota)))=1`$ at every $`\iota=(\ell,\tau)`$, where the level norm is $`\prod_{w\in Q}\mathrm Nw`$. Its denominator condition is that for each lift index $`n`$ there exists $`\gamma:\mathbb N\to\mathbb R`$ with $`\sum_{\ell\in F}\gamma(\ell)\le B_0`$ for every finite set $`F`$ of primes. For every $`\iota=(\ell,\tau)`$, the determinantal denominator condition with isomorphism $`\tau`$ and bound $`\gamma(\ell)`$ must hold for the image of $`\theta_D^{*,\mathrm{good}}(\theta(\iota)^{[n]},n)`$ with idempotent $`{e^{\mathrm{good}}}_0`$. It must also hold, for every pair $`p`$ of rank one for $`n`$, for the span of the trivial lift of the corresponding twisted $`L`$-value datum with the tuple idempotent for the constant polynomial family $`X-1`$. Its height condition is that for every lift index $`n`$, every ramified pair $`p\in \mathrm{Pair}`$, and every sign $`s\in\{+1,-1\}`$, the family $`\iota\mapsto R_p(\theta(\iota)^{[n]},s)^{-1}`$ satisfies $`\mathrm{height\,bound}`$ with bound $`x^{999}`$. Here $`R_p(\vartheta,s)`$ is the complex-valued ratio of absolute partial Hecke $`L`$-values at the point of $`p`$. The numerator uses the inverse of the product of the character of $`p`$ and the $`s`$th power of the automorphic character of $`\vartheta`$, with the Euler factors at the chosen places, the level places of $`\vartheta`$, and their conjugates omitted. The denominator uses the inverse of the character of $`p`$, with the Euler factors at the chosen places and their conjugates omitted. A pair is ramified here if its tame part is nontrivial precisely at the chosen places of $`D`$.

For each natural $`j`$ with $`1\le j\le m`$, let $`p_i=\mathrm{line\,pair}(j,i)`$ for $`i\in J=\{0,+1,-1\}`$, with $`0`$ denoting the absent sign in the line pairs. Write $`p_i=(\nu_i,z_i)`$ for its character and point and set $`s_0=s_{+1}=1`$ and $`s_{-1}=-1`$. Let $`S_0`$ be the set of chosen places, the finite places of $`E`$ dividing the image of $`\overline{\pi_G}`$, where $`\pi_G`$ is the level generator attached to $`D`$. For a twist $`\vartheta`$ with automorphic character $`\vartheta_{\rm aut}`$ and level set $`Q_\vartheta`$, put

```math
\Gamma_j(\vartheta)=\prod_{i\in J}\mathcal L_{S_0\cup Q_\vartheta}\bigl((\nu_i\vartheta_{\rm aut}^{s_i})^{-1},z_i\bigr),\qquad
\mathcal L_S(\eta,z)=\left(\prod_{w\in S}\mathrm Nw\right)^{z^2}\prod_{u=1}^{z}|L^S(u,\eta)|^2.
```

Here $`L^S(u,\eta)`$ is the partial Hecke $`L`$-function of the character $`a\mapsto\eta(a/\bar a)`$, with Euler factors at $`S\cup\overline S`$ omitted. The product $`\Gamma_j`$ is viewed in $`\mathbb C`$ and $`1`$ is the trivial twist with empty level set. The asserted bound is

```math
\mathrm{height\,bound}\!\left(10mx^{999}+k(6B_0-\mathsf U),\quad
\iota\longmapsto\left(\frac{\Gamma_j(\theta(\iota)^{[j]})}{\Gamma_j(1)}\right)^{-1}\right).
```

Complex division and inversion use the totalized convention. The displayed family has value zero whenever either Hecke-value product in the quotient is zero.

## Proof

Fix $`1\le j\le m`$ and put $`T_\iota=\theta(\iota)^{[j]}`$. Set $`A=7\lfloor m/2\rfloor`$ and $`B=A+\lfloor k/2\rfloor`$. By the evenness of the admissible data parameter $`m`$ and the evenness of the rank of admissible data, the halves are exact. Write the full line-pair data as $`p_i=(\nu_i,c_i,\psi_i,z_i)`$, with $`z_0=B`$, $`z_{+1}=m`$, and $`z_{-1}=m/2`$ by the definition of the three line pairs and their Hecke value product. For $`1\le u\le z_i`$, let $`p_{i,u}`$ be the pair obtained by lowering the point to $`u`$. The clamp for the point of a pair fixes $`u`$ in this range and preserves $`\nu_i,c_i,\psi_i`$.

The admissibility bounds in [Definition A.373](../definitions/grh_data_2.md) give $`m/2\le\exp(\log x^{(D)}/2)`$ and $`r\ge\exp(5\log x^{(D)})`$. Thus $`r\ge(m/2)^{10}\ge7m`$, where the last inequality uses the lower bound of $`10{,}000`$ for the admissible parameter $`m`$. It follows that $`k=r+1-m`$ and $`2B=6m+r+1\le2r`$. For $`A<u\le B`$, we have $`m<u\le r`$ and $`u\ge10`$. The rank-one index set at $`u`$ therefore has $`12+4+4+(2u-20)=2u`$ elements.

Write $`\omega`$ for the residue-character family of $`D`$, and put $`t=5r`$, $`w_j(v)=w^{\mathrm{stage}}(j,v)`$, and $`n_j=j+\lfloor\max(t-11m-1,0)/2\rfloor`$. The unsigned formulas for the line pairs give $`\psi_0=\omega^j`$ and $`c_0(v)=\max(w_j(v)-n_j,0)`$. Hence $`c_0(v)\le w_j(v)\le c_0(v)+n_j`$. Since $`n_j\le m+t/2`$ and $`r+m+t/2\le t`$, we have $`w_j(v)+r\le c_0(v)+t`$. Together with the index and point bounds, these give the rank-one conditions at $`j`$ for every $`p_{0,u}`$ with $`A<u\le B`$. The height bound for inverse Hecke $`L`$-value ratios of rank-one pairs gives each family $`\iota\mapsto R_{p_{0,u}}(T_\iota,1)^{-1}`$ height bound $`6B_0-\mathsf U`$.

For the other factors, take $`1\le u\le A`$ when $`i=0`$ and $`1\le u\le z_i`$ when $`i`$ is a sign. By the formulas for the line pairs, the tame part of $`p_{i,u}`$ is $`\omega^{s_i j}`$. Since $`0<|s_i j|=j\le m\le8m`$, the criterion for small nonzero powers of residue characters shows that this tame part is nontrivial exactly at the chosen places. The height condition for a fit family in [Definition A.563](../definitions/grh_is_fit_family.md) gives each family $`\iota\mapsto R_{p_{i,u}}(T_\iota,s_i)^{-1}`$ height bound $`x^{999}`$.

Let $`Y`$ be the pointwise product of the inverse-ratio families over all $`i\in J`$ and $`1\le u\le z_i`$. There are $`B-A=k/2`$ factors in the first group and $`A+m+m/2=5m`$ in the second. Apply the finite-product bound of [Lemma A.476](grh_height_le_prod.md) in each group, the pointwise product bound of Lemma 5.14 of the paper to the two groups, and the power bound of [Lemma A.477](grh_height_le_pow_2.md) with exponent $`2`$. Then $`Y^2`$ has height bound

```math
2\left[\frac{k}{2}(6B_0-\mathsf U)+5mx^{999}\right]
=k(6B_0-\mathsf U)+10mx^{999}.
```

Write $`Q_\iota=Q_{\theta(\iota)}=Q_{T_\iota}`$ using the definition of a power of an $`m`$-fold twist, and set $`N_\iota=\prod_{w\in Q_\iota}\mathrm Nw`$. Let $`\jmath\colon\mathcal O_K\to\mathcal O_E`$ be the structure map and put $`\beta=\jmath(\overline{\pi_G})=\overline{\jmath(\pi_G)}`$, since ring homomorphisms of CM number fields commute with complex conjugation. [Lemma A.303](grh_pi_g_bar_mul_star.md) and [Definition A.358](../definitions/grh_g_prod.md) give $`\beta\overline\beta=g_{\mathrm{lev}}(D)=g_0g_1\ne0`$, so $`S_0`$ is finite by prime-ideal factorization of $`(\beta)`$. If $`w\in S_0\cap Q_\iota`$, then $`\beta\in\mathfrak p_w`$ and hence $`g_{\mathrm{lev}}(D)\in\mathfrak p_w`$. The residue characteristic $`p`$ of $`\mathcal O_E/\mathfrak p_w`$ divides $`g_{\mathrm{lev}}(D)`$. By [Definition A.106](../definitions/grh_fin_place_q.md) and the residue-field cardinality formula, $`\mathrm Nw`$ is the local residue-field cardinality, a positive power of $`p`$. Thus $`p`$ also divides $`N_\iota`$. This contradicts the coprimality $`\gcd(g_{\mathrm{lev}}(D)N_{\mathrm{lev}},N_\iota)=1`$ in [Definition A.308](../definitions/grh_data_twist.md), where $`N_{\mathrm{lev}}`$ is the chosen level prime of [Definition A.305](../definitions/grh_data_n_2.md). Thus $`S_0`$ and $`Q_\iota`$ are disjoint. For $`P_0=\prod_{w\in S_0}\mathrm Nw>0`$, we obtain

```math
\prod_{w\in S_0\cup Q_\iota}\mathrm Nw=P_0N_\iota.
```

For each $`i`$ and $`\iota`$, consider either choice

```math
(\eta,S)=(\nu_i^{-1},S_0)
\quad\text{or}\quad
(\eta,S)=\bigl((\nu_i(T_\iota)_{\mathrm{aut}}^{s_i})^{-1},S_0\cup Q_\iota\bigr).
```

The character $`\chi_\eta(a)=\eta(a/\bar a)`$ used in the partial Euler product for the base-changed character is a unitary idele class character of $`E`$. Indeed, $`a/\bar a`$ is a norm-one idele, and for diagonal $`a\in E^\times`$ the character $`\eta`$ is trivial on $`a/\bar a`$. The pair conditions give weight $`-c_i(v)`$ for $`\nu_i`$ and $`c_i(v)\ge z_i\ge1`$ at every infinite place $`v`$. The twist has weight zero by [Definition A.308](../definitions/grh_data_twist.md). Choose an infinite place $`v`$ and take $`a`$ with component $`\zeta\in\mathbb C`$ of modulus $`1`$ at $`v`$ and component $`1`$ elsewhere. Then $`a/\bar a`$ has component $`\zeta^2`$ at $`v`$, so $`\chi_\eta(a)=\zeta^{2c_i(v)}`$ for both choices. This gives a nontrivial character of the circle, on which every imaginary power of the idele norm is trivial.

For a finite place $`w\notin S\cup\bar S`$, take an idele $`a`$ with a unit of $`\mathcal O_{E_w}`$ at $`w`$ and component $`1`$ elsewhere. The idele $`a/\bar a`$ has archimedean components $`1`$, and its finite components are units, with possible nontrivial components only at $`w`$ and $`\bar w`$. The tame part of $`\nu_i`$ is trivial outside $`S_0`$ by the pair conditions, and the tame part of $`(T_\iota)_{\mathrm{aut}}`$ is trivial outside $`Q_\iota`$ by [Definition A.308](../definitions/grh_data_twist.md). In both cases $`\chi_\eta(a)=1`$, so $`\chi_\eta`$ is unramified outside $`S\cup\bar S`$. For real $`s>1`$, the Euler products in the ratio and product definitions (Definitions 7.11 of the paper and [A.420](../definitions/grh_hecke_value_prod.md)) thus agree with the finite Hecke $`L`$-function of $`\chi_\eta`$ with the factors at $`S\cup\bar S`$ omitted.

By Hecke's analytic continuation theorem (Note: Dinakar Ramakrishnan and Robert J. Valenza, *Fourier Analysis on Number Fields* (Springer, 1999), [Theorem 7-19, p. 279](https://doi.org/10.1007/978-1-4757-3085-2).), the completed Hecke $`L`$-function of a unitary idele class character is entire except when the character is an imaginary power of the idele norm. The finite $`L`$-function is holomorphic at $`1`$ as well, since removing the archimedean factors amounts to multiplying by reciprocal gamma factors. Omitting the factors at $`S\cup\bar S`$ multiplies the finite $`L`$-function by a finite product of the entire functions $`1-\chi_{\eta,w}(\varpi_w)q_w^{-s}`$ at the omitted unramified places, with multiplier $`1`$ at the omitted ramified places. Therefore the Euler product in either definition has a finite right-hand limit at $`1`$, and both definitions take this limit.

Put $`\delta=\sum_{i\in J}z_i^2`$. For $`1\le u\le z_i`$, set

```math
\begin{aligned}
\lambda_{i,u}(\iota)
&=\left|L^{S_0\cup Q_\iota}\bigl(u,(\nu_i(T_\iota)_{\mathrm{aut}}^{s_i})^{-1}\bigr)\right|,\\
\kappa_{i,u}
&=\left|L^{S_0}(u,\nu_i^{-1})\right|.
\end{aligned}
```

The ratio and product definitions now give identical $`L`$-values for every such $`u`$. Since $`p_{i,u}`$ has point $`u`$, its signed ratio is $`\lambda_{i,u}(\iota)/\kappa_{i,u}`$ under totalized division. The real quotient agrees with its complex counterpart, including when the denominator is zero. The trivial twist has character $`1`$ and empty level set by [Lemma A.488](grh_twist_one_spec.md). Expanding the products gives

```math
\begin{aligned}
\Gamma_j(T_\iota)&=(P_0N_\iota)^\delta
 \prod_{i\in J}\prod_{u=1}^{z_i}\lambda_{i,u}(\iota)^2,\\
\Gamma_j(1)&=P_0^\delta
 \prod_{i\in J}\prod_{u=1}^{z_i}\kappa_{i,u}^2 .
\end{aligned}
```

Let $`y(\iota)=(\Gamma_j(T_\iota)/\Gamma_j(1))^{-1}`$. If $`y(\iota)\ne0`$, both Hecke-value products are nonzero by totalized division and inversion. The expansions then show that every $`\lambda_{i,u}(\iota)`$ and $`\kappa_{i,u}`$ is nonzero. Cancellation gives

```math
y(\iota)=N_\iota^{-\delta}\prod_{i\in J}\prod_{u=1}^{z_i}
 \left(\frac{\kappa_{i,u}}{\lambda_{i,u}(\iota)}\right)^2
=N_\iota^{-\delta}Y(\iota)^2 .
```

For $`\iota=(\ell,\tau)`$, fit-family coprimality ([Definition A.563](../definitions/grh_is_fit_family.md)) gives $`\gcd(\ell,N_\iota)=1`$. The field isomorphism $`\tau`$ fixes the embedded rationals, so $`\|\tau(N_\iota^{-\delta})\|_\ell=1`$. Any witnesses $`(H,\alpha,h)`$ for the height of $`Y^2`$ in [Definition A.475](../definitions/grh_height_le.md) therefore give the same local inequality for $`y`$ when $`y(\iota)\ne0`$. At $`y(\iota)=0`$, the local norm after multiplication by $`H`$ is zero. The archimedean and prime-sum conditions use the same witnesses, giving the claimed bound.

## Formalization

```lean
lemma heightLe_inv_heckeValueProd_div {θ} (hf : D.IsFitFamily θ) j :
  HeightLe (10 * D.m * D.x ^ 999 + D.k * (6 * D.B₀ - D.dirCost)) fun ι ↦ (heckeValueProd j
  ((θ ι).powTwist j) / heckeValueProd j 1)⁻¹
```
