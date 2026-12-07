---
type: lemma
title: "The tame symbol formula for the local Artin map"
status: draft
source:
  kind: note
depends_on: [lib_tame_norm_residue_symbol, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_local_artin, grh_is_pro_galois, grh_of_base, grh_root_pow_hom, grh_discrete_units, grh_is_padic_at, grh_cyclic_class, grh_class_of_inv, grh_is_local_artin_2, grh_int_qp_bar]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.localArtin_tame_symbol"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "192-220"
  statement_hash: "8ef6e8bf5e03"
  proof_hash: "4e33c5cb1e91"
---

## Statement

Let $`\Gamma`$ be a group with a topology and let $`K`$ be a number field. Let $`w`$ be a nonzero prime ideal of $`\mathcal O_K`$, and fix an embedding $`\iota\colon K\to\Omega`$ into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Assume that $`\Omega/K`$ is Galois and that $`\Gamma`$ acts on $`\Omega`$ by field automorphisms as its Galois group, faithfully and with fixed field $`K`$. Assume that $`\Gamma`$ is compact and totally disconnected, its group operations are continuous, and the stabilizer of every element of $`\Omega`$ is open.

Let $`A`$ be a valuation subring of $`\Omega`$, with multiplicative valuation $`v_A`$. Assume that $`A`$ lies over $`w`$, meaning that for every $`a\in\mathcal O_K`$, one has $`v_A(\iota(a))<1`$ if and only if $`a\in w`$. Write $`K_w`$ for the completion, $`\kappa_w\colon K\to K_w`$ for its canonical embedding, $`v_w`$ for its multiplicative valuation, and $`q=q_w=\#(\mathcal O_K/w)`$ for the residue field cardinality. Let $`D=D_A`$ be the stabilizer of $`A`$ in $`\Gamma`$. Write $`\mathrm{Art}_{K_w,A}\colon K_w^\times\to D^{\mathrm{ab}}`$ for the chosen [local Artin map](../definitions/grh_local_artin.md) and $`\bar s`$ for the image of $`s\in D`$ in the topological abelianization.

Let $`\pi\in K`$ be a uniformiser for $`A`$, that is, for the valuation induced by $`A`$ on $`K`$. Explicitly, for every $`z\in K`$ one has

```math
v_A(\iota(z))<1\quad\Longleftrightarrow\quad v_A(\iota(z))\le v_A(\iota(\pi)).
```

Given $`s\in D`$ and $`u\in K_w^\times`$ with $`v_w(u)=1`$ and $`\mathrm{Art}_{K_w,A}(u)=\bar s`$, suppose $`y\in\Omega`$ satisfies $`y^{q-1}=\iota(\pi)`$. Then for every $`x\in K`$,

```math
v_w(u-\kappa_w(x))<1\quad\Longleftrightarrow\quad v_A\!\left(\frac{s\cdot y}{y}-\iota(x)\right)<1.
```

## Proof

We compute $`s\cdot y/y`$ with the tame symbol formula in [The tame Hilbert symbol](../library/neukirch_algebraic_number_theory/assets/lib_tame_norm_residue_symbol.md). The inversion in the normalization of the local Artin map cancels the inverse in that formula, and we get $`s\cdot y/y\equiv u`$.

**Setting up.** The action identifies $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ as topological groups (a continuous bijective homomorphism from a compact group onto a Hausdorff one; preimages of the basic open subgroups $`\mathrm{Gal}(\Omega/K(z))`$ are stabilizers, hence open). By item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$, there is an embedding $`\lambda\colon\Omega\to\overline{K_w}`$ into an algebraic closure of $`K_w`$, extending $`\kappa_w`$ on $`K`$, such that $`v_A`$ is equivalent to the pullback of the valuation $`|\cdot|`$ of $`\overline{K_w}`$. It induces an identification of $`D`$ with $`\mathrm{Gal}(\overline{K_w}/K_w)`$, by $`\lambda(g\cdot z)=g\,\lambda(z)`$, and hence of $`D^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K_w^{\mathrm{ab}}/K_w)`$. By the relation recorded in the definition of the [local Artin map](../definitions/grh_local_artin.md), under this identification $`\mathrm{Art}_{K_w,A}`$ is the norm residue symbol followed by inversion:

```math
\mathrm{Art}_{K_w,A}(t)=(t,K_w^{\mathrm{ab}}/K_w)^{-1}\qquad(t\in K_w^\times).
```

**The uniformizer and the Kummer extension.** Since $`A`$ lies over $`w`$, the restriction of $`v_A`$ to $`K`$ is equivalent to the $`w`$-adic valuation. The condition on $`\pi`$ says that $`\pi`$ has the largest value less than $`1`$ among elements of $`K`$, so $`\kappa_w(\pi)`$ is a uniformizer of $`K_w`$. Put $`\varpi=\lambda(y)`$; then $`\varpi^{q-1}=\kappa_w(\pi)`$. As $`K_w`$ contains the group $`\mu_{q-1}`$ of $`(q-1)`$-th roots of unity, $`K_w(\varpi)/K_w`$ is an abelian Kummer extension, contained in $`K_w^{\mathrm{ab}}`$. The element $`s\in D`$ acts on $`K_w(\varpi)`$ through its image $`\bar s\in\mathrm{Gal}(K_w^{\mathrm{ab}}/K_w)`$, and $`\bar s=\mathrm{Art}_{K_w,A}(u)`$. Hence

```math
s|_{K_w(\varpi)}=(u,K_w(\varpi)/K_w)^{-1}.
```

**The tame symbol.** The condition $`v_w(u)=1`$ says that $`u\in\mathcal O_{K_w}^\times`$. Let $`\omega(u)\in\mu_{q-1}\subseteq K_w`$ be the root of unity with $`\omega(u)\equiv u`$ modulo the maximal ideal. The last formula of the cited result gives $`(u,K_w(\varpi)/K_w)\,\varpi=\omega(u)^{-1}\varpi`$. Since $`\omega(u)\in K_w`$ is fixed, the inverse automorphism sends $`\varpi`$ to $`\omega(u)\varpi`$. Hence

```math
\lambda\Bigl(\frac{s\cdot y}{y}\Bigr)=\frac{s\,\varpi}{\varpi}=\omega(u).
```

**Conclusion.** Let $`x\in K`$. Since $`|\omega(u)-u|<1`$, the ultrametric inequality gives

```math
|u-\kappa_w(x)|<1\iff|\omega(u)-\kappa_w(x)|<1 .
```

The left side is the condition $`v_w(u-\kappa_w(x))<1`$. Since $`\lambda(s\cdot y/y-\iota(x))=\omega(u)-\kappa_w(x)`$, and $`v_A`$ is equivalent to the pullback of $`|\cdot|`$ along $`\lambda`$, the right side is the condition $`v_A(s\cdot y/y-\iota(x))<1`$. This proves the equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L192-L220)

```lean
/-- Tame symbol: let π ∈ K be a uniformiser at A over w, y^(N w − 1) = π, and u a unit of K_w with
local Artin symbol s. Then for x ∈ K, u ≡ x at w iff sy/y ≡ x at A. -/
lemma localArtin_tame_symbol {π} (hπ : IsUniformiser A π) {s : decompGroup Γ A} {u} (hu :
  v u.1 = 1) (e : localArtin Γ A w u = s) {y} (hy : y ^ (w.q - 1) = algebraMap K Ω π) {x} :
  v (u.1 - algebraMap K _ x) < 1 ↔ A.valuation (s.1 • y / y - algebraMap K Ω x) < 1 := by
  obtain ⟨a, p, _, b, j, ⟨F⟩⟩ := v_algebraMap_eq_valuation π ▸ h.isUniformiser_iff.1 hπ,
    h.exists_isCompletionEmb Γ
  obtain ⟨_, hF, q, hv, rfl, d⟩ := F.2.1, (h.isLocalArtin_localArtin F).1, F.residueCard_eq,
    map_one_sub_of_lt _ (F.residueCard_eq ▸ valuation_residueCard_lt_one), F.comap_eq,
    (isEquiv_iff_valuationSubring ..).2 F.valRingBelow_eq
  refine ((((intQpBar p).valuation.ltAddSubgroup 1).add_mem_cancel_left (x := j (s.1 • y / y) - b.2
    u.1) ?_).trans d.lt_one_iff_lt_one).symm.trans (by simp [F.map_algebraMap, val_comap_lt_one])
  let ϖ := mk0 _ (ne_zero_of_map (a ▸ exp_ne_zero))
  apply_fun j at hy
  cases' _ : w.q with n <;> simp_all [F.map_algebraMap]
  obtain ⟨⟨_, n0⟩, φ, ⟨hφ⟩⟩ := ne_zero_of_tame_root (π := ϖ) hv hy,
    hF.exists_frob_of_isUniformiser (π := ϖ) (F.isUniformiser_iff.2 a)
  have e : ∀ g, cycCharMod _ n g = 1 := (F.frobenius_spec.2.1 hφ).eq
    (by simp_all [cycCharMod_of_mem_inertiaGroup _ hv, hφ.cycCharMod_eq,
    ← val_inj]) (.of_isOpen_ker _ isOpen_ker_cycCharMod.1)
  choose a f ha hf using
    (exists_kummer_cocycle e <| DiscreteUnits.ofBase (K := LocField w) _ _ <| .ofMul ·)
  have := (kummer_cup_eq_neg_cyclicClass (ha u) (f ϖ) _ ?_).symm.trans ((cupProduct_flip (W :=
    unitsModule _) (M := .of (.trivial ..)) (.compr₂ .mul (rootPowHom _ n).1) ?_ (f ϖ) (f u)).trans
    (neg_inj.2 (kummer_cup_eq_neg_cyclicClass (ha ϖ) (f u) _ ?_)))
  all_goals simp_all [← map_cycCharMod_mul, ← hf _ _ (ha _), ← map_nsmul, mul_comm, ← hF _,
    DiscreteUnits.ext_iff,
    F.isClassOfInv_classOfInv.1.eq_iff, QZ.ofZMod_injective.eq_iff, -Subtype.forall]
  simp [← d.eq_one_iff_eq_one, ← ha, n0.1] at hu
  erw [F.equivariant, ← hf ϖ (.mk0 _ (by simpa)) hy, this, hf _ _ (ha _)]
  simpa [div_sub', pow_succ', *] using hφ.2 _ hu.le
```
