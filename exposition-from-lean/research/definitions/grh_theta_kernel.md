---
type: definition
title: "Theta kernel for two pointed Hermitian spaces"
status: draft
depends_on: [grh_space_2, grh_space_gamma]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ThetaKernel"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "148-153"
  statement_hash: "7260cab5ee82"
  proof_hash: "c7007aa138a3"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ and $`n'`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$ be sign functions, and let $`X`$ be a complex normed vector space. Fix [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$.

For either sign function $`r`$ with index set $`I`$, the group $`G(E,r)`$ is the product of one copy of $`U(\mathrm{diag}(r))`$ over $`\mathbb C`$ for each infinite place of $`E`$, together with the finite adelic group $`U(1)`$ on $`I\times I`$ matrices, where $`1`$ denotes the identity matrix. Here $`U(J)`$ consists of the invertible matrices $`a`$ satisfying $`a^*Ja=J`$, and $`*`$ denotes conjugate transpose. Such a space $`V`$ for $`(E,I,r)`$ consists of a matrix $`J_V`$ over $`E`$ and an invertible adelic matrix $`x_V`$ such that $`x_V^*J_{V,\mathbb A}x_V`$ is $`\mathrm{diag}(r)`$ at every infinite place and the identity at the finite places. The matrix $`J_{V,\mathbb A}`$ is obtained by applying the diagonal adelic embedding entrywise, using the chosen embeddings at the infinite places. The subgroup $`\Gamma_V`$ is the [image](grh_space_gamma.md) in $`G(E,r)`$ of $`U(J_V)(E)`$ under $`\delta\mapsto x_V^{-1}\delta_{\mathbb A}x_V`$, where $`\delta_{\mathbb A}`$ is the adelic image of $`\delta`$.

We write $`\mathcal K^{S,T}(X)`$ for the set of theta kernels for $`X,S,T`$. A theta kernel $`K\in\mathcal K^{S,T}(X)`$ consists of the following data, subject to the following requirements.

1. A monoid homomorphism $`\omega_K\colon G(E,s)\times G(E,t)\to\mathcal L_{\mathbb C}(X,X)`$, where $`\mathcal L_{\mathbb C}(X,X)`$ denotes the continuous complex-linear endomorphisms of $`X`$, with composition as multiplication and the identity operator as unit.
2. A continuous complex-linear functional $`\theta\colon X\to\mathbb C`$.
3. It is required that the evaluation map $`((g,k),\phi)\mapsto\omega_K(g,k)\phi`$ from $`(G(E,s)\times G(E,t))\times X`$ to $`X`$ is jointly continuous.
4. It is required that for every $`\gamma\in G(E,s)`$ and $`\gamma'\in G(E,t)`$, if $`\gamma\in \Gamma_S`$ and $`\gamma'\in \Gamma_T`$, then for every $`g\in G(E,s)`$, $`k\in G(E,t)`$, and $`\phi\in X`$,

   $`\displaystyle \theta\bigl(\omega_K(\gamma g,\gamma' k)\phi\bigr)=\theta\bigl(\omega_K(g,k)\phi\bigr).`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L148-L153)

```lean
/-- A theta kernel θ(ω(g,h)φ) for spaces S, T: a jointly continuous representation ω of both
groups on X and a bounded functional θ, the kernel left invariant under rational points. -/
structure _root_.ThetaKernel {n'} [Fintype.{0} n'] {t} (X) [NormedAddCommGroup X] [NormedSpace ℂ X]
    (S : Space E n s) (T : Space E n' t) where
  ω : G E s × G E t →* X →L[ℂ] X
  θ : X →L[ℂ] ℂ
  continuous : Continuous ↿(ω · ·)
  rat_mul {γ γ'} : γ ∈ S.Γ → γ' ∈ T.Γ → ∀ g k φ, θ (ω (γ * g, γ' * k) φ) = θ (ω (g, k) φ)
```
