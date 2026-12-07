---
type: lemma
title: "A cardinality bound for Selmer cocycles with auxiliary ramification"
status: draft
source:
  kind: note
depends_on: [grh_exists_mem_of_orbit_reps, grh_eq_zero_on_decomp_group, lib_decomposition_group_onto_residue_automorphisms, lib_finite_local_galois_cohomology, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [lib_continuous_cochain_cohomology, grh_split_places, grh_has_few_cocycles, grh_selmer_z1, grh_z1, grh_d0, grh_fin_place, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "selmerZ1.card_mul_pow_le"
  module: "Lib.ClassField.GreenbergWiles.SelmerRelations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerRelations.lean"
  lines: "22-48"
  statement_hash: "0da39cb72724"
  proof_hash: "f6d4343873dc"
---

## Statement

Let $`K`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`G=\mathrm{Gal}(\Omega/K)`$ with its Krull topology, let $`R`$ be a commutative ring, and let $`M`$ be a discrete $`R`$-module with a continuous $`R`$-linear action $`\rho`$ of $`G`$. Write $`\Sigma_f(K)`$ for the set of finite places of $`K`$, the nonzero prime ideals of $`\mathcal O_K`$ and $`\mathfrak p_v`$ for the ideal corresponding to $`v`$. For a valuation subring $`B`$ of $`\Omega`$, let $`D_B`$ be its stabilizer in $`G`$ and $`I_B`$ the subgroup of $`D_B`$ acting trivially on its residue field. For $`E\subseteq\Sigma_f(K)`$, let $`\mathrm{In}(E)`$ be the union of $`I_B`$ over all $`v\in E`$ and all $`B`$ lying over $`v`$. Here $`B`$ lies over $`v`$ if its maximal ideal contracts to $`\mathfrak p_v`$ in $`\mathcal O_K`$.

Let $`S`$ be a finite set of finite places of $`K`$, and choose a valuation subring $`A_v`$ of $`\Omega`$ for every finite place $`v`$. Assume that $`\rho(g)=1`$ for every $`g\in\mathrm{In}(S^c)`$ and that $`A_v`$ lies over $`v`$ for every $`v`$. For every finite place $`v`$, let $`L_v`$ be an $`R`$-submodule of the module of all functions $`D_{A_v}\to M`$. Assume that for each $`v\in S`$, $`L_v`$ contains every function $`g\mapsto\rho(g)a-a`$ on $`D_{A_v}`$ for $`a\in M`$. Also assume $`\rho(c)=1`$ for every complex conjugation $`c\in G`$, where this means that some embedding $`j:\Omega\to\mathbb C`$ satisfies $`j(cx)=\overline{j(x)}`$ for every $`x\in\Omega`$.

Let $`m`$ be a nonzero natural number and assume $`M`$ is finite. Let $`k\in\mathbb N`$, let $`U`$ be an open normal subgroup of $`G`$, let $`N\in\mathbb N`$, let $`I\subseteq G`$, and let $`\iota`$ be an index type. Assume $`N\ne0`$, and put $`T=\{v\in\Sigma_f(K)\mid N\in\mathfrak p_v\}`$, where membership uses the image of $`N`$ in $`\mathcal O_K`$. Let $`s\in\mathrm{Split}_\iota(m,N,I,U)`$ be a [splitting datum](../definitions/grh_split_places.md). Its conditions are as follows.

- The cyclotomic character modulo $`m`$ is trivial on $`U`$, and $`m\mid N`$.
- The datum gives an injective family $`(v_i)_{i\in\iota}`$ of finite places with $`N\notin\mathfrak p_{v_i}`$. For each $`i`$, it gives a valuation subring $`B_i`$ over $`v_i`$ and an element $`\phi_i\in U`$ that stabilizes $`B_i`$ and acts on its residue field by $`x\mapsto x^{q_{v_i}}`$, where $`q_v=\#(\mathcal O_K/\mathfrak p_v)`$.
- With $`P=\{v_i\mid i\in\iota\}`$, one has $`I=\mathrm{In}((T\cup P)^c)`$. For every $`v\notin T`$ and every $`B`$ over $`v`$, one has $`I_B\subseteq U`$.
- For every intermediate number field $`K\subseteq F\subseteq\Omega^U`$, the principal finite ideles of $`F`$ and the finite ideles of $`F`$ that are local units at every finite place $`w`$ with $`N\notin\mathfrak p_w`$ generate the whole group of finite ideles of $`F`$.

Let $`X=\Sigma_\Omega(N\infty)`$ be the set of places of $`\Omega`$ above $`N`$ and $`\infty`$, the disjoint union of the valuation subrings $`B`$ of $`\Omega`$ with $`B(N)<1`$ and the infinite places of $`\Omega`$, with the induced $`G`$-action. Here $`B(N)`$ denotes the multiplicative valuation of $`N`$ associated to $`B`$. Assume that the set of pairs $`(f,z)`$, with $`f:X\to M`$ and $`z:G\to M`$, satisfying all of the following conditions is finite and has positive cardinality at most $`(\#M)^k`$.

- The function $`z`$ is continuous.
- For every $`g\in G`$ and $`x\in X`$, one has $`\rho(g)f(x)=f(gx)+z(g)`$.
- For every $`g\in I`$, one has $`z(g)=0`$.

Assume finally that $`S\subseteq T`$. Write $`V_K^\infty`$ for the set of infinite places of $`K`$. Let $`\mathcal S=Z^1_{\mathcal L}(M)`$ be the [Selmer module of continuous](../definitions/grh_selmer_z1.md) $`1`$-cocycles for the local data $`\mathcal L=(S,P,(A_v)_v,(L_v)_v)`$, that is, the $`R`$-module of continuous $`1`$-cocycles $`z:G\to M`$ satisfying $`z|_{D_{A_v}}\in L_v`$ for every $`v\in S`$, vanishing on every complex conjugation, and vanishing on $`\mathrm{In}((S\cup P)^c)`$. The cocycle convention is $`z(gh)=z(g)+\rho(g)z(h)`$. Write $`Z^1(\rho|_{D_{A_v}})`$ for the [continuous](../definitions/grh_z1.md) $`1`$-cocycles for the restricted action on $`M`$. Write $`\#`$ for natural-number cardinality as in item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Then

```math
\#\mathcal S\,(\#M)^{\#S+\#V_K^\infty}
\le (\#M)^k\prod_{v\in S}\#\bigl(L_v\cap Z^1(\rho|_{D_{A_v}})\bigr).
```

## Proof

The set $`T`$ is finite because the nonzero principal ideal $`(N)`$ has only finitely many prime divisors in $`\mathcal O_K`$. Set $`Y=T\sqcup V_K^\infty`$ and $`J_v=L_v\cap Z^1(\rho|_{D_{A_v}})`$. For each $`v\in T\setminus S`$, choose an arithmetic Frobenius $`\sigma_v`$ at $`A_v`$ over $`v`$, which exists because $`A_v`$ lies over $`v`$ and [the decomposition group maps onto the automorphisms of the residue field extension](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md). For $`a\in M^Y`$, write $`a_v`$ for its coordinate at the finite place $`v\in T`$, and write $`d_0 a_v`$ for the global coboundary $`g\mapsto\rho(g)a_v-a_v`$. This is a continuous cocycle, by the [coboundary map to continuous](../library/neukirch_cohomology_number_fields/definitions/lib_continuous_cochain_cohomology.md) $`1`$-cocycles.

Define an additive homomorphism

```math
\Phi:\mathcal S\times M^Y\longrightarrow
\left(\prod_{v\in S}J_v\right)\times M^{T\setminus S}
```

by sending $`(z,a)`$ to the family $`((z-d_0 a_v)|_{D_{A_v}})_{v\in S}`$ together with the family $`((z-d_0 a_v)(\sigma_v))_{v\in T\setminus S}`$. For $`v\in S`$, the two terms in the restricted difference lie in $`L_v`$ by the Selmer condition and the coboundary hypothesis, respectively. They are continuous cocycles for the restricted action because restriction along the subgroup inclusion preserves continuity and the cocycle identity. This gives membership in $`J_v`$. Additivity follows from the pointwise operations and the additivity of $`a_v\mapsto d_0 a_v`$.

In the finite summand of $`X`$, the maximal ideal of $`B`$ contracts to a prime of $`\mathcal O_K`$ containing $`N`$, since $`B(N)<1`$. The prime is nonzero because $`N\ne0`$, so it determines a place $`v\in T`$. Contraction is invariant under $`G`$ because $`G`$ fixes $`K`$ pointwise. For every $`v\in T`$, $`A_v`$ belongs to the fiber over $`v`$ because it lies over $`v`$ and $`N\in\mathfrak p_v`$. Since $`\Omega`$ is an algebraic closure of $`K`$, the conjugacy assertion of [the decomposition and inertia theorem](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) shows that $`G`$ acts transitively on this fiber.

In the infinite summand, restriction to $`K`$ is constant on each $`G`$-orbit. Every infinite place of $`K`$ has a representative embedding into $`\mathbb C`$, which extends to $`\Omega`$ because $`\Omega/K`$ is algebraic and $`\mathbb C`$ is algebraically closed. For two places over the same infinite place of $`K`$, choose representatives $`j_1,j_2:\Omega\hookrightarrow\mathbb C`$ agreeing on $`K`$, conjugating one embedding if necessary. Both have image the field of algebraic numbers in $`\mathbb C`$, since $`\Omega`$ is an algebraic closure of $`\mathbb Q`$. Thus $`g=j_1^{-1}j_2`$ belongs to $`G`$, and $`j_2=j_1\circ g`$ places their induced infinite places in the same $`G`$-orbit.

The action preserves the two summands. Accordingly, take $`x_v=A_v`$ for $`v\in T`$ and choose one prolongation $`x_y`$ for each $`y\in V_K^\infty`$. The map $`y\mapsto G\cdot x_y`$ is a bijection from $`Y`$ to the orbit set of $`X`$.

Fix $`(z,a)\in\ker\Phi`$. Since $`S\subseteq T`$ and $`I=\mathrm{In}((T\cup P)^c)`$, every element of $`I`$ is in $`\mathrm{In}((S\cup P)^c)`$. Thus $`z`$ vanishes on $`I`$.

For each $`y\in Y`$ and each $`g`$ fixing $`x_y`$, we claim that $`z(g)=\rho(g)a(y)-a(y)`$. At the finite representative $`A_v`$, the stabilizer is $`D_{A_v}`$. For $`v\in S`$, the first component of $`\Phi(z,a)=0`$ gives the claim. For $`v\in T\setminus S`$, the condition $`N\notin\mathfrak p_{v_i}`$ for every $`i`$ gives $`v\notin P`$. Thus $`z`$ vanishes on $`I_{A_v}`$, and the hypothesis on the action outside $`S`$ gives $`\rho(g)=1`$ on $`I_{A_v}`$. Consequently $`z-d_0 a_v`$ vanishes on $`I_{A_v}`$. It vanishes at $`\sigma_v`$ by the second component of $`\Phi(z,a)=0`$. Applying [vanishing of a continuous cocycle on the decomposition group](grh_eq_zero_on_decomp_group.md) to the continuous cocycle $`z-d_0 a_v`$ gives its vanishing on $`D_{A_v}`$, as required. At an infinite representative induced by an embedding $`j:\Omega\hookrightarrow\mathbb C`$, if $`g`$ fixes the place, then $`j\circ g`$ and $`j`$ induce the same place. Thus $`j\circ g=j`$ or $`j\circ g=\overline j`$. Injectivity of $`j`$ gives $`g=1`$ in the first case, and the second case makes $`g`$ a complex conjugation. The cocycle identity gives $`z(1)=0`$. For a complex conjugation $`c`$, the Selmer condition gives $`z(c)=0`$ and the action hypothesis gives $`\rho(c)=1`$. These facts give the claimed identity at every infinite representative as well.

Construct a function $`f:X\to M`$ by the orbit formula

```math
f(gx_y)=\rho(g)a(y)-z(g).
```

The orbit determines $`y`$ uniquely. If another expression for the same point uses $`gh`$ in place of $`g`$, then $`h`$ fixes $`x_y`$. The stabilizer identity and the cocycle identity give

```math
\rho(gh)a(y)-z(gh)
=\rho(g)\bigl(\rho(h)a(y)-z(h)\bigr)-z(g)
=\rho(g)a(y)-z(g).
```

Thus $`f`$ is well defined, and $`f(x_y)=a(y)`$ because $`z(1)=0`$. For $`t\in G`$ and $`x=gx_y`$, the cocycle identity gives

```math
f(tx)=\rho(tg)a(y)-z(tg)=\rho(t)f(x)-z(t).
```

Together with continuity of $`z`$ and its vanishing on $`I`$, this puts $`(f,z)`$ in the set of pairs bounded in the hypothesis. This is the construction of [extending a cocycle trivialisation from orbit representatives](grh_exists_mem_of_orbit_reps.md). The map $`(z,a)\mapsto(f,z)`$ on $`\ker\Phi`$ is injective because $`z`$ is its second component and $`a`$ is recovered by evaluating $`f`$ on the representatives. The hypothesis therefore gives $`\#\ker\Phi\le(\#M)^k`$, with $`\ker\Phi`$ finite.

For each $`v\in S`$, let $`p`$ be the residue characteristic of $`\mathfrak p_v`$. Since $`\Omega`$ is an algebraic closure of $`K`$ and $`A_v`$ lies over $`v`$, part 1 of [the decomposition and inertia groups of a place of an algebraic closure](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) gives an embedding $`\tau\colon\Omega\to\overline{\mathbb Q}_p`$ with $`\tau^{-1}(\mathcal O_{\overline{\mathbb Q}_p})=A_v`$, a completion $`K_v=\mathbb Q_p\,\tau(K)\subseteq\overline{\mathbb Q}_p`$ of $`K`$ at $`v`$, and a topological group isomorphism $`j_v\colon D_{A_v}\xrightarrow{\sim}\mathrm{Gal}(\overline{K_v}/K_v)`$ (with $`\overline{K_v}=\overline{\mathbb Q}_p`$, where $`D_{A_v}`$ carries the subspace topology from $`G`$ and $`\mathrm{Gal}(\overline{K_v}/K_v)`$ the profinite topology). Because $`K`$ is a number field, $`K_v`$ is a finite extension of $`\mathbb Q_p`$. Transporting the continuous restricted action $`\rho|_{D_{A_v}}`$ along $`j_v^{-1}`$ makes the finite discrete abelian group $`M`$ a continuous $`\mathrm{Gal}(\overline{K_v}/K_v)`$-module, so [the finiteness of continuous cocycles of a local Galois group with values in a finite discrete module](../library/serre_galois_cohomology/assets/lib_finite_local_galois_cohomology.md) gives finiteness of $`Z^1(\mathrm{Gal}(\overline{K_v}/K_v),M)`$. Precomposition with the topological isomorphism $`j_v`$ identifies $`Z^1(\mathrm{Gal}(\overline{K_v}/K_v),M)`$ with $`Z^1(\rho|_{D_{A_v}})`$, which is therefore finite, and hence $`J_v=L_v\cap Z^1(\rho|_{D_{A_v}})`$ is finite. The codomain of $`\Phi`$ is therefore finite. Each fiber over an element of $`\mathrm{im}\Phi`$ is a coset of $`\ker\Phi`$. It follows that the domain is finite and its cardinality is $`\#\ker\Phi\cdot\#\mathrm{im}\Phi`$. Bounding the image by the size of the codomain yields

```math
\#\mathcal S\,(\#M)^{\#T+\#V_K^\infty}
\le (\#M)^k\left(\prod_{v\in S}\#J_v\right)(\#M)^{\#(T\setminus S)}.
```

Since $`S\subseteq T`$, one has $`\#T=\#S+\#(T\setminus S)`$. The module $`M`$ contains zero and is finite, so $`(\#M)^{\#(T\setminus S)}`$ is positive. Canceling this factor gives the stated inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerRelations.lean#L22-L48)

```lean
/-- Let M be finite, unramified outside S (primes dividing N), fixed by complex conjugations, with
at most (#M)^k trivialised cocycles, and B¹ ⊂ L_v on S. Then `selmerZ1`, ramification allowed at the
primes of s, has #selmerZ1·(#M)^(#S+#∞) ≤ (#M)^k·∏_{v∈S} #(L_v ∩ Z¹), ∞ the infinite places of K. -/
theorem card_mul_pow_le [Finite M] {k U N I ι} [NeZero N] (s : SplitPlaces m N I U ι) (hk :
  M.HasFewCocycles (PlaceAboveS N) I k)
  (hT : ∀ v ∈ S, ↑N ∈ v.1) : .card (selmerZ1 M S A L (range s.v)) * .card M ^ (#S + card
  (InfinitePlace K)) ≤ Nat.card M ^ k * ∏ v ∈ S, .card ↥(L v ⊓ Z1 (M.restrictTo _).ρ) := by
  let J := (L · ⊓ Z1 (M.restrictTo _).ρ)
  let T := {v : FinPlace K | ↑N ∈ v.1}
  obtain ⟨_ : Finite T, ⟨⟩⟩ := finite_natCast_mem N, Nat.card_pos_iff.1 hk.1
  let F : selmerZ1 M S A L (range s.v) × (T ⊕ InfinitePlace K → M) →+ (∀ v : S, J v) × (↥(T \ S) →
    M) := .mk' (fun (y, m) ↦ (fun ⟨v, h⟩ ↦ ⟨_, sub_mem ⟨y.2.2.1 v h, .imp (·.comp (by fun_prop)) (by
    tauto) y.2.1.1⟩ ⟨hL v h ⟨m (.inl ⟨v, hT v h⟩), rfl⟩, (coboundary _ _).2⟩⟩, fun v ↦ (y - d0 M.ρ
    (m (.inl ⟨v, v.2.1⟩))) ((hA v).exists_isFrob _).choose)) (by intros; ext <;> simp <;> abel)
  choose f hf e using fun a : F.ker ↦ a.1.1.2.elim fun ⟨b, u⟩ C ↦
    trivialisedCocycles.exists_mem_of_orbit_reps (PlaceAboveS.bijective_orbits _ N hA) b (u · ∘
    .imp (by grind) ∘ (s.mem_inertia_iff _).1) a.1.2 (by
    rintro ⟨v, n⟩ g e <;> injections
    · exact sub_eq_zero.1 (byCases (congr($(a.2).1 ⟨v, ·⟩ |>.1 ⟨g, ‹_›⟩)) fun h ↦
        Z1.eq_zero_on_decompGroup (⟨_, b⟩ - M.coboundary _) (hA v) (choose_spec _)
        (fun g i ↦ by simpa [hu g ⟨v, by tauto⟩] using u g ⟨v,
        (·.elim h fun ⟨j, e⟩ ↦ s.level_notMem j (e ▸ n)), _, hA v, i⟩)
          (congr($(a.2).2 ⟨v, n, h⟩) :) g ‹_›)
    cases eq_one_or_isComplexConj ‹_›; simpa [*] using b.2 1 1; simp [*, by simpa using C.2])
  have {v} : Finite (J v) :=
    .inter_of_right (((hA v).decompGroup_spec _).1.finite_Z1_local (M.restrictTo _)) _
  simpa [Nat.card_fun, Nat.card_pi, ← ncard_sdiff_add_ncard_of_subset (t := T) hT, pow_add,
    ← S.prod_attach, add_rotate (ncard _), ← mul_assoc] using! F.ker.card_mul_index.ge.trans
    (mul_le_mul' (hk.2.trans' (Nat.card_le_card_of_injective (⟨_, hf ·⟩) fun _ _ _ ↦ by
    ext <;> grind)) ((AddSubgroup.index_ker F).trans_le F.range.card_le_card_addGroup))
```
