---
type: lemma
title: "Surjectivity of reduction modulo a modulus on the integral adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_reduction_k0_lift_mod]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "reductionK₀_surjective"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "41-42"
  statement_hash: "aa17e2469863"
  proof_hash: "4caa70268361"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$, and let $`n`$ be a finite index set. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that, for every nonzero prime ideal $`w`$ of $`\mathcal O_E`$, if $`\mathfrak m\subseteq w`$, then $`\mathfrak m\not\subseteq\overline w`$, where $`\overline w`$ is the complex conjugate of $`w`$. Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Let $`K_0`$ be the group of invertible $`n\times n`$ matrices $`k`$ over $`\mathbb A_{E,f}`$ such that $`k^*k=I`$ and both $`k`$ and $`k^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$. Here $`k^*`$ is conjugate transpose for the involution induced by complex conjugation on $`E`$. The homomorphism

```math
\mathrm{red}_{\mathfrak m}\colon K_0\longrightarrow \mathrm{GL}_n(\mathcal O_E/\mathfrak m)
```

obtained by applying the chosen reduction map $`\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ to each entry is surjective. The statement allows the unit ideal, whose quotient is the zero ring, and allows $`n`$ to be empty.

## Proof

Every $`g\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ has the [chosen lift](../definitions/grh_lift_mod.md) $`\widetilde g\in K_0`$, and $`\mathrm{red}_{\mathfrak m}(\widetilde g)=g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L41-L42)

```lean
@[simp] lemma reductionK₀_surjective : Function.Surjective (𝔪.reductionK₀ (n := n)) :=
  (⟨_, reductionK₀_liftMod ·⟩)
```
