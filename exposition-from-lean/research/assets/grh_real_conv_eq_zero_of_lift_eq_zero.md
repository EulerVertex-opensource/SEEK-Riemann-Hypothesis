---
type: lemma
title: "Vanishing of archimedean convolution when the theta lift vanishes"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level, grh_inner_product_formula, grh_exists_dual_datum, grh_pair_weil_integrated_all, grh_data_inner_integrated, grh_proj_real_of_mem_finite_part, grh_pair_weil_integrated_fin, grh_kf_le_local_level, grh_exists_height_le_mul, lib_fubini_tonelli, grh_continuous_pair_weil, lib_left_translation_continuous_lp, lib_bochner_integral_basic]
uses_definitions: [grh_is_sharp, grh_rapid_functions, grh_real_inner, grh_real_pair_weil, grh_space_petersson, grh_has_weight, grh_space_lift, grh_pair_theta_ker, grh_integrated, grh_real_conv, grh_cm_type_2, grh_weil_data, grh_space_2, grh_aut_char, grh_g, grh_space_hom, grh_u1d4ae, grh_pair_fock, grh_space_quot_measure, grh_weil_matrix_coeff, grh_heis_rep, grh_weil_rep, grh_data_inner]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "realConv_eq_zero_of_lift_eq_zero"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "236-243"
---

## Statement

Let $`E`$ be a CM number field with a [CM type](../definitions/grh_cm_type_2.md) and [Weil data](../definitions/grh_weil_data.md). Let $`S`$ and $`T`$ be [Hermitian spaces with adelic frames](../definitions/grh_space_2.md), indexed by finite sets $`n`$ and $`m`$ with sign functions $`s`$ and $`t`$, respectively. Assume $`2|n|<|m|`$. Write $`G(E,s)=G_\infty(E,s)\times G_f(E,n)`$ for the source [adelic unitary group](../definitions/grh_g.md) in these coordinates.

Fix [automorphic characters](../definitions/grh_aut_char.md) $`a,b`$ of the norm-one adeles of $`E`$, and assume $`b`$ has [weight](../definitions/grh_has_weight.md) $`\gamma'`$ and tame residue characters $`\psi`$. Let $`S_0`$ be a set of finite places of $`E`$, let $`J\le G_f(E,n)`$, and let $`c\in\mathbb C`$. Let $`V=\mathrm{Hom}(S,T)`$ be the [Hermitian Hom space](../definitions/grh_space_hom.md). Take $`F`$ in its [adelic vacuum model](../definitions/grh_u1d4ae.md) and assume that $`F`$ is [sharp](../definitions/grh_is_sharp.md) for $`(b,S_0,J,c)`$.

Take a vector $`v`$ in the [Fock space of the pair](../definitions/grh_pair_fock.md), and let $`y`$ be a [rapidly decreasing automorphic function](../definitions/grh_rapid_functions.md) on $`S`$ satisfying $`y(g(1,j))=y(g)`$ for every $`g\in G(E,s)`$ and $`j\in J`$. Let $`K`$ be the [theta kernel of the pair](../definitions/grh_pair_theta_ker.md) $`(S,T)`$ with characters $`a,b`$, and put $`\varphi=I_V(v)F`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md). Assume that the [theta lift](../definitions/grh_space_lift.md) of $`y`$ with kernel $`K`$ and datum $`\varphi`$ vanishes identically.

For any integer-valued function $`\gamma`$ on the infinite places of $`E`$, define $`k(x)=\langle v,\Omega_{\gamma,\gamma'}(x,1)v\rangle`$ on $`G_\infty(E,s)`$ using the [Fock inner product](../definitions/grh_real_inner.md) and the [real dual-pair Weil representation](../definitions/grh_real_pair_weil.md). If $`k`$ is integrable, then its [right convolution](../definitions/grh_real_conv.md) with $`y`$ vanishes at every $`g\in G(E,s)`$.

```math
R_\infty(k)y(g)=\int_{G_\infty(E,s)} k(x)y(g(x,1))\,dx=0.
```

## Proof

Put $`f=R_\infty(k)y`$. Rapid decay with exponent zero bounds $`y`$, and automorphy makes it continuous. The convolution satisfies $`|f(g)|\le\|k\|_1\|y\|_\infty`$. It is continuous by dominated convergence with majorant $`|k(x)|\|y\|_\infty`$, and it inherits the rational left invariance and open finite level of $`y`$, since finite right translations commute with archimedean ones. The [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_S`$ has finite mass by [finite quotient volume, part 5](grh_adelic_cutoff_finite_volume_level.md), applied to the framed Hermitian space $`S`$ over the CM field $`E`$. Thus $`f\in L^2(\mu_S)`$.

Write $`y_u(g)=y(g(u,1))`$. We first show that for every rapidly decreasing automorphic function $`y'`$ on $`S`$,
```math
\int_{G_\infty(E,s)} k(u)\langle y',y_u\rangle_S\,du=0,
```
where $`\langle\ ,\ \rangle_S`$ is the [Petersson inner product](../definitions/grh_space_petersson.md). Sharpness makes $`\varphi`$ clean. Since $`2|n|<|m|`$ and both $`y,y'`$ are rapidly decreasing and automorphic, the [Rallis inner product formula](grh_inner_product_formula.md) makes
```math
Q(g)=c^b_{\varphi,\varphi}(g)\langle y',y(\,\cdot\,g)\rangle_S
```
integrable on the adelic group, where $`c^b_{\varphi,\varphi}`$ is the [Weil matrix coefficient](../definitions/grh_weil_matrix_coeff.md). For each finite set $`A`$ of finite places disjoint from $`S_0`$, sharpness fixes $`\varphi`$ under the vacuum projection at $`A`$. The rank inequality therefore gives a [dual datum](grh_exists_dual_datum.md) whose mixed coefficient with $`\varphi`$ is $`c^b_{\varphi,\varphi}`$ restricted by the indicator of integrality at $`A`$. Applying the same inner product formula with this dual datum in the first lift gives zero on the lift side, since the second lift is the assumed zero lift of $`y`$. The quotient volume of $`T`$ is finite by part 5 above and positive since the rational translates of its cutoff sum to one. Hence the integral of $`Q`$ over elements integral at $`A`$ is zero. As $`A`$ exhausts the places outside $`S_0`$, these domains decrease to the elements integral everywhere outside $`S_0`$. Integrability of $`Q`$ gives zero for this limiting integral as well.

To evaluate the limit, let $`K_0`$ be the everywhere-integral subgroup and $`H=J\cap K_0`$. For $`g=(u,h)`$ integral outside $`S_0`$, the [factorization of the integrated Weil action](grh_pair_weil_integrated_all.md) and the [factorization of the pairing](grh_data_inner_integrated.md) give $`c^b_{\varphi,\varphi}(g)=k(u)c^b_{F,F}((1,h))`$. Apply the factorization with the trivial character of weight zero and with $`b`$ of weight $`\gamma'`$. At the identity of the target group its determinant factor is one, so $`\Omega_{0,\gamma'}(u,1)=\Omega_{\gamma,\gamma'}(u,1)`$. Sharpness puts $`F`$ in the finite part, where the [real vacuum projection fixes it](grh_proj_real_of_mem_finite_part.md), and [finite Weil operators commute with the integrated action](grh_pair_weil_integrated_fin.md). The finite coefficient is $`\langle F,F\rangle`$ on $`H`$ and zero elsewhere in this domain, by sharpness. The [joint continuity of the twisted Weil representation](grh_continuous_pair_weil.md) applies to the characters $`1,b`$, the group element $`((1,h),1)`$ and the fixed vector $`F`$. To see continuity on this finite factor, let $`A_h`$ be the induced action on adelic matrices, $`e`$ the vacuum and $`\rho`$ the [Heisenberg action](../definitions/grh_heis_rep.md). In $`(\rho(z)e)(X)=\beta(z,X)e(X-z)`$, the translate $`e(\cdot-z)`$ varies [continuously](../library/folland_abstract_harmonic_analysis/assets/lib_left_translation_continuous_lp.md) in $`L^1`$ for additive Haar measure. The phase has modulus one, and with the translate fixed at $`z_0`$ the difference $`(\beta(z,X)-\beta(z_0,X))e(X-z_0)`$ tends pointwise to zero and is dominated by $`2|e(X-z_0)|`$. Thus $`z\mapsto\rho(z)e`$ is $`L^1`$-continuous.

For each matrix $`Y`$, $`A_hY`$ depends continuously on $`h`$. The integrand $`F(Y)\rho(A_hY)e`$ in the [Weil integral formula](../definitions/grh_weil_rep.md) therefore varies continuously in model norm with $`h`$ and has norm $`|F(Y)|\|e\|_1`$, integrable since $`F\in L^1`$. By [Bochner dominated convergence, part 3](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md), its integral varies continuously. Multiplication by the continuous Weil multiplier and the continuous determinant character $`b(\det(1,h))^{-1}`$ preserves continuity. Applying the [bounded functional](../definitions/grh_data_inner.md) $`w\mapsto\langle F,w\rangle_V`$ gives continuity of $`h\mapsto c^b_{F,F}((1,h))`$. Since $`K_0`$ [is integral outside](grh_kf_le_local_level.md) $`S_0`$ and sharpness gives $`\langle F,F\rangle_V\ne0`$, $`H`$ is the nonzero locus of this coefficient in $`K_0`$. It is therefore open in the compact group $`K_0`$ and has finite index. On $`H`$, right $`J`$-invariance gives $`y(\,\cdot\,(u,h))=y_u`$. With $`K_0`$ of Haar mass one, the limiting integral is consequently the displayed archimedean integral times $`\langle F,F\rangle/[K_0:H]=c`$. Sharpness gives $`\langle F,F\rangle\ne0`$, so $`c\ne0`$, proving the displayed vanishing.

For fixed $`x`$, the translate $`y_x`$ retains continuity, rational left invariance and the same finite level. The [height comparison](grh_exists_height_le_mul.md) for the compact singleton $`\{(x^{-1},1)\}`$ bounds the height of $`g`$ by a constant times the height of $`g(x,1)`$, so every rapid-decay bound transfers to $`y_x`$. For $`z=f`$ or $`z=y_x`$, [Fubini's theorem](../library/folland_real_analysis/assets/lib_fubini_tonelli.md) now gives
```math
\langle z,f\rangle_S=\int k(u)\langle z,y_u\rangle_S\,du.
```
Indeed, the absolute value of the integrand before interchange is bounded by $`\|z\|_\infty\|y\|_\infty |k(u)|`$, which is integrable against $`d\mu_S\,du`$. Taking $`z=y_x`$ gives $`\langle y_x,f\rangle_S=0`$ by the mixed vanishing just proved. Conjugate symmetry gives $`\langle f,y_x\rangle_S=0`$ for every $`x`$, and taking $`z=f`$ gives $`\langle f,f\rangle_S=0`$. Thus $`f`$ vanishes $`\mu_S`$-almost everywhere. Its zero set is rationally invariant, and the rational translates of the cutoff sum to one, so this set also has full Haar measure. Continuity of $`f`$ and full support of Haar measure give $`f(g)=0`$ for every $`g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L236-L243)

```lean
lemma realConv_eq_zero_of_lift_eq_zero γ (hk : Integrable (realInner v <|
  realPairWeil γ γ' ⟨·, 1⟩ v)) : realConv (realInner v <| realPairWeil γ γ'
  ⟨·, 1⟩ v) y = 0 := have m := IsBoundedMeasurable.of hy.2.bounded hy.1.1
  let ⟨A, b⟩ := isAutomorphic_realConv _ m hy.1.2 hy.1.3.choose_spec hk
  A.eq_zero_of_petersson_self (b.memLp_top.mono_exponent le_top)
    (by simp [petersson_realConv_right m, ← conj_petersson (F' := realConv _ y),
    fun x ↦ m.comp (· * x), integral_eq_zero_of_lift_eq_zero hF v hJ hy hM h0 γ
    ⟨hy.1.comp_mul_right _, hy.2.comp_mul_right⟩, *])
```
