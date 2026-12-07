---
type: lemma
title: "An integrable majorant for theta along the normalised torus of a complete splitting"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_data_ext, grh_gap_exists_is_adapted_and_frame_eq, grh_gap_exists_omega_vac_elem_of_is_mixed_law, grh_wiener_bound, grh_space_omega_u3f1, grh_gap_has_sum_theta_mixed_term, grh_gap_source_term_levi, grh_minkowski_second, grh_exists_has_fund_domain_to_adele]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_splitting, grh_std_space_2, grh_splitting_levi, grh_dyadic_diag, grh_pair_weil, grh_upsilon_u1, grh_space_theta, grh_space_quot_measure, grh_splitting_zero_term, grh_heis_rep, grh_vacuum_fn, grh_vac_elem, grh_mat_to_vec, grh_to_rat_coords, grh_space_gamma, grh_is_cutoff, grh_a, grh_g_mat, grh_to_adele_2, grh_vec_to_mat]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "theta_normalisedTorus_le"
  module: "Lib.SiegelWeil.Formula.ZeroTermHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Formula/ZeroTermHeight.lean"
  lines: "126-142"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`d_\infty`$ be the number of infinite places of $`E`$. Let $`n,m,p`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$. Let $`P`$ be a complete splitting of $`S`$ indexed by $`p`$, that is, a [splitting](../definitions/grh_splitting.md) of $`S`$ relative to the [standard space](../definitions/grh_std_space_2.md) $`I_\varnothing`$ on the empty index set, indexed by $`p`$: matrices $`k,l\in E^{n\times p}`$ (and the empty matrix) with $`k^*J_Sk=l^*J_Sl=0`$, $`l^*J_Sk=1_p`$ and $`|n|=2|p|`$. Let $`m_P\colon\mathrm{GL}_p(\mathbb A_E)\times G(E,\varnothing)\to G(E,s)`$ be its [Levi homomorphism](../definitions/grh_splitting_levi.md), where $`G(E,\varnothing)`$ is the trivial group.

Let $`\upsilon_1`$ be the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md) and write $`\omega^{\mathrm{sp}}=\omega^{S,T}_{\upsilon_1^{\lfloor|n|/2\rfloor},1}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$ on $`\mathcal S(\mathrm{Hom}(S,T))`$ with characters $`\upsilon_1^{\lfloor|n|/2\rfloor}`$ on $`\det h`$ and $`1`$ on $`\det g`$. For $`x\colon p\to\mathbb N`$ let $`\mathrm{diag}(2_\infty^{x})`$ be the [dyadic diagonal adelic matrix](../definitions/grh_dyadic_diag.md) and define the bounded operator

```math
A_x=\Bigl(\bigl(2^{d_\infty}\bigr)^{\sum_{i\in p}x_i}\Bigr)^{-|m|}\;\omega^{\mathrm{sp}}\Bigl(m_P\bigl(\mathrm{diag}(2_\infty^{x}),1\bigr),\,1\Bigr)
```

on $`\mathcal S(\mathrm{Hom}(S,T))`$. Let $`\mu_T`$ be the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G(E,t)`$ and $`\theta`$ the [theta functional](../definitions/grh_space_theta.md) of the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$. Assume

```math
2|p|<|m|.
```

Then there is a measurable function $`N\colon G(E,t)\to[0,\infty]`$ with $`\int_{G(E,t)}N\,d\mu_T<\infty`$ such that for every $`h\in G(E,t)`$, every $`x\colon p\to\mathbb N`$ and every $`f\in\mathcal S(\mathrm{Hom}(S,T))`$,

```math
\bigl|\theta\bigl(\omega^{\mathrm{sp}}(1,h)\,A_xf\bigr)\bigr|\le N(h)\,\|f\|,
```

an inequality in $`[0,\infty]`$ with $`\|f\|`$ the $`L^1`$ norm of the Weil model.

## Proof

We first establish the uniform pointwise estimate, then prove its majorant integrable by a profile-basis count. All sums of norms and all counts below are in the extended nonnegative reals. Write $`A=\mathbb A_E`$, let $`\iota`$ denote the diagonal field embedding applied entrywise, and put $`H=\mathrm{Hom}(S,T)`$ and $`H_0=\mathrm{Hom}(I_\varnothing,T)`$. The space $`H_0`$ has zero dimension; its theta functional is denoted $`\theta_0`$. Write $`X_S,X_T`$ for the chosen adelic frames and $`J_{s,A}`$ for the standard source form.

**1. The induced splitting and its coordinates.** Put $`q=m\times p`$. A complete splitting $`D`$ of $`H`$ over $`H_0`$ with index set $`q`$ has rational matrices

```math
K=J_T^{-1}\otimes(k^*J_S)^{\mathsf T},\qquad
L=I_m\otimes(l^*J_S)^{\mathsf T},
```

and empty inclusion. Indeed, using $`J_H=J_T\otimes(J_S^{-1})^{\mathsf T}`$, the identities $`(B\otimes C)(B'\otimes C')=BB'\otimes CC'`$ and $`(BC)^{\mathsf T}=C^{\mathsf T}B^{\mathsf T}`$ give

```math
K^*J_HK=J_T^{-1}\otimes(k^*J_Sk)^{\mathsf T}=0,
\quad L^*J_HL=J_T\otimes(l^*J_Sl)^{\mathsf T}=0,
\quad L^*J_HK=I_m\otimes(k^*J_Sl)^{\mathsf T}=I_q.
```

The remaining splitting conditions are vacuous, and $`|m\times n|=2|q|`$. Here the adjoint of $`l^*J_Sk=I_p`$ gives $`k^*J_Sl=I_p`$. The Gram matrices are Hermitian and nonsingular because of their invertible frames and standard Hermitian forms.

Let $`\widetilde L=X_H^{-1}\iota(L)`$ and $`\widetilde K=X_H^{-1}\iota(K)`$ be the adelic frames of $`D`$. Define

```math
\mathcal F(Y)f=Z_D\bigl(\varrho_H(\widetilde L\mathrm{vec}(Y))f\bigr),
\qquad Y\in\mathrm{Mat}_{m\times p}(A).
```

This is a model vector in $`\mathcal S(H_0)`$, not its theta value. To compare source coordinates, set $`\widetilde l=X_S^{-1}\iota(l)`$ and $`C_k=\widetilde l^*J_{s,A}`$. Since $`X_H^{-1}=X_T^{-1}\otimes X_S^{\mathsf T}`$ and $`X_S^{\mathsf T}(l^*J_S)_{A}^{\mathsf T}=C_k^{\mathsf T}`$, one has

```math
\widetilde L\mathrm{vec}(Y)=\mathrm{vec}(X_T^{-1}YC_k).
```

In rational matrix coordinates the splitting induced by $`P`$ on $`H`$ has $`k`$-map $`R\mapsto J_T^{-1}Rk^*J_S`$ and $`l`$-map $`Y\mapsto Yl^*J_S`$. Their matrices under vectorization are $`K`$ and $`L`$, respectively. Put $`\widetilde k=X_S^{-1}\iota(k)`$. Since $`X_S^*\iota(J_S)X_S=J_{s,A}`$, we have $`\iota(k^*J_S)X_S=\widetilde k^*J_{s,A}`$. Thus the adelic $`k`$-frame of the induced splitting is

```math
X_H^{-1}\iota(K)
=\bigl(X_T^{-1}\iota(J_T^{-1})\bigr)\otimes\bigl(\widetilde k^*J_{s,A}\bigr)^{\mathsf T}
=\widetilde K.
```

Both residual inclusions have empty column set. For every model vector $`v`$, the [zero-term formula](../definitions/grh_splitting_zero_term.md) therefore gives the same value at the sole residual vector $`0`$ for both splittings, namely the Haar probability mean of $`b\mapsto v(\widetilde Kb)`$ on $`A^q/E^q`$ in theta-evaluation coordinates. By [theta-evaluation extensionality](../assets/grh_data_ext.md) the zero-term operators agree. Together with the formula for $`\widetilde L\mathrm{vec}(Y)`$, this gives, in the notation of the [source-term Levi formula](../assets/grh_gap_source_term_levi.md),

```math
\mathcal F(Y)f=f[X_T^{-1}Y]_{P,T}.
\qquad\text{(1)}
```

The [theta mixed-term expansion](../assets/grh_gap_has_sum_theta_mixed_term.md), applied to the actual splitting $`D`$, gives the convergent sum

```math
\theta_H(v)=\sum_{\xi\in\mathrm{Mat}_{m\times p}(E)}
\theta_0\bigl(\mathcal F(\iota(\xi))v\bigr).
\qquad\text{(2)}
```

**2. The mixed law, including the zero-term identity.** In this paragraph use the index set $`q`$ to write the two adelic frames of $`D`$ as $`\widetilde K,\widetilde L`$. Let $`J_{\mathrm{std}}=X_H^*\iota(J_H)X_H`$ be the standard form of $`H`$ used in the Heisenberg bicharacter. For $`U,V\in\{K,L\}`$, the [adelic Gram identity](../assets/grh_gram_at_point_eq_map.md) gives

```math
(X_H^{-1}\iota(U))^*J_{\mathrm{std}}(X_H^{-1}\iota(V))=\iota(U^*J_HV).
```

By the rational identities in step 1, $`\widetilde K^*J_{\mathrm{std}}\widetilde K=\widetilde L^*J_{\mathrm{std}}\widetilde L=0`$ and $`\widetilde L^*J_{\mathrm{std}}\widetilde K=I_q`$. Taking adjoints gives $`\widetilde K^*J_{\mathrm{std}}\widetilde L=I_q`$ as well. Consequently every vector of the adelic space of $`H`$ is uniquely $`\widetilde La+\widetilde Kb`$: the pairing of the two frames is nonsingular and their total number of columns is the full dimension.

Write $`\widetilde f(z)=\theta_H^{\mathrm{raw}}(\varrho_H(z)f)`$ to distinguish theta evaluation from the underlying reproducing function. The multiplication law of the [Heisenberg representation](../definitions/grh_heis_rep.md) gives

```math
\widetilde{\varrho_H(u)f}(z)=\beta(z,u)\widetilde f(z+u).
```

For $`z=\widetilde Kr`$ and $`u=\widetilde Kb`$, the scalar is $`1`$ by isotropy. Moreover $`r\mapsto\widetilde f(\widetilde Kr)`$ is invariant under $`E^q`$, by [rational quasi-periodicity](../assets/grh_apply_vec_at_point_add.md) and the same isotropy. It therefore defines a continuous function on the compact quotient $`A^q/E^q`$. The defining integral of the [zero term](../definitions/grh_splitting_zero_term.md), and translation invariance of Haar probability on this quotient, give

```math
Z_D\varrho_H(\widetilde Kb)=Z_D.
\qquad\text{(3)}
```

Equality follows as equality of model vectors by [theta-evaluation extensionality](../assets/grh_data_ext.md); the complementary adelic vector space here consists of the single vector $`0`$.

Put $`T_D(x)=Z_D\varrho_H(\widetilde Lx)`$ and let $`\beta_1`$ be the all-positive adelic bicharacter on $`A^q`$. The pairing identities give $`\beta(\widetilde Lx,\widetilde Kb)=\beta_1(x,b)`$. The Heisenberg product law gives

```math
\varrho_H(\widetilde Lx)\varrho_H(\widetilde La+\widetilde Kb)
=\beta_1(x,b)\varrho_H(\widetilde L(x+a)+\widetilde Kb)
=\beta_1(x,b)\beta_1(x+a,b)\varrho_H(\widetilde Kb)\varrho_H(\widetilde L(x+a)).
```

The second equality uses $`\beta_1(b,x+a)=\beta_1(x+a,b)^{-1}`$, obtained by expanding $`\beta_1(x+a+b,x+a+b)=1`$. Applying (3) and multiplying the two characters yields the exact mixed law

```math
T_D(x)\varrho_H(\widetilde La+\widetilde Kb)
=\beta_1(2x+a,b)T_D(x+a).
\qquad\text{(4)}
```

By [existence of adapted elements](../assets/grh_gap_exists_is_adapted_and_frame_eq.md), choose $`g`$ adapted to the identity matrix for $`D`$. Applying the [Gaussian mixed-law statement](../assets/grh_gap_exists_omega_vac_elem_of_is_mixed_law.md) to (4) gives $`c\in\mathbb C`$ such that

```math
T_D(x)\omega_H(g)\varphi_H^\circ
=c|\varphi_A^\circ(x)|^2\varphi_{H_0}^\circ.
\qquad\text{(5)}
```

**3. A single compact window for every additive map.** Apply the [Wiener bound](../assets/grh_wiener_bound.md) with domain the adelic Heisenberg model of $`H`$, complementary parameter group $`A^q`$, target Banach space $`\mathcal S(H_0)`$, and

```math
\mathcal T=Z_D\omega_H(g),\quad
u=\varphi_H^\circ,\quad
\kappa(x)=g^{-1}\widetilde Lx,\quad
G(x)=c|\varphi_A^\circ(x)|^2\varphi_{H_0}^\circ.
```

Here $`u(0)=1`$. The function $`G`$ is Haar integrable: the [vacuum function](../definitions/grh_vacuum_fn.md) is a Gaussian at every infinite place, supported on a compact open lattice at the finite places, and its modulus is bounded by $`1`$. For a vector $`z`$ of the adelic space of $`H`$, let $`a(z)`$ be the first coordinate in $`gz=\widetilde La(z)+\widetilde Kb(z)`$. By [Weil–Heisenberg intertwining](../assets/grh_space_omega_u3f1.md), (3), the product law, and (5),

```math
\bigl\|\mathcal T\varrho_H(z+\kappa(x))u\bigr\|
=\bigl\|Z_D\varrho_H(\widetilde L(a(z)+x)+\widetilde Kb(z))\omega_H(g)u\bigr\|
=\|G(a(z)+x)\|.
```

All omitted scalar factors in this norm identity are values of the unit-modulus bicharacter. This checks exactly the Wiener hypothesis. Therefore there are compact $`B\subseteq A^q`$ and finite $`M_0\ge0`$, independent of the additive group $`I`$ and its homomorphism $`\phi:I\to A^q`$, with

```math
\sum_{i\in I}\|Z_D\omega_H(g)\varrho_H(g^{-1}\widetilde L\phi(i))v\|
\le\#\phi^{-1}(B)M_0\|v\|.
```

For any $`f`$, take $`v=\omega_H(g^{-1})f`$. The intertwining identity and the representation law turn the summand into $`\|T_D(\phi(i))f\|`$, and $`\|v\|\le\|\omega_H(g^{-1})\|_{\mathrm{op}}\|f\|`$. Thus with $`M=M_0\|\omega_H(g^{-1})\|_{\mathrm{op}}`$ one obtains

```math
\sum_{i\in I}\|T_D(\phi(i))f\|
\le\#\phi^{-1}(B)M\|f\|
\quad\text{for every additive group }I\text{ and homomorphism }\phi.
\qquad\text{(U)}
```

This is the stronger estimate required here; a bound restricted to the rational embedding alone would not justify the next step.

**4. Normalized torus cancellation.** Let $`a_x=\mathrm{diag}(2_\infty^x)`$ and $`r(h)=X_T\widetilde hX_T^{-1}`$ be the [rational-coordinate matrix](../definitions/grh_to_rat_coords.md). Use (1) and apply the [source-term Levi formula](../assets/grh_gap_source_term_levi.md) with its characters $`a=b=1`$, complementary group element $`1`$, source matrix $`a_x`$, and target element $`h`$. Its source character is then $`\upsilon_1^{|p|}=\upsilon_1^{\lfloor|n|/2\rfloor}`$, exactly the character in the frozen statement. The complementary pair action is the identity on the zero-dimensional Hom model: its Hom group element is the unique element and its two twisting characters are trivial. The character scalar in the Levi formula has modulus $`1`$. Finally

```math
|\det a_x|_A=2^{2d_\infty\sum_i x_i},\qquad
\bigl(\sqrt{|\det a_x|_A}\bigr)^{|m|}=2^{d_\infty|m|\sum_i x_i}.
```

The first identity follows directly from the normalized complex absolute value $`|z|_{\mathbb C}=|z|^2`$ and the identity finite component. The second scalar cancels the normalization in $`A_x`$. Therefore

```math
\left\|\mathcal F(\iota(\xi))\bigl(\omega^{\mathrm{sp}}(1,h)A_xf\bigr)\right\|
=\left\|\mathcal F\bigl(r(h)^{-1}\iota(\xi)a_x\bigr)f\right\|.
\qquad\text{(6)}
```

Here the two group actions commute because they are the images of the two factors of the pair representation. Insert (6) into the convergent expansion (2), apply the triangle inequality and the operator norm of $`\theta_0`$, and then apply (U) to the additive group $`\mathrm{Mat}_{m\times p}(E)`$ and the additive map $`\xi\mapsto\mathrm{vec}(r(h)^{-1}\iota(\xi)a_x)`$. With $`B_{\mathrm{mat}}=\mathrm{vec}^{-1}(B)`$ this gives

```math
|\theta_H(\omega^{\mathrm{sp}}(1,h)A_xf)|
\le \|\theta_0\|_{\mathrm{op}}M\|f\|
\#\{\xi:r(h)^{-1}\iota(\xi)a_x\in B_{\mathrm{mat}}\}.
\qquad\text{(7)}
```

**5. A fixed compact window and a measurable pointwise majorant.** Let $`Q`$ be the compact subset of $`\mathrm{Mat}_{p\times p}(A)`$ whose entries at every infinite place lie in the closed complex unit disc and whose finite entries lie in $`\widehat{\mathcal O}_E`$. Compactness follows from finite products and compactness of $`\widehat{\mathcal O}_E`$. Every $`a_x^{-1}`$ belongs to $`Q`$, since $`x_i\ge0`$. Let

```math
\Omega=\{bc:b\in B_{\mathrm{mat}},\ c\in Q\},\qquad
C_\Omega(h)=\#\{\xi\in\mathrm{Mat}_{m\times p}(E):r(h)^{-1}\iota(\xi)\in\Omega\}.
```

Matrix multiplication is continuous, so $`\Omega`$ is compact and closed. If a matrix is counted on the right of (7), then $`r(h)^{-1}\iota(\xi)=(r(h)^{-1}\iota(\xi)a_x)a_x^{-1}\in\Omega`$. Thus (7) proves the full uniform pointwise estimate

```math
|\theta_H(\omega^{\mathrm{sp}}(1,h)A_xf)|\le N(h)\|f\|,
\qquad N(h)=\|\theta_0\|_{\mathrm{op}}M C_\Omega(h).
\qquad\text{(8)}
```

For fixed $`\xi`$, the map $`h\mapsto r(h)^{-1}\iota(\xi)`$ is continuous. The indicator of its inverse image of $`\Omega`$ is measurable. Since a number field is countable, $`C_\Omega`$ is the countable sum of these indicators, hence measurable. In fact the count is finite at each $`h`$: the invertible linear map $`r(h)`$ preserves compactness, and a compact set meets the closed discrete lattice $`\mathrm{Mat}_{m\times p}(E)`$ in finitely many points. We prove the required integral assertion in step 6.

**6. Integrability of the compact-window count.** We prove

```math
\int_{G(E,t)} C_\Omega(h)\,d\mu_T(h)<\infty.
\qquad\text{(C)}
```

This includes the case where $`T`$ has rational isotropic vectors. In this step put $`v=|m|`$, $`r=|p|`$, $`f=d_\infty`$, $`b=2^f>1`$, $`X=X_T`$, $`J=J_T`$, and $`G=G(E,t)`$. Thus $`v>2r`$ and in particular $`v>0`$. To avoid confusing the torus parameter $`x`$ with reduction coordinates, write $`a=(a_i)\in\mathbb Z^m`$ for a reduction profile and $`D_a=\mathrm{diag}(2_\infty^{a_i})`$. For an integer $`u`$, put $`u^+=\max(u,0)`$ and $`u^-=\max(-u,0)`$.

We use the exact draft statement [adelic Minkowski second theorem over a CM field](../assets/grh_minkowski_second.md) in the following form (transpose its row-indexed basis matrix to obtain the column-indexed $`Y`$ used here). For the fixed number field $`E`$ and dimension $`v`$ there is $`L>0`$ such that every $`y\in\mathrm{GL}_m(A)`$ has $`Y\in\mathrm{GL}_m(E)`$ and $`a\in\mathbb Z^m`$ for which each column of $`y^{-1}\iota(Y)`$ is integral at the finite places and has Euclidean length at most $`2^{a_i}`$ in $`\mathbb C^{fm}`$, and

```math
|\det y|_A\,b^{2\sum_i a_i}\le L.
\qquad\text{(9)}
```

Here the Euclidean length uses all chosen infinite embeddings together, and “integral” means membership in $`\widehat{\mathcal O}_E`$. For the lattice background we also assume the exact draft statement [a volume-one fundamental domain](../assets/grh_exists_has_fund_domain_to_adele.md), applied in products; discreteness of the diagonal copy follows from the integral norm argument after clearing finite denominators. The product formula is standard number-field background. The needed counting and reduction consequences are derived next; no quotient-volume or theta-convergence theorem is being assumed.

Let $`\mathcal B\subset A`$ have infinite components in the closed unit discs and finite component in $`\widehat{\mathcal O}_E`$. It is compact. Two elementary consequences of the lattice fact will be useful. First, for each compact $`B\subset A^d`$ there is $`c_B<\infty`$ such that

```math
\#\{z\in E^d:D_e^{-1}\iota(z)\in B\}\le c_B b^{2\sum_j e_j^+}
\quad(e\in\mathbb Z^d).
\qquad\text{(10)}
```

Indeed choose a bounded measurable fundamental domain $`F`$ for $`E^d`$ in $`A^d`$. The diagonal matrices whose infinite entries are in $`[0,1]`$ and whose finite entries are $`1`$ form a compact family. Consequently, after replacing $`e`$ by $`e^+`$, all the rescaled points in question lie in a fixed compact $`B_0`$, and $`D_{e^+}^{-1}F`$ lies in a fixed compact $`F_0`$. The disjoint translates $`\iota(z)+F`$ lie inside $`D_{e^+}(B_0+F_0)`$. Comparing additive Haar measures gives (10), since the module of $`D_{e^+}`$ is $`b^{2\sum e_j^+}`$. Haar measure can be normalized so that $`F`$ has volume one.

Second, if $`e_j\ge0`$, then for a constant $`c_d>0`$,

```math
\#\{z\in E^d: |\Phi_w(z_j)|<2^{e_j}\text{ for all }w,j,
\quad z_j\in\widehat{\mathcal O}_E\text{ at the finite places}\}
\ge c_d b^{2\sum_j e_j}.
\qquad\text{(11)}
```

For completeness, take $`C\subset A^d`$ with all infinite coordinates in the open discs of radius $`1/2`$ and finite coordinates integral. The average over $`A^d/E^d`$ of the number of points of a translate of $`E^d`$ in $`D_eC`$ is $`\mathrm{vol}(D_eC)`$. In a translate achieving at least this average, subtract one of its points from each of its points. The resulting distinct rational points belong to $`D_e(C-C)`$ and satisfy the conditions on the left of (11). Thus (11) holds with $`c_d=\mathrm{vol}(C)>0`$. This is the multiplicity form of Minkowski's first theorem, here proved directly by the lattice averaging identity.

We also need the following elementary compactness observation. If matrices range over a compact subset of $`\mathrm{Mat}_m(A)`$ and their determinant modules are bounded below by a positive constant, then the invertible matrices among them form a compact subset of $`\mathrm{GL}_m(A)`$. To check this, clear the bounded finite denominators of the entries by one nonzero integer. The determinant is then integral outside finitely many places and bounded at all remaining places and at infinity. A lower bound for its total module bounds each infinite determinant away from zero, bounds the finite determinant valuations at the exceptional places, and bounds the norm of the integral ideal formed by its remaining positive valuations. There are finitely many integral ideals of bounded norm. The determinant inverses therefore range over a compact subset of the ideles; the adjugate formula gives the corresponding compact bound for matrix inverses. The graph of inversion is closed, proving the observation.

For the basis in (9), the matrix $`y^{-1}\iota(Y)D_a^{-1}`$ belongs entrywise to $`\mathcal B`$. Its determinant module is

```math
|\det y|_A^{-1}b^{-2\sum_i a_i}\ge L^{-1},
```

because rational determinants have module one. The compactness observation therefore gives a fixed compact $`M\subset\mathrm{GL}_m(A)`$ such that every $`y`$ has a basis $`Y`$ and profile $`a`$ with

```math
y^{-1}\iota(Y)D_a^{-1}\in M.
\qquad\text{(12)}
```

If $`|\det y|_A=1`$, (9) also gives $`\sum_i a_i\le c`$ for a fixed integer $`c`$. In our application $`y=X\widetilde h`$, and $`|\det y|_A=1`$: take determinant modules in $`X^*\iota(J)X=J_{t,A}`$ and use the product formula, and then use unitarity of $`h`$.

We must count many bases, rather than just select one. Let

```math
K_0=\{B\in\mathrm{GL}_m(A):B_{ij}\in\mathcal B,
\quad |\det B|_A\ge1\},\qquad
M_1=M\cup MK_0.
```

Both sets are compact by the observation. For a profile $`a`$, write

```math
\mathscr P_a(h)=\{Y\in\mathrm{GL}_m(E):(X\widetilde h)^{-1}\iota(Y)D_a^{-1}\in M_1\},
\qquad H(a)=\sum_{i,j}(a_i-a_j)^+.
```

These are finite sets, by discreteness of rational matrices. If $`a,Y`$ satisfy (12), apply (11) with coordinates $`(i,j)`$ and exponents $`(a_i-a_j)^+`$ to rational matrices $`u=(u_{ij})`$. Their entries are algebraic integers. If $`a_i\le a_j`$, every infinite conjugate of $`u_{ij}`$ has modulus strictly below one, so $`u_{ij}=0`$: otherwise its nonzero integral norm would have modulus below one. Thus $`U=1+u^{\mathsf T}`$ is unitriangular after ordering indices by increasing $`a_i`$, and $`\det U=1`$. Every entry of $`D_a\iota(U)D_a^{-1}`$ lies in $`\mathcal B`$, and its determinant module is one. The distinct rational bases $`YU`$ consequently belong to $`\mathscr P_a(h)`$. It follows that for a fixed $`c_0>0`$,

```math
\#\mathscr P_a(h)\ge c_0 b^{2H(a)}
\quad\text{whenever (12) holds for the profile }a.
\qquad\text{(13)}
```

For the same selected basis, put $`\eta=Y^{-1}\xi`$. If $`\xi`$ is counted by $`C_\Omega(h)`$, then

```math
D_a\iota(\eta)\in M^{-1}X^{-1}\Omega.
```

This is a fixed compact set of $`m\times p`$ matrices. Apply (10) with exponent $`-a_i`$ in each of its $`r`$ columns. The map $`\xi\mapsto\eta`$ is injective, so

```math
C_\Omega(h)\le c_1 b^{2r\sum_i a_i^-}.
\qquad\text{(14)}
```

Next count the possible rational Gram matrices. All $`Y\in\mathscr P_a(h)`$ have nonsingular Hermitian Gram matrix $`Q=Y^*JY`$ with

```math
D_a^{-1}\iota(Q)D_a^{-1}=B^*J_{t,A}B,
\qquad B=(X\widetilde h)^{-1}\iota(Y)D_a^{-1}\in M_1.
```

The right side ranges over a fixed compact matrix set. Let $`\mathcal S\subset A`$ be the compact union of its entry projections, and let $`\mathscr Q_a`$ be the set of nonsingular Hermitian rational matrices $`Q`$ such that
$`2_\infty^{-(a_i+a_j)}\iota(Q_{ij})\in\mathcal S`$ for all $`i,j`$. Then

```math
\#\mathscr Q_a\le c_2 b^{\sum_{i,j}(a_i+a_j)^+}.
\qquad\text{(15)}
```

Here is the factor of two saved by Hermitian symmetry. Choose $`\tau\in E`$ with $`\tau\ne\bar\tau`$. The map $`(Q,R)\mapsto Q+\tau R`$ from pairs of Hermitian matrices is injective: taking adjoints of a zero image gives $`(\tau-\bar\tau)R=0`$, then $`Q=0`$. Apply (10) to its entries, with exponents $`a_i+a_j`$ and compact entry set $`\mathcal S+\iota(\tau)\mathcal S`$. This bounds $`(\#\mathscr Q_a)^2`$ by a constant times $`b^{2\sum_{ij}(a_i+a_j)^+}`$ and gives (15).

There is an integer $`d`$ such that a rational $`z`$ satisfying $`2_\infty^{-e}\iota(z)\in\mathcal S`$ with $`e< d`$ is zero. Indeed the finite projection of $`\mathcal S`$ has bounded denominators, so multiply by one fixed nonzero integer to make $`z`$ integral. Its infinite conjugates are at most a fixed constant times $`2^e`$; if $`e`$ is sufficiently negative, they all have modulus below one, forcing $`z=0`$ by its integral norm. Therefore, whenever $`\mathscr Q_a`$ is nonempty, nonsingularity of one of its matrices provides a permutation $`\sigma`$ of $`m`$ with

```math
a_i+a_{\sigma(i)}\ge d\quad\text{for every }i.
\qquad\text{(16)}
```

It remains to integrate the basis counts. Write $`\Gamma=\Gamma_T`$ for the [rational unitary subgroup](../definitions/grh_space_gamma.md). The standard unitary group is closed in adelic matrices: the equation $`g^*J_{t,A}g=J_{t,A}`$ is closed and supplies the continuous inverse $`J_{t,A}^{-1}g^*J_{t,A}`$. Hence

```math
K=\{g\in G:\widetilde g\in M_1M_1^{-1}\}
```

is compact, with finite Haar volume. For fixed $`a,Q`$, let $`\mathscr P_{a,Q}(h)`$ consist of the bases in $`\mathscr P_a(h)`$ with Gram matrix $`Q`$. If such bases occur, choose one $`Y_0`$ at some $`h_0`$. Every rational basis with this same Gram matrix is uniquely $`\gamma Y_0`$ with $`\gamma\in U(J;E)`$. If $`\gamma Y_0\in\mathscr P_{a,Q}(h)`$ and $`\delta=X^{-1}\iota(\gamma)X`$, the two profile conditions imply $`h^{-1}\delta h_0\in K`$. As $`K^{-1}=K`$, this gives

```math
\#\mathscr P_{a,Q}(h)
\le\sum_{\delta\in\Gamma}\mathbf1_{h_0K}(\delta^{-1}h).
\qquad\text{(17)}
```

The group $`\Gamma`$ is countable and discrete, since its matrix realization is conjugate to a subset of the discrete rational matrices. A discrete closed subgroup of this second-countable locally compact group has a measurable fundamental domain, whose indicator is a [cutoff](../definitions/grh_is_cutoff.md). Thus cutoffs exist, and the cutoff $`\beta`$ used in $`\mu_T`$ satisfies $`\sum_{\delta\in\Gamma}\beta(\delta h)=1`$. For every nonnegative measurable $`F`$, Tonelli and left Haar invariance give the exact unfolding identity

```math
\int_G\sum_{\delta\in\Gamma}F(\delta^{-1}h)\,d\mu_T(h)
=\int_G F(h)\sum_{\delta\in\Gamma}\beta(\delta h)\,dh
=\int_G F(h)\,dh.
\qquad\text{(18)}
```

Apply this to (17) to obtain $`\int_G\#\mathscr P_{a,Q}(h)\,d\mu_T\le\mathrm{vol}(K)`$, uniformly in $`a,Q`$. All functions here are measurable, since profile conditions are inverse images of compact sets under continuous maps, and all counts are countable sums of their indicators.

For each $`h`$, select the profile supplied by (12), which has $`\sum a_i\le c`$. By (13) and (14), its contribution to the following nonnegative sum bounds $`C_\Omega(h)`$:

```math
C_\Omega(h)\le {c_1\over c_0}
\sum_{\substack{a\in\mathbb Z^m\\ \sum a_i\le c\\ \mathscr Q_a\ne\varnothing}}
 b^{2r\sum_i a_i^- -2H(a)}
\sum_{Q\in\mathscr Q_a}\#\mathscr P_{a,Q}(h).
```

No measurable choice of profile is needed for this pointwise comparison. Integration, (15), and (18) now give

```math
\int_G C_\Omega\,d\mu_T
\le C\mathrm{vol}(K)
\sum_{\substack{a\in\mathbb Z^m\\ \sum a_i\le c\\ \mathscr Q_a\ne\varnothing}}
 b^{E(a)},\qquad
E(a)=2r\sum_i a_i^-+\sum_{i,j}(a_i+a_j)^+
       -2\sum_{i,j}(a_i-a_j)^+,
\qquad\text{(19)}
```

for a finite constant $`C`$.

We verify convergence explicitly. Put $`s_a=\sum_i a_i`$ and $`\ell_a=\sum_i|a_i|`$. By (16), $`vd/2\le s_a\le c`$. Also every $`a_i+a_{\sigma(i)}`$ lies between $`d`$ and $`2c-(v-1)d`$, because the sum of these $`v`$ quantities is $`2s_a\le2c`$. Thus there is a fixed $`R`$ with $`|a_i+a_{\sigma(i)}|\le R`$. Let

```math
A(a)=\sum_{i,j}|a_i+a_j|,\qquad
D(a)=\sum_{i,j}|a_i-a_j|.
```

The triangle inequality and permutation invariance give $`A(a)\le D(a)+v^2R`$. A second triangle inequality, summed first over $`j`$ and then $`i`$, gives $`D(a)\ge v\ell_a-v|s_a|`$. Since

```math
\sum_{i,j}(a_i+a_j)^+=v s_a+\tfrac12 A(a),
\qquad
2H(a)=D(a),
\qquad
\ell_a=2\sum_i a_i^-+s_a,
```

we conclude

```math
\begin{aligned}
E(a)&\le 2r\sum_i a_i^-+v s_a
               -\tfrac12D(a)+\tfrac12v^2R\\
&\le -(v-2r)\sum_i a_i^-
          +\tfrac v2(s_a+|s_a|)+\tfrac12v^2R\\
&\le C_3-\tfrac12\ell_a.
\end{aligned}
```

The final inequality uses $`v-2r\ge1`$, the bounded interval for $`s_a`$, and $`\sum_i a_i^-=(\ell_a-s_a)/2`$. Therefore the sum in (19) is at most

```math
b^{C_3}\sum_{a\in\mathbb Z^m}b^{-\frac12\sum_i|a_i|}
=b^{C_3}\left(\sum_{k\in\mathbb Z}b^{-|k|/2}\right)^v<\infty.
```

This proves (C) for every compact matrix window, with no anisotropy hypothesis.

**7. Conclusion and conditional prerequisites.** The count in (C) is measurable and integrable by step 6. By (8), $`N(h)`$ is a fixed finite multiple of $`C_\Omega(h)`$ and is therefore measurable with finite integral, and (8) is the required inequality for every $`h,x,f`$.

The proof is conditional on the exact existing draft statements invoked in steps 1–4: [adelic Gram matrices in standard coordinates](../assets/grh_gram_at_point_eq_map.md), [rational quasi-periodicity](../assets/grh_apply_vec_at_point_add.md), [theta-evaluation extensionality](../assets/grh_data_ext.md), [existence of adapted elements](../assets/grh_gap_exists_is_adapted_and_frame_eq.md), [Gaussian mixed-law maps](../assets/grh_gap_exists_omega_vac_elem_of_is_mixed_law.md), [the Wiener bound](../assets/grh_wiener_bound.md), [Weil–Heisenberg intertwining](../assets/grh_space_omega_u3f1.md), [the theta mixed-term expansion](../assets/grh_gap_has_sum_theta_mixed_term.md), and [the source-term Levi formula](../assets/grh_gap_source_term_levi.md). Step 6 additionally assumes the exact draft statements [adelic Minkowski second theorem](../assets/grh_minkowski_second.md) and [a volume-one adelic fundamental domain](../assets/grh_exists_has_fund_domain_to_adele.md), then proves the needed count using elementary lattice, Haar-measure, and number-field facts. No compact-window count theorem or finite-volume theorem is assumed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Formula/ZeroTermHeight.lean#L126-L142)

```lean
lemma theta_normalisedTorus_le (hm : 2 * card p < card m) : ∃ N, Measurable N ∧ ∫⁻ h,
  N h ∂T.quotMeasure ≠ ⊤ ∧ ∀ h x f, ‖θ _
  (splitWeil S T (1, h) (normalisedTorus T P x f))‖ₑ ≤ N h * ‖f‖ₑ := by
```

The section variables supply `{E n m : Type} [Field E] [CMType E] [WeilData E] [Fintype n] [Fintype m] {s t} {S : Space E n s} (T : Space E m t) {p : Type} [Fintype p] (P : CompleteSplitting S p)`. Here `CompleteSplitting S p = S.Splitting (stdSpace E Empty) p` (line 19), `splitWeil S T = pairWeil S T (1 * upsilonU1 ^ (card n / 2)) 1` (line 23) and `normalisedTorus T P x = (((2 ^ numInfPlaces E) ^ ∑ i, x i) ^ card m : ℂ)⁻¹ • splitWeil S T (P.levi (dyadicDiag (x ·), 1), 1)` (lines 116-119).
