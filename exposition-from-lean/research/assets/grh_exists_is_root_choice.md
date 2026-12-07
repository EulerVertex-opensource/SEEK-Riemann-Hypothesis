---
type: lemma
title: "Existence of conjugation-equivariant root choices for fixed units"
status: draft
source:
  kind: note
depends_on: [grh_is_tame_at_level_gal, grh_of_map, grh_gap_exists_norm]
uses_definitions: [grh_is_root_choice, grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isRootChoice"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "66-87"
  statement_hash: "8a61da464a93"
  proof_hash: "4fbfea121fb3"
---

## Statement

Let $`G`$ be a finite group, let $`k`$ and $`k'`$ be fields with a $`k`$-algebra structure on $`k'`$, and assume $`k'`$ is finite. Let $`S`$ be a ring equipped with a $`k'`$-algebra structure, with structure map $`\iota:k'\to S`$. Put $`\Gamma=\mathrm{Gal}(k'/k)`$. Let $`\beta:\Gamma\to\mathrm{Aut}(S^\times)`$ be a group homomorphism and let $`\sigma\in\Gamma`$. Suppose that a unital ring endomorphism $`\tau:S\to S`$ satisfies $`\tau(u)=\beta(\sigma)(u)`$ for every $`u\in S^\times`$, with both sides viewed in $`S`$, and that $`\tau\circ\iota=\iota\circ\sigma`$. Let $`j:G\to S^\times`$ be an injective group homomorphism such that, for every $`u\in S^\times`$, membership $`u\in j(G)`$ is equivalent to $`\beta(\sigma)(u)=u`$.

Write $`E=S^\times\rtimes_\beta\Gamma`$, let $`\pi:E\to\Gamma`$ be the second projection, put $`J(\gamma)=(j(\gamma),1)`$, and let $`p=\mathrm{ord}(\sigma)`$. There exists a function $`r:G\to E`$ for which $`J`$ is injective and the following hold; the first three items and the injectivity of $`J`$ say that $`r`$ is a [root choice](../definitions/grh_is_root_choice.md) for $`(\pi,\sigma,J)`$.

- For every $`\gamma\in G`$, one has $`\pi(r(\gamma))=\sigma`$ and $`r(\gamma)^p=J(\gamma)`$.
- For every $`v,\gamma\in G`$, one has $`r(v\gamma v^{-1})=J(v)r(\gamma)J(v)^{-1}`$.
- For every $`x\in E`$ and $`\gamma,\delta\in G`$, if $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=r(\gamma)`$, then $`x\in J(G)`$.
- For every $`k'`$-subalgebra $`B\subseteq S`$ and every $`\gamma\in G`$, if $`j(\gamma)`$, viewed in $`S`$, belongs to $`B`$, then the first component of $`r(\gamma)`$, viewed in $`S`$, belongs to $`B`$.

## Proof

Let $`n=|G|`$ and let $`A=k'[\mathbb Z/n\mathbb Z]`$. Write $`e_a`$ for the basis element indexed by $`a\in\mathbb Z/n\mathbb Z`$, so that $`e_ae_b=e_{a+b}`$ and $`e_0=1`$. The ring $`A`$ is commutative and finite. Let $`s:A\to A`$ act by $`\sigma`$ on the coefficients and fix every $`e_a`$. The inclusion of coefficients intertwines $`\sigma`$ and $`s`$, and $`s^p=\mathrm{id}_A`$ follows by applying $`\sigma^p=\mathrm{id}_{k'}`$ to each coefficient.

The group $`\Gamma`$ is finite because $`k'`$ is finite. Thus, since [Galois automorphisms are tame at level one with exponent equal to their order](grh_is_tame_at_level_gal.md), $`\sigma`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`1`$ on $`k'`$. The [preservation of tameness under an intertwining ring homomorphism](grh_of_map.md), applied along the inclusion of coefficients, shows that $`s`$ is tame of order $`p`$ at level $`1`$ on $`A`$. The element $`e_1`$ is a unit with inverse $`e_{-1}`$, is fixed by $`s`$, and satisfies $`1\mid(e_1-1)`$. By [the existence of norms for tame endomorphisms of a finite ring](grh_gap_exists_norm.md), applied to this unit, using finiteness of $`A`$, there is $`z\in A^\times`$ such that
```math
\prod_{i=0}^{p-1}s^i(z)=e_1.
```
Here and below a ring homomorphism applied to a unit denotes the induced map on units.

For each $`\gamma\in G`$, define $`L_\gamma:A\to S`$ by sending $`e_a`$ to $`j(\gamma)^m`$ in $`S`$, where $`m\ge 0`$ represents $`a`$, and sending each coefficient $`c`$ to $`\iota(c)`$. By Lagrange's theorem $`\gamma^n=1`$, so the image depends only on $`a`$ and multiplication of basis elements is preserved. Since the coefficients map into the center of $`S`$, extending by finite sums gives a unital $`k'`$-algebra homomorphism. In particular $`L_\gamma(e_1)=j(\gamma)`$ in $`S`$, using $`1`$ as a representative even when $`n=1`$. Each $`j(\gamma)^m`$ lies in $`j(G)`$, so $`\beta(\sigma)`$ fixes it and $`\tau`$ fixes its underlying element in $`S`$. Applying $`\tau`$ to the finite-sum formula for $`L_\gamma`$, using $`\tau\circ\iota=\iota\circ\sigma`$, gives $`\tau\circ L_\gamma=L_\gamma\circ s`$. Consequently, on units, $`\beta(\sigma)^i(L_\gamma(z))=L_\gamma(s^i(z))`$ for every $`i\ge 0`$, by iteration.

Set $`a_\gamma=L_\gamma(z)`$ and $`r(\gamma)=(a_\gamma,\sigma)`$. The embedding $`J`$ is injective by injectivity of $`j`$. In the semidirect product the multiplication is $`(a,g)(b,h)=(a\beta(g)(b),gh)`$. Inducting on $`m\ge 0`$, right multiplication by $`(a_\gamma,\sigma)`$ appends the factor $`\beta(\sigma^m)(a_\gamma)`$ to the first component of the $`m`$-th power and multiplies the second component by $`\sigma`$. Thus
```math
r(\gamma)^m=\left(L_\gamma\left(\prod_{i=0}^{m-1}s^i(z)\right),\sigma^m\right),
```
with empty product $`1`$ at $`m=0`$. At $`m=p`$ the norm equality gives $`r(\gamma)^p=J(\gamma)`$, and the second component of $`r(\gamma)`$ is $`\sigma`$ by construction.

Suppose $`u\in S^\times`$ satisfies $`j(\gamma)=u j(\delta)u^{-1}`$. Then $`L_\gamma(e_a)=uL_\delta(e_a)u^{-1}`$ for every $`a`$, because conjugation commutes with taking powers. Conjugation by $`u`$ fixes the central coefficients $`\iota(c)`$ and is additive. Applying the equality to the finite sum for $`z`$ therefore gives $`a_\gamma=u a_\delta u^{-1}`$. Take $`u=j(v)`$ and replace $`(\gamma,\delta)`$ in this argument by $`(v\gamma v^{-1},\gamma)`$. The element $`j(v)`$ is fixed by $`\beta(\sigma)`$, so the semidirect product multiplication gives $`J(v)r(\gamma)J(v)^{-1}=(j(v)a_\gamma j(v)^{-1},\sigma)=r(v\gamma v^{-1})`$.

Now suppose $`\pi(x)=1`$ and $`xr(\delta)x^{-1}=r(\gamma)`$. Write $`x=(u,1)`$. Taking $`p`$-th powers gives $`u j(\delta)u^{-1}=j(\gamma)`$, so the preceding finite-sum argument yields $`a_\gamma=u a_\delta u^{-1}`$. The first component of the original conjugacy equation also gives $`a_\gamma=u a_\delta\beta(\sigma)(u)^{-1}`$. Cancelling the common factor $`u a_\delta`$ gives $`\beta(\sigma)(u)=u`$. By the hypothesis on $`j(G)`$, this implies $`x\in J(G)`$.

Finally, if the underlying element of $`j(\gamma)`$ belongs to a $`k'`$-subalgebra $`B`$, then so do all its nonnegative powers. Each summand in the finite-sum formula for $`L_\gamma(z)`$ is a product of one such power with a scalar from $`\iota(k')`$. Closure under sums gives $`a_\gamma\in B`$ when viewed in $`S`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L66-L87)

```lean
/-- Let S be an algebra over the finite field k', σ ∈ Gal(k'/k) act on S^× through a
σ-semilinear ring endomorphism, j embed a finite G onto the σ-fixed units. Then `IsRootChoice`
holds for some r : G → S^×⋊Gal(k'/k), r(γ) having S^×-component in every k'-subalgebra
containing j(γ). -/
theorem exists_isRootChoice {k k' S} [Field k] [Field k'] [Algebra k k'] [Ring S] [Finite k']
  [Algebra k' S] {β : Gal(k'/k) →* MulAut Sˣ} {σ} (τ : S →+* S) (hβ : ∀ u, β σ u = τ u) (hτ :
  Semiconj (algebraMap k' S) σ τ) {j : G →* _} (i : Injective j) (f : ∀ u, u ∈ j.range ↔ β σ u =
  u) : ∃ r : _ → _ ⋊[β] _, IsRootChoice rightHom σ (inl.comp j) r ∧ ∀ (B : Subalgebra k' S) γ,
  ↑(j γ) ∈ B → (r γ).1.1 ∈ B := by
  let C := ZMod (.card G); let s := (mapAlgAut k C σ).toRingHom
  let L γ := lift k' S C ⟨⟨(j <| γ ^ ·.toAdd.val), by simp⟩, by simp [C, val_add, pow_add]⟩
  have e γ z : τ (L γ z) = L γ (s z) := by induction z using induction_linear <;>
    simp_all [L, s, Algebra.smul_def, ← hβ, (f _).1, -f]
  have ⟨z, _⟩ := ((isTameAtLevel_gal σ).of_map (θ := s) (algebraMap ..) (by simp [s])
    (by ext <;> simp [s, ← AlgEquiv.coe_pow, ← map_pow, -mapAlgAut_apply])).exists_norm (.inl
    (Module.finite_of_finite k')) ((of ..).toHomUnits (.ofAdd 1)).isUnit (by aesop) (one_dvd _)
  have W γ m : (⟨z.map (L γ), σ⟩ : _ ⋊[β] _) ^ m = ⟨.map (L γ) (∏ i ∈ range m, z.map (s ^ i).1),
    σ ^ m⟩ := by induction m <;> ext <;> simp [pow_succ', prod_range_succ', mul_comm, *]
  have P γ : _ = inl (j γ) := (W γ (orderOf σ)).trans (by
    ext <;> simp_all [L, val_one_eq_one_mod, -map_pow])
  have N {γ} δ u (h : j γ = u * j δ * u⁻¹) : z.map (L γ) = u * z.map (L δ) * u⁻¹ :=
    Units.ext (by simp [L, lift_apply, Finsupp.sum, h, u.conj_pow])
  exact ⟨_, ⟨inl_injective.comp i, (⟨rfl, P ·⟩), fun v γ ↦ by ext <;> simp [(f _).1, N γ (j v)],
    fun | ⟨u, .(1)⟩, γ, δ, rfl, h => ((f u).2
    (by simpa [N _ u (by simpa [P] using congr(($h.symm ^ orderOf σ).1))]
    using congr($h.1))).imp (by bound)⟩, fun _ _ _ ↦ sum_mem (by aesop)⟩
```
