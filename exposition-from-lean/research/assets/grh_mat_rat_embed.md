---
type: lemma
title: "Matrix formula for the rational unitary embedding"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_embed, grh_to_adele_2, grh_space_2, grh_g_mat, grh_to_rat_coords, grh_to_unitary]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mat_ratEmbed"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "182-182"
  statement_hash: "4e7e9032d864"
  proof_hash: "aa337d246824"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen complex embedding inducing $`w`$. Write $`\iota:E\to\mathbb A_E`$ for the [diagonal adelic embedding](../definitions/grh_to_adele_2.md) defined using these choices, and write $`\iota_*(M)`$ for its entrywise application to a matrix $`M`$. Let $`n`$ be a finite index set and let $`s:n\to\mathbb Z^\times`$ be a sign function. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over these data, with $`x_V=x`$, so $`J\in M_n(E)`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^{\mathrm H}\iota_*(J)x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. For every $`\gamma\in U(J)(E)=\{g\in\mathrm{GL}_n(E):g^{\mathrm H}Jg=J\}`$, let $`h=x_V^{-1}\gamma x_V\in G`$ be its image under the [rational unitary homomorphism](../definitions/grh_rat_embed.md). Then the [underlying adelic matrix](../definitions/grh_g_mat.md) of $`h`$, still written $`h`$, is
```math
h=x^{-1}\iota_*(\gamma)x.
```
Here $`\mathrm H`$ denotes conjugate transpose for the relevant involution, and $`\iota_*(\gamma)`$ uses the underlying matrix of $`\gamma`$.

## Proof

By the definition of the rational unitary homomorphism, $`h`$ is the element whose image under the change to rational coordinates $`g\mapsto xgx^{-1}`$ is $`\iota_*(\gamma)`$. Thus $`xhx^{-1}=\iota_*(\gamma)`$, that is, $`h=x^{-1}\iota_*(\gamma)x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L182-L182)

```lean
lemma Space.mat_ratEmbed γ : (V.ratEmbed γ).mat = V.x⁻¹ * γ.1.1.map toAdele * V.x := rfl
```
