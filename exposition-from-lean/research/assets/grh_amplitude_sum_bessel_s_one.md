---
type: lemma
title: "Full Bessel amplitude sum at identity reduction"
status: draft
source:
  kind: note
depends_on: [grh_is_stable_bessel_s, grh_unip_covolume_pos, grh_eq_and_mem_class_unip_of_bessel_s, grh_has_sum_amplitude_sum_change_of_weight, grh_tsum_class_cutoff_eq_one, grh_lintegral_class_cutoff_eq_unip_covolume, grh_is_haar_measure_haar_u, grh_is_unimodular_haar_of_free_entries, grh_mem_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_injective_free_entries_bessel_u, grh_measure_preserving_free_entries_bessel_haar, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon, grh_compact_dual_haar_measure, grh_to_bessel_h_mem, grh_mem_unitri_group_of_mem_floor_group, grh_measure_preserving_conj_bessel, grh_measure_preserving_pi_orbit_measure, grh_mem_bessel_s_iff_frame_image]
uses_definitions: [grh_amplitude_sum, grh_rat_middle, grh_unip_covolume, grh_class_cutoff, grh_class_unip, grh_bessel_kernel, grh_bessel_fn, grh_filling_is_admissible, grh_filling_classes, grh_bessel_coord, grh_terms_over, grh_g_res, grh_rat_to_fin, grh_rat_to_inf, grh_bessel_quot_measure, grh_bessel_haar, grh_is_bessel_function, grh_wave, grh_simple_root_sum, grh_is_cut_pair, grh_bessel_system, grh_formalization_conventions, grh_embed_h, grh_bessel_frame, grh_bessel_index, grh_bessel_u, grh_fi_level, grh_free_entries, grh_haar_u, grh_has_cutoff, grh_is_cutoff, grh_orbit_measure, grh_shape_2, grh_shape_j1, grh_stably_unram, grh_term_position]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeSum_besselS_one"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "201-220"
  statement_hash: "cdd091066446"
  proof_hash: "040a7432bc13"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Assume $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape and let $`S`$ be a filling over $`E`$ of shape $`\mathfrak s`$ satisfying the admissibility conditions.

Let $`T=\mathsf S`$ be the rational Bessel subgroup of $`U(J_{T_N})(E)`$ defined by the unitriangular conditions for the full frame $`(e_1,\ldots,e_\rho,z)`$ for the standard middle Gram matrix $`T_{S,E}`$. Let $`c,c'`$ range over the double-coset classes $`\mathcal C_S`$ for the standard unitary group of $`X_0`$ at the column level of $`S`$. Let $`i,j`$ range over $`I_{S,\mathrm{coord}}=\prod_{v\mid\infty} I_v`$, where $`I_v`$ is the coordinate index set of the Bessel system at $`v`$. Write $`A_T^{\mathrm{full}}(c,1,c')`$ for the vector-valued sum of the full Bessel amplitudes over $`T\cap \mathcal T^{\mathrm{over}}(c,1,c')`$. Here $`1`$ is the identity of the finite reduction group $`\mathsf G_S`$. Equivalently, the sum is indexed by the $`\gamma\in T`$ for which $`h_c^{-1}\iota(\gamma)_f h_{c'}`$ belongs to the principal level, where $`\iota(\gamma)_f`$ is the finite adelic image of $`\gamma`$ in lattice coordinates and $`h_c`$ and $`h_{c'}`$ are the images of the chosen class representatives. The sum is unconditional, with the convention that it is zero for a nonsummable family.

For every $`c,c'`$ and every $`i,j`$ in these domains, with $`\nu=d_{\mathrm{unip},S}\in\mathbb R`$, one has the equality in $`\mathbb C`$

```math
\bigl[A_T^{\mathrm{full}}(c,1,c')\bigr]_{i,j}
=
\begin{cases}
\nu,& c=c'\text{ and }i=j,\\
0,&\text{otherwise}.
\end{cases}
```

## Proof

Write $`X=T\cap\mathcal T^{\mathrm{over}}(c,1,c')`$. By [Definitions A.656](../definitions/grh_terms_over.md) and [A.653](../definitions/grh_term_position.md), every $`\gamma\in X`$ lies in $`T=\mathsf S`$ and has term position $`h_c^{-1}\iota(\gamma)_f h_{c'}`$ in the principal level $`K(g)`$, the kernel of the reduction map in the finite adelic group. The result [A principal-level Bessel term forces equality of the classes and unipotent membership](grh_eq_and_mem_class_unip_of_bessel_s.md) gives $`c=c'`$ and $`\gamma\in\mathsf U_c(g)=(\mathsf U_\bullet(g))(c)`$. If $`c\ne c'`$, then $`X`$ is empty and the unconditional sum of [Definition A.668](../definitions/grh_amplitude_sum.md) is zero.

Now set $`c'=c`$ and write $`\Gamma=\mathsf U_c(g)`$ and $`\beta_c=\beta^{\mathrm{class}}_S(c)`$, using the definitions [The rational unipotent subgroup at a double-coset class](../definitions/grh_class_unip.md) and [Archimedean cutoff attached to a double coset class](../definitions/grh_class_cutoff.md). Write $`\gamma_\infty`$ for the rescaled archimedean image of $`\gamma`$ and $`G_\infty=\prod_{v\mid\infty}G_1`$. Equip $`G_\infty`$ with the product Haar measure $`dy`$ built from the Cayley-chart measure $`\mu=d\mu_{J_{T_1}}`$ on $`G_1`$ (see [Change of weight for amplitude sums](grh_has_sum_amplitude_sum_change_of_weight.md) and [Cayley-chart measure on the unitary group of a Hermitian involution](../definitions/grh_haar_u.md)). Define the extended nonnegative weight $`\phi(\gamma,y)=\mathbf 1_{\{1\}}(\gamma)\beta_c(y)`$ on $`U(J_{T_N})(E)\times G_\infty`$. In the definition of the class cutoff, $`\beta_c=\chi_c\omega_c`$. By [Discreteness and a counting-measure cutoff for the archimedean image of a class unipotent subgroup](grh_exists_cutoff_class_unip.md) applied to the frame-fixing subgroup $`\mathsf U_c^0(g)\le\Gamma`$, the chosen cutoff $`\chi_c`$ is measurable. Since $`S`$ satisfies the admissibility conditions of [Definition A.665](../definitions/grh_filling_is_admissible.md) and $`E`$ contains a primitive $`5040`$th root of unity, [Hilbert's epsilon selects a box-partition weight](grh_is_box_partition_epsilon.md) gives measurability of the selected weight $`\omega_c`$. Thus $`\beta_c=\chi_c\omega_c`$ is measurable. Each section $`\phi(\gamma,\cdot)`$ equals $`\beta_c`$ for $`\gamma=1`$ and zero otherwise, so it is measurable.

The root-of-unity hypothesis is stable unramifiedness as in [Definition A.111](../definitions/grh_stably_unram.md). To apply [Change of weight for amplitude sums](grh_has_sum_amplitude_sum_change_of_weight.md), use the two-sided unipotent stability of the rational Bessel subgroup from [Lemma A.677](grh_is_stable_bessel_s.md) and check the weight normalization. For $`\gamma\in X`$ and $`y\in G_\infty`$, the sum of $`\phi(u_1\gamma u_2^{-1},(u_1)_\infty y)`$ over $`(u_1,u_2)\in\Gamma\times\Gamma`$ is supported on the pairs with $`u_2=u_1\gamma`$. Since $`\gamma\in\Gamma`$, each $`u_1\in\Gamma`$ has the unique partner $`u_2=u_1\gamma\in\Gamma`$. Restricting the extended nonnegative sum to these pairs gives

```math
\sum_{u_1\in\Gamma}\beta_c\bigl((u_1)_\infty y\bigr)=1
```

by [The class cutoff sums to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md). The change-of-weight theorem therefore gives an unconditionally norm-convergent sum with value $`A_T^{\mathrm{full}}(c,1,c)`$ and summands

```math
\int_{G_\infty}\phi(\gamma,y)_{\mathbb R}\mathcal K_{S,\mathrm{full}}(\gamma,y)\,dy
\qquad(\gamma\in X).
```

It also gives Bochner integrability of each weighted kernel $`y\mapsto\phi(\gamma,y)_{\mathbb R}\mathcal K_{S,\mathrm{full}}(\gamma,y)`$. The subscript $`\mathbb R`$ denotes the map $`[0,\infty]\to\mathbb R`$ that sends $`+\infty`$ to zero, as in [Total-function conventions inherited from Lean and Mathlib](../definitions/grh_formalization_conventions.md). The identity belongs to $`X`$ because it lies in $`T`$ and has term position $`h_c^{-1}\iota(1)_f h_c=1\in K(g)`$. Every summand indexed by $`\gamma\ne1`$ vanishes. By uniqueness of the unconditional sum, $`A_T^{\mathrm{full}}(c,1,c)`$ equals the single integral at $`\gamma=1`$.

For $`v\mid\infty`$ and $`a\in I_v`$, put $`w_{v,a}(x)=(W_{v,\mathrm{full}}(x))_a`$, where $`W_{v,\mathrm{full}}`$ is the full Bessel function of the local Bessel system $`S_{\mathrm{loc}}(v)`$. Continuous $`\mathbb C`$-linear coordinate evaluation at $`(i,j)`$ commutes with the Bochner integral of the integrable weighted kernel at $`\gamma=1`$. Since $`1_\infty=1`$, the definitions [Archimedean Bessel kernel](../definitions/grh_bessel_kernel.md) and [Product of local Bessel coordinates over the infinite places](../definitions/grh_bessel_fn.md) give

```math
\bigl[A_T^{\mathrm{full}}(c,1,c)\bigr]_{i,j}
=\int_{G_\infty}\beta_c(y)_{\mathbb R}
 \prod_{v\mid\infty}w_{v,i_v}(y_v)\overline{w_{v,j_v}(y_v)}\,dy.
```

We verify the measure properties used on $`G_1=U(J_{T_1})`$. By the definition [Complex Gram matrix of the full split space](../definitions/grh_shape_j1.md), $`J_{T_1}^*=J_{T_1}`$ and $`J_{T_1}^2=I`$, so $`J_{T_1}`$ is a Hermitian involution. The designated measure is the Cayley-chart measure $`\mu=d\mu_{J_{T_1}}`$ used in [Cutoff-weighted measure for the Bessel left quotient](../definitions/grh_bessel_quot_measure.md) and in the change-of-weight theorem. By the [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md), $`\mu`$ is left Haar on $`G_1`$, hence left invariant, finite on compact sets, and positive on nonempty open sets. The equation $`g^*J_{T_1}g=J_{T_1}`$ gives $`J_{T_1}g^*J_{T_1}`$ as a left inverse of $`g`$, so $`g`$ is invertible. Thus $`G_1`$ is the closed set cut out by this equation in the finite-dimensional matrix space $`M_{I_{\mathrm{Bessel}}}(\mathbb C)`$. It is second countable and is covered by the compact sets $`K_m=\{g\in G_1:\|g\|_{\mathrm{op}}\le m\}`$ for integers $`m\ge1`$. Since $`\mu(K_m)<\infty`$, $`\mu`$ is $`\sigma`$-finite.

Equip the real-place Bessel unipotent subgroup $`\mathsf U\le G_1`$ (see [Block unitriangular subgroup of the split unitary group](../definitions/grh_bessel_u.md)) with its subspace topology, Borel $`\sigma`$-algebra, and pushforward measure $`\lambda=du_{\mathfrak s}`$ from [Pushforward measure on the Bessel unipotent subgroup](../definitions/grh_bessel_haar.md). Write $`e_a,e_a^*`$ for the first and last hyperbolic basis indices in $`I_{\mathrm{Bessel}}`$ with $`0\le a<\varrho`$, as in [Bessel basis index set of a shape](../definitions/grh_bessel_index.md) and [Definition A.58](../definitions/grh_bessel_frame.md). The first block corresponds to $`(e_1,\ldots,e_\rho)`$ in the statement, with $`\varrho=\rho`$. Apply the [free-entry Haar criterion](grh_is_unimodular_haar_of_free_entries.md) with subgroup $`\mathsf U`$ and measure $`\lambda`$.

- By the [Entrywise criterion for membership in the Bessel unipotent subgroup](grh_mem_bessel_u.md), an element $`u\in G_1`$ belongs to $`\mathsf U`$ exactly when $`u_{rs}=\delta_{rs}`$ for all $`r,s\in I_{\mathrm{Bessel}}`$ satisfying $`P(r,s)`$, where $`P(r,s)`$ means $`\mathrm{lev}(s)\le\mathrm{lev}(r)`$ with levels as in [Definition A.57](../definitions/grh_fi_level.md).
- Define $`p`$ on $`\{0,\ldots,\varrho-1\}\times I_{\mathrm{Bessel}}`$ by

  $`\displaystyle p(a,r)\iff \neg P(e_a,r)\text{ and }\mathrm{lev}(r)<2\varrho-a.`$

  Since $`\mathrm{lev}(e_a)=a`$, this is $`a<\mathrm{lev}(r)<2\varrho-a`$. The levels are $`b`$ on $`e_b`$, $`\varrho`$ on the middle block $`\kappa\sqcup\{z\}`$, and $`2\varrho-b`$ on $`e_b^*`$ for $`0\le b<\varrho`$. Hence $`Q=\{(a,r):p(a,r)\}`$ consists of the pairs $`(a,r)`$ with $`r`$ in the middle block and the pairs $`(a,e_b)`$ and $`(a,e_b^*)`$ with $`a<b`$.

- The subgroup in the criterion is $`\mathsf U`$ itself. The local Bessel subgroup $`\mathsf S_1\le G_1`$ normalizes it by [the Bessel subgroup normalizes the unipotent subgroup](grh_bessel_s_le_normalizer_bessel_u.md).
- The free-entry map $`\mathrm{ent}_p\colon\mathsf U\to\mathbb C^Q\times\mathbb R^{\{0,\ldots,\varrho-1\}}`$ (see [Continuous real-linear extraction of selected matrix entries](../definitions/grh_free_entries.md)) is [injective](grh_injective_free_entries_bessel_u.md) on $`\mathsf U`$. It is measurable and pushes $`du_{\mathfrak s}`$ forward to Lebesgue measure [↗](grh_measure_preserving_free_entries_bessel_haar.md), with planar Lebesgue measure on each complex coordinate and an empty product interpreted as a singleton of mass $`1`$. If $`\varrho=0`$, the entry conditions give $`\mathsf U=\{1\}`$ and the coordinate space is a singleton of mass $`1`$, so the hypotheses still hold.

The free-entry Haar criterion therefore gives that $`\lambda=du_{\mathfrak s}`$ is a $`\sigma`$-finite left Haar measure on $`\mathsf U`$, invariant under right translation and inversion. The left multiplication action of $`\mathsf U`$ on $`G_1`$ admits a cutoff with respect to $`\lambda`$ in the sense of [Existence of a cutoff for a scalar multiplication](../definitions/grh_has_cutoff.md).

Let $`\mu_Q=d\dot g_{\mathfrak s}`$ be the Bessel quotient measure from [Cutoff-weighted measure for the Bessel left quotient](../definitions/grh_bessel_quot_measure.md). It is the measure $`d\mu_Q=\beta\,d\mu`$ of [Orbit measure defined by a chosen cutoff](../definitions/grh_orbit_measure.md), with $`\beta\colon G_1\to[0,\infty]`$ selected by Hilbert's epsilon for the predicate in [Cutoff property](../definitions/grh_is_cutoff.md). Cutoff existence was established above, so by these definitions and the [Total-function conventions inherited from Lean and Mathlib](../definitions/grh_formalization_conventions.md), the selected function $`\beta`$ satisfies the predicate. Thus $`\beta`$ is Borel measurable and $`\int_{\mathsf U}^-\beta(ux)\,d\lambda(u)=1`$ for every $`x\in G_1`$. Continuity of matrix multiplication makes $`u\mapsto\beta(ux)`$ Borel measurable on $`\mathsf U`$ for each $`x`$. The lower integral in the [Cutoff property](../definitions/grh_is_cutoff.md) is therefore the ordinary nonnegative Lebesgue integral,

```math
\int_{\mathsf U}\beta(ux)\,d\lambda(u)=1\qquad(x\in G_1).
```

To see that $`\mu_Q`$ is $`\sigma`$-finite, note that $`\mathsf U`$ and $`G_1`$ are second countable as subspaces of $`M_{I_{\mathrm{Bessel}}}(\mathbb C)`$ and multiplication $`\mathsf U\times G_1\to G_1`$ is continuous. Hence $`(u,x)\mapsto\mathbf 1_{\{\beta=\infty\}}(ux)\beta(x)`$ is measurable for $`\mathcal B(\mathsf U)\otimes\mathcal B(G_1)`$. For each $`x`$, the finite integral $`\int_{\mathsf U}\beta(ux)\,d\lambda(u)=1`$ implies $`\lambda(\{u\in\mathsf U:\beta(ux)=\infty\})=0`$. Since $`\lambda`$ and $`\mu`$ are $`\sigma`$-finite, Tonelli's theorem gives zero upon integrating this function first in $`u`$, using $`0\cdot\infty=0`$. Integrate first in $`x`$ and substitute $`y=ux`$ using the left invariance of $`\mu`$ from the [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md). Applying Tonelli again, inversion invariance of $`\lambda`$, and the normalization of $`\beta`$ gives

```math
\begin{aligned}
0
&=\int_{\mathsf U}\int_{G_1}\mathbf 1_{\{\beta=\infty\}}(y)
 \beta(u^{-1}y)\,d\mu(y)\,d\lambda(u)\\
&=\int_{G_1}\mathbf 1_{\{\beta=\infty\}}(y)
 \left(\int_{\mathsf U}\beta(u^{-1}y)\,d\lambda(u)\right)d\mu(y)\\
&=\mu(\{\beta=\infty\}).
\end{aligned}
```

It follows that $`\mu_Q(\{\beta=\infty\})=0`$. The set $`\{\beta<\infty\}`$ is covered by the measurable sets $`K_m\cap\{\beta\le k\}`$ for integers $`m,k\ge1`$, and $`\mu_Q(K_m\cap\{\beta\le k\})\le k\mu(K_m)<\infty`$. This proves $`\sigma`$-finiteness of $`\mu_Q`$.

Let $`U_\infty=\prod_{v\mid\infty}\mathsf U`$ and $`\eta=\bigotimes_{v\mid\infty}\lambda`$. The hypotheses of [Measure preservation for finite products of the subgroup orbit map](grh_measure_preserving_pi_orbit_measure.md) hold for the shape $`\mathfrak s`$ (see [Shape](../definitions/grh_shape_2.md)), the subgroup $`\mathsf U\le G_1`$ with its $`\sigma`$-finite right- and inversion-invariant Haar measure $`\lambda`$ admitting a cutoff on $`G_1`$, the finite index set $`V_E^\infty`$ of infinite places, and the orbit measure $`\mu_Q`$. Hence the coordinatewise multiplication map $`(x,u)\mapsto ux=(u_vx_v)_{v\mid\infty}`$ sends $`\bigl(\bigotimes_{v\mid\infty}\mu_Q\bigr)\otimes\eta`$ to $`dy=\bigotimes_{v\mid\infty}\mu`$ on $`G_\infty`$. Both $`\bigotimes_{v\mid\infty}\mu_Q`$ and $`\eta`$ are $`\sigma`$-finite since their factors are $`\sigma`$-finite and $`V_E^\infty`$ is finite. The pullback of the coordinate integrand is measurable for the product $`\sigma`$-algebra by second countability, continuity of multiplication, and measurability of the class cutoff and the Bessel functions. Measure preservation makes it integrable for the product measure on $`G_\infty\times U_\infty`$. Fubini's theorem gives

```math
\begin{aligned}
\bigl[A_T^{\mathrm{full}}(c,1,c)\bigr]_{i,j}
={}&\int_{G_\infty}\left(\int_{U_\infty}\beta_c(ux)_{\mathbb R}
 \prod_{v\mid\infty}w_{v,i_v}(u_vx_v)\overline{w_{v,j_v}(u_vx_v)}
 \,d\eta(u)\right)\\
&\hspace{2em}d\bigl(\textstyle\bigotimes_{v\mid\infty}\mu_Q\bigr)(x).
\end{aligned}
```

By the unipotent transformation law for full Bessel functions (see [Full and Cut Bessel Functions with Schur Bounds and Band Limits](../definitions/grh_bessel_system.md), [Full and cut Bessel functions with a controlled majorant](../definitions/grh_is_cut_pair.md), and [Bessel function with values in a complex Euclidean space](../definitions/grh_is_bessel_function.md)), left translation by $`u_v\in\mathsf U`$ multiplies each coordinate at $`v`$ by $`\exp\bigl(\sigma_{T_1}(u_v)-\overline{\sigma_{T_1}(u_v)}\bigr)`$. Here $`\sigma_{T_1}(u_v)`$ sums the superdiagonal entries on the ordered Bessel frame and $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the middle Gram matrix for $`G_1`$. The exponent is purely imaginary, so the scalar has modulus one and cancels against its conjugate in $`w_{v,i_v}(u_vx_v)\overline{w_{v,j_v}(u_vx_v)}`$. Thus the Bessel factors in the inner integral are independent of $`u`$.

For every $`x\in G_\infty`$, [The integral of the class cutoff equals the unipotent covolume](grh_lintegral_class_cutoff_eq_unip_covolume.md) gives

```math
\int_{U_\infty}^-\beta_c(ux)\,d\eta(u)=\max(\nu,0)=\nu,
```

since $`\nu=d_{\mathrm{unip},S}>0`$ by [Lemma A.641](grh_unip_covolume_pos.md). The map $`u\mapsto ux`$ is continuous and $`\beta_c`$ is measurable, so $`u\mapsto\beta_c(ux)`$ is measurable. Its finite integral implies that $`\beta_c(ux)`$ is finite for $`\eta`$-almost every $`u`$. Thus $`\beta_c(ux)_{\mathbb R}`$ is $`\eta`$-integrable with real integral $`\nu`$. Pulling the $`u`$-independent Bessel factors out of the inner integral gives

```math
\bigl[A_T^{\mathrm{full}}(c,1,c)\bigr]_{i,j}
=\nu\int_{G_\infty}
 \prod_{v\mid\infty}w_{v,i_v}(x_v)\overline{w_{v,j_v}(x_v)}
 \,d\bigl(\textstyle\bigotimes_{v\mid\infty}\mu_Q\bigr)(x).
```

The conditions in [Full and Cut Bessel Functions with Schur Bounds and Band Limits](../definitions/grh_bessel_system.md) and [Full and cut Bessel functions with a controlled majorant](../definitions/grh_is_cut_pair.md) give $`\mu_Q`$-Bochner integrability of $`W_{v,\mathrm{full}}`$, and [Bessel function with values in a complex Euclidean space](../definitions/grh_is_bessel_function.md) gives a uniform bound on $`\|W_{v,\mathrm{full}}(x)\|_2`$. Thus each $`w_{v,a}`$ is $`\mu_Q`$-integrable and bounded, so each product $`w_{v,i_v}\overline{w_{v,j_v}}`$ is $`\mu_Q`$-integrable on $`G_1`$. Since $`\mu_Q`$ is $`\sigma`$-finite and $`V_E^\infty`$ is finite, Tonelli's and Fubini's theorems give

```math
\nu\prod_{v\mid\infty}\int_{G_1}
 w_{v,i_v}(x)\overline{w_{v,j_v}(x)}\,d\mu_Q(x)
=\nu\prod_{v\mid\infty}\mathbf 1_{\{i_v=j_v\}},
```

where the last equality follows from the local Gram matrix computation below. Fix $`v\mid\infty`$, write $`W=W_{v,\mathrm{full}}`$ as a column vector, and set $`K(x)=W(x)W(x)^*`$ and $`M=\int_{G_1}K(x)\,d\mu_Q(x)`$ entrywise. Each entry $`K(x)_{a,b}=w_{v,a}(x)\overline{w_{v,b}(x)}`$ is $`\mu_Q`$-integrable. The common unipotent character has modulus one, so $`K(ux)=K(x)`$ for $`u\in\mathsf U`$.

Let $`\pi_v\colon U(I_\kappa)\to U(\mathbb C^{I_v})`$ be the unitary representation of $`S_{\mathrm{loc}}(v)`$ from [Full and Cut Bessel Functions with Schur Bounds and Band Limits](../definitions/grh_bessel_system.md) and [Full and cut Bessel functions with a controlled majorant](../definitions/grh_is_cut_pair.md). For $`h\in U(I_\kappa)`$, let $`s=\iota_{\mathfrak s,1}(h)=\mathrm{diag}(I_\varrho,h,1,I_\varrho)`$ as in Embedding the unitary group of $`X_0`$ into $`G_1`$ [↗](../definitions/grh_embed_h.md). Both $`s`$ and $`s^{-1}`$ fix the full frame pointwise, so both belong to $`\mathsf S_1`$ by [Lemma A.568](grh_mem_bessel_s_iff_frame_image.md). The normalizer inclusion makes $`C(u)=s^{-1}us`$ a continuous group automorphism of $`\mathsf U`$ with continuous inverse $`u\mapsto sus^{-1}`$. Since $`G_1`$ is closed and the entry equalities defining $`\mathsf U`$ are closed conditions, $`\mathsf U`$ is closed in the finite-dimensional matrix space. The open Frobenius ball $`B=\{u\in\mathsf U:\|u-I\|_{\mathrm F}<1\}`$ contains the identity and has compact closure in $`\mathsf U`$. Hence $`0<\lambda(B)<\infty`$. The block-diagonal matrix $`s`$ is unitary for the standard Euclidean inner product since $`h^*h=I_\kappa`$. Therefore

```math
\|C(u)-I\|_{\mathrm F}=\|s^{-1}(u-I)s\|_{\mathrm F}=\|u-I\|_{\mathrm F},
```

so $`C^{-1}(B)=B`$.

Let $`\lambda'=C_*\lambda`$. As $`C`$ is a group automorphism and a homeomorphism, $`\lambda'`$ is also a $`\sigma`$-finite left and right Haar measure invariant under inversion. For every Borel set $`A\subseteq\mathsf U`$, Tonelli's theorem gives the Haar proportionality identity

```math
\begin{aligned}
\lambda'(B)\lambda(A)
&=\int_{\mathsf U}\int_{\mathsf U}\mathbf 1_A(x)\mathbf 1_B(yx)\,
 d\lambda'(y)\,d\lambda(x)\\
&=\lambda(B)\lambda'(A).
\end{aligned}
```

The first equality uses right invariance of $`\lambda'`$. For the second, interchange the integrals, substitute $`z=yx`$ using left invariance of $`\lambda`$, and integrate $`\mathbf 1_A(y^{-1}z)`$ in $`y`$ using inversion and right invariance of $`\lambda'`$. Since $`\lambda'(B)=\lambda(C^{-1}(B))=\lambda(B)\in(0,\infty)`$, the identity gives $`\lambda'=\lambda`$. The function $`\beta'(x)=\beta(s^{-1}x)`$ is measurable by continuity of left translation. Substituting $`u'=s^{-1}us`$ now gives

```math
\begin{aligned}
\int_{\mathsf U}\beta'(ux)\,d\lambda(u)
&=\int_{\mathsf U}\beta\bigl((s^{-1}us)(s^{-1}x)\bigr)\,d\lambda(u)\\
&=\int_{\mathsf U}\beta(us^{-1}x)\,d\lambda(u)=1
\end{aligned}
```

for every $`x\in G_1`$.

For a nonnegative measurable $`\mathsf U`$-invariant function $`F\colon G_1\to[0,\infty]`$, insert this orbit integral into $`\int_{G_1}F(x)\beta(x)\,d\mu(x)`$. Use $`F(x)=F(ux)`$, Tonelli's theorem, the left-Haar substitution $`y=ux`$ for $`\mu`$ from the [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md), inversion invariance of $`\lambda`$, and normalization of $`\beta`$ to obtain

```math
\begin{aligned}
\int_{G_1}F(x)\beta(x)\,d\mu(x)
&=\int_{\mathsf U}\int_{G_1}F(ux)\beta(x)\beta'(ux)\,d\mu(x)\,d\lambda(u)\\
&=\int_{G_1}F(y)\beta'(y)
 \left(\int_{\mathsf U}\beta(u^{-1}y)\,d\lambda(u)\right)d\mu(y)\\
&=\int_{G_1}F(y)\beta'(y)\,d\mu(y).
\end{aligned}
```

Apply this identity to the positive and negative parts of the real and imaginary parts of each entry of $`K`$. Substituting $`y=sx`$ under the left-invariant measure $`\mu`$ from the [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md) on these four nonnegative components and recombining gives

```math
\int_{G_1}K(sx)\,d\mu_Q(x)=\int_{G_1}K(y)\beta'(y)\,d\mu(y)=M.
```

Bessel equivariance, as in [Full and cut Bessel functions with a controlled majorant](../definitions/grh_is_cut_pair.md) and [Bessel function with values in a complex Euclidean space](../definitions/grh_is_bessel_function.md), gives $`W(sx)=\pi_v(h)W(x)`$. Thus $`M=\pi_v(h)M\pi_v(h)^*`$ for every $`h\in U(I_\kappa)`$. Unitarity gives $`M\pi_v(h)=\pi_v(h)M`$ for every $`h`$, and the scalar-commutant condition of $`S_{\mathrm{loc}}(v)`$ in [Full and Cut Bessel Functions with Schur Bounds and Band Limits](../definitions/grh_bessel_system.md) gives $`M=t\,\mathrm{Id}_{I_v}`$ for some $`t\in\mathbb C`$. Taking traces yields

```math
t|I_v|=\mathrm{tr}(M)=\int_{G_1}\|W(x)\|^2\,d\mu_Q(x)=|I_v|
```

by the normalization in [Full and cut Bessel functions with a controlled majorant](../definitions/grh_is_cut_pair.md) and [Full and Cut Bessel Functions with Schur Bounds and Band Limits](../definitions/grh_bessel_system.md). By the Bessel-system definition and [Product of local Bessel coordinates over the infinite places](../definitions/grh_bessel_fn.md), $`I_v`$ is finite and nonempty, so $`t=1`$ and $`M_{i_v,j_v}=\mathbf 1_{\{i_v=j_v\}}`$. The product $`\prod_{v\mid\infty}\mathbf 1_{\{i_v=j_v\}}`$ equals one exactly when the coordinate tuples agree at every place, which is equivalent to $`i=j`$. This gives the claimed values when $`c=c'`$ and completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L201-L220)

```lean
/-- Let T be the group of rational points of the Bessel subgroup 𝖴H. The sum of the amplitudes
of the elements of T over (c, 1, c') has (i, j) entry ν = `Filling.unipCovolume` if
c = c' and i = j, and 0 otherwise. -/
lemma amplitudeSum_besselS_one i j : S.amplitudeSum (σ := .full) (S.ratMiddle E).besselS c 1 c' (i,
  j) = ite (c = c' ∧ i = j) S.unipCovolume 0 := by
  obtain h | rfl := ne_or_eq c c'
  rw [amplitudeSum, tsum_congr fun γ ↦ (h (γ.2.elim eq_and_mem_classUnip_of_besselS).1).elim,
    tsum_zero]
  simp [h]
  obtain ⟨k, f, -⟩ := hasSum_amplitudeSum_change_of_weight isStable_besselS c 1 c
    (if 1 = · then S.classCutoff c else 0) fun γ h y ↦ by
    lift γ to S.classUnip c using (h.elim eq_and_mem_classUnip_of_besselS).2
    norm_cast
    simp [ite_apply, ↓eq_mul_inv_iff_mul_eq, tsum_classCutoff_eq_one]
  rw [k.unique (hasSum_single ⟨1, one_mem _, (classUnip ..).one_mem.2⟩ (by aesop)),
    eval_integral_piLp (f _).eval_piLp,
    ← ((measurePreserving_pi_orbitMeasure 𝔰.besselHaar).fubini ((f _).eval_piLp _)).2]
  simp [besselKernel, besselFn, ← prod_mul_distrib, Pi.mul_def,
    ((besselSys ..).tail.isBesselFunction _).2, mul_conj', integral_complex_ofReal, mul_mul_mul_comm
    _ _ (starRingEnd _ _), apply_ite ofReal, integral_toReal (Measurable.aemeasurable (by fun_prop))
    (ae_lt_top (by fun_prop) (S.lintegral_classCutoff_eq_unipCovolume c _ ▸ ofReal_ne_top)),
    lintegral_classCutoff_eq_unipCovolume, Fintype.prod_boole, (integral_fintype_prod_eq_prod
    _).trans congr(∏ v, $((S.besselSys v).orthonormal ..)), S.unipCovolume_pos.le, funext_iff]
```
