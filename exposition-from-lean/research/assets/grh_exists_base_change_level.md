---
type: lemma
title: "Existence of matching congruence levels for unitary base change"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_tame_at_level_int_adele_map, grh_is_clopen_norm_ker, grh_mem_local_level, grh_is_matching_pair_congruence_level, grh_mem_range_fin_adele_incl_iff, grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_local_level, grh_cocycles_split, grh_is_matching_pair_above, grh_is_step_unramified_at, grh_congruence_gl, grh_is_step, grh_places_above, grh_twisted_norm, grh_is_matching_pair, grh_is_norm_root, grh_is_root_quotient, grh_is_tame_at_level, grh_is_profinite_ring, grh_af, grh_kw, grh_loc_int_2, grh_u_cut_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_baseChange_level"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLevel.lean"
  lines: "57-113"
  statement_hash: "44a93c1d3603"
  proof_hash: "b74e89bc11db"
---

## Statement

Let $`E\hookrightarrow E'`$ be an extension of CM number fields, each equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite matrix index set and let $`\sigma\ne 1`$ belong to $`\mathrm{Gal}(E'/E)`$. For either field $`F`$, write $`\mathbb A_{F,f}`$ for its finite adeles and $`G_f(F,n)`$ for the group of $`g\in\mathrm{GL}_n(\mathbb A_{F,f})`$ satisfying $`g^*g=I`$, where $`*`$ is conjugate transpose. Write $`b:G_f(E,n)\to G_f(E',n)`$ for entrywise base change, $`\sigma_R`$ for the action of $`\sigma`$ on $`R=\mathbb A_{E',f}`$, and $`\tau`$ for its entrywise action $`g\mapsto{}^{\sigma}g`$ on $`G_f(E',n)`$.

Let $`\mu:\mathbb A_{E,f}^{\times}\to\mathbb C^{\times}`$ be a multiplicative homomorphism such that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. This means that $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree $`p=[E':E]`$, some algebraic integer in $`E'`$ has trace $`1`$ to $`E`$, and $`\mu`$ has open kernel and is trivial on principal finite ideles. It also means that for every $`z\in\mathbb A_{E,f}^{\times}`$, $`\mu(z\bar z)=1`$ if and only if there exist $`x\in E^\times`$ and $`y\in\mathbb A_{E',f}^{\times}`$ with $`z=x\mathrm{Nm}_{E'/E}(y)`$, with $`x`$ embedded diagonally. Let $`H`$ be an open subgroup of $`G_f(E,n)`$.

For a set $`S`$ of finite places of $`E`$, let $`T(S)=(S\cup\overline S)_{E'}`$ consist of the [finite places](../definitions/grh_places_above.md) of $`E'`$ above the conjugation closure $`S\cup\bar S`$. For a set $`T`$ of finite places of $`E'`$, let $`e_T`$ be the idempotent finite adele equal to $`1`$ on $`T`$ and $`0`$ elsewhere. For a family $`\mathcal K=(\mathcal K_u)_u`$ of subgroups of $`\mathrm{GL}_n(E'_u)`$, let $`K_T(\mathcal K)=\{g\in G_f(E',n):g_u\in \mathcal K_u\text{ for every }u\in T\}`$ be the [local level](../definitions/grh_local_level.md). At a finite place $`w`$ of $`E`$, let $`K_w`$ be the subgroup of $`G_f(E,n)`$ whose components are integral invertible matrices at every finite place and are the identity outside $`\{w,\bar w\}`$. The [step is unramified](../definitions/grh_is_step_unramified_at.md) at $`w`$ if for every $`u`$ above $`w`$, the inertia group at $`u`$ is a proper subgroup of $`\mathrm{Gal}(E'/E)`$ and $`\mu([\mathrm{N}_{E'_u/E_w}(a)]_w)=1`$ for every $`a\in\mathcal O_u^\times`$. Here $`\mathrm{N}_{E'_u/E_w}:(E'_u)^\times\to E_w^\times`$ is the local norm from the adelic norm, and the finite idele $`[x]_w`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere.

There exists one family $`\mathcal K=(\mathcal K_u)_u`$ with the following properties.

1. For every finite place $`u`$ of $`E'`$, $`\mathcal K_u\subseteq\mathrm{GL}_n(\mathcal O_u)`$.
2. For every set $`S`$ of finite places of $`E`$ and every subgroup $`L`$ of $`G_f(E',n)`$ such that $`L=K_{T(S)}(\mathcal K)`$, the subgroup $`L`$ is open and $`\tau(g)\in L`$ if and only if $`g\in L`$ for every $`g\in G_f(E',n)`$. The [twisted cocycles split](../definitions/grh_cocycles_split.md) in $`L`$ for $`(p,e_{T(S)},\tau)`$. Explicitly, for each $`s\in L`$ with $`\mathrm{N}_{\tau,p}(s)=I`$, where $`\mathrm{N}_{\tau,p}(s)=s\tau(s)\cdots\tau^{p-1}(s)`$ is the [twisted norm](../definitions/grh_twisted_norm.md), in that order, there is $`t\in L`$ with $`(1-e_{T(S)})t=(1-e_{T(S)})I`$ and $`e_{T(S)}t^{-1}s\tau(t)=e_{T(S)}I`$. The complex-valued functions $`f=\mathbf 1_L\circ b`$ and $`\phi=\mathbf 1_L`$ also form a [matching pair above](../definitions/grh_is_matching_pair_above.md) $`S`$ for $`(\sigma,\mu,L)`$.
3. If $`T_{\mathrm{all}}`$ is the set of all finite places of $`E'`$, then $`b^{-1}(K_{T_{\mathrm{all}}}(\mathcal K))\subseteq H`$.
4. For every finite place $`w`$ of $`E`$, if the step is unramified at $`w`$ and $`K_w\subseteq H`$, then $`\mathcal K_u=\mathrm{GL}_n(\mathcal O_u)`$ for every $`u\in T(\{w\})`$.

In item 2, being a matching pair above $`S`$ means being a [matching pair](../definitions/grh_is_matching_pair.md) with the action $`\sigma_R`$, degree $`p`$, idempotent $`e=e_{T(S)}`$, subgroup $`D=\ker(\mu\circ\mathrm{Nm}_{E'/E})\subseteq R^\times`$, and map $`b`$. Its first condition is $`\phi(k^{-1}\delta\tau(k))=\phi(\delta)`$ for every $`k\in L`$ and every $`\delta\in G_f(E',n)`$. Its second condition applies to every $`P\in R[X]`$ fixed under coefficientwise $`\sigma_R`$ that is the characteristic polynomial of an element of $`b(\mathrm{supp}f)\cup \mathrm{N}_{\tau,p}(\mathrm{supp}\phi)`$, with support meaning the nonzero locus. For each such $`P`$ there must be $`z\in R[X]`$ that is a [norm root](../definitions/grh_is_norm_root.md) of $`P`$ for $`(n,\sigma_R,p,e,D)`$. For every $`\gamma,a\in G_f(E',n)`$ such that the characteristic polynomial of $`\gamma`$ is $`P`$ and $`a`$ is a [root quotient](../definitions/grh_is_root_quotient.md) of $`ez`$ at $`\gamma`$, using the underlying general linear matrix of $`a`$, both of the following must hold. For every $`g\in G_f(E,n)`$ with $`b(g)=\gamma`$ and $`\mathrm{N}_{\tau,p}(a)=\gamma`$, one has $`f(g)=\phi(a)`$. For every $`\delta\in G_f(E',n)`$ with $`\mathrm{N}_{\tau,p}(\delta)=\gamma`$ and $`\phi(\delta)\ne 0`$, one has $`a^{-1}\delta\in L`$.

## Proof

Write $`O=\widehat{\mathcal O}_{E'}\subset R`$ for the ring of everywhere integral finite adeles. Use $`\iota=\iota_{E'/E}`$ for the inclusion of the finite adeles of $`E`$ into $`R`$, also applied entrywise to matrices. Let $`K_0(E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of matrices in $`G_f(E,n)`$ that are integral invertible at every finite place. Since $`K_0(E)`$ is compact and $`H`$ is open, the complement $`K_0(E)\setminus H`$ is compact. For each finite place $`v`$ of $`E`$, the component map $`g\mapsto g_v`$ from $`G_f(E,n)`$ to the Hausdorff group $`\mathrm{GL}_n(E_v)`$ is continuous, so $`\{g\in G_f(E,n):g_v\ne I\}`$ is open. Every $`g\in K_0(E)\setminus H`$ is nonidentity because $`I\in H`$, and elements of $`G_f(E,n)`$ are determined by their local components, so these open sets cover $`K_0(E)\setminus H`$. Extracting a finite subcover gives a finite set of finite places of $`E`$ such that every element of $`K_0(E)`$ equal to $`I`$ at all places of that set belongs to $`H`$. Choose a minimal such finite set $`S_0`$ under inclusion. To see that $`K_w\subseteq H`$ implies $`w,\bar w\notin S_0`$, fix a finite place $`w`$ with $`K_w\subseteq H`$, set $`S_1=S_0\setminus\{w,\bar w\}`$, and take any $`g\in K_0(E)`$ with $`g_v=I`$ for all $`v\in S_1`$. Let $`e_0\in\mathbb A_{E,f}`$ be the idempotent finite adele equal to $`1`$ on $`\{w,\bar w\}`$ and $`0`$ elsewhere. Because $`\{w,\bar w\}`$ is stable under complex conjugation, $`e_0`$ is a self-adjoint idempotent, so applying the [cutoff endomorphism](../definitions/grh_u_cut_at.md) at $`e_0`$ yields an element $`a=e_0 g+(1-e_0)I\in G_f(E,n)`$. Applying evaluation at each finite place $`v`$ entrywise gives $`a_v=g_v`$ for $`v\in\{w,\bar w\}`$ and $`a_v=I`$ otherwise. By [place-by-place integrality](grh_mem_kf_iff.md), $`g\in K_0(E)`$ implies $`g_v\in\mathrm{GL}_n(\mathcal O_v)`$ for every $`v`$, hence $`a_v\in\mathrm{GL}_n(\mathcal O_v)`$ for every $`v`$ as well, so $`a\in K_0(E)`$. Since $`a_v=I`$ outside $`\{w,\bar w\}`$, we have $`a\in K_w\subseteq H`$. Put $`h=a^{-1}g\in K_0(E)`$. Then $`h_v=a_v^{-1}g_v=I`$ for $`v\in\{w,\bar w\}`$ (where $`a_v=g_v`$) and also for $`v\in S_1`$ (where $`a_v=I`$ and $`g_v=I`$). Hence $`h`$ is the identity on all of $`S_0`$, so $`h\in H`$, and therefore $`g=ah\in H`$. Thus $`S_1`$ also controls membership in $`H`$; by minimality of $`S_0`$ under inclusion, $`S_1=S_0`$, so $`w,\bar w\notin S_0`$.

Let $`B`$ be the set of places of $`E`$ at which the step is unramified, set $`A=T(B\setminus(S_0\cup\bar S_0))`$, and define $`F(x)=e_A+(1-e_A)x`$ for $`x\in R`$. At each $`u\in A`$ the inertia group is proper and the idele obtained by inserting any local unit at $`u`$ belongs to $`D`$. To see this, these assertions follow from the definition when the place below $`u`$ belongs to $`B`$. Otherwise the place below $`\bar u`$ belongs to $`B`$, since contraction of finite places commutes with complex conjugation. Conjugation transports inertia at $`\bar u`$ to inertia at $`u`$, since it transports the corresponding prime ideals and residue-field actions. It also transports local units, since complex conjugation preserves the valuation on completions. For any local unit $`a`$ at $`u`$, put $`z=\mathrm{Nm}_{E'/E}([a]_u)`$. The step condition gives $`\mu(z\bar z)=1`$ by taking the principal factor to be $`1`$. Since the finite idele norm commutes with complex conjugation and by the formula for the conjugate of a finite idele arising from a local unit, $`\bar z`$ is the norm of the conjugate unit inserted at $`\bar u`$. Its image under $`\mu`$ is $`1`$ by the condition at $`\bar u`$ and the adelic norm of a finite idele supported at one place. Thus $`\mu(z)=1`$ as required. The set $`A`$ is stable under complex conjugation and under the Galois action because it is of the form $`T(S)`$.

Consider the compact sets $`O\times(O^\times\setminus D)`$ and $`M_n(O)\times(K_0(E)\setminus H)`$. Here $`O^\times`$ is viewed as the group of finite ideles that are local units everywhere. Compactness follows from compactness of the everywhere-integral finite adeles, compactness of the finite ideles that are units at every finite place and compactness of $`K_0`$, since $`D`$ is open because [the kernel of a character pulled back along the finite idele norm is clopen](grh_is_clopen_norm_ker.md), and $`H`$ is open. At $`x=0`$, the first inequality holds for every $`(y,a)\in O\times(O^\times\setminus D)`$ and the second for every $`(X,g)\in M_n(O)\times(K_0(E)\setminus H)`$:

```math
a-F(x)y\ne 1,\qquad \iota(g)-F(x)X\ne I.
```

Indeed, $`F(0)=e_A`$. If $`a-e_Ay=1`$, then $`a_u=1`$ outside $`A`$. For $`u\in A`$ the local unit $`a_u`$ inserted at $`u`$ belongs to $`D`$ by the preceding argument. Thus every single-place factor of $`a`$ belongs to $`D`$. The subgroup $`D`$ is closed, so membership in a closed subgroup of the finite ideles gives $`a\in D`$, a contradiction. If $`\iota(g)-e_AX=I`$, take any $`w\in S_0`$ and a place $`u`$ above $`w`$, which exists by surjectivity of contraction on finite places. The component of $`e_A`$ at $`u`$ is zero, since the defining set for $`A`$ avoids $`S_0\cup\bar S_0`$. The image of $`g_w`$ in $`\mathrm{GL}_n(E'_u)`$ is therefore the identity. Injectivity of the map of completions gives $`g_w=I`$. This holds for all $`w\in S_0`$, so $`g\in H`$, again a contradiction.

Both expressions in the inequalities depend continuously on $`x`$ and the arguments in the compact sets. The complements of $`\{1\}`$ and $`\{I\}`$ are open in the corresponding Hausdorff spaces. Applying the tube lemma for a jointly continuous map on a compact slice twice and intersecting the resulting neighborhoods gives one neighborhood of $`0`$ on which both inequalities hold uniformly. By the description of neighborhoods of zero in the finite adele ring it contains $`NO`$ for a nonzero natural number $`N`$.

Let $`C`$ be the nonzero natural number supplied by the [uniform integral-adelic tameness criterion from residue vanishing](grh_exists_is_tame_at_level_int_adele_map.md). Write $`\tau_O`$ for the restriction of $`\sigma_R`$ to $`O`$. The property of $`C`$ used below is that $`\tau_O`$ is [tame of order](../definitions/grh_is_tame_at_level.md) $`p`$ at level $`d`$ whenever $`d\in O`$ is fixed by $`\tau_O`$ and reduces to zero at each finite place $`u`$ such that $`C`$ lies in the prime ideal of $`u`$ and inertia at $`u`$ is the full Galois group. Take

```math
m=F(NC)\in O,\qquad k=F((NC)^{-1})\in R.
```

At places of $`A`$ both have component $`1`$. At the other places the components are $`NC`$ and $`(NC)^{-1}`$, respectively. Thus $`mk=1`$. Since $`NC\in NO`$, the two uniform inequalities hold with $`F(x)=m`$. Define $`\mathcal K_u`$ to be the principal congruence subgroup $`\Gamma(m_u\mathcal O_u)`$ of $`\mathrm{GL}_n(\mathcal O_u)`$ of level $`m_u\mathcal O_u`$, a [row congruence subgroup](../definitions/grh_congruence_gl.md). Its defining condition inside $`\mathrm{GL}_n(\mathcal O_u)`$ is that every entry of $`k_u(g_u-I)`$ belong to $`\mathcal O_u`$. This gives the first assertion. It also gives $`\mathcal K_u=\mathrm{GL}_n(\mathcal O_u)`$ on $`A`$, where $`k_u=1`$. If $`w\in B`$ and $`K_w\subseteq H`$, the choice of $`S_0`$ gives $`T(\{w\})\subseteq A`$, proving the last assertion.

If $`b(g)\in K_{T_{\mathrm{all}}}(\mathcal K)`$, then $`g\in K_0(E)`$ because base change preserves and reflects integral subgroup membership. The congruences at all places give $`X=k(\iota(g)-I)\in M_n(O)`$. If $`g`$ were outside $`H`$, the second uniform inequality at $`F(x)=m`$ would give $`\iota(g)-mX\ne I`$. Since $`mk=1`$, the left-hand side is $`I`$. This proves the pullback inclusion.

Now fix any $`S`$ and put $`T=T(S)`$, $`e=e_T`$, and $`L=K_T(\mathcal K)`$. For $`g\in G_f(E',n)`$ we have

```math
g\in L\quad\Longleftrightarrow\quad ek(g-I)\in M_n(O).
```

The forward implication holds by the local congruences, since multiplication by $`e`$ sets all components outside $`T`$ to zero. For the converse, the displayed integrality gives the congruences at each $`u\in T`$. Multiplication by $`m_u\in\mathcal O_u`$ shows that $`g_u-I`$, and hence $`g_u`$, has integral entries. The place $`\bar u`$ also belongs to $`T`$, since $`T`$ is stable under conjugation. By unitarity, the entries of $`g_u^{-1}`$ are obtained by conjugating and transposing those of $`g_{\bar u}`$, as in the description of local components at conjugate places. Conjugation preserves local integrality, so $`g_u^{-1}`$ is integral as well. This gives $`g_u\in\mathrm{GL}_n(\mathcal O_u)`$ and completes the equivalence. Since $`M_n(O)`$ is open by openness of the everywhere integral finite adeles and the displayed matrix map is continuous, $`L`$ is open. Both $`e`$ and $`k`$ are fixed by $`\sigma_R`$, since the idempotents $`e_T`$ and $`e_A`$ of Galois-stable sets of places are Galois-fixed and $`NC`$ is rational. The automorphism $`\sigma_R`$ preserves and reflects integrality because base change preserves and reflects integrality of finite adeles. Applying it to the displayed equivalence therefore gives $`\tau(g)\in L`$ if and only if $`g\in L`$.

Apply [cocycle splitting and indicator matching at a unitary congruence level](grh_is_matching_pair_congruence_level.md) with integral ring $`O`$, ambient ring $`R`$, integral endomorphism $`\tau_O`$, ambient endomorphism $`\sigma_R`$, degree $`p`$, idempotent $`e`$, scalar level $`M=m`$, tame level $`d=em`$, multiplier $`v=ek`$, subgroup $`D`$, and map $`b`$. The hypotheses on the rings hold as follows. The integral adele ring is [profinite](../definitions/grh_is_profinite_ring.md) because the ring of integral finite adeles satisfies the profiniteness condition. It is integrally closed in $`R`$ because an integral equation over $`O`$ evaluates at each $`u`$ to an integral equation over the valuation ring $`\mathcal O_u`$. An element of $`E'_u`$ satisfying such an equation has valuation at most $`1`$. Otherwise its leading power would have strictly larger multiplicative valuation than every other term of the monic equation. Hence an element of $`R`$ integral over $`O`$ lies in $`O`$. Both endomorphisms commute with conjugation because induced maps on finite adeles commute with CM conjugation, the ambient action restricts to the integral action, and the inclusion $`O\hookrightarrow R`$ respects conjugation and scalar multiplication.

The tame-level property holds at $`0`$ by the defining property of $`C`$. It also holds at $`d=em`$. In fact $`d`$ is fixed by $`\tau_O`$ and by conjugation, since $`e`$ and $`e_A`$ are conjugation-stable idempotents and $`NC`$ is rational. If $`C`$ lies in the prime ideal at $`u`$ and inertia there is the whole Galois group, then $`u\notin A`$ by the proper-inertia property proved above. Thus $`m_u=NC`$ reduces to zero at $`u`$, since an integer reduces to zero exactly when it belongs to the prime ideal of the place, and so does $`d`$. For the fixed element required by the congruence theorem, take an integral finite adele $`c_0`$ of $`E`$ with $`c_0-\bar c_0`$ a unit, supplied by the existence of an integral finite adele whose difference with its conjugate is a unit using the stable-unramified hypothesis on $`E`$. Its image $`c\in O`$ under the induced map on integral finite adeles $`\widehat{\mathcal O}_E\to O`$ is fixed by $`\tau_O`$, since the base adele image is Galois-fixed. The image of $`c_0-\bar c_0`$ is $`c-\bar c`$ and is a unit in $`O`$.

The scalar identities for the congruence theorem are $`eM=d`$, $`dv=e`$, and $`ev=v`$, which follow from $`e^2=e`$ and $`mk=1`$. The required level condition, that $`v(g-I)`$ be the image of a matrix over $`O`$ exactly when $`g\in L`$, is the displayed integrality equivalence. Stability of $`L`$ has already been shown. Finally, if $`y,z\in O`$ satisfy $`(1+my)(1+mz)=1`$ in $`R`$, the unit $`a=1+my`$ has both itself and its inverse in $`O`$. Were $`a`$ outside $`D`$, the first uniform inequality with $`F(x)=m`$ would give $`a-my\ne 1`$, contradicting its definition. This verifies the required unit condition. The congruence theorem now shows that the twisted cocycles split in $`L`$ and that the stated indicators form a matching pair. By the definition of a matching pair above $`S`$, these are precisely the two remaining properties of $`L`$. The construction of $`\mathcal K`$ used only $`\sigma`$, the step data and $`H`$, so it applies to every $`S`$ and $`L`$ in the assertion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLevel.lean#L57-L113)

```lean
/-- For a step, σ ≠ 1 and H open: there are levels K_u ≤ GL_n(O_u) over E', maximal above
`IsStepUnramifiedAt` places w with K_w ≤ H, pulling back into H; each level L above S is open,
σ-stable, satisfies `CocyclesSplit`, and its indicators form a `IsMatchingPairAbove`. -/
lemma exists_baseChange_level {H} (hH : H.IsOpen) : ∃ K, (∀ u, K u ≤ Kw n u) ∧
  (∀ S L, L = localLevel n (placesAbove _ S) K → L.IsOpen ∧ (∀ k, galoisGf σ k ∈ L ↔ k ∈ L) ∧
  CocyclesSplit (finrank E E') (idem (placesAbove _ S)) L (galoisGf σ) ∧ IsMatchingPairAbove σ μ S L
  (indicator L 1 ∘ baseChangeGf (E' := E')) (indicator L 1)) ∧ (localLevel n univ
  K).comap baseChangeGf ≤ H ∧ ∀ w, IsStepUnramifiedAt E' μ w → maxCompactAt n w ≤ H →
  ∀ u ∈ placesAbove _ {w}, K u = Kw n u := by
  obtain ⟨⟨C, C₀, t⟩, S₀, hS, hS'⟩ := exists_isTameAtLevel_intAdeleMap hσ,
    exists_inf_trivialOn_le hH
  let A := placesAbove E' {w | IsStepUnramifiedAt E' μ w ∧ w ∉ conjClosure S₀}
  have un {u} (h : u ∈ A) := h.elim (·.1 u rfl) (·.1 _ (below_star u) |>.imp (by
    simpa using fun σ x b ↦ ⟨σ, _, by convert b; ext; apply map_star_CM σ.toRingHom⟩) fun b y _ ↦ by
    simpa [↓star_mul, ↓← units_map_adeleNorm_star, adeleNorm_locIdele, star_locIdele, *] using
      (hμ.apply_norm_eq_one_iff _).2 ⟨1, locIdele u y, rfl⟩)
  let F x := x + idem A * (1 - x)
  obtain ⟨N, N₀, U⟩ := mem_nhds_zero_finAdele_iff.1 (((isCompact_Ô.prod
    (isCompact_idelesUnitOff_empty.diff hμ.isClopen_normKer.2)).eventually_forall_mem (fun x p ↦
    p.2.1 - F x * p.1) {1}ᶜ fun z ⟨_, a, b⟩ ↦ isOpen_ne.mem_nhds fun e ↦
    b (mem_of_locIdele_mem hμ.isClopen_normKer.1 fun u ↦ congr(μ $(adeleNorm_locIdele
    ..)).trans (by_cases (un · |>.2 _ (mem_idelesUnitOff.1 a u id)) fun c ↦ by simp [(Units.ext (by
    simpa [F, c, ideleAt] using congr($e u)) : ideleAt u _ = 1)]))).and ((isCompact_Ô.matrix.prod
    (isCompact_Kf.diff hH)).eventually_forall_mem (fun x p ↦
    p.2.1.1.map (finAdeleIncl _ E') - F x • p.1) {1}ᶜ fun z ⟨_, a, b⟩ ↦ isOpen_ne.mem_nhds fun e ↦
    b (hS' ⟨a, Gf.mem_trivialOn.2 ((FinPlace.comap_surjective
    _).forall.2 fun u c ↦ Units.ext (ext fun i j ↦ RingHom.injective _ (congr($(eq_add_of_sub_eq e)
    i j u).trans (by simp +contextual [F, A, apply_ite, placesAbove, mod_cast c]))))⟩)))
  specialize U C (by simp); let m : Ô _ := N * C + ⟨_, idem_mem_Ô A⟩ * (1 - N * C)
  let k := F ((N * C)⁻¹ : E')
  have hk : m * k = 1 := by dsimp [m]; grind [idem_mul_self, map_natCast,
    congr(($(@mul_inv_cancel₀ E' _ (N * C) (by positivity)) : 𝔸f E'))]
  have hK {u g} : g ∈ congruenceGL ((v.leSubmodule 1).comap (.mulLeft _ (k u))) id ↔ g ∈ Kw n u ∧
    ∀ i j, _ * _ ∈ LocInt u := .rfl
  refine ⟨_, fun _ _ ↦ (hK.1 · |>.1), fun S L hL ↦ ?_, fun g h ↦ by
    simp [localLevel, atPlace_sub_one_apply, forall_and, *, -Matrix.sub_apply, ← mem_Kf_iff,
      baseChangeGf_mem_Kf] at h
    exact by_contra (U.2 (k • _, g) ⟨fun _ _ ↦ mem_Ô.2 (h.2 · ..), h.1, ·⟩
      (by erw [smul_smul, hk, one_smul, sub_sub_self]; rfl)), fun w b c u hu ↦ by
    ext; simp +contextual [↓hK, k, F, mem_intGL, sub_mem, show u ∈ A by grind [placesAbove]]⟩
  have hL' g : g ∈ L ↔ ∀ a b, idem (placesAbove _ S) * k * (g.1.1 - 1) a b ∈ Ô _ := by
    simp only [*, mem_localLevel, mul_assoc, idem_mul_mem_Ô, finAdele_mul_apply,
      ← atPlace_sub_one_apply, forall_and, mem_intGL]; rw [and_iff_right_of_imp fun H ↦ ?_]; tauto
    have a := (mul_mem (mem_Ô.1 m.2 _) <| H · · · ·)
    simp [← mul_assoc, ← finAdele_mul_apply, hk, sub_eq_add_neg, add_mem_cancel_right] at a
    exact ⟨a, fun w h i j ↦ (v_locMap_le_one ..).1 (g.atPlace_star rfl ▸ a _ (by simpa) ..)⟩
  refine have a g := ?_; ⟨(ext hL').symm.subst isOpen_Ô.matrix.preimage_of_continuous, a,
      isMatchingPair_congruence_level ⟨_, idem_mem_Ô _⟩ isProfiniteRing_intAdeles (t 0 ?_ ?_) ?_
      (((map_sub ..).trans (congrArg _ ?_)).subst (exists_isUnit_sub_star_Ohat.choose_spec.map
      (intAdeleMap (algebraMap E _)))) ?_ (t (_ * m) ?_ fun u c b ↦ by
    simp [m, by simpa using algebraMap_ResField_eq_zero.2 c, un.mt, b]) ?_
    ⟨(star_mul' ·.1)⟩ (Subring.isIntegrallyClosedIn_iff.2 fun _ h ↦ mem_Ô.2 fun u ↦
    ((Valuation.integer.integers (v.comap (evalAt u))).mem_of_integral (h.map_of_comp_eq
    (Subring.inclusion (iInf_le ..)) 1 rfl) :)) _ rfl ?_ ?_ ((mul_mul_mul_comm ..).trans (by
    simp [*])) ?_ (hL' · |>.trans ⟨fun h ↦ ⟨(⟨_, h · ·⟩), rfl⟩, (congrFun₂ ·.choose_spec · ·
    |>.subst (prop _))⟩) fun y z _ ↦ by_contra (U.1 (_, _) ⟨y.2, by simp [coe_idelesUnitOff_empty,
      mul_mem, add_mem, Submonoid.mem_units_iff], ·⟩ (add_sub_cancel_right ..))⟩
  simp +zetaDelta [hL', ↓← adeleMap_mem_Ohat σ.toRingHom (x := _ * (g.1.1 - 1) _ _)]; rfl
  all_goals simp +zetaDelta [a, intAdeleMap, ← coe_inj, star_idem, preimage,
    adeleMap_star, mem_range_finAdeleIncl_iff.1, ← mul_assoc]
```
