---
type: lemma
title: "Squared Weyl norm bound for restriction to $Y_m$"
status: draft
source:
  kind: note
depends_on: [grh_pi_mul_star, grh_weyl_norm_sq_comp_smul, grh_le_of_has_log_bound, grh_weyl_norm_sq_nonneg, grh_data_n_prime, grh_card_infinite_place_e, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_weyl_norm_sq, grh_restrict_to_y, grh_data_x_2, grh_branch_exp, grh_data_n_2, grh_border_u, grh_data_phi, grh_branching, grh_data_n, grh_data_h, grh_data_e, grh_last_index_equiv, grh_columns_y, grh_kept_columns, grh_reduced_half_gap, grh_parameters_2, grh_data_2, grh_data_y, grh_row_index, grh_data_t, grh_data_kappa, grh_last_entry, grh_alg_form, grh_data_k, grh_data_h2, grh_has_log_bound, grh_parameters_c]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.weylNormSq_restrictToY_le"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "41-51"
  statement_hash: "70e2a83fcad5"
  proof_hash: "9534f998861a"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, let $`\Phi`$ be the [set of infinite places](../definitions/grh_data_phi.md) of $`E`$, let $`m`$ be the number of lifts of $`D`$, write $`n=n_m`$ for the [rank](../definitions/grh_data_n.md) at stage $`m`$, let $`x=\exp(\log x)`$ be the [real parameter](../definitions/grh_data_x_2.md) $`x`$, and let $`N`$ be the [chosen prime level](../definitions/grh_data_n_2.md). Let $`I_{X_m}=\mathrm{Fin}(\max(n-1,0))\sqcup\{*\}`$ and let $`I_{Y_m}`$ be the [index set at stage](../definitions/grh_data_y.md) $`m`$, the disjoint union of the [row index set](../definitions/grh_row_index.md) $`I_Y`$ and $`m`$ copies of $`\mathrm{Fin}(t)`$, where $`t`$ is the [parameter](../definitions/grh_data_t.md) $`t`$ of $`D`$. For a finite index set $`I`$, write $`U_I`$ for the group of invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, with conjugate transpose taken using the CM involution. Let $`\beta:U_{I_{Y_m}}\to U_{I_{X_m}}`$ be the [block-diagonal embedding](../definitions/grh_border_u.md) $`g\mapsto\mathrm{diag}(g,1)`$, reindexed on the first summand using the [chosen bijection](../definitions/grh_last_index_equiv.md) $`I_{Y_m}\simeq\{0,\ldots,n-2\}`$.

Let $`\kappa`$ be the [column count](../definitions/grh_data_kappa.md) of $`D`$, let $`c_Y`$ be the [column count for the weight](../definitions/grh_columns_y.md) on $`Y_m`$, and let $`e_m`$ be the [determinant exponent](../definitions/grh_last_entry.md) at stage $`m`$. The space $`\mathcal A^{\mathrm{sm}}_{a,e}(I)`$ of [algebraic forms](../definitions/grh_alg_form.md) consists of functions on $`U_I`$ valued in the complex Weyl coordinate space of weight $`a`$, with open right stabilizer and left equivariance for the rational unitary group through the standard-space weight representation of weight $`(a,e)`$. Its Weyl coordinates are indexed by families of the chosen standard tableaux, one at each infinite place. Write $`Q_X`$ and $`Q_Y`$ for the [Weyl squared norms](../definitions/grh_weyl_norm_sq.md) on the coordinate spaces for $`(I_{X_m},\kappa)`$ and $`(I_{Y_m},c_Y)`$, with Gram matrices $`G_{I_{X_m},\kappa}`$ and $`G_{I_{Y_m},c_Y}`$, respectively. On either space this quadratic form is $`Q(v)=\mathrm{Re}(\overline v^{\mathsf T}Gv)`$, where $`G`$ is the corresponding integer Weyl Gram matrix.

Let $`A^{\mathrm{br}}`$ be the chosen integer [branching matrix](../definitions/grh_branching.md), viewed over $`\mathbb C`$, and let $`\Phi_\tau:E\hookrightarrow\mathbb C`$ denote the chosen embedding at $`\tau`$. With $`\pi`$ the chosen algebraic integer of $`D`$, the [branching exponent](../definitions/grh_branch_exp.md) $`e^{\mathrm{br}}_\tau`$ and the [normalized restriction](../definitions/grh_restrict_to_y.md) $`\mathrm{Res}^{X_m}_{Y_m}`$ are given by
```math
e^{\mathrm{br}}_\tau=e_m(\tau)+\sum_{1\le j<|I_{X_m}|}\max\!\bigl(\kappa(\tau,j)-\kappa'(j),0\bigr),
```
```math
(\mathrm{Res}^{X_m}_{Y_m}\varphi)(g)=\left(\prod_{\tau\in\Phi}\Phi_\tau(\overline\pi)^{-e^{\mathrm{br}}_\tau}\right)A^{\mathrm{br}}\varphi(\beta(g)),
```
where $`\kappa'(j)`$ is the [number of columns that keep their height](../definitions/grh_kept_columns.md). For every unital ring homomorphism $`\sigma:\mathbb C\to\mathbb C`$, every $`\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa,e_m}(I_{X_m})`$, and every $`g\in U_{I_{Y_m}}`$, one has
```math
Q_Y\bigl(\sigma\circ(\mathrm{Res}^{X_m}_{Y_m}\varphi)(g)\bigr)
\le \exp\!\left(x^{70}-\left(\sum_{\tau\in\Phi}e^{\mathrm{br}}_\tau\right)\log N\right)
Q_X\bigl(\sigma\circ\varphi(\beta(g))\bigr).
```
Here $`\sigma`$ acts coordinatewise, and the integer exponents in the sum and the natural number $`N`$ in the logarithm are viewed as real numbers.

## Proof

Fix $`\sigma,\varphi,g`$, and set $`v=\varphi(\beta(g))`$ and $`T=\prod_{\tau\in\Phi}\Phi_\tau(\overline\pi)^{-e^{\mathrm{br}}_\tau}`$. By the definition of $`\mathrm{Res}^{X_m}_{Y_m}`$, the restricted value is $`TA^{\mathrm{br}}v`$. A unital ring homomorphism fixes integer entries and preserves finite sums and products, so $`\sigma\circ(A^{\mathrm{br}}v)=A^{\mathrm{br}}(\sigma\circ v)`$. Then [the scaling of the Weyl squared norm after composition with a multiplicative map](grh_weyl_norm_sq_comp_smul.md) gives
```math
Q_Y\bigl(\sigma\circ(\mathrm{Res}^{X_m}_{Y_m}\varphi)(g)\bigr)=|\sigma(T)|^2 Q_Y\bigl(A^{\mathrm{br}}(\sigma\circ v)\bigr).
```

For each $`\tau\in\Phi`$, the map $`\psi_\tau(z)=\sigma(\Phi_\tau(\overline z))`$ is the weight embedding $`\sigma\circ\overline{\Phi}_\tau`$. The map $`\psi_\tau`$ is a field embedding because it is a unital homomorphism from the field $`E`$. Complex embeddings of a CM field carry its CM involution to complex conjugation, so $`\psi_\tau(\overline z)=\overline{\psi_\tau(z)}`$. Applying $`\psi_\tau`$ to [the identity](grh_pi_mul_star.md) $`\pi\overline\pi=N`$ therefore gives
```math
|\psi_\tau(\pi)|^2=\psi_\tau(\pi)\overline{\psi_\tau(\pi)}=N.
```
The [chosen level of the admissible datum is prime](grh_data_n_prime.md), so $`N>0`$ and the displayed identity gives $`\psi_\tau(\pi)\ne0`$ for every $`\tau`$. The ring homomorphism $`\sigma`$ preserves inverses of nonzero elements. Consequently, multiplicativity of the complex norm and the law for integer powers of a positive real number give
```math
|\sigma(T)|^2=\prod_{\tau\in\Phi}|\psi_\tau(\pi)|^{-2e^{\mathrm{br}}_\tau}=\exp\!\left(-\left(\sum_{\tau\in\Phi}e^{\mathrm{br}}_\tau\right)\log N\right).
```

To apply the norm estimate for $`A^{\mathrm{br}}`$, let $`\log x`$, $`\log x_1`$ and $`\log b`$ be the stored logarithmic scales of $`D`$, let $`f=|\Phi|`$ be the number of infinite places, let $`k`$ be the [column rank](../definitions/grh_data_k.md), and let $`h`$ be the [gap](../definitions/grh_data_h.md) of $`D`$. We first record the scale bounds used below. By admissibility, choose a natural number $`\ell`$ with $`m=2^{\ell+1}`$ and $`s=22(\ell+1)`$, where $`s`$ is the tower exponent. Since $`s\le32\log x`$, $`22\le s\le32\log x`$, so $`\log x\ge11/16`$. The scale inequalities give $`\log b\ge10^6\log x_1`$ and $`\log x_1\ge10^6\log x>\exp(1)`$, so both logarithms in the following chain are taken at positive arguments. The other scale inequalities give
```math
\log x\ge100\log\log b\ge600\log\log x_1>600.
```
Now the size conditions $`r\in[\exp(5\log x),3\exp(5\log x)]`$ and $`m\in[\exp((\log x)/2),2\exp((\log x)/2)]`$ on the row rank $`r`$ and on $`m`$ give $`r\ge\exp(5\log x)>2\exp((\log x)/2)\ge m`$. Thus $`k=\max(r+1-m,0)\ge1`$ and $`t+1=5r+1\ge2`$. Since $`n=k+m(t+1)\ge1`$, the chosen bijection gives $`|I_{Y_m}|=n-1`$.

For every height $`j`$, put $`c_j=\kappa'(j)`$. For $`k\le j<|I_{Y_m}|`$, the definition of $`c_Y`$ gives $`c_Y(\tau,j)=c_j+\max(\kappa(\tau,j+1)-c_{j+1},0)`$. Here $`j+1\ge2`$ and $`j+1>k`$. The formula for $`\kappa_\tau`$ at height $`j+1`$ therefore gives either zero or $`\max(h-(t+1),0)`$, with the latter value possible only when $`t+1`$ divides $`j+1-k`$. If $`c_j>0`$, then the definition of $`\kappa'`$ gives $`t+1\mid j-k`$ and $`c_j\le h_2\le h`$, where $`h_2`$ is the [half-gap](../definitions/grh_data_h2.md). Since $`t+1\ge2`$, it cannot also divide $`j+1-k`$. In this case $`c_Y(\tau,j)=c_j\le h`$. If $`c_j=0`$, then $`c_Y(\tau,j)\le\kappa(\tau,j+1)\le h`$. This proves the same bound at every height in the indicated interval.

Each term $`j\,c_Y(\tau,j)`$ is thus at most $`nh`$, and there are at most $`n`$ heights in the interval for each place. For the natural number $`L=fn^2h`$ this yields
```math
\sum_{\tau\in\Phi}\sum_{k\le j<|I_{Y_m}|}j\,c_Y(\tau,j)\le L.
```
The norm bound in the definition of $`A^{\mathrm{br}}`$, applied to $`\sigma\circ v`$, now gives
```math
Q_Y\bigl(A^{\mathrm{br}}(\sigma\circ v)\bigr)\le\bigl((L^L)^3\bigr)^2Q_X(\sigma\circ v),
```
where the base of the inner power is the real value of $`L`$ and all three exponents are natural numbers.

Write $`C=((L^L)^3)^2`$ for the real coefficient. If $`L=0`$, the inner power has natural exponent zero, so $`C=1\le\exp(x^{70})`$. For $`L\ge1`$, put $`\xi=\log x`$, $`B=\log b`$ and $`\eta=\log B`$, and let $`c`$ be the [parameter constant](../definitions/grh_parameters_c.md) of $`P`$. We use [logarithmic upper bounds](../definitions/grh_has_log_bound.md) and the corresponding lower bounds.

Write $`P=(N_0,d)`$. Admissibility gives $`18480\mid N_0`$, primality of $`d`$, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. The field $`E`$ is the cyclotomic splitting field attached to $`P`$ and the exponent $`s`$ of $`D`$. The [infinite-place count](grh_card_infinite_place_e.md) therefore gives $`f`$ as the tower degree at $`s`$ times $`\mathrm{tot}(N_0)`$, where $`\mathrm{tot}`$ is Euler's totient function. Since $`N_0\mid 2(d+1)`$ and $`2(d+1)>0`$, we have $`N_0>0`$. In the definition of $`c`$, the chosen witness is a natural number and every other summand is nonnegative, so
```math
1\le\mathrm{tot}(N_0)\le N_0\le c\le e^c.
```
Combining this with the tower-degree bounds gives the exponents for $`f`$. The pairs of upper and lower exponents for $`f`$, $`n=n_m`$ and $`h`$, respectively, are
```math
(11\xi+\eta/5+c,\,11\xi),\qquad
((11/2)\xi+12,\,(11/2)\xi),\qquad
(40\xi+27,\,40\xi)
```
by the [scale bounds, parts 10–11, 13 and 17](grh_has_log_bound_scales.md) for the admissible datum $`D`$.

By the [product and power rules, parts 5, 10, 12 and 14](grh_has_log_bound_rules.md), the real value of $`L=fn^2h`$ has upper exponent $`\alpha=62\xi+\eta/5+c+51`$ and lower exponent $`62\xi`$. The scale inequalities give $`\eta\le\xi/100`$, $`c\le\xi/10^{14}`$ and $`B\ge10^{12}\xi`$. Since $`\xi>600`$, we have $`\alpha\le63\xi`$ and $`\max(\alpha,-62\xi)-99B<0<99+\eta`$. Hence the [logarithm rule, part 18](grh_has_log_bound_rules.md) gives upper exponent $`100+\eta`$ for $`\log L`$.

Since $`L\ge1`$, the coefficient $`C`$ is positive, and the logarithm law for positive bases gives $`\log C=2\bigl(3(L\log L)\bigr)`$. The upper exponents for $`2`$ and $`3`$ are $`2`$ and $`3`$, so the [numeral and product rules, parts 2 and 5](grh_has_log_bound_rules.md) give upper exponent $`\alpha+105+\eta`$ for $`\log C`$. The lower exponent for $`x^{70}=(e^\xi)^{70}`$ is $`70\xi`$ by the [exponential and power rules, parts 4 and 10](grh_has_log_bound_rules.md). Since $`\xi>600`$, these exponents satisfy
```math
\alpha+105+\eta\le63\xi+105+\xi/100<70\xi.
```
The [weak logarithmic comparison](grh_le_of_has_log_bound.md) gives $`\log C\le x^{70}`$. Exponentiating gives $`C\le\exp(x^{70})`$.

Finally, [the nonnegativity of the squared Weyl norm](grh_weyl_norm_sq_nonneg.md) gives $`Q_X(\sigma\circ v)\ge0`$, so replacing the branching coefficient by $`\exp(x^{70})`$ preserves the inequality. Multiplication by the nonnegative factor $`|\sigma(T)|^2`$ and substitution of its computed value give the claimed bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L41-L51)

```lean
lemma Data.weylNormSq_restrictToY_le (σ : ℂ →+* ℂ) φ h : weylNormSq (σ ∘ (D.restrictToY φ).1 h) ≤
  .exp (D.x ^ 70 - (∑ τ, D.branchExp τ : ℝ) * .log D.N) * weylNormSq (σ ∘ φ.1 (D.borderU h)) := by
  have k (τ : D.Φ) := congr(‖weightEmbedding σ τ $D.π_mul_star‖.log)
  erw [weylNormSq_comp_smul]
  simp [← sq, Function.comp_def, σ.map_mulVec, -RingHom.coe_comp] at *
  grw [D.branching.2.2.1 _ (sum_mono fun _ ↦ (sum_le_card_nsmul _ _ (D.n D.m * D.h) ?_).trans
    (mul_le_mul_left (c := D.n D.m) ?_ _)), ← mul_assoc, ← Real.le_exp_of_log_le]
  all_goals simp_all [Real.log_prod, Real.log_mul, @starRingEnd_apply D.E,
    sum_mul, mul_sum, mul_left_comm (2 : ℝ), card_congr D.lastIndexEquiv, prod_eq_zero_iff, -not_or]
  exacts [D.le_of_hasLogBound, by intros; gcongr <;> grind [columnsY, κ, keptColumns,
    reducedHalfGap], by lia]
```
