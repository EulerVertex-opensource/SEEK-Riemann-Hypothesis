---
type: lemma
title: "Circle mean formula for holomorphic quotients of principal minors"
status: draft
source:
  kind: note
depends_on: [grh_is_hol_of_weight_mul, grh_is_hol_of_weight_weight_minors, grh_is_k_dominant_shift, grh_weight_minors_ite_eq_zpow, grh_gap_circle_mean_weight_minors, grh_principal_minor_mul, grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_diag_torus, grh_hol_minors_pi, grh_block_diag_alg, grh_is_hol_of_weight, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "IsHolOfWeight.circle_mean_holMinorsPi"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicMinor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean"
  lines: "46-51"
  statement_hash: "cdac8b30b0ee"
  proof_hash: "10e1aa7561bf"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index sets, let $`\varepsilon:n\to\{1,-1\}`$ be a sign vector, and let $`o:n\to\mathbb Z`$ be injective. Assume that $`o_i< o_j`$ whenever $`\varepsilon_i=1`$ and $`\varepsilon_j=-1`$. Put $`J=\mathrm{diag}(\varepsilon)`$ and $`G=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$. Let $`u:\Phi\to\mathbb Z^n`$ and $`F:G^\Phi\to\mathbb C`$. Assume that for every $`\tau\in\Phi`$ and all $`i,j\in n`$ with $`\varepsilon_i=\varepsilon_j`$ and $`o_i< o_j`$, one has $`u_j^\tau\le u_i^\tau`$.

Assume also that $`F`$ is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$ with auxiliary sign vector $`1`$. Explicitly, there is a function $`F':M_n(\mathbb C)^\Phi\to\mathbb C`$ such that for every $`g\in G^\Phi`$ and every tuple $`b`$ of invertible matrices with $`(b_\tau)_{ij}=0`$ whenever $`o_j< o_i`$, the function $`F'`$ is complex analytic at $`(g_\tau b_\tau)_\tau`$ and satisfies

```math
F'((g_\tau b_\tau)_\tau)=\left(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{u_i^\tau}\right)F(g).
```

Every $`g_\tau`$ and $`b_\tau`$ commutes with the auxiliary sign matrix, which is the identity.

For $`A\subseteq n`$, write $`\Delta_A(x)=\det(x_{A,A})`$, with $`\Delta_\varnothing(x)=1`$. For $`w\in\mathbb Z^n`$ and invertible $`x`$, define

```math
m_w(x)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\Delta_{\{i:w_i\ge t\}}(x)}{\begin{cases}\det x & t\le0,\\1 & t>0.\end{cases}}
```

This product is over the factors different from $`1`$, of which there are finitely many. Set $`c_i^\tau=2\sum_{j\in n}|u_j^\tau|`$ if $`\varepsilon_i=1`$, and $`c_i^\tau=0`$ otherwise. Write $`s=e^{2\pi i\theta}`$ for $`\theta\in\mathbb R/\mathbb Z`$, let $`D(s)=\mathrm{diag}(s^{o_i})_{i\in n}`$, and let $`d\theta`$ be normalized Haar measure on $`\mathbb R/\mathbb Z`$. Then for every $`h\in G^\Phi`$,

```math
\int_{\mathbb R/\mathbb Z} F((D(s)h_\tau)_\tau)\prod_{\tau\in\Phi}\prod_{i\in n}\bigl((s^{o_i})^{u_i^\tau}\bigr)^{-1}\,d\theta
=\left(\prod_{\tau\in\Phi}\frac{m_{u^\tau+c^\tau}(h_\tau)}{m_{c^\tau}(h_\tau)}\right)F(\mathbf 1),
```

where $`\mathbf 1`$ is the tuple of identity matrices. The [product of minor quotients](../definitions/grh_hol_minors_pi.md) uses division as in item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The denominators on this domain are nonzero, as shown in the proof.

## Proof

Fix $`h\in G^\Phi`$ and write $`v^\tau=u^\tau+c^\tau`$. The [dominance lemma for the sign-dependent shift](grh_is_k_dominant_shift.md) gives that both $`c^\tau`$ and $`v^\tau`$ are weakly decreasing as $`o_i`$ increases, across all indices. Indeed, within a sign block $`c^\tau`$ is constant and the assertion for $`v^\tau`$ follows from the assumed dominance of $`u^\tau`$. If $`o_i< o_j`$ and the signs differ, then $`\varepsilon_i=1`$ and $`\varepsilon_j=-1`$. Here $`c_i^\tau\ge c_j^\tau=0`$, and $`u_j^\tau-u_i^\tau\le |u_j^\tau|+|u_i^\tau|\le 2\sum_k|u_k^\tau|`$, which gives $`v_j^\tau\le v_i^\tau`$.

Define $`C(g)=\prod_\tau m_{c^\tau}(g_\tau)`$ and $`H(g)=F(g)C(g)`$. By the [holomorphic extension for products of weighted minors](grh_is_hol_of_weight_weight_minors.md), applied with the identity matrix, $`C`$ is holomorphic of weight $`c`$ with auxiliary sign vector $`1`$. The matrix parameter has determinant $`1`$, and the required dominance is the one just established for $`c`$. Since $`o`$ is injective, the [product rule for holomorphic weights](grh_is_hol_of_weight_mul.md) shows that $`H`$ is holomorphic of weight $`v`$ with the same auxiliary sign vector. Every principal minor of the identity is $`1`$, so $`C(\mathbf 1)=1`$, hence $`H(\mathbf 1)=F(\mathbf 1)`$.

For a tuple of weights $`w`$, set $`P_w(s)=\prod_{\tau,i}(s^{o_i})^{w_i^\tau}`$. Apply the [circle-mean formula for weighted minors](../assets/grh_gap_circle_mean_weight_minors.md) to $`H`$ at $`h`$ with auxiliary sign vector $`1`$ and $`q(z)=1`$. The weight $`v`$ has the required dominance. Each $`h_\tau`$ lies in the [block-diagonal algebra](../definitions/grh_block_diag_alg.md) for the all-positive sign vector because every matrix commutes with the identity, and $`q`$ is analytic on a neighborhood of the closed unit disk with $`q(0)=1`$. The auxiliary sign condition is satisfied by the choice $`1`$. The resulting identity is

```math
\int_{\mathbb R/\mathbb Z} H((D(s)h_\tau)_\tau)P_v(s)^{-1}\,d\theta
=\left(\prod_\tau m_{v^\tau}(h_\tau)\right)F(\mathbf 1).
```

Let $`x`$ be invertible and let $`D=\mathrm{diag}(d_i)`$ with every $`d_i\ne0`$. Choose integers $`a,b`$ with $`a\le 0\le b`$ and $`a\le w_i\le b`$ for every $`i`$. For $`S_t=\{i:t\le w_i\}`$, [multiplicativity of the principal minor](grh_principal_minor_mul.md) gives $`\Delta_{S_t}(Dx)=(\prod_{i\in S_t}d_i)\Delta_{S_t}(x)`$, since $`D_{ij}=0`$ for $`i\in S_t`$ and $`j\notin S_t`$. Both $`x`$ and $`Dx`$ are invertible, so the [finite product formula](grh_weight_minors_eq_det_zpow_mul_prod.md) applies to both with bounds $`a,b`$. Its determinant factor contributes $`d_i^a`$ for each $`i`$, and its threshold minors contribute $`d_i`$ once for each integer $`a< t\le w_i`$. The total exponent is $`a+(w_i-a)=w_i`$, giving
```math
m_w(Dx)=\left(\prod_i d_i^{w_i}\right)m_w(x).
```
This computation also holds when a threshold minor vanishes, since it only multiplies the minors. Each $`h_\tau`$ is invertible and every diagonal entry of $`D(s)`$ has modulus one. Applying the identity with $`w=c^\tau`$ and $`x=h_\tau`$ and multiplying over $`\tau`$ gives $`C((D(s)h_\tau)_\tau)=P_c(s)C(h)`$. All the factors of $`P_w(s)`$ are nonzero, so the integer exponent law gives $`P_v(s)=P_u(s)P_c(s)`$. Thus the integrand in the circle-mean identity for $`H`$ equals $`F((D(s)h_\tau)_\tau)P_u(s)^{-1}C(h)`$, where $`P_u(s)^{-1}`$ is the product of the individual inverses in the statement. Pulling the constant $`C(h)`$ out of the integral by linearity gives

```math
\left(\int_{\mathbb R/\mathbb Z} F((D(s)h_\tau)_\tau)P_u(s)^{-1}\,d\theta\right)C(h)
=\left(\prod_\tau m_{v^\tau}(h_\tau)\right)F(\mathbf 1).
```

Let $`A_+=\{i:\varepsilon_i=1\}`$ and $`a_\tau=2\sum_j|u_j^\tau|\ge0`$. Since $`\det h_\tau\ne0`$ and $`a_\tau\ge0`$, the [formula for a constant weight on a subset](grh_weight_minors_ite_eq_zpow.md) yields $`m_{c^\tau}(h_\tau)=\Delta_{A_+}(h_\tau)^{a_\tau}`$. If the principal block of $`h_\tau`$ on $`A_+`$ were singular, extend a nonzero vector in its kernel by zero outside $`A_+`$ to obtain $`z`$. Then $`z^*Jz=\|z\|^2>0`$, whereas $`h_\tau z`$ vanishes on $`A_+`$ and hence $`(h_\tau z)^*J(h_\tau z)=-\|h_\tau z\|^2\le0`$. This contradicts $`h_\tau^*Jh_\tau=J`$, so $`\Delta_{A_+}(h_\tau)\ne0`$. Therefore every factor of $`C(h)`$ is nonzero, including when its exponent is zero, and $`C(h)\ne0`$. Dividing the last identity by $`C(h)`$ and distributing the quotient over the finite product proves the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean#L46-L51)

```lean
/-- Circle mean: let the order o be injective with sign +1 first, u K-dominant, F holomorphic of
weight u. The mean over |s| = 1 of F(diag(s^o)h)·∏_{τ,i} s^(−o_i u^τ_i) equals
m^hol_u(h)·F(1), for every h in U(diag ε)^Φ. -/
lemma IsHolOfWeight.circle_mean_holMinorsPi h : ∫ θ : UnitAddCircle, F ((fun _ ↦ diagTorus ε
  (θ.toCircle ^ o ·)) * h) * ∏ τ, ∏ i, ↑((θ.toCircle ^ o i) ^ u τ i)⁻¹ = holMinorsPi ε u h *
  F 1 := by simp [← integral_mul_const]; convert! (hF.mul ho.1 (isHolOfWeight_weightMinors ho.1 1
  (ho.isKDominant_shift hu false))).circle_mean_weightMinors ho.1 (by
  simpa using! ho.isKDominant_shift hu true) _ 1 analyticOnNhd_const using
  2 <;> simp (maxDischargeDepth := 4) [-mul_ite, Pi.add_def, ← weightMinors_ite_eq_zpow, funext_iff]
```
