---
type: lemma
title: "Height bound for squared row-volume ratios of a fit family"
status: draft
source:
  kind: note
depends_on: [grh_volume_iota_eq_prod_lift_volume, grh_height_le_prod, grh_has_log_bound_pos, grh_le_of_has_log_bound, grh_height_le_pow_2, grh_height_le_lift_volume_ratio, grh_height_le_mul, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_height_le_mono]
uses_definitions: [grh_is_fit_family, grh_height_le, grh_row_dim, grh_budget, grh_main_height, grh_data_u1d537, grh_m_fold_twist, grh_lift_volume, grh_data_rows, grh_dir_cost, grh_prime_padic_iso, grh_denominator_le, grh_costs_squares, grh_formalization_conventions, grh_data_b0, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.heightLe_volume_ratio_sq"
  module: "New.Endgame.LongForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/LongForms.lean"
  lines: "19-32"
  statement_hash: "25fb1aec3c6a"
  proof_hash: "ef81d621792d"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`N=\dim_{\mathbb C}\mathcal R_D`$ for the dimension of the [space of rows](../definitions/grh_data_rows.md), $`L=\log b`$, $`\beta=faL^3`$ for the [error budget](../definitions/grh_budget.md), and $`h=h_{\mathrm{main}}=mkU`$ for the [main term of the height](../definitions/grh_main_height.md), where $`k=\max(r+1-m,0)`$ and $`U=\mathrm{cost}_{\mathrm{dir}}`$ is the [directional cost](../definitions/grh_dir_cost.md). Natural numbers in the height bounds are viewed as real numbers.

Let $`\mathcal I`$ be the [set of pairs](../definitions/grh_prime_padic_iso.md) $`\iota=(\ell,\jmath)`$ with $`\ell`$ a natural prime and $`\jmath:\mathbb C\simeq\overline{\mathbb Q}_\ell`$ a field isomorphism. A family $`y:\mathcal I\to\mathbb C`$ [has height at most](../definitions/grh_height_le.md) $`C`$ if there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`e:\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le \exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`|\jmath(Hy(\iota))|_\ell\le \exp(e(\ell))`$ for every $`\iota=(\ell,\jmath)\in \mathcal I`$, and $`\alpha+\sum_{\ell< M,\ \ell\ \mathrm{prime}}e(\ell)\le C`$ for all sufficiently large $`M\in\mathbb N`$.

Let $`\mathfrak t:\mathcal I\to \mathrm{Twist}^{(m)}`$ be a [fit family](../definitions/grh_is_fit_family.md) of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md), and write $`\vartheta_{\iota,j}=\mathfrak t_\iota^{\,j}`$. In this condition, $`\ell`$ is coprime to the level norm of $`\mathfrak t_\iota`$ for every $`\iota=(\ell,\jmath)`$. For each $`j\in\{1,\ldots,m\}`$ there is a function $`\gamma:\mathbb N\to\mathbb R`$ whose sum over every finite set of primes is at most $`B_0=\beta/(mk)`$. At every $`\iota`$, the range of the good lift at $`\vartheta_{\iota,j}`$ satisfies the [denominator condition](../definitions/grh_denominator_le.md) at $`\jmath`$ with idempotent $`e_0`$ and bound $`\gamma(\ell)`$. For every rank-one pair at $`j`$, its trivial-lift line satisfies the denominator condition at $`\jmath`$ with the tuple idempotent labelled by $`X-1`$ at each chosen place and the same bound $`\gamma(\ell)`$. For each such $`j`$, each ramified pair $`p`$, and each sign $`\epsilon\in\mathbb Z^\times`$, the family $`\iota\mapsto\bigl(R_p(\vartheta_{\iota,j},\epsilon)\bigr)^{-1}`$ has height at most $`x^{999}`$, where $`R_p`$ is the ratio of partial $`L`$-value norms of $`p`$.

Write $`\mathfrak z(\vartheta)`$ for the [squared norm determinant](../definitions/grh_data_u1d537.md) of $`\Theta_{D,\vartheta}`$, the composite lift restricted to the rows, and let $`1`$ denote the distinguished trivial $`m`$-fold twist. Then the family
```math
\iota\longmapsto\frac{\mathfrak z(1)^2}{\mathfrak z(\mathfrak t_\iota)^2}\quad\text{has height at most}\quad 2N(2L\beta-h).
```
The volumes and their ratios in this formula are complex-valued. Division and inversion use items 2 and 1, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`\lambda_j(\vartheta)`$ for the [lift volume](../definitions/grh_lift_volume.md) at $`(\vartheta,j)`$. By [the factorization of the row volume into auxiliary lift volumes](grh_volume_iota_eq_prod_lift_volume.md) there is a function $`c:\mathrm{Twist}^{(m)}\to\mathbb C`$ that [costs](../definitions/grh_costs_squares.md) $`m^2`$ squares. For every twist $`\vartheta`$ the same theorem gives
```math
0\ne\mathfrak z(\vartheta)=|c(\vartheta)|^N\prod_{j=1}^{m}\lambda_j(\vartheta).
```
The norm factor is viewed as a complex number in this identity.

For each natural $`j`$ with $`1\le j\le m`$, [the height bound for lift-volume ratios of a fit family](grh_height_le_lift_volume_ratio.md), applied to $`\mathfrak t`$, bounds the height of $`\iota\mapsto\lambda_j(1)/\lambda_j(\mathfrak t_\iota)`$ by $`Nk(LB_0-U)`$. Define
```math
R(\iota)=\prod_{j=1}^{m}\frac{\lambda_j(1)}{\lambda_j(\mathfrak t_\iota)}.
```
Since [height bounds add under finite pointwise products](grh_height_le_prod.md), the height bound for $`R`$ is the sum of these $`m`$ bounds. Parts 4 and 7 of the [logarithmic bounds for the datum](grh_has_log_bound_scales.md) give $`m\ge\exp(\log x/2)`$ and $`k\ge\exp(5\log x-2)`$ for this admissible datum. Part 5 of the [rules for logarithmic bounds](grh_has_log_bound_rules.md) adds the two lower exponents, giving $`mk\ge\exp((11/2)\log x-2)`$. By [positivity from a logarithmic lower bound](grh_has_log_bound_pos.md), $`mk>0`$. Thus the [congruence budget](../definitions/grh_data_b0.md) satisfies $`mkB_0=\beta`$, and the sum of the bounds is $`mNk(LB_0-U)=N(L\beta-h)`$.

Define the complex-valued family $`A(\iota)=(|c(\mathfrak t_\iota)/c(1)|^2)^{-1}`$, with the real inverse viewed in $`\mathbb C`$. Applying the cost bound for $`c`$ to the fit family $`\mathfrak t`$ shows that $`A`$ has height at most $`2m^2 t x^{999}`$, where $`t`$ is the auxiliary rank parameter and $`x`$ the scale of $`D`$. To compare this with $`2L\beta`$, put $`X=\log x`$ and $`Y=\log L`$. Part 2 of the [rules for logarithmic bounds](grh_has_log_bound_rules.md) gives $`2\le\exp(2)`$, and parts 4 and 8 of the [logarithmic bounds for the datum](grh_has_log_bound_scales.md) give $`m\le\exp(X/2+2)`$ and $`t\le\exp(5X+8)`$. Since $`x=\exp(X)`$, parts 4, 5, and 10 of the [rules for logarithmic bounds](grh_has_log_bound_rules.md) give
```math
2m^2 t x^{999}\le\exp(1005X+14).
```
Part 2 of the [rules for logarithmic bounds](grh_has_log_bound_rules.md) gives $`2\ge\exp(0)`$, and parts 11, 18, and 1 of the [logarithmic bounds for the datum](grh_has_log_bound_scales.md) give $`f\ge\exp(11X)`$, $`a\ge\exp(L+X)`$, and $`L\ge\exp(Y)>0`$, respectively. Applying the [product and power rules, parts 5 and 10](grh_has_log_bound_rules.md) to $`2L\beta=2faL^4`$ gives
```math
2L\beta\ge\exp(12X+L+4Y).
```
The [admissibility conditions](../definitions/grh_data_2.md) on $`D`$ give $`s=22(e+1)`$ for some $`e\in\mathbb N`$ and $`s\le32X`$, so $`X\ge22/32`$. The two scale inequalities $`10^6X\le \log x_1`$ and $`10^6\log x_1\le L`$ give $`L\ge10^{12}X`$. Hence $`L>1`$, so $`Y>0`$, and $`(10^{12}-993)X>14`$ gives $`1005X+14<12X+L+4Y`$. This is the comparison used by [the comparison of log-scale upper and lower bounds](grh_le_of_has_log_bound.md). It follows that $`2m^2 t x^{999}\le 2L\beta`$. By [monotonicity of the height bound](grh_height_le_mono.md), $`A`$ has height at most $`2L\beta`$, with equality of the $`\ell`$-adic norms when comparing $`A`$ with itself.

By the [height bound for a natural power](grh_height_le_pow_2.md) with exponents $`2`$ and $`N`$, followed by [subadditivity of height under pointwise multiplication](grh_height_le_mul.md), the family $`R^2A^N`$ has height at most
```math
2N(L\beta-h)+2NL\beta=2N(2L\beta-h).
```
To identify this family, the volume factorization and its nonvanishing show that every lift-volume factor in the product is nonzero. When $`N>0`$, they also show $`c(\vartheta)\ne0`$ for every twist $`\vartheta`$. Dividing the two factorizations, squaring, and using $`|c(\mathfrak t_\iota)/c(1)|=|c(\mathfrak t_\iota)|/|c(1)|`$ then gives
```math
\frac{\mathfrak z(1)^2}{\mathfrak z(\mathfrak t_\iota)^2}=R(\iota)^2A(\iota)^N.
```
When $`N=0`$, the norm factors in the factorizations and the factor $`A(\iota)^N`$ are all $`1`$ by the zeroth-power convention, giving the same identity. The pointwise identity gives equality of the norms after applying each $`\jmath`$. With the same numerical bound, [monotonicity of the height bound](grh_height_le_mono.md) transfers the estimate to the required family.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/LongForms.lean#L19-L32)

```lean
/-- If the twists θ_ι satisfy `Data.IsFitFamily`, the family 𝔷(1)²/𝔷(θ_ι)² of squared ratios of
volumes (`Data.𝔷`) has height (`HeightLe`) at most 2D(2fa log⁴ b − h_main), where D is
the dimension of the rows and h_main = `Data.mainHeight`. -/
lemma Data.heightLe_volume_ratio_sq {θ} (o : D.IsFitFamily θ) : HeightLe (2 * D.rowDim *
  (2 * (D.logB * D.budget) - D.mainHeight)) fun ι ↦ D.𝔷 (1 : D.MFoldTwist) ^ 2 / D.𝔷 (θ ι) ^ 2 := by
  -- `vol : 𝔷 ϑ = ‖c ϑ‖ ^ D ∏ⱼ λⱼ ϑ`
  choose c const _ vol using D.volume_iota_eq_prod_liftVolume
  -- each of the `m` lifts has height `D k (log b B₀ - 𝖴)`; `m k B₀ = budget` and `m k 𝖴 = h_main`
  have lifts : HeightLe (D.rowDim * (D.logB * D.budget - D.mainHeight))
      (∏ j ∈ Icc 1 D.m, fun ι ↦ D.liftVolume 1 j / D.liftVolume (θ ι) j) := (HeightLe.prod
    fun j h ↦ by exact heightLe_liftVolume_ratio o ⟨j, mem_Icc.1 h⟩).mono
    (by simp [mainHeight]; field_simp [(HasLogBound.pos D).ne']; rfl) fun _ ↦ le_rfl
  -- the constants have height `2 m² t x ^ 999`
  have consts : HeightLe (2 * (D.logB * D.budget)) fun ι ↦ (‖c (θ ι) / c 1‖ ^ 2 :)⁻¹ :=
    (const θ o).mono (by simpa using D.le_of_hasLogBound) fun _ ↦ le_rfl
  exact ((lifts.pow 2).mul (consts.pow D.rowDim)).mono (by grind) fun ι ↦
    (congrArg (‖ι.2 ·‖) (by simp [vol, mul_pow, div_pow, ← pow_mul]; ring)).le
```
