---
type: lemma
title: "Bound for conjugates of the end period at the trivial twist"
status: draft
source:
  kind: note
depends_on: [grh_boxes_end_weight_data_le, grh_card_std_classes_le_exp_mul_log, grh_principal_level_le_level_of_subgroup, grh_norm_mul_g_prod_pow_mem_modulus, grh_le_of_has_log_bound, grh_end_period_mem, grh_norm_jet_le_of_is_admissible_comb, grh_is_admissible_comb_vacuum_datum, grh_has_log_upper_of_le, grh_card_u1d52a, grh_prod_q_chosen_place, grh_twist_one_spec, grh_sum_diagram_weight_eq_boxes, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound, grh_has_log_bound_index_types, grh_card_infinite_place_e, grh_round_up_mem_icc]
uses_definitions: [grh_grid_datum, grh_is_tidy, grh_data_path, grh_fixed_by_end_levels, grh_weyl_norm_sq, grh_end_to_alg_form, grh_end_period, grh_data_x_2, grh_data_b, grh_end_level, grh_end_weight_data, grh_end_branching, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_space, grh_type_kernel, grh_grid_param, grh_grid_signs, grh_end_index, grh_parameters_c, grh_grid_modulus, grh_end_kernel, grh_end_datum, grh_jet_scale, grh_big_omega, grh_end_block_point, grh_tuple_bound, grh_data_b1, grh_formalization_conventions, grh_data_n1, grh_tower_deg, grh_round_up, grh_data_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endPeriod_le"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "156-184"
  statement_hash: "5c6068aaa30d"
  proof_hash: "6c8763844f9f"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with CM field $`E`$, number of lifts $`m`$, and scales $`x`$ and $`b`$. For the trivial twist $`1\in\mathrm{Twist}^{(m)}`$, let $`\Lambda\in(\mathbb C^{\mathcal S_1})^{*}`$ be a [grid datum](../definitions/grh_grid_datum.md), a complex-linear functional on the space of complex-valued functions of edge tuples. For each $`z\in\{\mathrm{false},\mathrm{true}\}`$, let $`I_z=I_z(0,m)`$ be the [index set](../definitions/grh_grid_index.md) of the end node and let $`y_z`$ be a form on the [grid space](../definitions/grh_grid_space.md) $`V_z(0,m)`$ of type $`e_{-l^{0}_{z,0,m},\,\epsilon^{0}_{z,0,m}}`$, the [product kernel](../definitions/grh_type_kernel.md) for the negative of the [doubled parameter](../definitions/grh_grid_param.md) $`l^{0}_{z,0,m}`$ and the [signs](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,0,m}`$.

Assume that $`\Lambda`$ is [tidy](../definitions/grh_is_tidy.md) of order $`4m+2m^2`$ on the stage-$`m`$ [path edges](../definitions/grh_data_path.md) $`\mathsf E_m`$, that is, it satisfies the equivariance and short-sum conditions for those edges and that order. Assume also that $`y`$ is [fixed by the end levels](../definitions/grh_fixed_by_end_levels.md) for the twist $`1`$, meaning that the attached algebraic form $`\phi_{y_z}`$ given by the [endpoint isomorphism](../definitions/grh_end_to_alg_form.md) is fixed under right translation by the [end level](../definitions/grh_end_level.md) $`K^{\mathrm{end}}_{z,0}`$ of the twist $`1`$ for each $`z`$.

Let $`\sigma`$ be any field automorphism of $`\mathbb C`$, and let $`B\colon\{\mathrm{false},\mathrm{true}\}\to\mathbb R`$. Suppose that for each $`z`$ and every $`h\in G_f(E,I_z)`$, the finite adelic unitary group for the identity form on $`I_z`$, one has
```math
\bigl\|\sigma\circ\phi_{y_z}(h)\bigr\|_{G_{n,\kappa}}^2\le B(z).
```
Here $`\sigma`$ acts on each coordinate, and the [squared Weyl norm](../definitions/grh_weyl_norm_sq.md) is $`\|v\|_{G_{n,\kappa}}^2=\mathrm{Re}(v^*G_{n,\kappa}v)`$ for the integer Weyl Gram matrix $`G_{n,\kappa}`$ of the indicated weight. Then
```math
\left|\sigma\bigl(\mathscr P^{\mathrm{end}}(\Lambda,y)\bigr)\right|
\le \exp(x^{200}b^2)\sqrt{B(\mathrm{false})}\sqrt{B(\mathrm{true})}.
```
The [end period](../definitions/grh_end_period.md) $`\mathscr P^{\mathrm{end}}(\Lambda,y)`$ is $`\Lambda`$ applied to the function of the edge tuple given by the terminal class integral of the two chains of lifts paired by the integer branching matrix, with the second chain evaluated at the end block point. The real square root is zero on negative arguments.

## Proof

Write $`X=\log x`$, $`Y=\log b`$, $`f=|V_E^\infty|`$ for the number of infinite places of $`E`$, $`N_1=N_1(s)`$, and $`n_m=n(m)`$. Put $`d_0=4m+2m^2`$, $`W=b_1r^4`$, and $`H=\exp(x^{99}b^2)`$. Write $`I_{z,j}=I_z(j,m)`$ for the [index set of the end node](../definitions/grh_end_index.md) and $`K_{z,j}=K^{\mathrm{end}}_{z,j}`$ for the end level of the twist $`1`$. By [the bounds at a grid endpoint](grh_boxes_end_weight_data_le.md), for each $`j\le m`$ the index set $`I_{z,j}`$ has size at most $`2n_m`$, and the number of boxes of the weight of grid $`z`$ at that rank is at most $`W`$.

We first record the size estimates. The power condition $`m=2^{k+1}`$, $`s=22(k+1)`$ for a natural number $`k`$ gives $`s\ge22`$ and $`2^s=m^{22}`$. From $`s\le32X`$ we have $`X\ge22/32`$. The scale inequalities give $`Y\ge10^{12}X`$ and $`X\ge100\log Y\ge100`$. In particular $`x\ge e^{100}`$ and $`1\le Y\le b`$. The [parameter constant](../definitions/grh_parameters_c.md) $`c_P`$ contains $`N_0`$ and the absolute value $`|C_d|`$ of the Chowla–Selberg constant among its nonnegative summands. Thus $`N_0,|C_d|\le c_P\le10^{-12}\log Y\le X/10^{14}`$.

The [conductor parameter](../definitions/grh_data_n1.md) is $`N_1=N_0t_s`$, where the [tower degree](../definitions/grh_tower_deg.md) is $`t_s=3^{\lfloor\log_3s\rfloor+5}2^s`$. By item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md), $`3^{\lfloor\log_3s\rfloor}\le s`$ since $`s\ge22`$. Using $`m\le2x^{1/2}`$, we get
```math
0< N_1\le243N_0s\,m^{22}
\le \frac{243\cdot32\cdot2^{22}}{10^{14}}X^2x^{11}\le x^{12}.
```
The last inequality uses $`X^2\le e^X`$ for $`X\ge100`$. For the admissible $`P`$ at exponent $`s`$, the [infinite-place count](grh_card_infinite_place_e.md) gives $`f=t_s\varphi(N_0)\le N_1\le x^{12}`$, since $`\varphi(N_0)\le N_0`$.

Let $`R`$ denote [rounding up to a multiple](../definitions/grh_round_up.md) of $`N_1`$, so the [rounded weight](../definitions/grh_data_b1.md) is $`b_1=R(R(xb)/x)`$. Apply the [rounding interval bound](grh_round_up_mem_icc.md) first to $`xb=e^{X+Y}`$ and then to $`R(xb)/x\ge b=e^Y`$. At each step the upper endpoint is strict by the ceiling inequality $`\lceil t\rceil< t+1`$ for $`t>0`$. Therefore
```math
b\le b_1< b+N_1(1+1/x)\le 2b,
```
where $`N_1(1+1/x)\le2x^{12}\le b`$ follows from $`Y\ge10^{12}X`$ and $`X\ge100`$. In particular $`\exp(Y-2)\le b_1`$, the lower exponent in the [rounded-weight bound, part 19](grh_has_log_bound_scales.md). The [unit bound, part 3](grh_has_log_bound_rules.md) gives $`1`$ upper exponent $`0`$. Since $`0< Y-2`$, the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$. Also $`r=3^{e'+1}\ge1`$ for some $`e'\in\mathbb N`$, so $`W=b_1r^4\ge1`$.

With $`r\le3x^5`$ and $`m\le2x^{1/2}`$, the [rank formula](../definitions/grh_data_n.md) gives
```math
n_m=(r+1-m)+m(5r+1)\le(r+1)+m(5r+1)\le36x^{11/2}\le x^6.
```
The subtraction in the rank formula uses item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Consequently $`2n_m\le x^7`$, $`m\le x`$, $`r^4\le81x^{20}\le x^{21}`$, and $`b_1\le xb`$. The [product rule, part 5](grh_has_log_bound_rules.md) gives $`W\le x^{22}b`$.

Let $`g`$ be the product of the two level primes of $`D`$, let $`q`$ be the cardinality of the residue ring of the [grid modulus](../definitions/grh_grid_modulus.md) $`\mathfrak m_\vartheta`$ of the twist $`\vartheta=1`$, and let $`a=g^{b_1}`$. The twist has empty tame support by [the description of the trivial twist](grh_twist_one_spec.md), so its level norm is one. [The cardinality of the residue ring of the modulus](grh_card_u1d52a.md) and [the product of residue field sizes at the chosen places](grh_prod_q_chosen_place.md) give $`q=g^{fb_1}`$. Both $`a`$ and $`q`$ are positive natural numbers since $`g`$ is a product of primes. The [prime-product bound, part 15](grh_has_log_bound_scales.md) gives $`\log g\le22Y`$. By the [logarithm-of-a-power rule, part 22](grh_has_log_bound_rules.md), $`\log a=b_1\log g`$ and $`\log q=fb_1\log g`$ are each at most $`22Yx^{13}b\le x^{14}b^2`$.

For every $`j\le m`$, [the level norm times a power of the prime product lies in the modulus](grh_norm_mul_g_prod_pow_mem_modulus.md), so $`a`$ lies in the grid modulus. The modulus is a nonzero ideal with no conjugate pair of prime divisors, and $`K_{z,j}`$ is cut out by reduction modulo it. Thus [the inclusion of a principal congruence subgroup in the level defined by reduction](grh_principal_level_le_level_of_subgroup.md) puts the principal level $`K(a)`$ inside $`K_{z,j}`$. As $`a`$ is a nonzero natural number and $`|I_{z,j}|\le2n_m`$, [the exponential bound for standard unitary classes](grh_card_std_classes_le_exp_mul_log.md) applies. Writing $`C_{z,j}=\#\bigl(\Gamma_{I_{z,j},f}\backslash G_f/K_{z,j}\bigr)`$ for the number of standard double cosets, with $`\#`$ as in item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md), we obtain
```math
C_{z,j}\le \exp\bigl(x^{29}(1+\log a)\bigr)\le \exp(x^{44}b^2).
```
Indeed, $`1+\log a\le 2x^{14}b^2\le x^{15}b^2`$. The [exponential rule, part 4](grh_has_log_bound_rules.md) gives upper exponent $`x^{44}b^2`$ for $`\exp(x^{44}b^2)`$ and lower exponent $`x^{99}b^2`$ for $`H`$. Since $`x>1`$ and $`b>0`$, the first exponent is strictly smaller. The [weak logarithmic comparison](grh_le_of_has_log_bound.md) bounds $`\exp(x^{44}b^2)`$ by $`H`$, hence $`C_{z,j}\le H`$.

For a coordinate vector $`v`$, write $`s_\sigma(v)=\sqrt{\|\sigma\circ v\|_{G_{n,\kappa}}^2}`$. We show that each lift step from $`j`$ to $`j+1`$, for $`j< m`$, increases this quantity by a factor of at most $`H`$. Fix an edge tuple $`S`$ and finite adelic points $`h_0,h_1`$ for the two nodes. Let $`J`$ be the map obtained by applying the jet matrix of the [end kernel](../definitions/grh_end_kernel.md) $`k^{\mathrm{end}}_{z,j}`$ to the translate of the [end datum](../definitions/grh_end_datum.md) $`d^{\mathrm{end}}_{z,j}(S)`$ by $`(h_0,h_1)`$ under the kernel representation. Write $`n=|I_{z,j}|`$, $`n'=|I_{z,j+1}|`$, and $`A=nn'`$. Since $`j,j+1\le m`$, [monotonicity of natural-number upper bounds](grh_has_log_upper_of_le.md) transfers the upper exponent $`7X`$ of $`2n_m`$ to both $`n`$ and $`n'`$. The [product rule, part 5](grh_has_log_bound_rules.md) gives $`A\le x^{14}`$. The datum is the scaled vacuum attached to the indicator of the single matrix of $`S`$ on this edge. Every field automorphism fixes its values zero and one. The spaces for the kernel are the standard definite spaces on the two index sets, and the grid modulus meets the ideal conditions above. Thus [the coefficient bound for finite Heisenberg translates of the scaled vacuum](grh_is_admissible_comb_vacuum_datum.md) applies with coefficient bound $`q^A`$, the number of matrices over the residue ring. Its vacuum scaling is the one in the definition of $`d^{\mathrm{end}}_{z,j}`$.

For the two grid characters of $`k^{\mathrm{end}}_{z,j}`$, the kernel definition gives their weights and tame parts. The [end weight data](../definitions/grh_end_weight_data.md) certify the lift-weight condition for the column multiplicities, the target grid character's weight, and the determinant exponent at the source. The kernel uses their finite Weil action followed by the Schur jet at the [Taylor scale](../definitions/grh_jet_scale.md) $`\mathrm{per}_P(s)`$, so part 2 of the [jet estimate for conjugates of theta jets](grh_norm_jet_le_of_is_admissible_comb.md) applies to $`J`$ with both the degree parameter and the factor multiplying that scale equal to one. Set $`u=\log(1/\Omega_{\mathrm{arch}}(P,s))`$, with $`\Omega_{\mathrm{arch}}(P,s)`$ the [constant](../definitions/grh_big_omega.md) $`\Omega`$, and let $`d_{\tau i}`$ be the diagram weight at $`(\tau,i)`$ for target rank $`n'`$. The estimate gives
```math
s_\sigma(Jv)\le q^A\exp\left(c_P(N_1 A+1)^2+fA\log4+\tfrac12\sum_{\tau\in V_E^\infty}\sum_{i=0}^{n-1}\bigl(d_{\tau i}+\log(d_{\tau i}!)+d_{\tau i}u\bigr)\right)s_\sigma(v).
```
The lift weight gives $`n< n'`$ and vanishing column multiplicities at heights strictly between $`n`$ and $`n'`$. Thus [the sum](grh_sum_diagram_weight_eq_boxes.md) of the $`d_{\tau i}`$ equals the number of boxes at the target rank. It is at most $`W`$ since $`j+1\le m`$, and each $`d_{\tau i}`$ is nonnegative. Every factor of $`d_{\tau i}!`$ is at most $`W`$, so $`\log(d_{\tau i}!)\le d_{\tau i}\log W`$, with equality when $`d_{\tau i}=0`$ by $`0!=1`$. For this admissible $`D`$, the [root-discriminant bound, part 2](grh_has_log_bound_index_types.md) gives $`0< x^{10}\le\mathrm{rd}(E)\le x^{12}`$. The defining formula for $`\Omega_{\mathrm{arch}}(P,s)`$ thus gives $`u=\log\mathrm{rd}(E)-C_d-\log(2\pi)`$. Since $`|C_d|\le c_P\le X/10^{14}`$ and $`0<\log(2\pi)<3`$, we have $`0<10X-c_P-3\le u\le12X+c_P\le13X`$. In particular the absolute logarithm $`|u|`$ used to majorize the jet exponent is at most $`13X`$.

The logarithm of the positive multiplier in the jet estimate is at most
```math
A\log q+c_P(N_1A+1)^2+fA\log4+\tfrac W2(1+\log W+13X).
```
The first term is at most $`x^{28}b^2`$ by the bounds on $`A`$ and $`\log q`$. For the second, $`c_P\le b`$ and $`N_1A+1\le x^{26}+1\le x^{27}`$, so it is at most $`x^{54}b^2`$. The third is at most $`x^{27}b^2`$ by $`f\le x^{12}`$ and $`A\le x^{14}`$. For the fourth, $`13X\le x`$ and $`\log W\le W`$, so $`1+\log W+13X\le3x^{22}b`$. The fourth term is therefore at most $`x^{45}b^2`$. Their sum is at most $`4x^{54}b^2\le x^{55}b^2`$. The multiplier has nonnegative logarithm, since $`q\ge1`$ and every term in its exponential is nonnegative. Its logarithm therefore has upper exponent $`55X+2Y`$. For $`\log H=x^{99}b^2`$, the [exponential rule, part 4](grh_has_log_bound_rules.md) gives lower exponent $`99X+2Y`$. Since $`X>0`$, the [weak logarithmic comparison](grh_le_of_has_log_bound.md) bounds the logarithm of the multiplier by $`\log H`$. Exponentiating gives $`s_\sigma(Jv)\le Hs_\sigma(v)`$ uniformly in the tuple and both adelic points.

Apply [the finite-sum decomposition of the end period](grh_end_period_mem.md) with the ring homomorphism underlying $`\sigma`$, complex multiplier one, and the predicate on a vector at node $`(z,j)`$ given by $`s_\sigma(v)\le H^j\sqrt{B(z)}`$. The input hypothesis implies this predicate at $`j=0`$ by monotonicity of the real square root, as taken in item 5 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The jet estimate proves its propagation under every step required by that result. At the last nodes, the [branching matrix](../definitions/grh_end_branching.md) $`B^{\mathrm{end}}`$ satisfies, for any pair of terminal vectors $`v_0,v_1`$,
```math
\bigl|\sigma(v_0^{\mathsf T}B^{\mathrm{end}}v_1)\bigr|\le (W^W)^3s_\sigma(v_0)s_\sigma(v_1).
```
Indeed, the box bound at $`j=m`$ for the true grid allows $`W`$ in condition 1, requirement 3 of the branching certificate, and $`\sigma`$ fixes all entries of $`B^{\mathrm{end}}`$, so it takes the pairing to the pairing of the two coordinatewise images. This gives the required terminal bound with $`R_*=(W^W)^3H^{2m}\sqrt{B(\mathrm{false})}\sqrt{B(\mathrm{true})}`$, including for the two points related by the [end block point](../definitions/grh_end_block_point.md) $`h\mapsto\mathrm{diag}(h,u_\vartheta^{m})`$.

Put $`T=q^{(2n_m)^2}`$, the [cardinality bound](../definitions/grh_tuple_bound.md) $`N_\vartheta`$ at the trivial twist. The conclusion of the finite-sum decomposition expresses the end period as a sum of $`N\prod_z\prod_{0\le j< m+\mathbf 1_{z=\mathrm{false}}}C_{z,j}`$ terms for some natural number $`N\le T^{d_0}`$. Each term has image under $`\sigma`$ of modulus at most $`R_*`$. Applying $`\sigma`$ to this finite sum and taking the triangle inequality gives
```math
\bigl|\sigma(\mathscr P^{\mathrm{end}}(\Lambda,y))\bigr|
\le T^{d_0}H^{4m+1}(W^W)^3\sqrt{B(\mathrm{false})}\sqrt{B(\mathrm{true})}.
```
The class-count factors contribute $`H^{2m+1}`$ because the false grid contributes $`m+1`$ indices and the true grid contributes $`m`$. The triangle inequality also covers an empty sum.

Finally, $`\log T\le x^{28}b^2`$ by $`2n_m\le x^7`$ and the bound on $`\log q`$. The bound $`m\le x`$ gives $`d_0\le x^3`$ and $`4m+1\le x^2`$. Also $`3W\log W\le3W^2\le x^{45}b^2`$. Since $`T,H,W\ge1`$, the [logarithm rules, parts 21 and 22](grh_has_log_bound_rules.md) bound the nonnegative logarithm of the coefficient of the square-root factors:
```math
\log\bigl(T^{d_0}H^{4m+1}(W^W)^3\bigr)
= d_0\log T+(4m+1)\log H+3W\log W
\le (x^{31}+x^{101}+x^{45})b^2\le x^{102}b^2.
```
The last inequality uses $`x\ge3`$. This gives upper exponent $`102X+2Y`$ for that logarithm, while the [exponential rule, part 4](grh_has_log_bound_rules.md) gives $`x^{200}b^2=\exp(200X+2Y)`$ lower exponent $`200X+2Y`$. Since $`X>0`$, the [weak logarithmic comparison](grh_le_of_has_log_bound.md) bounds the logarithm by $`x^{200}b^2`$. Exponentiating and multiplying by the nonnegative square-root factors yields the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L156-L184)

```lean
/-- For the trivial twist, let Λ be tidy of order 4m + 2m² on `Data.path` m, y a pair of
forms as in `Data.FixedByEndLevels`, σ an automorphism of ℂ. If the σ-conjugate values have squared
norms at most B, B′, then |σ(`Data.endPeriod`(Λ, y))| ≤ exp(x²⁰⁰b²)√B√B′. -/
lemma Data.endPeriod_le {Λ : GridDatum 1} {y} (h :
  IsTidy (4 * D.m + 2 * D.m * D.m) (D.path D.m) Λ) (hy : FixedByEndLevels 1 y)
  (σ : ℂ ≃+* ℂ) {B : _ → ℝ} (k : ∀ z g, weylNormSq (σ ∘ (D.endToAlgForm z (y z)).1 g) ≤ B z) :
  ‖σ (endPeriod Λ y)‖ ≤ exp (D.x ^ 200 * D.b ^ 2) * √(B false) * √(B true) := by
  choose a b _ using boxes_endWeightData_le
  let G := (D.x ^ 99 * D.b ^ 2).exp
  have hn z j h : _ ≤ G := (D.card_stdClasses_le_exp_mul_log (K := endLevel 1 z j) (1 * _) (a z h)
    (by with_unfolding_all exact
    Modulus.principalLevel_le_levelOfSubgroup norm_mul_gProd_pow_mem_modulus)).trans
    (by simpa [G] using D.le_of_hasLogBound)
  choose _ q r using endPeriod_mem h hy (fun z j _ v ↦ √(weylNormSq (σ ∘ v)) ≤ G ^ j * √(B z))
    σ.toRingHom (M := 1) (fun x z j o g h v u ↦ have k := ((D.endWeightData z).2.2.1 j).1
    ((P.norm_jet_le_of_isAdmissibleComb
      (P.isAdmissibleComb_vacuumDatum 1 (by simp [apply_ite, ite_le_one])) ..).2 1 k v).trans (by
    rcases D.hasLogUpper_of_le (a z o), D.hasLogUpper_of_le (a z o.le)
    simp_rw [Finset.sum_range, ← sum_prod_type']
    grw [pow_succ' G, mul_assoc G, le_abs_self (log (_ / _)), le_exp_log (_ * 1), ← exp_add,
      (Finset.single_le_sum (by simp) (by simp)).trans
      (k.1.sum_diagramWeight_eq_boxes.trans_le (b z o))]
    gcongr; simpa [G, card_𝔪, prod_q_chosenPlace, twist_one_spec] using D.le_of_hasLogBound))
    (by simp [sqrt_le_sqrt, k]) fun u v ↦ ((D.endBranching.2.1.choose_spec.2.2 _
    (b _ le_rfl) ..).trans (by grw [u, v])).trans_eq' (by simp [entrywise])
  let ⟨v, u, s⟩ := Set.mem_nsmul_iff_sum.1 r
  grw [← s, map_sum, norm_sum_le_of_le _ (by simpa [-univ_bool] using u), Fin.sum_const]
  simp [-Nat.card_eq_fintype_card, ← mul_assoc, mul_right_comm _ √(B false)]
  grw [hn, hn, q, ← le_exp_of_log_le]
  simpa [log_mul, G, NeZero.ne, card_𝔪, prod_q_chosenPlace, twist_one_spec] using
    D.le_of_hasLogBound
  repeat grind
```
