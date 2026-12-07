---
type: definition
title: "Level cut out by a subgroup modulo a modulus"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic]
uses_definitions: [grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.levelOfSubgroup"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "46-47"
  statement_hash: "7b056e76bf1f"
  proof_hash: "135ee1936f3f"
---

## Statement

Let $`E`$ be a CM number field and let $`n`$ be a finite index set. Write $`\mathcal O_E`$ for the ring of integers of $`E`$, $`\mathbb A_{E,f}`$ for its ring of finite adeles, and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`\mathfrak m`$ be a modulus, consisting of an ideal of $`\mathcal O_E`$, the condition $`\mathfrak m\ne(0)`$, and the condition that for every finite place $`w`$, viewed as a nonzero prime ideal, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\bar w`$, where $`\bar w`$ is the conjugate prime. Let $`H`$ be any subgroup of $`\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$. Here $`\mathrm{GL}_n`$ denotes the group of invertible matrices with rows and columns indexed by $`n`$.

Set $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=I\}`$, where $`g^*`$ is the conjugate transpose for the adelic involution induced by complex conjugation. Set $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), using the natural embedding of the latter matrix group into $`\mathrm{GL}_n(\mathbb A_{E,f})`$. The reduction homomorphism $`\rho_{\mathfrak m}:K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ applies entrywise the chosen ring homomorphism $`\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ that extends the quotient map on $`\mathcal O_E`$.

We write $`K_{\mathfrak m}(H)`$ for the level cut out by $`H`$, the following subgroup of $`G_f`$, where $`K_0`$ is viewed inside $`G_f`$ by inclusion.

```math
K_{\mathfrak m}(H)
=\rho_{\mathfrak m}^{-1}(H)
=\{k\in K_0\mid \rho_{\mathfrak m}(k)\in H\}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L46-L47)

```lean
/-- The level cut out by a subgroup H of GL_n(O_E/𝔪): the elements of K_0 (`Kf`) whose
reduction modulo 𝔪 lies in H, as a subgroup of G_f. -/
noncomputable abbrev Modulus.levelOfSubgroup 𝔪 H :=
  (Subgroup.comap (reductionK₀ 𝔪) H).map (Kf E n).subtype
```
