---
type: lemma
title: "Triangle cost for Tate-twisted Selmer cocycles"
status: draft
source:
  kind: note
depends_on: [grh_mem_selmer_module_iff, grh_add_conj_gal_mem_even_classes, grh_mem_obeying, grh_apply_eq_zero_of_cyclotomic_gp, grh_exists_induces_place, grh_selmer_module_mono, grh_cyc_inv_with_conj_inv, grh_mem_selmer_module_of_tame_eq_zero]
uses_definitions: [grh_is_prime_triangle, grh_selmer_module, grh_obeying, grh_crys_rels, grh_sha_odd, grh_has_triangle_cost, grh_with_conj_inv, grh_sha_local_set, grh_the_prime, grh_unram_cm_field, grh_place_over, grh_conj_gal_2, grh_is_new_places, grh_zf_at, grh_places_dividing, grh_cyc_inv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hasTriangleCost_tateTwist"
  module: "New.Selmer.TateTwistSteps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TateTwistSteps.lean"
  lines: "28-60"
  statement_hash: "ee411ad72493"
  proof_hash: "cfb3bd9f36a1"
---

## Statement

Let $`\ell`$ be prime, let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure, and let $`E`$ be a CM number field with a chosen embedding in $`\Omega`$, containing a primitive $`5040`$th root of unity. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed $`\overline{\mathbb Q}_\ell`$. Write $`G=\mathrm{Gal}(\Omega/E)`$, let $`g\mapsto g^{\mathsf c}=\mathsf c g\mathsf c`$ be the automorphism of $`G`$ given by [conjugation](../definitions/grh_conj_gal_2.md) by the chosen complex conjugation $`\mathsf c`$, and let $`\chi:G\to\mathbb Z_\ell^\times`$ be the cyclotomic character. For a map $`z`$ on $`G`$ write $`z^{\mathsf c}(g)=z(g^{\mathsf c})`$. For $`r\in\mathbb N`$, write $`\alpha_r(g)`$ for the image of $`\chi(g)^{-r}`$ in $`O`$ and put $`d_r(g)=\alpha_r(g)-1`$.

Let $`J`$ be a finite linearly ordered set. Fix $`\nu,t,h,c\in\mathbb N`$, a family $`w:J\to\Sigma_f`$ of finite places of $`E`$, two families $`\tau,\phi:J\to G`$, an element $`\gamma\in G`$, and an order-preserving map $`\mathrm{ty}:J\to\{r\in F_t\mid r>0\}`$, where $`F_t=\{r\in\mathbb N\mid r< t\}`$. Let $`e\in F_t`$ and put $`B=O/\ell^\nu O`$. Identify functions with values in $`B^{\mathbf 1}`$, for a one-point index set $`\mathbf 1`$, with functions with values in $`B`$ by evaluation at the unique point.

Write $`\Sigma_\ell`$ for the finite places of $`E`$ above $`\ell`$. For a set $`U`$ of finite places, let $`\mathrm{Sel}_r(U)`$ be the $`O`$-module of locally constant maps $`z:G\to B`$ satisfying $`z(gg')=z(g)+\alpha_r(g)z(g')`$ for all $`g,g'\in G`$ and vanishing on every inertia group at every place of $`\Omega`$ above a finite place outside $`U`$. For $`L\subseteq G`$, let $`V(L)`$ be the submodule of maps vanishing on $`L`$. Let $`L_r`$ be the union, over all valuation subrings $`A`$ of $`\Omega`$ above $`\ell`$, of the inertia groups $`I_A`$ if $`r=0`$, and of the groups $`D_A\cap\ker\chi`$ if $`r>0`$, where $`D_A`$ is the decomposition group of $`A`$. Let $`X_r=Z^{1,-}_{\ell,r,\nu}`$ be the [odd Selmer submodule](../definitions/grh_sha_odd.md), consisting of $`z\in\mathrm{Sel}_r(\Sigma_\ell)\cap V(L_r)`$ with the additional condition $`z^{\mathsf c}=-z`$ when $`r>0`$. For a set $`U`$ of finite places, the set $`\mathcal E_r(U)`$ of even classes consists of those $`z\in\mathrm{Sel}_r(\Sigma_\ell\cup U\cup\overline U)\cap V(L_1)`$ with $`z^{\mathsf c}=z`$, where $`\overline U`$ is the set of complex conjugates of places in $`U`$.

Assume that $`(\nu,w,\tau,\phi,\gamma,t,\mathrm{ty},h,c)`$ form a [prime triangle](../definitions/grh_is_prime_triangle.md). This imposes the following conditions, with the Selmer modules and even classes formed over the coefficient ring quantified in each condition.

- For every $`j\in J`$, $`w_j\notin\Sigma_\ell`$, $`\phi_j`$ fixes the $`\ell^\nu`$th roots of unity, and $`\tau_j`$ is the chosen tame generator at some place of $`\Omega`$ above $`w_j`$, in the sense of [new places](../definitions/grh_is_new_places.md).
- There exists a finite subset $`s\subseteq G`$ with $`(|J|+|s|)h\le c`$ such that, for every coefficient ring of the specified kind and every $`r\in\mathbb N`$, each $`z\in\mathrm{Sel}_r(\Sigma_\ell)`$ that vanishes on $`s`$ is zero.
- For every $`r\in F_t`$, the product in $`\mathbb Z_\ell`$ of $`\chi(\gamma)^{-r}-\chi(\gamma)^{-k}`$ over $`k\in F_t\setminus\{r\}`$ divides $`\ell^h`$.
- For every coefficient ring of the specified kind and every $`j\in J`$, put $`r=\mathrm{ty}(j)`$. If $`z\in\mathcal E_r(w(J))`$ satisfies $`z(\tau_i)=0`$ for every $`i< j`$, and $`z(\phi_i)=0`$ for every $`i< j`$ with $`\mathrm{ty}(i)=r`$, then $`\ell^h z(\tau_j)=0`$.
- For every coefficient ring of the specified kind and every positive $`r\in F_t`$, one has $`4d_r(\gamma)^2\mid\ell^h`$ in that ring. For every $`z\in\mathcal E_r(\varnothing)`$ with $`z(\phi_j)=0`$ for all $`j`$ of type $`r`$, one has $`d_r(\gamma)\,2z(g)=d_r(g)\,2z(\gamma)`$ for every $`g\in G`$.

Let $`Z`$ be an $`O`$-submodule of the space of maps $`G\to B`$ such that $`Z\subseteq\mathrm{Sel}_e(\Sigma_\ell\cup w(J)\cup\overline{w(J)})`$. Assume that for every $`z\in Z`$ and every $`m\in B`$, if $`z(g)=d_e(g)m`$ for all $`g\in G`$, then $`d_e(\gamma)z(g)=0`$ for all $`g\in G`$.

For each $`v\in\Sigma_\ell`$, take the [chosen place](../definitions/grh_place_over.md) $`A_v`$ of $`\Omega`$ over $`v`$ and the corresponding local chart $`\iota_{\ell,v}`$. Let $`R_e=\mathrm{Rel}_f(O(-e))^\perp_B`$ be the submodule of maps $`G\to B`$ [obeying](../definitions/grh_obeying.md) every [global extension of a local crystalline cocycle relation](../definitions/grh_crys_rels.md) for the Tate twist $`O(-e)`$. Explicitly, a map $`z:G\to B`$ lies in $`R_e`$ if, for each such $`v`$, it satisfies every finitely supported $`O`$-linear relation on $`D_{A_v}`$ that holds on all integral crystalline cocycles of $`D_{A_v}`$ with action $`\alpha_e`$ on $`O`$. A relation with coefficients $`a_s\in O`$ acts by $`z\mapsto\sum_{s\in D_{A_v}}a_s z(s)`$. Write $`\mathrm{length}_O`$ for module length with values in $`\mathbb N\cup\{\infty\}`$. Suppose $`b\in\mathbb N\cup\{\infty\}`$ satisfies

```math
\mathrm{length}_O\bigl(Z/(Z\cap R_e)\bigr)+\mathrm{length}_O(X_e)\le b.
```

Put $`I=\{j\in J\mid\mathrm{ty}(j)=e\}`$ and $`C=\ell^h\in O`$. For $`u=\tau,\phi`$, set $`u_{j,\mathrm{true}}=u_j`$ and $`u_{j,\mathrm{false}}=(u_j^{\mathsf c})^{-1}`$, the [identity-or-conjugate-inverse families](../definitions/grh_with_conj_inv.md). Then $`Z`$ has [triangle cost](../definitions/grh_has_triangle_cost.md) at most $`b`$ for these two extended families, $`I`$ and $`C`$. In full, there exists $`L\subseteq G`$ with both of the following properties.

- For every $`j\in I`$ and $`z\in Z\cap V(L)`$, suppose that for every $`i< j`$ the two $`\tau`$-values $`z(\tau_{i,\mathrm{true}})`$ and $`z(\tau_{i,\mathrm{false}})`$ agree, and that the two $`\phi`$-values $`z(\phi_{i,\mathrm{true}})`$ and $`z(\phi_{i,\mathrm{false}})`$ agree whenever $`i\in I`$. Then $`Cz(\tau_{j,\mathrm{true}})=Cz(\tau_{j,\mathrm{false}})`$.
- For every $`O`$-submodule $`S\subseteq Z\cap V(L)`$, suppose that every $`z\in S`$ vanishes at $`\tau_{j,\epsilon}`$ for all $`(j,\epsilon)\in J\times\{\mathrm{true},\mathrm{false}\}`$ and has equal $`\phi`$-values at the two indices over each $`j\in I`$. With $`S[C]=\{z\in S\mid Cz=0\}`$, one then has

```math
\mathrm{length}_O\bigl(Z/(Z\cap V(L))\bigr)+\mathrm{length}_O\bigl(S/S[C]\bigr)\le b.
```

## Proof

Take $`L=L_e`$. Every $`z\in Z`$ obeys the cocycle identity by [membership in the Selmer module](grh_mem_selmer_module_iff.md), so the value of an additive cocycle at an inverse gives $`z(g^{-1})=-\alpha_e(g^{-1})z(g)`$. At the index $`(i,\mathrm{false})`$, [the inverse cyclotomic character at new places and their conjugate inverses](grh_cyc_inv_with_conj_inv.md) gives $`\alpha_e((\tau_i^{\mathsf c})^{-1})=1`$ and $`\ell^\nu\mid\alpha_e((\phi_i^{\mathsf c})^{-1})-1`$ in $`O`$. Since every multiple of a generator annihilates the quotient by its principal ideal, the second scalar difference acts by zero on $`B`$. Consequently, for $`u=\tau`$ and $`u=\phi`$ alike,

```math
z(u_{i,\mathrm{true}})-z(u_{i,\mathrm{false}})=z(u_i)+z(u_i^{\mathsf c}).
```

For the first property, fix $`j\in I`$ and $`z\in Z\cap V(L)`$ satisfying the earlier equalities. Since $`\mathrm{ty}(j)=e`$, the exponent $`e`$ is positive. Since [the sum of a Tate-twisted Selmer cocycle and its conjugate is even](grh_add_conj_gal_mem_even_classes.md), $`y=z+z^{\mathsf c}`$ lies in $`\mathcal E_e(w(J))`$. The displayed identity turns the earlier $`\tau`$-equalities into $`y(\tau_i)=0`$ for every $`i< j`$ and the required earlier $`\phi`$-equalities into $`y(\phi_i)=0`$ for every $`i< j`$ with $`\mathrm{ty}(i)=e`$. The step condition of the prime triangle gives $`\ell^h y(\tau_j)=0`$. Here natural-number scalar multiplication agrees with multiplication by the image of $`\ell^h`$ in $`O`$. Applying the displayed identity at $`j`$ gives the required equality after multiplication by $`C`$.

To bound the first length in the second property, take $`z\in Z\cap R_e`$ and $`g\in L_e`$. Choose a valuation subring $`A`$ witnessing membership in $`L_e`$, so $`A`$ has valuation of $`\ell`$ strictly less than $`1`$. Since $`\ell\ne 0`$, a nontrivial valuation on an algebraic extension of a number field lies over a finite place, which supplies a finite place $`v`$ of $`E`$ below $`A`$. By the criterion for valuation below one for natural numbers at a finite place, $`v\in\Sigma_\ell`$. By Galois transitivity on valuation subrings above a finite place, there is an $`x\in G`$ with $`xA=A_v`$. Set $`s=xgx^{-1}`$. The element $`g`$ belongs to $`D_A`$ in either branch of the definition of $`L_e`$, so conjugation carrying decomposition group elements to the translated valuation subring gives $`s\in D_{A_v}`$. If $`e=0`$, then $`g`$ is in inertia at $`A`$. Inertia means being a $`1`$-Frobenius, so conjugation of Frobenius elements transports it to $`s`$ at $`A_v`$. In particular, $`s`$, viewed as an element of $`D_{A_v}`$, satisfies the inertia condition for the action of $`D_{A_v}`$. If $`e>0`$, then $`\chi(g)=1`$, and $`\chi(s)=1`$ because $`\chi`$ has abelian target. Thus $`\alpha_e(g)=\alpha_e(s)=1`$ in both cases.

Every integral crystalline cocycle at the chosen place $`A_v`$ vanishes at $`s`$. Indeed, the coefficient lattice $`O`$ is finite and free over $`\mathbb Z_\ell`$, and the local cyclotomic action on a rank-one Tate twist identifies its $`D_{A_v}`$-action with the negative $`e`$th power of the local cyclotomic character under the local chart $`\iota_{\ell,v}`$. The representation acts as the identity at $`s`$ because $`\alpha_e(s)=1`$. Suppose $`e=0`$. Write $`\mathcal O_\ell`$ for the valuation ring of $`\overline{\mathbb Q}_\ell`$. The chart pulls $`\mathcal O_\ell`$ back to $`A_v`$, and its [open embedding of decomposition groups](grh_exists_induces_place.md) satisfies $`j_v(s)(\iota_{\ell,v}(a))=\iota_{\ell,v}(s(a))`$ for every $`a\in\Omega`$. Thus $`\iota_{\ell,v}`$ induces an embedding of residue fields intertwining $`s`$ and $`j_v(s)`$. This embedding is onto: the zero residue class is the image of $`0\in A_v`$, and any nonzero residue class $`a`$ in the residue field $`\overline{\mathbb F}_\ell`$ of $`\mathcal O_\ell`$ has finite multiplicative order $`m`$ coprime to $`\ell`$. The polynomial $`X^m-1\in\mathcal O_\ell[X]`$ has derivative $`mX^{m-1}`$, which is nonzero at $`a`$ modulo the maximal ideal of $`\mathcal O_\ell`$ since $`\ell\nmid m`$ and $`a\ne 0`$; by Hensel's lemma (applied in a finite extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$ whose residue field contains $`a`$), $`a`$ lifts to a root $`\zeta\in\mathcal O_\ell`$ of $`X^m-1`$. Because $`\Omega`$ is algebraically closed of characteristic $`0`$, it contains all $`m`$ distinct roots of $`X^m-1`$, so the injective field homomorphism $`\iota_{\ell,v}`$ maps them bijectively onto the $`m`$ roots of $`X^m-1`$ in $`\overline{\mathbb Q}_\ell`$; hence $`\zeta=\iota_{\ell,v}(\tilde\zeta)`$ for some $`\tilde\zeta\in\Omega`$, and $`\tilde\zeta\in A_v`$ since $`\iota_{\ell,v}`$ pulls $`\mathcal O_\ell`$ back to $`A_v`$. Thus the residue class of $`\tilde\zeta`$ maps to $`a`$, establishing surjectivity. Since $`s`$ fixes the residue field of $`A_v`$, $`j_v(s)`$ fixes the entire residue field of $`\mathcal O_\ell`$. Its inverse also fixes that field and preserves $`\mathcal O_\ell`$ by uniqueness of the extension of the $`\ell`$-adic valuation. Hence $`(j_v(s),0)`$ is a Weil pair. These are the hypotheses of [the vanishing of crystalline cocycles at elements acting trivially in a cyclotomic representation](grh_apply_eq_zero_of_cyclotomic_gp.md). Hence evaluation at $`s`$ is a relation on the module $`Z^1_f(D_{A_v},O(-e))`$ of [crystalline cocycles](../definitions/grh_zf_at.md), represented by the finitely supported coefficient function with value $`1`$ at $`s`$ and zero elsewhere. Its image under the inclusion $`D_{A_v}\hookrightarrow G`$ belongs to $`\mathrm{Rel}_f(O(-e))`$. Since $`z\in R_e`$, [membership in the submodule of solutions to a set of relations](grh_mem_obeying.md) gives $`z(s)=0`$ in $`B`$. Applying the cocycle identity to $`gx^{-1}=x^{-1}s`$ now gives

```math
z(g)+\alpha_e(g)z(x^{-1})=z(x^{-1})+\alpha_e(x^{-1})z(s).
```

The equality $`\alpha_e(g)=1`$ and the vanishing of $`z(s)`$ imply $`z(g)=0`$. We have proved $`Z\cap R_e\subseteq Z\cap V(L_e)`$. The resulting quotient map $`Z/(Z\cap R_e)\to Z/(Z\cap V(L_e))`$ is surjective, so

```math
\mathrm{length}_O\bigl(Z/(Z\cap V(L_e))\bigr)\le\mathrm{length}_O\bigl(Z/(Z\cap R_e)\bigr).
```

The inequality follows from monotonicity of module length under surjections.

Now fix $`S`$ as in the second property. For each $`z\in S`$, the vanishing at all $`\tau_{j,\epsilon}`$ lets us [remove the new ramification by vanishing on tame generators](grh_mem_selmer_module_of_tame_eq_zero.md) and put $`z`$ in $`\mathrm{Sel}_e(\Sigma_\ell)`$. The set inclusion required by that result is equality with the original allowed set $`\Sigma_\ell\cup w(J)\cup\overline{w(J)}`$, and its representation hypothesis holds because $`\chi(g)=1`$ implies $`\alpha_e(g)=1`$. If $`e=0`$, membership in this smaller Selmer module and vanishing on $`L_0`$ give $`S\subseteq X_0`$. It follows that $`\mathrm{length}_O(S/S[C])\le\mathrm{length}_O(X_0)`$ by monotonicity under quotients and submodules.

Suppose $`e>0`$. Define the $`O`$-linear map $`F(z)=z^{\mathsf c}-z`$. For each $`z\in S`$, the evenness of the sum of a cocycle and its conjugate, applied with the empty auxiliary set, puts $`y=z+z^{\mathsf c}`$ in $`\mathcal E_e(\varnothing)`$. The allowed set in that definition is $`\Sigma_\ell`$, and $`L_1=L_e`$. Thus $`y`$ and $`z`$ both belong to $`\mathrm{Sel}_e(\Sigma_\ell)\cap V(L_e)`$, as does $`F(z)=y-2z`$. Since conjugation by $`\mathsf c`$ is an involution, we have $`F(z)^{\mathsf c}=-F(z)`$. Therefore $`F`$ maps $`S`$ into $`X_e`$.

Take $`z\in S`$ with $`F(z)=0`$. Then $`y=2z`$. For each $`j\in I`$, equality of the two $`\phi`$-values of $`z`$ and the identity at the start of the proof imply $`y(\phi_j)=0`$. The coboundary condition of the prime triangle applies to $`y`$ at exponent $`e`$. Substituting $`y=2z`$ gives

```math
4d_e(\gamma)z(g)=d_e(g)\,4z(\gamma)\qquad(g\in G).
```

The cocycle $`4d_e(\gamma)z`$ belongs to $`S`$ and therefore to $`Z`$. The displayed identity expresses it as the coboundary defined by $`m=4z(\gamma)`$. The hypothesis on coboundaries in $`Z`$ now gives $`4d_e(\gamma)^2z=0`$. The same triangle condition gives $`4d_e(\gamma)^2\mid C`$ in $`O`$, hence $`Cz=0`$. Thus $`\ker(F|_S)\subseteq S[C]`$. The quotient $`S/\ker(F|_S)`$ is isomorphic to the image of $`F|_S`$ in $`X_e`$ and surjects onto $`S/S[C]`$. Consequently $`\mathrm{length}_O(S/S[C])\le\mathrm{length}_O(X_e)`$, as in the relative length inequality under an injective induced map, with target relative to the zero submodule.

In both cases, adding the two length bounds and applying the assumed bound by $`b`$ proves the second property. Together the two properties show that $`Z`$ has triangle cost at most $`b`$, with witness $`L_e`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/TateTwistSteps.lean#L28-L60)

```lean
/-- Assume `IsPrimeTriangle`. Let Z be a module of cocycles of O(−e)/ℓ^ν unramified off ℓ, the
w_j, w̄_j, whose coboundaries are killed by cyc(γ)^{−e} − 1. If b bounds its local loss at ℓ
plus length `shaOdd`, `HasTriangleCost` holds with ℓ^h, b. -/
lemma hasTriangleCost_tateTwist [Fintype J] [LinearOrder J] {ν w τ φ t γ h c} {e : Fin t} {ty : J →o
  _} (tri : IsPrimeTriangle ν w τ φ γ t ty h c) {Z : Submodule O _} (N : Z ≤ selmerModule (tateTwist
  ℓ E O e) (placesDividing E ℓ ∪ .conjClosure (.range w)) ∅ (QuotSpan (ℓ ^ ν : ↑O))) (H : ∀ c ∈ Z,
  ∀ m, (∀ g, c g = (cycInv ℓ E O g ^ e.1 - 1) • m) → ∀ g, (cycInv ℓ E O γ ^ e.1 - 1) • c g = 0) {b}
  (hb : relLength Z (obeying (crysRels (tateTwist ℓ E O e)) _) + length O (shaOdd ℓ E O e ν) ≤ b) :
  HasTriangleCost Z (withConjInv τ) (withConjInv φ) {j | (ty j).1 = e}
  (ℓ ^ h) b := have C {z} k := (mem_selmerModule_iff.1 (@N z k)).1
  have F j := by simpa using
    (tri.isNewPlaces.cycInv_withConjInv O (j, false)).imp_right (smul_quot_eq_zero_of_dvd <| · e)
  ⟨shaLocalSet ℓ E e, fun j hj z k ↦ by
    cases (mem_filter.1 hj).2
    simpa [F, cocycle_apply_inv (C k.1), ← Nat.cast_smul_eq_nsmul O] using
      tri.step O j _ (add_conjGal_mem_evenClasses (ty j).2.ne' ⟨N k.1, k.2⟩), fun S hS a ↦
  have K {z} k := tri.isNewPlaces.mem_selmerModule_of_tame_eq_zero (N (hS k).1) (a z k).1 .rfl
  hb.trans' (add_le_add (relLength_le_of_inj 1 (by simp) fun _ k l g ⟨_, h, a⟩ ↦ by
    let ⟨v, p⟩ := exists_isPlaceOver_of_val_ne_one E NeZero.out h.ne
    let ⟨x, n⟩ := p.exists_smul Gal(Ω/E) v.isPlaceOver_placeOver
    split_ifs at a with i <;> have d := n ▸ conj_mem_decompGroup_smul a.1 <;> simpa [← mul_assoc,
      C k g, a, i, by simpa using mem_obeying.1 l _ ⟨_, ⟨⟨v, p.valuation_natCast_lt_one_iff.1 h⟩,
      rfl⟩, .single ⟨_, d⟩ 1, fun z y ↦ by simp [crysCocycles.apply_eq_zero_of_cyclotomicGp (𝒥 :=
      _) (tateTwist_smul e) y (s := ⟨_, d⟩) (ext (by simp [*])) fun c ↦
      (localChart ..).isWeilPair_zero_iff.2 (n ▸ IsFrob.conj (by tauto) x :)], rfl⟩] using
      C k x⁻¹ (x * g * x⁻¹)) ((relLength_bot _).le.trans' (if n :
    e.1 = 0 then relLength_mono (fun z k ↦ ⟨⟨(hS k).2, by simp [n]⟩,
    K k⟩) bot_le else have A {z} k :=
      add_conjGal_mem_evenClasses (S := ∅) n ⟨selmerModule_mono (@K z k) .rfl, (hS k).2⟩
    (tri.coboundary O ⟨e, by omega⟩).elim fun D L ↦ D.elim fun q t ↦
      relLength_le_of_inj (funLeft _ _ conjGal - 1) (fun z k ↦ ⟨⟨sub_mem ((add_mem_cancel_left
      (hS k).2).1 (by simpa [shaLocalSet, n] using (A k).2.2)) (hS k).2, by simp⟩,
      sub_mem ((add_mem_cancel_left (K k)).1 (selmerModule_mono (A k).1 .rfl)) (K k)⟩) fun
    z k v ↦ funext fun g ↦ by linear_combination (norm := (simp [-funext_iff]; module)) q • H _ (hS
      (S.smul_mem _ (by simp [add_mem, k]))).1 _ ((sub_eq_zero.1 v : _ ∘ _ = z) ▸ L _ (A k) (by
      simpa [cocycle_apply_inv (C (hS k).1), F, Subtype.ext_iff] using (a z k).2)) g + t • z g)))⟩
```
