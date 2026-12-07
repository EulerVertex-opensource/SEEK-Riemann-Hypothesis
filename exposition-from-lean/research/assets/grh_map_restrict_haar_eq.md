---
type: lemma
title: "Pushforward of a restricted bi-invariant measure under a group homomorphism"
status: draft
source:
  kind: note
depends_on: [lib_tonelli_nonnegative]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_restrict_haar_eq"
  module: "Lib.General.Measure.HaarModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/HaarModulus.lean"
  lines: "27-38"
---

## Statement

Let $`Z`$ be a group equipped with a measurable space and measurable left and right translations. Let $`G`$ be a group equipped with a measurable space, jointly measurable multiplication, and measurable inversion. Let $`\mu`$ be an s-finite bi-invariant measure on $`Z`$, let $`\eta`$ be an s-finite left-invariant measure on $`G`$, and let $`\pi : Z \to G`$ be a measurable group homomorphism. Let $`O \subseteq Z`$ and $`K \subseteq G`$ be measurable sets, and put $`C = \pi^{-1}(K) \cap O`$. Suppose that for every $`h \in G`$, there exists $`g \in Z`$ with $`\pi(g) = h`$ such that left and right multiplication by $`g`$ both preserve $`O`$ (i.e., $`gx \in O \iff x \in O`$ and $`xg \in O \iff x \in O`$ for all $`x \in Z`$). Then

```math
\eta(K) \cdot \pi_*(\mu|_O) = \mu(C) \cdot \eta^{-1},
```

where $`\eta^{-1}`$ is the pushforward of $`\eta`$ under inversion on $`G`$, and the measure $`\mu(C) \cdot \eta^{-1}`$ is left-invariant.

## Proof

Write $`\nu = \pi_*(\mu|_O)`$. For each $`h \in G`$, choose $`g(h) \in Z`$ with $`\pi(g(h)) = h`$ preserving $`O`$ on both sides. For any $`a \in G`$ and measurable $`A \subseteq G`$, left invariance of $`\mu`$ and left preservation of $`O`$ by $`g(a)`$ give $`\mu(\pi^{-1}(a^{-1} A) \cap O) = \mu(g(a)^{-1}(\pi^{-1}(A) \cap O)) = \mu(\pi^{-1}(A) \cap O)`$, so $`\nu`$ is left-invariant on $`G`$.

Since $`\mu`$ is s-finite, write $`\mu = \sum_{m=0}^{\infty} \mu_m`$ with each $`\mu_m`$ finite. Restriction to $`O`$ and pushforward under the measurable map $`\pi`$ commute with countable sums, so $`\nu = \sum_{m=0}^{\infty} \pi_*(\mu_m|_O)`$. Each summand has total mass $`\mu_m(O) \leq \mu_m(Z) < \infty`$, so $`\nu`$ is s-finite.

Fix a measurable $`f : G \to [0,\infty]`$ and consider $`\mathbf 1_K(zb)f(b^{-1})`$. This function is nonnegative and jointly measurable since $`K`$ is measurable and multiplication and inversion are measurable. To exchange the integrals against $`\nu`$ and $`\eta`$, decompose both s-finite measures into countable sums of finite measures, apply [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) to each pair of finite summands, and sum by monotone convergence.

Integrating first in $`z`$ gives $`\nu(\{z\in G\mid zb\in K\})f(b^{-1})`$. In the other order, fix $`z`$ and put $`a=zb`$. Left invariance of $`\eta`$ turns the inner integral into $`\int_G \mathbf 1_K(a)f(a^{-1}z)\,d\eta(a)`$, since $`b^{-1}=a^{-1}z`$. The new integrand is again nonnegative and jointly measurable, so exchange the integrals once more. For each $`a`$, left invariance of $`\nu`$ gives $`\int_G f(a^{-1}z)\,d\nu(z)=\int_G f\,d\nu`$. Integrating $`\mathbf 1_K(a)`$ against $`\eta`$ now gives

```math
\eta(K) \int_G f\,d\nu = \int_G \nu(\{z \in G \mid zb \in K\}) f(b^{-1})\,d\eta(b).
```

By the definition of $`\nu`$ and right preservation of $`O`$ by $`g(b)`$, the factor $`\nu(\{z \in G \mid zb \in K\})`$ equals $`\mu(\{x \in Z \mid xg(b) \in C\})`$. Right invariance of $`\mu`$ makes this $`\mu(C)`$. Since $`\eta^{-1}`$ is the pushforward under inversion, the right-hand side is $`\mu(C) \int_G f\,d\eta^{-1}`$. Equality of these integrals for all such $`f`$ gives $`\eta(K) \cdot \nu = \mu(C) \cdot \eta^{-1}`$. Since the left-hand side is left-invariant, so is $`\mu(C) \cdot \eta^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/HaarModulus.lean#L27-L38)

```lean
@[to_additive] lemma map_restrict_haar_eq [MeasurableSpace G]
  [MeasurableMul₂ G] [MeasurableInv G] μ [SFinite μ]
  [μ.IsMulLeftInvariant] [μ.IsMulRightInvariant] η [SFinite η] (π : Z →* G) {O K C}
  [η.IsMulLeftInvariant] (c : Measurable π) (o : MeasurableSet O) (s : ∀ h, ∃ g, (∀ x, (g * x ∈ O
  ↔ x ∈ O) ∧ (x * g ∈ O ↔ x ∈ O)) ∧ π g = h) (k : MeasurableSet K) (e : π ⁻¹' K ∩ O = C) :
  η K • (μ.restrict O).map π = μ C • η.inv ∧ (μ C • η.inv).IsMulLeftInvariant := by
  choose g s using s
  have := (forall_measure_preimage_mul_iff ((μ.restrict O).map π)).1 fun a A m ↦ by
    simpa [measurable_const_mul a m, inter_def, *] using measure_preimage_mul μ (g a) (π ⁻¹' A ∩ O)
  exact (fun E ↦ ⟨E, E ▸ inferInstance⟩) (ext_of_lintegral _ (by simp +contextual (disch :=
    measurability) [↓smul_eq_mul, ↓measure_mul_lintegral_eq, inv_def, lintegral_map, ← e, inter_def,
    fun b ↦ by simpa [inter_def, ← e, s] using measure_preimage_mul_right μ (g b) C]))
```
