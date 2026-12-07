---
type: lemma
title: "Products of harmonic joint highest polynomials give holomorphic Weil coefficients"
status: draft
source:
  kind: note
depends_on: [grh_oscillator_pair_det_twist, grh_pi_tensor_poly_vector, grh_real_weil_pi_tensor, grh_swap_osc_rows_e, grh_norm_apply_le, grh_integrable_mul_kernel, grh_gap_is_hol_of_weight_coeff_map]
uses_definitions: [grh_is_pos_first_order, grh_hc_param_2, grh_fock_dual_pair_std, grh_poly_vector, grh_holomorphic_data, grh_is_joint_highest, grh_real_pair_weil, grh_is_harmonic, grh_lower_op, grh_pair_sign, grh_pi_tensor_2, grh_raise_op, grh_det_twist, grh_exp_u_2, grh_fock_dual_pair_swap, grh_fock_space, grh_hol_coord, grh_is_hol_of_weight, grh_is_unitary_rep_2, grh_osc_rows, grh_pair_fock, grh_real_measure, grh_real_weil, grh_pair_hom_inf]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "prod_mem_holomorphicData"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "57-67"
  statement_hash: "954a1cbabdcc"
  proof_hash: "9eb60b79fd3c"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`W`$ be its set of infinite places. Let $`A`$ and $`R`$ be finite sets indexing columns and rows, respectively. Fix $`s\colon A\to\{1,-1\}`$, $`o\colon A\to\mathbb Z`$, $`u\colon W\to\mathbb Z^A`$, and $`\gamma,e\colon W\to\mathbb Z`$. Assume that $`o`$ is injective and that $`o(a)<o(b)`$ whenever $`s(a)=1`$ and $`s(b)=-1`$.

Let $`(P_w)_{w\in W}`$ be a family of complex polynomials in the variables $`X_{ra}`$ indexed by $`R\times A`$. Let $`(l'_w)_{w\in W}`$ and $`(\nu_w)_{w\in W}`$ be families in $`\mathbb Z^R`$, and let $`(l_w)_{w\in W}`$ be a family in $`\mathbb Z^A`$. The vectors $`l'_w`$ and $`l_w`$ are Harish–Chandra parameters in the doubled convention. Assume that for every $`w\in W`$ and $`a,b\in A`$,

```math
s(a)=s(b)\ \text{and}\ o(a)<o(b)\quad\Longrightarrow\quad l_w(a)<l_w(b).
```

Assume also that for every $`w\in W`$, the polynomial $`P_w`$ is joint highest for the standard Fock dual pair with all-positive row signs, column signs $`s`$, and standard parameters $`\gamma(w),-e(w)`$. Its row and column highest parameters are $`l'_w,-l_w`$, with weights $`\nu_w,u_w`$, respectively.

Explicitly, let $`M_{ra}`$ be multiplication by $`X_{ra}`$ and let $`\partial_{ra}`$ be differentiation in that variable. Set $`(L_{ra},D_{ra})=(M_{ra},\partial_{ra})`$ when $`s(a)=1`$ and $`(L_{ra},D_{ra})=(-\partial_{ra},M_{ra})`$ when $`s(a)=-1`$. The elementary matrix actions are

```math
\begin{aligned}
\rho_w^{\mathrm{row}}(E_{rt})&=\sum_{a\in A} L_{ra}D_{ta}+\delta_{rt}\gamma(w)\,\mathrm{id},\\
\rho_w^{\mathrm{col}}(E_{ab})&=-\sum_{r\in R}D_{ra}L_{rb}+\delta_{ab}(|R|-e(w))\,\mathrm{id},
\end{aligned}
```

where operator products act from right to left. The joint highest condition requires $`P_w\ne0`$, requires $`\partial_{ra}\partial_{rb}P_w=0`$ for every $`r\in R`$ and all $`a,b\in A`$ of opposite signs, and imposes the highest-weight equations for both actions. For an action $`\rho`$ with signs $`t`$, parameter $`\lambda`$, and weight $`\mu`$, these equations are $`\rho(E_{ii})P_w=\mu_iP_w`$ for every $`i`$ and $`\rho(E_{ij})P_w=0`$ whenever $`t(i)=t(j)`$ and $`\lambda_j<\lambda_i`$. Row harmonicity is vacuous because all row signs are positive.

Let $`Q`$ be a complex polynomial in the variables $`X_{w,r,a}`$ indexed by $`W\times(R\times A)`$, and suppose that

```math
Q=\prod_{w\in W}P_w(X_{w,r,a}\mid (r,a)\in R\times A).
```

Use the Fock model on $`\mathbb C^{W\times(R\times A)}`$ with sign $`s(a)`$ at $`(w,r,a)`$, equipped with the $`L^1`$ norm for Lebesgue measure divided by $`\pi^{|W\times(R\times A)|}`$. The polynomial vector is $`v_Q(x)=Q(\zeta(x))\exp(-\sum_{w,r,a}|x_{w,r,a}|^2/2)`$, where $`\zeta(x)_{w,r,a}=\overline{x_{w,r,a}}`$ if $`s(a)=1`$ and $`\zeta(x)_{w,r,a}=x_{w,r,a}`$ if $`s(a)=-1`$. Write $`U(s)`$ for the group of invertible complex matrices $`g`$ on $`A`$ with $`g^*\mathrm{diag}(s)g=\mathrm{diag}(s)`$, and write $`U(1_R)`$ for the unitary group on $`R`$ with all-positive signs. Let $`\Omega_{\gamma,e}`$ be the real Weil representation of $`U(s)^W\times U(1_R)^W`$. At $`(h,y)`$ it acts by the Fock Weil operator for the block-diagonal map with blocks $`Z\mapsto y_wZh_w^{-1}`$, multiplied by $`\prod_{w\in W}(\det y_w)^{\gamma(w)}(\det h_w)^{-e(w)}`$.

Then $`Q\ne0`$ and $`v_Q\in\mathcal F^{\mathrm{hol}}(s,1_R,o,u,\gamma,e)`$. The membership means that for every continuous complex-linear functional $`\ell`$ on the global Fock model, the function $`F_\ell(h)=\ell(\Omega_{\gamma,e}(h,1)v_Q)`$ on $`U(s)^W`$ is holomorphic of weight $`u`$. More precisely, there exists a function $`F'\colon\mathrm{Mat}_{A\times A}(\mathbb C)^W\to\mathbb C`$ such that for every $`h\in U(s)^W`$ and every tuple $`b`$ of invertible complex matrices satisfying $`(b_w)_{ij}=0`$ whenever $`o(j)<o(i)`$, the function $`F'`$ is complex analytic at $`(h_wb_w)_{w\in W}`$ and

```math
F'((h_wb_w)_{w\in W})=\left(\prod_{w\in W}\prod_{a\in A}(b_w)_{aa}^{u_w(a)}\right)F_\ell(h).
```

The diagonal entries of each $`b_w`$ are nonzero by triangularity and invertibility. All products over empty index sets are $`1`$.

## Proof

Each $`P_w`$ is nonzero by the joint highest condition. For fixed $`w`$, substituting $`X_{ra}`$ for $`X_{w,r,a}`$ and zero for every variable at a different place gives a left inverse to the renaming map. Thus every renamed factor is nonzero. The global polynomial ring over $`\mathbb C`$ is an integral domain, so their finite product $`Q`$ is nonzero.

Fix $`w`$. By [Definition A.584](../definitions/grh_fock_dual_pair_std.md) and the definition of the sign of an index pair ([Sign of an index pair](../definitions/grh_pair_sign.md)), the standard Fock dual pair $`T_w`$ with row signs $`1_R`$, column signs $`s`$, and parameters $`\gamma(w),-e(w)`$ has variable signs $`s(a)`$, sign parameter $`\sigma=1`$, and second shift $`|R|-e(w)`$. The column action is the row action of the swapped pair. The matrix-unit formula for this action ([Matrix-unit formula for the column oscillator action](grh_swap_osc_rows_e.md)) has prefactor $`1`$ for both equal and unequal column signs, so it gives the stated operator $`\rho_w^{\mathrm{col}}(E_{ab})`$. The joint highest hypothesis gives $`\rho_w^{\mathrm{col}}(E_{aa})P_w=u_w(a)P_w`$ for every $`a`$.

Suppose $`o(a)<o(b)`$. If $`s(a)=s(b)`$, the order hypothesis gives $`l_w(a)<l_w(b)`$, so $`(-l_w)(b)<(-l_w)(a)`$ and the column highest condition gives $`\rho_w^{\mathrm{col}}(E_{ab})P_w=0`$. If the signs differ, the positive-first ordering gives $`s(a)=1`$ and $`s(b)=-1`$. Then $`a\ne b`$ and $`-D_{ra}L_{rb}=\partial_{ra}\partial_{rb}`$. Every summand of $`\rho_w^{\mathrm{col}}(E_{ab})P_w`$ vanishes by swapped harmonicity. The diagonal equations and these vanishing equations are the $`K`$-highest conditions of weight $`u_w`$ for parameter $`-o`$ and auxiliary signs $`1_A`$.

Set $`\varepsilon(r,a)=s(a)`$ and let $`X`$ be the local Fock model $`\mathcal{F}^{\mathrm{Fock}}_\varepsilon`$ [↗](../definitions/grh_fock_space.md), with normalized measure $`\mu`$ and reproducing kernel $`K`$. The kernel is the product of a phase of modulus one and a Gaussian bounded by $`1`$. The reproducing identity therefore gives $`|f(x)|\leq\|f\|_1`$ for every $`f\in X`$ and every $`x`$. In particular, the $`L^1`$ norm is definite on $`X`$. If $`\sum_j\|f_j\|_1<\infty`$ with $`f_j\in X`$, then $`f(x)=\sum_j f_j(x)`$ converges absolutely for every $`x`$. By Tonelli's theorem, $`\sum_j|f_j|`$ is integrable, so dominated convergence gives convergence of the partial sums to $`f`$ in $`L^1`$. For each $`x`$, the bound $`\sum_j\int |f_j(y)K(y,x)|\,d\mu(y)\leq\sum_j\|f_j\|_1`$ justifies termwise integration. Reproduction of each $`f_j`$ gives

```math
\int f(y)K(y,x)\,d\mu(y)=\sum_j f_j(x)=f(x).
```

Thus $`f\in X`$. Since every absolutely summable series converges in the norm, $`X`$ is a complex Banach space.

For $`g\in U(s)`$ let $`k(g)Z=Zg^{-1}`$. On the coordinates indexed by $`R\times A`$,

```math
(k(g)Z)_{ra}=\sum_{b\in A}(g^{-1})_{ba}Z_{rb}.
```

The matrix entry from $`(t,b)`$ to $`(r,a)`$ is therefore $`\delta_{rt}(g^{-1})_{ba}`$, so $`k(g)=I_R\otimes(g^{-1})^{\mathsf T}`$. With $`v_P`$ the local polynomial vector, set

```math
\pi_w(g)=(\det g)^{-e(w)}\omega^\infty_\varepsilon(k(g)),\qquad
c_w(g)P=\pi_w(g)v_P.
```

This coordinate identification makes $`\pi_w`$ the column component in the determinant-twist lemma with $`\gamma'=-e(w)`$ ([Determinant twists of the row and column Weil actions form an oscillator pair](grh_oscillator_pair_det_twist.md)). Consequently $`\pi_w`$ is a strongly continuous representation by bounded complex-linear operators. For $`Y`$ in the real Lie algebra of $`U(s)`$ and every polynomial $`P`$, it satisfies

```math
\lim_{\delta\to0}\frac{\pi_w(\exp(\delta Y))v_P-v_P}{\delta}
=v_{\rho_w^{\mathrm{col}}(Y)P}
\quad\text{in }X.
```

Fix $`g\in U(s)`$ and $`t\in\mathbb R`$, and put $`g_0=g\exp(tY)`$. The exponential series gives $`\exp((t+\delta)Y)=\exp(tY)\exp(\delta Y)`$ because $`tY`$ and $`\delta Y`$ commute. By the representation law, for real $`\delta\ne0`$,

```math
\frac{c_w(g\exp((t+\delta)Y))P-c_w(g\exp(tY))P}{\delta}
=\pi_w(g_0)\frac{\pi_w(\exp(\delta Y))v_P-v_P}{\delta}.
```

Since $`\pi_w(g_0)`$ is bounded and fixed, the right-hand side converges in $`X`$ to $`\pi_w(g_0)v_{\rho_w^{\mathrm{col}}(Y)P}=c_w(g_0)(\rho_w^{\mathrm{col}}(Y)P)`$. This is the coefficient-map derivative at $`t`$. Each $`c_w(g)`$ is complex-linear because both $`P\mapsto v_P`$ and $`\pi_w(g)`$ are complex-linear. Strong continuity gives continuity of $`g\mapsto c_w(g)P`$ for every $`P`$.

Fix a continuous complex-linear functional $`\ell`$ on the global Fock model. The product map $`\bigotimes_{w\in W}`$ ([Continuous multilinear product map for Fock spaces](../definitions/grh_pi_tensor_2.md)) sends $`(v_w)_{w\in W}`$ to $`x\mapsto\prod_{w\in W}v_w(x_w)`$, where $`x_w`$ is the block of $`x`$ at $`w`$. It is jointly continuous and complex-multilinear, so $`\Lambda=\ell\circ\bigotimes_{w\in W}`$ is a continuous complex-multilinear form on $`X^W`$. Apply [Coefficients of K-highest vectors are holomorphic of their weight](grh_gap_is_hol_of_weight_coeff_map.md) with $`n=A`$, $`\Phi=W`$, order $`o`$, actual signs $`s`$, auxiliary signs $`1_A`$, the local polynomial space as $`M`$, the actions $`\rho_w^{\mathrm{col}}`$, highest vectors $`P_w`$, maps $`c_w`$, and form $`\Lambda`$. The injectivity of $`o`$, the highest-weight equations, the coefficient-map derivative identity, and the continuity just proved give its hypotheses. Thus $`h\mapsto\Lambda((c_w(h_w)P_w)_{w\in W})`$ is holomorphic of weight $`u`$. The auxiliary sign matrix is $`I_A`$, which commutes with every matrix, so the extension and weight identity in [Definition A.586](../definitions/grh_is_hol_of_weight.md) apply to every pair $`(h,b)`$ in the statement.

By the polynomial-vector tensor identity (The tensor product $`\bigotimes_{w\in W}`$ of polynomial vectors is the polynomial vector of the product of renamed polynomials [↗](grh_pi_tensor_poly_vector.md)) and the definition of $`Q`$, we have $`v_Q=\bigotimes_{w\in W}v_{P_w}`$. By [Definition A.255](../definitions/grh_real_pair_weil.md), the global Weil operator at $`(h,1)`$ has block maps $`k(h_w)`$ and scalar $`\prod_{w\in W}(\det h_w)^{-e(w)}`$. By block-diagonal equivariance ([Block-diagonal equivariance of finite Fock tensors under the real Weil representation](grh_real_weil_pi_tensor.md)), the untwisted global operator applies the local Weil operator to each tensor argument. By multilinearity, the scalar factors enter their corresponding local arguments, giving

```math
\Omega_{\gamma,e}(h,1)v_Q
=\bigotimes_{w\in W}\bigl(\pi_w(h_w)v_{P_w}\bigr).
```

Applying $`\ell`$ identifies $`F_\ell(h)`$ with $`\Lambda((c_w(h_w)P_w)_{w\in W})`$. Since $`\ell`$ was arbitrary, $`v_Q\in\mathcal F^{\mathrm{hol}}(s,1_R,o,u,\gamma,e)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L57-L67)

```lean
/-- Known result: Harmonic highest vectors for (U(p,q), U(n)) give holomorphic vectors. -/
lemma prod_mem_holomorphicData (ho : IsPosFirstOrder s o) {P l' ν : _ → _} {l : _ → HCParam s} (hl :
  ∀ w a b, s a = s b → o a < o b → l w a < l w b) (h : ∀ w, (std (R := n') 1 s (γ w)
  (-e w)).IsJointHighest (l' w) (-l w) (P w) (ν w) (u w)) {Q} (q : Q = ∏ w, (P w).rename (w, ·)) :
  Q ≠ 0 ∧ polyVector _ Q ∈ holomorphicData s 1 o u γ e := ⟨by simp_all [IsJointHighest,
  prod_eq_zero_iff, Prod.mk_right_injective], fun ℓ ↦ by simpa [q, realPairWeil, pairHomInf,
  realWeil_piTensor, ← piTensor.map_smul_univ, ← prod_inv_distrib, ← piTensor_polyVector] using!
  (HCParam.IsKHighest.isHolOfWeight_coeffMap ho.1 (h · |>.2.1.imp_right fun k a b ↦ by
  obtain ⟨⟨⟩, ⟨⟩⟩ := units_eq_one_or (s a), units_eq_one_or (s b) <;> simp_all [↓k, IsPosFirstOrder,
    lt_asymm, swap_oscRows_E, pairSign, raiseOp, lowerOp, IsHarmonic, IsJointHighest]; aesop)
  (fun _ ↦ oscillatorPair_detTwist.column_rep.derives.isCoeffMap 1) (ℓ.compContinuousMultilinearMap
  _) fun _ _ ↦ oscillatorPair_detTwist (γ := 0).column_rep.unitary_rep.1 _)⟩
```
