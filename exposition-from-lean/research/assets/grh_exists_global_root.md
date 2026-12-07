---
type: lemma
title: "Global polynomial correction for a unitary norm root"
status: draft
source:
  kind: note
depends_on: [grh_adjoin_root_cm_presentation, grh_exists_self_adjoint_of_norm, grh_exists_star_principal_idele_mul_eq]
uses_definitions: [grh_cm_type_2, grh_is_step, grh_is_norm_root, grh_norm_ker, lib_unitary_group_hermitian_adelic, grh_is_root_quotient, grh_twisted_norm, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_global_root"
  module: "Lib.GaloisRep.BaseChange.WeilDataExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/WeilDataExtension.lean"
  lines: "21-94"
  statement_hash: "71e5d867ac8f"
  proof_hash: "a2edda838cbf"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a complex embedding inducing that place. Let $`E'`$ be a field equipped with an $`E`$-algebra structure, let $`n`$ be a finite index set, and let $`\mu\colon (\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a group homomorphism. Let $`p`$ be a prime natural number and let $`\sigma\in\mathrm{Gal}(E'/E)`$ satisfy $`\sigma^p=1`$ and $`\sigma\ne1`$.

Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. This means that $`E`$ contains a primitive $`5040`$th root of unity, $`E'`$ is a CM number field and is Galois of prime degree over $`E`$, and some $`b\in\mathcal O_{E'}`$ satisfies $`\mathrm{Tr}_{E'/E}(b)=1`$. It also means that $`\ker\mu`$ is open, that $`\mu`$ is trivial on principal finite ideles, and that for every $`\eta\in(\mathbb A_{E,f})^\times`$,
```math
\mu(\eta\bar\eta)=1\quad\Longleftrightarrow\quad
\exists a\in E^\times\;\exists\xi\in(\mathbb A_{E',f})^\times,
\qquad \eta=a_f\mathrm{N}_{\mathbb A_{E'}/\mathbb A_E}(\xi).
```
Here $`a\mapsto a_f`$ denotes the principal finite idele and $`\mathrm{N}_{\mathbb A_{E'}/\mathbb A_E}`$ is the algebra norm on finite ideles. A bar denotes CM conjugation, including its induced action on finite adeles, and $`*`$ on matrices denotes conjugate transpose.

Put $`R=\mathbb A_{E',f}`$, let $`k\colon E'\to R`$ be the diagonal map, and write $`k_*`$ for its coefficientwise extension to polynomials. Let $`\widehat\sigma=\sigma_{\mathbb A_f}`$ be the automorphism of $`R`$ induced by $`\sigma`$, with coefficientwise extension $`\widehat\sigma_*`$. For $`S=E'`$ or $`R`$, write $`U_n(S)=\{g\in\mathrm{GL}_n(S):g^*g=I_n\}`$. Fix $`z\in R[X]`$ and $`\gamma'\in U_n(E')`$. Let $`P`$ be the characteristic polynomial of $`\gamma'`$ and assume that $`\sigma`$ fixes $`P`$ coefficientwise. Write $`P_k=k_*(P)`$ and set
```math
D=\ker\bigl(\mu\circ N_{E'/E}\bigr)\subseteq R^\times,
\qquad N=\prod_{i=0}^{p-1}\widehat\sigma_*^{\,i}(z).
```
Here $`\ker(\mu\circ N_{E'/E})`$ is the [kernel of the finite idele norm composed](../definitions/grh_norm_ker.md) with $`\mu`$. Assume that $`z`$ is a [norm root](../definitions/grh_is_norm_root.md) of $`P_k`$ for $`\widehat\sigma`$, $`p`$, $`D`$ and the parameter $`u=1`$. Explicitly, for every $`\Delta\in U_n(R)`$ with characteristic polynomial $`P_k`$, both of the following hold. For every $`m\in\mathbb N`$ and every $`A\in\mathrm{Mat}_m(R)`$ with $`P_k(A)=0`$, the determinant $`\det(z(A))`$ belongs to the image of $`D`$ in $`R`$. Also $`\Delta N(\Delta)^*=N(\Delta)`$. The scalar equation in the norm-root definition at this parameter is the identity $`0z=0`$.

For every $`\Gamma_0\in U_n(R)`$ with characteristic polynomial $`P_k`$, there exist $`w\in E'[X]`$ and $`c\in R[X]`$ with the following property. Set $`T(f)=z\widehat\sigma_*(f)`$ for $`f\in R[X]`$. For every $`x\in R[X]`$ such that $`k_*(w)T(c)=x`$, and every $`\Gamma\in U_n(R)`$ satisfying $`k_*(\mathrm{rad}P)(\Gamma)=0`$, the matrix $`x(\Gamma)`$ is invertible and, for every $`a\in\mathrm{Mat}_n(R)`$,
```math
a\,x(\Gamma)^*=x(\Gamma)\quad\Longrightarrow\quad a\,c(\Gamma)^*=c(\Gamma).
```
Here $`\mathrm{rad}P`$ is the product of the distinct monic irreducible factors of $`P`$, with empty product $`1`$.

## Proof

Fix $`\Gamma_0`$ with characteristic polynomial $`P_k`$. Since the evaluation of $`X`$ at $`\gamma'`$ is invertible, the coprimality criterion for invertibility of a polynomial in a matrix gives polynomials $`u,v\in E'[X]`$ with $`uP+vX=1`$. Write $`v_k=k_*(v)`$. For every $`\Delta\in U_n(R)`$ with $`P_k(\Delta)=0`$, evaluation of this Bézout identity gives $`v_k(\Delta)=\Delta^{-1}=\Delta^*`$. For $`f\in R[X]`$ define $`f^\dagger=\bar f\circ v_k`$, where $`\bar f`$ is obtained by conjugating the coefficients. The formula for the conjugate of a polynomial evaluated in an algebra gives
```math
f^\dagger(\Delta)=f(\Delta)^*.
```
By the formula for iterates of an endomorphism followed by multiplication, $`T^p(1)=N`$. Cayley–Hamilton gives $`P_k(\Gamma_0)=0`$, so the norm-root equation at $`\Gamma_0`$ shows that $`B=N-XN^\dagger`$ satisfies $`B(\Gamma_0)=0`$. Put $`d_0=|n|`$. The characteristic polynomial of $`B(\Gamma_0)`$ is $`X^{d_0}`$, so characteristic polynomial divisibility under polynomial evaluation gives $`P_k\mid B^{d_0}`$.

Let $`Q`$ be the finite set of distinct monic irreducible factors of $`P`$. For $`q\in Q`$, put $`L_q=E'[X]/(q)`$, let $`\alpha_q`$ be the class of $`X`$, and put $`R_q=\mathbb A_{L_q,f}`$. Each embedding $`\varphi\colon E'\to\mathbb C`$ respects CM conjugation, since complex embeddings preserve CM conjugation. Thus applying $`\varphi`$ entrywise to $`\gamma'`$ gives a complex unitary matrix. Every root of the coefficientwise image of $`q`$ is a root of that matrix's characteristic polynomial, since $`q\mid P`$ and characteristic polynomials commute with coefficient maps. Each such root consequently has absolute value $`1`$. The [finite-adele presentation of a CM extension generated by a root](grh_adjoin_root_cm_presentation.md), applied with parameter $`1`$, gives the CM field structure on $`L_q`$, the identity $`\alpha_q\bar\alpha_q=1`$, and a surjective $`R`$-algebra homomorphism
```math
\theta_q\colon R[X]\longrightarrow R_q,
\qquad f\longmapsto f(\alpha_q).
```
In this evaluation, $`\alpha_q`$ is embedded diagonally and the coefficients are carried to $`R_q`$ by the finite-adele map for $`L_q/E'`$. The kernel is $`(k_*(q))`$. The same presentation identifies the evaluation of a polynomial from $`E'[X]`$ with the diagonal image of its residue in $`L_q`$. In particular, $`v(\alpha_q)=\alpha_q^{-1}=\bar\alpha_q`$ by the Bézout identity. The conjugation formula in the presentation therefore gives $`\theta_q(f^\dagger)=\overline{\theta_q(f)}`$.

Because $`k_*(q)`$ divides $`P_k`$, the divisibility $`P_k\mid B^{d_0}`$ gives $`\theta_q(B)^{d_0}=0`$. The ring $`R_q`$ is reduced because its finite-place projections embed it into the product of the completion fields. Thus, writing $`N_q=\theta_q(N)`$ and using $`\alpha_q`$ also for its diagonal image, we obtain
```math
N_q=\alpha_q\overline{N_q}.
```

Put $`Z_q=\theta_q(z)`$. The finite-adele algebra $`R_q`$ is finite free over $`R`$. In a basis indexed by $`\{0,\ldots,m-1\}`$, let $`A_q`$ be the matrix of multiplication by $`\alpha_q`$. The polynomial $`P_k`$ annihilates $`A_q`$ because $`P(\alpha_q)=0`$. Evaluation of $`z`$ on $`A_q`$ gives the matrix of multiplication by $`Z_q`$. Applying the determinant clause of the norm-root condition at $`\Gamma_0`$ shows that its determinant is the image of an element of $`D`$. This determinant is the algebra norm of $`Z_q`$. Since the determinant is a unit, the multiplication operator is invertible by the adjugate formula. Its inverse applied to $`1`$ supplies a multiplicative inverse of $`Z_q`$. Hence $`Z_q\in R_q^\times`$, and transitivity of the finite-adele norm gives
```math
\mu\bigl(\mathrm{N}_{\mathbb A_{L_q}/\mathbb A_E}(Z_q)\bigr)=1.
```

The coefficient action of $`\sigma`$ permutes $`Q`$ because it preserves monicity and irreducibility and fixes $`P`$. Write $`\tau(q)=\sigma(q)`$. The equality $`\sigma^p=1`$ implies that every orbit has length $`1`$ or $`p`$. The field isomorphism $`g_q\colon L_q\to L_{\tau(q)}`$ obtained by applying $`\sigma`$ to polynomial representatives extends $`\sigma`$ and sends $`\alpha_q`$ to $`\alpha_{\tau(q)}`$. Write $`\widehat g_q`$ for its induced finite-adele map and define $`S_q\colon R_q\to R_{\tau(q)}`$ by $`S_q(b)=Z_{\tau(q)}\widehat g_q(b)`$. Each $`S_q`$ carries units to units. By the commutation of the coefficient maps with $`g_q`$ and its action on the root, polynomial evaluation gives
```math
\theta_{\tau(q)}(T(f))=S_q(\theta_q(f)).
```
In particular, on an orbit of length $`d`$ with representative $`q_0`$, write $`q_i=\tau^i(q_0)`$ for $`0\le i< d`$. The return map $`S_{q_{d-1}}\circ\cdots\circ S_{q_0}`$ sends $`\theta_{q_0}(f)`$ to $`\theta_{q_0}(T^d(f))`$.

Choose one representative $`q_0`$ per orbit. On an orbit of length $`p`$, the return map sends $`1`$ to $`N_{q_0}`$. Applying [self-adjointness after multiplication by a principal idele](grh_exists_star_principal_idele_mul_eq.md) to $`N_{q_0}=\alpha_{q_0}\overline{N_{q_0}}`$ gives $`y\in L_{q_0}^\times`$ such that $`y_fN_{q_0}`$ is self-adjoint. Set $`b_0=1`$ on this orbit.

On a fixed orbit, $`g_{q_0}`$ is an $`E`$-automorphism of $`L_{q_0}`$ that fixes $`\alpha_{q_0}`$. Its $`p`$th power fixes both $`E'`$ and $`\alpha_{q_0}`$ and therefore fixes $`L_{q_0}`$. Its restriction to $`E'`$ is the nonidentity $`\sigma`$, so its order is exactly $`p`$. The element $`\alpha_{q_0}`$ generates $`L_{q_0}`$ over $`E'`$. The preceding evaluation identity identifies $`S_{q_0}^p(1)`$ with $`N_{q_0}`$. We can thus apply [the existence of a self-adjoint finite idele from a cyclic norm condition](grh_exists_self_adjoint_of_norm.md) with $`g_{q_0}`$, $`\alpha_{q_0}`$ and the unit $`Z_{q_0}`$. Its norm-kernel hypothesis is the identity for $`\mu(\mathrm{N}_{\mathbb A_{L_{q_0}}/\mathbb A_E}(Z_{q_0}))`$ proved above, and its twisted-norm hypothesis is $`N_{q_0}=\alpha_{q_0}\overline{N_{q_0}}`$. The lemma supplies $`y\in L_{q_0}^\times`$ and $`b_0\in R_{q_0}^\times`$ such that $`\bar b_0\,y_f\,S_{q_0}(b_0)`$ is self-adjoint. In both orbit cases we have obtained $`y,b_0`$ for which $`\bar b_0`$ times the principal-idele multiple of the return-map value at $`b_0`$ is self-adjoint.

Prescribe a component $`b_{q_0}=b_0`$ at each representative and propagate it around the orbit by $`b_{q_i}=S_{q_{i-1}}(b_{q_{i-1}})`$ for $`1\le i< d`$. Prescribe a residue $`y`$ for $`w`$ in $`L_{q_0}`$ at the representative and the residue $`1`$ in $`L_{q_i}`$ at each of the other factors on the orbit. Distinct monic irreducible factors of $`P`$ are pairwise coprime in $`E'[X]`$, and their Bézout identities map to $`R[X]`$. The Chinese remainder theorem over $`E'[X]`$ gives a polynomial $`w`$ with the prescribed residues. The Chinese remainder theorem over $`R[X]`$, together with the surjections $`\theta_q`$ and their kernels, gives $`c`$ with $`\theta_q(c)=b_q`$ for all $`q`$.

Take any $`x=k_*(w)T(c)`$. At a factor $`q_i`$ with $`1\le i< d`$, the evaluation identity gives $`\theta_{q_i}(x)=b_{q_i}`$. This is a unit, and $`\overline{b_{q_i}}\theta_{q_i}(x)=\overline{b_{q_i}}b_{q_i}`$ is self-adjoint. At the representative $`q_0`$, the value $`\theta_{q_0}(x)`$ is $`y_f`$ times the return-map value at $`b_0`$. It is a unit because each step of the return map carries units to units. The choice of $`y,b_0`$ ensures that $`\overline{b_0}\theta_{q_0}(x)`$ is self-adjoint. These identities hold on every orbit.

The product map with coordinates $`\theta_q`$ identifies $`R[X]/(k_*(\mathrm{rad}P))`$ with $`\prod_{q\in Q}R_q`$. Indeed the ideals $`(k_*(q))`$ are pairwise comaximal, so their intersection is their product, generated by $`k_*(\mathrm{rad}P)`$. The component identities show that the class of $`x`$ is a unit and that the classes of $`c^\dagger x`$ and $`x^\dagger c`$ agree. The argument includes $`Q=\varnothing`$, when the quotient and the empty product are both the zero ring.

Finally, let $`\Gamma\in U_n(R)`$ satisfy $`k_*(\mathrm{rad}P)(\Gamma)=0`$. Evaluation at $`\Gamma`$ factors through this quotient, so it sends the class of $`x`$ to a unit $`x(\Gamma)`$. Since $`\mathrm{rad}P`$ divides $`P`$, we also have $`P_k(\Gamma)=0`$. The formula for $`f^\dagger(\Gamma)`$ now gives $`c(\Gamma)^*x(\Gamma)=x(\Gamma)^*c(\Gamma)`$. Write $`C=c(\Gamma)`$ and $`M=x(\Gamma)`$. Both are evaluations of polynomials in $`\Gamma`$ with central coefficients, so $`CM=MC`$. If $`aM^*=M`$, then
```math
(aC^*)M=a(M^*C)=MC=CM.
```
Right cancellation of the invertible matrix $`M`$ gives $`aC^*=C`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/WeilDataExtension.lean#L21-L94)

```lean
/-- For a step E'/E, σ ≠ 1, σ^p = 1, z a root for P = σP = charpoly γ': some rational w and
adelic c make x = w·z·σc invertible at each adelic unitary γ killed by rad P, and a·x(γ)* =
x(γ) implies a·c(γ)* = c(γ). -/
lemma exists_global_root {E E' n} [Field E] [CMType E] [Field E'] [Algebra E E'] [Fintype n]
    {p μ} {σ : Gal(E'/E)} [Fact p.Prime] (ho : σ ^ p = 1) (hσ : σ ≠ 1) [hμ : IsStep (E := E) E' μ]
    {z} {γ' : U (n := n) 1} : let k := algebraMap E' _; let P := γ'.1.1.charpoly; σ • P = P →
    IsNormRoot n (adeleMap σ) p 1 (normKer _ μ) (P.map k) z → ∀ {γ : Gf _ n}, γ.1.1.charpoly =
      P.map k → let T c := z * mapRingHom (adeleMap σ.toRingHom) c; ∃ w c, ∀ x, .map k w * T c = x →
        ∀ γ : Gf _ n, aeval γ.1.1 ((radical P).map k) = 0 → IsUnit (aeval γ.1.1 x) ∧
        IsRootQuotient γ x ≤ IsRootQuotient γ c := by
  intro k P hγ hz γ e T
  obtain ⟨⟨_, v, hv⟩, hI⟩ := @id (IsCoprime P X) (isUnit_aeval_iff_isCoprime.1 (by simp)), fun {q} ↦
    mem_primeFactors.trans (P.mem_normalizedFactors_iff (p := q) (charpoly_monic _).ne_zero)
  have cj {γ : Gf E' n} (h : aeval γ.1.1 (P.map k) = 0) := by
    simpa [← aeval_comp, star, by simpa using left_inv_eq_left_inv γ.2 (by
      simpa [h] using congr(aeval γ.1.1 (map k $hv)))] using star_aeval (R := 𝔸f E') γ.1.1
  let τ := (toPerm σ).subtypePermOfFintype fun q h ↦ hI.2 ((hI.1 h).imp
    (.map (toMulEquiv _ σ)) (.imp (by simp [smul_eq_map]) (hγ ▸ map_dvd (toMulEquiv _ σ) ·)))
  have C S [CommRing S] f := pairwise_primeFactors_isRelPrime (a := P).imp fun _ _ ↦
    (·.isCoprime.map (mapRingHom (S := S) f))
  have crt {S} [CommRing S] f := exists_forall_sub_mem_ideal
    (((C S f).subtype _).mono fun _ _ ↦ (isCoprime_span_singleton_iff ..).2)
  have := e.symm.dvd.trans (charpoly_dvd_charpoly_aeval_comp (T^[p] 1 - X *
    ((T^[p] 1).map conj).comp (v.map k)))
  choose hq hm hP using fun q ↦ (hI.1 (Subtype.prop q)).imp_left Fact.mk
  let θ (q : primeFactors P) := aeval (R := 𝔸f E') (root q.1 : 𝔸f (AdjoinRoot q.1))
  choose _ h₁ sur ker F hβ using fun q ↦ adjoinRoot_cm_presentation (hm q) 1 (fun φ x h ↦ mod_cast
    (spectrum_subset_unitary_of_mem_unitary (U_one_mem_unitaryGroup ((U.map φ) γ'))
      (mem_spectrum_of_isRoot_charpoly ((isRoot_of_mem_roots h).dvd
        ((charpoly_map ..).substr (map_dvd φ (hP q)))))).2) (refl (θ q)) (.refl k)
  choose d hd e₀ using fun q ↦ (hz.2 _ e).1 _ (leftMulMatrix (Module.finBasis ..) (θ q X))
    (by simp [aeval_algHom_apply, *, mk_eq_zero.2])
  simp [← cj (e ▸ aeval_self_charpoly _), aeval_algHom_apply, ← norm_eq_matrix_det, by simpa [←
    (by rw [iterate_mul_apply, map_one, mul_one]; with_unfolding_all rfl : T^[p] 1 =
    twistedNorm (.map (adeleMap σ)) p z)] using (hz.2 γ e).2, mem_span_singleton] at this crt e₀ h₁
  have hu q := lmul_isUnit_iff.1 ((LinearMap.isUnit_iff_isUnit_det _).2 ⟨_, e₀ q⟩)
  have hw q := left_inv_eq_right_inv (by simpa [hP, mk_eq_zero.2] using congr(mk q $hv)) (h₁ q)
  let g {q q'} (h : τ q = q') := mapAlgEquiv σ q q' (.of_eq (smul_eq_map E' σ ▸ congr($h)))
  have hT {q q'} h f : θ q' (T f) = θ q' z * adeleMap (@g q q' h) (θ q f) := by
    simp [θ, g, T, aeval_def, hom_eval₂, eval₂_map, algebraMap_eq_finAdeleIncl, RingHom.comp]
  choose y c₁ h₂ h₄ using fun q ↦ show ∃ y c, IsUnit (θ q c) ∧ IsSelfAdjoint
      (star (θ q c) * ((principalIdele y).1 * θ q (T^[period τ q] c))) by
    have i := isReduced_of_injective (RingHom.pi (evalAt (E :=
      AdjoinRoot q.1))) DFunLike.coe_injective
    cases' by simpa [← ker, *, map_X k ▸ F q X] using (map_dvd k (hP q)).trans this with N
    obtain f | rfl := (eq_or_ne (τ q) q).imp_right
      (minimalPeriod_eq_prime (by simp [τ, ← toPermHom_apply, ← map_pow, *] : (τ ^ p) q = _))
    have ⟨hg, hx⟩ : Semiconj (of q.1) σ (g f) ∧ g f (root _) = root _ := by simp [g, Semiconj]
    have := orderOf_eq_prime (coe_toAlgHom_injective (by ext <;> simp [iterate_fixed, ← coe_pow σ,
      ← hg.iterate_right p _, *]) : g f ^ p = 1) fun h ↦ hσ (ext (coe_injective' <| h ▸ hg ·))
    simpa [hT f, period_eq_one_iff.2, *, (sur _).exists, mul_assoc] using
      hμ.exists_selfAdjoint_of_norm hx
      adjoinRoot_eq_top (hu q).unit (.trans congr(μ $(by ext; simp [*])) (hd q))
      (by simpa [*, Semiconj.iterate_right (gb := (_ * adeleMap _ ·)) (hT f) p _] using! N)
    peel exists_star_principalIdele_mul_eq _ N using ⟨1, by simpa⟩
  let r q := @invFun _ _ ⟨q⟩ (periodicOrbit τ) (periodicOrbit τ q)
  choose e j J hr using by simpa [periodicOrbit] using (by simp [r, τ.injective.mem_periodicPts,
    invFun_eq, periodicOrbit_apply_eq] : ∀ q, r (τ q) = r q ∧ q ∈ periodicOrbit τ (r q))
  obtain ⟨⟨c, Y⟩, w, W⟩ := crt k fun q ↦ T^[j q] (c₁ (r q)),
    crt (.id _) fun q ↦ surjInv mk_surjective (y q ^ 0 ^ j q).1
  use w, c, fun x X γ h ↦ (crt k fun q ↦ surjInv (sur q) (θ q x)⁻¹ʳ).elim fun d hd ↦ ?_
  simp [← ker, ← mk_eq_mk, surjInv_eq] at W Y hd
  choose H G using @id (∀ q, IsUnit (θ q x) ∧ IsSelfAdjoint (star (θ q c) * θ q x))
      ((reindex_equiv τ).1.2 fun q ↦ by
    simp_rw [← X, map_mul, hT rfl, Y, ← hT, ← iterate_succ_apply', F, W]
    rw [iterate_injOn_Iio_minimalPeriod (J _) ((j q).succ.mod_lt (J _).pos)
      (by simp [↓iterate_succ', ↓← hr, e]), e, congrArg τ (hr q), ← iterate_succ_apply' τ]
    use .mul (.map _ ⟨_ ^ _, rfl⟩) ((j q).succ.rec (h₂ _) fun _ _ ↦ by simp [*, -hr, iterate_succ',
      -iterate_succ, IsUnit.map]), (Nat.eq_or_lt_of_le (J q)).elim (by
      rw [·, iterate_minimalPeriod]; simpa using! (h₄ _))
      (by simp [Nat.mod_eq_of_lt ·, -iterate_succ]))
  have K (f g : (𝔸f E')[X]) := by
    simpa [Subtype.forall', ← ker] using (aeval_eq_zero_of_dvd_aeval_eq_zero · h) ∘ (map_prod
      (mapRingHom k) ..).dvd.trans ∘ Finset.prod_dvd_of_coprime (C _ k) (z := f - g)
  use .of_mul_eq_one _ (by simpa [*, inverse] using K (x * d) 1), fun a b ↦ by rw [IsRootQuotient,
    cj, K _ (_ * (c * d)), map_mul, ← mul_assoc, ← cj, b, ← map_mul, mul_left_comm, K] <;> simp [*,
    -hr, -Y, K _ 0, ← mul_assoc, mul_inverse_cancel_right, (star_star_mul ..).symm.trans (G _)]
```
