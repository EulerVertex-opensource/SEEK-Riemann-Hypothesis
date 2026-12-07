---
type: lemma
title: "Trace comparison across archimedean signatures of adelic unitary groups"
status: draft
source:
  kind: note
depends_on: [grh_exists_eigenbasis_diag_form, grh_orbital_integral_unfold, grh_exists_has_sign_type_mul_iff, grh_harish_chandra_degree_and_orbital, grh_exists_kernel_form, grh_inner_eq_petersson, grh_integral_quot_measure_tsum, grh_rat_embed_injective, grh_exists_eq_move, grh_frame_class_eq_iff, grh_coe_emb_fin, grh_elliptic_of_integral_ne_zero, grh_sylvester_law_of_inertia, lib_adele_fundamental_domain_volume, grh_mat_rat_embed, grh_adelic_cutoff_finite_volume_level, grh_eval_interpolate_univ_node, grh_gram_mk_adelic_gl, grh_gram_x_fin, grh_is_cutoff_integral_orbit_measure, grh_is_haar_measure_haar_u, grh_measure_real_pos_of_is_level, grh_roots_eq_map_numbered_roots, grh_space_mem_u_one_iff_gram_eq, grh_is_compact, grh_aeval_semiconj, grh_gram_inv_of_gram_eq, grh_gram_mul_of_gram_eq, grh_map_conj_transpose_mul_mul, grh_mem_u, grh_reindex_equiv, grh_space_mem_level_space_form_rep_iff]
uses_definitions: [grh_stably_unram, grh_gap_threshold, grh_space_2, grh_type_kernel, grh_is_cusp_kernel, grh_to_hc_param, grh_has_sign_type, grh_frame_class, grh_numbered_roots, grh_rat_embed, grh_has_cutoff, grh_emb_fin, grh_compact_form, grh_space_petersson, grh_space_gamma, grh_geometric_term, lib_unitary_group_hermitian_adelic, grh_std_form_2, grh_ds_kernel, grh_k_type_char, grh_space_quot_measure, grh_orbital_integral, grh_form_rep, grh_space_gamma_f, grh_formalization_conventions, grh_af, grh_g, grh_has_large_gap, grh_lowest_k_type, grh_diag_torus, grh_eval_inf, grh_gf, grh_space_x_fin, grh_to_fin_gl, grh_u_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_trace_eq"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "195-283"
  statement_hash: "67a8ae41eeea"
  proof_hash: "d9b469ceefca"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`I`$ be a finite index set of cardinality $`N`$. Assume that the number of infinite places of $`E`$ is even, and let $`B\in\mathbb N`$ satisfy $`B\ge16[E:\mathbb Q](N+1)^3`$.

Write $`G_f=\{g\in\mathrm{GL}_I(\mathbb A_{E,f}):g^*g=1\}`$, where $`*`$ denotes conjugate transpose for the CM involution. Let $`K`$ be an open subgroup of $`G_f`$ contained in $`G_f\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$, and let $`h\in G_f`$. Assume that for every $`g\in hK`$ there is a finite place $`v`$ of $`E`$ such that the characteristic polynomial of the component $`g_v`$ is irreducible over $`E_v`$.

Assume that $`I`$ is nonempty and that $`E`$ contains a primitive $`5040`$th root of unity. Fix a family $`l=(l_w)_{w\mid\infty}`$ with $`l_w:I\to\mathbb Z`$, and a real number $`H\ge500N^3+10N^5`$.

For a sign vector $`s:I\to\{1,-1\}`$, put $`D_s=\mathrm{diag}(s)`$, $`U_s=\{u\in\mathrm{GL}_I(\mathbb C):u^*D_su=D_s\}`$, and $`G_s=(\prod_{w\mid\infty}U_s)\times G_f`$. A space $`V`$ of signs $`s`$ is a pair $`(J,x_V)`$ with $`J\in M_I(E)`$ and $`x_V\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x_V^*Jx_V`$ is $`D_s`$ at each infinite place and the identity at the finite adeles. Here $`J`$ is embedded diagonally, using $`\Phi_w`$ at the infinite places. Write $`U(J)(E)=\{\gamma\in\mathrm{GL}_I(E):\gamma^*J\gamma=J\}`$ and $`\Gamma_V=x_V^{-1}U(J)(E)x_V\subseteq G_s`$.

Let $`e_s=e^{\mathrm{type}}(l,s)`$, given by $`e_s(u)=\prod_{w\mid\infty}e_{s,l_w}(u_w)`$, where $`e_{s,l_w}`$ is the discrete-series kernel for the doubled parameter $`l_w`$ and signs $`s`$. Forms of type $`e_s`$ on $`V`$ are bounded continuous complex functions on $`G_s`$ that are left $`\Gamma_V`$-invariant, right invariant under some open subgroup of $`G_f`$, and fixed by right archimedean convolution with $`e_s`$ whenever $`e_s`$ is integrable. Right archimedean convolution sends $`F`$ to the function $`g\mapsto\int e_s(u)F(g(u,1))\,du`$. Write $`R(h)F(g)=F(g(1,h))`$. The Petersson product integrates $`\overline{F(g)}F'(g)`$ with the quotient measure determined by counting measure on $`\Gamma_V`$ and the product Haar measure on $`G_s`$. The archimedean factors carry the project's compact-dual Haar measures, and the finite Haar measure gives $`G_f\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ volume one.

There exists $`t\in\mathbb C`$ such that for every $`s`$, every space $`V`$ of signs $`s`$, every finite index set $`\iota`$, and every orthonormal basis $`(b_i)_{i\in\iota}`$ of the $`K`$-fixed subspace of forms of type $`e_s`$, the following holds. If $`e_s`$ is a cusp kernel of order $`B`$, and if at every infinite place $`w`$ the entries of $`l_w`$ are distinct, $`l_w(i)+N-1`$ is even for every $`i\in I`$, and $`|l_w(i)-l_w(j)|\ge2H`$ whenever $`s(i)\ne s(j)`$, then

```math
\sum_{i\in\iota}\langle b_i,R(h)b_i\rangle_{\mathrm{Pet}}=t.
```

Both arguments in the pairing are taken in the full form space. The empty basis of the zero fixed subspace is allowed and gives the sum $`0`$.

The cusp-kernel condition on $`e=e_s`$ means that $`e`$ is continuous and integrable, $`e(u^{-1})=\overline{e(u)}`$ for every $`u`$, $`e(1)\ne0`$, and for all archimedean group elements $`a,b`$,

```math
\int e(z)e((za)^{-1}b)\,dz=\frac{e(a^{-1})}{e(1)}e(b).
```

With $`M(u)=\prod_{w\mid\infty}\|u_w\|_{\mathrm{op}}`$, the function $`|e(u)|M(u)^{B+1}`$ is integrable and $`|e(u)|M(u)^B`$ is bounded. There is also a continuous compactly supported function $`\alpha`$ on the archimedean group such that $`\int\alpha(z)e(z^{-1}u)\,dz=e(u)`$ for every $`u`$.

## Proof

Put $`\Omega=hK`$, write $`\mu=\mathrm{vol}(K)`$, and let $`m`$ be the number of infinite places. Use $`z_f`$ for the finite adelic image of a rational matrix $`z`$. The subgroup $`K`$ is compact by [Lemma A.138](grh_is_compact.md), so $`\Omega`$ is compact and the Haar volume of $`K`$ is finite. By [Positivity of the Haar volume of a level subgroup of the finite adelic unitary group](grh_measure_real_pos_of_is_level.md), it is also positive.

The topology on $`G_f`$ is second-countable and Hausdorff, and the compact open neighborhood $`K`$ gives local compactness. Each $`U_s`$ is closed in the finite-dimensional complex matrix space because the Gram equation is closed and forces invertibility. Thus $`U_s`$ and $`G_s`$ are locally compact, second-countable Hausdorff groups. As $`D_s^*=D_s`$ and $`D_s^2=1`$, the Cayley-chart measure is left Haar on $`U_s`$. Write $`\mu_G`$ for the product of these measures and the normalized finite left Haar measure. Each factor is $`\sigma`$-compact, since the relatively compact open sets admit a countable subcover, and its Haar measure is finite on compact sets. In particular all the Haar measures used here are $`\sigma`$-finite. See [Adelic unitary group for a given sign family](../definitions/grh_g.md), [Definition A.155](../definitions/grh_space_quot_measure.md), and [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md).

The diagonal $`E`$ is discrete in $`\mathbb A_E`$. Indeed, an element integral at every finite place lies in $`\mathcal O_E`$. If all its chosen complex absolute values are less than one, its absolute norm is less than one, since the other embeddings are their conjugates. A nonzero algebraic integer has nonzero integer norm, so the product of those open unit disks and $`\widehat{\mathcal O}_E`$ isolates zero. An additive subgroup with an isolated zero in a Hausdorff topological group is closed. To see this, take a neighborhood $`W`$ of zero whose difference set meets the subgroup only at zero. Every translate of $`W`$ then meets the subgroup in at most one point, and an open neighborhood of a point outside the subgroup can exclude that point of intersection. Therefore the diagonal $`M_I(E)`$ is closed and discrete in $`M_I(\mathbb A_E)`$.

For any space $`V`$, inclusion into the adelic matrix space followed by conjugation by $`x_V`$ is continuous. Its preimage of $`M_I(E)`$ is $`\Gamma_V`$ because a rational matrix in this preimage preserves $`J_V`$ by the Gram identity and injectivity of base change. Here the finite embedding is injective by evaluation at any one finite place. The matrix map is injective and pulls back isolating neighborhoods, so $`\Gamma_V`$ is closed and discrete. It is countable because $`E`$ is countable and $`I`$ is finite. The same countability and discreteness hold for every subgroup of $`\Gamma_V`$. Part 3 of the cutoff result supplies the counting cutoffs for these subgroups. See [Definition A.98](../definitions/grh_af.md), [Definition A.120](../definitions/grh_space_2.md), and [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md).

Let $`\mathcal C`$ be the set of orbits of $`(uG_f,y,b)`$ in $`(\mathrm{GL}_I(\mathbb A_{E,f})/G_f)\times\mathrm{GL}_I(E)\times\mathbb C`$ under $`z\cdot(uG_f,y,b)=(z_fuG_f,zyz^{-1},b)`$. Write $`[u,y]`$ for the class with $`b=0`$. The equality $`[u,y]=[u',y']`$ means that some $`z\in\mathrm{GL}_I(E)`$ satisfies $`u^{-1}z_fu'\in G_f`$ and $`zy'z^{-1}=y`$. See [Criterion for equality of frame classes](grh_frame_class_eq_iff.md).

For a sign family $`\epsilon=(\epsilon_w)_w`$, use sign type $`\epsilon`$ with multiplier $`1`$ and finite Gram set $`\{1\}`$. Thus $`y`$ has irreducible characteristic polynomial over $`E`$ with unit-circle roots under each $`\Phi_w`$, and a witness $`J`$ satisfies $`y^*Jy=J`$, $`u^*J_fu=1`$, and $`J_w p_w(y_w)>0`$ in the sense of positive definiteness. Here $`p_w`$ interpolates $`\epsilon_w`$ on the numbered roots, which are distinct by separability. This sign type is invariant under equality of frame classes. In fact, for $`u=z_fu'k`$ with $`k\in G_f`$ and $`y=zy'z^{-1}`$, the witness $`J'`$ for $`(u',y')`$ gives $`J=(z^{-1})^*J'z^{-1}`$. The finite equation follows from $`k^*k=1`$. The common characteristic polynomial gives the same root order and interpolant. Polynomial evaluation gives $`J_w p_w(y_w)=(z_w^{-1})^*J'_w p_w(y'_w)z_w^{-1}`$, and the congruence preserves positive definiteness. The inverse change of frame proves the converse. See [Sign type of a finite adelic frame and an invertible rational matrix for a prescribed multiplier and finite Gram set](../definitions/grh_has_sign_type.md) and [The chosen numbering lists the complex roots of a separable characteristic polynomial](grh_roots_eq_map_numbered_roots.md).

Let $`\mathcal A`$ be the set of classes of all-positive sign type. For each $`a\in\mathcal A`$, choose a representative $`(u_a,y_a)`$ and write $`z_{a,w}:I\hookrightarrow S^1`$ for the numbered roots. If $`(u,y_a)`$ has sign type $`\epsilon_w=s\circ\sigma_w^{-1}`$, apply the eigenbasis result to order $`z_{a,w}\circ\sigma_w`$. The interpolation identity gives $`p_w(z_{a,w}(\sigma_w(i)))=s(i)`$, so the positivity criterion for the diagonal Gram entries $`d_i`$ reads $`d_i s(i)>0`$. Its normalization clause gives an eigenbasis with Gram matrix $`D_s`$ in that order. Assemble these bases with $`u`$ to obtain a space $`Y`$ with $`x_{Y,f}=u`$. Then $`y_a\in U(J_Y)(E)`$ and its framed image at $`w`$ is $`\mathrm{diag}(z_{a,w}\circ\sigma_w)`$. See [Evaluation of the full Lagrange interpolant at a node](grh_eval_interpolate_univ_node.md), [Diagonal Gram form and sign normalization in an eigenbasis of an elliptic similitude](grh_exists_eigenbasis_diag_form.md), and [Assembling archimedean and finite adelic Gram identities](grh_gram_mk_adelic_gl.md).

Use this construction for $`(u_a,y_a)`$ with all-positive signs and identity permutations to obtain $`X_a`$. Put $`q_a=u_a^{-1}(y_a)_fu_a`$. Let $`D_a`$ be the image of the rational centralizer of $`y_a`$ in $`U(J_{X_a})(E)`$ under $`z\mapsto u_a^{-1}z_fu_a`$. By part 6 of the cutoff and volume result, the finite rational image of $`X_a`$ meets $`K`$ in a finite set. Removing the nonidentity elements of that intersection from $`K`$ isolates the identity in the finite rational image and hence in $`D_a`$. Part 3 gives a measurable cutoff $`\beta_a`$ on $`G_f`$ with $`\sum_{d\in D_a}\beta_a(dv)=1`$. The identity summand gives $`0\le\beta_a\le1`$. Define

```math
F_a=\int_{G_f}\beta_a(v)\mathbf 1_\Omega(v^{-1}q_av)\,dv.
```

See [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md).

For the all-positive parameter $`l_w`$, let $`\Lambda_w`$ be its lowest $`K`$-type and put $`C_w(z)=\overline{\chi_{\Lambda_w}(\mathrm{diag}(z))}`$ with the specified character normalization. Define

```math
t=\mu^{-1}\sum_{a\in\mathcal A}'F_a\prod_{w\mid\infty}C_w(z_{a,w}).
```

Use the totalized conventions under which the Bochner integral is zero for a nonintegrable integrand and the primed sum is zero for a nonsummable family. This defines $`t`$ independently of any admissible $`s,V,\iota,(b_i)`$. See [Definition A.579](../definitions/grh_lowest_k_type.md), The normalized $`K`$-type character [↗](../definitions/grh_k_type_char.md), and [Total-function conventions inherited from Lean and Mathlib](../definitions/grh_formalization_conventions.md).

Fix data satisfying the hypotheses of the implication and put $`e=e_s`$, $`r_V(\gamma)=x_V^{-1}\gamma x_V`$ and $`\nu_V=\beta_{\Gamma_V}\mu_G`$. For $`\gamma\in U(J_V)(E)`$ define

```math
\begin{aligned}
A_\gamma(g)&=e((g^{-1}r_V(\gamma)g)_\infty)\mathbf 1_\Omega((g^{-1}r_V(\gamma)g)_f),\\
O_V(c)&=\sum_{\gamma:\,[x_{V,f},\gamma]=c}'\int_{G_s}A_\gamma\,d\nu_V.
\end{aligned}
```

For $`\eta\in U(J_V)(E)`$ one has $`A_\gamma(r_V(\eta)g)=A_{\eta^{-1}\gamma\eta}(g)`$. Write $`c_\gamma=[x_{V,f},\gamma]`$ and $`S_\gamma=r_V(Z_{U(J_V)(E)}(\gamma))`$. The fiber of $`c_\gamma`$ is exactly the rational unitary conjugacy class of $`\gamma`$. In the frame-class criterion with both frames $`x_{V,f}`$, the condition $`x_{V,f}^{-1}z_fx_{V,f}\in G_f`$ is equivalent to $`z^*J_Vz=J_V`$ by the finite Gram identity and the unitary membership criterion. Consequently, if $`T\subseteq\Gamma_V`$ contains one representative of each coset $`S_\gamma t`$, the functions $`g\mapsto A_\gamma(tg)`$ indexed by $`t\in T`$ give exactly the orbit terms indexed by the fiber, with multiplicity indexed by the different rational matrices. See [Criterion for equality of frame classes](grh_frame_class_eq_iff.md), [The finite adelic Gram matrix is the identity](grh_gram_x_fin.md), and [Unitary membership and equality of Gram matrices over a CM field](grh_space_mem_u_one_iff_gram_eq.md).

Apply orbital unfolding with $`k=|e|`$, viewed as complex valued. The norm $`M`$ is the product of the Euclidean operator norms, $`|e|M^B`$ is bounded, $`|e|`$ is measurable, and $`\Omega`$ is compact and satisfies the local irreducibility condition. The geometric term for $`k`$ is $`|A_\gamma|`$. Write $`Q(c)`$ for the class contribution for $`k`$. For each represented class, the result gives

```math
Q(c_\gamma)=\int_{G_s}|A_\gamma|\,d\nu_{S_\gamma},
\qquad \nu_{S_\gamma}=\beta_{S_\gamma}\mu_G,
```

with $`|A_\gamma|`$ integrable for $`\nu_{S_\gamma}`$. In particular, $`Q(c_\gamma)`$ is a finite nonnegative real number, and $`Q(c)=0`$ for an empty fiber. The result also gives unconditional convergence of the family $`(Q(c))_{c\in\mathcal C}`$. Here “has unordered sum” means that the net of finite subsums converges, as made explicit by the $`\mathrm{HasSum}`$ conclusion of orbital unfolding. Hence $`\sum_c Q(c)<\infty`$ as a nonnegative sum. See [Unfolding orbital integrals for an adelic unitary group](grh_orbital_integral_unfold.md).

To identify this class contribution with a sum of absolute integrals on $`G_s`$, use extended nonnegative integrals throughout the following calculation. For a represented class fix $`\gamma`$ and write $`S=S_\gamma`$, $`f=|A_\gamma|`$ and $`b(g)=\sum_{t\in T}\beta_{\Gamma_V}(t^{-1}g)`$. The sets $`t^{-1}S`$ form a disjoint partition of $`\Gamma_V`$, so

```math
\sum_{s'\in S} b(s'g)=\sum_{t\in T}\sum_{s'\in S}\beta_{\Gamma_V}(t^{-1}s'g)=1.
```

All sums are countable, and $`f`$ is $`S`$-invariant. By the fiber parametrization, Tonelli and left invariance of $`\mu_G`$,

```math
\begin{aligned}
\int_{G_s}\sum_{\delta:c_\delta=c_\gamma}|A_\delta(g)|\,d\nu_V(g)
&=\sum_{t\in T}\int_{G_s}f(tg)\beta_{\Gamma_V}(g)\,d\mu_G(g)\\
&=\int_{G_s} f(g)b(g)\,d\mu_G(g).
\end{aligned}
```

Insert $`1=\sum_{s'\in S}\beta_S(s'g)`$ into the last integral, change variables $`u=s'g`$ in each term, and use $`S`$-invariance of $`f`$. This gives

```math
\begin{aligned}
\int_{G_s} f(g)b(g)\,d\mu_G(g)
&=\sum_{s'\in S}\int_{G_s} f(g)b(g)\beta_S(s'g)\,d\mu_G(g)\\
&=\int_{G_s} f(u)\beta_S(u)\sum_{s'\in S}b((s')^{-1}u)\,d\mu_G(u)\\
&=\int_{G_s} f\,d\nu_S=Q(c_\gamma).
\end{aligned}
```

The equality is also valid for an empty fiber with both sides zero. Only countably many fibers are represented, since $`U(J_V)(E)`$ is countable. Tonelli across these fibers now gives

```math
\int_{G_s}\sum_\gamma |A_\gamma(g)|\,d\nu_V(g)=\sum_{c\in\mathcal C}Q(c)<\infty.
```

In particular each $`A_\gamma`$ is $`\nu_V`$-integrable, the series of $`A_\gamma`$ is absolutely convergent $`\nu_V`$-almost everywhere, and $`\sum_c |O_V(c)|\le\sum_c Q(c)`$. Integrating the series and grouping the integrals by fiber gives

```math
\sum_{c\in\mathcal C}'O_V(c)=\int_{G_s}\sum_\gamma' A_\gamma(g)\,d\nu_V(g).
```

Apply orbital unfolding also with $`k=e`$ under the same decay and measurability hypotheses. Its centralizer conclusion gives $`O_V(c_\gamma)=\int_{G_s}A_\gamma\,d\nu_{S_\gamma}`$, with $`A_\gamma`$ integrable for that measure. See [Unfolding orbital integrals for an adelic unitary group](grh_orbital_integral_unfold.md).

For $`x\in G_s`$, apply the Poincaré-series result to $`x^{-1}`$ and the given cusp kernel and level. It gives a $`K`$-fixed form $`k_x`$ with

```math
\overline{k_x(g)}=\sum_{\delta\in\Gamma_V}'e((x^{-1}\delta g)_\infty)\mathbf 1_K((x^{-1}\delta g)_f).
```

For a $`K`$-fixed form $`F`$, the function $`g\mapsto e((x^{-1}g)_\infty)\mathbf 1_K((x^{-1}g)_f)F(g)`$ is $`\mu_G`$-integrable, with absolute integral at most $`\mu\|e\|_1\|F\|_\infty`$. Its periodization is $`\overline{k_x}F`$ by left $`\Gamma_V`$-invariance. The previously established topology, discreteness and Haar properties give the hypotheses of the quotient periodization formula. Unfolding the Petersson pairing and substituting $`g=x(u,k)`$ with $`k\in K`$, right $`K`$-invariance of $`F`$ gives a factor $`\mu`$. The archimedean integral is $`F(x)`$ by the convolution condition. Hence $`\langle k_x,F\rangle_{\mathrm{Pet}}=\mu F(x)`$. See [Existence of a level-fixed Poincaré series for a cusp kernel](grh_exists_kernel_form.md), [Unfolding a subgroup orbit sum against cutoff-weighted Haar measure](grh_integral_quot_measure_tsum.md), and [The inner product on forms of a fixed type is the Petersson product](grh_inner_eq_petersson.md).

Put $`y=x(1,h)`$. Expanding $`\langle k_x,k_y\rangle_{\mathrm{Pet}}`$ in the orthonormal basis gives $`\mu^2\sum_i b_i(x)\overline{b_i(y)}`$, while reproduction gives $`\mu k_y(x)`$. Taking conjugates yields

```math
\mu\sum_i\overline{b_i(x)}\,b_i(x(1,h))=\overline{k_y(x)}=\sum_\gamma' A_\gamma(x).
```

The second equality uses $`y^{-1}\delta x=(1,h^{-1})x^{-1}\delta x`$, so the finite condition becomes membership in $`\Omega`$, and uses the injective parametrization $`\delta=r_V(\gamma)`$ of $`\Gamma_V`$. The translate $`R(h)b_i`$ remains a bounded continuous left $`\Gamma_V`$-invariant form. Its finite invariance subgroup is $`hKh^{-1}`$, and the translation commutes with archimedean convolution. Part 5 of the cutoff and volume result gives $`\nu_V(G_s)<\infty`$. Thus $`b_i`$ and $`R(h)b_i`$ are in $`L^2(\nu_V)`$ and their product in the pairing is integrable by Cauchy–Schwarz. This includes the case of an empty basis. Integration gives

```math
\mu\sum_i\langle b_i,R(h)b_i\rangle_{\mathrm{Pet}}=\sum_{c\in\mathcal C}'O_V(c).
```

See [Injectivity of the rational embedding into the adelic unitary group](grh_rat_embed_injective.md), [Definition A.158](../definitions/grh_form_rep.md), and [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md).

For each permutation family $`\sigma=(\sigma_w)_w`$, put $`\epsilon_w=s\circ\sigma_w^{-1}`$. Since $`m`$ is even, $`\prod_{w,i}\epsilon_w(i)^{-1}=(\prod_i s(i))^{-m}=1`$. The change-of-signs theorem applied with multiplier $`\epsilon^{-1}`$ and subgroup $`G_f`$ gives a bijection $`f_\sigma`$ on $`\mathcal C`$. It preserves the mark, so its restriction to the mark-$`0`$ classes is a bijection. It takes $`[u,y]`$ to $`[U_fu,y]`$, where $`U_f`$ commutes with the finite image of every rational matrix commuting with $`y`$. Its sign-type equivalence implies that $`f_\sigma(\mathcal A)`$ is exactly the set of classes of type $`\epsilon`$. For the reverse inclusion apply the equivalence to the preimage under the bijection. See [Change of signs by a permutation of frame classes](grh_exists_has_sign_type_mul_iff.md).

For $`a\in\mathcal A`$, the eigenbasis construction at $`(U_fu_a,y_a)`$ gives $`Y`$ with signs $`s`$ and $`x_{Y,f}=U_fu_a`$. For every rational invertible $`z`$ commuting with $`y_a`$,

```math
x_{Y,f}^{-1}z_fx_{Y,f}=u_a^{-1}z_fu_a.
```

The finite Gram identity for each frame identifies membership of this conjugate in $`G_f`$ with preservation of that frame's rational Gram matrix. In particular, the finite image of $`y_a`$ in $`Y`$ is $`q_a`$, and the image of its rational centralizer is $`D_a`$. For each space this finite map is injective because conjugation is injective and the diagonal map on matrices is entrywise injective by evaluation at any finite place. See [Unitary membership and equality of Gram matrices over a CM field](grh_space_mem_u_one_iff_gram_eq.md) and [Matrix formula for the finite adelic embedding](grh_coe_emb_fin.md).

Landherr's result applies with the given primitive $`5040`$th root of unity and the common signs of $`V`$ and $`Y`$. It gives $`b^*J_Vb=J_Y`$ and $`L\in G_s`$ such that $`j(z)=bzb^{-1}`$ is an isomorphism of the rational unitary groups with

```math
r_V(j(z))=L x_Y^{-1}zx_Y L^{-1}.
```

The finite Gram identity gives $`x_{V,f}^{-1}b_fx_{Y,f}\in G_f`$, so the frame-class criterion yields $`[x_{V,f},j(y_a)]=[x_{Y,f},y_a]=f_\sigma(a)`$. See [Landherr’s theorem for Hermitian spaces with adelic points](grh_exists_eq_move.md) and [Criterion for equality of frame classes](grh_frame_class_eq_iff.md).

Use the cutoff $`g\mapsto\beta_a((L^{-1}g)_f)`$ for $`S_{j(y_a)}`$. Conjugation by $`L^{-1}`$ identifies this subgroup with the framed rational centralizer in $`Y`$. Its projection to $`G_f`$ is bijective onto $`D_a`$ by the finite injectivity and image calculation above. Hence the sum of cutoff values is $`\sum_{d\in D_a}\beta_a(d(L^{-1}g)_f)=1`$. This cutoff is measurable and bounded by one. The subgroup is countable and discrete, its counting measure is $`\sigma`$-finite and inversion invariant, its action is measurable, and $`\mu_G`$ is $`\sigma`$-finite and invariant under the action. Thus the cutoff integration formula applies to $`A_{j(y_a)}`$. Substitute $`g=L(u,v)`$ by left invariance. The finite factor is $`\beta_a(v)\mathbf 1_\Omega(v^{-1}q_av)`$, and the archimedean factor is the product over $`w`$ of $`e_{s,l_w}(u_w^{-1}\mathrm{diag}(z_{a,w}\circ\sigma_w)u_w)`$. These factors are measurable. Each $`e_{s,l_w}`$ is continuous because restricting $`e`$ to the $`w`$th coordinate multiplies $`e_{s,l_w}`$ by the nonzero constant $`\prod_{v\ne w}e_{s,l_v}(1)`$, using $`e(1)\ne0`$. See [Integration of invariant functions against the orbit measure](grh_is_cutoff_integral_orbit_measure.md) and [Definition A.152](../definitions/grh_type_kernel.md).

By Fubini for these $`\sigma`$-finite measures, if all factors are integrable the integral factors. If any factor vanishes almost everywhere, the product does too. In the remaining case with a nonintegrable factor, the integral of the absolute product is infinite by Tonelli since all the absolute integrals are strictly positive and one is infinite. The totalized integrals then give zero on both sides. Consequently

```math
\begin{aligned}
O_V(f_\sigma(a))&=F_a\prod_{w\mid\infty}I_{s,w}(z_{a,w}\circ\sigma_w),\\
I_{s,w}(z)&=\int_{U_s}e_{s,l_w}(u^{-1}\mathrm{diag}(z)u)\,du.
\end{aligned}
```

Let $`p`$ and $`q`$ count the positive and negative signs of $`s`$, and put $`d_s=|\{\pi\in\mathrm{Sym}(I):s\circ\pi=s\}|=p!\,q!`$, since the two sign fibers may be permuted independently. For each $`w`$ set $`\lambda_w=l_w/2`$. Injectivity and parity hold by hypothesis, and for opposite signs $`|\lambda_w(i)-\lambda_w(j)|\ge H\ge500N^3+10N^5`$. In the orbital formula let $`\rho_w`$ denote the half-sum of the roots ordered by $`l_w`$. Each coordinate of the signed root count $`2\rho_w`$ has parity $`N-1`$, because each other index contributes $`+1`$ or $`-1`$. Thus the shift $`(l_w+2\rho_w)/2=\lambda_w+\rho_w`$ is integral and the rounding in the kernel definition is exact. With all signs positive, the same-sign root count is the full one, giving $`\Lambda_w=(\lambda_w+\rho_w)-2\rho_w=\lambda_w-\rho_w`$. For signs $`s`$ the lowest weight likewise equals $`\lambda_w+\rho_w`$ minus the same-sign root count. Hence the theorem uses the same local kernel, and its compact character, with the same character normalization, is the one defining $`C_w`$. The orbital formula at the injective unit-circle tuple $`z_{a,w}`$ yields

```math
(-1)^{pq}\sum_{\pi\in\mathrm{Sym}(I)} I_{s,w}(z_{a,w}\circ\pi)=d_s C_w(z_{a,w}).
```

Summing over permutation families factors into the local sums. Since $`m`$ is even, writing $`M_s=d_s^m>0`$ gives

```math
\sum_\sigma O_V(f_\sigma(a))=M_s F_a\prod_{w\mid\infty}C_w(z_{a,w}).
```

See [Definition A.578](../definitions/grh_has_large_gap.md), [Definition A.579](../definitions/grh_lowest_k_type.md), [Discrete-series kernel for a sign unitary group](../definitions/grh_ds_kernel.md), The normalized $`K`$-type character [↗](../definitions/grh_k_type_char.md), and [Harish-Chandra’s formal degree and the symmetrized orbital integral on the compact torus](grh_harish_chandra_degree_and_orbital.md).

If $`O_V(c)\ne0`$, choose $`\gamma`$ in its nonempty fiber. The nonzero unfolded centralizer integral implies that $`\gamma`$ is an elliptic similitude for $`J_V`$ with multiplier $`1`$. In the numbered eigenbasis at each $`w`$ the Gram entries $`d_{w,i}`$ are real and nonzero since the form is congruent to $`D_s`$. The finite Gram equation forces any rational witness to equal $`J_V`$, by injectivity of the finite embedding. For this witness, the eigenbasis positivity criterion says $`d_{w,i}\epsilon_w(i)>0`$ for every $`w,i`$. Thus the unique type is $`t_w(i)=\mathrm{sgn}(d_{w,i})`$. Rescaling the eigenbasis vectors by $`|d_{w,i}|^{-1/2}`$ yields the diagonal sign matrix $`D_{t_w}`$, which is congruent to $`D_s`$. Sylvester's law gives $`t_w=s\circ\tau_w`$ for some permutation $`\tau_w`$. Therefore $`c\in f_\sigma(\mathcal A)`$ exactly when $`s\circ\sigma_w^{-1}=s\circ\tau_w`$ at all $`w`$. At each $`w`$ the map $`\sigma_w\mapsto\tau_w\circ\sigma_w`$ identifies the allowed choices with the sign stabilizer. Exactly $`M_s`$ families count $`c`$. See [Ellipticity from a nonzero cusp-kernel orbital integral](grh_elliptic_of_integral_ne_zero.md), [Diagonal Gram form and sign normalization in an eigenbasis of an elliptic similitude](grh_exists_eigenbasis_diag_form.md), and [Sylvester’s Law of Inertia for Complex Sign Matrices](grh_sylvester_law_of_inertia.md).

For each $`\sigma`$, restrict the absolutely summable family $`O_V`$ to $`f_\sigma(\mathcal A)`$ and reindex along $`f_\sigma`$. The sum over $`\sigma`$ of the restricted families, extended by zero to $`\mathcal C`$, has value $`M_s O_V(c)`$ at each $`c`$. On $`\mathcal A`$ the sum of the reindexed families has value $`M_s F_a\prod_w C_w(z_{a,w})`$. Both finite sums of families are absolutely summable and have the same total by reindexing. Cancel $`M_s`$ to obtain

```math
\sum_{c\in\mathcal C}'O_V(c)=\sum_{a\in\mathcal A}'F_a\prod_{w\mid\infty}C_w(z_{a,w}).
```

Dividing the spectral identity by $`\mu`$ gives the required equality with $`t`$.

*Results from the literature on which this result depends:* Fundamental domain and volume of the adele quotient [John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, §4.1, Lemma 4.1.3, p. 329, and Theorem 4.1.3, p. 330]; Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup [V. Platonov and A. Rapinchuk, *Algebraic Groups and Number Theory*, §2.3.3, (2.21), pp. 84–85; §5.1, pp. 248–250].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L195-L283)

```lean
/-- Let E contain μ_5040, with evenly many infinite places; K a level; each point of hK have
irreducible characteristic polynomial at some finite place; B ≥ 16[E:ℚ](n+1)³, H ≥
500n³+10n⁵. Then ∑⟨b_i, hb_i⟩, b an orthonormal basis of K-fixed forms of type e_l, is the
same for all s, V with e_l a cusp kernel of order B, l of gap H.

Known result: Comparison of simple trace formulas for unitary groups that differ only at real
places. -/
theorem exists_trace_eq [Nonempty n] [StablyUnram E]
    l H (j : gapThreshold n (10 * card n ^ 5) ≤ H) : ∃ t, ∀ {s} (V : Space E n
  s) {ι} [Fintype ι] (b : OrthonormalBasis ι ℂ (levelSpace (V.formRep (typeKernel l s)) K)),
  IsCuspKernel B (typeKernel l s) →
  (∀ w, (toHCParam s (l w)).HasGap H) → ∑ i, ⟪(b i).1, V.formRep _ h (b i)⟫_ℂ = t := by
  choose u y o r using fun a :
    {c | ∃ u, ∃ y : GL n E, HasSignType 1 1 y {1} u ∧ frameClass (u, y) = c} ↦ a.2
  let z a w : n ↪ Circle := (numberedRoots ..).codRestrict _ (have ⟨_, ⟨I, _, _, h⟩, _⟩ := o a; by
              simp [roots_eq_map_numberedRoots I.separable] at h; simpa using congr(√‖$(h w ·)‖))
  have F a s (σ : _ → Perm n) {x} : HasSignType (s ∘ σ⁻¹ ·) 1 (y a) {1} x → ∃ W, xFin W = x ∧
      ∃ h, ∀ w, (ratEmbed W ⟨y a, h⟩).1 w = diagTorus s (z a w ∘ σ w) := fun ⟨β, hy, hx, H⟩ ↦ by
    choose k hk a using fun w ↦ have ⟨_, _, _, K, S⟩ := exists_eigenbasis_diag_form hy w (σ w); S s
        (by simpa [↓K, ↓eval_interpolate_univ_node] using H w)
    use ⟨β, _, gram_mkAdelicGL hk hx⟩, rfl, by simp [mem_U, hy.2], fun w ↦ ?_
    ext : 2; erw [coe_mk]; simpa using! a w
  choose X e q _ using (F · 1 1 (o _))
  choose β _ hβ using fun a ↦
    (hasCutoff_count ((X a).Γf ⊓ (centralizer {⟨_, q a⟩}).map (embFin _))).1
  constructor; intro s V ι _ b he g
  have ω := hK.isCompact.smul h
  obtain ⟨v, p, T, hO⟩ := (measureReal_pos_of_isLevel K).ne', integral_indicator_const (μ :=
    volume) (1 : ℂ) hK.2.measurableSet, V.orbitalIntegral_unfold hB ω hh he.4
  choose _ P using hO.summable.subtype
  choose f W hU hc hf using fun σ : _ → Perm n ↦ exists_hasSignType_mul_iff (E := E) (fun _ : ℂ ↦
    (s ∘ σ⁻¹ ·)⁻¹) (by cases hE; simp [pow_add, Equiv.prod_comp, *]) _
  replace hU σ := by simpa using (hU σ · 0 1 (s ∘ σ⁻¹ ·))
  refine (eq_inv_mul_iff_mul_eq₀ (ofReal_ne_zero.2 v)).2 (.trans ?_ ((hasSum_mul_left_iff ?_).1
    (.congr_fun (((hasSum_sum fun σ _ ↦ hasSum_subtype_iff_indicator.1 (P _)).congr_fun fun c ↦
    ?_).unique (hO.mul_left _) ▸ hasSum_sum fun σ _ ↦ ((f σ).image _).hasSum_iff.2 (P _)) fun a ↦
    ((congrArg _ (funext fun σ ↦ ?_)).trans (by simpa [← pow_mul, Fintype.prod_sum, sum_mul,
    HCParam.compactForm, hE, mul_assoc, toHCParam] using congr((∏ w,
    $((Orbital.harish_chandra_degree_and_orbital ((g w).mono j)).2 _ (z a w).2)) * ∫ v, (β a
    v).toReal • ((h • K.carrier).indicator 1 (v⁻¹ * embFin _ ⟨_, q a⟩ * v))))).symm)).tsum_eq.symm)
  choose k hk using (V.exists_kernel_form he ·⁻¹ K)
  have H x v : ⟪k x, v⟫_ℂ = _ := .trans (by
    simp [inner_eq_petersson, petersson, hk, mul_assoc, v.1.2.rat_mul, ← tsum_mul_right]; rfl)
    ((integral_quotMeasure_tsum V.Γ
    (v.1.2.isBoundedMeasurable.integrable_mul_comp (.comp_mul_left (μ := volume) (he.1.2.mul_prod
    (.of_integral_ne_zero (p.trans_ne (by simpa)))) x⁻¹) id)).2.trans ((integral_mul_left_eq_self _
    x).symm.trans ((congrArg _ (funext fun y : G E s ↦ by simp +contextual [Set.indicator,
    ← mem_levelSpace_formRep_iff.1 v.2 y.2 _ (_, x.2), Prod.mul_def])).trans
    ((integral_prod_mul ..).trans (congr($(v.1.2.3 he.1.2) x * $p).trans (mul_comm ..))))))
  erw [← integral_finsetSum _ fun i _ ↦ (b i).1.2.memLp.star.integrable_mul
    (V.formRep _ h _).2.memLp, ← integral_const_mul]
  congr with x
  refine .mp ?_ congr(star $(b.sum_inner_mul_inner (k x) (k (x * (1, h)))))
  simp [*, geometricTerm, mul_assoc, mul_left_comm, ← mul_sum, Set.indicator,
    show ∀ x (v : levelSpace (V.formRep _) K), ⟪(k x).1, v.1⟫_ℂ = _ from H,
    ← Set.preimage_smul_inv, (hk ..).trans ((ofInjective _ V.ratEmbed_injective).tsum_eq _).symm]
  simpa using ⟨1, rfl⟩
  obtain ⟨Y, d, hy, ht⟩ := F a s σ ((hU ..).1 (o a))
  obtain ⟨b, l, h, -, hγ⟩ := V.exists_eq_move Y
  set j := U.conj b h
  have c z (h : y a * z = z * y a) : (u a)⁻¹ * toFinGL z * u a = Y.xFin⁻¹ * toFinGL z * Y.xFin := by
    simp [*, mul_assoc, (hc _ _ _ _ h).left_comm]
  simp [← r, -real_smul]
  erw [(hf _ _ _ ⟦_⟧).trans (frameClass_eq_iff.2 ⟨b, d ▸ (V.mem_U_one_iff_gram_eq gram_xFin).2 h,
    rfl⟩).symm, (T (j ⟨_,
    hy⟩)).2.2, IsCutoff.integral_orbitMeasure (β := (β a ·.2) ∘ (l⁻¹ * ·)) ⟨by fun_prop, fun g ↦ ?_⟩
    ((T _).1 _ ·.2), ← integral_fintype_prod_eq_prod, (by simp [Gf.val_ext_iff, coe_embFin,
    *] : (X a).embFin _ = Y.embFin ⟨_, hy⟩), ← integral_prod_mul, ← integral_mul_left_eq_self _ l]
  simp [typeKernel, geometricTerm, *, mul_assoc, -real_smul]; rfl
  erw [← hβ a (l⁻¹ * g).2, lintegral_count, lintegral_count, tsum_image (fun t ↦ β a (_ * (t *
    g)).2) V.ratEmbed_injective.injOn, (?_ : _ ⊓ _ = .map (Y.embFin.comp j.symm) (centralizer {j ⟨_,
    hy⟩})), tsum_image (β a <| · * _) (Y.fact_embFin_injective.1.comp j.symm.injective).injOn]
  simp [embFin, mul_assoc, (by simpa using hγ <| j.symm ·)]
  ext; simp [mem_centralizer_iff, ← map_mul, reindex_equiv j, coe_embFin, Gf.val_ext_iff]
  grind [mem_U_one_iff_gram_eq, gram_xFin, mem_U]
  simp [-Set.mem_image_equiv, Set.indicator, ← sum_filter]; by_contra! ⟨b, a⟩; apply b
  obtain ⟨γ, ⟨⟩⟩ := not_isEmpty_iff.1 (a <| @tsum_empty _ _ _ _ _ _ ·)
  have m := V.elliptic_of_integral_ne_zero hB ω hh he ((T _).2.2 ▸ a)
  choose _ d b J H using (exists_eigenbasis_diag_form m · 1)
  have X w := gram_inv_of_gram_eq (x :=
    V.x.map (evalInf w)) (by simpa [stdForm] using! congr($(V.3).map (evalInf w)))
  have y w i u : 0 < d w i * (u : ℤˣ) ↔ ite (0 < d w i) 1 (-1) = u := by
    have b := congrArg (fun M ↦ IsUnit M ∧ Mᴴ = M) (gram_mul_of_gram_eq (X w) (b w))
    fin_cases u <;> simp [Complex.lt_def, Complex.ext_iff, Pi.isUnit_iff, Pi.star_def,
      -coe_units_inv] at b ⊢; grind
  choose τ H using fun w ↦
    sylvester_law_of_inertia (gram_mul_of_gram_eq (X w) (H w _ (y w · _ |>.2 rfl)).choose_spec.1)
  norm_cast; simp_rw [← Fintype.card_subtype, ← card_fun]
  refine .symm (card_congr ((subtypeEquiv (.mulLeft τ) fun σ ↦ .trans ⟨fun ⟨_, a, o, e⟩ w ↦ ?_,
    fun H ↦ mul_inv_cancel_left (W σ γ 0) V.xFin ▸ ⟨_, γ, (hU σ ..).2 ⟨_, m, by simp [gram_xFin],
    H⟩, hf ..⟩⟩ (forall_congr' fun w ↦ (J w _).trans ((reindex_equiv (σ w)).1.trans
    (by simp [↓eval_interpolate_univ_node, funext_iff, *])))).trans subtypePiEquivPi))
  obtain ⟨⟨β, _, f, H⟩, z, e⟩ := (hU σ ..).1 o, frameClass_eq_iff.1 (e.symm.trans (hf ..))
  rw [← (z.map (Φ w)).isUnit.posDef_star_left_conjugate_iff, mul_assoc, mul_assoc,
    ← aeval_semiconj (x := a.1.map (Φ w))] <;> simp [← e.2, ← Matrix.map_mul]
  simpa [↓map_conjTranspose_mul_mul, mul_assoc] using! ((V.mem_U_one_iff_gram_eq f).1 e.1 ▸ H w :)
```
