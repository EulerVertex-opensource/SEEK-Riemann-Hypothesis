---
type: lemma
title: "Local properties of a Galois representation under a character twist"
status: draft
source:
  kind: note
depends_on: [grh_linear_frob_apply, grh_base_change_linear_frob]
uses_definitions: [lib_amax_bmax, grh_the_prime, grh_padic_iso, grh_is_finite_type_at, grh_is_good_at, grh_jumps_rel_at, grh_has_jumps_at, grh_poly_kills_at, grh_jump, grh_is_completion_group, grh_is_pot_crys, grh_linear_frob, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "local_clauses_twist"
  module: "Lib.PadicHodge.Characters.UnramifiedPeriods"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/UnramifiedPeriods.lean"
  lines: "81-99"
  statement_hash: "79dc8ec4ba02"
  proof_hash: "308665fad8c3"
---

## Statement

Let $`\ell`$ be a prime, let $`K=\overline{\mathbb Q}_\ell`$, and fix a ring isomorphism $`\iota_\ell:\mathbb C\to K`$. Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`E`$ be a field with a specified $`E`$-algebra structure on $`\Omega`$, and write $`G=\mathrm{Gal}(\Omega/E)`$. Let $`m`$ be a finite index set, possibly empty, and let $`A`$ be a valuation subring of $`\Omega`$, allowing the trivial valuation. Suppose $`r,r':G\to\mathrm{GL}_m(K)`$ and $`\mu:G\to K^\times`$ are group homomorphisms and that $`r'(g)=\mu(g)r(g)`$ as matrices for every $`g\in G`$. Let $`\nu:G\to\mathrm{GL}_1(K)`$ be the one-dimensional representation with matrix $`[\mu(g)]`$.

All four conclusions hold.

1. If $`r`$ and $`\nu`$ are both [of finite type](../definitions/grh_is_finite_type_at.md) at $`A`$, then $`r'`$ is of finite type at $`A`$.
2. If $`r`$ and $`\nu`$ are both [good](../definitions/grh_is_good_at.md) at $`A`$, then $`r'`$ is good at $`A`$.
3. For every relation $`R\subseteq\mathbb N\times\mathbb N`$, every family $`J`$ of finite multisets of integers indexed by ring homomorphisms $`\tau:E\to\mathbb C`$, and every integer-valued family $`u`$ on the same index set, suppose the jumps of $`r`$ at $`A`$ are [related](../definitions/grh_jumps_rel_at.md) to $`J`$ by $`R`$ and the jumps of $`\nu`$ at $`A`$ are given by the singleton family $`\tau\mapsto\{u(\tau)\}`$. Then the jumps of $`r'`$ at $`A`$ are related by the same $`R`$ to the family obtained by adding $`u(\tau)`$ to each entry of $`J(\tau)`$, with its multiplicity.
4. For every $`s\in G`$, $`Q\in K[X]`$, and $`c\in K`$, if $`Q(cX)`$ [annihilates](../definitions/grh_poly_kills_at.md) $`r`$ at $`(A,s)`$ and $`X-c`$ annihilates $`\nu`$ at $`(A,s)`$, then $`Q`$ annihilates $`r'`$ at $`(A,s)`$.

The local conditions have the following meanings. Write $`D_A`$ for the stabilizer of $`A`$ in $`G`$, and $`I_A`$ for the subgroup of $`D_A`$ acting trivially on the residue field of $`A`$. The local embedding data range over the set $`\mathrm{Emb}_\ell(A)`$ of $`\ell`$-adic embeddings inducing the place $`A`$ for $`E`$. Such data comprise a ring embedding $`e:\Omega\to K`$ pulling the valuation ring of $`K`$ back to $`A`$, and a homomorphism $`j:D_A\to G_\ell=\mathrm{Gal}(K/\mathbb Q_\ell)`$ with open image, satisfying $`j(d)e(x)=e(d x)`$ and such that $`j`$ [identifies](../definitions/grh_is_completion_group.md) $`D_A`$ with the open subgroup of $`G_\ell`$ fixing $`e(E)`$, with $`E`$ viewed in $`\Omega`$ through its structure map. For each such datum, the restriction $`\rho`$ of a matrix representation to $`D_A`$ acts on its column space $`V`$. Write $`B=B_{\mathrm{cris}}`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) (Colmez's $`B_{\max}`$). [Potential crystallinity](../definitions/grh_is_pot_crys.md) means that the elements of $`B\otimes_{\mathbb Z_\ell}V`$ fixed by the diagonal action for $`j(d)`$ sufficiently near $`1`$ span that tensor product over $`B`$. Crystallinity uses the elements fixed for all $`d\in D_A`$. Finite type at $`A`$ requires potential crystallinity for every local embedding datum and, if $`v_A(\ell)=1`$ in the multiplicative valuation, triviality on inertia elements in some neighborhood of $`1`$ in $`G`$. Goodness at $`A`$ requires crystallinity for every local embedding datum and, if $`v_A(\ell)=1`$, triviality on all of $`I_A`$.

The relation on jumps in clause 3 means that for every local embedding datum, every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma:K\to\mathbb C_\ell`$, every $`\sigma\in G_\ell`$ with $`\gamma(x)=\sigma(x)`$ in $`\mathbb C_\ell`$ for all $`x\in K`$, and every $`a\in\mathbb Z`$, one has $`R\bigl(\mathrm{mult}_{J(\tau)}(a),\dim_K\mathrm{HT}_a(\rho,\gamma)\bigr)`$, where $`\mathrm{mult}_{J(\tau)}(a)`$ is the multiplicity of $`a`$ in $`J(\tau)`$ and $`\tau=\iota_\ell^{-1}\circ\sigma^{-1}\circ e|_E`$, with $`E`$ viewed in $`\Omega`$. The [jump](../definitions/grh_jump.md) $`\dim_K\mathrm{HT}_a(\rho,\gamma)`$ is the $`K`$-dimension of the space of $`\gamma`$-semilinear maps $`f:V\to\mathbb C_\ell`$ such that for each $`x\in V`$, eventually as $`j(d)`$ approaches $`1`$,
```math
f(\rho(d)x)=\chi(d)^{-a}\,j(d)(f(x)),
```
where $`\chi`$ is the cyclotomic character pulled back along $`j`$. The natural-valued dimension is set to zero for an infinite-dimensional space. Having a prescribed family of jumps is the special case $`R`$ equal to equality.

A polynomial $`P`$ kills $`s`$ at $`A`$ if it satisfies both of the following conditions. If $`v_A(\ell)=1`$, its ordinary matrix evaluation at $`s`$ is zero. For every local embedding datum, whenever $`s\in D_A`$ and $`k\in\mathbb N`$ is such that $`j(s)^{-1}`$ stabilizes the valuation ring of $`K`$ and induces $`x\mapsto x^{\ell^k}`$ on its residue field, the restriction $`\rho`$ is potentially crystalline and $`P(\beta_{\rho,s,k})=0`$ on $`B\otimes_{\mathbb Z_\ell}V`$. The coefficients act through $`V`$. Here $`\beta_{\rho,s,k}`$ is the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,k}`$ for $`\rho`$, the chosen $`B`$-linear endomorphism agreeing with the action $`\varphi^k j(s)\otimes\rho(s)`$ on the periods fixed near $`1`$, with an arbitrary choice if no such endomorphism exists, by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Put $`T=K^m`$ and identify the column space of $`\nu`$ with $`K`$ using its sole coordinate. Consider the $`\mathbb Z_\ell`$-bilinear pairing $`b:K\times T\to T`$ given by $`b(a,x)=ax`$, with the target carrying $`r'`$. It is equivariant because $`b(\mu(g)a,r(g)x)=\mu(g)a\,r(g)x=r'(g)b(a,x)`$. The induced map $`K\otimes_{\mathbb Z_\ell}T\to T`$ is surjective since $`b(1,x)=x`$. Fix any local embedding datum and write $`\nu_D,\rho,\rho'`$ for the restrictions of $`\nu,r,r'`$ to $`D_A`$; the pairing $`b`$ retains the same equivariance and surjectivity after restriction. For any filter $`F`$ on $`D_A`$, admissibility of $`\nu_D`$ and $`\rho`$ for $`F`$ implies admissibility of $`\rho'`$ for $`F`$. Indeed, base-changing $`b`$ yields a $`B`$-bilinear pairing $`b_B:(B\otimes_{\mathbb Z_\ell}K)\times(B\otimes_{\mathbb Z_\ell}T)\to B\otimes_{\mathbb Z_\ell}T`$ given on pure tensors by $`b_B(b_1\otimes a,b_2\otimes x)=b_1b_2\otimes ax`$. Because $`D_A`$ acts on $`B`$ by ring automorphisms via $`j`$ and $`b`$ is $`D_A`$-equivariant, $`b_B`$ is equivariant for the diagonal actions. Hence whenever $`u\in B\otimes_{\mathbb Z_\ell}K`$ and $`v\in B\otimes_{\mathbb Z_\ell}T`$ are fixed eventually along $`F`$, their image $`b_B(u,v)`$ is fixed on the intersection of the two fixing sets in $`F`$ (the intersection of the two fixing neighborhoods in the potential case, or all of $`D_A`$ in the crystalline case), so $`b_B(u,v)`$ is a fixed period of $`\rho'`$ along $`F`$. Since $`1\otimes 1\in B\otimes_{\mathbb Z_\ell}K`$ and $`1\otimes x\in B\otimes_{\mathbb Z_\ell}T`$ each lie in the $`B`$-span of the $`F`$-fixed periods of $`\nu_D`$ and $`\rho`$ respectively, $`B`$-bilinearity of $`b_B`$ implies that $`1\otimes x=b_B(1\otimes 1,1\otimes x)`$ lies in the $`B`$-span of the paired images of fixed periods, hence in the $`B`$-span of the $`F`$-fixed periods of $`\rho'`$. As the elements $`1\otimes x`$ generate $`B\otimes_{\mathbb Z_\ell}T`$ over $`B`$, the $`F`$-fixed periods of $`\rho'`$ span $`B\otimes_{\mathbb Z_\ell}T`$ over $`B`$. Taking $`F`$ to be the filter pulled back along $`j`$ from the neighborhood filter of $`1`$ gives the potential crystallinity implication, and taking $`F`$ to be the trivial filter consisting of $`D_A`$ alone gives the crystallinity implication. Both arguments apply to every local embedding datum.

If $`v_A(\ell)=1`$, the finite-type hypotheses give two eventual inertia-triviality statements at $`1`$ in $`G`$. Their conjunction holds eventually on the intersection of the two neighborhoods. On its inertia elements, $`r(g)`$ is the identity and the sole entry of $`\nu(g)`$ is $`1`$, so the twist equation gives $`r'(g)=1`$. Under the goodness hypotheses the same pointwise argument applies to every $`g\in I_A`$. This proves the first two clauses.

For the jump clause, fix $`R,J,u`$ satisfying its hypotheses and choose any local embedding datum and any compatible $`\gamma,\sigma`$, with associated $`\tau`$ as in the statement. Put $`w=u(\tau)`$. Since the singleton $`\{w\}`$ has count one at $`w`$, the jump space of $`\nu_D`$ at $`(\gamma,w)`$ has natural-valued dimension one. It therefore contains a nonzero semilinear map $`f:K\to\mathbb C_\ell`$. The value $`y=f(1)`$ is nonzero because $`f(z)=\gamma(z)f(1)`$ for all $`z\in K`$. Applying the jump-space condition at $`1`$ gives, eventually for $`j(d)`$ near $`1`$,
```math
\gamma(\mu(d))y=\chi(d)^{-w}j(d)(y).
```
Fix $`v\in\mathbb Z`$ and $`F\in\mathrm{HT}_{v-w}(\rho,\gamma)`$. For each $`x\in T`$, intersect the neighborhood on which the period law for $`y`$ holds with the one on which the jump condition for $`F`$ holds at $`x`$. On this intersection, the twist equation and $`\gamma`$-semilinearity give
```math
(yF)(\rho'(d)x)
=y\gamma(\mu(d))F(\rho(d)x)
=\chi(d)^{-w}j(d)(y)\,\chi(d)^{-(v-w)}j(d)(F(x))
=\chi(d)^{-v}j(d)((yF)(x)).
```
Thus multiplication by $`y`$ sends $`F`$ to $`\mathrm{HT}_v(\rho',\gamma)`$. Conversely, for $`H`$ in that space, intersect its neighborhood at $`x`$ with the one for $`y`$. Substituting $`H=yF`$ with $`F=H/y`$ and cancelling the nonzero factor $`y\gamma(\mu(d))=\chi(d)^{-w}j(d)(y)`$ recovers the jump condition for $`F`$ at $`x`$. Both operations preserve $`\gamma`$-semilinearity and commute with pointwise $`K`$-scalars, so they are inverse $`K`$-linear maps. The two spaces therefore have equal natural-valued dimensions, including when both are infinite-dimensional by item 14 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Hence
```math
\dim_K\mathrm{HT}_v(\rho',\gamma)=\dim_K\mathrm{HT}_{v-w}(\rho,\gamma).
```
Translation by $`w`$ on $`\mathbb Z`$ is injective, so the count at $`v`$ in the translated multiset is the count at $`v-w`$ in $`J(\tau)`$. Applying the original $`R`$-relation at $`v-w`$ proves the required relation at $`v`$ for the twist.

For the polynomial clause, fix $`s,Q,c`$ satisfying its two hypotheses. If $`v_A(\ell)=1`$, evaluating $`X-c`$ on the one-dimensional representation gives $`\mu(s)=c`$. Thus $`r'(s)=c\,r(s)`$ as matrices. Evaluating a composition of polynomials at $`r(s)`$ gives $`Q(r'(s))=(Q(cX))(r(s))=0`$. The substitution identity holds because scalar matrices commute with $`r(s)`$.

Now fix any local embedding datum and any $`s\in D_A`$ and $`k\in\mathbb N`$ satisfying the stated Weil-pair condition. The local polynomial hypotheses give potential crystallinity of $`\rho`$ and $`\nu_D`$, so the bilinear argument above gives potential crystallinity of $`\rho'`$. For this pair $`(s,k)`$ write $`\beta,\beta_\nu,\beta'`$ for their respective linear Frobenius operators on the period tensor products. On $`W=B\otimes_{\mathbb Z_\ell}T`$, write $`S_a`$ for the endomorphism induced by multiplication by $`a\in K`$ on $`T`$. Use $`S_a'`$ for the same coefficient action on the target copy of $`W`$, and $`S_a^\nu`$ for the coefficient action on $`W_\nu=B\otimes_{\mathbb Z_\ell}K`$. The hypothesis for $`X-c`$ gives $`\beta_\nu=S_c^\nu`$.

The base-changed pairing $`\widetilde b=b_B`$ satisfies $`\widetilde b(b_1\otimes a,b_2\otimes x)=b_1b_2\otimes ax`$ on pure tensors. First take $`z`$ and $`x`$ fixed near $`1`$. Their paired image is fixed near $`1`$ by equivariance. All three representations are potentially crystalline and $`(j(s),k)`$ is a Weil pair, so [the formula for linear Frobenius on fixed periods](grh_linear_frob_apply.md) applies to all three periods. The action $`\varphi^k j(s)`$ preserves products in $`B`$, and $`b`$ intertwines the actions of $`s`$, so applying Frobenius to the paired image gives the pairing of the two Frobenius images. The fixed periods span each source module over $`B`$, so $`B`$-bilinearity gives, for every $`z\in W_\nu`$ and $`x\in W`$,
```math
\beta'\bigl(\widetilde b(z,x)\bigr)=\widetilde b(\beta_\nu z,\beta x).
```
Define the $`B`$-linear map $`L:W\to W`$ from the source to the target by $`L(x)=\widetilde b(1\otimes1,x)`$. The pure tensor formula shows that $`L`$ is the canonical identification of the two underlying modules, that $`LS_a=S_a'L`$ for all $`a\in K`$, and that $`\widetilde b(1\otimes c,x)=L(S_c x)`$. Setting $`z=1\otimes1`$ in the intertwining identity now gives $`\beta'L=LS_c\beta`$.

For each $`a\in K`$, multiplication by $`a`$ on $`T`$ is $`\mathbb Z_\ell`$-linear and commutes with $`\rho(d)`$ for every $`d\in D_A`$. Since $`\rho`$ is potentially crystalline and $`(j(s),k)`$ is a Weil pair, [equivariant maps intertwine linear Frobenius](grh_base_change_linear_frob.md) gives $`S_a\beta=\beta S_a`$. Writing $`Q(X)=\sum_i q_iX^i`$, the hypothesis that $`Q(cX)`$ kills the pair for $`\rho`$ therefore gives
```math
0=\sum_i S_{q_i c^i}\beta^i=\sum_i S_{q_i}(S_c\beta)^i.
```
The identity $`\beta'L=LS_c\beta`$ gives $`(\beta')^i L=L(S_c\beta)^i`$ for every $`i`$ by iteration, including $`i=0`$. Using $`S_a'L=LS_a`$, we obtain
```math
\left(\sum_i S_{q_i}'(\beta')^i\right)L=L\sum_i S_{q_i}(S_c\beta)^i=0.
```
Surjectivity of $`L`$ gives $`Q(\beta')=0`$ on the target. This argument uses no division by $`c`$. It establishes the required vanishing together with potential crystallinity for each of the local Weil pairs, completing the polynomial clause.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/UnramifiedPeriods.lean#L81-L99)

```lean
/-- For r' = μ ⊗ r at A: finite type and unramified (crystalline above ℓ) pass from r and μ to
r', and the jump of μ shifts the jumps. If X − c kills s on μ and Q(cX) on r, then Q kills s
on r'. -/
lemma local_clauses_twist {ℓ} [ThePrime ℓ] [PadicIso ℓ] {E m} [Field E] [Algebra E Ω] [Fintype m]
  {r r' : GalRep ℓ E m} A {μ} (h : ∀ g, (r' g).1 = (μ g).1 • (r g).1) : let ν :=
    ((GeneralLinearGroup.scalar (Fin 1)).comp μ); (IsFiniteTypeAt r A → IsFiniteTypeAt ν A →
    IsFiniteTypeAt r' A) ∧ (IsGoodAt r A → IsGoodAt ν A → IsGoodAt r' A) ∧ (∀ {R J} {u : _ → ℤ},
    JumpsRelAt r A R J → HasJumpsAt ν A ({u ·}) → JumpsRelAt r' A R fun τ ↦ (J τ).map (· + u τ)) ∧
    ∀ {s Q c}, PolyKillsAt r A s (Q.comp (C c * X)) → PolyKillsAt ν A s (X - C c) →
    PolyKillsAt r' A s Q := let B := (Algebra.lsmul ..).toLinearMap ∘ₗ .proj 0
  have K := by simp [h, B, mul_comm]
  have H {j F} := (IsAdmissible.of_bilinear (𝒥 := j) (F := F) B K · · (⟨1 ⊗ₜ ·, by simp [B]⟩))
  ⟨fun ⟨a, c⟩ ⟨b, e⟩ ↦ ⟨fun l ↦ (a l).mp ((b l).mp (by simp_all [GeneralLinearGroup.ext_iff])), H e
  c⟩, fun ⟨_, c⟩ ⟨_, e⟩ ↦ ⟨by simp_all [GeneralLinearGroup.ext_iff], H e c⟩, fun a b i γ τ t v ↦ by
    obtain ⟨f, ⟨x, hx⟩, h, -⟩ := by simpa [jump, finrank_eq_one_iff', DFunLike.ext_iff] using
      (@b i _ _ t _ ▸ count_singleton_self _ :)
    rw [← sub_add_cancel v, count_map_eq_count' _ _ (add_left_injective _), jump_twist_of_period _
      hx ((h x).mp _)] <;> aesop, fun ⟨a, a'⟩ ⟨b, b'⟩ ↦ ⟨by simp_all [funext_iff, algebraMap,
    aeval_comp, Algebra.smul_def], fun w ↦ match a' w, b' w with | ⟨a, p⟩, ⟨f, q⟩ => ⟨H f a, by
    have := congr($(linearFrob_baseChangePairing a w f _ K (H f a)) (1 ⊗ₜ 1)).symm
    convert (hom_eval₂ _ C (eval₂RingHom' _ _ (commute_coefEnd_linearFrob a w)) _).symm.trans p <;>
      clear * - B q this <;> simp_all [DFunLike.ext_iff, B, Lift.baseChangePairing]; tauto⟩⟩⟩
```
