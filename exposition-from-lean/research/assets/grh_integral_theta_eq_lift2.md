---
type: lemma
title: "The integrated triple theta kernel gives a coefficient of the double lift"
status: draft
source:
  kind: note
depends_on: [grh_theta_triple_weil_rat_mul, grh_dense_range_poly_vector, grh_space_theta_apply, grh_arrow_product_twisted_pair_weil, grh_is_automorphic_alg_form_coeff, grh_exists_is_compact_of_definite, grh_std_map_integrated, grh_real_map_flip_coords_poly_vector, grh_box_prod_integrated, grh_real_box_prod_poly_vector, grh_theta_arrow_product, grh_adelic_cutoff_finite_volume_level, grh_weil_model_complete_schwartz_bruhat, grh_continuous_pair_weil]
uses_definitions: [grh_is_theta_lift, grh_rank_twist, grh_alg_form_coeff, grh_triple_weil, grh_integrated, grh_arrow_tensor, grh_alg_form, grh_flip_sum, grh_arrow_product, grh_flip_poly, grh_pair_sign, grh_weil_data, grh_std_space_2, grh_space_quot_measure, grh_weyl_index, grh_conj_weyl_rep, grh_flip_space, grh_space_finite_part, grh_space_theta, grh_aut_char, grh_poly_vector, grh_flip_coords, grh_box_prod, grh_twisted_pair_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_theta_eq_lift₂"
  module: "New.Seesaw.DoubleLiftValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/DoubleLiftValue.lean"
  lines: "27-53"
  statement_hash: "a3c70b19ef39"
  proof_hash: "0f137258fa7e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\Sigma`$ for its set of infinite places. Let $`X,X',X_0`$ be finite index sets, and set $`S=I_X`$, $`T=I_{X'}`$, and $`U=I_{X_0}`$. These are the [definite standard Hermitian spaces](../definitions/grh_std_space_2.md) with all signs $`+1`$. For $`V=S,T,U`$, write $`G_V`$ for its adelic unitary group and $`\mu_V`$ for its [quotient measure](../definitions/grh_space_quot_measure.md), the cutoff-weighted Haar measure on $`G_V`$ used to integrate over the left quotient by its rational subgroup.

Fix $`\kappa\colon\Sigma\to(\mathbb N\to\mathbb N)`$ and $`e,e',e''\colon\Sigma\to\mathbb Z`$. For an index set $`J`$, put $`W_J=\mathbb C^{I_{J,\kappa}}`$, with $`I_{J,\kappa}`$ the [Weyl index set](../definitions/grh_weyl_index.md), and write $`\mathcal A_S=\mathcal A^{\mathrm{sm}}_{\kappa,e}(X)`$, $`\mathcal A_T=\mathcal A^{\mathrm{sm}}_{\kappa,e'}(X')`$, and $`\mathcal A_U=\mathcal A^{\mathrm{sm}}_{\kappa,e''}(X_0)`$ for the spaces of [algebraic forms](../definitions/grh_alg_form.md). For a complex-linear functional $`\lambda`$ on the corresponding $`W_J`$ and a form $`\psi`$, write $`F^{\lambda}_{\psi}`$ for the [coefficient](../definitions/grh_alg_form_coeff.md) of $`\psi`$ along $`\lambda`$. Thus $`F^{\lambda}_{\psi}(h)=\lambda(\overline\rho_{\kappa,e}(h_\infty^{-1})\psi(h_f))`$, with $`\overline\rho_{\kappa,e}`$ the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) for the indicated weight and all-positive signs.

Put $`A=\mathrm{Hom}(S,T)`$, $`B=\mathrm{Hom}(T,U)`$, and $`D=\mathrm{Hom}(T,S^-\oplus U)`$. Here the [flipped orthogonal sum](../definitions/grh_flip_sum.md) $`S^-\oplus U`$ uses the [opposite space](../definitions/grh_flip_space.md) $`S^-`$, with its prescribed adelic frame, as the first summand. For a space $`H`$, write $`\mathcal S(H)`$ for its adelic Weil model, $`\mathcal W_f(H)`$ for its [finite part](../definitions/grh_space_finite_part.md), the complex span of the finite Heisenberg translates of its vacuum, and $`\mathcal F(H)`$ for the archimedean Fock model for its signs. Write $`I_H(v,f)`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) on $`f\in\mathcal S(H)`$ and $`\theta_H`$ for its [theta functional](../definitions/grh_space_theta.md). In particular, $`\mathcal F(D)`$ is the Gaussian vacuum model on $`\mathbb C^{\Sigma\times((X\sqcup X_0)\times X')}`$, with sign $`-1`$ on the $`X`$ block and $`+1`$ on the $`X_0`$ block. The Gaussian is $`\exp(-\|w\|^2/2)`$ and the real measure is Lebesgue measure scaled by $`\pi^{-1}`$ per complex coordinate.

Let $`O`$ be an arbitrary index set and $`a,b\colon O\to\widehat{[U(1)]}`$ be families of [continuous circle-valued characters of the norm-one adeles, trivial on rational points](../definitions/grh_aut_char.md). Suppose that for each $`o\in O`$ there are complex-linear maps
```math
k_o\colon\mathcal W_f(A)\to\mathrm{Hom}_{\mathbb C}(\mathcal A_S,\mathcal A_T),\qquad
k'_o\colon\mathcal W_f(B)\to\mathrm{Hom}_{\mathbb C}(\mathcal A_T,\mathcal A_U),
```
and that the $`k_o`$ are [theta lifts](../definitions/grh_is_theta_lift.md) of weight data $`(\kappa,e,e')`$ for the rank twists of the characters $`a(o)`$, and the $`k'_o`$ are theta lifts of weight data $`(\kappa,e',e'')`$ for the rank twists of the characters $`b(o)`$. The [rank twist](../definitions/grh_rank_twist.md) of a character $`c`$ at a finite index set $`J`$ is $`c\,\upsilon_1^{\lfloor |J|/2\rfloor}`$, where $`\upsilon_1`$ is the restriction of the splitting character to norm-one ideles.

Let $`Y=\mathcal W_f(A)\otimes_{\mathbb C}\mathcal W_f(B)`$. Define the linear map $`L_o\colon Y\to\mathrm{Hom}_{\mathbb C}(\mathcal A_S,\mathcal A_U)`$ by $`L_o(f\otimes f')=k'_o(f')\circ k_o(f)`$. Write $`\omega^{(3)}_{a(o),b(o)}(x,r,g)`$ for the [triple Weil operator](../definitions/grh_triple_weil.md) on $`\mathcal S(D)`$, and let $`\star_\otimes\colon Y\to\mathcal S(D)`$ be the [arrow tensor map](../definitions/grh_arrow_tensor.md), the linear map induced by the [arrow product](../definitions/grh_arrow_product.md) $`\star`$ on the two finite parts. For every $`u\in\mathcal F(D)`$ and every complex-linear functional $`t\colon W_X\to\mathbb C`$, there exists a complex-linear functional $`t''\colon W_{X_0}\to\mathbb C`$ such that for every $`o\in O`$, $`y\in Y`$, $`\phi\in\mathcal A_S`$, and $`g\in G_U`$, in that order,
```math
\int_{G_S} F^{t}_{\phi}(x)
\left[\int_{G_T} \theta_D\!\left(\omega^{(3)}_{a(o),b(o)}(x,r,g)\,I_D(u,\star_\otimes(y))\right)\,d\mu_T(r)\right]d\mu_S(x)
=F^{t''}_{L_o(y)\phi}(g).
```

## Proof

Fix $`t`$. For $`o,\phi,g`$ and $`h\in\mathcal S(D)`$, consider the scalar function
```math
\Phi_{o,\phi,g}(x,r;h)=F^{t}_{\phi}(x)\,\theta_D\!\left(\omega^{(3)}_{a(o),b(o)}(x,r,g)h\right).
```
It is continuous in $`(x,r)`$. Indeed, [the automorphy of coefficients of algebraic forms](grh_is_automorphic_alg_form_coeff.md) gives continuity of $`x\mapsto F^{t}_{\phi}(x)`$. Applying [joint continuity of the determinant-twisted Weil representation of a unitary pair](grh_continuous_pair_weil.md) to the pair $`(T,S^-\oplus U)`$ with both determinant characters trivial shows that $`((r,k),h')\mapsto\omega_D(u(r,k))h'`$ is jointly continuous on $`G_T\times G_{S^-\oplus U}\times\mathcal S(D)`$, where $`u(r,k)`$ is the unitary element acting in standard adelic matrix coordinates by $`X\mapsto kXr^{-1}`$. For fixed $`g\in G_U`$ and $`h\in\mathcal S(D)`$, the sign change $`x\mapsto x^-`$ (the identity on underlying matrices) and the block-diagonal embedding $`(x^-,g)\mapsto\mathrm{diag}(x^-,g)\in G_{S^-\oplus U}`$ are continuous, so pulling back along $`(x,r)\mapsto((r,\mathrm{diag}(x^-,g)),h)`$ shows that $`(x,r)\mapsto\omega_D(u(r,\mathrm{diag}(x^-,g)))h`$ is continuous into $`\mathcal S(D)`$. By the [definition of the triple Weil operator](../definitions/grh_triple_weil.md), $`\omega^{(3)}_{a(o),b(o)}(x,r,g)h`$ multiplies this vector by a product of continuous determinant-character factors in $`x,r,g`$, so $`(x,r)\mapsto\omega^{(3)}_{a(o),b(o)}(x,r,g)h`$ is continuous into $`\mathcal S(D)`$. Composing with the bounded linear functional $`\theta_D`$ and multiplying by $`F^{t}_{\phi}(x)`$ yields continuity of $`(x,r)\mapsto\Phi_{o,\phi,g}(x,r;h)`$. The coefficient is left invariant under $`\Gamma_S`$, the rational subgroup of $`G_S`$, and [the rational left invariance of the triple Weil theta function](grh_theta_triple_weil_rat_mul.md) gives left invariance of the theta factor under $`\Gamma_S\times\Gamma_T`$. Since $`S`$ and $`T`$ are definite, [the cocompactness of the rational unitary subgroup for definite signs](grh_exists_is_compact_of_definite.md) and the cocompactness of products make this product subgroup cocompact. Both $`S`$ and $`T`$ are Hermitian spaces over the given CM field with finite index sets and chosen adelic frames. Thus [part 5 of Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) gives finite mass for the cutoff-weighted measures $`\mu_S`$ on $`G_S`$ and $`\mu_T`$ on $`G_T`$, and hence for their product. Thus the integrability of continuous functions invariant under a cocompact subgroup makes $`\Phi_{o,\phi,g}(\cdot,\cdot;h)`$ integrable for $`\mu_S\times\mu_T`$ for every $`h`$. The same continuity and invariance argument with one group variable fixed gives integrability of the theta kernel on each $`r`$-slice.

For each $`(x,r)`$, the map $`h\mapsto \Phi_{o,\phi,g}(x,r;h)`$ is bounded linear. Write $`\mu=\mu_S\times\mu_T`$. The adelic space $`\mathcal S(D)`$ is the vacuum model for the adelic Heisenberg structure of $`D`$, so it is complete in its $`L^1`$ norm by [part 1 of Completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md). The scalar integrability just proved defines a linear map $`P\colon\mathcal S(D)\to L^1(\mu;\mathbb C)`$ taking $`h`$ to the class of $`\Phi_{o,\phi,g}(\cdot,\cdot;h)`$. To check that its graph is closed, suppose $`h_n\to h`$ in $`\mathcal S(D)`$ and $`Ph_n\to q`$ in $`L^1(\mu;\mathbb C)`$. Along a subsequence the scalar evaluations converge to $`q`$ almost everywhere. At every $`(x,r)`$ they converge to $`\Phi_{o,\phi,g}(x,r;h)`$ by continuity in $`h`$, so $`q=Ph`$ in $`L^1`$. The closed graph theorem now gives boundedness of $`P`$, since its domain and codomain are Banach spaces. Composing $`P`$ with the bounded integration functional on $`L^1(\mu;\mathbb C)`$ gives the strong integral, whose value at $`h`$ is
```math
J_{o,\phi,g}(h)=\int_{G_S\times G_T}\Phi_{o,\phi,g}(x,r;h)\,d(\mu_S\times\mu_T)(x,r).
```
Let $`\mathcal H`$ be the space of complex-valued functions of $`(o,y,\phi,g)`$ in the domains of the statement, with the topology of pointwise convergence. Define $`M\colon\mathcal F(D)\to\mathcal H`$ by
```math
M(u)(o,y,\phi,g)=J_{o,\phi,g}(I_D(u,\star_\otimes(y))).
```
This is continuous and linear because each coordinate is a composition of bounded linear maps in $`u`$. The image $`R`$ of the linear map
```math
W_{X_0}^*\longrightarrow\mathcal H,\qquad
\lambda\longmapsto\big[(o,y,\phi,g)\longmapsto F^{\lambda}_{L_o(y)\phi}(g)\big]
```
is finite dimensional because $`I_{X_0,\kappa}`$ is finite. A finite-dimensional subspace of a Hausdorff complex topological vector space is closed. Consequently $`M^{-1}(R)`$ is a closed linear subspace of $`\mathcal F(D)`$.

We show that it contains every polynomial vector. For $`H=A,B,D`$, denote the vector produced by the [polynomial vector map](../definitions/grh_poly_vector.md) from a polynomial $`P`$ in the archimedean coordinates of $`H`$ by $`v_P^H`$. Its value is the Gaussian times $`P`$ evaluated on the holomorphic coordinates, which are conjugated at positive signs and unchanged at negative signs. The two variable injections into the coordinates of $`D`$ are
```math
(\tau,i,j)\longmapsto(\tau,(j,i)),\qquad
(\tau,k,i)\longmapsto(\tau,(k,i)),
```
where $`i\in X'`$, $`j\in X`$, and $`k\in X_0`$, with $`X`$ and $`X_0`$ the two summands of $`X\sqcup X_0`$. Write $`P^{\mathrm L}`$ and $`Q^{\mathrm R}`$ for the renamed polynomials from $`A`$ and $`B`$. The images of the injections partition the variables of $`D`$. Every monomial in those variables splits into a product of a monomial in each block, with its scalar coefficient absorbed in the first factor. Thus every polynomial is a finite sum of products $`P^{\mathrm L}Q^{\mathrm R}`$, the span assertion of the product of renaming ranges for a cover of the variables in this case. By linearity it suffices to treat $`u=v_{P^{\mathrm L}Q^{\mathrm R}}^D`$.

For $`f\in\mathcal W_f(A)`$ and $`f'\in\mathcal W_f(B)`$, we have
```math
I_D(v_{P^{\mathrm L}Q^{\mathrm R}}^D,\star_\otimes(f\otimes f'))
=I_A(v_P^A,f)\star I_B(v_Q^B,f').
```
To see this, let $`D_-=\mathrm{Hom}(T,S^-)`$. By definition, the arrow product first transports the $`A`$ vector to $`\mathcal S(D_-)`$ by the [adelic coordinate flip](../definitions/grh_flip_coords.md) and then takes the [box product](../definitions/grh_box_prod.md) $`\boxtimes`$ with the $`B`$ vector. By [the intertwining of the integrated Heisenberg actions by semilinear transport](grh_std_map_integrated.md), the transport of $`I_A(v_P^A,f)`$ is the integrated action of the transported Fock vector on the transported $`f`$. By [the archimedean coordinate flip on polynomial Fock vectors](grh_real_map_flip_coords_poly_vector.md), that Fock vector is obtained by transposing the polynomial indices $`(\tau,i,j)`$ to $`(\tau,j,i)`$. In the [signed transposition](../definitions/grh_flip_poly.md) $`\mathrm{sw}_{\eta_-,\eta_+}`$ the sign functions $`\eta_-`$ on $`X`$ and $`\eta_+`$ on $`X'`$ are constantly $`-1`$ and $`+1`$, respectively, so the substitution multiplier is $`+1`$. The conjugation in the real coordinate transport takes the positive-sign holomorphic coordinate of $`A`$ to the negative-sign holomorphic coordinate of $`D_-`$. Now [the compatibility of the box product with integrated Heisenberg actions](grh_box_prod_integrated.md) moves the two integrated actions to the single integrated action of the external product of their Fock vectors. By [the external product of polynomial Fock vectors](grh_real_box_prod_poly_vector.md), this external product is $`v_{P^{\mathrm L}Q^{\mathrm R}}^D`$: the two Gaussians multiply to the Gaussian on the sum, and the polynomials occupy the two injected variable blocks. The product of the transported $`f`$ with $`f'`$ on the adelic side is $`\star_\otimes(f\otimes f')`$ by definition. This proves the identity.

For the two edges, define kernels
```math
\begin{aligned}
K_{1,o}(x,r;P,f)&=\theta_A\!\left(\omega_{\mathbf a_o}(x,r)\,I_A(v_P^A,f)\right),\\
K_{2,o}(r,g;Q,f')&=\theta_B\!\left(\omega_{\mathbf b_o}(r,g)\,I_B(v_Q^B,f')\right).
\end{aligned}
```
Here $`\omega_{\mathbf a_o}`$ and $`\omega_{\mathbf b_o}`$ are the [determinant-twisted Weil representations](../definitions/grh_twisted_pair_weil.md) for the rank twists $`\mathbf a_o`$ of $`a(o)`$ and $`\mathbf b_o`$ of $`b(o)`$. By [the factorization of the theta functional on the arrow product](grh_theta_arrow_product.md), there is a single nonzero scalar $`z`$ for $`S,T,U`$ such that the theta value on an arrow product is $`z`$ times the product of the two edge theta values. Apply [the equivariance of the arrow product for rank-twisted Weil operators](grh_arrow_product_twisted_pair_weil.md) to the two integrated edge vectors in the preceding identity, and then apply this factorization. The triple theta kernel for $`u=v_{P^{\mathrm L}Q^{\mathrm R}}^D`$ and $`y=f\otimes f'`$ is therefore
```math
z\,K_{1,o}(x,r;P,f)K_{2,o}(r,g;Q,f')
=K_{1,o}(x,r;P,f)K_{2,o}(r,g;zQ,f').
```
The last equality uses complex linearity of the polynomial vector map, the integrated action in its Fock argument, the Weil operator, and the theta functional.

The first theta-lift hypothesis, applied to $`(P,t)`$, gives one functional $`t'`$ on $`W_{X'}`$ such that for all $`o,f,\phi,r`$,
```math
\int_{G_S} K_{1,o}(x,r;P,f)F^{t}_{\phi}(x)\,d\mu_S(x)
=F^{t'}_{k_o(f)\phi}(r).
```
The second hypothesis, applied to $`(zQ,t')`$, gives one functional $`t''`$ on $`W_{X_0}`$ such that for all $`o,f',\psi,g`$,
```math
\int_{G_T} K_{2,o}(r,g;zQ,f')F^{t'}_{\psi}(r)\,d\mu_T(r)
=F^{t''}_{k'_o(f')\psi}(g).
```
For a pure tensor, Fubini in the order with $`x`$ integrated first is justified by the product integrability proved above. Factor the second kernel out of the $`x`$ integral and use the first lift identity. The resulting $`r`$ integral is the left side of the second lift identity with $`\psi=k_o(f)\phi`$. Its value is $`F^{t''}_{k'_o(f')k_o(f)\phi}(g)`$, which equals $`F^{t''}_{L_o(f\otimes f')\phi}(g)`$. Both lift hypotheses choose the output functional before the family index and all evaluation variables. The resulting $`t''`$ therefore works for every pure tensor and all $`o,\phi,g`$. Both sides are linear in $`y`$, so the same functional works for every $`y\in Y`$. This proves membership in $`M^{-1}(R)`$ for the polynomial products and hence for all polynomial vectors.

By [the density of polynomial–Gaussian vectors](grh_dense_range_poly_vector.md), those vectors are dense in $`\mathcal F(D)`$. Closedness of $`M^{-1}(R)`$ now gives $`M(u)\in R`$ for every $`u`$, yielding one functional $`t''`$ that represents all its coordinates. Finally, Fubini writes the product integral with $`r`$ integrated first, and linearity of the integral moves $`F^{t}_{\phi}(x)`$ outside the inner integral. This is the iterated integral in the statement.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/DoubleLiftValue.lean#L27-L53)

```lean
/-- Let k, k' be families of theta lifts X → X' → X₀. For fixed u and t, some t'' works for all o,
y, φ, g: integrating coefficient t of φ against the theta kernel of `integrated _ u (arrowTensor y)`
over [U(X)] × [U(X')] gives coefficient t'' of the double lift. -/
lemma integral_theta_eq_lift₂ {κ e e' e'' O k k'} {a b : O → _} (hk :
  IsThetaLift κ e e' (rankTwist <| a ·) k) (hk' : IsThetaLift κ _ e'' (rankTwist <| b ·) k') u t :
  let L o := TensorProduct.lift (.flip (.compl₁₂ (.llcomp ..) (k' o) (k o))); ∃ t'', ∀ o y φ g, ∫ x,
    algFormCoeff 1 t φ x * ∫ r, θ _ (tripleWeil (V'' := stdSpace E X₀) (a o) (b o) (x, r,
    g) (integrated _ u (arrowTensor y))) ∂(stdSpace E X').quotMeasure ∂(stdSpace E X).quotMeasure =
    algFormCoeff 1 t'' (L o y φ) g := by
  intro L; choose z _ hz using theta_arrowProduct (stdSpace E X) (stdSpace E X') (stdSpace E X₀)
  let F o (φ : AlgForm X κ e) g x := algFormCoeff 1 t φ (.fst x) • θ ((stdSpace E X').hom
    (flipSum (stdSpace ..) (stdSpace E X₀))) ∘L tripleWeil (a o) (b o) (x.1, x.2, g)
  have i {o φ g} f : Integrable (F o φ g · f) (.prod (stdSpace ..).quotMeasure
    (stdSpace ..).quotMeasure) := ((stdSpace ..).isAutomorphic_algFormCoeff φ).rec fun _ _ _ ↦
    integrable_of_cocompact (cocompact_prod (stdSpace ..).exists_isCompact_of_definite (stdSpace
    ..).exists_isCompact_of_definite) (by simp [F, tripleWeil, -circleChar_inv_apply]; fun_prop)
    (by simp_all [F, ↓theta_tripleWeil_rat_mul])
  refine (isClosed_property denseRange_polyVector ((IsLinearMap.mk' (R := ℂ) (algFormCoeff 1 ·
    <| L · · ·) ⟨by tauto, by tauto⟩).range.closed_of_finiteDimensional.preimage_of_continuous (f :=
    fun u o y φ g ↦ strongIntegral (.prod (stdSpace ..).quotMeasure (stdSpace ..).quotMeasure)
    (F o φ g) (integrated _ u (arrowTensor y)))) (fun P ↦ Submodule.mul_induction_on
    (mem_rename_range_mul (.map (·) (.map .inl (·) ∘ .swap)) (.map (·) (.map
    .inr (·))) (by simp) P) (fun _ ⟨P, p⟩ _ ⟨Q, q⟩ ↦ (hk P t).rec fun t' G ↦ (hk' (z • Q) t').imp
    fun _ H ↦ ?_) fun _ _ h ↦ by simpa using! add_mem h) u).imp fun _ h ↦ by
    simpa [funext_iff, ← integral_const_mul, strongIntegral_apply, integral_prod, i] using! h.symm
  ext o y; simp; induction y <;> try simp [*]
  simp [↓strongIntegral_apply, ↓integral_prod_symm, i, L, -θ_apply, ← H, ← G, ← integral_const_mul]
  congr!; rw [mul_rotate', mul_rotate, mul_rotate', mul_assoc, ← hz, arrowProduct_twistedPairWeil]
  simp [← p, ← q, arrowProduct, flipPoly, pairSign, MvPolynomial.rename_eq_aeval,
    MvPolynomial.bind₁_bind₁]; rfl
```
