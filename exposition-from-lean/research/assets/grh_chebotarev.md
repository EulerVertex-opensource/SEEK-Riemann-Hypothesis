---
type: lemma
title: "Chebotarev density theorem, existence form: a prime-norm place whose Frobenius elements all lie in a given open set"
status: draft
source:
  kind: note
depends_on: [lib_chebotarev_density, lib_conjugacy_of_extended_valuations, grh_artin_map_principal_idele, grh_artin_map_surjective_2, grh_continuous_artin_map_2, lib_degree_one_primes_density_one, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_to_hom, grh_closure_place, grh_fin_place, grh_is_frob_2, grh_is_place_over_2, grh_inertia_group]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "chebotarev"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "22-41"
  statement_hash: "c45c07acc0b0"
  proof_hash: "de0f5e709139"
---

## Statement

Let $`K`$ be a number field with an algebra structure $`K\to\Omega`$, where $`\Omega`$ is a fixed algebraic closure of $`\mathbb Q`$. Let $`\Gamma=\mathrm{Gal}(\Omega/K)`$ carry the Krull topology. Let $`W\subseteq\Gamma`$ be open and nonempty, and let $`S`$ be a finite set of finite places of $`K`$ (nonzero primes of $`\mathcal O_K`$). Then there is a finite place $`v\notin S`$ whose absolute norm $`q_v`$ is prime, and a valuation subring $`A\in\mathrm{Spv}(\Omega)`$ lying over $`v`$, such that two conditions hold. Here "$`A`$ lies over $`v`$" means that for $`x\in\mathcal O_K`$, the image of $`x`$ in $`\Omega`$ lies in the maximal ideal $`\mathfrak m_A`$ of $`A`$ if and only if $`x\in\mathfrak p_v`$. The conditions are:

1. there is $`\sigma\in W`$ that is a $`q_v`$-Frobenius at $`A`$;
2. every $`\tau\in\Gamma`$ that is a $`q_v`$-Frobenius at $`A`$ lies in $`W`$.

Here $`\tau`$ is a $`q`$-Frobenius at $`A`$ if $`\tau`$ stabilises $`A`$ and $`|\tau x-x^q|_A<1`$ for all $`x\in A`$, where $`|\cdot|_A`$ is the valuation of $`A`$. For the $`\sigma`$ in condition 1, an element $`\tau\in\Gamma`$ is a $`q_v`$-Frobenius at $`A`$ exactly when $`\sigma^{-1}\tau`$ stabilises $`A`$ and acts trivially on $`A/\mathfrak m_A`$. That is, $`\sigma^{-1}\tau`$ belongs to the [inertia group](../definitions/grh_inertia_group.md) $`I_A`$. Thus the set of $`q_v`$-Frobenius elements at $`A`$ is the coset $`\sigma I_A`$, and condition 2 says $`\sigma I_A\subseteq W`$.

## Proof

The [Chebotarev density theorem](../library/neukirch_algebraic_number_theory/assets/lib_chebotarev_density.md) concerns Frobenius elements in a finite Galois extension; we pass to a finite quotient of $`\Gamma`$, apply it there, and then lift the prime to a valuation subring of $`\Omega`$.

Pick $`\sigma_0\in W`$. Since $`W`$ is open, there is an open normal subgroup $`U\le\Gamma`$ with $`\sigma_0U\subseteq W`$. Let $`L=\Omega^U`$; then $`L/K`$ is finite Galois and restriction identifies $`\Gamma/U`$ with $`\mathrm{Gal}(L/K)`$. By the [Chebotarev density theorem](../library/neukirch_algebraic_number_theory/assets/lib_chebotarev_density.md), the set $`M`$ of nonzero prime ideals $`\mathfrak p`$ of $`\mathcal O_K`$, unramified in $`L`$, for which $`\varphi_{\mathfrak P}=\sigma_0|_L`$ for some prime $`\mathfrak P`$ of $`L`$ above $`\mathfrak p`$, has Dirichlet density $`\frac{\#C}{\#G}>0`$, where $`G=\mathrm{Gal}(L/K)`$ and $`C`$ is the conjugacy class of $`\sigma_0|_L`$ in $`G`$. Applying the [Chebotarev density theorem](../library/neukirch_algebraic_number_theory/assets/lib_chebotarev_density.md) to the trivial extension $`K/K`$ (where the Galois group is trivial, every prime is unramified, and the Frobenius automorphism is the identity) shows that the set $`P`$ of all nonzero prime ideals of $`\mathcal O_K`$ has Dirichlet density $`1`$. On the other hand, by [primes of degree one have density one](../library/neukirch_algebraic_number_theory/assets/lib_degree_one_primes_density_one.md), the set $`P_1\subseteq P`$ of nonzero prime ideals of $`\mathcal O_K`$ whose absolute norm $`\mathfrak N(\mathfrak p)`$ is a prime number also has Dirichlet density $`1`$, meaning $`\lim_{s\to1^+}\bigl(\sum_{\mathfrak p\in P_1}\mathfrak N(\mathfrak p)^{-s}\bigr)/\log\frac1{s-1}=1`$. Subtracting the two limits shows that $`P\setminus P_1`$ has Dirichlet density $`0`$:

```math
\lim_{s\to1^+}\frac{\sum_{\mathfrak p\in P\setminus P_1}\mathfrak N(\mathfrak p)^{-s}}{\log\frac1{s-1}}=0.
```

Moreover, since $`S`$ is finite, $`\sum_{\mathfrak p\in S}\mathfrak N(\mathfrak p)^{-s}`$ is bounded for $`s>1`$ while $`\log\frac1{s-1}\to\infty`$ as $`s\to1^+`$, so $`S`$ also has Dirichlet density $`0`$. If every prime in $`M`$ lay in $`(P\setminus P_1)\cup S`$, then for $`s>1`$ we would have $`\sum_{\mathfrak p\in M}\mathfrak N(\mathfrak p)^{-s}\le\sum_{\mathfrak p\in P\setminus P_1}\mathfrak N(\mathfrak p)^{-s}+\sum_{\mathfrak p\in S}\mathfrak N(\mathfrak p)^{-s}`$, and dividing by $`\log\frac1{s-1}`$ as $`s\to1^+`$ would force $`M`$ to have Dirichlet density $`0`$, contradicting $`\frac{\#C}{\#G}>0`$. Hence there is a prime $`v\notin S`$ with $`q_v=\mathfrak N(\mathfrak p_v)`$ prime (taking $`\mathfrak p_v\in M\cap P_1\setminus S`$), together with a prime $`\mathfrak P`$ of $`L`$ above $`\mathfrak p_v`$, unramified over it, with $`\varphi_{\mathfrak P}=\sigma_0|_L`$.

By [the extension of valuations to normal extensions](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md), applied to $`\Omega/L`$ and the $`\mathfrak P`$-adic valuation, there is a valuation subring $`A`$ of $`\Omega`$ with $`A\cap L=(\mathcal O_L)_{\mathfrak P}`$. Then $`\mathcal O_L\subseteq A`$, $`\mathfrak m_A\cap\mathcal O_L=\mathfrak P`$ and $`\mathfrak m_A\cap\mathcal O_K=\mathfrak P\cap\mathcal O_K=\mathfrak p_v`$, so $`A`$ lies over $`v`$.

Condition 2. Let $`\tau\in\Gamma`$ be a $`q_v`$-Frobenius at $`A`$. Since $`\tau A=A`$ and $`\tau L=L`$, the restriction $`\tau|_L`$ preserves $`A\cap L`$, hence $`\mathfrak P`$, and $`\tau x\equiv x^{q_v}\pmod{\mathfrak m_A}`$ for $`x\in\mathcal O_L`$ gives $`\tau|_L(x)\equiv x^{q_v}\pmod{\mathfrak P}`$. As $`\mathfrak P`$ is unramified, this characterizes the Frobenius automorphism, so $`\tau|_L=\varphi_{\mathfrak P}=\sigma_0|_L`$, that is, $`\tau\in\sigma_0U\subseteq W`$.

Condition 1. Apply [decomposition and inertia groups of a place of the algebraic closure, part 3](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) to $`\Omega/K`$ and $`A`$. The embedding of the number field $`K`$ into $`\Omega`$ identifies $`\Omega`$ as an algebraic closure of $`K`$, and we showed that $`\mathfrak m_A\cap\mathcal O_K=\mathfrak p_v`$. Thus the residue field $`\kappa(A)=A/\mathfrak m_A`$ is an algebraic closure of $`\mathbb F_{q_v}`$, and the stabiliser $`D_A`$ of $`A`$ maps onto $`\mathrm{Gal}(\kappa(A)/\mathbb F_{q_v})`$ by its action on residues. The $`q_v`$-power automorphism of $`\kappa(A)`$ therefore lifts to some $`\sigma\in D_A`$. Its action on residues gives $`|\sigma x-x^{q_v}|_A<1`$ for every $`x\in A`$, so it is a $`q_v`$-Frobenius at $`A`$. Condition 2 gives $`\sigma\in W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L22-L41)

```lean
/-- Chebotarev: for a non-empty open W ⊂ Γ = Gal(K̄/K) and a finite set S of primes, there is v
∉ S of prime norm with a place above it all of whose arithmetic Frobenius elements lie in W.

Known result: Chebotarev's density theorem, existence form. -/
lemma chebotarev {K : Type} [Field K] [NumberField K] [Algebra K Ω] {W : Set Gal(Ω/K)}
    (hW : IsOpen W) (h : W.Nonempty) {S} (hS : @Set.Finite (FinPlace K) S) : ∃ v ∉ S, v.q.Prime ∧
  ∃ A : ClosurePlace, IsPlaceOver A v ∧ ∃ σ ∈ W, IsFrob A v.q σ ∧ ∀ τ, IsFrob A v.q τ → τ ∈ W := by
  have ⟨⟨U, _⟩, hU⟩ := ProfiniteGrp.exist_openNormalSubgroup_sub_open_nhds_of_one
    (hW.preimage_of_continuous (f := (h.some * ·))) h.some_mem
  let H := (id ⟨zpowers h.some ⊔ U, isOpen_mono le_sup_right U.2⟩ : OpenSubgroup _).1
  obtain ⟨⟨χ, c⟩, a, ha⟩ := exists_ker_eq_of_isCyclic ⟨_, H.subgroupOf_isOpen _ U.2⟩
    ((quotientInfEquivProdNormalQuotient ..).isCyclic.1 (isCyclic_of_surjective _ (mk'_surjective
    _))), artinMap_surjective H ⟦⟨_, mem_sup_left (mem_zpowers _)⟩⟧
  have ⟨w, ⟨p, e⟩, r, s⟩ := (((second_inequality _ (continuous_iff_isOpen_ker.1 continuous_artinMap
    χ) (by simp_all [artinMap_principalIdele]) abelianLift_artinMap_adeleNorm).2.2
    a⁻¹).and_eventually (tendsto_place_comap_cofinite (algebraMap K _)
    ((finite_ramified U.2).and hS.compl_mem_cofinite))).exists
  have ⟨σ, hσ, F⟩ := w.isPlaceOver_placeOver.exists_frob_inv_eq_localArtin (Γ :=
    H) (v_uniformizer w)
  simp_all [w.isPlaceOver_placeOver.artinAt_eq_of_localArtin_eq F, inv_mul_eq_one,
    ← (w.below K).1.absNorm_pow_inertiaDeg, Nat.prime_iff]
  refine ⟨_, s, p.1, _, w.isPlaceOver_placeOver.isPlaceOver_below, σ, ?t _ hσ, hσ, ?t⟩
  simpa using fun _ h ↦ hU (div_mem (c.le ((toHom χ).eq_iff.1 e))
    (r _ w.isPlaceOver_placeOver.isPlaceOver_below (.inv_mul h hσ)))
```
