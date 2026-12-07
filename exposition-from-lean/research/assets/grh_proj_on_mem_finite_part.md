---
type: lemma
title: "The projection onto a set of finite places preserves the finite part"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_vac_elem, grh_proj_on_fin_heis_op]
uses_definitions: [grh_space_finite_part, grh_proj_on, grh_weil_data, grh_space_2, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_mem_finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "47-48"
  statement_hash: "60dcc42190c0"
  proof_hash: "ae3df31bbc09"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$, both indexed by $`n\times n`$, such that $`X^*J_{\mathbb A}X`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Let $`\mathcal S(V)`$ be the complex Banach model of the adelic Heisenberg datum for $`E`$ and $`s`$, let $`\varphi^\circ_V`$ be its vacuum vector, and write $`\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) for $`y\in\mathbb A_{E,f}^n`$. Set

```math
\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\{\varrho_f(y)\varphi^\circ_V:y\in\mathbb A_{E,f}^n\}.
```

For a subset $`S`$ of the finite places of $`E`$, write $`S^c_{\mathrm{conj}}=S\cup\overline S`$ for its conjugation closure. Let $`P_V^S`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong integral of $`y\mapsto \varrho_f(\mathbf 1_{S^c_{\mathrm{conj}}}y)`$ against the additive Haar measure normalized to give the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$ mass one and restricted to that lattice. The finite adele $`\mathbf 1_{S^c_{\mathrm{conj}}}`$ has component $`1`$ on the conjugation closure and $`0`$ elsewhere. The strong integral is the continuous complex-linear operator given by pointwise integration when that pointwise map is continuous and complex-linear, and is an unspecified continuous complex-linear operator otherwise.

For every $`f\in\mathcal S(V)`$ and every subset $`S`$ of the finite places, if $`f\in\mathcal W_f(V)`$, then $`P_V^S f\in\mathcal W_f(V)`$.

## Proof

Since $`P_V^S`$ is a continuous $`\mathbb C`$-linear endomorphism of $`\mathcal S(V)`$ and $`\mathcal W_f(V)`$ is the $`\mathbb C`$-linear span of $`\{\varrho_f(y)\varphi^\circ_V:y\in\mathbb A_{E,f}^n\}`$, span induction reduces the claim to showing that $`P_V^S(\varrho_f(y)\varphi^\circ_V)\in\mathcal W_f(V)`$ for each $`y\in\mathbb A_{E,f}^n`$ (as $`\mathcal W_f(V)`$ contains $`0`$ and is closed under addition and complex scalar multiplication). For the CM field $`E`$ with Weil datum $`\mathcal W_E`$, the space $`V`$ of type $`(E,n,s)`$, the vacuum vector $`\varphi^\circ_V`$, and the subset $`S`$ of finite places, all hypotheses of [the projection](grh_proj_on_vac_elem.md) $`P^S`$ fixes the vacuum vector hold, giving $`P_V^S\varphi^\circ_V=\varphi^\circ_V`$. Applying the [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) to $`f=\varphi^\circ_V\in\mathcal S(V)`$, whose fixed-point hypothesis $`P_V^S\varphi^\circ_V=\varphi^\circ_V`$ has just been verified, yields $`P_V^S(\varrho_f(y)\varphi^\circ_V)=\mathbf 1_{\Lambda_{S\cup\overline S}}(y)\,\varrho_f(y)\varphi^\circ_V`$, where $`\mathbf 1_{\Lambda_{S\cup\overline S}}(y)`$ is $`1`$ if every coordinate of $`y`$ is integral at every place of $`S\cup\overline S`$ and $`0`$ otherwise. Thus $`P_V^S(\varrho_f(y)\varphi^\circ_V)`$ equals either the generator $`\varrho_f(y)\varphi^\circ_V`$ or $`0`$, and in both cases it belongs to $`\mathcal W_f(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L47-L48)

```lean
lemma projOn_mem_finitePart {S} : f ∈ V.finitePart →
  V.projOn S f ∈ V.finitePart := by apply span_induction <;> aesop
```
