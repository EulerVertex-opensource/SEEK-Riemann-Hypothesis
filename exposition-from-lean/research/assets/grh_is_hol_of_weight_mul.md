---
type: lemma
title: "Products of holomorphic functions have the sum of their weights"
status: draft
source:
  kind: note
depends_on: [grh_diag_ne_zero]
uses_definitions: [grh_is_hol_of_weight, grh_diag_char]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "IsHolOfWeight.mul"
  module: "Lib.DiscreteSeries.Holomorphic.MinorEquivariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/MinorEquivariance.lean"
  lines: "18-20"
  statement_hash: "8d491190b4b7"
  proof_hash: "83a88b47cf50"
---

## Statement

Let $`N`$ and $`\Phi`$ be finite sets, let $`\varepsilon\colon N\to\mathbb Z^\times`$ be a sign vector, and let $`o\colon N\to\mathbb Z`$ be injective. Set $`J=\mathrm{diag}(\varepsilon_i)_{i\in N}`$ and $`U(J)=\{h\in\mathrm{GL}_N(\mathbb C):h^*Jh=J\}`$, where $`h^*`$ is the conjugate transpose. Let $`u,v\colon\Phi\to(N\to\mathbb Z)`$ and $`F,G\colon U(J)^\Phi\to\mathbb C`$.

A function $`H\colon U(J)^\Phi\to\mathbb C`$ is holomorphic of weight $`w`$ relative to $`o`$ if there exists a function $`\widetilde H\colon(\mathbb C^{N\times N})^\Phi\to\mathbb C`$ with the following property. For every $`h\in U(J)^\Phi`$ and every family $`b=(b_\tau)_{\tau\in\Phi}`$ of invertible complex matrices with $`(b_\tau)_{ij}=0`$ whenever $`o(j)< o(i)`$, the function $`\widetilde H`$ is complex analytic at $`z=(h_\tau b_\tau)_{\tau\in\Phi}`$ and satisfies

```math
\widetilde H(z)=\left(\prod_{\tau\in\Phi}\prod_{i\in N}(b_\tau)_{ii}^{w(\tau)(i)}\right)H(h).
```

Here the default auxiliary sign vector in the definition of [holomorphicity of a prescribed weight](../definitions/grh_is_hol_of_weight.md) is the all-ones vector, so its commutation conditions hold for every matrix. If $`F`$ is holomorphic of weight $`u`$ and $`G`$ is holomorphic of weight $`v`$, then their pointwise product $`FG`$ is holomorphic of weight $`u+v`$, with weights added pointwise.

## Proof

Choose witnesses $`\widetilde F`$ and $`\widetilde G`$ for the holomorphic weight conditions of $`F`$ and $`G`$, respectively. Define $`\widetilde H(x)=\widetilde F(x)\widetilde G(x)`$ on the ambient space $`(\mathbb C^{N\times N})^\Phi`$. Fix any $`h`$ and $`b`$ as in the weight condition, and put $`z=(h_\tau b_\tau)_{\tau\in\Phi}`$. Both witnesses are analytic at $`z`$, so their product is analytic there.

Since $`o`$ is injective and each $`b_\tau`$ is invertible and upper triangular in the order given by $`o`$, every $`(b_\tau)_{ii}`$ is nonzero by the [nonvanishing of the diagonal of an invertible triangular matrix](grh_diag_ne_zero.md). Thus the addition law for integer exponents gives, for each $`\tau`$ and $`i`$,

```math
(b_\tau)_{ii}^{u(\tau)(i)}(b_\tau)_{ii}^{v(\tau)(i)}
=(b_\tau)_{ii}^{u(\tau)(i)+v(\tau)(i)}.
```

Substitute the two witness identities into $`\widetilde H(z)`$. By commutativity of complex multiplication, the two finite products pair factor by factor at each $`(\tau,i)`$. Applying the displayed identity gives

```math
\widetilde H(z)=\left(\prod_{\tau\in\Phi}\prod_{i\in N}(b_\tau)_{ii}^{(u+v)(\tau)(i)}\right)(FG)(h).
```

This identity and analyticity hold for every admissible pair $`(h,b)`$, so $`\widetilde H`$ is the required witness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/MinorEquivariance.lean#L18-L20)

```lean
lemma IsHolOfWeight.mul {v F G} (ho : o.Injective) : IsHolOfWeight ε o u F → IsHolOfWeight ε o v G →
  IsHolOfWeight ε o (u + v) (F * G) := fun ⟨f, _⟩ ↦ .imp' (f * ·)
  (by simp_all [AnalyticAt.mul, diagChar, zpow_add₀, IsBorelMatrix.diag_ne_zero ho, field])
```
