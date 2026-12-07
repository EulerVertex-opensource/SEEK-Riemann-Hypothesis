---
type: lemma
title: "Semilinear conjugation of theta jets with a uniform vacuum bound"
status: draft
source:
  kind: note
depends_on: [grh_eq_zero_of_jet_series_eq_zero, grh_big_omega_pos, grh_rho_fin_vec_mem_finite_part, grh_semilinear_intertwines_weil, grh_exists_int_vacuum_ne_zero, grh_is_locally_constant_rho_fin_vec, grh_jet_scale_ne_zero, grh_norm_data_inner_le, grh_norm_int_vacuum_le, grh_omega_mem_finite_part, grh_multiplier_ratio_sq, grh_one_le_first_minimum, grh_first_minimum_le, grh_space_theta_u3f1, grh_has_sum_data_inner, grh_card_infinite_place_e, grh_data_inner_omega_left, grh_space_omega_u3f1, grh_move_vec_at_point, grh_exists_is_jet_conjugate_generator, grh_data_inner_rho_of_vac_elem, grh_proj_real_of_mem_finite_part, grh_data_inner_omega, grh_data_inner_vac_elem_vac_elem, grh_norm_map_eq_one, grh_u3f1_apply, grh_data_inner_rho, grh_n1_mul_alpha_mem, grh_splitting_char_u1_weights]
uses_definitions: [grh_space_is_std, grh_parameters_k, grh_space_finite_part, grh_is_jet_conjugate, grh_place_perm, grh_space_omega, grh_multiplier_ratio, grh_space_u3f1, grh_fin_vec_2, grh_int_vacuum, grh_is_schwartz_bruhat_2, grh_name, grh_vac_elem, grh_jet_series, grh_std_space_2, grh_heisenberg_rep, grh_std_lattice_half, grh_upsilon_u1, grh_weil_data, grh_space_move, grh_base_lattice, grh_arch_coords, grh_vacuum_fn, grh_parameters_2, grh_tower_deg, grh_vacuum_scale, grh_big_omega, grh_jet_scale, grh_fin_multiplier, grh_parameters_c, grh_std_lattice_psi0, grh_data_inner, grh_vec_at_point, grh_num_inf_places, grh_splitting_char, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.exists_semilinear_isJetConjugate"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "164-225"
  statement_hash: "1033e5201b97"
  proof_hash: "32d670fdac16"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`K=\mathbb Q(i\sqrt d)`$, $`N=N_1(s)=N_0\cdot3^{\lfloor\log_3 s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md), and $`E=K(\zeta_N)`$, with the prescribed CM type and [Weil data](../definitions/grh_weil_data.md). Here the natural-number logarithm takes value zero at $`s=0`$.

Let $`I`$ be a finite index set, with $`r=|I|`$, and let $`V`$ be a [standard space](../definitions/grh_space_is_std.md) over $`E`$ indexed by $`I`$. Thus $`V`$ has all signs equal to $`1`$ and its adelic point is the identity. Write $`\mathcal S(V)`$ for its complex Weil model, $`\mathcal W_f(V)`$ for the [finite part](../definitions/grh_space_finite_part.md), the subspace spanned by the finite Heisenberg translates of the [vacuum](../definitions/grh_vac_elem.md) $`v_0=\varphi^\circ_V`$, and $`v^\circ=\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^r v_0`$ for the [scaled vacuum](../definitions/grh_int_vacuum.md), with $`c_{\mathrm{vac}}`$ the [vacuum scaling factor](../definitions/grh_vacuum_scale.md) at $`s`$. Write $`H(x)=\varrho_V(\lambda_f(x))`$, where $`\varrho_V`$ is the [Heisenberg operator](../definitions/grh_space_u3f1.md) and $`\lambda_f(x)`$ is the [finite-place vector](../definitions/grh_fin_vec_2.md), with zero archimedean part and finite part $`\alpha x`$ for the Weil idele $`\alpha`$. Write $`\omega_f(g)=\omega_V(1,g)`$, with $`\omega_V`$ the [adelic Weil representation](../definitions/grh_space_omega.md), for $`g\in G_f(E,I)=\{g\in\mathrm{GL}_I(\mathbb A_{E,f}):g^*g=1\}`$. The evaluation of a model vector $`f`$ at $`y\in\mathbb A_E^I`$ is $`f(y)=\theta_V(\varrho_V(y)f)`$.

Let $`R`$ be a set of finite places of $`E`$ that is disjoint from its conjugate, $`R\cap\overline R=\varnothing`$. For every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ there exist $`t,\kappa\in\mathbb C`$, a finite adele $`z`$ with $`z\bar z=1`$, and a $`\sigma`$-semilinear map $`L:\mathcal S(V)\to\mathcal S(V)`$, with $`|t|^2=\Omega_{\mathrm{arch}}(P,s)^{-1}`$, where $`\Omega_{\mathrm{arch}}`$ is the [archimedean constant](../definitions/grh_big_omega.md), and $`\kappa\ne0`$, satisfying all of the following.

- Put $`a=\mathrm{per}_P(s)`$, the [Taylor expansion scale](../definitions/grh_jet_scale.md), and let $`\tau_\sigma\colon v\mapsto\sigma\cdot v`$ be the [left-translation permutation of the infinite places](../definitions/grh_place_perm.md). Let $`T_u=T_{V,u}`$ be the [scaled theta-jet series](../definitions/grh_jet_series.md) in variables indexed by pairs $`(w,i)`$ of infinite places and coordinates. For every $`f\in\mathcal W_f(V)`$,

  $`\displaystyle \sigma_*T_a(f)=\mathrm{rename}_{\tau_\sigma^{-1}\times\mathrm{id}_I}T_t(Lf).`$

  Here $`\sigma_*`$ applies $`\sigma`$ to each coefficient, and $`\tau_\sigma`$ multiplies an infinite place by the place of $`\sigma\circ\Phi_1`$ in the group of infinite places identified with $`\mathrm{Gal}(E/K)`$. The map $`\Phi_1`$ is the chosen embedding at the identity place.
- For every $`f\in\mathcal W_f(V)`$ and every $`g\in G_f(E,I)`$,

  $`\displaystyle L(\omega_f(g)f)=\frac{\sigma(\Delta_f(g))}{\Delta_f(g)}\,\omega_f(g)Lf,`$

  where $`\Delta_f`$ is the [finite Weil multiplier](../definitions/grh_fin_multiplier.md).
- For every $`x\in\mathbb A_{E,f}^I`$, $`g\in G_f(E,I)`$, and $`y\in\mathbb A_E^I`$,

  $`\displaystyle \bigl|[L(H(x)\omega_f(g)v^\circ)](y)\bigr|\le \exp\bigl(c\,(Nr+1)^2\bigr),`$

  where $`c`$ is the [parameter constant](../definitions/grh_parameters_c.md) of $`P`$.
- For every $`\Psi:\mathbb A_{E,f}^I\to\mathbb C`$ that is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`R`$,

  $`\displaystyle L\bigl(\mathcal N_R(\Psi)v_0\bigr)=\kappa\,\omega_f(z\,1_I)\bigl(\mathcal N_R(\sigma\circ\Psi)v_0\bigr).`$

  Here $`\mathcal N_R`$ is the mixed-model [naming map](../definitions/grh_name.md), and $`z\,1_I`$ is the scalar element of $`G_f(E,I)`$. Being Schwartz–Bruhat above $`R`$ means that $`\Psi`$ is locally constant, $`\Psi(e_Rx)=\Psi(x)`$ for all $`x`$, and the vectors $`e_Rx`$ with $`\Psi(x)\ne0`$ lie in a compact subset of $`\mathbb A_{E,f}^I`$. The finite adele $`e_R`$ has component $`1`$ on $`R`$ and $`0`$ elsewhere.

## Proof

Use the fixed witnesses of the [jet-conjugate generator theorem](grh_exists_is_jet_conjugate_generator.md). For the given $`s`$ this gives a finite adele $`b=B(\sigma)`$ independent of the standard space. For each standard space it gives $`F,F'\in\mathcal W_f(V)`$ and $`t`$ such that $`\theta_V(F)=1`$, the vectors $`H(x)F`$ span $`\mathcal W_f(V)`$, and $`|t|^2=\Omega_{\mathrm{arch}}(P,s)^{-1}`$. If $`J`$ denotes $`T_t`$ followed by renaming the variables by $`\tau_\sigma^{-1}\times\mathrm{id}_I`$, the generator identity is
```math
\sigma_*T_a(H(x)F)=J(H(bx)F').
```

[Positivity](grh_big_omega_pos.md) of $`\Omega_{\mathrm{arch}}(P,s)`$ gives $`t\ne0`$. Renaming is invertible, so the fact that [a vanishing jet series at nonzero scale forces a finite-part vector to vanish](grh_eq_zero_of_jet_series_eq_zero.md) makes $`J|_{\mathcal W_f(V)}`$ injective. Choose a complex-linear left inverse from the series space into $`\mathcal W_f(V)`$ by inverting $`J`$ on its image and extending by zero on a vector-space complement. Compose this left inverse with $`\sigma_*T_a`$ to obtain $`L`$ with values in $`\mathcal W_f(V)`$, and view it also as a map into $`\mathcal S(V)`$. It is $`\sigma`$-semilinear and satisfies $`L(H(x)F)=H(bx)F'`$. The generator identity and semilinearity on the spanning family then give $`JLf=\sigma_*T_a(f)`$ for every $`f\in\mathcal W_f(V)`$.

Let $`\psi_0`$ be the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md). To establish the character identity required by the [semilinear intertwining of the finite adelic Weil representation](grh_semilinear_intertwines_weil.md), use the preceding construction for the standard space of rank one, with its [theta functional](../definitions/grh_space_theta.md) denoted by $`\theta`$. In that space $`\theta(F')=1`$ by taking constant coefficients in the generator identity at $`x=0`$. Indeed, the constant coefficient of the jet series is $`\theta`$ after the real vacuum projection, [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), which removes that projection on $`F`$ and $`F'`$, and renaming fixes the constant coefficient. In particular $`F'\ne0`$.

By the [local constancy of finite adelic Heisenberg orbits on the finite part](grh_is_locally_constant_rho_fin_vec.md), there is a neighborhood $`U`$ of zero on which both $`H(u)F=F`$ and $`H(u)F'=F'`$ hold. Apply the fact that a nonzero natural number sends a compact set into a prescribed neighborhood of zero to the compact set $`\{1,b\}`$ and $`U`$. It gives a nonzero natural number $`M`$ with $`M,Mb\in U`$, so $`H(M)F=F`$ and $`H(bM)F'=F'`$. For an arbitrary finite adele $`q`$, write $`q=Mu`$, since nonzero natural numbers are units in the finite adeles. In rank one the composition law for finite adelic Heisenberg operators gives
```math
H(2u)F=\psi_0(q)H(2u+M)F.
```
Applying $`L`$ and using the generator formula gives $`H(2bu)F'=\sigma(\psi_0(q))H(b(2u+M))F'`$. Applying the same multiplication law to $`H(2bu)H(bM)F'`$ gives this equality with $`\psi_0(b\bar b q)`$ in place of $`\sigma(\psi_0(q))`$. Since $`H(b(2u+M))`$ is an isometry and $`F'\ne0`$, the scalars agree. Thus
```math
\sigma(\psi_0(q))=\psi_0(b\bar b q)\qquad(q\in\mathbb A_{E,f}).
```

Return to $`V`$. For finite vectors $`u,x`$, the product $`H(u)H(x)`$ is $`H(u+x)`$ times the scalar $`\psi_0(\tfrac12\sum_{i\in I}\bar x_i u_i)`$. Replacing both vectors by their $`b`$-multiples multiplies the argument of $`\psi_0`$ by $`b\bar b`$. The character identity, semilinearity and $`L(H(x)F)=H(bx)F'`$ therefore give $`L(H(u)H(x)F)=H(bu)L(H(x)F)`$. Both sides are semilinear in the vector to which the operators are applied, so the spanning property gives
```math
L(H(u)f)=H(bu)Lf\qquad(f\in\mathcal W_f(V)).
```
Apply the [semilinear intertwining of the finite adelic Weil representation](grh_semilinear_intertwines_weil.md) using this relation, the character identity and the disjointness of $`R`$ from its conjugate. It gives that $`b`$ is a unit, and provides $`\kappa,z`$ with $`z\bar z=1`$ and $`Lv_0=\kappa\,\omega_f(z\,1_I)v_0`$. It also gives the asserted finite Weil intertwining and the identity for $`\mathcal N_R`$.

The scaled vacuum $`v^\circ`$ belongs to $`\mathcal W_f(V)`$, which is stable under every $`H(x)`$ because [Heisenberg operators at finite adelic vectors preserve the finite part](grh_rho_fin_vec_mem_finite_part.md). Taking constant coefficients of the jet identity for $`H(x)v^\circ`$ gives
```math
(Lv^\circ)(\lambda_f(bx))=\sigma\bigl(v^\circ(\lambda_f(x))\bigr).
```
Here the real vacuum projection fixes both finite-part vectors, and the Heisenberg intertwining identifies the theta evaluation on the left. By the [nonvanishing of the scaled vacuum on the finite adelic slice](grh_exists_int_vacuum_ne_zero.md) the right side is nonzero at some $`x`$. Thus $`Lv^\circ\ne0`$, which forces $`\kappa\ne0`$ by semilinearity and the formula for $`Lv_0`$.

Let $`C`$ be the fixed nonnegative generator constant chosen in the jet-conjugate generator theorem, and set $`A_0=\sigma(c_{\mathrm{vac}}^r)\kappa`$. The same constant-coefficient identity, the bijectivity of multiplication by $`b`$, and the [archimedean bound for Galois conjugates of the scaled vacuum](grh_norm_int_vacuum_le.md) bound $`|(Lv^\circ)(\lambda_f(x))|`$ by $`\exp(CN^2r)`$ for every $`x`$. Apply the [bound for the diagonal Weil pairing by its finite-adelic values](grh_norm_data_inner_le.md) to $`Lv^\circ=A_0\omega_f(z\,1_I)v_0`$. The [pairing](../definitions/grh_data_inner.md) $`\langle\cdot,\cdot\rangle_V`$ is invariant under $`\omega_V`$ and gives $`v_0`$ squared length one, since [Weil operators preserve the pairing](grh_data_inner_omega.md) and by the [normalization of the vacuum](grh_data_inner_vac_elem_vac_elem.md). Hence $`|A_0|\le\exp(CN^2r)`$.

The [multiplier ratio](../definitions/grh_multiplier_ratio.md) $`\delta_\sigma(g)`$ has modulus one. By the [square of the multiplier ratio](grh_multiplier_ratio_sq.md), its square is $`\chi(u)/\sigma(\chi(u))`$, where $`\chi=\upsilon_{U(1)}`$ is the [restriction of the splitting character](../definitions/grh_upsilon_u1.md) and $`u=\det_f(g)`$, the determinant of $`(1,g)`$, has archimedean component $`1`$. For the given CM type and Weil datum, $`\chi`$ has constant weight $`1`$ and trivial tame characters by [part 1 of the weight formula for the restricted splitting character](grh_splitting_char_u1_weights.md). Indeed, for a norm-one adele $`a`$ with integral finite part, $`a_f^{-1}=\bar a_f`$ is also integral, so every finite reduction is a unit. The [unit formula for the splitting character](../definitions/grh_splitting_char.md) then gives $`\chi(a)=\prod_{v\mid\infty}a_v`$, since $`|a_v|=1`$, and every trivial tame character takes value $`1`$ on the reduction. Now $`u`$ is norm-one with $`u_v=1`$ at every infinite place, so [the absolute-value formula for conjugated character values](grh_norm_map_eq_one.md) gives $`|\sigma(\chi(u))|=1`$. Since $`\chi(u)`$ itself is circle-valued, the square of the multiplier ratio has modulus one, hence so does the ratio. In particular $`\Delta_f(g)\ne0`$, since a zero denominator would make the ratio zero by item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since [the finite adelic unitary group preserves the finite part](grh_omega_mem_finite_part.md), the Heisenberg intertwining applies to $`\omega_f(g)v^\circ`$. Combining both intertwining relations and multiplying the Weil operators shows that the required pointwise absolute value equals
```math
|A_0|\,\bigl|[\omega_V(h)v_0](y+\lambda_f(bx))\bigr|,
\qquad h=(1,g(z\,1_I)).
```
The [pointwise formula for the Heisenberg action](grh_u3f1_apply.md) produces a bicharacter factor of modulus one, which disappears from the absolute value.

To bound the last vacuum evaluation uniformly, take any $`q\in\mathbb A_E^I`$, set $`U=\varrho_V(q)\omega_V(h)v_0`$, and put $`V_h=V\cdot h`$, the [translate](../definitions/grh_space_move.md) of $`V`$ by $`h`$. Write $`\xi_\gamma=x_{V_h}^{-1}\gamma`$ for the [adelic coordinates](../definitions/grh_vec_at_point.md) and $`u_\gamma=\|(x_{V_h}^{-1}\gamma)_\infty\|`$ for the norm of the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`\gamma\in E^I`$. By the [sum of rational Heisenberg matrix coefficients](grh_has_sum_data_inner.md) with both vectors equal to $`U`$, the terms $`\langle U,\varrho_V(x_V^{-1}\gamma)U\rangle_V`$ sum to $`|\theta_V(U)|^2`$. To compute their moduli, commute the Heisenberg operator in the second slot past $`\varrho_V(q)`$ using the commutation law for Heisenberg operators, and remove $`\varrho_V(q)`$ from both slots since [Heisenberg operators preserve the pairing](grh_data_inner_rho.md). The commutation scalar has modulus one. Moving $`\omega_V(h)`$ from the first slot to the second by [moving a Weil operator across the pairing](grh_data_inner_omega_left.md), then using that [the Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md) and the [change of adelic coordinates under a change of point](grh_move_vec_at_point.md), changes the Heisenberg argument to $`\xi_\gamma`$. The remaining matrix coefficient is $`\langle v_0,\varrho_V(\xi_\gamma)v_0\rangle_V=\varphi^\circ_{\mathbb A}(\xi_\gamma)`$, the value of the [vacuum function](../definitions/grh_vacuum_fn.md), by the [formula for vacuum matrix coefficients](grh_data_inner_rho_of_vac_elem.md).

Let $`T`$ consist of those $`\gamma\in E^I`$ for which every finite component of the vector $`\alpha^{-1}(\xi_\gamma)_f`$ is integral. The vacuum modulus is zero off $`T`$. On $`T`$ its finite character factor has modulus one. The Weil element $`j=-1/\sqrt{-d}`$ has imaginary part $`1/\sqrt d`$ at each chosen embedding over $`K`$, so the vacuum modulus on $`T`$ equals $`\exp(-\pi u_\gamma^2/\sqrt d)`$.

The points $`N(x_{V_h}^{-1}\gamma)_\infty`$ for $`\gamma\in T`$ are pairwise at distance at least one. For distinct $`\gamma,\delta\in T`$, the nonzero vector $`N(\gamma-\delta)`$ belongs to the [base lattice](../definitions/grh_base_lattice.md) $`L_{V_h}`$. Its finite coordinates are integral since they are the product of $`N\alpha\in\widehat{\mathcal O}_E`$, by the fact that [multiplication by the cyclotomic order makes the finite idele integral](grh_n1_mul_alpha_mem.md), with the integral difference $`\alpha^{-1}(\xi_\gamma-\xi_\delta)_f`$. The signs of $`V_h`$ are all $`1`$, so the [lower bound for the first minimum when all signs agree](grh_one_le_first_minimum.md) and the fact that [the first minimum is at most the length of every nonzero lattice vector](grh_first_minimum_le.md) give the distance bound.

Put $`m=2r\,\#\mathrm{Inf}(E)`$, the real dimension of the archimedean coordinate space, and $`D=Nr+1`$. By the [number of infinite places in the cyclotomic tower](grh_card_infinite_place_e.md) and $`\varphi(N_0)\le N_0`$, we have $`m\le2Nr`$. For $`m>0`$ and $`v\ge0`$, let $`A(v)`$ count the indices $`\gamma\in T`$ with $`u_\gamma\le v`$. Their scaled centers have norm $`Nu_\gamma\le Ne^v`$. The open balls of radius $`1/2`$ about these centers are disjoint and lie in the ball of radius $`Ne^v+1/2`$ about zero. Comparing volumes for every finite subfamily gives $`A(v)\le(1+2Ne^v)^m\le(1+2N)^m e^{mv}`$. Integrating the nonnegative terms gives
```math
\sum_{\gamma\in T}e^{-(m+1)u_\gamma}
=(m+1)\int_0^\infty A(v)e^{-(m+1)v}\,dv
\le (m+1)(1+2N)^m,
```
since the remaining integral is $`\int_0^\infty e^{-v}\,dv=1`$. For $`m=0`$, separation leaves at most one center and its summand is at most $`1`$. Thus the series is summable in every dimension, and $`m+1\le e^m`$ and $`1+2N\le e^{2N}`$ give
```math
\sum_{\gamma\in T}\exp(-(m+1)u_\gamma)\le (1+2N)^m\exp(m)\le\exp((2N+1)m).
```
For any $`u\ge0`$ we have
```math
-\pi u^2/\sqrt d\le \sqrt d\,D^2-(m+1)u.
```
Indeed, $`m+1\le2D`$ and $`\pi\ge2`$, and after these substitutions the difference between the right and left sides is bounded below by $`((u-\sqrt d\,D)^2+u^2)/\sqrt d`$. The summable majorant thus bounds the sum of the moduli of the matrix coefficients by $`\exp(\sqrt d\,D^2+(2N+1)m)`$. Taking square roots bounds $`|[\omega_V(h)v_0](q)|`$ by $`\exp((\sqrt d\,D^2+(2N+1)m)/2)`$.

The resulting pointwise bound for the conjugated vector has exponent at most $`CN^2r+\sqrt d\,D^2/2+(2N+1)m/2`$. Since $`r`$ is a natural number, $`N^2r\le D^2`$. If $`r=0`$, then $`m=0`$. If $`r\ge1`$, then $`(2N+1)m/2\le (2Nr+1)Nr\le2D^2`$. Together with $`d\ge1`$, these inequalities bound the exponent by $`(C+2d+6)D^2`$. The definition of the parameter constant $`c`$ adds to $`C+2d+6`$ only $`N_0`$, an absolute value of the Chowla–Selberg constant, and a sum of absolute values of logarithms. Thus $`(C+2d+6)D^2\le c\,D^2`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L164-L225)

```lean
/-- Conjugates of jets. For V standard of rank n, R ∩ R̄ = ∅ and σ ∈ Aut(ℂ/K), there are |t|² =
1/Ω, c ≠ 0, a norm-one finite adele z and a σ-semilinear L such that: for f in 𝒲_f and
finite g, σ(T_per f) = T_t(Lf) (places permuted) and Lω(g)f = (σΔ(g)/Δ(g))ω(g)Lf;
|Lϱ(αx)ω(g)θ°| ≤ exp(C(N₁n+1)²) everywhere, C = `Parameters.c`; L(Ψ⊗vac) = cω(z)(σΨ⊗vac) for Ψ
Schwartz–Bruhat above R. Here T_a = `Space.jetSeries` a and per = `Parameters.jetScale`.

Known result: Galois action on CM theta functions and on the finite Weil representation. -/
lemma exists_semilinear_isJetConjugate [i : V.IsStd] {R} (hR : Set.IsConjDisjoint R)
  (σ : Gal(ℂ/Parameters.K P)) : ∃ t c z, ∃ L : _ →ₛₗ[(σ : ℂ →+* ℂ)] _, ‖t‖ ^ 2 = (P.bigOmega s)⁻¹ ∧
  c ≠ (0 : ℂ) ∧ (∀ f ∈ V.finitePart, IsJetConjugate σ (placePerm s σ) (P.jetScale s) t f (L f)) ∧
  (∀ᵉ (f ∈ V.finitePart) (g), L (V.ω (1, g) f) = multiplierRatio σ g • V.ω (1, g) (L f)) ∧
  (∀ x g y, ‖L (V.ϱ (finVec x) (V.ω (1, g) (intVacuum V))) y‖ ≤
  exp (P.c * (P.N₁ s * card n + 1) ^ 2)) ∧ ∀ Ψ, IsSchwartzBruhat R Ψ → L (V.name R Ψ V.vacElem) =
  c • V.ω (1, scalarFin n z) (V.name R (σ ∘ Ψ) V.vacElem) := by
  cases i.1
  choose B _ _ W h₀ sp t _ W' ht hJ using P.exists_isJetConjugate_generator.choose_spec s
  let L := (((rename ((placePerm s σ).symm.prodCongr 1)).toLinearMap ∘ₗ V.jetSeries
    (t V σ)).domRestrict V.finitePart).leftInverse ∘ₛₗ .mk (R := ℂ) (σ :=
    σ) ⟨MvPowerSeries.map σ ∘ V.jetSeries (P.jetScale s), by simp⟩ (by simp)
  have key x : L _ = _ := (congrArg _ (hJ V σ x)).trans (leftInverse_apply_of_inj (ker_eq_bot'.2
    (coe_inj.1 <| eq_zero_of_jetSeries_eq_zero ·.2 (by grind [bigOmega_pos, norm_zero]) <|
    (renameEquiv ..).map_eq_zero_iff.1 ·)) ⟨_, rho_finVec_mem_finitePart _ (W' ..)⟩)
  have Wv : intVacuum V ∈ _ := V.finitePart.smul_mem _ (by simp)
  refine have hψ z := ?_; have hϱ := ?_; have h := ?_
        have e x := by simpa [hϱ, Wv, rho_finVec_mem_finitePart]
          using congr(constantCoeff $(h _ (rho_finVec_mem_finitePart x Wv)))
        (semilinear_intertwines_weil (B σ) hR hψ hϱ).elim fun hB ⟨k, o, hk, hω, hn⟩ ↦ ⟨_, k, o,
          V.finitePart.subtype ∘ₛₗ L, ht V σ, (exists_intVacuum_ne_zero.choose_spec <| by
          simpa [·, hk, intVacuum] using e _), h, hω, fun x g y ↦ ?_, hn⟩
  choose n h H using exists_natCast_smul_mem_of_isCompact (P.E s) (Set.toFinite {1,
    B σ • 1}).isCompact (((isLocallyConstant_rho_finVec (W (stdSpace _ Unit))).prodMk
    (isLocallyConstant_rho_finVec (W' (stdSpace ..) σ))).eventually_eq _)
  obtain ⟨⟨x, rfl⟩, e, e'⟩ := (isUnit_natCast_finAdele h).dvd (a := z), by simpa [eq_comm] using H
  have k := e.1 ▸ e'.2 ▸ hJ _ σ (x • 2)
  simp [↓rho_finVec, ← hJ, ← smul_add, smul_comm _ (B σ)] at k ⊢
  grind [eq_zero_of_jetSeries_eq_zero, rho_finVec_mem_finitePart, jetScale_ne_zero,
    Heisenberg.Rep.norm_map, norm_eq_zero]
  any_goals refine fun f h ↦ span_induction ?_ ?_ ?_ ?_ (sp V h) <;> simp +contextual [*,
    -Heisenberg.Rep.mul, rho_finVec, mul_left_comm half, mul_assoc]
  have k :=
    sqrt_le_sqrt (norm_dataInner_le (hB.smul_bijective.2.forall.2 (e · ▸ norm_intVacuum_le σ)))
  grw [c, ← le_add_of_nonneg_right (by positivity)]; set C := Exists.choose _
  simp [*, rep_apply_apply, intVacuum, omega_mem_finitePart, smul_smul, sqrt_mul_self_eq_abs, by
    simpa [WeilData.upsilonU1_hasWeight.norm_map_eq_one,
      funext_iff] using congr(√‖$(multiplierRatio_sq σ g)‖)] at k ⊢
  -- The supremum of the unit vacuum `ω g vacElem`.
  set g := (_, g * _); clear * - k
  let T := {γ | ∀ i, WeilData.α⁻¹.1 * ((V.move g).vecAtPoint γ i).2 ∈ Ô _}
  choose hs hl using tsum_le_of_separated (I := T) one_pos (Nat.cast_nonneg _)
    (fun γ δ _ ↦ (one_le_firstMinimum).trans (map_sub (V.move g).archCoords .. ▸ firstMinimum_le (by
    simpa [WeilData.α, baseLattice, ↓← nsmul_eq_mul, mul_sub] using fun i ↦ mul_mem P.N₁_mul_α_mem
      (sub_mem (γ.2 i) (δ.2 i))) (by simpa [-nsmul_eq_mul, ne, sub_ne_zero, coe_inj]))) (fun _ ↦
    one_le_exp (norm_nonneg _)) (by grw [map_nsmul, norm_nsmul_le, lt_add_one ‖archCoords _ ·‖,
    add_one_le_exp]) (lt_add_one _) (by simpa using add_one_le_exp _)
  set D : ℝ := Nat.cast _ + 1
  grw [k, ← θ_ϱ, norm_eq_sqrt_real_inner, Complex.inner, Complex.re_le_norm,
    (hasSum_dataInner ..).norm_le_of_bounded ((hasSum_extend_zero val_injective).2
    (hs.hasSum.mul_left (√P.d * D ^ 2).exp)) fun γ ↦ ?_, hl, add_comm, add_one_le_exp]
  simp [← exp_nat_mul, ← exp_half, ← exp_add, field]
  grw [← numInfPlaces, card_infinitePlace_E, Nat.totient_le, sqrt_le_self_iff.2 (mod_cast by lia),
    ← sub_nonneg]
  cases card n <;> rify <;> ring_nf <;> bound
  by_cases γ ∈ T <;> simp_all [T, -Heisenberg.Rep.mul, ϱ_swap _ _ (y + _),
    vacuumFn, -Complex.ofReal_exp, ← exp_mul, WeilData.j, dataInner_omega_left, ω_ϱ,
    rep_apply_apply, ← move_vecAtPoint, ← sum_prod_type_right',
    ← exp_add, ← Finset.mul_sum, extend_val_apply, sqrt_div_self]
  field [pos]
  erw [← (archCoords _ γ).norm_sq_eq]; nlinarith [two_le_pi,
    sq_nonneg (‖(V.move g).archCoords γ‖ - √P.d * D)]
```
