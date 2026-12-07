---
type: lemma
title: "Squared Weyl norm bound for the trivially twisted column lift"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound, grh_le_of_has_log_bound, grh_weyl_norm_sq_restrict_to_y_le, grh_exists_chain_eq_sum, grh_is_lift_weight_kappa, grh_weyl_norm_sq_nonneg, grh_le_branch_exp, grh_sqrt_weyl_norm_sq_sum_le, grh_card_std_classes_le_exp, grh_principal_level_le_column_level, grh_card_x, grh_norm_map_star_pi_g_sq, grh_has_log_upper_of_le, grh_jet_size_le_add, grh_diagram_weight_le_by_index, grh_prime_sum_eq_sum_local_ask, grh_weyl_norm_sq_comp_smul, grh_is_admissible_comb_single, grh_norm_jet_le_of_is_admissible_comb, grh_k_pos, grh_has_log_bound_scales, grh_has_log_bound_index_types, grh_has_log_bound_rules, grh_round_up_mem_icc, grh_log_n_mem_window, grh_log_level_target_mem_icc, grh_has_log_bound_weights, grh_w_le_two_mul_b, grh_twist_one_spec]
uses_definitions: [grh_is_good_datum, grh_weyl_norm_sq, grh_data_b_mu, grh_height_per_row, grh_nonsplit_primes, grh_gain, grh_budget, grh_data_a, grh_data_h2, grh_data_b, grh_data_k, grh_dir_cost, grh_jet_size, grh_forced_part, grh_local_ask, grh_data_b1, grh_data_b2, grh_nominal_weight, grh_weight_rep, grh_emb_fin, grh_parameters_2, grh_restrict_to_y, grh_column, grh_column_level, grh_parameters_c, grh_tops, grh_big_omega, grh_g_prod, grh_diagram_weight, grh_rank_at, grh_data_lift_kernel, grh_jet_scale, grh_data_n, grh_branch_exp, grh_border_u, grh_data_prime_sum, grh_formalization_conventions, grh_data_2, grh_data_n1, grh_data_w, grh_chain_comb, grh_data_pi, grh_has_weight, grh_hom_x, grh_int_vacuum, grh_is_admissible_comb, grh_is_lift_weight, grh_parameters_n1, grh_std_space_2, grh_tame_char_one, grh_translate_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.weylNormSq_Bmu_le"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "201-228"
  statement_hash: "f701cca6fe0d"
  proof_hash: "562e695b7267"
---

## Statement

Let $`P`$ be a parameter tuple, let $`D\in\mathrm{Data}(P)`$, and let $`\Psi`$ be a finitely supported complex-valued function on the translation tuples of $`D`$. Assume $`\mathrm{is\,good\,datum}(1,\Psi)`$ for the trivial twist. Write $`E=E_D`$, $`X_j=I_{X_\bullet}(j)`$, $`Y_m=I_{Y,D}(m_D)`$, and $`G_f(E,I)`$ for the unitary group of the identity matrix on the index set $`I`$ over the finite adeles of $`E`$. Let $`B_\mu^{1,\Psi}`$ be the restricted weighted theta-lift chain map at the trivial tame character, the $`\Psi`$-weighted combination of the $`m_D`$-stage theta-lift chains followed by the normalized restriction.

For every field automorphism $`\sigma`$ of $`\mathbb C`$, every column $`\phi\in \mathcal C_D`$, and every $`B\in\mathbb R`$, suppose that

```math
\bigl(\lVert\cdot\rVert_{G_{\mathrm{Weyl}}}^{2}\bigr)(\sigma\circ\phi(g))\le e^B
\qquad\text{for every }g\in G_f(E,X_0).
```

Write $`\kappa`$ for the family of column multiplicities of $`D`$, with $`\kappa_\tau(q)`$ counting the columns of height $`q`$ at the infinite place $`\tau`$ of $`E`$. Here a column is an algebraic form on $`X_0`$ of weight $`(\kappa,0)`$ fixed by right translation by $`K^{\mathrm{col}}_D(0)`$. The automorphism acts coordinatewise, and the squared Weyl norm of a coordinate vector $`v`$ is $`\mathrm{Re}(v^*Gv)`$ for the integer Weyl Gram matrix $`G`$ of the relevant index set and weight. Then for every $`h\in G_f(E,Y_m)`$,

```math
\bigl(\lVert\cdot\rVert_{G_{\mathrm{Weyl}}}^{2}\bigr)\bigl(\sigma\circ(B_\mu^{1,\Psi}\phi)(h)\bigr)
\le \exp\!\left(B+h_{0,D}+2\sum_{p\in \mathcal P_{\mathrm{ns}}}\mathrm{gain}(p)\log p+f\,a\,(\log b)^3\right).
```

Here $`h_{0,D}=h_{0,\mathrm{row}}(D)`$ is the height per row ([Definition A.380](../definitions/grh_height_per_row.md)). The prime sum is over natural primes $`p<{x_{D,\mathrm{scale}}}_1`$ with Legendre symbol $`(p\mid d_P)\ne1`$, including the ramified prime if it lies below the cutoff. The budget is $`f\,a\,(\log b)^3`$, where $`f=f_D`$, $`a=a^{\mathrm{round}}_D`$, and $`b=b_D`$. The stored logarithmic scale is $`\log b_D=\log b`$.

## Proof

Fix $`\sigma`$, $`\phi`$, and $`B`$ satisfying the hypothesis. Write $`m=m_D`$, $`k=k_D^{\mathrm{col}}`$, $`n_j=|X_j|`$, $`a=a^{\mathrm{round}}_D`$, $`b=b_D`$, $`x=x_{D,\mathrm{scale}}`$, $`x_1={x_{D,\mathrm{scale}}}_1`$, $`N=N_{\mathrm{lev}}`$, $`f=f_D`$, and $`C=c_{\mathrm{par}}`$. Let $`\Phi=V_E^\infty`$ and $`T=\mathrm{Tops}\subseteq\Phi`$, so $`f=|\Phi|`$. Put $`\ell=\log x`$, $`\ell_1=\log x_1`$, $`L=\log b`$, $`N_1=N_1(P,s_D)`$, $`\Omega=\Omega_{\mathrm{arch},P}(s_D)`$, and $`g_*=g_{\mathrm{lev}}(D)`$. Set $`J(q)=\mathrm{jet\,size}_D(q)`$ for $`q\in\mathbb N`$. By [Data.norm\_map\_star\_piG\_sq](grh_norm_map_star_pi_g_sq.md), the level element satisfies $`|\sigma(\overline{\pi_G})|^2=g_*`$, with conjugation taken before applying $`\sigma`$. The prime-product bound in part 15 of the [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) gives $`g_*>0`$. The period-factor bound in part 3 of the [logarithmic bounds for the different, root discriminant, level prime, and row count](grh_has_log_bound_index_types.md) gives $`\Omega>0`$. With $`u=\log(g_*/\Omega)`$, the jet-size formula $`J(q)=\log(q!)-q\log(\Omega/g_*)`$ [↗](../definitions/grh_jet_size.md) gives $`J(q)=\log(q!)+qu`$.

For a Weyl coordinate vector $`v`$ at any stage, put $`S_\sigma(v)=\sqrt{\bigl(\lVert\cdot\rVert_{G_{\mathrm{Weyl}}}^{2}\bigr)(\sigma\circ v)}`$. By [nonnegativity of the squared Weyl norm](grh_weyl_norm_sq_nonneg.md), $`S_\sigma(v)^2=\bigl(\lVert\cdot\rVert_{G_{\mathrm{Weyl}}}^{2}\bigr)(\sigma\circ v)`$. The [finite-sum triangle inequality for the twisted Weyl norm](grh_sqrt_weyl_norm_sq_sum_le.md) applies to $`S_\sigma`$. Since $`\sigma\circ(cv)=\sigma(c)(\sigma\circ v)`$, the Gram pairing gives $`S_\sigma(cv)^2=|\sigma(c)|^2S_\sigma(v)^2`$. Taking nonnegative square roots gives $`S_\sigma(cv)=|\sigma(c)|S_\sigma(v)`$. The hypothesis gives $`S_\sigma(\phi(g))\le e^{B/2}`$ for every $`g\in G_f(E,X_0)`$.

For $`0\le j<m`$, set $`d_{j,\tau,i}=\lambda^{\mathrm{diag}}\bigl((|X_{j+1}|)_{\tau\in\Phi},\kappa\bigr)(\tau,i)`$ for $`\tau\in\Phi`$ and $`0\le i<n_j`$. The rank function is constant across the places, with value $`n_{j+1}`$. Define

```math
\alpha_j=C(N_1n_jn_{j+1}+1)^2+fn_jn_{j+1}\log(2a+4)
+\frac12\sum_{\tau\in\Phi}\sum_{i=0}^{n_j-1}\left(\frac{d_{j,\tau,i}}{a+1}+J(d_{j,\tau,i})\right).
```

For a tuple $`z\in\mathrm{supp}\Psi`$, let $`V_j`$ be the Hermitian Hom space from the standard space on $`X_j`$ to the one on $`X_{j+1}`$. The standard spaces and their Hom space have identity Gram matrices and adelic frames ([Definition A.121](../definitions/grh_std_space_2.md) and The standard Hermitian space of maps from level $`j`$ to level $`j+1`$ [↗](../definitions/grh_hom_x.md)). The stage datum is $`\varrho_f(z_j)\theta^{\mathrm{vac}}_{V_j}`$, with $`\theta^{\mathrm{vac}}_{V_j}=c_{\mathrm{vac}}(s_D)^{n_jn_{j+1}}\varphi^\circ_{V_j}`$ ([Definition A.489](../definitions/grh_translate_datum.md) and [The scaled vacuum in the adelic Weil model](../definitions/grh_int_vacuum.md)). On the whole matrix index set $`\mathbb A_f(E)^{X_{j+1}\times X_j}`$, take $`r(z_j)=1`$ and $`r(t)=0`$ for $`t\ne z_j`$. With $`(n,d)=(0,0)`$, the support is allowed, $`d\,r(t)=0`$ belongs to the prescribed integral subring, and $`\sum_{t\in\mathrm{supp}r}|\gamma(r(t))|=1`$ for every field automorphism $`\gamma`$ of $`\mathbb C`$. The sum of the translates with coefficients $`r`$ is precisely the stage datum. This gives admissibility with the size condition imposed and bound $`1`$ ([Definition A.317](../definitions/grh_is_admissible_comb.md)).

Apply part 2 of [Bounds for conjugates of theta jets and Schur jet operators](grh_norm_jet_le_of_is_admissible_comb.md) to this datum with the positive truncation integer $`a+1`$. The stage kernel supplies the two characters with their weight and tame-character witnesses, the determinant-twisted Weil action, and the Schur jet of the series at scale $`\overline{\pi_G}\mathrm{per}_P(s_D)`$ ([Definitions A.492](../definitions/grh_data_lift_kernel.md) and [A.200](../definitions/grh_has_weight.md)). Its second character has weight $`\lfloor n_{j+1}/2\rfloor-w^{\mathrm{stage}}(j+1,\tau)`$ at $`\tau`$. By [The column counts give a lift weight at every successive rank](grh_is_lift_weight_kappa.md), we have $`n_j<n_{j+1}`$, the intervening column multiplicities vanish, and the source determinant exponent is this second weight plus $`\kappa_\tau(n_j)`$. These are the requirements of the [lift weight condition](../definitions/grh_is_lift_weight.md). In the jet estimate, $`\zeta=\overline{\pi_G}`$ and the number of variables is $`fn_jn_{j+1}`$. The diagram weight is $`d_{j,\tau,i}=\sum_{i<q<n_{j+1}}\kappa_\tau(q)`$, so the corresponding summand is $`d_{j,\tau,i}/(a+1)+J(d_{j,\tau,i})`$, and $`2(a+1)+2=2a+4`$.

Thus, for every $`g'\in G_f(E,X_j)`$, $`h'\in G_f(E,X_{j+1})`$, and input Weyl vector $`v`$, writing $`J_j^{\mathrm{ker}}`$ and $`\omega_j`$ for the kernel's jet map and Weil action, we have

```math
S_\sigma\!\left(J_j^{\mathrm{ker}}\bigl(\omega_j(g',h')\varrho_f(z_j)\theta^{\mathrm{vac}}_{V_j}\bigr)v\right)
\le e^{\alpha_j}S_\sigma(v).
```

Let $`F`$ be the $`\Psi`$-weighted chain of the $`m`$ lifts applied to $`\phi`$, as a stage-$`m`$ form before restriction ([Definition A.494](../definitions/grh_chain_comb.md)). For $`j<m`$, put $`c_j=\#\bigl(\Gamma_{I_{X_j},f}\backslash G_f(E,X_j)/K^{\mathrm{col}}_D(j)\bigr)`$, where $`\Gamma_{I_{X_j},f}`$ is the finite adelic image of the rational unitary group of the identity matrix $`I_{X_j}`$ and $`\#`$ is the natural-number count, with value $`0`$ for an infinite set. Fix $`g\in G_f(E,X_m)`$. The chain uses the tame character underlying $`1_{\mathrm{Twist}}`$, which is the [trivial tame character](../definitions/grh_tame_char_one.md). The good-datum hypothesis gives joint invariance for the translated data ([Definition A.394](../definitions/grh_is_good_datum.md)). Apply the [finite sum decomposition with bounds for a jointly invariant theta-lift chain](grh_exists_chain_eq_sum.md) with the size functions $`(g',v)\mapsto S_\sigma(v)`$, the stage factors $`r(j)=e^{\alpha_j}`$ for $`j<m`$ and $`r(j)=1`$ for $`j\ge m`$, and input bound $`e^{B/2}`$. With $`q=\prod_{j<m}c_j`$, this gives

```math
F(g)=\sum_{0\le i<q}\sum_{z\in\mathrm{supp}\Psi}\Psi(z)v_{i,z},
\qquad S_\sigma(v_{i,z})\le\exp\!\left(\frac B2+\sum_{j<m}\alpha_j\right).
```

Here $`v_{i,z}`$ is the image of the pure tensor of the translated data for $`z`$ under the $`i`$th linear map in the decomposition. The outer sum is empty if $`q=0`$.

By [Lemma A.488](grh_twist_one_spec.md), $`Q(1_{\mathrm{Twist}})=\varnothing`$. The good-datum coefficient bound in [Definition A.394](../definitions/grh_is_good_datum.md) therefore gives $`\sum_{z\in\mathrm{supp}\Psi}|\sigma(\Psi(z))|\le e^{x^{60}}`$. By [Cardinality of the basis index set](grh_card_x.md) and [Definition A.357](../definitions/grh_data_n.md), $`n_j=k+j(t_{\mathrm{aux},D}+1)`$, so $`n_j\le n_m`$ for $`j\le m`$. At each $`j<m`$, the principal congruence subgroup at $`\overline{\pi_G}\pi`$, for the chosen algebraic integer $`\pi`$ with $`\pi\overline\pi=N`$ ([Chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md)), lies in $`K^{\mathrm{col}}_D(j)`$ by [The principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md). The [exponential bound for the number of standard unitary double cosets](grh_card_std_classes_le_exp.md) gives $`c_j\le e^{x^{30}}`$. Applying the triangle inequality to the two finite sums and using homogeneity gives

```math
S_\sigma(F(g))\le\exp\!\left(\frac B2+x^{60}+mx^{30}+\sum_{j<m}\alpha_j\right).
```

Fix $`h\in G_f(E,Y_m)`$. By [Definition A.495](../definitions/grh_data_b_mu.md), $`(B_\mu^{1,\Psi}\phi)(h)`$ is the normalized restriction of $`F`$ at $`h`$ (Normalized restriction of algebraic forms from $`X_m`$ to $`Y_m`$ [↗](../definitions/grh_restrict_to_y.md)). The associated point $`\mathrm{diag}(h,1)\in G_f(E,X_m)`$ uses the specified identification of $`Y_m`$ with the indices of $`X_m`$ other than the last. The squared Weyl norm bound for restriction to $`Y_m`$ [↗](grh_weyl_norm_sq_restrict_to_y_le.md) bounds the output squared norm after applying $`\sigma`$ by the corresponding squared norm of $`F`$ at $`\mathrm{diag}(h,1)`$ times $`\exp\bigl(x^{70}-(\sum_{\tau\in\Phi}e^{\mathrm{br}}(\tau))\log N\bigr)`$. Part 4 of the index-type bounds gives $`\log N>0`$. Hence the [lower bound for the branching exponent at an infinite place](grh_le_branch_exp.md) and $`\kappa_\tau(1)=a\,\mathbf 1_T(\tau)`$ give

```math
-\left(\sum_{\tau\in\Phi}e^{\mathrm{br}}(\tau)\right)\log N
\le -|T|a\log N+2fb\log N.
```

Squaring the bound for $`S_\sigma(F(\mathrm{diag}(h,1)))`$ therefore bounds the squared norm in the conclusion by the exponential of

```math
B-|T|a\log N+2fb\log N+x^{70}+2x^{60}+2mx^{30}+2\sum_{j<m}\alpha_j.
```

We estimate this exponent using the scales in $`D`$. Since $`s_D\ge22`$ by the power condition in [Definition A.373](../definitions/grh_data_2.md) and $`s_D\le32\ell`$, the scale inequalities apply. The positive multiple $`N_0`$ of $`18480`$ satisfies $`18480\le N_0\le C`$, since the other terms defining $`C`$ are nonnegative by [The parameter constant from the jet-conjugate generator theorem](../definitions/grh_parameters_c.md). Thus $`10^{12}C\le\log L\le\ell/100`$, $`\ell\ge100`$, $`\ell_1\ge10^6\ell`$, and $`L\ge10^6\ell_1`$.

By [Definition A.365](../definitions/grh_parameters_n1.md), multiplying the tower-degree bound in part 10 of the scale bounds by $`N_0\le C\le L`$ gives $`N_1\le\exp(11\ell+6(\log L)/5)<e^{12\ell}`$. The closed interval bound for rounding up to a multiple of $`N_1`$ [↗](grh_round_up_mem_icc.md) gives $`xb\le a\le xb+N_1\le e^{L+\ell+1}`$. Hence $`a/x\le e^{L+1}`$ and $`a/x_1\le e^{L-\ell_1+\ell+1}`$. The lower bound $`a\ge xb`$ gives $`a/x\ge e^L`$ and $`a/x_1\ge e^{L-\ell_1}`$, so the rounding interval applies to both quotients. Both upper exponents exceed $`12\ell`$, so rounding each quotient adds at most $`N_1`$ and gives $`b_1\le e^{L+2}`$ and $`b_2\le e^{L-\ell_1+\ell+2}`$.

Parts 15 and 16 of the scale bounds give $`e^{20L}\le g_*\le e^{22L}`$ and $`h_2\le e^{40\ell+25}`$. The root-discriminant bound in part 2 of the index-type bounds gives $`10\ell\le\log\mathrm{rd}_E\le12\ell`$. The absolute Chowla–Selberg term is at most $`C\le\ell/10^{14}`$, so the formula for $`\Omega`$ and $`0<\log(2\pi)<2`$ give $`-13\ell\le\log\Omega\le0`$. [Lemma A.307](grh_log_n_mem_window.md) gives $`\lambda(D)\le\log N\le\lambda(D)+\sqrt L`$. The [bounds for the logarithmic level target](grh_log_level_target_mem_icc.md) give $`\lambda(D)\in[mL,29mL]`$ because $`L=\log b_D`$. Since $`m\ge1`$ and $`L\ge1`$, we have $`mL\le\log N\le29mL+\sqrt L\le30mL`$. Using the lift-count bound $`m\le e^{\ell/2+2}`$ from part 4 of the scale bounds, $`30\le e^{30}`$, and $`\ell\ge100`$, we obtain

```math
\begin{gathered}
e^{L+\ell}\le a\le e^{L+\ell+1},\qquad b_1,b_2\le e^{L+2},\qquad h_2\le e^{40\ell+25},\\
e^{20L}\le g_*\le e^{22L},\qquad e^{-13\ell}\le\Omega\le1,\qquad
0<\log N\le L e^{\ell/2+32}\le L e^\ell.
\end{gathered}
```

In particular, $`0\le u\le22L+13\ell\le23L`$ and $`J(q)\ge0`$ for every $`q\in\mathbb N`$. Since $`a\ge1`$ and $`2a+4\le6a`$, we have $`\log(2a+4)\le\log 6+L+\ell+1\le2L`$. Also $`b\log N\le e^{L+\ell/2+\log L+32}\le e^{L+\ell+\log L}\le aL`$ since $`\ell\ge100`$, so $`2fb\log N\le2faL`$.

For the rank and field-size factors, the logarithmic upper bounds give $`m\le e^{\ell/2+2}\le e^\ell`$, $`k\le e^{5\ell+3}`$, and $`t_{\mathrm{aux},D}\le e^{5\ell+8}`$. The final-rank bound gives $`n_m\le e^{5.5\ell+12}\le e^{6\ell}`$. Since $`n_j,n_{j+1}\le n_m`$ for $`j<m`$, [monotonicity of the logarithmic upper bound for natural numbers](grh_has_log_upper_of_le.md) passes the estimate to both ranks. The field-size bounds give $`e^{11\ell}\le f\le e^{11\ell+(\log L)/5+C}\le e^{12\ell}`$, since $`10^{12}C\le\log L\le\ell/100`$. We also have $`|C|\le L`$ from the logarithmic upper bound for $`c_{\mathrm{par}}`$. The conductor and rank estimates now give $`N_1n_jn_{j+1}+1\le e^{12\ell+6\ell+6\ell+1}\le e^{25\ell}`$ for $`j<m`$.

To estimate the diagram-weight contributions, let $`w_0(\tau)=w^{\mathrm{stage}}(0,\tau)`$. For $`i<n_j`$, put $`r_{\tau,0}=a\mathbf 1_T(\tau)`$, $`r_{\tau,i}=w_0(\tau)`$ for $`1\le i<k`$, and $`r_{\tau,i}=0`$ for $`i\ge k`$. Put $`\epsilon_i=h_2^2+(b_1+b_2)\mathbf 1_{\{0\}}(i)`$. The [rowwise upper bound for the diagram weight](grh_diagram_weight_le_by_index.md) gives the first inequality in

```math
d_{j,\tau,i}\le r_{\tau,i}+\epsilon_i\le2a.
```

For the second inequality, $`h_2^2\le e^{80\ell+50}<e^{L-1}`$, so $`b_1+b_2+h_2+h_2^2\le e^{L+5}\le a`$. At $`i=0`$ this gives $`\epsilon_0\le a`$ and $`r_{\tau,0}\le a`$. Since $`0\le2m`$, the upper bound of twice the scale $`b`$ for the weights [↗](grh_w_le_two_mul_b.md) gives $`w_0(\tau)\le2b\le e^{L+2}`$ at stage zero. For $`i>0`$ it follows that $`r_{\tau,i}+\epsilon_i\le w_0(\tau)+h_2^2\le e^{L+3}\le a`$. The jet-size bound for an index at most $`r+e`$ [↗](grh_jet_size_le_add.md) gives

```math
J(d_{j,\tau,i})\le J(r_{\tau,i})+\epsilon_i\bigl(\log(2a+1)+u\bigr)
\le J(r_{\tau,i})+25L\epsilon_i.
```

Indeed, $`J`$ is increasing because $`u\ge0`$, and increasing the factorial argument from $`r_{\tau,i}`$ to $`r_{\tau,i}+\epsilon_i`$ inserts $`\epsilon_i`$ factors of size at most $`2a`$. The error sums satisfy

```math
\sum_{j<m}\sum_{\tau\in\Phi}\sum_{i<n_j}\epsilon_i
\le fm(b_1+b_2+n_mh_2^2)\le fa.
```

For the last inequality, $`m(b_1+b_2)\le e^{L+\ell/2+5}`$ and $`mn_mh_2^2\le e^{87\ell+50}`$. Both upper exponents are below $`L+\ell-2`$ since $`\ell\ge100`$ and $`L\ge10^{12}\ell`$, and $`e^{L+\ell-2}\le e^{-2}a\le a/2`$ because $`a\ge e^{L+\ell}`$. Each $`d_{j,\tau,i}/(a+1)`$ is at most $`2`$. The rank formula and [positivity of the rank](grh_k_pos.md) give $`n_j\ge k>0`$. Since $`J(0)=0`$, the sum of the $`J(r_{\tau,i})`$ is $`m\bigl(|T|J(a)+(k-1)\sum_{\tau\in\Phi}J(w_0(\tau))\bigr)`$. Nonnegativity of $`J`$ bounds this by $`m\bigl(|T|J(a)+k\sum_{\tau\in\Phi}J(w_0(\tau))\bigr)`$.

For each $`j<m`$, the bounds on $`C`$, the conductor and the ranks give

```math
2C(N_1n_jn_{j+1}+1)^2+2fn_jn_{j+1}\log(2a+4)
\le 2Le^{50\ell}+4fLe^{12\ell}\le6fLe^{50\ell}.
```

The last term is at most $`b`$, since $`62\ell+\log L+6<L`$. Also $`n_j\le\sqrt b`$ since $`6\ell<L/2`$. Summing over stages gives

```math
\begin{aligned}
&x^{70}+2x^{60}+2mx^{30}
 +2\sum_{j<m}C(N_1n_jn_{j+1}+1)^2\\
&\quad+2\sum_{j<m}fn_jn_{j+1}\log(2a+4)+2f\sum_{j<m}n_j\\
&\le5e^{70\ell}+mb+2fm\sqrt b.
\end{aligned}
```

The three terms on the right have upper exponents $`70\ell+5`$, $`L+\ell/2+2`$, and $`L/2+12.5\ell+4`$, respectively. Each is below $`L+12\ell+\log L`$, a lower bound for $`\log(faL)`$, so their sum is at most $`3faL`$. Including the diagram-weight error and $`2fb\log N`$ now bounds the exponent by

```math
B-|T|a\log N+m\left(|T|J(a)+k\sum_{\tau\in\Phi}J(w_0(\tau))\right)+faL^3,
```

because the total error is at most $`(25+3+2)faL`$ and $`L^2\ge30`$.

Finally, the [logarithmic bounds for nominal weights and lift weights](grh_has_log_bound_weights.md) give $`w^{\mathrm{nom}}(\tau)\le e^{L+1}\le e^{L+\ell}\le a`$ for every $`\tau`$. Apply the [prime-sum decomposition into local asks](grh_prime_sum_eq_sum_local_ask.md) with cutoff $`\lceil x_1\rceil`$ to $`a`$ and to each nominal weight. Since $`x_1>0`$, the natural-number ceiling agrees with the ordinary ceiling. As $`\lceil x_1\rceil-1<x_1\le\lceil x_1\rceil`$, a natural number $`p`$ satisfies $`p<\lceil x_1\rceil`$ exactly when $`p<x_1`$. If $`(p\mid d_P)=1`$, the factor in the [local ask at a natural number](../definitions/grh_local_ask.md) is zero, so the prime sums can be restricted to $`\mathcal P_{\mathrm{ns}}`$. Interchanging the finite prime and place sums and using the definitions of the divisibility gain ([Definition A.361](../definitions/grh_gain.md)) and the [forced divisibility at a natural number](../definitions/grh_forced_part.md) gives

```math
2\sum_{p\in \mathcal P_{\mathrm{ns}}}\mathrm{gain}(p)\log p
=m\left(\sum_{\tau\in T}\mathrm{prime\,sum}_D(a,\tau)
+k\sum_{\tau\in\Phi}\mathrm{prime\,sum}_D(w^{\mathrm{nom}}(\tau),\tau)\right).
```

These are the terms subtracted from the jet sizes in the height per row ([Definition A.380](../definitions/grh_height_per_row.md)) and its directional cost ([Definition A.379](../definitions/grh_dir_cost.md)). Adding $`h_{0,D}`$ to the gain identity therefore gives $`m\bigl(|T|J(a)+k\sum_{\tau\in\Phi}J(w_0(\tau))\bigr)-|T|a\log N`$. With $`faL^3=f\,a\,(\log b)^3`$, monotonicity of the exponential gives the asserted bound for the arbitrary point $`h`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/LocalStatement.lean#L201-L228)

```lean
/-- Size bound. Let Ψ be good for the trivial twist, σ in Aut ℂ. If a column φ has ‖σφ‖² ≤ e^B
everywhere, then ‖σB_μφ‖² ≤ exp(B + h₀ + 2∑_p gain(p) log p + fa(log b)³) everywhere, p < x₁
non-split, h₀ = `Data.heightPerRow`. -/
lemma Data.weylNormSq_Bmu_le (H : IsGoodDatum 1 Ψ) {σ : ℂ ≃+* ℂ} {φ B} (hB : ∀ g,
  weylNormSq (σ ∘ φ.1.1 g) ≤ exp B) h : weylNormSq (σ ∘ (D.Bμ .one Ψ φ).1 h) ≤
  exp (B + D.heightPerRow + 2 * ∑ p ∈ D.nonsplitPrimes, D.gain p * log p + D.budget) :=
  (D.weylNormSq_restrictToY_le σ ..).trans ((exists_chain_eq_sum H.joint_invariant (fun _ _
  y ↦ √(weylNormSq (σ ∘ y))) (by bound) (fun _ _ _ _ _ _ ↦ (P.norm_jet_le_of_isAdmissibleComb
  (.single _ ⟨⟩) ..).2 D.a.succPNat (isLiftWeight_kappa ..)) (by bound) _).elim fun f e ↦ by
  erw [← sq_sqrt (weylNormSq_nonneg (σ ∘ _)), ← e.2]
  grw [← le_branchExp, sqrt_weylNormSq_sum_le, sqrt_weylNormSq_sum_le]; simp
  grw [e.1 _ _ ‹_›, ← sum_mul, Fin.sum_const, nsmul_eq_mul, (id (H.size_le rfl σ) : Ψ.1.sum _ ≤ _),
    Nat.cast_prod, prod_range, prod_range,
    D.card_stdClasses_le_exp (principalLevel_le_columnLevel ..) (by simp [↓card_X, n])]
  simp [-sum_add_distrib, ← exp_sum, ← exp_half, ← exp_add,
    ← exp_nsmul, ↓card_X, ↓norm_map_star_piG_sq,
    ← inv_div (P.bigOmega _), -inv_div, ← sub_eq_add_neg, ← add_sub, ← jetSize.eq_1, n]
  grw [nonsplitPrimes, ← filter_filter, sum_filter_of_ne fun _ _ ↦
    mt fun h ↦ by simp [gain, forcedPart, localAsk, h],
    ← tsub_le_iff_left, sum_le_sum fun (j : Fin D.m) _ ↦ have := D.hasLogUpper_of_le j.2.le; by
    grewrite [jetSize_le_add _ (D.diagramWeight_le_by_index j.2 ..),
      D.diagramWeight_le_by_index j.2, show ite .. + _ ≤ 2 * D.a by grind [κ,
      (D.nat_le_of_hasLogBound : D.b₁ + D.b₂ + D.h₂ + D.h₂ ^ 2 ≤ D.a)], (?_ : _ - _ ≤ ↑D.m)]
    simp [← mul_sum, ↓apply_ite D.jetSize, jetSize, sum_ite, filter_ne', ← Nat.Ico_zero_eq_range]
    grw [(?_ : _ * _ + _ ≤ D.b), (?_ : D.k + _ ≤ √D.b)]
    repeat use D.le_of_hasLogBound]
  simp [heightPerRow, dirCost, jetSize, (D.le_of_hasLogBound : D.nominalWeight _ ≤ D.a), gain,
    forcedPart, κ, apply_ite, ← mul_sum, sum_mul, add_mul, mul_assoc, (filter ..).sum_comm,
    D.primeSum_eq_sum_localAsk .refl, -tsub_le_iff_right]; ring; use D.le_of_hasLogBound)
```
