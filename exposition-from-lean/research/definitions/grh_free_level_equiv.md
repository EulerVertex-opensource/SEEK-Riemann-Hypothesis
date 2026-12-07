---
type: definition
title: "Evaluation isomorphism for level forms with trivial stabilizers"
status: draft
depends_on: [grh_delta_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "freeLevelEquiv"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "109-115"
  statement_hash: "8292277dcf55"
  proof_hash: "729ddfd98e8c"
---

## Statement

Let $`G`$ be a topological group, $`\Gamma`$ a group, $`K\le G`$ a subgroup, and $`W`$ a complex vector space. Let $`e\colon\Gamma\to G`$ be an injective group homomorphism, $`\rho`$ a complex representation of $`\Gamma`$ on $`W`$, and $`\chi\colon K\to(\mathbb C,\cdot,1)`$ a multiplicative monoid homomorphism that equals $`1`$ on a neighborhood of the identity in $`K`$. Assume that $`K`$ is open and compact, that the double coset space $`D=e(\Gamma)\backslash G/K`$ is finite, and that $`e(\Gamma)\cap gKg^{-1}`$ is finite for every $`g\in G`$. Assume moreover that $`e(\Gamma)\cap gKg^{-1}=\{1\}`$ for every $`g\in G`$. Given a representative map $`r\colon D\to G`$ with $`[r(c)]=c`$ for every $`c\in D`$, the definition uses these representatives. When $`r`$ is the default choice of a fixed representative of each double coset, the representative condition holds automatically.

Let $`L`$ be the complex vector space of functions $`F\colon G\to W`$ whose stabilizer under right translation is open and that satisfy

```math
F(e(\gamma)y)=\rho(\gamma)F(y),\qquad F(yk)=\chi(k)F(y)
```

for all $`y\in G`$, $`\gamma\in\Gamma`$, and $`k\in K`$. We write $`\mathrm{ev}_r\colon L\to W^D`$ for the evaluation isomorphism, a complex-linear equivalence from $`L`$ to the space $`W^D`$ of all functions $`D\to W`$, with pointwise vector space operations. Its forward map is $`\mathrm{ev}_r(F)(c)=F(r(c))`$. Its inverse $`\mathrm{ev}_r^{-1}`$ is given, for $`f\colon D\to W`$ and $`y\in G`$, by

```math
\mathrm{ev}_r^{-1}(f)(y)=\sum_{c\in D}\ \,\sum_{\substack{\gamma\in\Gamma\\r(c)^{-1}e(\gamma)^{-1}y\in K}}
\chi\bigl(r(c)^{-1}e(\gamma)^{-1}y\bigr)\,\rho(\gamma)f(c).
```

The inner sum is the value at $`y`$ of the [delta form](grh_delta_form.md) $`\delta_{r(c)}(f(c))`$. Its index set is empty when $`c\ne[y]`$ and a singleton when $`c=[y]`$. Equivalently, for the unique factorization $`y=e(\gamma)r([y])k`$ with $`\gamma\in\Gamma`$ and $`k\in K`$, the inverse takes the value $`\chi(k)\rho(\gamma)f([y])`$. The forward map preserves addition and complex scalar multiplication by pointwise evaluation. The inverse identities are $`\mathrm{ev}_r(\mathrm{ev}_r^{-1}(f))=f`$ for every $`f\colon D\to W`$ and $`\mathrm{ev}_r^{-1}(\mathrm{ev}_r(F))=F`$ for every $`F\in L`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L109-L115)

```lean
/-- If all stabilisers are trivial, evaluation at representatives r is a linear isomorphism from
forms of level (K, χ) to W-valued functions on the double cosets e(Γ)\G/K. -/
noncomputable def freeLevelEquiv (h : ∀ g, classAut e.range K g = ⊥) {r : _ → G} (hr : ∀ c,
  DoubleCoset.mk e.range K (r c) = c := by exact (·.out_eq)) :
  levelSpace (smoothFormRep e ρ) K χ ≃ₗ[ℂ] DoubleCosets e.range K → W := by
  refine ⟨_, fun f ↦ ∑ c, deltaForm e ρ χ (r c) (f c), fun _ ↦ eq_of_eq_on_class_reps hr (?t _), ?t⟩
  intro; ext d; simp [h]
  rw [sum_eq_single d, sum_eq_single 1]; simp [← K.one_def]
  repeat grind [card_le_one, sum_eq_zero, e.map_one, one_mem, inv_mul_cancel]
```
