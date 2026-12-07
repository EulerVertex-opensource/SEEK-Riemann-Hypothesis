---
type: lemma
title: "Twisting the characters of the theta kernel modulo a modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_mod_kernel, grh_pair_weil, grh_weil_data, grh_space_2, grh_aut_char, grh_space_hom, grh_mod_datum, grh_poly_vector, grh_pair_theta, grh_pair_char, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernel_twist"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "62-63"
  statement_hash: "2305fc36d585"
  proof_hash: "f4ab8d8ef911"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Fix sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$. Each such space consists of a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is diagonal with the prescribed signs at every infinite place and is the identity at the finite adeles. Write $`G(E,s)`$ and $`G(E,s')`$ for the unitary groups of these standard adelic forms.

Fix $`a,b\in\widehat{[U(1)]}`$ and a modulus $`\mathfrak m`$, a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate. Here $`\widehat{[U(1)]}`$ is the group of [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles of $`E`$ that are trivial on the diagonal rational points, with pointwise multiplication. Write $`\theta^{S,T}_{a,b}[\Psi,P](g,h)`$ for the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at the modulus $`\mathfrak m`$. For every $`\mu,\mu'\in\widehat{[U(1)]}`$, every function $`\Psi\colon\mathrm{Mat}_{n',n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, every complex polynomial $`P`$ in variables indexed by $`V_E^\infty\times(n'\times n)`$, where $`V_E^\infty`$ is the set of infinite places, and every $`g\in G(E,s)`$ and $`h\in G(E,s')`$, one has

```math
\theta^{S,T}_{a\mu,b\mu'}[\Psi,P](g,h)
=\frac{\mu(\det h)}{\mu'(\det g)}\,\theta^{S,T}_{a,b}[\Psi,P](g,h).
```

The determinants are taken in the norm-one adelic group. Character values are viewed in $`\mathbb C`$, where the denominator is nonzero because it lies on the unit circle.

## Proof

Set $`V=\mathrm{Hom}(S,T)`$, the [space of homomorphisms](../definitions/grh_space_hom.md) from $`S`$ to $`T`$ in the chosen frames. Let $`f\in\mathcal S(V)`$ be the [modulus datum](../definitions/grh_mod_datum.md) $`v_P\otimes\Psi\otimes\varphi^\circ`$ for $`S,T,\mathfrak m,\Psi`$ and the [polynomial vector](../definitions/grh_poly_vector.md) $`v_P`$ of $`P`$. The definition of the theta kernel modulo $`\mathfrak m`$ uses this same $`f`$ for both pairs of characters. Set $`W=\omega_V(\rho_{\mathrm{Hom}}(g,h))`$, where $`\rho_{\mathrm{Hom}}(g,h)`$ is the action on matrices $`X\mapsto hXg^{-1}`$. This operator is also independent of the characters.

By the definitions of the theta kernel modulo $`\mathfrak m`$, of the [pair theta kernel](../definitions/grh_pair_theta.md) and of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), for any characters $`c,d\in\widehat{[U(1)]}`$ the corresponding kernel is

```math
\theta^{S,T}_{c,d}[\Psi,P](g,h)
=\theta_V\!\left(\chi_{c,d}(g,h)\,Wf\right)
=\chi_{c,d}(g,h)\,\theta_V(Wf),
```

where $`\chi_{c,d}`$ is the [pair character](../definitions/grh_pair_char.md). The second equality uses complex linearity of the [theta functional](../definitions/grh_space_theta.md) $`\theta_V`$. By definition, $`\chi_{c,d}(g,h)=c(\det h)(d(\det g))^{-1}`$. Evaluating the pointwise products and using the fact that the inclusion of the unit circle into $`\mathbb C`$ preserves multiplication and inverses gives

```math
\begin{aligned}
\chi_{a\mu,b\mu'}(g,h)
&=a(\det h)\mu(\det h)\bigl(b(\det g)\mu'(\det g)\bigr)^{-1}\\
&=\frac{\mu(\det h)}{\mu'(\det g)}\,a(\det h)\bigl(b(\det g)\bigr)^{-1}\\
&=\frac{\mu(\det h)}{\mu'(\det g)}\,\chi_{a,b}(g,h).
\end{aligned}
```

The middle equality takes the inverse of a product of nonzero complex numbers and regroups the factors. Substituting this scalar identity into the kernel formula proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L62-L63)

```lean
/-- Twisting the characters: for characters μ, μ′ of [U(1)], θ_{aμ,bμ′}[Ψ,P](g,h) = μ(det h)
μ′(det g)⁻¹ θ_{a,b}[Ψ,P](g,h), for all Ψ modulo 𝔪, polynomials P, and g, h. -/
lemma modKernel_twist μ μ' Ψ P g h : modKernel S T (a * μ) (b * μ') 𝔪 Ψ P g h =
  μ.1 h.det / μ'.1 g.det * modKernel S T a b 𝔪 Ψ P g h := by simp [pairWeil, field]
```
