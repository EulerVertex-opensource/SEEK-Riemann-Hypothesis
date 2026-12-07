---
type: lemma
title: "Block restriction of an algebraic form coefficient and its adelic period"
status: draft
source:
  kind: note
depends_on: [grh_integral_eq_class_integral_of_is_level, grh_is_automorphic_alg_form_coeff, grh_schur_map]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_space_2, grh_space_is_std, grh_spans_branching_maps, grh_alg_form, grh_conj_weyl_rep, grh_alg_form_coeff, grh_space_quot_measure, grh_class_integral, grh_std_space_2, grh_conj_weyl_matrix, grh_weyl_rep, grh_block_scalar, grh_weyl_index, grh_std_level_index, grh_is_level_2, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_algFormCoeff_blockEmb"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "151-172"
  statement_hash: "d062c98c4d27"
  proof_hash: "b0ea13b3a6c7"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and write $`P`$ for its set of infinite places. Let $`I`$ and $`X`$ be finite index sets. Fix $`\kappa,\kappa_0:P\to(\mathbb N\to\mathbb N)`$ and $`e,e_0:P\to\mathbb Z`$. For a finite index set $`Y`$, write $`W_{Y,\lambda}=\mathbb C^{I_{Y,\lambda}}`$, where $`I_{Y,\lambda}`$ is the [index set of families of chosen standard fillings](../definitions/grh_weyl_index.md): the indices are families of the chosen standard tableau fillings, one at each place, with rows indexed by $`Y`$, heights below $`|Y|`$, and multiplicities prescribed by $`\lambda`$.

For a sign vector $`r:Y\to\mathbb Z^\times`$, let $`G_\infty(Y,r)=\prod_{w\in P}U(\mathrm{diag}r)(\mathbb C)`$, let $`G_f(Y)`$ be the unitary group of the identity form over the finite adeles of $`E`$, and put $`G(Y,r)=G_\infty(Y,r)\times G_f(Y)`$. Write $`\overline\rho^{\,Y,r}_{\lambda,d}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) on $`W_{Y,\lambda}`$. It acts by the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) $`\rho^{Y}_{\lambda,d}`$, given by the Schur matrix, evaluated at the entrywise complex conjugates of the archimedean matrices, with determinant exponents $`d(w)`$.

Fix $`s:I\to\mathbb Z^\times`$ and a space $`V\in\mathrm{Space}(E,I,s)`$ that is [standard](../definitions/grh_space_is_std.md). Thus the signs are all $`1`$ and the adelic point of $`V`$ is the identity. Let $`\sigma:I\sqcup\{*\}\simeq X`$ be a bijection for which the constant sign vector $`1`$ on $`X`$ pulls back to $`s\sqcup 1`$. Set $`W_0=W_{I,\kappa_0}`$ and $`W=W_{X,\kappa}`$. Fix a complex matrix $`A`$ with rows indexed by $`I_{I,\kappa_0}`$ and columns indexed by $`I_{X,\kappa}`$. Assume that $`A`$ [spans the branching maps](../definitions/grh_spans_branching_maps.md) for the constant family $`\sigma`$ and twists $`e_0,e`$. This means that every matrix $`T`$ of the same shape satisfying

```math
T\,\rho^{X}_{\kappa,e}(b_\sigma(g))
=\rho^{I}_{\kappa_0,e_0}(g)\,T
\quad\text{for every }g\in\prod_{w\in P}U(I)(\mathbb C)
```

is a complex scalar multiple of $`A`$. Here $`U(I)(\mathbb C)`$ is the unitary group of the identity matrix indexed by $`I`$, and $`b_\sigma(g)`$ is the tuple of matrices $`\mathrm{diag}(g_w,1)`$ relabelled by $`\sigma`$.

For every complex-linear functional $`t:W\to\mathbb C`$ and every $`c\in W_0`$, let $`j:G(I,s)\times G(\{*\},1)\to G(X,1)`$ be the block-diagonal homomorphism relabelled by $`\sigma`$. There is a scalar $`C\in\mathbb C`$ such that the following holds for every $`\psi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(X)`$, the space of [algebraic forms](../definitions/grh_alg_form.md) of weight $`(\kappa,e)`$, every $`\Phi:G(I,s)\to\mathbb C`$, every $`u\in G_f(\{*\})`$, every family of complex-linear functionals $`L_g:W_0\to\mathbb C`$ indexed by $`g\in G_f(I)`$, and every open subgroup $`K\le K_0`$, where $`K_0=G_f(I)\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ is the [standard lattice stabilizer](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Suppose that $`\Phi`$ is continuous, is left invariant under the rational subgroup $`\Gamma(V)`$, and is right invariant under some open subgroup of $`G_f(I)`$ acting through the finite factor. Suppose also that $`\Phi(x,g)=L_g(\overline\rho^{\,I,s}_{\kappa_0,e_0}(x)c)`$ for every $`x\in G_\infty(I,s)`$ and every $`g\in G_f(I)`$. Then

```math
\int_{h\in G(I,s)}\Phi(h)\,F^{t}_{\psi}\bigl(j(h,(1,u))\bigr)\,d\mu_V(h)
=\frac{C}{[K_0:K]}\int_{\Gamma_f\backslash G_f(I)}L_g\!\left(A\,\psi\bigl(j((1,g),(1,u))_f\bigr)\right)dg_K.
```

Here $`\psi:G_f(X)\to W`$ denotes the underlying function of the algebraic form, with open right stabilizer and rational covariance under the standard weight representation. The [coefficient](../definitions/grh_alg_form_coeff.md) is $`F^{t}_{\psi}(a)=t(\overline\rho^{\,X,1}_{\kappa,e}(a_\infty^{-1})\psi(a_f))`$. The measure $`\mu_V`$ is the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G(I,s)`$ that computes integrals on $`\Gamma(V)\backslash G(I,s)`$. The subgroup $`\Gamma_f`$ is the finite adelic image of the rational unitary group of the standard space on $`I`$. For a function $`f`$ on $`G_f(I)`$, the [class integral](../definitions/grh_class_integral.md) $`\int_{\Gamma_f\backslash G_f(I)}f(g)\,dg_K`$ uses $`H=K\cap\mathrm{Stab}_R(f)`$, with $`\mathrm{Stab}_R`$ the right stabilizer, and divides the class sum at $`H`$ by $`[K:H]`$. The class sum over $`\Gamma_f\backslash G_f(I)/H`$ uses chosen representatives $`g`$ and weights $`f(g)`$ by the reciprocal of the natural cardinality of $`\Gamma_f\cap gHg^{-1}`$. These operations use the conventions that a sum with infinite support is zero, that an infinite cardinality or relative index is encoded by zero, and that the inverse of zero is zero.

## Proof

By the reduction of statements about [standard spaces](../definitions/grh_space_is_std.md) to the standard space itself, it suffices to take $`s=1`$ and $`V`$ the [standard pointed definite space](../definitions/grh_std_space_2.md) on $`I`$. Write $`D=G_\infty(I,1)`$ and let $`d\nu`$ be its Haar measure. The group $`D`$ is compact because it is a finite product of complex unitary groups of identity forms. At the infinite places the restriction of $`j`$ to the first factor, with all other components set to the identity, is $`b_\sigma`$. This follows from the definition of the block embedding, which composes the block sum with relabelling, and from the formula for the archimedean entries.

Let $`S(x)`$ be the matrix of $`\overline\rho^{\,I,1}_{\kappa_0,e_0}(x)`$ and let $`R(x)`$ be the matrix of $`\overline\rho^{\,X,1}_{\kappa,e}(b_\sigma(x))`$, for $`x\in D`$. Put $`M=ct`$, the matrix of $`v\mapsto t(v)c`$ from $`W`$ to $`W_0`$. Both matrix representations are continuous. Indeed, for each row index set $`Y\in\{I,X\}`$ and weight $`\lambda\in\{\kappa_0,\kappa\}`$, let $`R_Y=\mathbb C[T_{w,a,b}:w\in P,\,a,b\in Y]`$ be the polynomial ring in independent indeterminates and let $`Z_Y=(Z_{Y,w})_{w\in P}`$ be the family of square matrices over $`R_Y`$ with $`(Z_{Y,w})_{a,b}=T_{w,a,b}`$. For a tuple $`g=(g_w)_{w\in P}`$ of complex matrices with rows and columns indexed by $`Y`$, applying [base change of Schur matrices](grh_schur_map.md) to $`Z_Y`$ and the evaluation homomorphism $`\mathrm{ev}_g\colon R_Y\to\mathbb C`$ sending $`T_{w,a,b}`$ to $`(g_w)_{a,b}`$—whose size hypotheses hold automatically because the source and target row sets are both $`Y`$ at every $`w\in P`$, leaving the intervening height range empty—shows that each entry of $`S_\lambda^{\mathbb C}(g)`$ is the evaluation at $`g`$ of a fixed polynomial in $`R_Y`$, hence is continuous in $`g`$. Entrywise conjugation and block embedding are continuous, and integer powers of determinants are continuous on the general linear groups because the determinants lie in $`\mathbb C^\times`$, so $`S`$ and $`R`$ are continuous. Thus $`x\mapsto S(x)MR(x^{-1})`$ is continuous. Apply Haar averaging to produce an intertwining matrix with $`\nu,S,R,M`$ to obtain a matrix $`B`$ such that $`BR(y)=S(y)B`$ for every $`y\in D`$, and such that every complex-linear functional $`\ell`$ on the space of these rectangular matrices satisfies

```math
\int_D \ell\bigl(S(x)MR(x^{-1})\bigr)\,d\nu(x)=\ell(B).
```

For any tuple $`g`$ of complex unitary matrices indexed by $`I`$, the tuple $`\bar g`$ is again unitary, since conjugating $`g_w^*g_w=1`$ gives $`(\bar g_w)^*\bar g_w=1`$ at each place. Take $`y=\bar g`$ in $`BR(y)=S(y)B`$. By the definition of the [matrix](../definitions/grh_conj_weyl_matrix.md) of $`\overline\rho_{\kappa,e}`$ in the Weyl basis, $`S(\bar g)=\rho^{I}_{\kappa_0,e_0}(g)`$. Conjugation commutes with block sum with the identity and with relabelling by $`\sigma`$, so $`R(\bar g)=\rho^{X}_{\kappa,e}(b_\sigma(g))`$. The tuple $`b_\sigma(g)`$ is therefore the block tuple required in the definition of spanning the branching maps. The spanning hypothesis gives $`B=CA`$ for some $`C\in\mathbb C`$. This chooses $`C`$ before $`\psi,\Phi,u,L,K`$ are given.

Fix these data with the stated hypotheses. Put $`Q=F^{t}_{\psi}`$ and $`F(h)=\Phi(h)Q(j(h,(1,u)))`$. By [automorphy of coefficients of algebraic forms](grh_is_automorphic_alg_form_coeff.md), $`Q`$ is automorphic for the standard space on $`X`$. The function $`h\mapsto Q(j(h,(1,u)))`$ is continuous by continuity of $`Q`$ and of $`j`$, the latter following from the block embedding being a closed embedding. If $`\gamma\in\Gamma(V)`$, then $`j(\gamma,1)`$ belongs to the standard rational subgroup on $`X`$ by the membership criterion for block embeddings of rational elements. The equality $`j(\gamma h,(1,u))=j(\gamma,1)j(h,(1,u))`$ and rational left invariance of $`Q`$ give left invariance of the restricted coefficient.

Choose an open subgroup $`H'`$ of $`G_f(X)`$ under which $`Q`$ is right invariant. For $`k\in G_f(I)`$ define $`\iota_f(k)=j((1,k),(1,1))_f`$. The archimedean component of this block element is the identity, and $`\iota_f`$ is a continuous homomorphism by composition with the inclusion of the finite factor and the projection to the finite factor. Hence $`H=\iota_f^{-1}(H')`$ is an open subgroup. For every $`k\in H`$,

```math
j(h(1,k),(1,u))=j(h,(1,u))j((1,k),(1,1)).
```

Right invariance of $`Q`$ under $`H'`$ now proves right invariance of the restricted coefficient under $`H`$. Thus the restricted coefficient is automorphic, and since products of automorphic functions are automorphic, $`F`$ is automorphic. Applying [adelic quotient integration as a finite-adelic class integral](grh_integral_eq_class_integral_of_is_level.md) to the specified $`K`$ gives

```math
\int_{G(I,1)} F\,d\mu_V
=[K_0:K]^{-1}\int_{\Gamma_f\backslash G_f(I)}\left(\int_D F(x,g)\,d\nu(x)\right)dg_K.
```

In this application the rational subgroup is the finite-adelic image of the rational unitary group $`\Gamma_f`$, and the [standard level index](../definitions/grh_std_level_index.md) $`[K_0:K\cap K_0]`$ is $`[K_0:K]`$ because $`K\le K_0`$. The index is finite because the cosets of the open subgroup $`K`$ cover the compact group $`K_0`$.

For each $`g\in G_f(I)`$ put $`v_g=\psi(j((1,g),(1,u))_f)`$. In $`j((x,g),(1,u))`$ the finite component is the one used in $`v_g`$, and the infinite component is $`b_\sigma(x)`$. The formulas for $`\Phi`$ and $`Q`$ therefore give

```math
F(x,g)=L_g(S(x)c)\,t(R(x^{-1})v_g)
=\ell_g\bigl(S(x)MR(x^{-1})\bigr),
\qquad \ell_g(T)=L_g(Tv_g).
```

Indeed, $`MR(x^{-1})v_g=t(R(x^{-1})v_g)c`$, so the second equality follows by linearity of $`L_g`$. The map $`\ell_g`$ is a complex-linear functional on rectangular matrices. The identity for the mean therefore yields $`\int_D F(x,g)\,d\nu(x)=\ell_g(B)=C L_g(Av_g)`$ for every $`g`$. Put $`f(g)=L_g(Av_g)`$ for $`g\in G_f(I)`$, so substituting this pointwise equality gives $`\int_{\Gamma_f\backslash G_f(I)} Cf(g)\,dg_K`$. We verify that $`\int_{\Gamma_f\backslash G_f(I)} Cf(g)\,dg_K = C\int_{\Gamma_f\backslash G_f(I)} f(g)\,dg_K`$. If $`C=0`$, then $`Cf`$ is identically zero, so every weighted summand in its class sum vanishes and the finite-support sum is $`0`$, whence both sides are $`0`$. If $`C\neq 0`$, then for every $`k\in G_f(I)`$ the condition $`Cf(gk)=Cf(g)`$ for all $`g`$ is equivalent to $`f(gk)=f(g)`$ for all $`g`$, so $`\mathrm{Stab}_R(Cf)=\mathrm{Stab}_R(f)`$. Consequently, both [class integrals](../definitions/grh_class_integral.md) use the same subgroup $`H_f=K\cap\mathrm{Stab}_R(f)`$, the same index factor $`[K:H_f]^{-1}`$, the same fixed representatives $`g_c`$ of the double cosets $`c\in\Gamma_f\backslash G_f(I)/H_f`$, and the same stabilizer weights $`(\#(\Gamma_f\cap g_c H_f g_c^{-1}))^{-1}`$. Each weighted summand for $`Cf`$ is $`C`$ times the corresponding weighted summand for $`f`$; since $`C\neq 0`$, the set of double cosets with nonzero weighted summand is the same for both functions. Hence the finite-support sum scales by $`C`$—by distributivity when the support is finite, and trivially when the support is infinite since both sums are $`0`$ by convention—and multiplying by $`[K:H_f]^{-1}`$ factors out $`C`$. Combining this with $`[K_0:K]^{-1}`$ gives the asserted formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L151-L172)

```lean
/-- Let V be standard and A satisfy `SpansBranchingMaps`. For t, c there is C such that, for smooth
ψ, automorphic Φ(x,g) = L_g(x·c) and open K ≤ K₀, ∫ Φ(h) ψ_t(diag(h,u)) dh is C/[K₀:K] times
the integral, for vol K = 1, of L_h(Aψ(diag(h,u))). -/
lemma integral_algFormCoeff_blockEmb {κ e κ₀ e₀ s} (V : Space E ι'' s) [i : V.IsStd] {σ} hσ {A}
  (hA : SpansBranchingMaps (fun _ ↦ σ) e₀ e A) t c : let j := G.blockEmb (s₂ := 1) (e := σ) hσ; ∃ C,
    ∀ (ψ : AlgForm X κ e) Φ u (L : _ → _ →ₗ[ℂ] ℂ) K [IsLevel K], V.IsAutomorphic Φ → (∀ x g, Φ (x,
    g) = L g (conjWeylRep κ₀ e₀ x c)) → ∫ h, Φ h * algFormCoeff 1 t ψ (j (h, 1, u)) ∂V.quotMeasure =
    C / K.relIndex (Kf ..) * classIntegral (stdSpace ..).embFin.range K fun h ↦
    L h (A *ᵥ ψ.1 (j ((1, h), 1, u)).2) := by
  induction i; intro j
  have ⟨B, hB, hI⟩ := exists_intertwining_mean volume (conjWeylMatrix κ₀ e₀)
    ((conjWeylMatrix κ e).comp (.comp (.fst ..)
    (j.comp (.prod (.inl ..) 1)))) (t.smulRight c).toMatrix' (by simp [weylRep]; fun_prop)
  peel hA B fun g hg ↦ ⟨_, by simp [← Matrix.ext_iff, ← G.mat_fst, j, G.blockEmb,
    PolyRep.blockScalar, reindex_equiv σ]; simp, (hB fun w ↦ ⟨(g
    w).map (starRingEnd _), by simpa [U] using! congr($(hg w)ᵀᴴ)⟩).trans (by simp; congr; bound)⟩
  introv h0 hΦ H
  rw [integral_eq_classIntegral_of_isLevel
    (hΦ.map₂ (have ⟨a, r, K', l⟩ := (stdSpace ..).isAutomorphic_algFormCoeff ψ
    ⟨by fun_prop, fun γ h g ↦ .trans (by simp [← map_mul]) (r (j (γ, 1)) (by simpa [j])
      _), K'.comap ((U.block σ).comp (.inl ..)) (by fun_prop : Continuous (j ⟨⟨1, ·⟩, 1⟩ |>.2)),
      fun k hk g ↦ .trans (by erw [← (Prod.mk.inj j.map_one).1, ← j.map_mul _ (k, 1)]; simp)
      (l _ hk _)⟩) (· * ·)) h0, eq_comm, div_eq_inv_mul, mul_assoc, ← classIntegral_const_mul]
  congr!
  simpa [*, mul_comm] using! (hI (L _ ∘ₗ Matrix.toLin'.1.flip _)).symm
```
