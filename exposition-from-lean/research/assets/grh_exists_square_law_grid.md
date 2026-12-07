---
type: lemma
title: "Square law for the two theta paths around a grid square"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_tame_for_costs_squares_one, grh_mu0_has_weight, grh_w_le_two_mul_b, grh_omega_zpow_ne_one, grh_one_square, grh_is_edge_family_grid, grh_card_grid_index_le, grh_nat_le_of_has_log_bound, grh_card_grid_index, grh_twist_one_spec, grh_card_neg_grid_signs, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_gap_inst_weil_data_e, grh_pi_g_bar_mul_star]
uses_definitions: [grh_costs_squares, grh_grid_form, grh_square_law, grh_edge_char, grh_vertical_edge, grh_row_edge, grh_descent_move, grh_lift_move, grh_data_w, grh_data_t, grh_data_a, grh_data_b, grh_data_b1, grh_grid_space, grh_data_n, grh_data_h2, grh_lift_char, grh_lift_tame_part, grh_rank_twist, grh_data_twist, grh_data_2, grh_grid_index, grh_grid_kernel, grh_m_fold_twist, grh_is_fit_family, grh_height_le, grh_data_x_2, grh_prime_padic_iso, grh_grid_modulus, grh_is_partner, grh_grid_char, grh_data_mu_0, grh_data_pair, grh_is_tame_for, grh_is_mu_edge, grh_grid_tame_part, grh_char_of_tame_part, grh_l_value_prod, grh_data_k, grh_data_e, grh_formalization_conventions, grh_has_weight, grh_is_chosen, grh_pi_g_bar, grh_chosen_place, grh_data_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_squareLaw_grid"
  module: "New.Exchange.RowLadder"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RowLadder.lean"
  lines: "16-34"
  statement_hash: "86b9cce533cc"
  proof_hash: "2567f09e1f6a"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`m`$ for the number of theta lifts of $`D`$, $`t`$ for its [auxiliary rank parameter](../definitions/grh_data_t.md), and $`E`$ for its CM field. Fix $`a,b\in\mathbb N`$ and $`z\in\{\mathrm{false},\mathrm{true}\}`$ with $`a< m`$ and $`b< m`$. Write $`I_{ij}=I_z(i,j)`$ for the [index set of the grid node](../definitions/grh_grid_index.md), and let $`F_{ij}=\mathcal F_z(i,j)`$ be the complex vector space of [forms](../definitions/grh_grid_form.md) on the offset-zero grid space at $`(i,j)`$ of type $`e^-_z(i,j)`$, the [archimedean kernel](../definitions/grh_grid_kernel.md). Set $`J=I_{a,b+1}\sqcup I_{a+1,b}`$, with the summands in this order.

There exist $`\kappa\in\mathbb C`$, a bijection $`\sigma:I_{a,b}\sqcup I_{a+1,b+1}\to J`$, and a function $`c:\mathrm{Twist}^{(m)}\to\mathbb C^\times`$ on the $`m`$-fold [twists](../definitions/grh_m_fold_twist.md) that, under the inclusion $`\mathbb C^\times\hookrightarrow\mathbb C`$, [costs one square](../definitions/grh_costs_squares.md). This cost condition means that for every [fit family](../definitions/grh_is_fit_family.md) $`\mathfrak t:\mathcal I\to\mathrm{Twist}^{(m)}`$, the complex-valued family $`\iota\mapsto |c(\mathfrak t(\iota))/c(1)|^{-2}`$ [has height at most](../definitions/grh_height_le.md) $`2tx^{999}`$, where $`x`$ is the [scale](../definitions/grh_data_x_2.md) of $`D`$. Here $`1`$ is the trivial twist, and $`\mathcal I`$ [↗](../definitions/grh_prime_padic_iso.md) consists of pairs of a natural prime $`\ell`$ and a field isomorphism $`\mathbb C\simeq\overline{\mathbb Q}_\ell`$.

For every twist $`\vartheta\in\mathrm{Twist}^{(m)}`$ and every pair $`(f,\lambda)`$ consisting of $`f\in F_{a,b+1}`$ and a complex-linear functional $`\lambda:F_{a+1,b}\to\mathbb C`$, put $`R=\mathcal O_E/\mathfrak m_\vartheta`$, with $`\mathfrak m_\vartheta`$ the [grid modulus](../definitions/grh_grid_modulus.md). Use the matrix domains

```math
X\in\mathrm{Mat}_{I_{a+1,b+1},J}(R),\qquad Y\in\mathrm{Mat}_{J,I_{a,b}}(R).
```

Split $`X`$ into the two ordered column blocks $`X_1,X_2`$ and $`Y`$ into the two ordered row blocks $`Y_1,Y_2`$ according to the ordered summands of $`J`$. Define

```math
L(X)=\lambda\bigl(\theta^*_{z,a+1,b}(X_2)(\theta_{z,a,b+1}(X_1)(f))\bigr),\qquad L'(Y)=\lambda\bigl(\theta_{z,a,b}(Y_2)(\theta^*_{z,a,b}(Y_1)(f))\bigr).
```

Here $`\theta_{z,i,j}`$ is the [theta lift along a grid step](../definitions/grh_lift_move.md) and $`\theta^*_{z,i,j}`$ the [theta descent along a grid edge](../definitions/grh_descent_move.md). Each move uses the indicator of its matrix over $`R`$ as its finite theta datum. The path for $`L`$ passes through $`(a+1,b+1)`$, and the path for $`L'`$ passes through $`(a,b)`$. Let

```math
\chi=\bigl(\chi_{((z,a,b),(z,a,b+1))}\,\chi_{((z,a,b),(z,a+1,b))}\bigr)^{-1},
```

where $`\chi_e`$ is the [character of the grid edge](../definitions/grh_edge_char.md) $`e`$ for $`\vartheta`$, the [vertical edge](../definitions/grh_vertical_edge.md) raises the second index and the [row edge](../definitions/grh_row_edge.md) raises the first. Then $`(L,L')`$ [satisfies the square law](../definitions/grh_square_law.md) with constant $`\kappa/c(\vartheta)`$ for $`(\chi,\sigma)`$. Explicitly, for all matrices in the indicated domains,

```math
L(gX)=\chi(\det g)L(X)\quad(g\in\mathrm{GL}_{I_{a+1,b+1}}(R)),\qquad L'(Yh)=\chi(\det h)L'(Y)\quad(h\in\mathrm{GL}_{I_{a,b}}(R)).
```

For every pair of complex-valued functions $`\Phi,\Psi`$ on the respective matrix domains that are [partners](../definitions/grh_is_partner.md) for the full subring $`R`$, the bijection $`\sigma`$, and $`\chi`$, one has

```math
\sum_Y\Psi(Y)L'(Y)=\frac{\kappa}{c(\vartheta)}\sum_X\Phi(X)L(X),
```

where each sum runs over its full matrix domain.

## Proof

Write $`\epsilon\in\{0,1\}`$ for $`0`$ if $`z`$ is false and $`1`$ if $`z`$ is true, let $`r`$ be the row rank and $`B`$ the [weight scale](../definitions/grh_data_b.md) of $`D`$, and put $`H_2=h_2=r^8`$. The [CM field](../definitions/grh_data_e.md) of $`D`$ is the cyclotomic field attached to $`P`$ and the tower exponent $`s`$ of $`D`$, so it carries the [Weil datum on that field](grh_gap_inst_weil_data_e.md). In the [square law for modular theta lifts and descents](grh_one_square.md), use this Weil datum and take $`A',A,U_1,U_2`$ to be the offset-zero grid spaces at $`(a,b),(a+1,b+1),(a,b+1),(a+1,b)`$, respectively, with their grid kernel pairs. Index the character families by $`\mathrm{Twist}^{(m)}`$ and take the Boolean $`d`$ of that result to be false. The edges $`U_1\to A`$ and $`A'\to U_2`$ use the family of [grid characters](../definitions/grh_grid_char.md) $`\mu^{z}_{\vartheta,a,\cdot}`$ and the harmonic Boolean true. The edges $`U_2\to A`$ and $`A'\to U_1`$ use $`\mu^{\neg z}_{\vartheta,b,\cdot}`$ and the harmonic Boolean false. For each edge the tuple of character Boolean, edge index, and target coordinates is the one prescribed by the fact that [each bounded grid step gives an edge family](grh_is_edge_family_grid.md). The bounds $`a,b< m`$ put all target coordinates at most $`m`$, so the lemma supplies the four edge-family hypotheses.

Let $`u=\log x`$ be the stored logarithmic scale of $`D`$. The requirements on admissible data give $`m\ge2`$ and $`s\ge22`$, hence $`u\ge22/32`$ by the bound $`s\le32\log x`$. The interval conditions $`\sqrt x\le m\le2\sqrt x`$ and $`x^5\le r\le3x^5`$ give $`m\le2\exp(u/2)`$ and $`r\ge\exp(5u)`$. Since $`\exp(9u/2)\ge1+9u/2>4`$, we obtain $`r\ge2m`$. In particular $`t=5r\ge1`$. By the [cardinality of a grid node's index type](grh_card_grid_index.md), the rank at $`(i,j)`$ is therefore $`r+\epsilon+i(t+\epsilon)+j(t-\epsilon)`$, because $`t\ge1\ge\epsilon`$ makes the natural subtraction $`t-\epsilon`$ agree with integer subtraction by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The rank increases by $`2t`$ from $`A'`$ to $`A`$. The same formula gives

```math
N:=\mathrm{rank}U_1+\mathrm{rank}U_2=\mathrm{rank}A'+\mathrm{rank}A=2\mathrm{rank}A'+2t.
```

Choose $`\sigma`$ by the equality of these cardinalities. This choice is independent of the twist.

By the [number of negative signs at a grid node](grh_card_neg_grid_signs.md), the number of negative signs at $`(i,j)`$ is $`\lfloor(\max(m-j,0)+\epsilon)/2\rfloor`$, using items 7 and 8 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Each of the two pairs $`(A',A)`$ and $`(U_1,U_2)`$ contains one node with second coordinate $`b`$ and one with second coordinate $`b+1`$. Thus the additivity of the negative-sign count on a disjoint union gives equality of the two sums of negative-sign counts. If $`q`$ denotes this common sum, then $`q\le m+1`$, since each count is at most $`(m+1)/2`$. Also $`N\ge2r`$. Consequently

```math
2q+2\le 2m+4\le4m\le2r\le N.
```

Put $`i_0=a+1`$, $`j_0=b+1`$, and $`\mu(v)=w_{i_0}(v)+w_{j_0}(v)`$ at each infinite place $`v`$, with $`w_j`$ the [weight](../definitions/grh_data_w.md) of $`D`$. Each summand is at least $`H_2`$ by the formula for $`w_j`$. Write $`n_m=k_0+m(t+1)`$, where $`k_0`$ is the [base rank](../definitions/grh_data_k.md) of $`D`$. Parts 4, 5, 7, and 8 of the [logarithmic bounds for admissible data](grh_has_log_bound_scales.md) give upper exponents $`u/2+2`$ for $`m`$, $`5u+3`$ for $`k_0`$, and $`5u+8`$ for $`t`$, and a lower exponent $`5u`$ for $`r`$. The [constant and sum rules, parts 3 and 6](grh_has_log_bound_rules.md), give $`t+1`$ upper exponent $`5u+9`$ since $`u\ge0`$. The [product rule, parts 5 and 12](grh_has_log_bound_rules.md), gives $`m(t+1)`$ upper exponent $`5.5u+11`$. The [sum rule for natural numbers, parts 6 and 13](grh_has_log_bound_rules.md), then gives $`n_m`$ upper exponent $`\max(5u+3,5.5u+11)+1=5.5u+12`$. The [power rule, parts 10 and 14](grh_has_log_bound_rules.md), gives $`H_2=r^8`$ lower exponent $`8(5u)=40u`$. These are the bounds in parts 13 and 16 of the [logarithmic bounds for admissible data](grh_has_log_bound_scales.md). Since $`34.5u\ge34.5(22/32)>12`$, the upper exponent is strictly smaller than the lower one. The [natural-number comparison from logarithmic size bounds](grh_nat_le_of_has_log_bound.md) gives $`n_m\le H_2`$. Both coordinates of each intermediate node are at most $`m`$, so the [size bound for grid index sets](grh_card_grid_index_le.md) gives rank at most $`2n_m`$ for each. It follows that $`N\le4H_2\le2\mu(v)+2q`$ for every $`v`$. Together with the rank increment and the negative-sign calculation, this verifies the numerical hypotheses of [the square law for modular theta lifts and descents](./grh_one_square.md) with $`e=t`$.

Let $`\nu_0=\mu^0_{i_0}\mu^0_{j_0}`$, where $`\mu^0_j`$ is the [indexed norm-one adelic character](../definitions/grh_data_mu_0.md). The [weight and tame part](grh_mu0_has_weight.md) of $`\mu^0_j`$ give weight $`-w_j`$ and tame part $`(\omega_w^j)_w`$ for each factor. Multiplying their [character formulas](../definitions/grh_has_weight.md) on integral norm-one ideles adds the archimedean exponents and multiplies the tame parts, whose product is trivial off the union of their finite supports. Thus $`\nu_0`$ has weight $`-\mu`$ and tame part $`(\omega_w^{i_0+j_0})_w`$. Apply [small nonzero powers of residue characters detect the chosen places](grh_omega_zpow_ne_one.md) with $`0< i_0+j_0\le2m\le8m`$ to see that this tame part is nontrivial exactly at the chosen places. These data give a ramified [character and index pair](../definitions/grh_data_pair.md) in $`\mathrm{Pair}`$ with weight magnitude $`\mu`$ and integer component $`t`$. Indeed, $`1\le t`$, and $`\mu(v)\ge2r^8\ge5r=t`$ since $`r\ge2m\ge4`$. Also $`\mu(v)\le4B`$ by the [upper bound of twice the scale for the weights](grh_w_le_two_mul_b.md), applied to each of $`i_0,j_0\le m`$.

Set $`k=i_0`$ if $`z`$ is true and $`k=j_0`$ if $`z`$ is false. We have $`k\in[1,m]\cap\mathbb N`$. Write $`\beta=\log B`$. The admissible scale inequalities give $`\beta\ge 10^{12}u>2`$. The [bound for the first rounded weight, part 19](grh_has_log_bound_scales.md), gives $`b_1`$ lower exponent $`\beta-2>0`$. The [constant rule, part 3](grh_has_log_bound_rules.md), gives $`1`$ upper exponent $`0`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$.

Before applying the tameness lemma, we identify its modulus at exponent $`b_1`$ with the [grid modulus](../definitions/grh_grid_modulus.md) $`\mathfrak m_\vartheta`$. Let $`S_0`$ be the set of [chosen finite places](../definitions/grh_is_chosen.md) of $`E`$, that is, the finite places $`w`$ whose prime ideal $`\mathfrak p_w\subseteq\mathcal O_E`$ contains the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$, $`\overline{\pi_G}`$. Let $`I_D=\bigsqcup_{i\in\{0,1\}}\mathcal P_i`$ index the two families of [chosen places above](../definitions/grh_chosen_place.md) $`g(i)`$, where $`\mathcal P_i=\{w\in S_0:g(i)\in\mathfrak p_w\}`$, with the [projection](../definitions/grh_data_chosen.md) $`(i,w)\mapsto w`$ forgetting the index. By the [conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$, $`\overline{\pi_G}\,\overline{\overline{\pi_G}}=g(0)g(1)`$ in $`\mathcal O_E`$. Since $`g(0)`$ and $`g(1)`$ are positive and $`\mathcal O_E`$ has characteristic zero, $`\overline{\pi_G}`$ is nonzero in the Dedekind domain $`\mathcal O_E`$, so $`S_0`$ is finite. Every element of $`I_D`$ maps into $`S_0`$ by definition. Conversely, if $`w\in S_0`$, then $`\overline{\pi_G}\in\mathfrak p_w`$ gives $`g(0)g(1)\in\mathfrak p_w`$, so primality of $`\mathfrak p_w`$ forces $`g(0)\in\mathfrak p_w`$ or $`g(1)\in\mathfrak p_w`$ (viewed in $`\mathcal O_E`$); hence $`w`$ lies in $`\mathcal P_0`$ or $`\mathcal P_1`$. On the other hand, $`g(0)`$ and $`g(1)`$ are distinct rational primes by the admissibility conditions on $`D`$, so they are coprime in $`\mathbb Z`$ and Bézout's identity yields $`u_0,u_1\in\mathbb Z`$ with $`u_0g(0)+u_1g(1)=1`$. If a finite place $`w`$ belonged to both $`\mathcal P_0`$ and $`\mathcal P_1`$, mapping this identity into $`\mathcal O_E`$ would place $`1\in\mathfrak p_w`$, contradicting that the prime ideal $`\mathfrak p_w`$ is proper. Thus $`\mathcal P_0`$ and $`\mathcal P_1`$ are disjoint, and forgetting the index $`(i,w)\mapsto w`$ is a bijection from $`I_D`$ onto the finite set $`S_0`$. Consequently the two prime-ideal products agree:

```math
\prod_{(i,w)\in I_D}\mathfrak p_w=\prod_{w\in S_0}\mathfrak p_w.
```

Raising both sides to the power $`b_1`$ and multiplying by the same twist factor $`\prod_{w\in Q_\vartheta}\mathfrak p_w`$ shows that the modulus $`M^{b_1}\prod_{w\in Q_\vartheta}\mathfrak p_w`$ (with $`M=\prod_{w\in S_0}\mathfrak p_w`$) has the same underlying ideal as, and hence equals, $`\mathfrak m_\vartheta`$.

Apply the [tameness of inverse twisted characters and the one-square height bound](grh_exists_is_tame_for_costs_squares_one.md) to the ramified pair, the nonzero exponent $`b_1`$ defining the grid modulus, and the lift index $`k`$. For every $`\vartheta`$ it shows that $`\nu_\vartheta=(\nu_0\vartheta^k)^{-1}`$ is [tame](../definitions/grh_is_tame_for.md) for the modulus $`\mathfrak m_\vartheta`$ and weight $`\mu`$, where the power of $`\vartheta`$ uses its underlying automorphic character. The residue-ring character in this assertion is the inverse of the character induced by the local family $`(\omega_w^{i_0+j_0}\psi_{\vartheta,w}^k)_w`$, where $`\psi_{\vartheta,w}`$ is the tame component of $`\vartheta`$ at $`w`$.

To identify this character with $`\chi`$, the definition of $`\mu`$-edges [↗](../definitions/grh_is_mu_edge.md) shows that the row edge at $`(a,b)`$ carries the twist exactly when $`z`$ is true and the vertical edge carries it exactly when $`z`$ is false. By the definitions of the edge characters and of the [tame parts of the grid characters](../definitions/grh_grid_tame_part.md), their respective local exponents are $`i_0`$ and $`j_0`$. On the untwisted edge, the twist factor has trivial automorphic character and empty set of places by [the trivial twist](grh_twist_one_spec.md) and its $`m`$-fold lift, so its tame part is trivial everywhere by the defining support condition on a twist. Their local factors therefore multiply to $`\omega_w^{i_0+j_0}\psi_{\vartheta,w}^{k}`$. Evaluating on any residue class and distributing the product over the finite set of places dividing $`\mathfrak m_\vartheta`$ shows that the [character attached to the tame part](../definitions/grh_char_of_tame_part.md) $`\prod_{w\mid\mathfrak m_\vartheta}\psi_w`$ takes this product of local families to the product of the two edge characters. Inverting gives $`\chi`$.

For the remaining character hypothesis of [the square law for modular theta lifts and descents](./grh_one_square.md), take arbitrary finite index types of cardinalities $`p_1,p_2`$ with $`p_1+p_2=N`$, using the row family on the first and the vertical family on the second. In the grid characters their base factors multiply to $`\nu_0\vartheta^k`$. Their exponents of the restricted splitting character $`\upsilon_{U(1)}`$ are $`\lfloor(p_1+1-\epsilon)/2\rfloor`$ and $`\lfloor(p_2+\epsilon)/2\rfloor`$ by item 8 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Because $`N`$ is even, $`p_1`$ and $`p_2`$ have the same parity. If they are even, the two floors sum to $`p_1/2+p_2/2`$. If they are odd, exactly one of the two numerators receives the extra $`1`$, and the resulting floors also sum to $`N/2`$. Thus the character product is $`\nu_\vartheta^{-1}\upsilon_{U(1)}^{N/2}`$, which is the [rank twist](../definitions/grh_rank_twist.md) of $`\nu_\vartheta^{-1}`$ on the disjoint union of the two intermediate index sets.

For every twist, the grid modulus is a nonzero ideal prime to its conjugate, and its residue ring is finite because a nonzero ideal of $`\mathcal O_E`$ has finite index. Apply [the square law for modular theta lifts and descents](./grh_one_square.md) with the chosen $`\sigma`$. It gives a common real $`C`$, a common complex $`\kappa`$, and, for each twist, a nonzero complex scalar $`c_\vartheta`$ with

```math
|c_\vartheta|^2=C\,\mathcal L(S_{\mathfrak m_\vartheta},\nu_\vartheta,t).
```

Here $`\mathcal L`$ is the [norm-weighted product of squared partial Hecke](../definitions/grh_l_value_prod.md) $`L`$-values and $`S_{\mathfrak m_\vartheta}`$ is the set of places dividing $`\mathfrak m_\vartheta`$. For each such scalar it gives the square law with constant $`\kappa/c_\vartheta`$ for every input form and output functional. Since $`d`$ is false, the forms use the true members of the grid kernel pairs. In the first composition of that result, the two column blocks have rows indexed by $`A`$ and columns indexed by $`U_1`$ and $`U_2`$, respectively. They give the lift $`U_1\to A`$ and the descent $`A\to U_2`$. In the second composition, the two row blocks have columns indexed by $`A'`$ and rows indexed by $`U_1`$ and $`U_2`$, respectively. They give the descent $`U_1\to A'`$ and the lift $`A'\to U_2`$. The grid character families used for the moves, their harmonic data, and their matrix indicators agree with the defining arguments of $`\theta_{z,i,j}`$ and $`\theta^*_{z,i,j}`$. Applying the functional after each composition therefore gives exactly $`L`$ and $`L'`$ on the stated matrix domains.

Choose one such $`c_\vartheta`$ for each twist and use its nonvanishing to regard it as an element of $`\mathbb C^\times`$. The norm-square identity for this function $`c`$ has the common real factor $`C`$ and the integer component $`t`$ of the ramified pair, so the cost implication of the tameness result gives that $`c`$ costs one square. The square law holds with these same choices for every twist, input form, and output functional.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RowLadder.lean#L16-L34)

```lean
/-- For a, b < m, lift-then-descent and descent-then-lift from node (a, b+1) to (a+1, b) of grid
z, as functions of the point data under any functional, satisfy `SquareLaw` with constant
κ/c(ϑ): κ is free of ϑ, and c ≠ 0 costs one square (`Data.CostsSquares`). -/
lemma Data.exists_squareLaw_grid z (h : a < D.m) (m : b < D.m) : ∃ κ σ, ∃ c : _ → ℂˣ, D.CostsSquares
  1 (c ·) ∧ ∀ ϑ (l : _ × (GridForm z (a + 1) b →ₗ[ℂ] ℂ)), SquareLaw (edgeChar ϑ (verticalEdge z a
  b) * edgeChar ϑ (rowEdge z a b))⁻¹ σ (κ / c ϑ) (fun x ↦ l.2 (descentMove x.toCols₂
  (liftMove x.toCols₁ l.1))) fun y ↦ l.2 (liftMove y.toRows₂ (descentMove y.toRows₁ l.1)) := by
  have ⟨x, T⟩ := exists_isTameFor_costsSquares_one ⟨_, D.w _ + D.w _, _, D.t, by
    simpa [← zpow_add] using! (D.mu₀_hasWeight a.succ).mul
      (D.mu₀_hasWeight b.succ), by simp_all, by grind, by simp; grind, by simp; grind
    [w_le_two_mul_b]⟩ (D.omega_zpow_ne_one _) D.b₁ ⟨ite z a b + 1, by grind⟩
  have := one_square (D.gridSpace 0 z a b) (gridSpace ..) (gridSpace ..) (gridSpace ..)
    (isEdgeFamily_grid id false rfl) (isEdgeFamily_grid id _ rfl) (isEdgeFamily_grid _ _ rfl)
    (isEdgeFamily_grid _ _ rfl) (Fintype.equivOfCardEq ?_) ?_ D.t ?_ ?_ (by simp; grw
    [card_gridIndex_le, card_gridIndex_le, (D.nat_le_of_hasLogBound : D.n _ ≤ D.h₂)] <;> grind) x ?_
  choose C κ c n hc H using this
  use κ, ?_, (.mk0 _ <| n ·), T hc, fun ϑ l ↦ ?_; swap
  convert! ← H ..; rw [(?_ : _ * _ = _ * _)]
  ext; apply finprod_mul_distrib <;> toFinite_tac
  all_goals clear * -; cases z <;> intros <;> (try apply_fun Additive.ofMul) <;> simp_all [gridChar,
    liftChar, liftTamePart, card_gridIndex, rankTwist, TameChar.pow, twist_one_spec,
    card_neg_gridSigns, show (1 : D.Twist).ψ = 1 by rfl] <;> first | match_scalars <;> grind | grind
```
