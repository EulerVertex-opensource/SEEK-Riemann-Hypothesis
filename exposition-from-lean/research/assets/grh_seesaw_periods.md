---
type: lemma
title: "See-saw proportionality for weighted periods of theta lifts"
status: draft
source:
  kind: note
depends_on: [grh_form_mem_rapid_functions, grh_is_arrow_mod_datum, grh_coe_form_lift, grh_lift_mul_right, grh_pair_weil_integrated, grh_theta_kernel_moderate_growth, grh_exists_lift_eq_real_conv, grh_dense_range_poly_vector, grh_space_one_le_height, grh_adelic_cutoff_finite_volume_level, grh_integrable_theta_mul]
uses_definitions: [grh_weil_data, grh_is_edge_family, grh_period_pairing, grh_mod_lift, grh_mod_kernel, grh_mod_descent, grh_pair_theta_ker, grh_space_quot_measure, grh_pair_weil, grh_integrated, grh_poly_vector, grh_mod_datum, grh_space_form, grh_aut_char, grh_modulus_2, grh_has_weight, grh_is_edge_2, grh_space_hom, grh_pair_fock, grh_real_pair_weil, grh_theta_kernel, grh_theta_kernel_swap, grh_space_lift, grh_form_lift, grh_is_arrow, grh_moderate_weight, grh_space_height, grh_rapid_functions, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "seesaw_periods"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "148-182"
  statement_hash: "7cf8dad41298"
  proof_hash: "6b56e15410ba"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m,n',m'`$ be finite index sets with sign vectors $`s,t,s',t'`$ valued in $`\mathbb Z^\times`$. Let $`S,T,S',T'`$ be the corresponding Hermitian spaces with adelic frames, of types $`(n,s),(m,t),(n',s'),(m',t')`$, respectively. For such a space $`V`$, write $`G_V=G_{V,\infty}\times G_{V,f}`$ for its adelic unitary group and $`\mu_V`$ for the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_V`$. At each infinite place the group is the complex unitary group of the diagonal sign matrix. At the finite places the adelic group is the unitary group of the identity matrix. Write $`\widehat q=(q,1)`$ for an archimedean point embedded in the adelic group.

Write $`\mathcal A(V,e)`$ for the space of [forms of type](../definitions/grh_space_form.md) $`e`$: the bounded continuous complex functions on $`G_V`$ that are left invariant under the rational subgroup in the given frame, right invariant under some open subgroup of $`G_{V,f}`$, and fixed by right convolution with $`e`$ if $`e`$ is integrable. A moderate weight $`w`$ from $`A`$ to $`B`$ consists of a continuous function $`w_0:G_A\to\mathbb C`$ and a continuous map $`j_w:G_A\to G_B`$ with $`|w_0(z)|\le C\mathrm{ht}_A(z)^b`$ for some $`C\in\mathbb R`$ and $`b\in\mathbb N`$, and $`\mathrm{ht}_B(j_w(z))\le C'\mathrm{ht}_A(z)`$ for some $`C'\in\mathbb R`$, in both cases for every $`z\in G_A`$. For the form types below, the bilinear period is

```math
\mathrm{Per}_{w,q}(F,U)=\int_{G_A}w_0(z)F(z)U(j_w(z)\widehat q)\,d\mu_A(z),\qquad q\in G_{B,\infty}.
```

Let $`J`$ be an arbitrary index set. For each $`o\in J`$, let $`X_o,Y_o`$ be sets, $`W_o\subseteq Y_o`$ a finite subset, $`u_o:Y_o\to\mathbb C`$, and $`\iota_o:Y_o\to X_o`$. Let $`c:J\to\mathbb C`$. Suppose $`\Lambda_o:(X_o\to\mathbb C)\to\mathbb C`$ satisfies

```math
\Lambda_o(F)=\sum_{z\in W_o}u_o(z)F(\iota_o(z))\qquad(o\in J,\ F:X_o\to\mathbb C).
```

For each $`o`$, let $`a_o,a'_o`$ each assign to every finite index set an automorphic character in $`\widehat{[U(1)]}`$, a [continuous circle-valued character of the norm-one adeles trivial on rational points](../definitions/grh_aut_char.md). Let $`\mathfrak m_o`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, a nonzero ideal prime to its complex conjugate, and write $`R_o=\mathcal O_E/\mathfrak m_o`$. Let $`k,l,k',l'`$ be Boolean-indexed pairs of complex functions on $`G_{S,\infty},G_{T,\infty},G_{S',\infty},G_{T',\infty}`$, respectively. Fix Booleans $`d,d'`$. Let $`P_{S,T}`$ and $`P_{T',S'}`$ be the complex polynomial rings with variables indexed by $`V_E^\infty\times(m\times n)`$ and $`V_E^\infty\times(n'\times m')`$, respectively, where $`V_E^\infty`$ is the set of infinite places. Fix $`\Phi\in P_{S,T}`$ and $`\Phi'\in P_{T',S'}`$ and assume that $`(a,k,l,d,\Phi)`$ and $`(a',l',k',d',\Phi')`$ are [edge families](../definitions/grh_is_edge_family.md). For an ordered pair these conditions require that both Boolean-indexed pairs consist of order-zero cusp kernels with opposite entries complex conjugate to each other. They also require common archimedean weight vectors for the source and target characters, independent of $`o`$, with the two characters having the same tame residue characters at each $`o`$, in the sense of [weight and tame residue characters](../definitions/grh_has_weight.md). With those weights, the Fock vector of the selected polynomial must be an [edge](../definitions/grh_is_edge_2.md) for the real pair Weil representation between the selected kernels. This is the half-edge condition in the displayed direction and the half-edge condition with the groups exchanged and the kernels conjugated.

For each $`o\in J`$ and $`i\in X_o`$, fix $`y_{oi}\in\mathcal A(S,k(d))`$, $`f_{oi}\in\mathcal A(S',k'(\neg d'))`$, a moderate weight $`N_{oi}`$ from $`S`$ to $`T'`$, and a function $`\Psi'_{oi}:\mathrm{Mat}_{n'\times m'}(R_o)\to\mathbb C`$. Write $`N_{oi,0}`$ and $`j'_{oi}`$ for the function and map of $`N_{oi}`$. Let $`D_{oi}`$ be the [theta descent with polynomial and modulus data](../definitions/grh_mod_descent.md) of $`f_{oi}`$ for the ordered pair $`(T',S')`$ with $`a'_o,\mathfrak m_o,\Psi'_{oi},\Phi'`$ and types $`k'(\neg d')\to l'(\neg d')`$. For any function $`\Psi_{oi}:\mathrm{Mat}_{m\times n}(R_o)\to\mathbb C`$, let $`F^\Psi_{oi}=\Theta^{S\to T}_{\Phi,\Psi_{oi}}(y_{oi})`$ be the [theta lift with polynomial and residue-ring data](../definitions/grh_mod_lift.md) of $`y_{oi}`$ for $`(S,T)`$ with $`a_o,\mathfrak m_o`$ and types $`k(d)\to l(d)`$.

Write $`K^\Psi_{oi}(Q;g,h)=\theta^{S,T}_{a_o(n),a_o(m)}[\Psi_{oi},Q](g,h)`$ for the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) on $`(S,T)`$, with modulus $`\mathfrak m_o`$. Write $`K'_{oi}(p;h',x)=\theta^{T',S'}_{a'_o(m'),a'_o(n')}[\Psi'_{oi},p](h',x)`$ for the same kernel on $`(T',S')`$, with modulus $`\mathfrak m_o`$. Each is the theta functional applied after the pair Weil action to the [modulus datum](../definitions/grh_mod_datum.md) $`v\otimes\Psi\otimes\varphi^\circ`$ built from the Fock vector $`v`$ of the polynomial and the given residue-matrix function $`\Psi`$.

Call $`p\in P_{T',S'}`$ matched if there exist a single $`Q\in P_{S,T}`$, functions $`\Psi_{oi}:\mathrm{Mat}_{m\times n}(R_o)\to\mathbb C`$, and moderate weights $`M_{oi}`$ from $`S'`$ to $`T`$, with functions $`M_{oi,0}`$ and maps $`j_{oi}`$, satisfying both conditions below.

- For every $`q\in G_{T,\infty}`$ there exists $`\beta_q\in\mathbb C`$ such that for every $`o\in J`$,

  $`\displaystyle \Lambda_o\bigl(i\mapsto \mathrm{Per}_{M_{oi},q}(f_{oi},F^\Psi_{oi})\bigr)=\beta_q c(o).`$

- For every $`o\in J`$, $`i\in X_o`$, $`g\in G_S`$, and $`x\in G_{S'}`$,

```math
N_{oi,0}(g)K'_{oi}(p;j'_{oi}(g),x)=M_{oi,0}(x)K^\Psi_{oi}(Q;g,j_{oi}(x)).
```

If the matched polynomials span $`P_{T',S'}`$ over $`\mathbb C`$, then for the fixed $`r\in G_{T',\infty}`$ there exists $`\beta\in\mathbb C`$ such that for every $`o\in J`$,

```math
\Lambda_o\bigl(i\mapsto\mathrm{Per}_{N_{oi},r}(y_{oi},D_{oi})\bigr)=\beta c(o).
```

## Proof

The argument is the mechanism of the classical seesaw identity, which is Fubini on a double integral over $`G_S\times G_{S'}`$. It is carried out here for weighted periods, extended from the matched polynomials to all Fock vectors by density.

**Step 0 (notation and standing facts).** Put $`V'=\mathrm{Hom}(T',S')`$, the [Hom space](../definitions/grh_space_hom.md), with index set $`n'\times m'`$ and signs $`(i,j)\mapsto s'(i)t'(j)`$. Let $`\mathcal S(V')`$ be its adelic model, with theta functional $`\theta'`$. For $`o\in J`$ let $`\omega'_o=\omega_{a'_o(m'),a'_o(n')}`$ be the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(T',S')`$, and $`K'_o=\mathcal K^{T',S'}_{a'_o(m'),a'_o(n')}`$ the [pair theta kernel](../definitions/grh_pair_theta_ker.md). Let $`\mathcal F'`$ be the [Fock space of the pair](../definitions/grh_pair_fock.md) on $`\mathbb C^{V_E^\infty\times(n'\times m')}`$ with sign $`s'(i)t'(j)`$ at $`(w,(i,j))`$, and $`I=I_{V'}`$ the [integrated Heisenberg action](../definitions/grh_integrated.md). Thus $`\|I(\xi)w\|\le\|\xi\|\,\|w\|`$. Let $`D_o`$ be the set of finite places dividing $`\mathfrak m_o`$, and put $`f^\circ_{oi}=\mathcal N_{D_o}(F_{\Psi'_{oi}})\varphi^\circ_{V'}\in\mathcal S(V')`$, the named finite datum of the [modulus datum](../definitions/grh_mod_datum.md). Then $`v_P\otimes\Psi'_{oi}\otimes\varphi^\circ=I(v_P)f^\circ_{oi}`$ for every $`P\in P_{T',S'}`$. By the definition of the [theta kernel](../definitions/grh_mod_kernel.md),

```math
K'_{oi}(P;h',x)=\theta'\bigl(\omega'_o(h',x)\,I(v_P)f^\circ_{oi}\bigr)\qquad(h'\in G_{T'},\ x\in G_{S'}).\qquad\text{(0.1)}
```

In the same way $`K^\Psi_{oi}(Q;g,h)=\theta(\omega_o(g,h)(v_Q\otimes\Psi_{oi}\otimes\varphi^\circ))`$, where $`\omega_o`$ and $`\theta`$ belong to $`K_o=\mathcal K^{S,T}_{a_o(n),a_o(m)}`$.

(a) *Weights.* Condition 3 of the [edge family](../definitions/grh_is_edge_family.md) $`(a',l',k',d',\Phi')`$ gives $`\gamma,\gamma'\colon V_E^\infty\to\mathbb Z`$ and tame parts $`\psi_o`$. For every $`o`$, $`a'_o(m')`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame part $`\psi_o`$, and $`a'_o(n')`$ has weight $`\gamma'`$ with tame part $`\psi_o`$. The weights do not depend on $`o`$. Let $`\omega^\infty=\omega^\infty_{\gamma,\gamma'}`$ be the [real pair Weil representation](../definitions/grh_real_pair_weil.md) on $`\mathcal F'`$, and put

```math
\xi_r=\omega^\infty(r,1)\,v_{\Phi'}\in\mathcal F'.
```

This single vector serves every $`o`$ and $`i`$.

(b) *Rapid decay.* By condition 1 of the edge family $`(a,k,l,d,\Phi)`$, $`k`$ is a conjugate kernel pair. By condition 2 of $`(a',l',k',d',\Phi')`$, so is $`k'`$. By [rapid decay of forms](grh_form_mem_rapid_functions.md), every $`y_{oi}\in\mathcal A(S,k(d))`$ is of rapid decay on $`G_S`$, and every $`f_{oi}\in\mathcal A(S',k'(\neg d'))`$ is of rapid decay on $`G_{S'}`$. For every $`B\in\mathbb N`$ there is a constant $`C`$ with $`|y_{oi}(g)|\mathrm{ht}_S(g)^B\le C`$ for all $`g`$, and similarly for $`f_{oi}`$. Forms are continuous and bounded.

(c) *The descent as an integral.* Apply [the forward and reverse lifts for a modulus datum](grh_is_arrow_mod_datum.md) to the edge family $`(a',l',k',d',\Phi')`$, with the spaces $`(T',S')`$, index $`o`$, modulus $`\mathfrak m_o`$ and function $`\Psi'_{oi}`$. Its second bullet says that $`\phi'_{oi}=v_{\Phi'}\otimes\Psi'_{oi}\otimes\varphi^\circ`$ is an [arrow](../definitions/grh_is_arrow.md) from $`k'(\neg d')`$ to $`l'(\neg d')`$ for the [swapped kernel](../definitions/grh_theta_kernel_swap.md) $`K'^{\mathrm{sw}}_o`$. The swapped kernel has representation $`(x,h')\mapsto\omega'_o(h',x)`$ and functional $`\theta'`$. The descent $`D_{oi}`$ is by definition the [chosen form lift](../definitions/grh_form_lift.md) $`\Theta^{\mathrm{form}}_{K'^{\mathrm{sw}}_o}(\phi'_{oi},f_{oi})`$. By [the form lift on arrow data](grh_coe_form_lift.md), its underlying function is the [theta lift](../definitions/grh_space_lift.md):

```math
D_{oi}(h')=\int_{G_{S'}}\theta'\bigl(\omega'_o(h',x)\phi'_{oi}\bigr)f_{oi}(x)\,d\mu_{S'}(x)\qquad(h'\in G_{T'}).
```

(d) *The right translate.* By [right translation of the theta lift](grh_lift_mul_right.md) for $`K'^{\mathrm{sw}}_o`$, $`D_{oi}(h'\widehat r)`$ is the theta lift of $`f_{oi}`$ at $`h'`$ with datum $`\omega'_o(\widehat r,1)\phi'_{oi}`$. Apply [the archimedean action on integrated vectors](grh_pair_weil_integrated.md) to the pair $`(T',S')`$, with characters $`a'_o(m')`$ of weight $`\gamma`$ and $`a'_o(n')`$ of weight $`\gamma'`$ (by (a)), at $`(x,y)=(r,1)`$, to $`v=v_{\Phi'}`$ and $`f=f^\circ_{oi}`$. It gives $`\omega'_o(\widehat r,1)I(v_{\Phi'})f^\circ_{oi}=I(\xi_r)f^\circ_{oi}`$. Hence

```math
D_{oi}(h'\widehat r)=\int_{G_{S'}}\theta'\bigl(\omega'_o(h',x)\,I(\xi_r)f^\circ_{oi}\bigr)f_{oi}(x)\,d\mu_{S'}(x).\qquad\text{(0.2)}
```

(e) *Measure theory.* Heights are $`\ge1`$ ([the adelic height is at least one](grh_space_one_le_height.md)). The measures $`\mu_S,\mu_{S'}`$ are finite by part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md). The groups $`G_S,G_{S'},G_{T'},G_{T,\infty}`$ are second countable, so continuous functions on their products are measurable for the product $`\sigma`$-algebras. Haar measure on $`G_{T,\infty}`$ is $`\sigma`$-finite. Fubini's theorem therefore applies to every integrable function below.

**Step 1 (Claim 1: integrability).** *For $`o\in J`$, $`i\in X_o`$ and $`w\in\mathcal S(V')`$, put*

```math
\Phi_{oi,w}(g,x)=N_{oi,0}(g)\,y_{oi}(g)\,f_{oi}(x)\,\theta'\bigl(\omega'_o(j'_{oi}(g),x)w\bigr)\qquad(g\in G_S,\ x\in G_{S'}).
```

*Then $`\Phi_{oi,w}`$ is $`\mu_S\otimes\mu_{S'}`$-integrable, and there is $`B_{oi}`$, independent of $`w`$, with $`\int|\Phi_{oi,w}|\le B_{oi}\|w\|`$.*

*Proof.* Use the [swapped kernel](../definitions/grh_theta_kernel_swap.md) for $`(S',T')`$, with rapidly decreasing input $`f_{oi}`$ on $`G_{S'}`$, the [moderate weight](../definitions/grh_moderate_weight.md) $`N_{oi}`$ from $`S`$ to $`T'`$, and rapidly decreasing input $`y_{oi}`$ on $`G_S`$. In the weighted integrability estimate for this kernel, the variables are ordered as $`(g,x)\in G_S\times G_{S'}`$. The weighted integrand is $`\Phi_{oi,w}`$ after regrouping its factors.

By [joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) for $`K'_o`$ and rapid decay of $`f_{oi}`$ in (b), there are $`A\in\mathbb N`$ and $`D\ge0`$ such that

```math
\bigl|\theta'(\omega'_o(h',x)w)f_{oi}(x)\bigr|\le D\|w\|\mathrm{ht}_{T'}(h')^A.
```

Indeed, the kernel bound has the factor $`\mathrm{ht}_{T'}(h')^A\mathrm{ht}_{S'}(x)^A`$, and $`|f_{oi}(x)|\mathrm{ht}_{S'}(x)^A`$ is bounded. Take the height comparison witness $`C_2\in\mathbb R`$ from $`N_{oi}`$, so $`\mathrm{ht}_{T'}(j'_{oi}(g))\le C_2\mathrm{ht}_S(g)`$. Both heights are positive by (e), hence $`C_2>0`$. Raising the comparison to the power $`A`$ gives

```math
|\Phi_{oi,w}(g,x)|\le D C_2^A\|w\|\,|N_{oi,0}(g)y_{oi}(g)|\mathrm{ht}_S(g)^A.
```

The last two factors involving $`g`$ have bounded product, say by $`D'`$, since $`|N_{oi,0}(g)|\le C_1\mathrm{ht}_S(g)^b`$ for some $`C_1\ge0`$ and $`b\in\mathbb N`$, and $`|y_{oi}(g)|\mathrm{ht}_S(g)^{A+b}`$ is bounded by (b). The integrand is continuous by continuity of the weight, its group map, the forms, the jointly continuous action of a [theta kernel](../definitions/grh_theta_kernel.md), and $`\theta'`$. It is therefore measurable by (e). Finiteness of the product measure in (e) gives integrability and the claimed estimate with $`B_{oi}=D C_2^A D'\,\mu_S(G_S)\mu_{S'}(G_{S'})`$. $`\square`$

**Step 2 (Claim 2: a continuous linear map to $`\mathbb C^J`$).** For $`\xi\in\mathcal F'`$ and $`o\in J`$ define

```math
\mathcal L(\xi)_o=\sum_{z\in W_o}u_o(z)\int_{G_S\times G_{S'}}\Phi_{oi,\,I(\xi)f^\circ_{oi}}\,d(\mu_S\otimes\mu_{S'}),\qquad i=\iota_o(z).
```

*Each coordinate $`\xi\mapsto\mathcal L(\xi)_o`$ is a continuous linear functional on $`\mathcal F'`$.*

*Proof.* For fixed $`o,i`$, the map $`w\mapsto\int\Phi_{oi,w}`$ is linear: $`\theta'`$ and $`\omega'_o(h',x)`$ are linear, and by Claim 1 all the integrands are integrable, so the integral is additive and homogeneous. Claim 1 also bounds it by $`B_{oi}\|w\|`$. The map $`\xi\mapsto I(\xi)f^\circ_{oi}`$ is linear with $`\|I(\xi)f^\circ_{oi}\|\le\|\xi\|\,\|f^\circ_{oi}\|`$. The coordinate is a finite sum of composites of these. $`\square`$

Hence $`\mathcal L\colon\mathcal F'\to\mathbb C^J`$ is linear and continuous for the product topology on $`\mathbb C^J`$.

**Step 3 (the target is $`\mathcal L(\xi_r)`$).** Fix $`o`$ and $`i`$. The inner integral in (0.2) is absolutely convergent by [integrability against a rapidly decreasing input](grh_integrable_theta_mul.md), applied to the swapped kernel and $`f_{oi}`$ from (b), at $`h'=j'_{oi}(g)`$ with datum $`I(\xi_r)f^\circ_{oi}`$. By the definition of the [period pairing](../definitions/grh_period_pairing.md) and (0.2),

```math
\mathrm{Per}_{N_{oi},r}(y_{oi},D_{oi})=\int_{G_S}N_{oi,0}(g)y_{oi}(g)D_{oi}(j'_{oi}(g)\widehat r)\,d\mu_S(g)=\int_{G_S}\!\int_{G_{S'}}\Phi_{oi,\,I(\xi_r)f^\circ_{oi}}(g,x)\,d\mu_{S'}(x)\,d\mu_S(g).
```

By Claim 1 and Fubini, this equals $`\int\Phi_{oi,I(\xi_r)f^\circ_{oi}}\,d(\mu_S\otimes\mu_{S'})`$. With the hypothesis on $`\Lambda_o`$,

```math
\Lambda_o\bigl(i\mapsto\mathrm{Per}_{N_{oi},r}(y_{oi},D_{oi})\bigr)=\sum_{z\in W_o}u_o(z)\mathrm{Per}_{N_{o\iota_o(z)},r}(y_{o\iota_o(z)},D_{o\iota_o(z)})=\mathcal L(\xi_r)_o.\qquad\text{(3.1)}
```

**Step 4 (matched vectors go to the line $`\mathbb C c`$).** Let $`p`$ be matched, with $`Q`$, $`\Psi_{oi}`$, $`M_{oi}`$ and numbers $`\beta_q`$ ($`q\in G_{T,\infty}`$, chosen for each $`q`$) as in the definition. We show $`\mathcal L(v_p)=\beta_pc`$ with $`\beta_p`$ independent of $`o`$.

Fix $`o`$ and $`i`$. By (0.1) and the kernel identity,

```math
\Phi_{oi,\,I(v_p)f^\circ_{oi}}(g,x)=y_{oi}(g)f_{oi}(x)\,N_{oi,0}(g)K'_{oi}(p;j'_{oi}(g),x)=y_{oi}(g)f_{oi}(x)\,M_{oi,0}(x)K^\Psi_{oi}(Q;g,j_{oi}(x)).
```

For each $`x`$, the unweighted inner integrand $`g\mapsto K^\Psi_{oi}(Q;g,j_{oi}(x))y_{oi}(g)`$ is integrable by [integrability against a rapidly decreasing input](grh_integrable_theta_mul.md), applied to $`K_o`$, the modulus datum for $`Q`$, and $`y_{oi}`$ from (b). The left side is integrable by Claim 1, so Fubini in the other order gives

```math
\int\Phi_{oi,\,I(v_p)f^\circ_{oi}}\,d(\mu_S\otimes\mu_{S'})=\int_{G_{S'}}M_{oi,0}(x)f_{oi}(x)\Bigl(\int_{G_S}K^\Psi_{oi}(Q;g,j_{oi}(x))\,y_{oi}(g)\,d\mu_S(g)\Bigr)d\mu_{S'}(x).\qquad\text{(4.1)}
```

Apply [the uniform archimedean convolution](grh_exists_lift_eq_real_conv.md) to the edge family $`(a,k,l,d,\Phi)`$ and the polynomial $`Q`$. It gives one $`\alpha\in C_c(G_{T,\infty})`$, depending only on $`Q`$, such that for every $`o`$, every modulus and residue function (here $`\mathfrak m_o`$ and $`\Psi_{oi}`$) and every $`y\in\mathcal A(S,k(d))`$ (here $`y_{oi}`$), the theta lift of $`y_{oi}`$ by $`K_o`$ with datum $`v_Q\otimes\Psi_{oi}\otimes\varphi^\circ`$ equals $`R_\infty(\alpha)`$ applied to the underlying function of $`F^\Psi_{oi}=\Theta^{S\to T}_{\Phi,\Psi_{oi}}(y_{oi})`$. By the definition of the theta lift and of $`K^\Psi_{oi}`$, the inner integral in (4.1) is that theta lift evaluated at $`j_{oi}(x)`$. Hence

```math
\int_{G_S}K^\Psi_{oi}(Q;g,j_{oi}(x))\,y_{oi}(g)\,d\mu_S(g)=\int_{G_{T,\infty}}\alpha(q)\,F^\Psi_{oi}(j_{oi}(x)\widehat q)\,dq.
```

*Claim 3. The function $`(q,x)\mapsto\alpha(q)M_{oi,0}(x)f_{oi}(x)F^\Psi_{oi}(j_{oi}(x)\widehat q)`$ is integrable on $`G_{T,\infty}\times G_{S'}`$ for Haar measure times $`\mu_{S'}`$.*

*Proof.* It is continuous, so measurable by Step 0(e). The moderate weight $`M_{oi}`$ gives $`|M_{oi,0}(x)|\le|C|\mathrm{ht}_{S'}(x)^b`$, and rapid decay of $`f_{oi}`$ makes $`\mathrm{ht}_{S'}^b|f_{oi}|`$ bounded. So $`x\mapsto M_{oi,0}(x)f_{oi}(x)`$ is bounded and continuous, hence $`\mu_{S'}`$-integrable since $`\mu_{S'}`$ is finite. The form $`F^\Psi_{oi}\in\mathcal A(T,l(d))`$ is bounded, say by $`\|F\|_\infty`$, where $`F=F^\Psi_{oi}`$. The continuous compactly supported $`\alpha`$ is Haar-integrable. The function is bounded in modulus by $`\|F\|_\infty|\alpha(q)|\,|M_{oi,0}(x)f_{oi}(x)|`$, a product of integrable functions of separate variables. $`\square`$

By Claim 3 and Fubini, $`q\mapsto\alpha(q)\int_{G_{S'}}M_{oi,0}(x)f_{oi}(x)F^\Psi_{oi}(j_{oi}(x)\widehat q)\,d\mu_{S'}(x)=\alpha(q)\mathrm{Per}_{M_{oi},q}(f_{oi},F^\Psi_{oi})`$ is integrable, and (4.1) equals

```math
\int_{G_{S'}}\!\int_{G_{T,\infty}}\alpha(q)M_{oi,0}(x)f_{oi}(x)F^\Psi_{oi}(j_{oi}(x)\widehat q)\,dq\,d\mu_{S'}(x)=\int_{G_{T,\infty}}\alpha(q)\mathrm{Per}_{M_{oi},q}(f_{oi},F^\Psi_{oi})\,dq.
```

Summing over $`z\in W_o`$ with $`i=\iota_o(z)`$ uses linearity of the integral for these integrable functions. Then the hypothesis on $`\Lambda_o`$ and the first matching condition give

```math
\mathcal L(v_p)_o=\int_{G_{T,\infty}}\alpha(q)\sum_{z\in W_o}u_o(z)\mathrm{Per}_{M_{o\iota_o(z)},q}(f_{o\iota_o(z)},F^\Psi_{o\iota_o(z)})\,dq=\int_{G_{T,\infty}}\alpha(q)\,\beta_q\,c(o)\,dq=\beta_p\,c(o),
```

with $`\beta_p=\int_{G_{T,\infty}}\alpha(q)\beta_q\,dq`$. The last step pulls the constant $`c(o)`$ out of the integral: if $`q\mapsto\alpha(q)\beta_q`$ is integrable (or $`c(o)=0`$) this is linearity, while if $`c(o)\ne0`$ and it is not integrable then neither is $`q\mapsto\alpha(q)\beta_q c(o)`$, so both integrals are $`0`$ by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`\alpha`$ depends only on $`Q`$ and $`\beta_q`$ only on $`q`$, $`\beta_p`$ does not depend on $`o`$. So $`\mathcal L(v_p)=\beta_pc\in\mathbb C c`$.

**Step 5 (density and conclusion).** The line $`\mathbb C c`$ is closed in $`\mathbb C^J`$. If $`c=0`$ it is $`\{0\}`$. Otherwise pick $`o_0`$ with $`c(o_0)\ne0`$. Then $`\mathbb C c=\bigcap_{o\in J}\{w: w(o)c(o_0)-w(o_0)c(o)=0\}`$, since such $`w`$ equals $`(w(o_0)/c(o_0))c`$. Each set is the kernel of a continuous linear functional for the product topology. By Claim 2, $`Z=\{\xi\in\mathcal F':\mathcal L(\xi)\in\mathbb C c\}`$ is a closed linear subspace of $`\mathcal F'`$. The map $`P\mapsto v_P`$ is linear, so $`\{P\in P_{T',S'}:v_P\in Z\}`$ is a linear subspace. By Step 4 it contains every matched polynomial, and the matched polynomials span $`P_{T',S'}`$, so it is all of $`P_{T',S'}`$. The vectors $`v_P`$ are dense in $`\mathcal F'`$ by [density of polynomial vectors](grh_dense_range_poly_vector.md), applied to the index set $`V_E^\infty\times(n'\times m')`$ with sign $`s'(i)t'(j)`$. Since $`Z`$ is closed, $`Z=\mathcal F'`$. In particular $`\xi_r\in Z`$, so there is $`\beta\in\mathbb C`$ with $`\mathcal L(\xi_r)=\beta c`$. By (3.1), for every $`o\in J`$,

```math
\Lambda_o\bigl(i\mapsto\mathrm{Per}_{N_{oi},r}(y_{oi},D_{oi})\bigr)=\beta\,c(o).
```

$`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L148-L182)

```lean
/-- See-saw for edges S → T, T′ → S′, with ht(j′g) ≪ ht(g). Call p matched if N·kernel(p) along
j′ equals M·kernel(Q) along j and the sums Λ_o of M-periods of f against lifts of y, at each
real translate, are proportional to c_o. If matched p span, so are the Λ_o of N-periods of y
against descents of f.

Known result: Seesaw identity for periods of theta lifts. -/
lemma seesaw_periods [WeilData E]
    J {X Y : J → Type} {a a' 𝔪 W : ∀ _, _} {c : J → ℂ} {k l k' l' d d' Φ Φ' r} {Λ u
  ι y f N Ψ' : ∀ _ _, _} (hΛ : ∀ o (F : X o → ℂ), Λ o F = ∑ i ∈ W o, u o i * F (ι o (i : Y o))) (h :
  IsEdgeFamily a k l d Φ) (h' : IsEdgeFamily a' l' k' d' Φ') (H : ⊤ ≤ span ℂ {p | ∃ Q, ∃ Ψ M :
  ∀ _ _, _, (∀ r, ∃ β, ∀ o, (Λ o fun i ↦ periodPairing h'.2.1 (M o i) r (f o i) (modLift S T (a o) Φ
  (Ψ o i) (k d) (l d) (y o i))) = β * c o) ∧ ∀ o i g x, (N o i).weightFn g * modKernel T' S' (a' o
  m') (a' o n') (𝔪 o) (Ψ' o i) p ((N o i).groupMap g) x = (M o i).weightFn x * modKernel S T (a o n)
  (a o m) (𝔪 o) (Ψ o i) Q g ((M o i).groupMap x)}) : ∃ β, ∀ o, (Λ o fun i ↦ periodPairing h.1
  (N o i) r (y o i) (modDescent T' S' (a' o) Φ' (Ψ' o i) (k' !d') (l' !d') (f o i))) = β * c o := by
  obtain ⟨⟨_, _, _, _, ⟨⟩⟩, hf⟩ := h'.2.2, (h'.2.1.form_mem_rapidFunctions <| f · ·)
  have I o i := (pairThetaKer _ _ (a' o m') (a' o n')).swap.integrable_prod_weightFn (hf o i)
    (N o i) (h.1.form_mem_rapidFunctions (y o i))
  let L (v : ∀ _ _, _) := ContinuousLinearMap.pi fun o ↦ ∑ z ∈ W o, u o z •
    let i := ι o z; strongIntegral (S.quotMeasure.prod S'.quotMeasure) (fun (g, x) ↦
      ((N o i).weightFn g * y o i g) • (θ _).smulRight (f o i x) ∘L pairWeil T' S' (a' o m')
      (a' o n') ((N o i).groupMap g, x)) ∘L (integrated _).flip (v o z)
  replace H v G u : L v u ∈ ℂ ∙ c :=
    denseRange_polyVector.induction_on u ((closed_of_finiteDimensional
    _).preimage (L v).2) fun _ ↦ span_le (p := (ℂ ∙ c).comap ((L v).1 ∘ₗ polyVector _)).2 G (H ⟨⟩)
  simp_all [-integral_const_mul, L, periodPairing, subset_def, mem_span_singleton, funext_iff,
    strongIntegral_apply, integral_prod, lift, ↓lift_mul_right, h'.isArrow_modDatum.2.coe_formLift,
    modDatum, ← Prod.mk_one_one, pairWeil_integrated, ← integral_const_mul (_ * _)]
  refine (H _ (fun p Q Ψ M β hM ↦ ?_) _).imp fun _ ↦ (· · |>.symm)
  choose β H using β; choose α e using h.exists_lift_eq_realConv Q
  have K o i (U : T.Form (l d)) := U.2.isBoundedMeasurable.integrable_mul_comp (α.integrable (μ :=
    volume).mul_prod (((hf o i).2.mul (M o i).3).integrable ((hf ..).1.rec (by fun_prop)))) fun (r,
    x) ↦ (M o i).groupMap x * (r, 1)
  use ∫ r, α r * β r
  simp_rw [← integral_mul_const, mul_assoc (α _), ← H, Finset.mul_sum, mul_left_comm _ (u ..),
    ← integral_const_mul (α _), Pi.mul_def,
    integral_finsetSum _ fun _ _ ↦ (K ..).integral_prod_left.const_mul _] at *; congr!
  rw [integral_const_mul, integral_integral_swap (K ..), eq_comm, integral_integral_swap (I ..)]
  simp_rw [mul_left_comm (α _), integral_const_mul, ← realConv.eq_1, ← e, lift,
    ← integral_const_mul]
  congr! 4; erw [mul_mul_mul_comm, hM]; ac_rfl
```
