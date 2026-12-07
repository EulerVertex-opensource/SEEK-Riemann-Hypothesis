---
type: lemma
title: "A prime-degree step cut out by a symmetrised Galois character"
status: draft
source:
  kind: note
depends_on: [grh_continuous_artin_map_2, grh_artin_map_principal_idele, grh_abelian_lift_symmetrise, grh_char_artin_map_eq_one_iff, lib_conjugacy_of_extended_valuations, grh_ramification_in_tower, lib_dedekind_different_theorem]
uses_definitions: [grh_stably_unram, grh_symmetrise, grh_is_step, grh_step_field, grh_idele_char, grh_closure_place, grh_fin_place, grh_inertia_group, grh_is_place_over_2, grh_cm_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isStep_stepField"
  module: "Lib.GaloisRep.Main.AttachedDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDeterminant.lean"
  lines: "63-83"
  statement_hash: "299fbfb0662b"
  proof_hash: "30315d3074d5"
---

## Statement

Fix the algebraic closure $`\Omega`$ of $`\mathbb Q`$ used in the construction. Let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, put $`G=\mathrm{Gal}(\Omega/E)`$, and let $`\chi\colon G\to\mathbb Q/\mathbb Z`$ be a continuous character, with discrete target. Suppose $`E`$ contains a primitive $`5040`$th root of unity, so that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`p\in\mathbb N`$ be prime and suppose $`p\chi=0`$.

For the chosen complex conjugation $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$, set $`\chi^{\mathrm{sym}}(g)=\chi(g)+\chi(\mathsf cg\mathsf c)`$, the [symmetrisation](../definitions/grh_symmetrise.md) of $`\chi`$, and let $`L=\Omega^{\ker\chi^{\mathrm{sym}}}`$ be the [step field](../definitions/grh_step_field.md). Let $`g_0\in G`$ satisfy $`\chi^{\mathrm{sym}}(g_0)\ne 0`$. Suppose that for every valuation subring $`A`$ of $`\Omega`$ and every nonzero prime ideal $`\mathfrak u`$ of $`\mathcal O_E`$, if $`A`$ lies over $`\mathfrak u`$ and $`p\in\mathfrak u`$, then the inertia subgroup $`I_A`$ of $`G`$ at $`A`$ is contained in $`\ker\chi^{\mathrm{sym}}`$. Here lying over means that for each $`a\in\mathcal O_E`$, the valuation of its image in $`\Omega`$ is strictly less than $`1`$ exactly when $`a\in\mathfrak u`$.

Write $`J_K=\mathbb A_{K,f}^{\times}`$ for the group of finite ideles of a number field $`K`$. Let $`\mathrm{Art}_E\colon J_E\to G^{\mathrm{ab}}_{\mathrm{top}}`$ be the global Artin map, let $`\chi^{\mathrm{ab}}`$ be the character induced by $`\chi`$ on the topological abelianisation, and let $`\chi_{\mathbb A}(z)=\exp(2\pi i\,\chi^{\mathrm{ab}}(\mathrm{Art}_E(z)))`$ be the [finite idele character](../definitions/grh_idele_char.md) of $`\chi`$. Then $`[L:E]=p`$ and $`(L,\chi_{\mathbb A})`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Explicitly, $`E`$ contains a primitive $`5040`$th root of unity, $`L`$ is a CM number field Galois of prime degree over $`E`$, and there exists $`b\in\mathcal O_L`$ with $`\mathrm{Tr}_{L/E}(b)=1`$. The kernel of $`\chi_{\mathbb A}`$ is open, and $`\chi_{\mathbb A}(\mathrm{pr}_E(x))=1`$ for every $`x\in E^\times`$, where $`\mathrm{pr}_E`$ is the diagonal inclusion into $`J_E`$. For every $`z\in J_E`$,

```math
\chi_{\mathbb A}(zz^c)=1\quad\Longleftrightarrow\quad\exists x\in E^\times\ \exists y\in J_L,\quad z=\mathrm{pr}_E(x)\,N_{L/E}(y),
```

where $`z^c`$ is the action of complex conjugation on finite ideles and $`N_{L/E}`$ is the algebra norm on finite adeles restricted to units.

## Proof

Put $`H=\ker\chi^{\mathrm{sym}}`$. The map $`g\mapsto\mathsf cg\mathsf c`$ is continuous, so $`\chi^{\mathrm{sym}}`$ is continuous and $`H`$ is open and closed because $`\mathbb Q/\mathbb Z`$ is discrete. Since $`H`$ is an open normal subgroup of the compact group $`G`$, it has finite index in $`G`$, so the fixed-field results give that $`L=\Omega^H`$ is a finite Galois extension of $`E`$ and in particular a number field.

We show that $`L`$ is a CM field. By definition of the [chosen complex conjugation](../definitions/grh_cm_conj.md) $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$, there is a field embedding $`j\colon\Omega\hookrightarrow\mathbb C`$ with $`j(\mathsf c(x))=\overline{j(x)}`$ for all $`x\in\Omega`$. Injectivity of $`j`$ gives $`\mathsf c^2=\mathrm{id}`$, so $`(g^{\mathsf c})^{\mathsf c}=g`$ for all $`g\in G`$, where $`g^{\mathsf c}=\mathsf c g\mathsf c`$. Hence for every $`h\in H`$,

```math
\chi^{\mathrm{sym}}(h^{\mathsf c})=\chi(h^{\mathsf c})+\chi((h^{\mathsf c})^{\mathsf c})=\chi(h^{\mathsf c})+\chi(h)=\chi^{\mathrm{sym}}(h)=0,
```

so $`h^{\mathsf c}\in H`$. For any $`y\in L`$ and $`h\in H`$, this yields $`\mathsf c(h(\mathsf c(y)))=h^{\mathsf c}(y)=y`$, and applying $`\mathsf c`$ gives $`h(\mathsf c(y))=\mathsf c(y)`$; thus $`\mathsf c(y)\in L`$.

Next, let $`\varphi\colon L\to\mathbb C`$ be any field embedding, and extend it to an embedding $`J\colon\Omega\to\mathbb C`$. Because $`E`$ is a CM field, every complex embedding of $`E`$ intertwines its CM conjugation $`a\mapsto\bar a`$ with complex conjugation on $`\mathbb C`$. Applied to $`j|_E`$, this gives $`j(\mathsf c(a))=\overline{j(a)}=j(\bar a)`$, whence $`\mathsf c(a)=\bar a`$ in $`\Omega`$ for every $`a\in E`$. Applied to $`J|_E`$, it then yields $`(J\circ\mathsf c)(a)=J(\bar a)=\overline{J(a)}`$ for all $`a\in E`$. Since $`\Omega/E`$ is algebraic and $`(J\circ\mathsf c)|_E=\overline J|_E`$, both embeddings map $`\Omega`$ onto the algebraic closure of $`\overline J(E)`$ in $`\mathbb C`$, so $`g=(J\circ\mathsf c)^{-1}\circ\overline J`$ lies in $`G=\mathrm{Gal}(\Omega/E)`$ and satisfies $`J(\mathsf c(g(x)))=\overline{J(x)}`$ for all $`x\in\Omega`$. Applying this identity twice gives, for every $`x\in\Omega`$,

```math
J\bigl(g^{\mathsf c}(g(x))\bigr)=J\bigl(\mathsf c(g(\mathsf c(g(x))))\bigr)=\overline{J(\mathsf c(g(x)))}=\overline{\overline{J(x)}}=J(x),
```

so $`g^{\mathsf c}g=1`$ by injectivity of $`J`$. Hence $`g^{\mathsf c}=g^{-1}`$ and $`\chi^{\mathrm{sym}}(g)=\chi(g)+\chi(g^{-1})=0`$, meaning $`g\in H`$. For every $`y\in L`$ we therefore have $`g(y)=y`$, and consequently

```math
\varphi(\mathsf c(y))=J(\mathsf c(y))=J(\mathsf c(g(y)))=\overline{J(y)}=\overline{\varphi(y)}.
```

Since $`E`$ is totally complex and embeds into $`L`$, the number field $`L`$ is totally complex. Let $`K`$ be the maximal totally real subfield of $`L`$, consisting of the elements of $`L`$ whose images under every embedding $`L\to\mathbb C`$ are real. Restriction of infinite places from $`L`$ to $`K`$ is surjective because every embedding $`K\to\mathbb C`$ extends to $`L`$. It is also injective: if two infinite places $`v,w`$ of $`L`$ agree on $`K`$, then for every $`x\in L`$ and every embedding $`\varphi\colon L\to\mathbb C`$ we have $`\varphi(x\,\mathsf c(x))=\varphi(x)\overline{\varphi(x)}=|\varphi(x)|^2\in\mathbb R`$, so $`x\,\mathsf c(x)\in K`$. Using representing embeddings for $`v`$ and $`w`$ then gives $`v(x)^2=v(x\,\mathsf c(x))=w(x\,\mathsf c(x))=w(x)^2`$, forcing $`v(x)=w(x)`$ by nonnegativity and thus $`v=w`$. Consequently $`L`$ and $`K`$ have the same number of infinite places. Because $`K`$ is totally real and $`L`$ is totally complex, the degree formula gives $`[K:\mathbb Q]`$ infinite places for $`K`$ and $`[L:\mathbb Q]/2`$ infinite places for $`L`$. Thus $`[L:\mathbb Q]=2[K:\mathbb Q]`$, and the tower law gives $`[L:K]=2`$, showing that $`L`$ is a CM field.

By the dimension of the fixed field of a closed subgroup and the first isomorphism theorem, $`[L:E]=[G:H]=|\mathrm{im}\chi^{\mathrm{sym}}|`$. Since $`p\chi=0`$, also $`p\chi^{\mathrm{sym}}=0`$. The $`p`$-torsion of $`\mathbb Q/\mathbb Z`$ is the cyclic group of order $`p`$ consisting of the classes of $`k/p`$ for $`0\le k< p`$ (the image of the embedding $`\iota_p\colon\mathbb Z/p\hookrightarrow\mathbb Q/\mathbb Z`$). The image of $`\chi^{\mathrm{sym}}`$ is a nontrivial subgroup of this group because $`\chi^{\mathrm{sym}}(g_0)\ne 0`$. It therefore has order $`p`$.

By [the continuity of the global Artin map](grh_continuous_artin_map_2.md) and the forward implication of the characterization of continuity via open character kernels, the kernel of $`\chi^{\mathrm{ab}}\circ\mathrm{Art}_E`$ is open. Since the exponential $`x\mapsto e^{2\pi ix}`$ on $`\mathbb Q/\mathbb Z`$ has trivial kernel, it is also the kernel of $`\chi_{\mathbb A}`$. Every element of $`E^\times`$ is totally positive in the sense of the reciprocity theorem, since $`E`$ has no real embeddings. Thus [the vanishing of the Artin map on totally positive principal ideles](grh_artin_map_principal_idele.md) gives $`\mathrm{Art}_E(\mathrm{pr}_E(x))=1`$ for every $`x\in E^\times`$, and hence $`\chi_{\mathbb A}(\mathrm{pr}_E(x))=1`$.

In additive notation for $`\mathbb Q/\mathbb Z`$, [the evaluation of a symmetrised character on the Artin image of a finite idele](grh_abelian_lift_symmetrise.md) gives

```math
(\chi^{\mathrm{sym}})^{\mathrm{ab}}(\mathrm{Art}_E(z))=\chi^{\mathrm{ab}}(\mathrm{Art}_E(z))+\chi^{\mathrm{ab}}(\mathrm{Art}_E(z^c)).
```

Since $`\chi_{\mathbb A}`$ is multiplicative and the exponential is $`1`$ exactly at the zero class, this shows that $`\chi_{\mathbb A}(zz^c)=1`$ exactly when $`(\chi^{\mathrm{sym}})^{\mathrm{ab}}(\mathrm{Art}_E(z))=0`$. The closed-subgroup fixed-field instance gives the required profinite Galois action of $`H`$ on $`\Omega/L`$, with the embeddings compatible through $`E\subseteq L\subseteq\Omega`$. Hence [the description of the kernel of a character of the Artin map](grh_char_artin_map_eq_one_iff.md) applied to $`\chi^{\mathrm{sym}}`$ and $`L`$ identifies the last condition with $`z=\mathrm{pr}_E(x)N_{L/E}(y)`$ for a totally positive $`x\in E^\times`$ and a $`y\in J_L`$. Total positivity is automatic here, giving the required equivalence.

Put $`R=\mathcal O_E`$ and $`S=\mathcal O_L`$, and write $`T=\mathrm{Tr}_{L/E}`$. The trace sends $`S`$ into $`R`$ and is $`R`$-linear, so $`T(S)`$ is an ideal of $`R`$. It contains $`T(1)=p`$. If $`T(S)`$ were proper, it would be contained in a maximal ideal $`\mathfrak u`$ of $`R`$. Since $`\mathfrak u`$ contains the nonzero element $`p`$, it is a finite place of $`E`$. Choose a prime $`\mathfrak P`$ of $`S`$ above $`\mathfrak u`$ by surjectivity of contraction on finite places. Since $`\Omega`$ is an algebraic closure of $`L`$, the [extension theorem for valuations, part 1](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) gives a valuation subring $`A`$ of $`\Omega`$ above $`\mathfrak P`$. Its maximal ideal contracts to $`\mathfrak P`$ in $`S`$ and hence to $`\mathfrak u`$ in $`R`$. As $`p\in\mathfrak u`$, the inertia hypothesis gives $`I_A\subseteq H`$. Apply the [ramification theorem for a tower](grh_ramification_in_tower.md) to this $`A`$ and the open subgroup $`H=\mathrm{Gal}(\Omega/L)`$ of $`G`$. Its second assertion gives $`e(\mathfrak P/\mathfrak u)=1`$. The residue fields are finite, so their extension is separable and $`\mathfrak P`$ is unramified. Thus $`\mathfrak P\nmid\mathfrak D_{S/R}`$ by [Dedekind's theorem on the different](../library/neukirch_algebraic_number_theory/assets/lib_dedekind_different_theorem.md).

On the other hand, let $`t\in\mathfrak P^{-1}`$, the inverse fractional ideal in $`L`$, and let $`s\in S`$. For every $`a\in\mathfrak u`$ we have $`as\in\mathfrak P`$, so $`ats\in S`$. It follows that $`aT(ts)=T(ats)\in T(S)\subseteq\mathfrak u`$. Hence $`T(ts)\mathfrak u\subseteq\mathfrak u`$. Multiplying this inclusion by the inverse of the nonzero ideal $`\mathfrak u`$ gives $`T(ts)R\subseteq R`$, hence $`T(ts)\in R`$. As $`s`$ was arbitrary, $`t`$ lies in the trace-dual fractional ideal $`\mathfrak D_{S/R}^{-1}=\{v\in L:T(vS)\subseteq R\}`$. Thus $`\mathfrak P^{-1}\subseteq\mathfrak D_{S/R}^{-1}`$. Inverting the fractional ideals gives $`\mathfrak D_{S/R}\subseteq\mathfrak P`$, or equivalently $`\mathfrak P\mid\mathfrak D_{S/R}`$, a contradiction. Therefore $`T(S)=R`$, and taking a preimage of $`1`$ gives the required $`b\in S`$.

These properties give every condition in the definition of a step, with the prime degree supplied by $`[L:E]=p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDeterminant.lean#L63-L83)

```lean
/-- Let E be stably unramified CM, p prime, pχ = 0, and ξ(g) = χ(g) + χ(g^c) non-zero and
unramified above p. Then the field of ξ has degree p over E and forms a step (`IsStep`)
with the character exp(2πi χ∘Art). -/
lemma isStep_stepField [StablyUnram E] {p} (hp : Nat.Prime p) (h : p • χ = 0) {g₀} (h₀ :
  (symmetrise χ).1 g₀ ≠ 0) (ht : ∀ {A : ClosurePlace} {u : FinPlace E}, IsPlaceOver A u → ↑p ∈ u.1 →
  inertiaGroup _ A ≤ ker (symmetrise χ)) :
  IsStep (stepField χ) (ideleChar χ) ∧ Module.finrank E (stepField χ) = p := have := Fact.mk hp
  (iff_and_self.2 fun | rfl => ⟨isOpen_mono (expUnit.ker.ker_le_comap _)
    (continuous_iff_isOpen_ker.1 continuous_artinMap χ), by simp [artinMap_principalIdele,
    isTotallyPositive_of_isTotallyComplex], by simp [isTotallyPositive_of_isTotallyComplex,
    ← abelianLift_symmetrise, char_artinMap_eq_one_iff (symmetrise χ), expUnit_eq_one_iff],
    ((eq_top_iff_one _).1 ((IsDedekindDomain.HeightOneSpectrum.ideal_ne_top_iff_exists
    (not_isField E) (intTrace ..).range).not_right.2 fun ⟨u, hI⟩ ↦ by
    obtain ⟨n, P, ⟨⟩⟩ := coeIdeal_ne_zero (K := E).2 u.3,
      FinPlace.comap_surjective (algebraMap E (stepField χ)) u
    refine not_dvd_differentIdeal_stepField χ (ht · (hI ⟨1, ext ?_⟩)) <| dvd_iff_le.2 <|
      (differentialIdeal_le_iff (L := stepField χ)
      ?_).2 fun _ ⟨x, hx⟩ ↦ coe_one.le <| (div_self n).le <| (mem_div_iff_of_ne_zero n).2 fun
      | _, ⟨a, ha, rfl⟩ => ((mem_inv_iff ?_).1 hx.1 _ ⟨_, ha, rfl⟩).rec fun z _ ↦ ⟨_, hI ⟨z, rfl⟩,
      ?_⟩ <;> simp_all [algebraMap_intTrace (L := stepField χ), algebraMap_eq_smul_one, trace_apply,
      map_one, P.3])).imp (by simp [← algebraMap_intTrace (A := 𝓞 E)])⟩).1 (by
    rw [finrank_fixedFieldOf, eq_comm, ← hp.dvd_iff_eq (h₀ <| index_eq_one.1 · |>.ge ⟨⟩), index_ker]
    exact .trans (card_dvd_of_le fun | _, ⟨_, rfl⟩ => χ.2.2 .. ▸ exists_ofZMod congr($h.1 _))
      (p.card_zmod ▸ card_range_dvd (ofZMod p).toMultiplicative))
```
