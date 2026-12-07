---
type: lemma
title: "Short vectors span the ramified column space"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_card_pi_places, grh_ramifying_op_finrank_comap_and_short, grh_span_is_short_eq_top, grh_class_aut_column_level_eq_bot, grh_sum_height_mul_kappa_le, grh_card_x, grh_cyclo_conductor_mem_different, grh_principal_level_le_column_level, grh_pi_g_bar_ne_zero, grh_pi_mul_star, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_class_aut_eq_bot_of_le_chosen_level, grh_is_open_principal_level]
uses_definitions: [grh_ramified_columns, grh_is_short, grh_budget, grh_ramifying_op, grh_boxes, grh_data_f, grh_column, grh_column_level, grh_pi_places, grh_central_gen, grh_short_basis_const, grh_parameters_2, grh_parameters_c, grh_data_2, grh_tower_deg, grh_af, grh_data_n, grh_data_n_2, grh_data_pi, grh_is_level_2, grh_kf, grh_parameters_e, grh_parameters_n1, grh_principal_level, grh_star_stable]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.span_short_ramifiedColumns"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "251-257"
  statement_hash: "fa77aa45a9c9"
  proof_hash: "6571983ad669"
---

## Statement

For every parameter tuple $`P`$ and every admissible datum $`D`$ over $`P`$, let $`E=E_D`$, let $`I=I_{X_\bullet}(0)`$ be the stage-zero basis index set, and let $`G_f`$ be the finite adelic unitary group of the identity Hermitian form on $`E^I`$. Let $`V=\mathcal C_D`$ be the complex vector space of algebraic forms of weight $`(\kappa,0)`$ on $`G_f`$ fixed under right translation by the stage-zero subgroup $`K^{\mathrm{col}}_D(0)`$, where $`\kappa`$ is the column-multiplicity datum of $`D`$. These forms take values in the complex Weyl coordinate space of this weight, have open right stabilizer, and satisfy the left equivariance law for the rational unitary group through its finite adelic embedding and its weight representation.

Let $`S=\mathcal{P}_{\pi}`$ be the finite set of primes of $`E`$ dividing the chosen algebraic integer $`\pi`$ of $`D`$. For $`w\in S`$, let $`z_w`$ act on $`V`$ by right translation by the scalar matrix attached to the chosen norm-one finite adele $`z_D^{\mathrm{ad}}(w)`$. Put $`R=\mathrm{im}\bigl(\prod_{w\in S}(1-z_w)\bigr)\subseteq V`$ and $`T=fa(\log b)^3`$, where $`f`$ is the number of infinite places of $`E`$, $`a=a^{\mathrm{round}}_D`$, and $`b=\exp(\log b_D)`$. Then $`R`$ is spanned over $`\mathbb C`$ by the forms $`\varphi\in R`$ satisfying both of the following conditions.

- For every rational prime $`p`$, every ring embedding $`\iota\colon\mathbb C\to\mathbb C_p`$, and every $`g\in G_f`$, the Weyl gauge of $`\varphi(g)`$ at $`g`$ for $`\iota`$ is at most $`1`$.
- For every field automorphism $`\sigma`$ of $`\mathbb C`$ and every $`g\in G_f`$, the squared Weyl norm of $`\sigma\circ\varphi(g)`$ is at most $`\exp(T)`$. Here $`\sigma`$ acts on each Weyl coordinate, and the squared Weyl norm of a vector $`\xi`$ is $`\mathrm{Re}(\xi^*G_{\mathrm{Weyl}}\xi)`$ for the integer Weyl Gram matrix of the weight.

## Proof

Write $`A=\prod_{w\in S}(1-z_w)`$, $`k=|I|`$, $`Q=N_1(s_D)d_P`$, $`M=kf+fa`$, and $`K=K_D^{\mathrm{col}}(0)`$. The index set $`I`$ contains the distinguished last basis index. Write $`\mathcal O_f=\widehat{\mathcal O}_E`$ and $`K_f=G_f\cap\mathrm{GL}_I(\mathcal O_f)`$ ([Definition A.132](../definitions/grh_kf.md)). By [Definition A.388](../definitions/grh_column_level.md), $`K\subseteq K_f`$. The principal congruence subgroup $`K(u)`$ with $`u=\overline{\pi_G}\pi\in\mathcal O_E`$ is contained in $`K`$ by [The principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md). Here $`\overline{\pi_G}`$ denotes the conjugate of the image of $`\pi_G`$.

Admissibility ([Definition A.373](../definitions/grh_data_2.md)) gives $`\pi_G\overline{\pi_G}=g(0)g(1)`$ in $`\mathcal O_{K_P}`$, with both $`g(i)`$ positive primes. Since $`K_P`$ has characteristic zero, their product is nonzero, so $`\pi_G\ne0`$ in $`K_P`$. The field embedding $`K_P\hookrightarrow E`$ ([Definition A.367](../definitions/grh_parameters_e.md)) is injective, and CM conjugation on $`E`$ is an automorphism. Thus the conjugate of the image is nonzero in $`\mathcal O_E`$, giving the assertion in Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md). Also $`\pi\bar\pi=N`$ by [Chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md). The chosen prime level $`N`$ ([Definition A.305](../definitions/grh_data_n_2.md)) is nonzero in $`\mathcal O_E`$, so $`\pi\ne0`$. Hence $`u\ne0`$.

View $`u`$ diagonally in $`\mathbb A_f(E)`$ ([Definition A.98](../definitions/grh_af.md)). Its field inverse maps to its inverse in the finite adele ring, so multiplication by $`u`$ is a homeomorphism. The restricted-product topology makes $`\mathcal O_f=\prod_w\mathcal O_{E_w}`$ open. Accordingly $`u\mathcal O_f`$ is an open ideal of $`\mathcal O_f`$ and an open subset of $`\mathbb A_f(E)`$. We have

```math
K(u)=\{g\in G_f:g-1_I\in\mathrm{Mat}_I(u\mathcal O_f)\}.
```

One inclusion is the defining congruence in [Definition A.149](../definitions/grh_principal_level.md). For the other, the congruence gives integral entries of $`g`$. The CM involution permutes finite places by $`w\mapsto\bar w`$ as in [Definition A.115](../definitions/grh_star_stable.md) and identifies their local integer rings, since conjugation carries the prime ideal at $`w`$ to that at $`\bar w`$. Thus conjugate transpose preserves integral matrices. By unitarity $`g^{-1}=g^*`$, so the inverse also has integral entries. Hence $`g\in K_f`$, and the congruence puts $`g`$ in $`K(u)`$. The map $`g\mapsto g-1_I`$ to the space of adelic matrices is continuous, and $`\mathrm{Mat}_I(u\mathcal O_f)`$ is open because $`I`$ is finite. This proves the openness of $`K(u)`$ (cf. [Openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md)). The subgroup $`K`$ is a union of cosets of $`K(u)`$ and is open. Since $`K\subseteq K_f`$, it is a level in the sense of [Definition A.137](../definitions/grh_is_level_2.md).

By [Definition A.388](../definitions/grh_column_level.md), $`K`$ is contained in the chosen congruence level on $`I`$. The [Cardinality of the basis index set](grh_card_x.md) gives $`k=n_D(0)`$. By the stage-rank formula in [Definition A.357](../definitions/grh_data_n.md), $`n_D(m_D)=n_D(0)+m_D(t_{\mathrm{aux},D}+1)`$, so $`k\le n_D(m_D)\le2n_D(m_D)`$. [Lemma A.386](grh_class_aut_eq_bot_of_le_chosen_level.md) therefore gives $`\Gamma\cap gKg^{-1}=\{1\}`$ for every $`g\in G_f`$, where $`\Gamma`$ is the finite adelic image of the rational unitary group.

[Definition A.363](../definitions/grh_parameters_2.md) gives $`N_0\mid2(d_P+1)`$ with $`2(d_P+1)>0`$, so $`N_0>0`$. The tower degree and $`d_P`$ are positive, so $`Q>0`$ by [Definitions A.364](../definitions/grh_tower_deg.md) and [A.365](../definitions/grh_parameters_n1.md). The image of $`Q`$ in $`\mathcal O_E`$ lies in the different of $`E/\mathbb Q`$ by the conductor result at $`s_D`$ (The product $`N_1(s_D)d_P`$ lies in the different of $`E/\mathbb Q`$ [↗](grh_cyclo_conductor_mem_different.md)).

At each infinite place $`\tau`$, the [Bound on the height-weighted column count](grh_sum_height_mul_kappa_le.md) gives $`\sum_{h=0}^{k-1}h\,\kappa_\tau(h)\le a`$. Summing over the $`f`$ places gives $`|\kappa|_{<k}\le fa`$ (see [Number of boxes in columns of height below a cutoff](../definitions/grh_boxes.md)) and hence $`kf+|\kappa|_{<k}\le M`$. The short-basis constant at $`Q`$ is $`H=6Q(fk)^2`$ by [Constant in the short-basis bound](../definitions/grh_short_basis_const.md). To apply the spanning theorem ([Short algebraic forms span the level space at a level with trivial stabilizers](grh_span_is_short_eq_top.md)) with $`B_0=\exp(T)/4^f`$, it remains to show $`H^{6M}\le B_0`$.

Put $`X=\log x^{(D)}`$, $`L=\log b_D`$, $`\lambda=\log L`$, and $`c=c(P)`$. The formula for $`c`$ in [Definition A.373](../definitions/grh_data_2.md) gives $`c\ge N_0,d_P,1`$, since the generator witness is a natural number and the absolute-value terms are nonnegative. The admissible scales in that definition give $`\lambda\ge10^{12}c`$, $`X\ge100\lambda`$, and $`L\ge10^{12}X>0`$. Write $`\Delta`$ for the tower degree at $`s_D`$, so $`N_1(s_D)=N_0\Delta`$. An upper exponent $`\ell`$ for $`F`$ means $`|F|\le e^\ell`$, and a lower exponent $`\ell`$ means $`e^\ell\le F`$. With $`k=n_D(0)`$, the [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md) give

```math
\begin{array}{c|cc}
 & \text{Lower exponent} & \text{Upper exponent}\\
L & \lambda & \lambda\\
k & 5X-2 & 5X+3\\
\Delta & 11X & 11X+\lambda/5\\
f & 11X & f_+=11X+\lambda/5+c\\
a & L+X & a_+=L+X+1 .
\end{array}
```

In $`H=6N_0\Delta d_P(fk)^2`$, the factors $`6,N_0,d_P`$ have lower exponents zero and upper exponents $`6,N_0,d_P`$, respectively. The product and power rules in [Arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md) give the lower and upper exponents

```math
h_-=43X-4,\qquad h_+=43X+\tfrac35\lambda+N_0+d_P+2c+12
```

for $`H`$. The scale inequalities give $`h_->0`$ and $`h_+\le44X`$. Since $`99L>44X\ge4`$, the logarithm rule yields upper exponent $`100+\lambda`$ for both $`\log H`$ and $`\log4`$, using lower and upper exponents $`0`$ and $`4`$ for $`4`$.

Since $`a_+\ge5X+3`$, the sum and product rules give upper exponent $`m_+=f_++a_++1`$ for $`M=kf+fa`$. An upper exponent for $`6M`$ is $`6+m_+`$. Apply the rules to $`\log(4^fH^{6M})=f\log4+6M\log H`$, and add the lower exponents for $`f`$, $`a`$, and $`L^3`$ to bound $`T=faL^3`$. This gives

```math
\begin{aligned}
|\log(4^fH^{6M})|&\le e^u,
&u&=\max\{f_++100+\lambda,6+m_++100+\lambda\}+1\\
&&&=f_++L+X+109+\lambda,\\
e^v&\le T,
&v&=11X+L+X+3\lambda .
\end{aligned}
```

Now $`v-u=\tfrac95\lambda-c-109>0`$ since $`\lambda\ge10^{12}c`$ and $`c\ge1`$. The logarithmic comparison of [Lemma A.343](grh_le_of_has_log_bound.md) gives

```math
\log(4^fH^{6M})\le|\log(4^fH^{6M})|\le e^u<e^v\le T.
```

Exponentiating and dividing by $`4^f`$ proves $`H^{6M}\le B_0`$. We can therefore apply the short-form spanning theorem to $`K`$ with weight $`(\kappa,0)`$, integer parameters $`Q,M`$, and bound $`B_0`$. Its level space is $`V=\mathcal C_D`$ by [Definition A.389](../definitions/grh_column.md), so the $`B_0`$-short forms span $`V`$.

Apply the shortness bound in [Dimension and shortness bounds for the ramifying operator](grh_ramifying_op_finrank_comap_and_short.md) to the full set $`S`$. For every $`B_0`$-short $`\varphi\in V`$, the form $`A\varphi`$ is $`4^{|S|}B_0`$-short. The place-count result (The number of prime ideals dividing $`\pi`$ equals the number of infinite places [↗](grh_card_pi_places.md)) gives $`|S|=f`$, so $`4^{|S|}B_0=\exp(T)`$. The shortness predicate of [Definition A.346](../definitions/grh_is_short.md) gives exactly the two required inequalities. In particular, every unital ring homomorphism from $`\mathbb C`$ to $`\mathbb C_p`$ is injective because $`\mathbb C`$ is a field. Every element of $`R=\mathrm{im}A`$ ([Definition A.391](../definitions/grh_ramified_columns.md)) has a preimage in $`V`$. Express that preimage as a finite complex linear combination of $`B_0`$-short forms and apply $`A`$. By linearity this expresses the element of $`R`$ as a combination of forms in $`R`$ satisfying both bounds.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L251-L257)

```lean
/-- The ramified columns (`Data.ramifiedColumns`) are spanned over ℂ by those that are exp(fa(log
b)³)-short (`IsShort`): integral at every p-adic place, with all conjugates of all values of squared
norm at most that bound. -/
lemma span_short_ramifiedColumns : span ℂ {φ : D.ramifiedColumns | IsShort D.budget.exp φ.1.1} =
  ⊤ := comap_injective_of_surjective (D.ramifyingOp _).surjective_rangeRestrict (eq_top_mono
  (span_le.2 fun φ h ↦ subset_span (by simpa [card_piPlaces, mul_div_cancel₀] using!
  (D.ramifyingOp_finrank_comap_and_short univ ⊥).2 _ φ h))
  (span_isShort_eq_top D.classAut_columnLevel_eq_bot P.cycloConductor_mem_different (by grw [boxes,
  sum_height_mul_kappa_le]) (B := _ / 4 ^ D.f)
  (by simpa [le_div_iff₀', ↓card_X, n] using Real.le_exp_of_log_le D.le_of_hasLogBound)))
```
