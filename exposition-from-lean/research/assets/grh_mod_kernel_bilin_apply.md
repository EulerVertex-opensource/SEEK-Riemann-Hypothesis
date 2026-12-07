---
type: lemma
title: "Evaluation of the bilinear theta kernel at a modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_mod_kernel_bilin, grh_mod_kernel, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernelBilin_apply"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "57-58"
  statement_hash: "e021d16214c3"
  proof_hash: "d0c8bb1c7ee9"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Such a space consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is the diagonal sign matrix at each infinite place and the identity at the finite adeles. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group of $`E`$ that are trivial on its rational points. Let $`\mathfrak m`$ be a modulus, meaning a nonzero ideal of $`\mathcal O_E`$ such that, for each finite prime $`w`$, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\overline w`$. Take $`g\in G(E,s)`$ and $`h\in G(E,s')`$, where each $`G`$ is the product of the unitary groups for the corresponding diagonal sign form at the infinite places and the unitary group for the identity form over the finite adeles. Let $`\Psi\colon\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ be any function, and let $`P\in\mathbb C[X_{w,i,j}\mid (w,(i,j))\in V_E^\infty\times(n'\times n)]`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

Write $`B^{S,T}_{a,b,\mathfrak m;g,h}`$ for the [complex bilinear form of the theta kernel modulo](../definitions/grh_mod_kernel_bilin.md) $`\mathfrak m`$, viewed as a complex linear map from functions $`\Psi`$ to complex linear functionals on the polynomial space. Write $`\theta^{S,T}_{a,b}[\Psi,P](g,h)`$ for the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at the modulus $`\mathfrak m`$. Then

```math
B^{S,T}_{a,b,\mathfrak m;g,h}(\Psi)(P)=\theta^{S,T}_{a,b}[\Psi,P](g,h).
```

## Proof

This holds by definition: $`B^{S,T}_{a,b,\mathfrak m;g,h}`$ is the bilinear map whose value at $`\Psi`$ is the linear functional $`P\mapsto\theta^{S,T}_{a,b}[\Psi,P](g,h)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L57-L58)

```lean
@[simp] lemma modKernelBilin_apply g h Ψ P : modKernelBilin S T a b 𝔪 g h Ψ P =
  modKernel S T a b 𝔪 Ψ P g h := rfl
```
