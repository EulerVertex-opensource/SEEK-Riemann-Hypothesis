---
type: lemma
title: "Principal level membership is equivalent to reduction to the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.mem_principalLevel_iff"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "64-66"
  statement_hash: "79fa147c9ca3"
  proof_hash: "a39ed9b7153c"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$, and let $`n`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and $`R=\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`\iota\colon\mathcal O_E\to R`$ be the diagonal map. Let $`G_f`$ be the group of invertible $`n\times n`$ matrices over $`\mathbb A_{E,f}`$ satisfying $`g^*g=I_n`$, where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation. Put $`K_0=G_f\cap\mathrm{GL}_n(R)`$ inside $`\mathrm{GL}_n(\mathbb A_{E,f})`$.

Let $`\mathfrak m`$ be a modulus with underlying ideal, also denoted $`\mathfrak m\subseteq\mathcal O_E`$. Thus $`\mathfrak m\ne(0)`$, and for every nonzero prime ideal $`\mathfrak p`$ of $`\mathcal O_E`$, $`\mathfrak m\subseteq\mathfrak p`$ implies $`\mathfrak m\not\subseteq\overline{\mathfrak p}`$. Let $`a\in\mathcal O_E`$ and assume $`\mathfrak m=(a)`$. Write $`K(a)`$ for the principal congruence subgroup of $`K_0`$ consisting of matrices whose difference from $`I_n`$ has every entry in $`\iota(a)R`$. Let $`\mathrm{red}_{\mathfrak m}\colon K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ be the homomorphism obtained by applying the chosen reduction map $`\mathrm{red}_{\mathfrak m}\colon R\to\mathcal O_E/\mathfrak m`$ entrywise. For every $`k\in K_0`$, with membership in $`K(a)`$ taken in the ambient group $`G_f`$,

```math
k\in K(a)\quad\Longleftrightarrow\quad \mathrm{red}_{\mathfrak m}(k)=I_n.
```

## Proof

Membership $`k\in K(a)`$ means that every entry of $`k-I_n`$ lies in $`\iota(a)R=\mathfrak mR`$. This is the kernel of the reduction $`R\to\mathcal O_E/\mathfrak m`$, and reduction is a ring homomorphism applied entrywise, so the condition says exactly that $`\mathrm{red}_{\mathfrak m}(k)=I_n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L64-L66)

```lean
lemma Modulus.mem_principalLevel_iff (e : 𝔪.ideal = span {a}) k : k.1 ∈ principalLevel n a ↔
  𝔪.reductionK₀ k = 1 := by simpa [principalLevel, *, Kf.map_eq_one, ↓reduction_eq_zero_iff,
  mem_span_singleton, dvd_def, Subtype.ext_iff] using .rfl
```
