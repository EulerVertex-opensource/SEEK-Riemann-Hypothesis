---
type: lemma
title: "Reading finite adelic components after complex conjugation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_reads_at_2, grh_semilocal_field, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt.star"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "61-64"
  statement_hash: "2f6ccc396210"
  proof_hash: "203721e1b569"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`O_F`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\Sigma_f(E)`$ for its set of finite places. Denote the complex-conjugation involutions on both by $`c`$. For every subset $`A\subseteq\Sigma_f(E)`$ and every unital ring homomorphism $`\pi:\mathbb A_{E,f}\to F`$, if $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`A`$, then $`\pi\circ c`$ reads the components at $`c^{-1}(A)`$.

For a subset $`S\subseteq\Sigma_f(E)`$, write $`e_S`$ for the finite adele with component $`1`$ on $`S`$ and $`0`$ elsewhere, and let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place. For a unital ring homomorphism $`\rho:\mathbb A_{E,f}\to F`$, the statement that $`\rho`$ reads the components at $`S`$ means that $`S\cap c^{-1}(S)=\varnothing`$, that $`\rho(x)\in O_F`$ if and only if $`e_Sx\in\widehat{\mathcal O}_E`$ for every $`x\in\mathbb A_{E,f}`$, and that $`\rho`$ is continuous and admits a continuous additive homomorphism $`\sigma:F\to\mathbb A_{E,f}`$ satisfying $`\rho(\sigma(y))=y`$ for every $`y\in F`$ and $`\sigma(\rho(x))=e_Sx`$ for every $`x\in\mathbb A_{E,f}`$.

## Proof

Put $`B=c^{-1}(A)`$; it is disjoint from its conjugate because $`A`$ is. Conjugation is a continuous ring automorphism of $`\mathbb A_{E,f}`$ that moves the component at $`w`$ to the place $`c(w)`$, preserves integrality componentwise, and satisfies $`c(e_A)=e_B`$. Hence $`\pi(c(x))\in O_F`$ if and only if $`e_Ac(x)\in\widehat{\mathcal O}_E`$, that is, $`e_Bx\in\widehat{\mathcal O}_E`$. Moreover $`c\circ\sigma`$ is a continuous additive section with $`\pi(c(c(\sigma(y))))=y`$ and $`c(\sigma(\pi(c(x))))=c(e_Ac(x))=e_Bx`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L61-L64)

```lean
lemma ReadsAt.star : ReadsAt A π →
  ReadsAt (Star.star ⁻¹' A) (π.comp (starRingEnd _)) | ⟨d, m, c, σ, c', k⟩ => ⟨by
  grind, by grind [idem_mul_mem_Ô, v_star_apply, star_star, starRingEnd_apply, π.comp_apply], c.comp
  continuous_star, .comp (starRingEnd (𝔸f E)) σ, c'.star, by simp [k, star_idem, starRingEnd_apply]⟩
```
