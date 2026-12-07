---
type: lemma
title: "Dimension of the level space of smooth forms with trivial double-coset stabilizers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_free_level_equiv, grh_class_aut]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finrank_levelSpace_smoothFormRep"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "134-136"
  statement_hash: "407dd1c75702"
  proof_hash: "4a1c8e2978ee"
---

## Statement

Let $`G`$ be a topological group, $`\Gamma`$ a group, and $`W`$ a finite-dimensional complex vector space. Let $`e\colon\Gamma\to G`$ be an injective homomorphism, let $`\rho`$ be a complex linear representation of $`\Gamma`$ on $`W`$, and let $`K\leq G`$ be a subgroup. Let $`\chi\colon K\to\mathbb C`$ be a unital multiplicative homomorphism that equals $`1`$ on a neighborhood of the identity in $`K`$. Write $`H=e(\Gamma)`$ and $`D=H\backslash G/K`$. Assume that $`K`$ is open and compact, that $`D`$ is finite, and that $`H\cap gKg^{-1}`$ is finite for every $`g\in G`$. Suppose moreover that $`H\cap gKg^{-1}=\{1\}`$ for every $`g\in G`$.

Let $`V`$ be the complex vector space of functions $`F\colon G\to W`$ whose right-translation stabilizer $`\{a\in G\mid F(xa)=F(x)\text{ for all }x\in G\}`$ is open and which satisfy $`F(e(\gamma)x)=\rho(\gamma)F(x)`$ and $`F(xk)=\chi(k)F(x)`$ for all $`x\in G`$, $`\gamma\in\Gamma`$, and $`k\in K`$. Then

```math
\dim_{\mathbb C}V=|D|\,\dim_{\mathbb C}W.
```

## Proof

Choose representatives $`r_c`$ of the classes $`c\in D`$. Since $`H\cap gKg^{-1}=\{1\}`$ and $`e`$ is injective, every $`x\in G`$ factors uniquely as $`x=e(\gamma)r_ck`$ with $`\gamma\in\Gamma`$ and $`k\in K`$, so evaluation $`F\mapsto(F(r_c))_{c\in D}`$ is a linear isomorphism $`V\to W^D`$, with inverse $`w\mapsto\bigl(e(\gamma)r_ck\mapsto\chi(k)\rho(\gamma)w(c)\bigr)`$. The inverse lands in $`V`$ because $`\chi`$ is $`1`$ on a neighbourhood of the identity in the open subgroup $`K`$, so $`\dim_{\mathbb C}V=|D|\dim_{\mathbb C}W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L134-L136)

```lean
lemma finrank_levelSpace_smoothFormRep (h : ∀ g, classAut e.range K g = ⊥) :
  Module.finrank ℂ (levelSpace (smoothFormRep e ρ) K χ) = .card (DoubleCosets e.range K) *
  Module.finrank ℂ W := by simp [(freeLevelEquiv _ ρ χ h).finrank_eq]
```
