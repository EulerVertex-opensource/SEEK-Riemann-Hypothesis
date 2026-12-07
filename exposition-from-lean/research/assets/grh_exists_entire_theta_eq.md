---
type: lemma
title: "Realization of entire theta functions with vacuum orthogonality data"
status: draft
source:
  kind: note
depends_on: [grh_eq_zero_of_real_vec, grh_data_inner_vac_elem_vac_elem, grh_entire_theta_translate_finite_image, grh_differentiable_entire_theta, grh_semichar_finite_image, grh_fin_heis_op_vac_elem, grh_theta_shift_theta_shift, grh_mem_std_lattice_iff_psi0, grh_fin_heis_op_comm, grh_theta_space_le_of_theta_shift_mem, grh_rho_fin_vec_mem_finite_part, grh_vac_elem_mem_finite_part, grh_sum_shift_mul_shift, grh_proj_real_of_mem_finite_part, grh_continuous_psi0, grh_exists_has_fund_domain_to_adele]
uses_definitions: [grh_std_lattice_2, grh_normalized_shift, grh_real_image, grh_space_finite_part, grh_entire_theta, grh_vacuum_expansion, grh_vac_elem, grh_class_lattice, grh_frame_torsion_class, grh_frame_coords, grh_lattice_form_2, grh_theta_shift, grh_theta_space, grh_canonical_multiplier, grh_is_appell_humbert, grh_is_pos_riemann, grh_real_complex_form_dual_lattice, grh_fin_heis_op, grh_weil_data, grh_trace_one, grh_space_2, grh_std_form_2, grh_riemann_form, grh_fin_vec_2, grh_raw_theta, grh_real_vec_2, grh_data_inner, grh_real_vectors, grh_semichar, grh_std_lattice_psi0, grh_af, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_entireTheta_eq"
  module: "Lib.Weil.Construction.FockThetaFunctions"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FockThetaFunctions.lean"
  lines: "64-112"
  statement_hash: "1c3466d92d90"
  proof_hash: "9bb345a3b7fe"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_\sigma:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\sigma`$, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`j`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the corresponding Weil element and finite idele, and let $`\tau_{\mathcal W}=(1-j^{-1})/2`$ be the [trace-one element](../definitions/grh_trace_one.md). Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and put $`X=\mathbb C^{V_E^\infty\times n}`$. Let $`b:X\to X`$ be continuous and complex-linear, with $`(bu)_{\sigma,i}=\overline{\Phi_\sigma(\tau_{\mathcal W})}u_{\sigma,i}`$ for every $`u,\sigma,i`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,\varepsilon)`$, with matrix $`J`$ and adelic point $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$, where $`J_{\mathbb A}`$ is the diagonal adelic image of $`J`$ and $`J_{\varepsilon,\mathbb A}`$ is the [standard adelic sign form](../definitions/grh_std_form_2.md). Let $`B`$ be a continuous form on $`X`$ that is real-linear in its first variable and complex-linear in its second, and assume $`B(l,z)=\sum_{\sigma,i}\overline{l_{\sigma,i}}z_{\sigma,i}`$ for all $`l,z\in X`$. Assume $`V`$ is standard, so $`\varepsilon_i=1`$ for every $`i`$ and $`x=1`$.

Let $`d\in E`$ have diagonal finite adelic image in $`\widehat{\mathcal O}_E`$, the ring of finite adeles integral at every finite place. Let $`N\in\mathbb N`$ satisfy $`N\ne0`$ and $`d\bar d=N`$ in $`E`$. Write $`c_\sigma=(2\pi\mathrm{Im}\Phi_\sigma(j))^{1/2}`$ and define $`r(\gamma)_{\sigma,i}=c_\sigma\Phi_\sigma(\gamma_i)`$ and $`q(\gamma)_i=\alpha^{-1}\gamma_i`$ for $`\gamma\in E^n`$, using the diagonal finite adelic embedding in $`q`$. Let $`E_B(u,v)=\mathrm{Im}(B(u,v)-B(v,u))/(2\pi)`$ be the [Riemann form](../definitions/grh_riemann_form.md) of $`B`$ and set $`\chi(a)=\exp(\pi\mathrm i E_B(ba,a))`$. Suppose $`S:X\to\mathbb C`$ is entire and, for every $`\gamma\in E^n`$ with $`q(\gamma)\in\widehat{\mathcal O}_E^{\,n}`$, its normalized shift by $`a=-r(\bar d\gamma)`$ fixes $`S`$. In other words, for each such $`\gamma`$ and every $`z\in X`$,

```math
\chi(a)^{-1}\exp\bigl(-B(a,z)-B(a,a)/2\bigr)S(z+a)=S(z).
```

Write $`\varphi^\circ_V`$ for the [vacuum](../definitions/grh_vac_elem.md), and for $`t\in\mathbb A_{E,f}^n`$ let $`P_t=\varrho_V(\lambda_f(t))`$, where $`\lambda_f(t)_i=(0,\alpha t_i)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). Then there exists $`F\in\mathcal W_f(V)\subseteq\mathcal S(V)`$ with $`\theta^{\mathrm{ent}}_F=S`$. Here the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$ is the complex span of the finite Heisenberg translates of $`\varphi^\circ_V`$ with their semicharacter factors, and $`\theta^{\mathrm{ent}}_F(z)=\exp(\sum_{\sigma,i}|z_{\sigma,i}|^2/2)\,\theta^{\mathrm{raw}}_V(\varrho_V(\lambda_\infty(z))F)`$ is the [entire theta function](../definitions/grh_entire_theta.md), where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md) and the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty(z)`$ has infinite coordinates $`c_\sigma^{-1}z_{\sigma,i}`$ and finite part zero. For this $`F`$ there also exist a finite nonempty index set $`Q`$, a family $`(t_s)_{s\in Q}`$ in $`\mathbb A_{E,f}^n`$, and an integer $`m\in\mathbb N`$ such that $`dt_s\in\widehat{\mathcal O}_E^{\,n}`$ for every $`s`$, $`|Q|=N^{2|V_E^\infty\times n|}`$, and for every complex-linear functional $`\ell:\mathcal S(V)\to\mathbb C`$,

```math
\sum_{s\in Q} \bigl(m\,\ell(P_{t_s}\varphi^\circ_V)\bigr) P_{-t_s}F
=\bigl(|Q|\,\ell(F)\bigr)\varphi^\circ_V.
```

The family is indexed by $`Q`$ and may have repeated entries. The linear functionals in the identity are arbitrary complex-linear maps.

## Proof

Set $`M=\widehat{\mathcal O}_E^{\,n}`$, the [standard lattice](../definitions/grh_std_lattice_2.md). Write $`T(F)=\theta^{\mathrm{ent}}_F`$ and let $`\mathrm{sh}^B_a`$ be the [twisted translation](../definitions/grh_theta_shift.md)

```math
(\mathrm{sh}^B_a f)(z)=\exp\bigl(-B(a,z)-B(a,a)/2\bigr)f(z+a).
```

The theta functional is complex-linear, and the Gaussian by which $`\theta^{\mathrm{ent}}`$ divides is everywhere nonzero, so $`T`$ is complex-linear. If $`T(F)=0`$, the theta evaluations of $`F`$ on all pure archimedean vectors $`\lambda_\infty(z)`$ vanish. The [vanishing of a Weil-model vector from its archimedean theta evaluations](grh_eq_zero_of_real_vec.md) gives $`F=0`$, so $`T`$ is injective. Also $`\varphi^\circ_V\ne0`$ by the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md), which gives $`\langle \varphi^\circ_V,\varphi^\circ_V\rangle_V=1`$ for the [sesquilinear form](../definitions/grh_data_inner.md) $`\langle\cdot,\cdot\rangle_V`$. Thus $`v=T(\varphi^\circ_V)`$ is nonzero.

Consider the additive subgroup

```math
L=\{-r(\bar d\gamma):\gamma\in E^n,\ q(\gamma)\in M\}\subseteq X.
```

This is the [class lattice](../definitions/grh_class_lattice.md) $`\Lambda_{Q_0}(\alpha I_n,0)`$ with finite frame $`\alpha I_n`$, zero adelic torsion subgroup, and real-linear coordinate isomorphism $`Q_0`$ from $`(\mathbb C^{V_E^\infty})^n`$, the space of [complex vectors indexed by infinite places](../definitions/grh_real_vectors.md), to $`X`$ given by $`(Q_0 h)_{\sigma,i}=-c_\sigma\Phi_\sigma(\bar d)h_{i,\sigma}`$. Indeed the [frame coordinates](../definitions/grh_frame_coords.md) $`(\alpha I_n)^{-1}\gamma`$ for this frame equal $`q(\gamma)`$, and the vanishing criterion for torsion classes says that the torsion class is zero precisely when $`q(\gamma)\in M`$. Applying $`Q_0`$ to the coordinatewise CM embedding gives $`-r(\bar d\gamma)`$. The scalars defining $`Q_0`$ are nonzero because $`c_\sigma>0`$ and $`d\bar d=N\ne0`$, so $`Q_0`$ is a continuous real-linear isomorphism with continuous inverse.

We verify that $`L=\Lambda_{Q_0}(\alpha I_n,0)`$ is a discrete full-rank lattice in $`X`$. Since $`E`$ is a CM number field, it is totally complex and the chosen embeddings $`\Phi_\sigma`$ induce its infinite places. Let $`\iota:E\to\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md), with infinite component $`\Phi_\infty(a)=(\Phi_\sigma(a))_{\sigma\in V_E^\infty}`$ and canonical finite component $`\iota_f(a)`$, and let $`\iota^n:E^n\to\mathbb A_E^n`$ and $`\Phi_\infty^n:E^n\to(\mathbb C^{V_E^\infty})^n`$ act coordinatewise. By [a volume-one fundamental domain for a totally complex number field in its adeles](grh_exists_has_fund_domain_to_adele.md), there exists $`R>0`$ such that $`C_R=\{z\in\mathbb C^{V_E^\infty}:\max_\sigma|z_\sigma|\le R\}\times\widehat{\mathcal O}_E`$ is compact and contains a measurable set $`D`$ of product volume $`1`$ such that every $`x\in\mathbb A_E`$ admits a unique $`a\in E`$ with $`\iota(a)+x\in D`$. In particular, $`\widehat{\mathcal O}_E`$ is compact as the continuous projection of $`C_R`$ onto $`\mathbb A_{E,f}`$. Passing to the $`n`$-fold product in $`\mathbb A_E^n`$ with its product Haar measure $`\mu`$, the set $`C_R^n`$ is compact and contains the measurable set $`D^n`$ with $`\mu(D^n)=1`$, whose translates $`\iota^n(\gamma)+D^n`$ ($`\gamma\in E^n`$) are pairwise disjoint by uniqueness in each coordinate.

To see that $`L`$ is discrete, let $`K\subseteq X`$ be any compact set. The map $`\Psi:X\times\mathbb A_{E,f}^n\to\mathbb A_E^n`$ given by $`\Psi(v,u)_i=(Q_0^{-1}(v)_i,\alpha u_i)`$ is continuous, so $`C=\Psi(K\times\widehat{\mathcal O}_E^{\,n})`$ is compact. If $`x\in L\cap K`$, pick $`\gamma\in E^n`$ with $`q(\gamma)\in M`$ and $`x=Q_0(\Phi_\infty^n(\gamma))`$; then $`Q_0^{-1}(x)=\Phi_\infty^n(\gamma)`$ and $`\alpha q(\gamma)_i=\iota_f(\gamma_i)`$, so $`\iota^n(\gamma)=\Psi(x,q(\gamma))\in C`$. Set $`Y_K=\{\gamma\in E^n:\iota^n(\gamma)\in C\}`$. For every $`\gamma\in Y_K`$, the translate $`\iota^n(\gamma)+D^n`$ is a measurable subset of the compact set $`C+C_R^n`$, and it satisfies $`\mu(\iota^n(\gamma)+D^n)=\mu(D^n)=1`$ by translation invariance of $`\mu`$. Because these translates are pairwise disjoint and the Haar measure $`\mu`$ on the locally compact group $`\mathbb A_E^n`$ is finite on compact sets, every finite subset $`A\subseteq Y_K`$ satisfies $`|A|=\sum_{\gamma\in A}\mu(\iota^n(\gamma)+D^n)\le\mu(C+C_R^n)<\infty`$, so $`Y_K`$ is finite. Hence $`L\cap K\subseteq Q_0(\Phi_\infty^n(Y_K))`$ is finite. Taking $`K`$ to be the closed unit ball around $`0`$ in $`X`$ and removing the finitely many nonzero points of $`L\cap K`$ from the open unit ball produces an open neighborhood of $`0`$ meeting $`L`$ only at $`0`$. Since $`L`$ is an additive subgroup of $`X`$, it is discrete.

To see that $`L`$ has full rank in $`X`$, we first check that $`\Phi_\infty(E)`$ is dense in $`\mathbb C^{V_E^\infty}`$. For any $`z\in\mathbb C^{V_E^\infty}`$ and any integer $`k\ge1`$, applying the fundamental domain property to $`(-kz,0)\in\mathbb A_E`$ gives $`a_k\in E`$ with $`\iota(a_k)+(-kz,0)\in D\subseteq C_R`$, so $`\max_\sigma|\Phi_\sigma(a_k)-kz_\sigma|\le R`$ and therefore $`\max_\sigma|\Phi_\sigma(a_k/k)-z_\sigma|\le R/k`$. Letting $`k\to\infty`$ gives density of $`\Phi_\infty(E)`$ in $`\mathbb C^{V_E^\infty}`$. Hence $`\Phi_\infty^n(E^n)`$ is dense in $`(\mathbb C^{V_E^\infty})^n`$, and $`Q_0(\Phi_\infty^n(E^n))`$ is dense in $`X`$. Next, for any $`\gamma\in E^n`$, each coordinate $`q(\gamma)_i\in\mathbb A_{E,f}`$ is integral at all but finitely many finite places $`w`$; since $`n`$ is finite, multiplying by a suitable product of powers of the rational primes underlying the finitely many remaining places yields an integer $`k\ge1`$ such that $`q(k\gamma)=kq(\gamma)\in M`$. Thus $`k\,Q_0(\Phi_\infty^n(\gamma))=Q_0(\Phi_\infty^n(k\gamma))\in L`$, whence $`Q_0(\Phi_\infty^n(\gamma))\in\mathrm{span}_{\mathbb R}(L)`$. Because $`\mathrm{span}_{\mathbb R}(L)`$ is a subspace of the finite-dimensional real vector space $`X`$, it is closed; containing the dense subset $`Q_0(\Phi_\infty^n(E^n))`$, it equals $`X`$. Therefore $`L`$ is a discrete $`\mathbb Z`$-submodule spanning $`X`$ over $`\mathbb R`$, that is, a full-rank lattice in $`X`$.

Let $`\mathcal T=\Theta_L(B,\chi)`$ be the [theta space](../definitions/grh_theta_space.md). By the description of theta functions as fixed points of normalized translations, membership means being entire and satisfying $`\mathrm{sh}^B_\lambda f=\chi(\lambda)f`$ for every $`\lambda\in L`$. The hypotheses on $`S`$ give $`S\in\mathcal T`$. The vacuum [lies in the finite part](grh_vac_elem_mem_finite_part.md), so [the real vacuum projection fixes it](grh_proj_real_of_mem_finite_part.md). Since the signs are all $`1`$, the [entireness of the normalized theta function of a real vacuum vector](grh_differentiable_entire_theta.md) gives that $`v`$ is entire.

For $`t\in\mathbb A_{E,f}^n`$, write $`\mathrm{sc}(t)`$ for the [semicharacter](../definitions/grh_semichar.md) and $`\varrho_f(t)=\mathrm{sc}(t)P_t`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md). The [finite adelic translation formula for the entire theta function](grh_entire_theta_translate_finite_image.md) and the [product formula for the semicharacter](grh_semichar_finite_image.md) state that for every $`\gamma\in E^n`$ and $`G\in\mathcal S(V)`$,

```math
T(P_{q(\gamma)}G)=\mathrm{sh}^B_{-r(\gamma)}T(G),
\qquad
\mathrm{sc}(q(\gamma))=\chi(-r(\gamma))^{-1}.
```

Since conjugation commutes with the diagonal embedding and preserves $`\widehat{\mathcal O}_E`$, $`\bar d`$ is integral at the finite places, so the subgroup $`M`$ contains $`q(\bar d\gamma)=\bar d q(\gamma)`$ whenever it contains $`q(\gamma)`$. For such a $`\gamma`$, [the standard lattice fixes the vacuum](grh_fin_heis_op_vac_elem.md), so $`\varrho_f(q(\bar d\gamma))\varphi^\circ_V=\varphi^\circ_V`$. Applying $`T`$ and the two identities proves $`\mathrm{sh}^B_\lambda v=\chi(\lambda)v`$ for $`\lambda=-r(\bar d\gamma)`$. Hence $`v\in\mathcal T`$.

The form $`B`$ is Hermitian, so its real part is symmetric, and $`|\chi(a)|=1`$ because $`E_B(ba,a)`$ is real. Substitution in the formula for $`\mathrm{sh}^B`$ gives, for $`u,u'\in X`$,

```math
\mathrm{sh}^B_u\mathrm{sh}^B_{u'}=\exp(\pi i E_B(u,u'))\mathrm{sh}^B_{u+u'}.
```

Indeed the extra exponent on the left is $`(B(u,u')-B(u',u))/2=\pi i E_B(u,u')`$. Apply this identity to $`v`$ with $`u,u'\in L`$. Since $`v\ne0`$, cancellation gives $`\chi(u+u')=\chi(u)\chi(u')\exp(\pi i E_B(u',u))`$. This proves that $`(B,\chi)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`L`$. The two orders of $`u,u'`$ in this relation give $`\exp(2\pi i E_B(u,u'))=1`$, so $`E_B(u,u')\in\mathbb Z`$ for $`u,u'\in L`$. Also $`\mathrm{Re}B(u,u)=\sum_{\sigma,i}|u_{\sigma,i}|^2>0`$ for $`u\ne0`$, so the positivity criterion for the Riemann form supplies positivity.

Let $`L^\perp=\{a\in X:E_B(a,\lambda)\in\mathbb Z\text{ for every }\lambda\in L\}`$ be the [dual lattice](../definitions/grh_real_complex_form_dual_lattice.md). We have $`L\subseteq L^\perp`$. By the [positivity](../definitions/grh_is_pos_riemann.md) of $`E_B`$ just established, $`E_B`$ is nondegenerate (if $`E_B(u,v)=0`$ for all $`v\in X`$, taking $`v=iu`$ yields $`u=0`$). Since $`L`$ is a full-rank lattice in $`X`$, any $`\mathbb Z`$-basis of $`L`$ is an $`\mathbb R`$-basis of $`X`$, and its dual $`\mathbb R`$-basis with respect to the nondegenerate form $`E_B`$ is a $`\mathbb Z`$-basis of $`L^\perp`$; hence $`L^\perp`$ is a full-rank lattice in $`X`$. Because $`L\subseteq L^\perp`$ are both full-rank lattices in $`X`$, they are free $`\mathbb Z`$-modules of the same finite rank, so the quotient $`L^\perp/L`$ is finite and its order $`K=[L^\perp:L]`$ is a nonzero natural number satisfying $`KL^\perp\subseteq L`$. For each $`a\in L^\perp`$ choose $`y\in E^n`$ with $`Ka=-r(\bar d y)`$ and $`q(y)\in M`$, and put $`\gamma_a=(\bar d/K)y`$. The coordinate formula for $`r`$ gives $`a=-r(\gamma_a)`$, since every embedding sends $`K`$ to the same nonzero integer. Set $`t_a=q(\gamma_a)`$.

To show $`dt_a\in M`$, first fix $`y\in E^n`$ with $`q(y)\in M`$, and put $`u=q(\bar d y)`$ and $`\lambda=-r(\bar d y)\in L`$. Then $`\varrho_f(u) \varphi^\circ_V=\varphi^\circ_V`$. The translation identity gives $`T(\varrho_f(t_a)\varphi^\circ_V)=\mathrm{sc}(t_a)\mathrm{sh}^B_a v`$, which lies in $`\mathcal T`$ because a twisted translate of a theta function by a vector of the dual lattice is again in $`\mathcal T`$. Applying $`T`$ to $`\varrho_f(u) \varrho_f(t_a)\varphi^\circ_V`$ therefore gives $`\mathrm{sc}(u)\mathrm{sh}^B_\lambda T(\varrho_f(t_a)\varphi^\circ_V)=T(\varrho_f(t_a)\varphi^\circ_V)`$, since $`\mathrm{sc}(u)=\chi(\lambda)^{-1}`$. We also have $`T(\varrho_f(t_a)\varrho_f(u) \varphi^\circ_V)=T(\varrho_f(t_a)\varphi^\circ_V)`$. The function $`T(\varrho_f(t_a)\varphi^\circ_V)`$ is nonzero. The factor $`\mathrm{sc}(t_a)`$ is nonzero by the nonvanishing of the semicharacter, and $`\mathrm{sh}^B_a`$ is invertible with inverse $`\mathrm{sh}^B_{-a}`$ by the shift composition law and $`\mathrm{sh}^B_0=1`$. Now the [commutation relation for finite Heisenberg operators](grh_fin_heis_op_comm.md) identifies the scalar between the two orders as $`\psi_0(\sum_i\overline{u_i}(t_a)_i)`$, where $`\psi_0`$ is the [character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md). Cancelling gives

```math
\psi_0\left(\sum_{i\in n}\overline{q(y)_i}\,d(t_a)_i\right)=1,
```

because $`u=\bar d q(y)`$ and finite adelic conjugation commutes with the diagonal embedding. By the density of the finite adelic image and the openness of the standard lattice, the vectors $`q(y)`$ that lie in $`M`$ are dense in $`M`$. The character on the left is continuous as a function of $`q(y)`$ by the [continuity](grh_continuous_psi0.md) of $`\psi_0`$ and continuity of conjugation and the ring operations. The equality thus holds with every vector of $`M`$ in place of $`q(y)`$. The [self-duality of the standard lattice](grh_mem_std_lattice_iff_psi0.md) gives $`dt_a\in M`$.

Let $`W=T(\mathcal W_f(V))`$. For each $`a\in L^\perp`$, the vector $`P_{t_a}\varphi^\circ_V`$ belongs to $`\mathcal W_f(V)`$ because [Heisenberg operators at finite adelic vectors preserve the finite part](grh_rho_fin_vec_mem_finite_part.md). Its image under $`T`$ is $`\mathrm{sh}^B_a v`$. The [spanning of the theta space by dual-lattice translates of a nonzero theta function](grh_theta_space_le_of_theta_shift_mem.md), applied to the nonzero $`v\in\mathcal T`$ and the subspace $`W`$, gives $`\mathcal T\subseteq W`$. Since $`S\in\mathcal T`$, choose $`F\in\mathcal W_f(V)`$ with $`T(F)=S`$.

For each $`a\in L^\perp`$, the vector $`d\gamma_a`$ satisfies $`q(d\gamma_a)=dt_a\in M`$. It follows from $`\bar d d=N`$ that

```math
Na=-r(\bar d(d\gamma_a))\in L.
```

Thus $`NL^\perp\subseteq L`$. Set $`Q=L^\perp/NL^\perp`$. The full-rank lattice $`L^\perp`$ has a $`\mathbb Z`$-basis of size $`2|V_E^\infty\times n|`$, the real dimension of $`X`$. In this basis $`Q`$ is a product of that many copies of $`\mathbb Z/N\mathbb Z`$, which gives the index $`[L^\perp:NL^\perp]=N^{2|V_E^\infty\times n|}`$. In particular $`Q`$ is finite and nonempty, including when the dimension is zero. Choose a representative $`a_s\in L^\perp`$ for each $`s\in Q`$ and take $`t_s=t_{a_s}`$. For each $`a\in L^\perp`$, the permutation $`s\mapsto s+[a]`$ satisfies $`a+a_s-a_{s+[a]}\in NL^\perp\subseteq L`$. This is the compatibility of representatives required by the [Schur orthogonality for a translation-invariant family of theta shifts](grh_sum_shift_mul_shift.md).

Apply that identity with its first theta function equal to $`v`$ and its second equal to $`T(F)=S`$, and let $`m`$ be the natural square root of the relative index $`[L^\perp:L]`$ appearing there. For every $`z,z'\in X`$ it gives

```math
m\sum_{s\in Q} (\mathrm{sh}^B_{-a_s}T(F))(z)(\mathrm{sh}^B_{a_s}v)(z')
=|Q|\,v(z)T(F)(z').
```

The translation identity identifies $`\mathrm{sh}^B_{a_s}v`$ with $`T(P_{t_s}\varphi^\circ_V)`$. Applying it to $`-\gamma_{a_s}`$ identifies $`\mathrm{sh}^B_{-a_s}T(F)`$ with $`T(P_{-t_s}F)`$ because both $`q`$ and $`r`$ preserve negation. For fixed $`z`$, the displayed equation for every $`z'`$ is an equality of two images under $`T`$. Its linearity and injectivity give

```math
m\sum_{s\in Q} T(P_{-t_s}F)(z)P_{t_s}\varphi^\circ_V=|Q|\,v(z)F.
```

Apply any complex-linear functional $`\ell`$ to this vector equality. The resulting scalar equality for every $`z`$ says that the image under $`T`$ of $`\sum_{s\in Q}(m\ell(P_{t_s}\varphi^\circ_V))P_{-t_s}F`$ is the image of $`(|Q|\ell(F))\varphi^\circ_V`$. Injectivity of $`T`$ gives the desired identity. The integrality of every $`dt_s`$, the nonemptiness of $`Q`$, and its cardinality supply the remaining conditions of a [vacuum expansion](../definitions/grh_vacuum_expansion.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FockThetaFunctions.lean#L64-L112)

```lean
/-- Let V be standard, d in E integral, d d̄ = N ≠ 0. An entire S fixed by the normalised
translations by −`realImage`(d̄γ), for all γ with α⁻¹γ integral, is Θ_F for some F in 𝒲_f that
has orthogonality data `Space.VacuumExpansion` for d, N. -/
lemma Space.exists_entireTheta_eq {d : E} (hd : ↑d ∈ Ô E) {N : ℕ} (h0 : N ≠ 0) (hN : d * star d =
  N) {S} (hS : Differentiable ℂ S) (h : ∀ γ, finiteImage γ ∈ stdLattice .. →
  normalizedShift B b (-realImage (star d • γ)) S = S) :
  ∃ F ∈ V.finitePart, entireTheta F = S ∧ Nonempty (V.VacuumExpansion d N F) := by
  let T : _ →ₗ[ℂ] _ := ⟨⟨V.entireTheta, by simp⟩, by simp⟩
  have inj := Function.Injective.of_ker T (by simp_all [T, eq_zero_of_realVec])
  have : T V.vacElem ≠ 0 := by grind [V.dataInner_vacElem_vacElem, T.map_zero]
  let L := classLattice (.scalar n α) ⊥ (.symm (.curry ..) ≪≫ₗ .funCongrLeft ℝ ℂ (.prodComm ..) ≪≫ₗ
    (by simp [Pi.isUnit_iff]; grind [Nat.cast_ne_zero] : IsUnit (-realImage fun _ ↦
    star d)).unit.mulLeftLinearEquiv ℝ _).toContinuousLinearEquiv
  have hL {x} : x ∈ L ↔ ∃ γ, finiteImage γ ∈ stdLattice .. ∧ -realImage (star d • γ) = x :=
    exists_congr (by simp [frameTorsionClass, frameCoords, mem_stdLattice, ← map_inv, mul_comm])
  change LatticeForm L at B
  have U γ f : T _ = B.thetaShift _ (T f) := entireTheta_translate_finiteImage γ V hB f
  have hv : T V.vacElem ∈ B.thetaSpace (canonicalMultiplier B b) :=
    mem_thetaSpace_iff_normalizedShift.2 ⟨differentiable_entireTheta i.1 (by simp), by
    simpa [normalizedShift, ← U, ← semichar_finiteImage, *, -funext_iff] using
      fun x ↦ congrArg T ∘ finHeisOp_vacElem ∘ smul_mem_stdLattice (star_mem_Ô hd)⟩
  let ⟨H, _⟩ : IsAppellHumbert B (canonicalMultiplier B b) ∧ IsPosRiemann B :=
    ⟨⟨by simp [hB, mul_comm], by simp [canonicalMultiplier],
    fun x _ y _ ↦ by simpa [smul_left_inj, riemannForm_swap x, thetaShift_of_mem hv, *, -hL,
    add_mem, smul_smul, exp_neg, mul_comm] using (@thetaShift_thetaShift _ _ ⊥ 1 (T V.vacElem) B
    (by simp [isAppellHumbert_iff, mul_comm, hB, -funext_iff]) x y).symm⟩, isPosRiemann_of_re_pos
    (by simp [← normSq_apply, normSq_nonneg, Finset.sum_pos_iff_of_nonneg, *])⟩
  choose γ e using fun a : B.dualLattice ↦ (H.exists_nsmul_mem_of_mem_dualLattice.elim fun M e ↦
    (hL.1 (e.2 _ a.2)).imp' ((star d / M) • ·) (by clear * - e; simp_all) : ∃ γ, -realImage γ = a)
  have k a : d • finiteImage (γ a) ∈ _ :=
    mem_stdLattice_iff_psi₀.2 (denseRange_finiteImage.induction_on · (isClosed_imp
    isOpen_stdLattice (isClosed_eq (by fun_prop) (by fun_prop))) fun y s ↦ by
    simpa [*, smul_left_inj, canonicalMultiplier, ← algebraMap_smul (𝔸f E), -dotProduct]
      using (by simpa only [finHeisOp, _root_.smul_apply, @map_smul _ ℂ, U, e, hL.2 ⟨y, s, rfl⟩,
      smul_smul, thetaShift_of_mem hv, thetaShift_of_mem (thetaShift_mem_of_dual a.2 hv),
      H.thetaShift_thetaShift] using congr(B.thetaShift (-a) (T $(V.finHeisOp_comm
      (finiteImage (γ a)) (finiteImage (star d • y)) V.vacElem))).symm :))
  obtain ⟨⟨F, hF, rfl⟩, c⟩ := thetaSpace_le_of_thetaShift_mem hv ‹_› (.map ..) (⟨_,
    rho_finVec_mem_finitePart _ vacElem_mem_finitePart,
    e ⟨·, ·⟩ ▸ U ..⟩) (mem_thetaSpace_iff_normalizedShift.2 ⟨hS, by simpa [hL, -funext_iff]⟩),
    index_range_nsmul B.dualLattice N
  let R := (@nsmulAddMonoidHom B.dualLattice _ N).range
  have := fintypeOfIndexNeZero (c ▸ pow_ne_zero _ h0)
  exact ⟨F, hF, rfl, _ ⧸ R, _, _, (k ·.out), by
    simpa [ZLattice.rank ℝ, index, mul_comm] using c, fun ℓ ↦ inj (by
    simp [-finiteImage, mul_right_comm _ (ℓ _)]
    simpa only [← smul_eq_mul, ← map_smul, ← map_sum] using
      fun z ↦ congr(ℓ $(inj (by simpa [-finiteImage, ← map_neg, U, ← e, Pi.neg_def, neg_div',
      mul_assoc] using (sum_shift_mul_shift (_ ⧸ R) (·.out) (⟨.addLeft ·,
      fun _ ↦ (QuotientAddGroup.eq_iff_sub_mem.1 (by simp) : _ ∈ R).elim fun a h ↦
      h ▸ hL.2 ⟨d • γ a, by simp [k, -finiteImage, ← e a, smul_smul, mul_comm _ d, hN]⟩⟩) ⟨_,
      hv⟩ ⟨T F, by simpa [mem_thetaSpace_iff_normalizedShift, *, -funext_iff]⟩ z)))))⟩
```
