---
type: definition
title: "Image of the Rational Unitary Group in Adelic Coordinates"
status: draft
depends_on: [grh_rat_embed, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Γ"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "290-290"
  statement_hash: "777d6546758c"
  proof_hash: "f745ce5f9fb7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen embedding $`\Phi_w:E\to\mathbb C`$ inducing $`w`$. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times=\{-1,1\}`$ a sign vector. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Let $`\iota:E\to\mathbb A_E`$ be the diagonal map given by the $`\Phi_w`$ at infinity and by the canonical map to the finite adeles. Write $`\iota_n`$ for its entrywise action on matrices.

Let $`V=(J,x)`$ be a [space](grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Its data are $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$, with $`x^*\iota_n(J)x=J_{s,\mathbb A}`$, where the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and $`I_n`$ at the finite adeles. Here $`^*`$ denotes conjugate transpose for the corresponding involution. For a matrix $`B`$ over an involutive ring $`R`$, write $`U(B)(R)=\{g\in\mathrm{GL}_n(R)\mid g^*Bg=B\}`$. The ambient group is

```math
G(E,s)=\left(\prod_{w\mid\infty} U(\mathrm{diag}(s))(\mathbb C)\right)\times U(I_n)(\mathbb A_{E,f}),
```

viewed componentwise in adelic matrix coordinates. We write $`\Gamma_V`$ for the subgroup of $`G(E,s)`$ given by the range of the [rational unitary homomorphism](grh_rat_embed.md) $`\gamma\mapsto x_V^{-1}\gamma x_V`$ (with $`x_V=x`$), namely

```math
\Gamma_V=\{x^{-1}\iota_n(\gamma)x\mid \gamma\in U(J)(E)\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L290-L290)

```lean
/-- For a space (J, x), the subgroup x^{-1} U(J)(E) x of G, the image of the rational unitary
group. -/
def Γ := V.ratEmbed.range
```
