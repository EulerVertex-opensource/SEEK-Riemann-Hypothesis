---
type: definition
title: "The complex-bilinear theta lift"
status: draft
depends_on: [grh_rapid_functions, grh_space_2, grh_theta_kernel, grh_space_height, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ThetaKernel.liftBilin"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "93-96"
  statement_hash: "30f7cbd4570e"
  proof_hash: "9f21030f75c4"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ and $`n'`$ be finite index sets, with sign functions $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$. Take [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$. For $`S`$, this means a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. The same condition defines the data of $`T`$ with $`n',t`$. Write $`G_s=G(E,s)`$ and $`G_t=G(E,t)`$ for the corresponding adelic unitary groups, each with those standard forms at its infinite and finite places.

Let $`X`$ be a complex Banach space and let $`K\in\mathcal K^{S,T}(X)`$ be a [theta kernel](grh_theta_kernel.md) for $`X,S,T`$. Its data are a monoid homomorphism $`\omega_K`$ from $`G_s\times G_t`$ to the continuous complex-linear endomorphisms of $`X`$ under composition, and a continuous complex-linear functional $`\theta:X\to\mathbb C`$. The action $`(g,h,\phi)\mapsto\omega_K(g,h)\phi`$ is jointly continuous. For every $`\gamma\in\Gamma_S`$, $`\delta\in\Gamma_T`$, $`g\in G_s`$, $`h\in G_t`$, and $`\phi\in X`$, the kernel satisfies $`\theta(\omega_K(\gamma g,\delta h)\phi)=\theta(\omega_K(g,h)\phi)`$.

Regard the space $`\mathcal A^{\mathrm{rd}}(S)`$ of [rapidly decreasing automorphic functions](grh_rapid_functions.md) as a complex vector space with pointwise vector operations. Its elements are continuous functions $`y:G_s\to\mathbb C`$ invariant under left translation by $`\Gamma_S`$ and under right translation by some open subgroup of the finite adelic factor. They satisfy
```math
\forall B\in\mathbb N\;\exists C\in\mathbb R\;\forall g\in G_s,\qquad |y(g)|\,\mathrm{ht}_S(g)^B\le C,
```
where $`\mathrm{ht}_S`$ is the [height](grh_space_height.md). Write $`\mu_S`$ for the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_s`$, given by Haar measure weighted by a chosen cutoff for counting measure on $`\Gamma_S`$.

We write $`\Theta_K`$ for the complex-bilinear theta lift, the complex-linear map
```math
\Theta_K:X\longrightarrow\mathrm{Hom}_{\mathbb C}\!\left(\mathcal A^{\mathrm{rd}}(S),\mathbb C^{G_t}\right)
```
whose value at every $`\phi\in X`$, $`y\in\mathcal A^{\mathrm{rd}}(S)`$, and $`h\in G_t`$ is
```math
\Theta_K(\phi,y)(h)=(\Theta_K(\phi)(y))(h)=\int_{G_s}\theta\!\left(\omega_K(g,h)\phi\right)\,y(g)\,d\mu_S(g).
```
Here $`\mathbb C^{G_t}`$ is the space of all functions $`G_t\to\mathbb C`$ with pointwise vector operations. The formula uses the Bochner integral and ordinary complex multiplication. [The integrand](../assets/grh_integrable_theta_mul.md) is $`\mu_S`$-integrable. Linearity means additivity and complex scalar compatibility in each argument. Pointwise in $`h`$, these identities follow from complex linearity of $`\theta`$ and $`\omega_K(g,h)`$, distributivity and commutativity of complex multiplication, and linearity of the integral.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L93-L96)

```lean
/-- The theta lift (φ, y) ↦ `Space.lift` K φ y as a ℂ-bilinear map from X and rapidly
decaying automorphic functions for S to functions on the group of T. -/
def liftBilin : X →ₗ[ℂ] S.rapidFunctions.1 →ₗ[ℂ] G E t → ℂ := by
  refine' .mk₂ ℂ (lift K · ·) .. <;> simp [add_mul, funext_iff, mul_add, integral_add,
    integrable_theta_mul]
  ac_nf; simp
```
