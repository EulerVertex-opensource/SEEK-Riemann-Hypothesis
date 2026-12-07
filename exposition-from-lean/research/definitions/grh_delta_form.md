---
type: definition
title: "Delta form of level $(K,\\chi)$ attached to a double coset"
status: draft
depends_on: [grh_smooth_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "deltaForm"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "99-105"
  statement_hash: "733f4f02cf06"
  proof_hash: "0780486921ed"
uses_definitions: []
---

## Statement

Let $`G`$ and $`\Gamma`$ be groups, let $`K\le G`$, and let $`W`$ be a complex vector space. Let $`e\colon\Gamma\to G`$ be a group homomorphism, let $`\rho`$ be a complex-linear representation of $`\Gamma`$ on $`W`$, and let $`\chi\colon K\to\mathbb C`$ be a homomorphism into the multiplicative monoid of $`\mathbb C`$. Equip $`G`$ with a topology making it a topological group. Assume that $`\chi`$ is identically $`1`$ on a neighbourhood of the identity in $`K`$ with its subspace topology. Assume that $`K`$ is open and compact, that $`e(\Gamma)\backslash G/K`$ is finite, and that $`e(\Gamma)\cap gKg^{-1}`$ is finite for every $`g\in G`$. Assume also that $`e`$ is injective.

For each $`x\in G`$, we write $`\delta_x`$ for the delta form at $`x`$, a complex-linear map from $`W`$ to the space $`C^\infty(\Gamma\backslash G;\rho)^{K,\chi}`$ of [smooth forms](grh_smooth_form.md) of level $`(K,\chi)`$. This space consists of functions $`F\colon G\to W`$ whose right-translation stabilizer $`\{a\in G\mid F(ya)=F(y)\text{ for every }y\in G\}`$ is open and which satisfy

```math
F(e(\eta)y)=\rho(\eta)F(y),\qquad F(yk)=\chi(k)F(y)
```

for all $`\eta\in\Gamma`$, $`y\in G`$, and $`k\in K`$.

For $`v\in W`$ and $`y\in G`$, let $`S_{x,y}=\{\gamma\in\Gamma\mid x^{-1}e(\gamma)y\in K\}`$, which is finite by the finiteness of transporters between double cosets. The defining value is

```math
\bigl(\delta_x(v)\bigr)(y)
=\sum_{\gamma\in S_{x,y}}\chi\bigl(x^{-1}e(\gamma)y\bigr)\,\rho(\gamma^{-1})v.
```

Each character argument is taken as an element of $`K`$. The summand is defined to be the zero vector when the character argument lies outside $`K`$, but every index in $`S_{x,y}`$ satisfies this membership. The empty sum is zero, so the form vanishes outside $`e(\Gamma)xK`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L99-L105)

```lean
/-- The linear map sending v to the form y ↦ ∑ χ(x⁻¹e(γ)⁻¹y) ρ(γ)v of level (K, χ), summed over
γ with x⁻¹e(γ)⁻¹y in K; it vanishes off e(Γ)xK. -/
@[local simp] noncomputable def deltaForm (x : G) : W →ₗ[ℂ] levelSpace (smoothFormRep e ρ) K χ := by
  choose s h using exists_transporter e.range i.1 .rfl K x
  refine have t v k := ?_; .codRestrict _ (.codRestrict _ (.pi fun y ↦ ∑ γ ∈ s y, dite _ (χ ⟨x⁻¹ *
    e γ * y, ·⟩ • ρ γ⁻¹) fun _ ↦ 0) fun v ↦ ⟨mem_smoothFunctions_of_eigen χ H.3 (t v), by
    simp_intro γ _; apply sum_equiv (.mulRight γ) <;> simp_all⟩) (Subtype.ext <| t · ·)
  ext; simp [smul_sum]; apply sum_equiv 1 <;> simp_all [mul_mem_cancel_right, smul_smul,
    ← mul_assoc, mul_comm (χ k), ← map_mul, K.mul_def]
```
