---
type: lemma
title: "Finite idele norm factorizations and splitting characters of CM fields"
status: draft
source:
  kind: note
depends_on: [grh_char_artin_map_principal_idele_eq_one_iff, grh_char_artin_map_eq_one_iff, grh_index_ker_char_artin_map, grh_mem_range_fin_adele_incl_iff, grh_upsilon_at_unif_mul_star, grh_upsilon_eq_at_unif_zpow, grh_upsilon_to_adele, grh_artin_map_loc_idele, grh_artin_at_trivial_iff_decomp_group_le]
uses_definitions: [grh_field_emb, grh_artin_map_2, grh_to_adele_2, grh_at_unif, grh_place_over, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eq_principalIdele_mul_norm"
  module: "Lib.ClassField.Global.CMNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/CMNorms.lean"
  lines: "35-78"
  statement_hash: "155fb3d2ccc6"
  proof_hash: "8a81ca980b02"
---

## Statement

Let $`L`$ be a CM number field equipped with a choice of complex embedding $`\Phi_\tau:L\to\mathbb C`$ inducing each infinite place $`\tau`$ of $`L`$. Write $`V_L^\infty`$ for the set of infinite places, $`\mathbb A_{L,f}^\times`$ for the group of finite ideles, and $`x\mapsto x_f`$ for the diagonal map $`L^\times\to\mathbb A_{L,f}^\times`$; when the field must be specified we write $`x_{L,f}`$, and similarly $`a_{K,f}\in\mathbb A_{K,f}^\times`$ for a subfield $`K`$. Write $`\bar{\cdot}`$ for CM conjugation on $`L`$, finite ideles, and finite places. For a field embedding $`\phi:L\to\mathbb C`$, let $`[\phi]`$ be the infinite place it induces. In inequalities valued in $`\mathbb C`$, $`0< c`$ means that $`c`$ is a strictly positive real number.

For every $`t\in \mathbb A_{L,f}^\times`$ with $`\bar t=t`$ and every function $`s:V_L^\infty\to\mathbb Z^\times=\{1,-1\}`$ with $`\prod_{\tau\in V_L^\infty}s(\tau)=1`$, there exist $`x\in L^\times`$ and $`z\in \mathbb A_{L,f}^\times`$ such that

```math
t=x_{L,f}\,z\bar z.
```

If $`t=1`$, these same $`x,z`$ satisfy $`0< s([\phi])\phi(x)`$ for every field embedding $`\phi:L\to\mathbb C`$.

For every $`a\in L^\times`$ and $`z\in \mathbb A_{L,f}^\times`$ with $`\bar a=a`$ and $`a_{L,f}\,z\bar z=1`$, one has

```math
0<\prod_{\tau\in V_L^\infty}\Phi_\tau(a).
```

For every splitting character $`\upsilon`$ of $`L`$ and every finite place $`w`$ with $`\bar w=w`$, the value of $`\upsilon`$ at the idele with the chosen local uniformizer at $`w`$ and component $`1`$ at every other place, including the infinite places, is $`-1`$. Here a splitting character is a continuous character of the full idele group with values in the complex unit circle, trivial on diagonally embedded $`L^\times`$, satisfying $`\upsilon(\bar X)=\upsilon(X)^{-1}`$ for every idele $`X`$. Whenever the finite components of $`X`$ are all local units, it satisfies

```math
\upsilon(X)=\prod_{\tau\in V_L^\infty}\frac{X_\tau}{|X_\tau|}.
```

## Proof

Let $`K=L^+`$ be the maximal real subfield. The extension $`L/K`$ is quadratic, with Galois group consisting of the identity and CM conjugation by the description of the automorphisms over the maximal totally real subfield. Let $`J:\mathbb A_{K,f}^\times\to\mathbb A_{L,f}^\times`$ be the map induced by finite adele base change and let $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}:\mathbb A_{L,f}^\times\to\mathbb A_{K,f}^\times`$ be the finite idele norm induced by the algebra norm on finite adeles. The underlying ring map of $`J`$ is injective by injectivity of the induced map on finite adeles, so $`J`$ is injective as well. Compatibility of base change with diagonal embeddings and the quadratic norm identity for the finite adelic norm to the maximal real subfield give, for $`a\in K^\times`$ and $`z\in \mathbb A_{L,f}^\times`$,

```math
J\bigl(a_{K,f}\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z)\bigr)=a_{L,f}\,z\bar z,
```

where $`a`$ on the right is viewed in $`L`$.

Embed $`L`$ into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ and use the restricted embedding for $`K`$. By the existence of a character cutting out a cyclic extension, choose a continuous character $`\chi:\mathrm{Gal}(\Omega/K)\to\mathbb Q/\mathbb Z`$ with kernel $`\mathrm{Gal}(\Omega/L)`$. Let $`F`$ be the composite of the finite idele Artin map for $`K`$ and the lift of $`\chi`$ to the topological abelianization. Write its target multiplicatively, with identity $`1`$. By [the kernel index of a character composed with the finite-idelic Artin map](grh_index_ker_char_artin_map.md), $`\ker F`$ has index two in $`\mathbb A_{K,f}^\times`$. Since the Artin character is trivial on finite idele norms, $`F(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z))=1`$ for all $`z\in\mathbb A_{L,f}^\times`$.

Every complex conjugation in $`\mathrm{Gal}(\Omega/K)`$ lies outside $`\ker\chi`$. Indeed, if such a conjugation fixed $`L`$, then an embedding $`\Omega\to\mathbb C`$ realizing that conjugation would send $`L`$ into $`\mathbb R`$, contradicting that $`L`$ is totally complex. Thus the [sign law for the Artin image of a principal finite idele](grh_char_artin_map_principal_idele_eq_one_iff.md) gives $`F(a_{K,f})=1`$ if and only if $`N_{K/\mathbb Q}(a)>0`$. Since the CM-type embeddings restrict bijectively to the maximal real subfield, the restrictions $`\Phi_\tau|_K`$ run through the embeddings of $`K`$ exactly once. They have real image because $`K`$ is totally real. The expression of the field norm as a product over embeddings therefore gives

```math
F(a_{K,f})=1\quad\Longleftrightarrow\quad 0<\prod_{\tau\in V_L^\infty}\Phi_\tau(a) \qquad(a\in K^\times).
```

Take $`b\in\mathbb A_{K,f}^\times`$ and a sign function $`s`$ of product $`1`$ as in the statement. We construct a factorization of $`b`$ over $`K`$. If $`F(b)=1`$, set $`r=s`$. If $`F(b)\ne1`$, choose one infinite place of $`L`$ and set $`r`$ to $`-1`$ there and $`+1`$ elsewhere. The set of infinite places is nonempty because $`L`$ is a number field. The region in $`\mathbb C^{V_L^\infty}`$ defined by $`r(\tau)\mathrm{Re}u_\tau>0`$ for every $`\tau`$ is open, since the index set is finite, and contains the tuple $`u_\tau=r(\tau)`$. The density of the diagonal embedding at the infinite places gives $`y\in L`$ with $`r(\tau)\mathrm{Re}\Phi_\tau(y)>0`$ at every $`\tau`$.

Set $`a=\mathrm{Tr}_{L/K}(y)`$. In $`L`$ this trace is $`y+\bar y`$ by the formula for the trace to the maximal real subfield, and since complex embeddings preserve CM conjugation, the image of $`\bar y`$ under any complex embedding is the conjugate of the image of $`y`$. By the dichotomy for embeddings inducing a given place, an embedding $`\phi`$ inducing $`\tau`$ is $`\Phi_\tau`$ or its complex conjugate. Hence for every such $`\phi`$,

```math
r(\tau)\phi(a)=2r(\tau)\mathrm{Re}\Phi_\tau(y)>0.
```

In particular $`a\in K^\times`$, and the sign of $`\prod_\tau\Phi_\tau(a)`$ is $`\prod_\tau r(\tau)`$. By the principal idele criterion just proved, $`a_{K,f}`$ belongs to $`\ker F`$ exactly when $`b`$ does. Since $`\ker F`$ has index two, $`b`$ and $`a_{K,f}`$ lie in the same coset, so $`b/a_{K,f}\in\ker F`$. Apply the [description of the kernel of a character of the global Artin map](grh_char_artin_map_eq_one_iff.md) to obtain a totally positive $`d\in K^\times`$ and $`z\in\mathbb A_{L,f}^\times`$ such that

```math
b/a_{K,f}=d_{K,f}\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z),\qquad b=(ad)_{K,f}\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z).
```

If $`b=1`$, then $`F(b)=1`$ and $`r=s`$. For every $`\phi:L\to\mathbb C`$, the restriction $`\phi|_K`$ is real and $`\phi(d)>0`$ by total positivity. Multiplying $`s([\phi])\phi(a)>0`$ by $`\phi(d)`$ gives $`s([\phi])\phi(ad)>0`$.

Now let $`t\in\mathbb A_{L,f}^\times`$ be fixed by conjugation. Its underlying finite adele is fixed by all of $`\mathrm{Gal}(L/K)`$, as is the underlying adele of $`t^{-1}`$. By [Galois descent for finite adeles](grh_mem_range_fin_adele_incl_iff.md), both have preimages in $`\mathbb A_{K,f}`$. The product of those preimages maps to $`1`$ and equals $`1`$ by injectivity. Thus $`t=J(b)`$ for a finite idele $`b\in\mathbb A_{K,f}^\times`$. The factorization of $`b`$ above gives $`t=(ad)_{L,f}\,z\bar z`$. If $`t=1`$, injectivity of $`J`$ gives $`b=1`$, so $`x=ad`$ has the required signs.

For the second assertion, suppose $`a\in L^\times`$ satisfies $`\bar a=a`$ and $`a_{L,f}\,z\bar z=1`$. By the characterization of membership in the maximal real subfield, $`a`$ belongs to $`K^\times`$. The base change identity and injectivity of $`J`$ give $`a_{K,f}\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z)=1`$. Since $`F(\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z))=1`$, it follows that $`F(a_{K,f})=1`$. The principal idele criterion gives $`\prod_\tau\Phi_\tau(a)>0`$.

Finally, let $`\upsilon`$ be a splitting character, let $`w`$ be a finite place with $`\bar w=w`$, and write $`c=\upsilon(\varpi_w)`$ for its [complex value at the specified uniformizer idele](../definitions/grh_at_unif.md). By [the reciprocity of splitting-character values at conjugate finite places](grh_upsilon_at_unif_mul_star.md), $`c\,\upsilon(\varpi_{\bar w})=1`$. Thus $`c^2=1`$. Suppose $`c\ne-1`$, so $`c=1`$.

Let $`v`$ be the place of $`K`$ below $`w`$. The action of $`\mathrm{Gal}(L/K)`$ on the places above $`v`$ is transitive by Galois transitivity on finite places above a fixed place. Both elements of this group fix $`w`$, so $`w`$ is the only place above $`v`$. For any $`h\in K_v^\times`$, let $`b=[h]_v`$, the finite idele of $`K`$ with component $`h`$ at $`v`$ and $`1`$ elsewhere. Apply the factorization of $`b`$ with $`s`$ identically $`1`$, writing it as $`b=(a_0)_{K,f}\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z)`$ with $`a_0\in K^\times`$ and $`z\in\mathbb A_{L,f}^\times`$. Let $`D_L(a_0)`$ be the full diagonal idele of $`a_0`$ in $`L`$ and let $`i_f`$ insert a finite idele with all infinite components equal to $`1`$. Form the full idele

```math
X=D_L(a_0)i_f(z)\overline{i_f(z)}.
```

Its infinite components are $`\Phi_\tau(a_0)`$ and its finite part is $`J(b)`$ by the base change identity. If $`u\ne w`$ is a finite place of $`L`$, the place below $`u`$ differs from $`v`$. By the coordinate formula for the induced map on finite adeles and since the local idele has component one at every other finite place, the $`u`$-component of $`J(b)`$ is the local image of $`1`$, hence equals $`1`$. Also $`\upsilon(X)=1`$, since [a splitting character is trivial on principal ideles](grh_upsilon_to_adele.md) and, by the property $`\upsilon(\bar X)=\upsilon(X)^{-1}`$, the two finite idele factors have inverse character values. The [formula for the splitting character when the finite valuation is trivial away from one place](grh_upsilon_eq_at_unif_zpow.md) applies because every finite component away from $`w`$ has valuation $`1`$ in the multiplicative normalization. It expresses $`\upsilon(X)`$ as the product of the infinite phases times $`c`$ to the integer power given by the additive valuation at $`w`$. Since $`c=1`$, we obtain

```math
1=\prod_{\tau\in V_L^\infty}\frac{\Phi_\tau(a_0)}{|\Phi_\tau(a_0)|}.
```

Every denominator is positive because $`a_0\ne0`$. Clearing denominators shows $`\prod_\tau\Phi_\tau(a_0)>0`$. Thus $`F((a_0)_{K,f})=1`$, and $`F(b)=1`$ because $`F`$ is trivial on $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}(z)`$.

As $`h`$ was arbitrary, [the global Artin map on a finite idele supported at one place](grh_artin_map_loc_idele.md) shows that the lift of $`\chi`$ is trivial on the image of the local Artin map at $`v`$. Take the [chosen place](../definitions/grh_place_over.md) $`A_v`$ of $`\Omega`$ above $`v`$, which lies over $`v`$. By [the triviality criterion for a character on the local Artin image](grh_artin_at_trivial_iff_decomp_group_le.md), its decomposition group $`D_{A_v}`$ is contained in $`\ker\chi`$. The kernel is open because $`\chi`$ is continuous with discrete target, and it acts as $`\mathrm{Gal}(\Omega/L)`$. Applying the criterion for complete splitting at a place over $`v`$ with this kernel shows that no nonidentity element of $`\mathrm{Gal}(L/K)`$ fixes $`w`$. CM conjugation is nonidentity and fixes $`w`$ by hypothesis, a contradiction. Therefore $`c=-1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/CMNorms.lean#L35-L78)

```lean
/-- L CM. A conjugation-invariant finite idele t is x z z̄, x ∈ L^×, with any signs of product 1
if t = 1. For real a ∈ L^×, a z z̄ = 1 forces ∏Φ_w(a) > 0. A splitting character is −1 on
the uniformiser at every w = w̄. -/
lemma exists_eq_principalIdele_mul_norm : (∀ {t}, star t.1 = ↑t → ∀ s : InfinitePlace L → ℤˣ, ∏ w,
  s w = 1 → ∃ x z, (t = 1 → ∀ φ, 0 < s (mk φ) * φ x.1) ∧ t = principalIdele x * (z * star z)) ∧
  (∀ a z, star a.1 = ↑a → principalIdele (a : Lˣ) * (z * star z) = 1 → 0 < ∏ w, Φ w a.1) ∧
  ∀ [SplittingChar L] (w : FinPlace L), star w = w → υ.atUnif w = -1 := by
  let K := maximalRealSubfield L
  algebraize [Ω.fieldEmb L]
  obtain ⟨χ, _⟩ := exists_char_of_isCyclic (K := K) (isQuadraticExtension L).isCyclic
  have v {P} := by simpa [pair_complexConj_eq_univ] using (forall_mem_insert 1 {complexConj L} P).2
  let f := (abelianLift χ).comp (artinMap _)
  let J := Units.map (finAdeleIncl K L).1
  have N {x z} : J (principalIdele x * z.map (adeleNorm ..)) = principalIdele (x.map K.subtype) *
      (z * star z) := by aesop
  have S b : f (principalIdele b) = 1 ↔ 0 < ∏ w, Φ w b.1.1 :=
    ((RingHom.equivRatAlgHom ..).bijective.comp bijective_cmType_restrict).prod_comp
    (· b.1) ▸ by simp [char_artinMap_principalIdele_eq_one_iff fun c h e ↦
    h.false_of_isTotallyComplex (c := (⟨c, e⟩ : ker χ)), f, lt_def, ← norm_eq_prod_embeddings]
  have A b {s : InfinitePlace L → ℤˣ} (hs : univ.prod s = 1) : ∃ x y, (b = 1 → ∀ φ,
      0 < s (mk φ) * φ x.1) ∧ b = principalIdele x * .map (adeleNorm K L) y := by
    let r := ite (f b = 1) s (Pi.mulSingle ofNonempty (-1))
    have ⟨y, hy⟩ := denseRange_Φ.exists_mem_open (isOpen_set_pi Set.finite_univ fun w _ ↦
      isOpen_lt continuous_zero (continuous_re.const_mul (r w))) ⟨(r ·), by simp⟩
    have ha φ : 0 < r (mk φ) * φ (trace K L y) := by cases Φ_eq_or φ <;> simpa [K,
      trace_maximalReal_eq_add_star, ← (RingHom.congr_fun ‹_› y), lt_def, field] using hy _
    lift trace K L y to Kˣ using .mk0 _ (by simp [·] at ha) with a
    have ⟨x, z, c⟩ :=
      (char_artinMap_eq_one_iff χ (b / principalIdele a)).1 ((f.ker.mul_mem_iff_of_index_two
      ((isQuadraticExtension L).2 ▸ index_ker_char_artinMap ..)).2 ∘ by unfold r; split <;> simp <;>
      norm_cast <;> simp_all [asymm] <| univ.prod_pos fun w _ ↦ ha (Φ w))
    use a * x, z, fun m φ ↦ by simpa [r, m, field] using mul_pos (ha φ) (zero_lt_real.2 (c.1
      (complexEmbedding_isReal (φ.domRestrict K)).embedding)), by simp [mul_assoc, ← c.2]
  have I := (J.ker_eq_bot (map_injective (adeleMap_injective _))).le
  refine ⟨@fun t c s p ↦ (mem_range_finAdeleIncl_iff.2 (v (adeleMap_id _) c)).elim fun b e ↦
    (ext e : J ((e ▸ t.isUnit :).of_map (algebraMap ..)).unit = t) ▸ (A _ p).elim fun x ⟨y, p⟩ ↦
    ⟨_, _, p.1 ∘ @I _, p.2 ▸ N⟩, fun a z c e ↦
    (S (mk0 ⟨_, mem_maximalRealSubfield_iff_star_eq.2 c⟩ (by simp [Subtype.ext_iff]))).1 (by
    simpa [f] using congrArg f (I (N.trans (by exact ext congr(↑$e))))), fun w c ↦
    by_contra fun k ↦ ((FinPlace.isPlaceOver_placeOver _).split_completely
    (((FinPlace.isPlaceOver_placeOver _).artinAt_trivial_iff_decompGroup_le χ).1 fun x ↦
    (A (locIdele _ x) prod_const_one).elim fun a ⟨y, d⟩ ↦ ?_) w rfl).2 _ (complexConj_ne_one L) c⟩
  rcases upsilon_atUnif_mul_star w,
    (upsilon_eq_atUnif_zpow w (x := (a.map K.subtype).map toAdele.1 * (finIdeleIncl y * star
    (finIdeleIncl y))) fun u e ↦ by erw [← congr($(N).1 u), ← d.2, adeleMap_apply _ rfl,
    locIdele_of_ne (exists_gal_comap_eq ·.symm |>.elim (v e.symm (by bound)))]; simp).symm
  simp_all [f, upsilon_toAdele, υ_star, field, prod_pos, prod_ne_zero_iff, ← artinMap_locIdele]
```
