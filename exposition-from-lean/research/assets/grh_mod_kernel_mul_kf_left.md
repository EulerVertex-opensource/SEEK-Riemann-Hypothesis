---
type: lemma
title: "Right translation of the modulus theta kernel in the first unitary variable"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_mod_datum_kf, grh_pair_theta_mul]
uses_definitions: [grh_mod_kernel, grh_weil_data, grh_space_2, grh_pair_weil, grh_mod_datum]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "modKernel_mul_Kf_left"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "74-76"
---

## Statement

Fix a CM number field $`E`$, a CM type on $`E`$ given by one chosen complex embedding inducing each infinite place, and a [Weil datum](../definitions/grh_weil_data.md) on $`E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Let $`S`$ and $`T`$ be [adelically framed Hermitian spaces](../definitions/grh_space_2.md) over $`E`$ for $`(n,s)`$ and $`(n',s')`$, respectively.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonal image of $`\{u\in E^\times:u\overline u=1\}`$. Let $`\mathfrak{m}`$ be a nonzero integral ideal of $`\mathcal O_E`$ coprime to its conjugate. Take any function $`\Psi:\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak{m})\to\mathbb C`$ and any polynomial $`P`$ over $`\mathbb C`$ with variables indexed by $`V_E^\infty\times n'\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

In the adelic frames of $`S`$ and $`T`$, take $`g\in G(E,s)`$ and $`h\in G(E,s')`$. Each group is the product of the complex unitary groups of its sign form, $`\mathrm{diag}(s)`$ or $`\mathrm{diag}(s')`$, at the infinite places and the finite adelic unitary group of the identity form on its index set. Let $`k\in K_f(E,n)`$, the subgroup of the finite adelic unitary group of the identity form on $`n`$ consisting of matrices in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. Write $`(1,k)\in G(E,s)`$ for $`k`$ with the identity in every infinite component, $`\det_f k=\det(1,k)`$ for its norm-one adelic determinant, and $`\bar k`$ for the entrywise reduction of $`k`$ modulo $`\mathfrak{m}`$.

For the [modulus theta kernel](../definitions/grh_mod_kernel.md) at $`\mathfrak{m}`$, write $`\mathrm{modKernel}_{S,T,a,b,\mathfrak{m}}(\Phi,P)(g_0,h)=\theta^{S,T}_{a,b}[\Phi,P](g_0,h)`$ for any residue-matrix function $`\Phi`$ of the same type as $`\Psi`$ and any $`g_0\in G(E,s)`$. Then

```math
\mathrm{modKernel}_{S,T,a,b,\mathfrak{m}}(\Psi,P)(g\cdot(1,k),h)
=\mathrm{modKernel}_{S,T,a,b,\mathfrak{m}}(\Psi_k,P)(g,h),
```

where $`\Psi_k(X)=b(\det_f k)^{-1}\Psi(X\bar k)`$ for every residue matrix $`X`$, with the character value viewed in $`\mathbb C`$.

## Proof

By definition, the kernel uses the [modulus datum](../definitions/grh_mod_datum.md) for $`\Psi`$ and the archimedean polynomial vector of $`P`$. Apply the [right-translation lemma](../assets/grh_pair_theta_mul.md) with $`p=(g,h)`$ and $`q=((1,k),(1,1))`$. The left side is then the theta kernel evaluated at $`p`$ with the datum transformed by the [pair Weil representation](../definitions/grh_pair_weil.md) at $`q`$.

In the [action lemma for integral finite adelic unitary elements](../assets/grh_pair_weil_mod_datum_kf.md), set $`k'=1`$. Its reduction is the identity and $`a(\det_f k')=1`$. The transformed datum therefore uses $`X\mapsto\Psi(X\bar k)`$ and the same polynomial vector, with scalar factor $`b(\det_f k)^{-1}`$. By complex linearity in the residue function, this is the datum for $`\Psi_k`$ and $`P`$. Evaluating at $`(g,h)`$ gives the right side.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L74-L76)

```lean
lemma modKernel_mul_Kf_left k Ψ P g h : modKernel S T a b 𝔪 Ψ P (g * (1, k.1)) h =
  modKernel S T a b 𝔪 ((b.1 (detFin s k.1) : ℂ)⁻¹ • (Ψ <| · * (𝔪.reductionK₀ k).1)) P g h := by
  simpa using (pairWeil_modDatum_Kf S T a b _ k 1 .. ▸ pairTheta_mul (p := (g, h)) .. :)
```
