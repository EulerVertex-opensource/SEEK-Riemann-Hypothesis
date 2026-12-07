---
type: definition
title: "Finite adelic component of the rational unitary homomorphism"
status: draft
depends_on: [grh_rat_embed, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.embFin"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "286-286"
  statement_hash: "e06d17375262"
  proof_hash: "4823b58f0364"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E`$ for the product of one copy of $`\mathbb C`$ at each infinite place with $`\mathbb A_{E,f}`$. Let $`\iota\colon E\to\mathbb A_E`$ be the diagonal map using the chosen complex embeddings and the canonical map to the finite adeles. Apply ring maps to matrices entrywise, and write $`M^H`$ for the transpose followed by the relevant involution, which is the CM involution on $`E`$ and its extension on the finite adeles.

Let $`V`$ consist of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$, a matrix $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$, and the condition $`x_V^H\iota(J)x_V=J_{s,\mathbb A}`$, where the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite component. We write $`\gamma\mapsto(x_V^{-1}\gamma x_V)_f`$ for the homomorphism

```math
U(J)(E)\longrightarrow G_f(E,n),\qquad
\gamma\longmapsto (x_V^{-1}\gamma x_V)_f=\pi_f\bigl(x_V^{-1}\iota(\gamma)x_V\bigr),
```

where $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^H J\gamma=J\}`$, $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^H g=I\}`$, and $`\pi_f`$ takes the finite adelic component entrywise. This is the identity- and multiplication-preserving composite of the [rational unitary homomorphism](grh_rat_embed.md) $`\gamma\mapsto x_V^{-1}\gamma x_V`$ in standard-form coordinates with the projection onto the finite factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L286-L286)

```lean
/-- For a space (J, x), the homomorphism U(J)(E) → G_f sending γ to the finite part of x^{-1} γ
x. -/
def embFin := (MonoidHom.snd ..).comp V.ratEmbed
```
