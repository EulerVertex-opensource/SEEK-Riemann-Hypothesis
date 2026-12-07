---
type: lemma
title: "Multiplication by rational unitary points preserves rational adelic matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_gamma, grh_rat_coord_matrix, grh_rat_embed, grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mul_mem_ratMatrices"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "127-129"
  statement_hash: "0886891fb568"
  proof_hash: "fa836ef4b5cc"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`v`$, with a chosen complex embedding $`\Phi_v`$ inducing $`v`$. Write $`\mathbb A_E=(\prod_{v\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Let $`\iota:E\to\mathbb A_E`$ be the [diagonal ring embedding](../definitions/grh_to_adele_2.md), with components $`\Phi_v`$ at infinity and the canonical map to the finite adeles. Also write $`\iota`$ for its entrywise application to matrices.

Let $`I,I'`$ be finite index sets, let $`\varepsilon:I\to\mathbb Z^\times`$ and $`\varepsilon':I'\to\mathbb Z^\times`$, and let $`V=(J,x)`$ and $`V'=(J',x')`$ be [spaces](../definitions/grh_space_2.md) for these respective signs. Here $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$. The equation $`x^*\iota(J)x=J_{\varepsilon,\mathbb A}`$ is part of the data, where the [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite adeles. The primed data satisfy the corresponding equation on $`I'`$.

For signs $`\eta`$ on an index set $`K`$, let $`G(E,\eta)`$ be the product of one copy of $`U(\mathrm{diag}\eta)(\mathbb C)`$ at each infinite place and $`U(1)(\mathbb A_{E,f})`$ on $`K`$ at the finite adeles. Here $`U(H)(R)`$ consists of invertible matrices $`a`$ over $`R`$ satisfying $`a^*Ha=H`$, with $`*`$ denoting conjugate transpose for the involution on $`R`$. Identify elements of $`G(E,\varepsilon)`$ with their assembled adelic matrices. Let $`M_V(g)=xgx^{-1}`$ be the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), and let $`\Gamma_V`$ be the [image](../definitions/grh_space_gamma.md) of $`U(J)(E)`$ under $`a\mapsto x^{-1}\iota(a)x`$ in $`G(E,\varepsilon)`$. Define $`M_{V'}`$ and $`\Gamma_{V'}`$ by the primed data. Write $`E^{I'\times I}`$ for the $`I'\times I`$ matrices over $`E`$ and $`\mathrm{Mat}_{I'\times I}(E)=\iota(E^{I'\times I})`$ for the additive subgroup of rational adelic matrices.

For every $`\gamma\in G(E,\varepsilon)`$, $`\delta\in G(E,\varepsilon')`$, and $`w\in\mathrm{Mat}_{I'\times I}(\mathbb A_E)`$, if $`\gamma\in\Gamma_V`$, $`\delta\in\Gamma_{V'}`$, and $`w\in\mathrm{Mat}_{I'\times I}(E)`$, then

```math
M_{V'}(\delta)\bigl(w M_V(\gamma)\bigr)\in\mathrm{Mat}_{I'\times I}(E).
```

## Proof

By the definitions, $`M_V(\gamma)=\iota(a)`$ and $`M_{V'}(\delta)=\iota(b)`$ for unitary matrices $`a,b`$ over $`E`$, and $`w=\iota(W)`$ with $`W\in E^{I'\times I}`$. Since $`\iota`$ is a ring homomorphism applied entrywise, the product equals $`\iota(b(Wa))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L127-L129)

```lean
lemma Space.mul_mem_ratMatrices {γ δ w} : γ ∈ V.Γ → δ ∈ V'.Γ → w ∈ ratMatrices E ι' ι →
  V'.ratCoordMatrix δ * (w * V.ratCoordMatrix γ) ∈ ratMatrices .. := by simp +contextual [Γ,
  ratCoordMatrix, ratEmbed, ratMatrices, U.map, comm, ← Matrix.map_mul]
```
