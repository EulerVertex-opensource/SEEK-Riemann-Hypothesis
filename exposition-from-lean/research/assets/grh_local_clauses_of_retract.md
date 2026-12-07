---
type: lemma
title: "Transfer of local Galois representation conditions along a retract"
status: draft
source:
  kind: note
depends_on: [grh_exists_induces_place, grh_of_jointly_injective]
uses_definitions: [lib_amax_bmax, grh_the_prime, grh_padic_iso, grh_embedded_number_field, grh_is_finite_type_at, grh_jumps_rel_at, grh_poly_kills_at, grh_induces_place, grh_over_gp, grh_is_pot_crys, grh_is_killed_by, grh_linear_frob, grh_dpcris, grh_jump, grh_hodge_tate_maps, grh_closure_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "local_clauses_of_retract"
  module: "Lib.PadicHodge.Characters.UnramifiedPeriods"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/UnramifiedPeriods.lean"
  lines: "43-76"
  statement_hash: "e05c3d3e3b86"
  proof_hash: "a1f17ff4c381"
---

## Statement

Let $`\ell`$ be a prime, put $`K=\overline{\mathbb Q}_\ell`$, and fix a ring isomorphism $`\iota_\ell:\mathbb C\to K`$. Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`E`$ be a field with a specified algebra map $`a_E:E\to\Omega`$, and let $`E'`$ be a number field with a specified embedding $`a_{E'}:E'\to\Omega`$. Write $`G_F=\mathrm{Gal}(\Omega/F)`$ for the group defined using the specified map $`a_F`$. Let $`m,m'`$ be finite index sets, let $`P\in\mathrm{Mat}_{m'\times m}(K)`$ and $`P'\in\mathrm{Mat}_{m\times m'}(K)`$, and let $`r:G_E\to\mathrm{GL}_m(K)`$ and $`r':G_{E'}\to\mathrm{GL}_{m'}(K)`$ be group homomorphisms. Let $`A`$ be a valuation subring of $`\Omega`$, which may be $`\Omega`$ itself.

Take a ring automorphism $`c:\Omega\to\Omega`$ and a ring homomorphism $`i:E\to E'`$ such that $`c(a_{E'}(i(x)))=a_E(x)`$ for every $`x\in E`$. Let $`\phi:G_{E'}\to G_E`$ be a group homomorphism satisfying $`\phi(g)(c(x))=c(g(x))`$ for every $`g\in G_{E'}`$ and $`x\in\Omega`$, and suppose $`\phi`$ is an open embedding. Let $`S\subseteq G_{E'}`$ be a neighborhood of $`1`$ such that
```math
r'(g)P=P r(\phi(g))\qquad(g\in S).
```
Assume $`P'P=I_m`$ and set $`A'=c^{-1}(A)`$. Then all three assertions hold.

1. If $`r'`$ is [of finite type](../definitions/grh_is_finite_type_at.md) at $`A'`$, then $`r`$ is of finite type at $`A`$.
2. If $`PP'=I_{m'}`$, then for every relation $`R\subseteq\mathbb N\times\mathbb N`$ and every function $`J:\mathrm{Hom}_{\mathrm{ring}}(E,\mathbb C)\to\mathrm{Multiset}(\mathbb Z)`$, if the multiplicities $`J':\tau'\mapsto J(\tau'\circ i)`$ are $`R`$-related [to the Hodge–Tate jumps](../definitions/grh_jumps_rel_at.md) of $`r'`$ at $`A'`$, then the multiplicities $`J`$ are $`R`$-related to the jumps of $`r`$ at $`A`$.
3. For every $`s\in S`$ and every $`Q\in K[X]`$, if $`Q`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r'`$ at $`(A',s)`$, then $`Q`$ annihilates $`r`$ at $`(A,\phi(s))`$.

Here, for a valuation subring $`B`$ and a representation $`u`$ of $`G_F`$, the local data used by these conditions are the $`\ell`$-adic embeddings inducing the place $`B`$, that is, the pairs $`L=(e,j)\in\mathrm{Emb}_\ell(B)`$ for $`F`$. Thus $`e:\Omega\to K`$ pulls the valuation ring of $`K`$ back to $`B`$, and $`j:D_F(B)\to G_\ell^{\mathrm{loc}}=\mathrm{Gal}(K/\mathbb Q_\ell)`$ is an open embedding from the decomposition group. It satisfies $`j(d)(e(x))=e(d(x))`$ and has image the pointwise stabilizer of $`e(a_F(F))`$. Write $`\rho`$ for the restriction of $`u`$ to $`D_F(B)`$ acting on column vectors, and use the pullback of the neighborhood filter at $`1`$ along $`j`$ as the near-identity filter. The three predicates have the following meanings.

- Finite type at $`B`$ requires that, if $`v_B(\ell)=1`$, then $`u`$ is trivial on all inertia elements sufficiently near $`1`$ in $`G_F`$. It also requires that $`\rho`$ be [potentially crystalline](../definitions/grh_is_pot_crys.md) for every $`L`$, meaning that the tensors fixed by the diagonal action for all sufficiently near-identity elements span the crystalline period module over the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\mathrm{cris}}`$.
- The $`R`$-relation of $`J`$ to the jumps at $`B`$ requires that for every $`L`$, every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma:K\to\mathbb C_\ell`$, every $`g\in G_\ell^{\mathrm{loc}}`$ satisfying $`\gamma(x)=g(x)`$ in $`\mathbb C_\ell`$ for all $`x\in K`$, and every $`t\in\mathbb Z`$, the relation $`R`$ holds from the multiplicity of $`t`$ in $`J(\iota_\ell^{-1}\circ g^{-1}\circ e\circ a_F)`$ to the jump of $`\rho`$ at $`(\gamma,t)`$. The jump is the $`K`$-dimension, with value zero in infinite dimension, of the space of $`\gamma`$-semilinear maps $`f`$ to $`\mathbb C_\ell`$ satisfying $`f(\rho(d)v)=\chi(d)^{-t}j(d)(f(v))`$ for each $`v`$ and all $`d`$ sufficiently near $`1`$ for that $`v`$. Here $`\chi`$ is the cyclotomic character pulled back along $`j`$.
- Annihilation of $`u`$ by $`Q`$ at $`(B,s)`$ requires $`Q(u(s))=0`$ if $`v_B(\ell)=1`$. It also requires, for every $`L`$, whenever $`s\in D_F(B)`$ and $`k\in\mathbb N`$ is such that $`j(s)^{-1}`$ acts on the residue field of the valuation ring of $`K`$ by $`x\mapsto x^{\ell^k}`$, that $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,k}`$ on $`\rho`$. This means that $`\rho`$ is potentially crystalline and that $`Q`$ annihilates the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,k}`$ on the crystalline period module, with the coefficients acting through the representation space.

## Proof

Write $`D=D_E(A)`$ and $`D'=D_{E'}(A')`$. For $`g\in G_{E'}`$ and $`x\in\Omega`$, the statement $`g(x)\in A'`$ is equivalent to $`\phi(g)(c(x))\in A`$, and $`x\in A'`$ is equivalent to $`c(x)\in A`$. Since $`c`$ is surjective, the stabilizer criterion for the decomposition group gives $`g\in D'`$ if and only if $`\phi(g)\in D`$. Denote the resulting restriction of $`\phi`$ by $`\alpha:D'\to D`$. Under pullback by $`c`$, the valuation tests of equality to $`1`$ and of being strictly below $`1`$ are preserved, by pullback of a valuation subring and its valuation and strict comparison with one under pullback. In particular $`v_{A'}(\ell)=1`$ if and only if $`v_A(\ell)=1`$, since $`c`$ fixes $`\ell`$. For $`x\in A'`$ we have $`c(g(x)-x)=\phi(g)(c(x))-c(x)`$. The same valuation tests and the decomposition-group equivalence therefore identify inertia membership of $`g`$ at $`A'`$ with inertia membership of $`\phi(g)`$ at $`A`$.

When $`v_A(\ell)=1`$, the finite-type hypothesis on $`r'`$ gives a neighborhood of $`1`$ in $`G_{E'}`$ on which every inertia element acts trivially. Intersect it with $`S`$. If $`g`$ in this intersection maps into inertia, then $`r'(g)=I_{m'}`$. The intertwining identity gives $`P r(\phi(g))=P`$, and multiplication on the left by $`P'`$ gives $`r(\phi(g))=I_m`$. The image of this intersection is a neighborhood of $`1`$ in $`G_E`$ because $`\phi`$ is an open embedding and $`\phi(1)=1`$. This proves the inertia part of finite type.

Fix any local data $`L=(e,j)`$ for $`(E,A)`$. Put $`e'=e\circ c`$. The valuation ring of $`K`$ pulls back along $`e'`$ to $`A'`$. Since $`E'`$ is an embedded number field and $`G_{E'}`$ is the profinite Galois group of its algebraic closure $`\Omega`$, [an open embedding of the decomposition group into the local Galois group](grh_exists_induces_place.md) supplies a compatible open embedding $`j':D'\to G_\ell^{\mathrm{loc}}`$ for $`e'`$. For $`g\in D'`$ and $`x\in\Omega`$, its compatibility and the conjugation hypothesis give
```math
j'(g)(e'(x))=e'(g(x))=e(\phi(g)(c(x)))=j(\alpha(g))(e'(x)).
```
The image of $`e'`$ is dense in $`K=\overline{\mathbb Q}_\ell`$: for any $`a\in K`$, let $`f\in\mathbb Q_\ell[X]`$ be its minimal polynomial over $`\mathbb Q_\ell`$. Since $`\mathbb Q_\ell`$ has characteristic $`0`$, $`f`$ is separable and $`f'(a)\ne 0`$. Let $`d=\deg f`$, and choose monic polynomials $`f_n\in\mathbb Q[X]`$ of degree $`d`$ converging coefficientwise to $`f`$ in $`\mathbb Q_\ell[X]`$. Because the coefficients of $`f_n`$ converge, their $`\ell`$-adic norms are uniformly bounded over all $`n`$. Choose a fixed integer $`M\ge 0`$ large enough that $`b=\ell^M a`$ lies in the valuation ring of the finite complete extension $`\mathbb Q_\ell(a)\subseteq K`$ and every rescaled monic polynomial $`g_n(X)=\ell^{Md}f_n(X/\ell^M)`$ lies in $`\mathbb Z_\ell[X]`$. Then $`g_n(b)=\ell^{Md}f_n(a)\to \ell^{Md}f(a)=0`$ and $`g_n'(b)=\ell^{M(d-1)}f_n'(a)\to \ell^{M(d-1)}f'(a)\ne 0`$ in $`\mathbb Q_\ell(a)`$. For all sufficiently large $`n`$ we therefore have $`|g_n(b)|_\ell<|g_n'(b)|_\ell^2`$ with $`g_n\in\mathbb Z_\ell[X]`$ and $`b`$ in the valuation ring of $`\mathbb Q_\ell(a)`$, so the quantitative Hensel lemma in $`\mathbb Q_\ell(a)`$ yields a root $`b_n`$ of $`g_n`$ in the valuation ring of $`\mathbb Q_\ell(a)`$ with $`|b_n-b|_\ell\le|g_n(b)|_\ell/|g_n'(b)|_\ell\to 0`$. Setting $`a_n=\ell^{-M}b_n\in\mathbb Q_\ell(a)`$ gives roots of $`f_n`$ converging to $`a`$. Because $`e'(\Omega)`$ is an algebraically closed subfield of $`K`$ containing $`\mathbb Q`$, each root $`a_n`$ lies in $`e'(\Omega)`$, proving density. The two automorphisms in this identity are isometries of $`K`$, hence continuous, and continuous maps that agree on a dense set are equal, so $`j'=j\circ\alpha`$. In particular $`L'=(e',j\circ\alpha)`$ is local data for $`(E',A')`$.

Let $`\mathcal N`$ and $`\mathcal N'`$ be the near-identity filters on $`D`$ and $`D'`$ for these local data. Since $`j`$ is injective and $`j\circ\alpha`$ has open image, the pushforward of the near-identity filter gives $`\alpha_*\mathcal N'=\mathcal N`$. Also $`\mathcal N'`$ is the ordinary neighborhood filter at $`1`$ in $`D'`$ by the identification of the pulled-back neighborhood filter for $`j'`$. Let $`U=\{g\in D':g\in S\}`$. This belongs to $`\mathcal N'`$ by continuity of the inclusion into $`G_{E'}`$.

Write $`V=K^m`$, $`V'=K^{m'}`$, let $`\rho`$ be the restriction of $`r`$ to $`D`$, and let $`\sigma`$ be the restriction of $`r'`$ to $`D'`$, both acting on column vectors. Put $`\widetilde\rho=\rho\circ\alpha`$. The matrix $`P`$ gives a $`K`$-linear map $`V\to V'`$ which is injective because $`P'P=I_m`$. For every $`g\in U`$ and $`x\in V`$ it satisfies
```math
P\widetilde\rho(g)x=\sigma(g)Px.
```
Consequently, if $`r'`$ is of finite type at $`A'`$, then $`\sigma`$ is potentially crystalline for $`L'`$. Apply admissibility from a jointly injective family of eventually equivariant maps with the single map $`P`$ viewed as $`\mathbb Z_\ell`$-linear and with filter $`\mathcal N'`$. The eventual intertwining holds on $`U`$, the common kernel is zero by $`P'P=I_m`$, and the required filter inequality is reflexive. Thus $`\widetilde\rho`$ is potentially crystalline. By admissibility under pullback along a group homomorphism and $`\alpha_*\mathcal N'=\mathcal N`$, this is equivalent to potential crystallinity of $`\rho`$ for $`L`$. Since $`L`$ was arbitrary, this proves the second part of finite type.

Now suppose $`PP'=I_{m'}`$ and assume the asserted jump relation for $`r'`$. For any $`L`$ as above, take $`\gamma`$, $`g\in G_\ell^{\mathrm{loc}}`$, and $`t\in\mathbb Z`$ as in the jump test. The same $`\gamma,g,t`$ are available for $`L'`$. Define $`\tau=\iota_\ell^{-1}\circ g^{-1}\circ e\circ a_E`$ and $`\tau'=\iota_\ell^{-1}\circ g^{-1}\circ e'\circ a_{E'}`$. The compatibility of $`c`$ with $`i`$ gives $`\tau'\circ i=\tau`$. Thus the first entry in the relation for $`L'`$ is the multiplicity of $`t`$ in $`J(\tau)`$.

For the second entry, $`P`$ is now a $`K`$-linear isomorphism. Apply invariance of Hodge–Tate jump multiplicities under base change on $`D'`$ with the identity coefficient map on $`K`$, the standard basis of $`V`$, and its image under $`P`$ as a basis of $`V'`$. The intertwining on $`U`$ supplies the eventual hypothesis, and $`K`$ is algebraic over $`\mathbb Z_\ell`$. This gives equality of the jumps of $`\sigma`$ and $`\widetilde\rho`$ at $`(\gamma,t)`$. The semilinear map spaces for $`\widetilde\rho`$ and $`\rho`$ are equal inside the space of maps from $`V`$ to $`\mathbb C_\ell`$. Indeed, for each vector their eventual defining identities agree by $`j'=j\circ\alpha`$ and $`\alpha_*\mathcal N'=\mathcal N`$, including the cyclotomic factor. Their jumps therefore agree as well. Both entries in the relation at $`L`$ are now those supplied by the relation at $`L'`$. This works for every local datum and every jump test.

Finally, take $`s\in S`$ and $`Q\in K[X]`$ such that $`Q`$ annihilates $`r'`$ at $`(A',s)`$. If $`v_A(\ell)=1`$, then $`Q(r'(s))=0`$ by the corresponding valuation test at $`A'`$. Polynomial evaluation preserves the intertwining identity, which follows by intertwining each matrix power and using scalar coefficients. Hence
```math
P Q(r(\phi(s)))=Q(r'(s))P=0.
```
Multiplication by $`P'`$ gives $`Q(r(\phi(s)))=0`$.

For the local part of this polynomial condition, take any $`L`$ for $`(E,A)`$ and any $`k\in\mathbb N`$ such that $`\phi(s)`$ lies in $`D`$ and $`(j(\phi(s)),k)`$ is a Weil pair. Then $`s\in D'`$, and $`j'(s)=j(\phi(s))`$ gives the same Weil pair for $`L'`$. Thus $`Q`$ kills $`\beta_{s,k}`$ on $`\sigma`$. Apply [descent of Frobenius annihilation along a jointly injective family](grh_of_jointly_injective.md) on $`D'`$ using the single map $`P`$, the identity map on the coefficients, and the filter $`\mathcal N'\vee\mathrm{pure}(s)`$. A set belongs to this filter exactly when it belongs to $`\mathcal N'`$ and contains $`s`$. In particular $`U`$ belongs to it, so the required intertwining holds eventually for this filter. The filter inequality is reflexive, injectivity follows from $`P'P=I_m`$, and $`K`$-linearity gives the required coefficient compatibility. Mapping $`Q`$ along the identity leaves it equal to $`Q`$. It shows that $`Q`$ kills $`\beta_{s,k}`$ on $`\widetilde\rho`$.

To transfer this last assertion to $`D`$, identify the two period modules with $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}V`$. For each tensor, eventual invariance under the diagonal action on $`D'`$ is equivalent to eventual invariance on $`D`$, since the action is pulled back along $`\alpha`$ and $`\alpha_*\mathcal N'=\mathcal N`$. Thus the two sets of [potentially crystalline periods](../definitions/grh_dpcris.md) $`D_{\mathrm{pcris}}`$ are equal, as are their spans. In particular potential crystallinity transfers. In the definition of the linear Frobenius, the defining condition on a $`B_{\mathrm{cris}}`$-linear endomorphism is that, on this set of tensors, it agree with the tensor action of the pair $`(k,j'(s))`$ on the period ring and $`\widetilde\rho(s)`$ on $`V`$. For the target this is the same condition with $`(k,j(\phi(s)))`$ and $`\rho(\phi(s))`$. The actions coincide and the sets of tensors coincide, so the predicate defining the chosen endomorphism is identical on both sides, including its choice convention. Polynomial evaluation uses that same endomorphism and the same coefficient action on $`V`$. Its vanishing for the pulled-back representation therefore gives its vanishing for $`\rho`$ at $`(\phi(s),k)`$. This proves that $`Q`$ kills $`\beta_{\phi(s),k}`$ on $`\rho`$ for every local test required at $`A`$, completing the polynomial implication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/UnramifiedPeriods.lean#L43-L76)

```lean
/-- Suppose r'(g)P = P r(φg) for g in a neighbourhood S of 1, P'P = 1, and the open embedding φ
is conjugation by c ∈ Aut Ω. Then finite type, killing polynomials on S, and (if PP' = 1)
jumps pass from r' at c⁻¹A to r at A. -/
lemma local_clauses_of_retract {ℓ} [ThePrime ℓ] [PadicIso ℓ] {E E' m m'} [Fintype m] [Fintype m']
  {P : Matrix m' m (PadicAlgCl ℓ)} {P' : Matrix m m' (PadicAlgCl ℓ)} [Field E] [Algebra E Ω]
  [Field E'] [EmbeddedNumberField E'] {r : GalRep ℓ E m} {r' : _ →* GL m' _} {A} (c :
  Ω ≃+* Ω) i (hi : ∀ x, c (algebraMap E' Ω (i x)) = algebraMap E Ω x) {φ : _ →* Gal(Ω/E)} (hφ :
  ∀ g x, φ g (c x) = c (g x)) (he : IsOpenEmbedding φ) {S} (hS : S ∈ 𝓝 1) (h : ∀ g ∈ S,
  (r' g).1 * P = P * (r (φ g)).1) (q : P' * P = 1) : let A' := A.comap c; (IsFiniteTypeAt r' A' →
    IsFiniteTypeAt r A) ∧ (P * P' = 1 → ∀ {R J}, JumpsRelAt r' A' R (J <| ·.comp i) →
    JumpsRelAt r A R J) ∧ ∀ s ∈ S, ∀ {Q}, PolyKillsAt r' A' s Q → PolyKillsAt r A (φ s) Q := by
  have hD {g} : φ g ∈ decompGroup _ A ↔ g ∈ decompGroup _ (A.comap c : ClosurePlace) := by
    simpa [↓mem_decompGroup_iff, ← hφ] using (reindex_equiv c).1
  simp [IsFiniteTypeAt, PolyKillsAt, isEquiv_comap.eq_one_iff_eq_one]
  have M := by simpa [ext_iff_mulVec, ← mulVec_mulVec] using (h · · |>.symm)
  have I x (h : Unit → P.toLin'.restrictScalars ℤ_[ℓ] x = 0) := by
    simpa [q] using congr(P' *ᵥ $(h ()))
  use fun G H ↦ ⟨fun v ↦ map_one φ ▸ he.map_nhds_eq _ ▸ (G v).mp (.mono hS fun g b a d ↦ by
    simpa [← P'.mul_assoc, q, a (d.imp hD.1 (by simp_all [← hφ, val_comap_lt_one]))] using
    congr(P' * $(h g b)).symm), @fun a ↦ ?_⟩, fun p R J H a γ τ t ↦ ?_, fun s hs Q G H ↦
    ⟨fun v ↦ by simpa [*, ← P'.mul_assoc] using congr(P' * $(aeval_semiconj (h s hs).symm Q)),
    @fun a b k d ↦ ?_⟩ <;> (
    obtain @⟨a, e, ⟨⟨⟩, k⟩, u⟩ := a
    have l : InducesPlace E' _ (e.comp c) (a.toGp.comp (φ.restrict fun _ ↦ hD.2)) :=
      (exists_inducesPlace _ _ (by rfl)).rec fun J l ↦ (J.ext fun g ↦ eq_of_smul_eq_smul
      ((denseRange_emb_padicAlgCl (e.comp c)).eq (by simpa [k, ← hφ] using! l.1.2 g))).subst l
    let J := OverGp.mk _ ⟨l.2.1.2⟩
    obtain ⟨H, n, o⟩ := @H ⟨_, l⟩, map_nearOne _ u.1.1.2 J.2,
      (nearOne_eq_nhds_one l.2.1 ▸ continuousAt_subtype_val.eventually_mem hS).mono (M ·)
    try simp [IsPotCrys, IsKilledBy, linearFrob, Dpcris, ← n, ← isAdmissible_comp_iff _ J.2])
  exact .of_jointly_injective le_rfl (by tauto) _ (by tauto) I
  convert H t
  aesop
  exacts [by rw! [jump, hodgeTateMaps, ← n]; exact (jump_baseChange (φ := 1) (ρ :=
    decompRep (r.comp φ) _) _ _ _
    (symm ∘' (Pi.basisFun ..).map_apply (toLin'OfInv q p)) o).symm, IsKilledBy.of_jointly_injective
    ‹_› _ (by tauto) I le_rfl (fun _ ↦ @H (hD.1 b) _ d) Q.map_id (by simp)]
```
