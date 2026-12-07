---
type: lemma
title: "Principal-minor factorization of a real Weil matrix coefficient"
status: draft
source:
  kind: note
depends_on: [grh_fock_matrix_coeff_eq_real_inner, lib_jacobi_complementary_minor, grh_weight_minors_ite_eq_zpow, grh_neg_sum_abs_le_and_le_sum_abs, grh_weight_minors_eq_det_zpow_mul_prod, grh_weight_minors_add_ite]
uses_definitions: [grh_cm_type_2, grh_hom_signs, grh_real_signs, grh_g_inf_2, grh_pair_hom_inf, grh_principal_minor, grh_neg_count, grh_poly_vector, grh_real_inner, grh_real_pair_weil, grh_hol_minors_pi, grh_real_weil, grh_hol_minors]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "realInner_realPairWeil_eq_holMinorsPi"
  module: "Lib.Weil.Fock.ReproducingFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/ReproducingFormula.lean"
  lines: "36-52"
---

## Statement

Let $`E`$ be a CM field with a [chosen CM type](../definitions/grh_cm_type_2.md), including one complex embedding inducing each infinite place of $`E`$. Let $`n,n'`$ be finite index sets with sign tuples $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. The [product sign tuple](../definitions/grh_hom_signs.md) $`\mathrm{homSigns}(s,s')`$ takes the value $`s'(i)s(j)`$ at $`(i,j)\in n'\times n`$. Write $`\varepsilon`$ for the [sign tuple at infinity](../definitions/grh_real_signs.md) $`\mathrm{realSigns}(E,\mathrm{homSigns}(s,s'))`$, which repeats these signs at every infinite place. Let $`P`$ be a complex multivariate polynomial in these variables, supported only on the variables with sign $`+1`$. Let $`\nu,c`$ be natural-valued tuples and $`\gamma,e`$ integer-valued tuples, all indexed by the infinite places of $`E`$.

For a matrix $`g`$ on this index set, its complex-linear part is the block diagonal matrix $`A_g=\mathrm{diag}(g_{++},\overline{g_{--}})`$ with respect to the positive and negative indices, where the conjugation is entrywise. The substitution $`\mathrm{linSubst}(A)`$ sends $`X_j`$ to $`\sum_i A_{ij}X_i`$. For each $`u=(u_w)_w`$ in the [archimedean unitary group](../definitions/grh_g_inf_2.md) $`G_\infty(E,s)`$, write $`\Delta_{\pm,w}(u)`$ for the [principal minors](../definitions/grh_principal_minor.md) of $`u_w`$ on the sets $`s=\pm1`$. Assume that for every such $`u`$ the [archimedean pair homomorphism](../definitions/grh_pair_hom_inf.md) gives the substitution relation

```math
\mathrm{linSubst}\bigl(A_{\mathrm{pairHomInf}(u^{-1},1)}\bigr)(P)
= \left(\prod_w \Delta_{+,w}(u)^{\nu_w}\Delta_{-,w}(u)^{c_w}\right)P.
```

Write $`\mathrm{negCount}(s')`$ for the [number of negative indices](../definitions/grh_neg_count.md) of $`s'`$. Define the integer weights

```math
v_w(i) = \begin{cases} -\nu_w - c_w - e_w & \text{if } s_i = 1, \\ (|n'| - \mathrm{negCount}(s')) - c_w - e_w & \text{if } s_i = -1, \end{cases}
\qquad
k_w(i) = \begin{cases} -(c_w + \mathrm{negCount}(s')) & \text{if } s_i = 1, \\ 0 & \text{if } s_i = -1, \end{cases}
```

Let $`v_P`$ be the [polynomial Fock vector](../definitions/grh_poly_vector.md) associated to $`P`$. For $`u\in G_\infty(E,s)`$ and $`y\in G_\infty(E,s')`$, let $`C(u,y)=\langle v_P,\mathrm{realPairWeil}_{\gamma,e}(u,y)v_P\rangle`$ be the matrix coefficient of the [real dual-pair Weil representation](../definitions/grh_real_pair_weil.md) in the [Fock pairing](../definitions/grh_real_inner.md). Then for every $`u\in G_\infty(E,s)`$,

```math
C(u, 1) = C(1, 1) \cdot \mathrm{holMinorsPi}(s, v, u) \cdot \overline{\mathrm{holMinorsPi}(s, k, u)},
```

where $`\mathrm{holMinorsPi}`$ is the [product of local minor quotients](../definitions/grh_hol_minors_pi.md) over the infinite places.

## Proof

Fix $`u`$ and put $`g=\mathrm{pairHomInf}(u,1)`$. Unfolding $`\mathrm{realPairWeil}`$ gives the determinant twist $`\prod_w\det(u_w)^{-e_w}`$ times the pairing with the [untwisted Weil operator](../definitions/grh_real_weil.md) $`\mathrm{realWeil}(g)`$. Apply the [Fock matrix coefficient formula](../assets/grh_fock_matrix_coeff_eq_real_inner.md) with constant block label $`d(i)=0`$. The condition on entries with different block labels is vacuous. For each pair of indices of opposite signs, one index is negative, so its partial derivative kills $`P`$. Commutativity of partial derivatives then gives every required vanishing $`\partial_i\partial_j P=0`$ for both copies of $`P`$. With $`\Delta_-(g)`$ the principal minor on $`\varepsilon=-1`$, the formula gives

```math
C(u,1)=\left(\prod_w \det(u_w)^{-e_w}\right)\Delta_-(g)^{-1}
\left\langle v_{\mathrm{linSubst}(A_g^{-1})(P)},v_P\right\rangle.
```

The hypothesis at $`u^{-1}`$ gives $`\mathrm{linSubst}(A_g)(P)=\lambda P`$, where $`\lambda=\prod_w\Delta_{+,w}(u^{-1})^{\nu_w}\Delta_{-,w}(u^{-1})^{c_w}`$. The positive and negative principal minors of a sign-unitary matrix are nonzero. Applying $`\mathrm{linSubst}(A_g^{-1})`$ to this eigenrelation yields $`\mathrm{linSubst}(A_g^{-1})(P)=\lambda^{-1}P`$. The reciprocal eigenvalue multiplies the first polynomial vector and enters the pairing as $`\overline{\lambda^{-1}}`$ by conjugate-linearity. The remaining pairing is $`\langle v_P,v_P\rangle=C(1,1)`$.

Write $`r_-=\mathrm{negCount}(s')`$ and $`r_+=|n'|-r_-`$. At each place $`w`$, the negative block of $`g`$ takes the minor of $`u_w^{-1}`$ on $`s=-1`$ in each positive row of the pair and the minor on $`s=1`$ in each negative row. This follows from the action $`z\mapsto z u_w^{-1}`$, which acts independently on each row. By [Jacobi's complementary minor identity](../library/horn_matrix_analysis/assets/lib_jacobi_complementary_minor.md), the local vacuum reciprocal is

```math
\left(\frac{\Delta_{+,w}(u)}{\det(u_w)}\right)^{-r_+}
\left(\frac{\Delta_{-,w}(u)}{\det(u_w)}\right)^{-r_-}.
```

For a sign-unitary matrix, each principal minor of the inverse is the complex conjugate of the corresponding principal minor. Thus the local factor of $`\overline{\lambda^{-1}}`$ is $`\Delta_{+,w}(u)^{-\nu_w}\Delta_{-,w}(u)^{-c_w}`$. Combining it with the twist and the vacuum reciprocal gives

```math
\frac{\det(u_w)^{r_++r_- -e_w}}
{\Delta_{+,w}(u)^{r_++\nu_w}\Delta_{-,w}(u)^{r_-+c_w}}.
```

Fix a place $`w`$ and write $`D=\det(u_w)`$ and $`\Delta=\Delta_{+,w}(u)`$. For a weight $`\ell`$ equal to $`a`$ on the positive indices and $`b`$ on the negative indices, with $`a\le b`$, put $`M=2\sum_i|\ell(i)|`$. The [local minor quotient](../definitions/grh_hol_minors.md) shifts the positive weights by $`M`$ in its numerator. Its denominator is $`\Delta^M`$ by the [subset-weight formula](grh_weight_minors_ite_eq_zpow.md), since $`M\ge0`$ and $`D\ne0`$.

If both signs occur, the [bound on each weight](grh_neg_sum_abs_le_and_le_sum_abs.md) gives $`a\ge-M/2`$ and $`b\le M/2`$, hence $`a+M\ge b`$. The shifted weight is therefore obtained from the constant weight $`b`$ by raising the positive indices by $`a+M-b`$. The [finite threshold-product formula](grh_weight_minors_eq_det_zpow_mul_prod.md) gives $`D^b`$ for the constant weight, with both bounds equal to $`b`$. By the [rule for raising weights on an upper set](grh_weight_minors_add_ite.md), the shifted numerator is $`D^b\Delta^{a+M-b}`$. The starting weights are equal, the increment is nonnegative, and the thresholds $`b< t\le a+M`$ select precisely the positive indices. Division by $`\Delta^M`$ gives $`D^b\Delta^{a-b}`$ since $`\Delta\ne0`$.

With only positive indices, both weights in the quotient are constant, giving $`D^{a+M}/D^M=D^a`$, and $`\Delta=D`$. With only negative indices the quotient is $`D^b/1`$ and $`\Delta=1`$. For an empty index set every determinant is $`1`$. Thus $`D^b\Delta^{a-b}`$ applies in each case.

For $`v_w`$ the difference $`b-a=r_++\nu_w`$ is nonnegative, so its local factor is $`\det(u_w)^{r_+-c_w-e_w}/\Delta_{+,w}(u)^{r_++\nu_w}`$. For $`k_w`$ we have $`b=0`$ and $`b-a=r_-+c_w\ge0`$, giving $`\Delta_{+,w}(u)^{-(r_-+c_w)}`$. The conjugate of the latter uses $`\overline{\Delta_{+,w}(u)}=\Delta_{-,w}(u)/\det(u_w)`$ by the same two minor identities. Multiplying over the infinite places proves the stated factorization.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/ReproducingFormula.lean#L36-L52)

```lean
lemma realInner_realPairWeil_eq_holMinorsPi (s : n → _) (s' : n' → _) P (hP :
  P ∈ supported ℂ {p | realSigns E (homSigns s s') p = 1}) {ν c : _ → ℕ} γ e (h : ∀ u : GInf E s,
  linSubst (complexLinearPart (pairHomInf (s' := s') (u⁻¹, 1))) P =
  (∏ w, principalMinor (u w) (s · = 1) ^ ν w * principalMinor (u w) (s · = -1) ^ c w) • P) u :
  let v w i := ite (s i = 1) (-ν w : ℤ) ↑(card n' - negCount s') - c w - e w
  let k w i : ℤ := ite (s i = 1) (-(c w + negCount s')) 0
  let C u y := realInner P (realPairWeil (s' := s') γ e (u, y) P)
  C u 1 = C 1 1 * holMinorsPi s v u * conj (holMinorsPi s k u) := by
  simp [holMinorsPi, ite_sub, negCount, ← card_subtype_compl, realPairWeil]
  rw [← fockMatrixCoeff, fockMatrixCoeff_eq_realInner (d := const _ 0),
    ← congrArg (linSubst _) ((inv_smul_eq_iff₀ _).2 (h u⁻¹))]
  any_goals grind [_root_.pderiv_comm,
    pderiv_eq_zero_of_notMem_vars ∘ Set.notMem_subset (MvPolynomial.mem_supported.1 hP)]
  all_goals simp [← linSubst_mul, ← U.principalMinor_coe_inv, ← inv_eq_conj, holMinors_ite_sign,
    one_kronecker, jacobi_complementary_minor, ← fun w ↦ prod_fiberwise' s' fun σ ↦
    principalMinor (u w) (σ * s · = 1) / (u w).1.1.det, zpow_add₀, field,
    zpow_sub₀, div_pow, prod_ne_zero_iff, neg_eq_iff_eq_neg]
```
