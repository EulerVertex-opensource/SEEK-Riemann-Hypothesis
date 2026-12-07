---
type: lemma
title: "Existence of a Hecke-stable family of matching pairs for a base-change step"
status: draft
source:
  kind: note
depends_on: [grh_mem_local_level, grh_is_norm_root_of_one_side, grh_trivial_on_le_local_level, grh_hecke_split_comp_base_change_gf, grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_step, grh_is_matched_2, grh_places_above, grh_is_matching_pair_above, grh_hecke_split, grh_hecke_gl, grh_norm_ker, grh_twisted_norm, grh_is_norm_root, grh_fin_place, grh_gf_at_place, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_hecke_stable_matching"
  module: "Lib.GaloisRep.BaseChange.BaseChangeWeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeWeight.lean"
  lines: "61-112"
  statement_hash: "268ccf921ae3"
  proof_hash: "923363de7bb0"
---

## Statement

Let $`E\to E'`$ be an extension of CM number fields, each equipped with a choice of complex embedding inducing each of its infinite places. Let $`n`$ be a finite matrix index set, let $`\sigma\in\mathrm{Gal}(E'/E)`$ be nonidentity, and let $`\mu:\mathbb A_{E,f}^\times\to\mathbb C^\times`$ be a multiplicative homomorphism. Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. This means that $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree $`p=[E':E]`$, and some $`c\in\mathcal O_{E'}`$ has trace $`1`$ over $`E`$. The kernel of $`\mu`$ is open, $`\mu`$ is trivial on principal ideles, and for every $`z\in\mathbb A_{E,f}^\times`$, one has $`\mu(z\bar z)=1`$ if and only if $`z`$ is a product of a principal idele and the norm of a finite idele of $`E'`$.

Let $`S`$ be a set of finite places of $`E`$. Assume that each $`w\in S`$ satisfies $`\bar w\ne w`$, that $`\mu`$ is trivial on $`E_w^\times`$ embedded as finite ideles supported at $`w`$, and that every finite place $`u`$ of $`E'`$ above $`w`$ has the same residue-field cardinality as $`w`$ and satisfies $`u|_\eta\ne u`$ for every nonidentity $`\eta\in\mathrm{Gal}(E'/E)`$. Here $`u|_\eta`$ denotes the contraction of $`u`$ along $`\eta`$, the pullback of the prime ideal defining $`u`$ under $`\eta`$.

Write $`G=G_f(E,n)`$ and $`G'=G_f(E',n)`$ for the [groups](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible matrices over the respective finite adele rings satisfying $`g^\dagger g=I`$, where $`\dagger`$ is the conjugate transpose. Write $`B:G\to G'`$ for the entrywise base change, and $`d(u)=u|_E`$ for the finite place of $`E`$ below $`u`$. For a set $`Y`$ of finite places of $`E'`$, put
```math
L(Y)=\{g\in G':g_u\in\mathrm{GL}_n(\mathcal O_u)\text{ for every }u\in Y\}.
```
Here $`g_u`$ is the local component of $`g`$ and $`\mathcal O_u`$ is the ring of integers of $`E'_u`$. Set $`Y_S=d^{-1}(S\cup\bar S)`$, the set $`(S\cup\overline S)_{E'}`$ of [finite places above](../definitions/grh_places_above.md) $`S`$ and its conjugates, and $`U=L(Y_S)`$.

For either field, a split finite place $`v`$ and $`j\in\mathbb N`$ define the [Hecke operator](../definitions/grh_hecke_split.md) $`T_{v,j}`$ on all complex-valued functions on the corresponding group. It is the sum of left translations by $`\iota_v(r)`$ over the chosen representatives $`r`$ of the cosets $`r\mathrm{GL}_n(\mathcal O_v)`$ that lie in the set of local matrices for which $`r`$ and $`\varpi_v r^{-1}`$ have integral entries and $`\mathrm{ord}_v(\det r)=j`$. Here $`\varpi_v`$ is a uniformizer and the order is normalized by $`\mathrm{ord}_v(\varpi_v)=1`$. The sum is finite. The split-place embedding $`\iota_v`$ puts $`r`$ at $`v`$, its conjugate inverse transpose at $`\bar v`$, and the identity elsewhere. Left translation by $`k`$ acts by $`F(x)\mapsto F(k^{-1}x)`$.

There exists a set $`\mathcal S\subseteq (G\to\mathbb C)\times(G'\to\mathbb C)`$ containing $`(\mathbf 1_U\circ B,\mathbf 1_U)`$, with every member a [matching pair above](../definitions/grh_is_matching_pair_above.md) $`S`$ at level $`U`$ in the sense specified below. For every $`w\in S`$ there exists a finite place $`u`$ of $`E'`$ with $`d(u)=w`$ such that, for every $`(f,\phi)\in\mathcal S`$, every choice of witnesses of splitness for $`w`$ and $`u`$, and every $`j\in\mathbb N`$,
```math
(T_{w,j}f,T_{u,j}\phi)\in\mathcal S.
```

In the matching condition, let $`R=\mathbb A_{E',f}`$, let $`\alpha=\sigma_{\mathbb A_f}`$ be the induced action of $`\sigma`$ on $`R`$, and let $`\tau(g)={}^{\sigma}g`$ be its entrywise action on $`G'`$. Use the same notation $`\alpha`$ for the coefficientwise action on $`R[X]`$. Put $`e=e_{Y_S}\in R`$, the idempotent of $`Y_S`$, and $`D=\ker(\mu\circ N_{E'/E})\subseteq R^\times`$, the [kernel of the norm composed](../definitions/grh_norm_ker.md) with $`\mu`$. Write the [twisted norms](../definitions/grh_twisted_norm.md) as
```math
\mathrm{N}_{\tau,p}(a)=a\,\tau(a)\cdots\tau^{p-1}(a),\qquad \mathrm{N}_{\alpha,p}(z)=\prod_{i=0}^{p-1}\alpha^i(z).
```
For a polynomial $`q\in R[X]`$ and a matrix $`a`$, write $`Q_\gamma(a,q)`$ for $`a\,q(\gamma)^\dagger=q(\gamma)`$. A matching pair $`(f,\phi)`$ satisfies $`\phi(k^{-1}\delta\tau(k))=\phi(\delta)`$ for all $`k\in U`$ and $`\delta\in G'`$. For each $`P\in R[X]`$ fixed by $`\alpha`$ and occurring as the characteristic polynomial of an element of $`B(\mathrm{supp} f)\cup \mathrm{N}_{\tau,p}(\mathrm{supp}\phi)`$, there is a $`z\in R[X]`$ such that $`(1-e)z=(1-e)\cdot1`$ and the following conditions hold. For every $`\gamma\in G'`$ with characteristic polynomial $`P`$, one has $`Q_\gamma(I+e(\gamma-I),\mathrm{N}_{\alpha,p}(z))`$. Under that same hypothesis on $`\gamma`$, for every $`m\in\mathbb N`$ and every $`m\times m`$ matrix $`M`$ over $`R`$ with rows and columns indexed by $`\{0,\ldots,m-1\}`$ and $`P(M)=0`$, the element $`\det z(M)`$ lies in the image of $`D`$ in $`R`$. Finally, for every $`\gamma,a\in G'`$ such that $`\gamma`$ has characteristic polynomial $`P`$ and $`Q_\gamma(a,ez)`$ holds, both of the following hold. For every $`g\in G`$ with $`B(g)=\gamma`$, if $`\mathrm{N}_{\tau,p}(a)=\gamma`$ then $`f(g)=\phi(a)`$. For every $`\delta\in G'`$ with $`\mathrm{N}_{\tau,p}(\delta)=\gamma`$ and $`\phi(\delta)\ne0`$, one has $`a^{-1}\delta\in U`$.

## Proof

For each unordered pair $`\{w,\bar w\}`$ meeting $`S`$, choose one finite place $`v`$ of $`E'`$ above a member of that pair in $`S`$. This is possible by the surjectivity of contraction on finite places. Let $`V`$ be the set of chosen places and put $`T=d(V)`$ and $`A=d^{-1}(T)\setminus V`$. Thus $`T\subseteq S`$ contains exactly one member of each pair, and $`V`$ contains exactly one place over each $`t\in T`$. In particular, $`T\cup\bar T=S\cup\bar S`$. Since contraction of finite places commutes with complex conjugation, conjugation preserves the correspondence between the fibers over $`t`$ and $`\bar t`$. By the integrality of local unitary components at conjugate places, integrality of an adelic unitary matrix at a place is equivalent to integrality at its conjugate. Consequently, the level conditions on $`Y_S`$ are precisely the level conditions on $`d^{-1}(T)=V\sqcup A`$, so
```math
U=L(V)\cap L(A).
```

Take $`\mathcal S`$ to consist of the pairs
```math
(F\circ B,\mathbf 1_{L(A)}F)
```
for all functions $`F:G'\to\mathbb C`$ invariant under both left and right multiplication by $`L(V)`$. The subgroup indicator $`F=\mathbf 1_{L(V)}`$ has these invariances, and $`\mathbf 1_{L(A)}F=\mathbf 1_U`$. To check its first component, suppose $`B(g)\in L(V)`$. For each $`t\in T`$, apply the fact that local base change preserves and reflects integral general linear group membership at the chosen place $`v\in V`$ over $`t`$ to deduce that $`g_t`$ is integral with integral inverse. The same lemma gives integrality with integral inverse for every component of $`B(g)`$ above $`t`$, since base change at each such place applies the corresponding local map to $`g_t`$. Thus $`B(g)\in U`$. The converse follows from $`U\subseteq L(V)`$. This proves $`\mathbf 1_{L(V)}\circ B=\mathbf 1_U\circ B`$.

Fix a pair $`(f,\phi)`$ constructed from $`F`$. The product $`\phi=\mathbf 1_{L(A)}F`$ is invariant on both sides by $`U`$. Also $`\tau(U)\subseteq U`$. Indeed, the component of $`\tau^i(k)`$ at $`u`$ is obtained by applying the local map for $`\sigma^i`$ to the component of $`k`$ at $`u|_{\sigma^i}`$. This follows from the coordinate formula for the induced map on finite adeles and the fact that the induced map on finite adeles preserves powers of field automorphisms. The latter place lies over $`d(u)`$ because contraction of a finite place is invariant under base-field automorphisms, and local base change preserves and reflects integrality. In particular, if $`k\in U`$, then $`k^{-1}`$ and $`\tau(k)`$ both belong to $`U`$, so the two invariances of $`\phi`$ give its required twisted invariance.

For the polynomial conditions, take any $`P`$ in the matching condition and put $`z=1+e_V(X-1)`$, where $`e_V`$ is the idempotent adele with component $`1`$ on $`V`$ and $`0`$ elsewhere. The specialized polynomial $`z_u`$ is $`X`$ for $`u\in V`$ and $`1`$ otherwise. For every $`u`$ above $`T`$, there is exactly one $`i\in\{0,\ldots,p-1\}`$ such that $`u|_{\sigma^i}\in V`$. Indeed, Galois transitivity on finite places above a fixed place gives transitivity on the fiber of $`d(u)`$, and matchedness gives a trivial stabilizer of $`u`$. The powers in this range exhaust the Galois group without repetition, by the result on powers of a nonidentity automorphism in a prime-degree Galois extension. At $`u`$, the factor $`\alpha^i(z)`$ has specialization $`X`$ when $`u|_{\sigma^i}\in V`$ and $`1`$ otherwise. The local coefficient map preserves both polynomials. By the product formula for the twisted norm of a polynomial, the specialization of $`\mathrm{N}_{\alpha,p}(z)`$ at every $`u`$ above $`T`$ is therefore $`X`$.

Apply the [norm-root criterion from local divisibility at one side of a conjugation-stable set](grh_is_norm_root_of_one_side.md) with $`Y_S=d^{-1}(T\cup\bar T)`$ and the degree $`p`$, which is nonzero since it is prime. Its one-sidedness hypothesis holds because $`T`$ and $`\bar T`$ are disjoint. Its character hypothesis holds because $`T\subseteq S`$. The specialization of $`z`$ is $`1`$ off the fibers above $`T`$, and on those fibers $`P_u`$ divides $`(\mathrm{N}_{\alpha,p}(z))_u-X=0`$. The lemma gives that $`z`$ is a [norm root](../definitions/grh_is_norm_root.md) of $`P`$, which supplies the corresponding conditions in the statement. It also gives $`a_u=z_u(\gamma_u)`$ for every $`u`$ above $`T`$ whenever $`Q_\gamma(a,ez)`$ holds. In particular,
```math
a_u=\gamma_u\quad(u\in V),\qquad a_u=I\quad(u\in A).
```
Thus $`a\in L(A)`$ and $`\gamma^{-1}a\in L(V)`$. If $`B(g)=\gamma`$ and $`\mathrm{N}_{\tau,p}(a)=\gamma`$, right invariance gives $`\phi(a)=F(a)=F(\gamma)=f(g)`$.

Now let $`\mathrm{N}_{\tau,p}(\delta)=\gamma`$ and $`\phi(\delta)\ne0`$. The latter condition gives $`\delta\in L(A)`$, hence $`a^{-1}\delta\in L(A)`$. For each $`u\in V`$ and $`1\le i< p`$, the place $`u|_{\sigma^i}`$ lies in $`A`$, by uniqueness of the exponent carrying $`u`$ into $`V`$. Thus $`(\tau^i\delta)_u`$ lies in $`\mathrm{GL}_n(\mathcal O_u)`$ by local base change preserving integrality. Evaluating the ordered twisted norm product at $`u`$ and using $`a_u=\gamma_u`$ gives
```math
(a^{-1}\delta)_u=\bigl((\tau\delta)_u\cdots(\tau^{p-1}\delta)_u\bigr)^{-1}\in\mathrm{GL}_n(\mathcal O_u).
```
It follows that $`a^{-1}\delta\in L(V)\cap L(A)=U`$. This verifies the matching condition for the entire family.

Fix $`w\in S`$. Choose $`u`$ above $`w`$ in $`V\cup\bar V`$ by taking the representative for $`\{w,\bar w\}`$ or its conjugate. The equality $`d(\bar u)=\overline{d(u)}`$ and splitness of $`w`$ give $`\bar u\ne u`$. Exactly one of $`u,\bar u`$ is in $`V`$, and neither is in $`A`$. Thus every $`\iota_u(r)`$ belongs to $`L(A)`$, since it has identity component at each place of $`A`$.

Let $`(f,\phi)`$ come from $`F`$ as above and fix any splitness witnesses and $`j\in\mathbb N`$. Write $`F_1=T_{u,j}F`$. The integral subgroup $`K_u`$ supported at $`u`$ and its conjugate, whose elements are integral everywhere and trivial away from $`u,\bar u`$, lies in $`L(V)`$, so $`F`$ is spherical at $`u`$. Every $`k\in L(V)`$ has integral component with integral inverse at $`u`$, by the defining condition of $`L(V)`$ if $`u\in V`$ and by the integrality at conjugate places if $`\bar u\in V`$. Applying the fact that the split Hecke operator commutes on spherical vectors with elements integral at the split place to $`F`$ and $`k`$ then shows that $`F_1`$ is left $`L(V)`$-invariant. For right invariance, each left translation in the finite Hecke sum commutes with right translation. Thus $`F_1`$ has both invariances. Moreover, each translating element lies in $`L(A)`$, so its left translation fixes $`\mathbf 1_{L(A)}`$. Termwise in the sum, this yields
```math
T_{u,j}\phi=\mathbf 1_{L(A)}F_1.
```
The finite-sum formula here is the finite-sum formula for the Hecke operator, applied with the finite coset support furnished by the bi-invariance and finite coset support of the basic double coset indicator.

To compare the first components, first show that the local map $`E_w\to E'_u`$ is surjective. Given $`y\in E'_u`$, take the finite adele $`x=1+s_u(y-1)`$, where $`s_u`$ is the extension by zero from $`E'_u`$, so $`x`$ has component $`y`$ at $`u`$ and $`1`$ elsewhere. By the description of the finite adèle norm as a product of Galois conjugates, the inclusion of its adelic norm is the product of all Galois translates of $`x`$. At $`u`$ the identity translate contributes $`y`$, and each nonidentity translate contributes $`1`$, because matchedness gives $`u|_\eta\ne u`$ for $`\eta\ne1`$. Evaluation at $`u`$ of the inclusion is the local map applied to the component of the norm at $`w`$. Hence $`y`$ is in the image.

For the other fixed-vector hypothesis of the [compatibility of split Hecke operators with base change on fixed vectors](grh_hecke_split_comp_base_change_gf.md), consider elements of $`G'`$ supported on the other places above $`w`$ and their conjugates. Those places avoid $`V`$, because the unique member of $`V`$ above either $`w`$ or $`\bar w`$ is one of $`u,\bar u`$. Every such element therefore belongs to $`L(V)`$ and fixes $`F`$ by left translation. Together with sphericality at $`u`$ and surjectivity of the local map, the lemma now identifies $`F_1`$ with the Hecke operator at $`w`$ applied to $`F`$ in the representation of $`G`$ on functions on $`G'`$ obtained by restriction along $`B`$. Pullback along $`B`$ intertwines this action with the left regular action of $`G`$, since $`B(k^{-1}g)=B(k)^{-1}B(g)`$. Applying this equality termwise in the Hecke sum, equivalently using that semilinear maps commute with the split Hecke action, gives $`T_{w,j}f=F_1\circ B`$. The resulting pair is $`(F_1\circ B,\mathbf 1_{L(A)}F_1)\in\mathcal S`$. The choice of $`u`$ depended only on $`w`$ and the fixed set $`V`$, so it works for every member of $`\mathcal S`$ and every $`j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeWeight.lean#L61-L112)

```lean
/-- For a step E'/E, σ ≠ 1 and a set S of split matched places (`IsMatched`), some set of
matching pairs (`IsMatchingPairAbove`) contains the pair of level indicators and, for each w ∈ S, is
stable under all (T_{w,j}, T_{u,j}) for some place u above w. -/
lemma exists_hecke_stable_matching {μ} (hσ : σ ≠ 1) [hμ : IsStep E' μ] {S} (h : ∀ w ∈ S, w.IsSplit ∧
  IsMatched E' μ w) : let B := localLevel n (placesAbove _ S); ∃ St : Set _, (indicator B 1 ∘
    baseChangeGf (E' := E'), indicator B 1) ∈ St ∧ (∀ x ∈ St, IsMatchingPairAbove σ μ S B x.1 x.2) ∧
    ∀ w : S, ∃ u, .below E u = w.1 ∧ ∀ x ∈ St, ∀ hw hu j, (heckeSplit
  leftTranslation (w := w) hw j x.1, heckeSplit leftTranslation (w := u) hu j x.2) ∈ St := by
  intro B
  obtain ⟨V, hV, -, b, c⟩ := exists_subset_bijOn (.below E ⁻¹' S) fun u : FinPlace E' ↦
    s(u.below E, (star u).below E)
  let A := FinPlace.below E ⁻¹' .below E '' V \ V
  have s : placesAbove E' S =
    placesAbove _ (.below E '' V) := by simp [SurjOn] at c ⊢; grind [=_ below_star]
  have l {g} : g ∈ B ↔ g ∈ localLevel n V ∧
    g ∈ localLevel n A := by grind [mem_localLevel, placesAbove, =_ atPlace_star_mem_iff]
  use {(F ∘ baseChangeGf, indicator (localLevel n A) 1 * F) | (F) (_ : ∀ k ∈ localLevel n V,
    leftTranslation k F = F ∧ ∀ g, F (g * k)
    = F g)}, ⟨indicator (localLevel n V) 1, by simp +contextual [indicator], by
    ext <;> simp [indicator, l, ite_and, mem_localLevel,
      A]; congr! with H; erw [ite_eq_left fun _ _ a e _ ↦
    (locMap_mem_Kw (w := .below E _) _).2 (e ▸ (locMap_mem_Kw _).1 (H _ a))]⟩, ?_, fun ⟨w, m⟩ ↦ ?_
  rintro _ ⟨F, hF, rfl⟩; have ⟨β, η⟩ := bijective_pow_gal hσ
  have key {u : FinPlace E'} {g d : Gal(E'/E)} (a : u.comap g ∈ V) : u.comap d ∈ V ↔ d = g :=
    (mul_left_surjective g d).rec fun d e ↦ e ▸ ⟨(mul_eq_left.2 <| (((h _ (hV a)).2.2 _ rfl).2
    _).mtr <| b · a (by grind)), by grind⟩
  have t i {u} : ∀ ⦃k⦄, atPlace (.comap ↑(σ ^ i) u) k ∈ Kw n _ → ((galoisGf σ)^[i] k).atPlace u ∈
    Kw .. := i.rec (by tauto) fun _ a _ ↦ @a _ ∘ (locMap_mem_Kw _).2
  use fun k hk ↦ ?_, fun P _ _ ↦ ⟨1 + idem V • (X - 1),
    (hμ.isNormRoot_of_one_side s (forall_mem_image.2 fun _
    a ↦ (h _ (hV a)).2.1) (by grind) (by simp; tauto) fun u ⟨v, a, e⟩ ↦ ?_).imp_right fun H γ a _ d
    ↦ ?_⟩; simp_all [indicator, (@l (galoisGf σ k)).1 fun u a ↦ t 1 (hk _ (by simpa))]
  obtain ⟨i, rfl⟩ := η.exists.1 (FinPlace.exists_gal_comap_eq e.symm)
  simp [Finset.prod_range, add_ite, key a, β.eq_iff]
  have ⟨_, a₂⟩ : a ∈ localLevel n A ∧ γ⁻¹ * a ∈ localLevel n V :=
    .imp (trivialOn_le_localLevel ·) (trivialOn_le_localLevel ·) (by
    simp +contextual [↓mem_trivialOn, Units.ext_iff, H _ _ d, ↓mem_image_of_mem, A])
  rw [← Nat.succ_pred_prime hμ.out] at *
  simp +contextual [← (hF _ a₂).2 γ, *]
  rintro δ _ rfl h _; simpa [twistedNorm, mul_div_assoc] using div_mem (inv_mem a₂) (list_prod_mem
    (List.forall_mem_map.2 fun i m u a ↦ t _ (h _ ⟨⟨u, by simpa⟩, β.ne
    (Fin.succ_ne_zero ⟨i, List.mem_range.1 m⟩) ∘ (@key u 1 _ a).1⟩)))
  obtain ⟨u, rfl, e⟩ : ∃ u, .below E u = w ∧ u ∈ V.conjClosure := by
    simp at s; grind [w.comap_surjective (algebraMap E E')]
  use u, rfl; rintro _ ⟨F, hF, rfl⟩ hw hu j
  have o a : atSplit hu a ∈ localLevel n A :=
    trivialOn_le_localLevel (supportedOn_le_trivialOn (by grind) (atSplit_mem_supportedOn hu a))
  use heckeSplit leftTranslation hu j F, fun k hk ↦ ⟨(heckeSplit_comm_of_atPlace_mem hu j ?_ (by
    grind [mem_localLevel])).symm.trans (congrArg _ ?_), ?_⟩, Prod.ext (heckeSplit_comp_baseChangeGf
    hu hw (fun y ↦ ⟨_, congr(evalAt u $(finAdeleIncl_adeleNorm E _ (1 + singleAdele u
    (y - 1)))).trans (by erw [map_prod, Fintype.prod_eq_single 1, adeleMap_id] <;> simp +contextual
    [(h _ m).2.2])⟩) ?_ (fun k a ↦
    (hF _ (trivialOn_le_localLevel (supportedOn_le_trivialOn (by grind) a))).1) ▸ map_heckeSplit _ _
    (LinearMap.funLeft ℂ ℂ baseChangeGf) ?_) ?_ <;> simp +contextual [heckeSplit, *, by simpa using
    hF, heckeGL, heckeFun_sum, ← mul_assoc, mem_localLevel, mem_Kf_iff, Finset.mul_sum]
```
