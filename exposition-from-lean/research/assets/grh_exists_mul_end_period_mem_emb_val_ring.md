---
type: lemma
title: "A uniform denominator bound for the end period"
status: draft
source:
  kind: note
depends_on: [grh_boxes_end_weight_data_le, grh_end_period_mem, grh_mem_raises_of_dvd, grh_smul_vacuum_datum_mem_standard_data, grh_norm_mul_g_prod_pow_mem_modulus, grh_le_of_has_log_bound, grh_generator_spec, grh_n1_mul_alpha_mem, grh_inv_alpha_mem, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_upper_of_le_of_nonneg, grh_card_infinite_place_e]
uses_definitions: [grh_data_x_2, grh_data_b, grh_grid_datum, grh_is_tidy, grh_data_path, grh_fixed_by_end_levels, grh_weyl_gauge, grh_end_det_exp, grh_end_to_alg_form, grh_end_period, grh_end_branching, grh_g_prod, grh_data_b1, grh_data_n1, grh_end_kernel, grh_end_datum, grh_end_pairing, grh_end_block_point, grh_grid_modulus, grh_flip_scalar, grh_weil_data, grh_parameters_2, grh_data_2, grh_grid_space, grh_type_kernel, grh_grid_param, grh_grid_signs, grh_end_level, grh_grid_index, grh_end_weight_data, grh_parameters_c, grh_integral_away, grh_raises, grh_jet_scale, grh_data_f, grh_data_n, grh_tower_deg, grh_modulus_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_mul_endPeriod_mem_embValRing"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "120-151"
  statement_hash: "8f2bebb494ef"
  proof_hash: "0074f4a86b5b"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with CM field $`E`$, number of lifts $`m`$, and scales $`x`$ and $`b`$. There exists a positive integer $`N`$ with $`N\le \exp(x^{99}b^2)`$ having the following property.

For every $`m`$-fold twist $`\vartheta`$ of $`D`$, every $`n\in\mathbb N`$, every grid datum $`\Lambda`$ for $`\vartheta`$, and every family $`y=(y_z)_{z\in\{\mathrm{false},\mathrm{true}\}}`$, take $`y_z`$ in the space of forms on the [grid space](../definitions/grh_grid_space.md) $`V_z(0,m)`$ of type $`e_{-l^{0}_{z,0,m},\,\epsilon^{0}_{z,0,m}}`$, the [product kernel](../definitions/grh_type_kernel.md) for the negative of the [doubled parameter](../definitions/grh_grid_param.md) $`l^{0}_{z,0,m}`$ and the [signs](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,0,m}`$. For every prime $`p\in\mathbb N`$ and every ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$, suppose that $`\Lambda`$ is [tidy](../definitions/grh_is_tidy.md) of order $`n`$ on the stage-$`m`$ [path edges](../definitions/grh_data_path.md) $`\mathsf E_m`$, that the algebraic form $`\phi_{y_z}`$ attached to $`y_z`$ by the [endpoint isomorphism](../definitions/grh_end_to_alg_form.md) is fixed by right translation by the [end level](../definitions/grh_end_level.md) $`K^{\mathrm{end}}_{z,0}`$ of $`\vartheta`$ for each $`z`$, and that $`\gcd(p,\mathrm N(\vartheta))=1`$, where $`\mathrm N(\vartheta)=\prod_{w\in Q(\vartheta)}\#k_w`$ and $`k_w`$ is the residue field at $`w`$. Write $`I_{z,j}=I_z(j,m)`$ for the [index set](../definitions/grh_grid_index.md) of the end node and let $`(\kappa_z,e_{z,j})=(\kappa^{\mathrm{end}}_z,e^{\mathrm{end}}_{z,j})`$ be the weight at that node, given by the [end weight data](../definitions/grh_end_weight_data.md) and the [determinant exponent](../definitions/grh_end_det_exp.md). Suppose also that for every $`z\in\{\mathrm{false},\mathrm{true}\}`$ and every $`h\in G_f(E,I_{z,0})`$, the [Weyl gauge](../definitions/grh_weyl_gauge.md) for the weight $`(\kappa_z,e_{z,0})`$ satisfies
```math
\lVert\phi_{y_z}(h)\rVert_{\iota_p,h}\le 1.
```
Here $`G_f(E,I)`$ is the finite adelic unitary group of the identity form on the index set $`I`$. The gauge is the maximum coordinate $`p`$-adic norm after applying $`\iota_p`$ to the vector and acting by $`h^{-1}`$ in the Weyl representation, with the matrix at each infinite place $`\tau`$ mapped by the finite adelic extension of $`a\mapsto\iota_p(\Phi_\tau(\bar a))`$. Then
```math
N\mathscr P^{\mathrm{end}}(\Lambda,y)\in\mathcal O_{\iota_p},\qquad
\mathcal O_{\iota_p}=\{c\in\mathbb C:|\iota_p(c)|_p\le 1\}.
```
The grid datum is a complex linear functional on functions of the edge tuples modulo the grid modulus. The [end period](../definitions/grh_end_period.md) $`\mathscr P^{\mathrm{end}}(\Lambda,y)`$ applies $`\Lambda`$ to the class integral of the bilinear pairing of the two terminal chain values, with the second value evaluated at the [end block point](../definitions/grh_end_block_point.md) $`\mathrm{diag}(h,u_\vartheta^{m})`$ when the first is evaluated at $`h`$.

## Proof

Let $`g`$ be the product of the two level primes of $`D`$, let $`f=\#V_E^\infty`$ be the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, and write $`n_m=n(m)`$ for the [rank at the last lift](../definitions/grh_data_n.md). Write $`s`$ and $`r`$ for the tower exponent and rank of $`D`$, $`b_1`$ for its [first rounded weight](../definitions/grh_data_b1.md), $`N_1=N_1(s)`$ for its [conductor parameter](../definitions/grh_data_n1.md), and $`d`$ for the prime of $`P`$. Put $`G=g^{b_1}`$ and $`H=GN_1`$. Let $`B^{\mathrm{end}}`$ be the integer [branching matrix](../definitions/grh_end_branching.md) and choose the integer exponents $`L_\tau`$ given by its determinant covariance identity. The associated bilinear [end pairing](../definitions/grh_end_pairing.md) is $`\langle v',v\rangle_{\mathrm{end}}=(v')^{\mathsf T}B^{\mathrm{end}}v`$. For each grid $`z`$ and step $`j`$, set $`K_{z,j}=\mathrm{boxes}(\kappa_z,\#I_{z,j})`$, the [number of boxes in columns of height strictly below the cutoff](../definitions/grh_boxes.md), with cutoff $`\#I_{z,j}`$. By [the bounds at a grid endpoint](grh_boxes_end_weight_data_le.md), for $`0\le j\le m`$ we have
```math
\#I_{z,j}\le 2n_m,\qquad K_{z,j}\le b_1r^4,\qquad |e_{z,j}(\tau)|\le\lceil20b\rceil.
```
The bound accompanying the covariance identity gives $`|L_\tau|\le K_{\mathrm{true},m}+|e_{\mathrm{true},m}(\tau)|`$. Define the positive integers
```math
\nu=G^{2f(2n_m)^2}(Gd)^{b_1r^4},\qquad
N=\nu^{2m}\prod_{\tau\in V_E^\infty}H^{m|L_\tau|}.
```
All bases are positive since $`g`$ is a product of primes, $`N_1`$ is nonzero, and $`d`$ is prime. The matrix, exponents, and integers used to define $`N`$ depend only on $`P`$ and $`D`$.

To bound $`N`$, put $`X=\log x`$, $`B=\log b`$, $`T=\log B`$, and let $`c_P`$ be the [parameter constant](../definitions/grh_parameters_c.md). The [admissible data](../definitions/grh_data_2.md) give $`22\le s\le32X`$, $`B\ge10^{12}X`$, and $`10^{12}c_P\le T\le X/100`$. In particular, $`B\ge10^{12}(22/32)>e^{10}`$ and $`X>1000`$.

For this datum, [parts 4, 5, 13 and 19 of the scale bounds](grh_has_log_bound_scales.md) give upper exponents $`X/2+2`$, $`5X+3`$, $`5.5X+12`$ and $`B+2`$ for $`m,r,n_m`$ and $`b_1`$, respectively. Since $`X>1000`$, these are at most $`X`$, $`6X`$, $`6X`$ and $`B+X`$, respectively.

For the bound on $`f`$, apply the [count of infinite places in the cyclotomic tower](grh_card_infinite_place_e.md) to $`P`$ and its tower at $`s`$, since $`E`$ is the field attached to $`P`$ at that exponent. It gives $`f=t_s\varphi(N_0)`$, where $`t_s`$ is the [tower degree](../definitions/grh_tower_deg.md) and $`\varphi`$ is Euler's totient function. The parameter constant is $`N_0`$ plus nonnegative terms, so $`\varphi(N_0)\le N_0\le c_P\le e^{c_P}`$. With the upper exponent $`11X+T/5`$ for $`t_s`$, this gives the upper exponent $`11X+T/5+c_P`$ for $`f`$ in [parts 10 and 11 of the scale bounds](grh_has_log_bound_scales.md). Since $`T\le X/100`$ and $`c_P\le T/10^{12}`$, we have $`T/5+c_P\le (1/5+10^{-12})X/100< X`$, so $`f\le x^{12}`$.

[Part 15 of the scale bounds](grh_has_log_bound_scales.md) gives upper and lower exponents $`22B`$ and $`20B`$ for $`g`$. The [logarithm rule, part 18](grh_has_log_bound_rules.md) gives $`\log g`$ upper exponent $`\max\{99+T,\max(22B,-20B)-99B\}+1`$. Since $`B>0`$ and $`10< T\le X/100`$, this equals $`100+T< X`$. Each of the two level primes is congruent to $`1`$ modulo $`N_1d`$, so $`N_1d`$ divides the positive integer obtained by subtracting one from either prime. Thus $`1\le N_1,d\le g`$. In particular, $`0\le\log N_1,\log d\le\log g`$, so the [upper-bound transfer for nonnegative reals](grh_has_log_upper_of_le_of_nonneg.md) gives upper exponent $`X`$ for both logarithms.

By [the rules for constants, products, sums, powers and logarithms, parts 2, 4–6, 10, 21 and 22](grh_has_log_bound_rules.md), $`\log G=b_1\log g`$ has upper exponent $`B+2X`$. Adding $`\log N_1`$ or $`\log d`$ gives $`\log H`$ and $`\log(Gd)`$ upper exponent $`B+2X+1\le B+3X`$. The factor $`2f(2n_m)^2`$ has upper exponent $`24X+6\le27X`$, and $`b_1r^4`$ has upper exponent $`B+25X`$. Since $`b\ge1`$, the natural ceiling satisfies $`\lceil20b\rceil\le21b\le xb`$, with upper exponent $`B+X`$. The bounds on the branching exponents and terminal boxes now give $`|L_\tau|\le b_1r^4+\lceil20b\rceil`$ for every $`\tau`$, with upper exponent $`B+25X+1\le B+26X`$.

All bases are positive, so the logarithms of the defining products are
```math
\begin{aligned}
\log\nu&=2f(2n_m)^2\log G+b_1r^4\log(Gd),\\
\log N&=m\sum_{\tau\in V_E^\infty}\bigl(|L_\tau|\log H\bigr)+2m\log\nu.
\end{aligned}
```
The two terms of $`\log\nu`$ have upper exponents $`B+29X`$ and $`2B+28X`$, so their sum has upper exponent at most $`2B+30X`$. The sum over the infinite places has $`f`$ terms, with upper exponent $`12X`$ for its cardinality. Every summand $`|L_\tau|\log H`$ has upper exponent $`(B+26X)+(B+3X)=2B+29X`$. By [the finite-sum rule, part 20](grh_has_log_bound_rules.md), the upper exponent of the sum is at most $`2B+41X`$. The factor $`m`$ adds at most $`X`$, giving the first term of $`\log N`$ upper exponent $`2B+42X`$. The second term has upper exponent $`2B+31X+2`$. Their sum has upper exponent at most $`2B+43X`$. The lower exponent of $`x^{99}b^2`$ is $`2B+99X`$ by the exponential, power and product rules. Since $`X>0`$, the [weak comparison of logarithmic bounds](grh_le_of_has_log_bound.md) gives $`\log N\le x^{99}b^2`$.
Exponentiating proves the size bound.

Fix the twist, datum, forms, prime, and embedding in the statement, and put $`q=\mathrm N(\vartheta)`$; let $`\mathfrak m_\vartheta`$ be the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta`$. Define a predicate on the stage-$`j`$ vectors by
```math
S(z,j,h,v)\quad\Longleftrightarrow\quad
\lVert\nu^jv\rVert_{\iota_p,h}\le1\ \text{for the weight }(\kappa_z,e_{z,j}).
```
At $`j=0`$ this is precisely the hypothesis on $`\phi_{y_z}`$. To verify propagation along an edge, fix an edge tuple $`A`$, a grid $`z`$, and $`j< m`$. Let $`F=d^{\mathrm{end}}_{z,j}(A)`$ be the [end datum](../definitions/grh_end_datum.md), let $`k=k^{\mathrm{end}}_{z,j}`$ be the [end kernel](../definitions/grh_end_kernel.md) of $`\vartheta`$, and set $`a_j=2f\,\#I_{z,j+1}\,\#I_{z,j}`$. By [the membership of the level norm times a power of the prime product in the modulus](grh_norm_mul_g_prod_pow_mem_modulus.md), the integer $`qG`$ belongs to the ideal of $`\mathfrak m_\vartheta`$. The residue-matrix function used in $`F`$ is the indicator of the matrix of $`A`$ on this edge, so its values $`0`$ and $`1`$ lie in the ring $`\mathbb C^{\mathrm{int},q}`$ of [complex numbers integral away](../definitions/grh_integral_away.md) from $`q`$. Since $`p`$ is coprime to $`q`$, [the standard-data membership of scaled vacuum data](grh_smul_vacuum_datum_mem_standard_data.md) gives that $`G^{a_j}F`$ belongs to the standard data with parameter $`G`$. Here $`F`$ already includes the vacuum scaling in the definition of $`d^{\mathrm{end}}_{z,j}`$, and the exponent $`a_j`$ uses the cardinality of the product of the two index sets.

We have $`a_j\le 2f(2n_m)^2`$ and $`K_{z,j+1}\le b_1r^4`$, so $`G^{a_j}(Gd)^{K_{z,j+1}}`$ divides $`\nu`$. Apply [the gauge-raising criterion under divisibility](grh_mem_raises_of_dvd.md) with standard-data parameter $`G`$, input multiplier $`G^{a_j}`$, output multiplier $`\nu`$, and scalar $`c=1`$, whose $`p`$-adic norm is one. The lift-weight and character hypotheses are the certificates used to define $`k`$, with its given level and scale $`1\cdot\mathrm{per}_P(s)`$ for the [Taylor expansion scale](../definitions/grh_jet_scale.md). The result is $`\nu F\in S^{\le 1}_k(1,1)`$, the set of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`1`$. By the definition of this set, for all successive adelic points $`h,h'`$ the output of the jet map for $`\nu F`$ at $`(h,h')`$ has gauge at $`h'`$ at most the input gauge at $`h`$. Apply this to $`\nu^jv`$. Linearity of the kernel representation $`\omega_k`$ and of the jet map in the datum and the vector gives the output $`\nu^{j+1}\mathcal J_k(\omega_k(h,h')F)v`$, where $`\mathcal J_k`$ is the jet matrix of $`k`$. This proves the propagation required by [the finite-sum decomposition of the end period](grh_end_period_mem.md).

For the terminal condition, let $`t`$ be the chosen finite idele generator of $`\mathfrak m_\vartheta`$ and let $`\alpha`$ be the Weil idele of $`P`$ at $`s`$. Put $`w=\overline{t\alpha}/(t\alpha)`$. By the definitions of the [flip scalar](../definitions/grh_flip_scalar.md) $`\mathsf f_{\mathfrak m}`$ and of the end block point, the terminal block point above $`h`$ is the reindexed block diagonal element $`h^\sharp=\mathrm{block}(h,w^m)`$, with a one-dimensional last block. Since $`qG`$ is in the ideal of $`\mathfrak m_\vartheta`$, its diagonal image reduces to zero under the [modulus reduction](../definitions/grh_modulus_reduction.md), which extends the quotient map on $`\mathcal O_E`$. By [the defining property of the generator](grh_generator_spec.md), $`qG/t\in\widehat{\mathcal O}_E`$, the ring of integral finite adeles. The generator $`t`$ is integral, and [the integrality](grh_n1_mul_alpha_mem.md) of $`N_1\alpha`$ and of $`\alpha^{-1}`$ [↗](grh_inv_alpha_mem.md) give $`N_1\alpha,\alpha^{-1}\in\widehat{\mathcal O}_E`$. Because conjugation preserves this ring, we obtain
```math
u_0=qHw=(qG/t)\,\overline{tN_1\alpha}\,\alpha^{-1}\in\widehat{\mathcal O}_E,
\qquad \overline{u_0}=qHw^{-1}\in\widehat{\mathcal O}_E.
```
Write $`\widehat\sigma_\tau`$ for the finite adelic extension of $`a\mapsto\iota_p(\Phi_\tau(\bar a))`$. The extension evaluates a finite adele at the finite place induced by the embedding and applies the extension of the embedding to the completion. The pulled-back $`p`$-adic valuation is equivalent to the local valuation, so the images of the integral adeles $`u_0`$ and $`\overline{u_0}`$ have norm at most one. Also $`|q|_p=1`$ since $`p`$ is coprime to $`q`$. Thus both $`H\widehat\sigma_\tau(w)`$ and $`H\widehat\sigma_\tau(w)^{-1}`$ have norm at most one. For either sign of $`L_\tau`$, taking a nonnegative power of the corresponding quantity yields
```math
\big|H^{m|L_\tau|}\widehat\sigma_\tau(w)^{mL_\tau}\big|_p\le1.
```

Suppose $`S(\mathrm{false},m,h,v')`$ and $`S(\mathrm{true},m,h^\sharp,v)`$. Let $`a'`$ and $`a`$ be the coordinate vectors used to compute those two gauges, obtained by applying $`\iota_p`$ to $`\nu^mv'`$ and $`\nu^mv`$ and then acting by the respective Weyl matrices at $`h^{-1}`$ and $`(h^\sharp)^{-1}`$ via the maps $`\widehat\sigma_\tau`$. All their coordinates lie in the unit ball of $`\mathbb C_p`$. The integer matrix $`B^{\mathrm{end}}`$ also has entries in that ball. The ultrametric inequality and closure under multiplication therefore imply $`|(a')^{\mathsf T}B^{\mathrm{end}}a|_p\le1`$. Apply the covariance identity of $`B^{\mathrm{end}}`$ over $`\mathbb C_p`$ to $`h^{-1}`$ and the one-dimensional block $`w^{-m}`$. The inverse block point is $`\mathrm{block}(h^{-1},w^{-m})`$, so the determinant factor in that identity is $`\prod_\tau\widehat\sigma_\tau(w)^{-mL_\tau}`$. Using bilinearity and moving this factor to the other side gives
```math
\iota_p\big(N\langle v',v\rangle_{\mathrm{end}}\big)
=\left(\prod_{\tau\in V_E^\infty}H^{m|L_\tau|}\widehat\sigma_\tau(w)^{mL_\tau}\right)(a')^{\mathsf T}B^{\mathrm{end}}a.
```
Every factor on the right has norm at most one. This supplies the terminal condition.

Apply the finite-sum decomposition of the end period with $`S`$ as above, normed field $`\mathbb C_p`$, homomorphism $`\iota_p`$, complex multiplier $`N`$, and radius $`1`$. The tidiness and level hypotheses, the initial gauge bounds, propagation, and the terminal condition give an integer $`A_0\in\mathbb N`$ such that $`\mathscr P^{\mathrm{end}}(\Lambda,y)`$ belongs to the following repeated sumset, with the natural number in parentheses giving the number of summands
```math
\left(A_0\prod_{z\in\{\mathrm{false},\mathrm{true}\}}
  \prod_{0\le j< m+\mathbf 1_{z=\mathrm{false}}}
  \#\bigl(\Gamma_{I_{z,j},f}\backslash G_f/K^{\mathrm{end}}_{z,j}\bigr)\right)
\cdot\{c\in\mathbb C:|\iota_p(Nc)|_p\le1\}.
```
Here $`\Gamma_{I_{z,j},f}\backslash G_f/K^{\mathrm{end}}_{z,j}`$ is the set of standard classes at the end level. The set on the right of the scalar is the inverse image of the additive subgroup $`\mathcal O_{\iota_p}`$ under multiplication by $`N`$. It is an additive subgroup and hence contains every finite sum of its elements, including the empty sum. The end period therefore belongs to that inverse image, which is exactly the claimed integrality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L120-L151)

```lean
/-- Some integer 0 < N ≤ exp(x⁹⁹b²) makes N·`endPeriod Λ y` integral at every p prime to N(Q), for
tidy Λ on `Data.path` m and p-integral forms y as in `Data.FixedByEndLevels`. -/
lemma Data.exists_mul_endPeriod_mem_embValRing : ∃ N ≠ (0 : ℕ), N ≤ exp (D.x ^ 99 * D.b ^ 2) ∧
  ∀ {ϑ n} {Λ : GridDatum ϑ} {y p} [Fact p.Prime] [PadicPlace p], IsTidy n (D.path D.m) Λ →
  FixedByEndLevels ϑ y → p.Coprime ϑ.levelNorm → (∀ z g, weylGauge _
  (endDetExp z 0) g ((D.endToAlgForm z (y z)).1 g) ≤ 1) → N * endPeriod Λ y ∈ embValRing :=
  D.endBranching.2.1.elim fun L ⟨B, C, _⟩ ↦ by
  choose a b c using boxes_endWeightData_le
  use (∏ τ, (D.gProd ^ D.b₁ * D.N₁) ^ (D.m * (L τ).natAbs)) * (?ν ^ D.m) ^ 2, ?_, le_exp_of_log_le
    ?_, fun h hy q k ↦ (embValRing.toAddSubgroup.comap (.mulLeft _)).nsmul_subset .rfl
    (endPeriod_mem h hy (fun z j g v ↦ weylGauge _ (D.endDetExp z j) g (((?ν : ℂ) • ·)^[j] v) ≤ 1)
    ιₚ (fun _ _ _ j g h v ↦ .trans (by
    simpa [endKernel] using P.mem_raises_of_dvd (endDatum ..)
      (P.smul_vacuumDatum_mem_standardData norm_mul_gProd_pow_mem_modulus (by
    simp [ite_mem]) q) embValRing.one_mem (by grw [card_prod, b, a, a]; use 1; exacts
              [j.le, j, j]) g h ((_ : ℂ) • v))) k fun {g _ _} a b ↦ ?_).choose_spec.2
  iterate 2 simp [log_prod, log_mul, NeZero.ne, Finset.prod_eq_zero_iff, -Nat.cast_natAbs]
  grw [C, b, c] <;> simp; simpa using D.le_of_hasLogBound
  erw [Nat.cast_mul, mul_assoc, Nat.cast_pow, sq, ← smul_eq_mul (_ * _), mul_smul, ← map_smul,
    ← D.endPairing.map_smul₂, map_mul, ιₚ.map_dotProduct, Nat.cast_pow]
  simp only [map_natCast, comp_def, ιₚ.map_mulVec, smul_iterate, mulVecLin_apply, weylGauge,
    ← map_inv, Matrix.map_map, map_intCast, endBlockPoint,
    pi_norm_le_iff_of_nonneg one_pos.le] at a b ⊢
  rw [← (Units.inv_mul_eq_iff_eq_mul _).2 (B _ _ _ g⁻¹ ..), ← mul_assoc, Nat.cast_prod,
    ← Finset.prod_inv_distrib, Units.coe_prod, ← Finset.prod_mul_distrib]
  refine NormedField.valuation.integer.mul_mem (prod_mem fun τ _ ↦ ?_) (sum_mem fun _ _ ↦
    mul_mem (a _) (sum_mem fun _ _ ↦ mul_mem (by simp) (b _)))
  obtain ⟨u, n, e | e⟩ := mul_mem (((gridModulus ‹_›).generator_spec.2.2 _).1
    ((Modulus.reduction_eq_zero_iff _).2 (Ideal.mem_map_of_mem _ norm_mul_gProd_pow_mem_modulus)))
    (mul_mem (star_mem_Ô (mul_mem (Modulus.generator_spec _).1
    P.N₁_mul_α_mem)) P.inv_α_mem), (L τ).eq_nat_or_neg <;> [skip; apply star_mem_Ô at u] <;>
    use (norm_adeleExtension_le_one ((ιₚ.comp _).comp _) (pow_mem u (D.m * n))).trans_eq'
    (by simp [Modulus.flipScalar, e, scalarFin, coe_divStar, WeilData.α, ← inv_pow,
    adeleExtension_star, q.norm_natCast_eq_one, -Nat.cast_prod]; ring)
```
