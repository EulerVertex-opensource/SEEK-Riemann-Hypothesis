---
type: lemma
title: "The determinant of an attached Galois representation is the avatar of an algebraic Hecke character"
status: draft
source:
  kind: note
depends_on: [grh_std_space_weight_rep_apply, grh_schur_smul, grh_tendsto_charpoly_coeff, grh_tendsto_most_frobenii_at, grh_eventually_avatar_frob, grh_eventually_most_frobenii, grh_hecke_split_dual, grh_std_space_emb_fin, grh_coeff_hecke_poly, grh_dense_of_most_frobenii]
uses_definitions: [lib_algebraic_hecke_character, grh_cm_type_2, grh_the_prime, grh_padic_iso, grh_attached, grh_std_space_2, grh_has_hecke_poly_at, grh_avatar, grh_u_of, grh_weyl_rep, grh_weyl_index, grh_most_frobenii, grh_most_frobenii_at, grh_right_regular]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Attached.exists_det_eq_avatar"
  module: "Lib.GaloisRep.Main.AttachedDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDeterminant.lean"
  lines: "241-276"
  statement_hash: "f9fc20bcaecd"
  proof_hash: "c68c2647c8af"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding into a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. For each infinite place $`\tau`$ of $`E`$, fix a complex embedding $`\Phi_\tau`$ inducing $`\tau`$. Write $`\bar{\quad}`$ for the CM involution, and let $`n`$ be a finite matrix index set of cardinality $`N`$. Let $`\kappa=(\kappa_1,\kappa_2)`$, where $`\kappa_1(\tau)\colon\mathbb N\to\mathbb N`$ and $`\kappa_2(\tau)\in\mathbb Z`$ for each $`\tau`$. Fix a prime $`\ell\in\mathbb N`$ and a [ring isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$.

Let $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$, with $`*`$ denoting conjugate transpose. Let $`W_\kappa`$ be the space of complex coordinate vectors indexed by $`I_{n,\kappa_1}`$, the [families of chosen standard tableaux](../definitions/grh_weyl_index.md) for the column multiplicities $`\kappa_1`$. Let $`f\colon G_f\to W_\kappa`$ be a form of weight $`\kappa`$ on the [standard definite unitary space](../definitions/grh_std_space_2.md) $`I_n`$. Thus its right stabilizer is open, and $`f(\gamma g)=\rho_\kappa(\gamma)f(g)`$ for rational unitary matrices $`\gamma`$, embedded diagonally at the finite places. The action $`\rho_\kappa`$ is the Weyl action with determinant exponents $`\kappa_2(\tau)`$, evaluated at the family of matrices $`\Phi_\tau(\bar\gamma)`$.

For a finite place $`w`$, let $`q_w`$ be its residue-field cardinality, let $`E_w`$ be its completion, and let $`v_w`$ be its multiplicative valuation. Write $`{\rm exp}(-1)`$ for the value of a uniformizer in the multiplicatively written value group. If $`\bar w\ne w`$, write $`\iota_w\colon\mathrm{GL}_n(E_w)\to G_f`$ for the split-place homomorphism. It places a matrix at $`w`$, its conjugate inverse transpose at $`\bar w`$, and the identity elsewhere. Write $`R(h)f(g)=f(gh)`$ for right translation, and $`[x]_w`$ for the finite idele with component $`x`$ at $`w`$ and $`1`$ elsewhere. At such a split place, $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`Q`$ at $`w`$ if $`f`$ is fixed by $`\iota_w(\mathrm{GL}_n(\mathcal O_w))`$, where $`\mathcal O_w`$ is the ring of integers of $`E_w`$, and there are scalars $`(t_j)_{j\in\mathbb N}`$ such that the split Hecke operator $`T_{w,j}`$ satisfies $`T_{w,j}f=t_j f`$ for every $`j\in\mathbb N`$ and

```math
Q(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom j2}t_j X^{N-j}.
```

Let $`P`$ assign a polynomial $`P_w\in\mathbb C[X]`$ to each finite place $`w`$. Assume that $`f\ne0`$ and that outside a finite set, every finite place $`w`$ for which $`q_w`$ is prime satisfies $`\bar w\ne w`$ and $`f`$ has Hecke polynomial $`P_w`$ at $`w`$; that is, $`f`$ is an eigenform for the Hecke polynomials $`P`$.

Let $`r\colon\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ be a group homomorphism and assume that $`r`$ is [attached](../definitions/grh_attached.md) to $`P`$ with the identity map on the Galois group. In this case the attachment hypothesis requires continuity of $`r`$, nondegeneracy of the trace pairing on the $`\overline{\mathbb Q}_\ell`$-linear span of its image, and the following approximation property. For every real $`\eta>0`$, eventually on the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$, a datum $`y=(w,A,s)`$ satisfies, for every $`i\in\mathbb N`$,

```math
\left|[X^i]\det(XI_n-r(s))-\iota_\ell([X^i]P_w)\right|_\ell\le\eta.
```

Here a datum consists of a finite place $`w`$ of prime norm, a valuation subring $`A`$ of $`\Omega`$ above $`w`$, and a lift $`s`$ of geometric Frobenius at $`A`$. A property holds eventually on $`\mathcal F_E`$ if every nonempty open subset of $`\mathrm{Gal}(\Omega/E)`$ contains a nonempty open subset $`O`$ such that, outside a finite set of $`w`$, every datum at $`w`$ with $`s\in O`$ has the property. The open-map condition in the attachment holds for the identity map used here.

Then there exists an [algebraic Hecke character](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md) $`\theta=(\theta_f,m)\in\mathrm{Hecke}^{\mathrm{alg}}(E)`$. In this convention, $`\theta_f\colon\mathbb A_{E,f}^{\times}\to\mathbb C^\times`$ has open kernel and takes the value $`\prod_\sigma\sigma(a)^{-m(\sigma)}`$ at the principal finite idele of $`a\in E^\times`$. Its infinity type satisfies, for every complex embedding $`\sigma\colon E\hookrightarrow\mathbb C`$, with $`\tau_\sigma`$ the place induced by $`\sigma`$,

```math
m(\sigma)=\begin{cases}1&\sigma=\Phi_{\tau_\sigma},\\-1&\sigma\ne\Phi_{\tau_\sigma}\end{cases}\left(N\kappa_2(\tau_\sigma)+\sum_{0\le i< N} i\,\kappa_1(\tau_\sigma)(i)\right)-\binom N2.
```

For every finite place $`w`$ with $`\bar w\ne w`$ and every $`x\in E_w^\times`$, both of the following implications hold.

- If $`v_w(x)=1`$, then for every $`c\in\mathbb C`$ such that $`R(\iota_w(xI_n))f=cf`$, one has $`\theta_f([x]_w)=c`$.
- If $`v_w(x)={\rm exp}(-1)`$, then for every $`Q\in\mathbb C[X]`$ such that $`f`$ has Hecke polynomial $`Q`$ at $`w`$, one has $`\theta_f([x]_w)=(-1)^N Q(0)`$.

For every $`g\in\mathrm{Gal}(\Omega/E)`$, the determinant in $`\overline{\mathbb Q}_\ell`$ satisfies

```math
\det r(g)=\mathrm{av}(\theta)(g),
```

where $`\mathrm{av}(\theta)`$ is the continuous $`\ell`$-adic [avatar](../definitions/grh_avatar.md) of $`\theta`$ formed using $`\iota_\ell`$.

## Proof

Put $`B=\binom N2`$ and $`d_\tau=N\kappa_2(\tau)+\sum_{0\le i< N}i\,\kappa_1(\tau)(i)`$. Define $`z\colon\mathbb A_{E,f}^{\times}\to G_f`$ by $`z(a)=(a/\bar a)I_n`$. This is a homomorphism with central image because $`a/\bar a`$ has norm one under the involution. The map is continuous. The quotient map $`a\mapsto a/\bar a`$ is continuous, the scalar matrix entries depend continuously on this quotient, and the matrix map on $`G_f`$ is a topological embedding by the closed embedding of the unitary group into the matrix space for the form $`I_n`$.

Consider the set of pairs $`(a,c)\in\mathbb A_{E,f}^{\times}\times\mathbb C^\times`$ with $`R(z(a))f=cf`$. It is a subgroup since right translation is a representation, and the inverse of a translation having eigenvalue $`c`$ on $`f`$ has eigenvalue $`c^{-1}`$. On the kernel of the first projection, $`cf=f`$ implies $`c=1`$ since $`f\ne0`$. The group $`\mathbb C^\times`$ is divisible, since every nonzero complex number has a root of every positive integral degree. Apply the extension of a homomorphism to a divisible abelian group to the two projections and the trivial subgroup of $`\mathbb A_{E,f}^{\times}`$. It gives a character $`\chi\colon\mathbb A_{E,f}^{\times}\to\mathbb C^\times`$ with $`\chi(a)=c`$ whenever $`R(z(a))f=cf`$. This implication also holds with $`c`$ quantified over $`\mathbb C`$, since invertibility of $`R(z(a))`$ and $`f\ne0`$ force any such $`c`$ to be nonzero. In particular, $`\ker\chi`$ contains the inverse image under $`z`$ of the open right stabilizer of $`f`$. This inverse image is an open subgroup, so its cosets show that $`\ker\chi`$ is open.

For $`b\in E^\times`$, write $`p(b)`$ for its principal finite idele. The element $`z(p(b))`$ is the finite image of the rational unitary matrix $`\gamma=(b/\bar b)I_n`$ by [the description of the finite-adelic embedding for the standard space](grh_std_space_emb_fin.md). Since this matrix is central, right translation gives $`f(gz(p(b)))=f(z(p(b))g)=\rho_\kappa(\gamma)f(g)`$. By [the weight representation for the standard Hermitian space](grh_std_space_weight_rep_apply.md), the Weyl action at each $`\tau`$ uses the scalar matrix with scalar

```math
u_\tau=\frac{\overline{\Phi_\tau(b)}}{\Phi_\tau(b)}.
```

Here the compatibility of complex embeddings with CM conjugation identifies the CM involution with complex conjugation under the embedding. The determinant factor of the [Weyl representation](../definitions/grh_weyl_rep.md) $`\rho_{\kappa_1,\kappa_2}`$ contributes $`u_\tau^{N\kappa_2(\tau)}`$. Applying [the homogeneity of the Schur matrix under blockwise scaling](grh_schur_smul.md) to identity matrices of the same ranks, and then using that the Schur matrix of identity matrices is the identity, shows that the Schur factor contributes $`u_\tau^{\sum_{0\le i< N}i\kappa_1(\tau)(i)}`$. Consequently $`R(z(p(b)))`$ acts on $`f`$ by $`\prod_\tau u_\tau^{d_\tau}`$. The defining property of $`\chi`$ therefore gives

```math
\chi(p(b))=\prod_\tau\left(\frac{\Phi_\tau(b)}{|\Phi_\tau(b)|}\right)^{-2d_\tau},
```

using $`\overline{u}/u=(u/|u|)^{-2}`$ for nonzero complex $`u`$. Together with the open kernel this is precisely the condition that $`\chi`$ is a Hecke character of type $`\tau\mapsto 2d_\tau`$, as in the hypothesis of the [twist by the finite idele modulus](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md).

Define $`m`$ by the asserted formula. Each infinite place has the distinct embeddings $`\Phi_\tau`$ and $`\overline{\Phi_\tau}`$, so their assigned integers are $`d_\tau-B`$ and $`-d_\tau-B`$. Their difference is $`2d_\tau`$ and their sum is the constant $`k=-2B`$. Thus the twist by the finite idele modulus, applied to $`\chi`$, gives an algebraic Hecke character $`\theta=\chi^{\mathrm{alg}}`$ with infinity type $`m`$ and finite part $`\theta_f=\chi\,|\cdot|_f^{-B}`$, where $`|\cdot|_f`$ is the finite idele modulus. In particular, evaluating this twist at a local idele gives

```math
\theta_f([x]_w)=\chi([x]_w)\,(\sqrt{q_w})^{k\log v_w(x)},
```

where the logarithm here is the integer coordinate on the nonzero multiplicative value group. The factor is $`1`$ when $`v_w(x)=1`$ and $`q_w^B`$ when $`v_w(x)={\rm exp}(-1)`$.

At a split place $`w`$, the components of $`z([x]_w)`$ are $`xI_n`$ at $`w`$, $`\bar x^{-1}I_n`$ at $`\bar w`$, and the identity elsewhere, where the bar transports $`x`$ to $`E_{\bar w}`$. These are the components of $`\iota_w(xI_n)`$ by the definitions of $`[x]_w`$, of the insertion $`g\mapsto g^{(w)}`$, and of $`\iota_w`$, so the two elements agree. If $`v_w(x)=1`$ and the translation acts by $`c`$, the character extension gives $`\chi([x]_w)=c`$, and the modulus factor is $`1`$. This proves the first implication.

Now let $`v_w(x)={\rm exp}(-1)`$ and suppose $`f`$ has Hecke polynomial $`Q`$ at $`w`$, with Hecke eigenvalues $`(t_j)_{j\in\mathbb N}`$. Write $`W`$ for the space of all functions $`G_f\to W_\kappa`$ with the right translation action $`R`$. The fixed-vector hypothesis is membership in the space of spherical vectors $`W^{K_w}`$ at $`w`$ by the description of spherical vectors as local integral fixed vectors. It is also membership in $`W^{K_{\bar w}}`$, since the equality of the support subgroups at conjugate places identifies the two maximal compact subgroups $`K_w`$ and $`K_{\bar w}`$. Hence the same description at $`\bar w`$ and the fact that the zeroth Hecke operator fixes spherical vectors give $`T_{\bar w,0}f=f`$. Apply [the duality of spherical Hecke operators at conjugate split places](grh_hecke_split_dual.md) with indices $`0,N`$ and uniformizer $`x`$ to obtain

```math
R(\iota_w(xI_n))f=R(\iota_w(xI_n))T_{\bar w,0}f=T_{w,N}f=t_Nf.
```

It follows that $`\chi([x]_w)=t_N`$. By [the coefficients of the Hecke polynomial](grh_coeff_hecke_poly.md), the constant coefficient is $`Q(0)=(-1)^Nq_w^B t_N`$. Multiplying $`t_N`$ by the modulus factor $`q_w^B`$ gives $`(-1)^NQ(0)`$, which proves the second implication.

For a Frobenius datum $`y=(w,A,s)`$, let $`\varpi_w`$ be the chosen uniformizer. Since [cofinite conditions on the place hold along](grh_eventually_most_frobenii.md) $`\mathcal F_E`$, the cofinite Hecke-polynomial condition in the eigenform hypothesis holds eventually on $`\mathcal F_E`$, since every datum has $`q_w`$ prime. By the valuation of the chosen uniformizer and the second local implication, on that eventual set $`\theta_f([\varpi_w]_w)=(-1)^N P_w(0)`$. [The agreement of the avatar with the Hecke coefficient for most Frobenius data](grh_eventually_avatar_frob.md) identifies $`\mathrm{av}(\theta)(s)`$ eventually on the same filter with $`\iota_\ell(\theta_f([\varpi_w]_w))`$, since the Hecke coefficient $`\theta^{\emptyset}(\varpi_w)`$ with the empty exceptional set is evaluation on the chosen uniformizer idele. Intersecting these eventual sets and using that $`\iota_\ell`$ is a ring isomorphism gives

```math
\mathrm{av}(\theta)(s)=(-1)^N\iota_\ell(P_w(0))
```

eventually on $`\mathcal F_E`$.

Fix $`g\in\mathrm{Gal}(\Omega/E)`$. The [filter](../definitions/grh_most_frobenii_at.md) $`\mathcal F_{E,g}`$ is the infimum of $`\mathcal F_E`$ and the pullback of the neighborhood filter of $`g`$ along the Frobenius projection $`\pi(w,A,s)=s`$, so it refines $`\mathcal F_E`$. To see that $`\mathcal F_{E,g}`$ is nontrivial (proper), let $`X\in\mathcal F_E`$ and let $`U`$ be a neighborhood of $`g`$ in $`\mathrm{Gal}(\Omega/E)`$. Since $`X\subseteq\pi^{-1}(\pi(X))`$, the predicate $`s\in\pi(X)`$ holds eventually along $`\mathcal F_E`$, so [the density of properties holding for most geometric Frobenius elements](grh_dense_of_most_frobenii.md) shows that $`\pi(X)`$ is dense in $`\mathrm{Gal}(\Omega/E)`$. Hence $`\pi(X)`$ meets $`U`$, so $`X\cap\pi^{-1}(U)`$ is nonempty; since such intersections form a basis for $`\mathcal F_{E,g}`$, the filter is proper. By [the coefficientwise convergence of attached polynomials along the Frobenius filter](grh_tendsto_charpoly_coeff.md) at index $`0`$, the function $`y\mapsto\iota_\ell(P_w(0))`$ converges on that filter to $`[X^0]\det(XI_n-r(g))`$. Multiplying by $`(-1)^N`$ and using $`\det M=(-1)^N[X^0]\det(XI_n-M)`$ gives the limit $`\det r(g)`$. By the continuity of the avatar and [the convergence of continuous functions along](grh_tendsto_most_frobenii_at.md) $`\mathcal F_{E,g}`$, the function $`y\mapsto\mathrm{av}(\theta)(s)`$ converges on the same filter to $`\mathrm{av}(\theta)(g)`$, with values viewed in the coefficient field. The two functions giving these limits agree eventually after the indicated sign multiplication. Uniqueness of limits in the Hausdorff field $`\overline{\mathbb Q}_\ell`$ now gives $`\det r(g)=\mathrm{av}(\theta)(g)`$. Since $`g`$ was arbitrary, this proves the determinant identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDeterminant.lean#L241-L276)

```lean
/-- For r attached to a rank n eigenform f, det r is the avatar of an algebraic Hecke character
θ of explicit type; at split w, θ_w gives eigenvalues of unit scalars on f, and (−1)^n Q(0)
at uniformisers, Q a Hecke polynomial of f. -/
lemma Attached.exists_det_eq_avatar {E n} [Field E] [Fintype n] [CMType E] {κ ℓ}
    [ThePrime ℓ] [PadicIso ℓ] [Algebra E Ω] {f P} {r : GalRep ℓ E n} (hr : Attached P r) (hf : f ∈
  (stdSpace E n).forms κ) (he : IsEigenform f P) : ∃ θ : AlgHeckeChar E, (∀ σ, θ.1.2.toAdd σ =
  (if σ = Φ (.mk σ) then 1 else -1) * (card n * κ.2 (.mk σ) + ∑ i ∈ .range (card n),
  i * κ.1 (.mk σ) i) - (card n).choose 2) ∧ (∀ w (hw : star w ≠ w) x, (Valued.v x.1 = 1 → ∀ {c : ℂ},
  rightRegular ℂ _ _ (atSplit hw (.scalar n x)) f = c • f → θ.1.1 (locIdele w x) = c) ∧
  (Valued.v x.1 = .exp (-1) → ∀ {Q}, HasHeckePolyAt f w hw Q → θ.1.1 (locIdele w x) =
  (-1) ^ card n * Q.coeff 0)) ∧ ∀ g, (r g).1.det = AlgHeckeChar.avatar θ g := by
  let z := (scalarFin (E := E) n).comp divStar.1
  choose χ _ e using
    exists_monoidHom_extend (.domRestrict (.fst _ ℂˣ) (Subgroup.mk ⟨⟨{p | rightRegular ℂ _ _ (z p.1)
    f = p.2 • f}, by simp_all [mul_comm]⟩, by simp⟩ (by simp_all))) (.domRestrict
    (.snd ..) _) ⊥ fun a e ↦ Units.ext ((smul_left_inj he.1).1 (a.2.symm.trans (by simp_all)))
  have h x c (h : rightRegular ℂ _ _ (z x) f = c • f) : (χ x).1 =
    c := congr($(e ⟨(x, .mk0 c fun _ ↦ by
      simp_all [IsEigenform, ← inv_apply_eq_iff, eq_comm]), h⟩).1)
  refine ⟨IsHeckeOfType.toAlgebraic (k := -2 * (card n).choose 2) (by simp; lia)
    ⟨((rightStab f).comap z).isOpen_mono (e ⟨⟨·, 1⟩, by simpa using! funext ·⟩) (hf.1.preimage
    ((U.isClosedEmbedding_mat (by simp)).continuous_iff.2 (.matrix_diagonal (by simp; fun_prop)))),
    fun x ↦ ?_⟩, congrFun (toAdd_ofAdd _), (and_iff_left_of_imp fun H g ↦ ?_).2 fun w hw x ↦ ?_⟩
  · simp [← prod_mul_distrib, -neg_add_rev, ← two_mul, ← mul_zpow, div_pow, sq (Φ _ _),
      ← Complex.conj_mul', mul_div_mul_right, h (principalIdele x) _ (by simp [funext_iff, fun g ↦
              (Subtype.ext (by ext; simp [z, mul_comm, division_def]) : g * z (principalIdele x)
      = stdEmbFin (U.of (by simp) ((x.1 / star x.1) • 1) (by simp)) * g), stdSpace_weightRep_apply,
              hf.2 _, weylRep, Units.smul_def, schur_smul, @starRingEnd_apply E,
              ← prod_mul_distrib, ← zpow_add₀, ← zpow_natCast, ← _root_.zpow_mul]; tauto)]
  · exact (det_eq_sign_charpoly_coeff _).trans (tendsto_nhds_unique
      ((hr.tendsto_charpoly_coeff ..).const_mul _)
     ((tendsto_mostFrobeniiAt (AlgHeckeChar.avatar _ · |>.1)).congr' (mem_inf_of_left
      ((AlgHeckeChar.eventually_avatar_frob _).mp (eventually_mostFrobenii he.2 fun y a e ↦ e.trans
      (by simpa [heckeCoeff] using congr(ιℓ $((H ..).2 (v_uniformizer _) (a y.prime_q).2))))))))
  have h := (Subtype.ext (Units.ext (by simp [z]; simp [atSplit, ← map_inv, locGL, locIdele, ←
    diagonal_one, star_eq_conjTranspose])) : z (locIdele w x) = atSplit hw (.scalar n x)) ▸ h _
  exact ⟨(by simp [·, h · ·]), fun hx _ ⟨m, _, _, ht⟩ ↦ by simp [*, h _ (by erw [← ht,
    ← heckeSplit_dual hw 0 _ m hx (zero_add _).symm, heckeGL_zero (by rwa [← mem_sphericalAt_iff,
    sphericalAt, maxCompactAt, Gf.supportedOn_star])]), ← Complex.ofReal_pow, field, ← pow_mul']⟩
```
