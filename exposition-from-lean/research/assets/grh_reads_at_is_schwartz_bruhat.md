---
type: lemma
title: "Schwartz–Bruhat pullback along a map that reads the components at A"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_reads_at_2, grh_is_schwartz_bruhat_2, grh_mat_to_vec, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt.isSchwartzBruhat"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "42-45"
  statement_hash: "d6560a5d3bfa"
  proof_hash: "d67dd13caa9b"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and write $`\mathbb A_{E,f}`$ for its finite adele ring. Let $`n`$ and $`n'`$ be arbitrary index sets, and let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`O`$. Fix a set $`A`$ of finite places of $`E`$, a function $`\varphi:\mathrm{Mat}_{n'\times n}(F)\to\mathbb C`$, a ring homomorphism $`\pi:\mathbb A_{E,f}\to F`$, and a subset $`U\subseteq\mathrm{Mat}_{n'\times n}(F)`$. Let $`e_A`$ be the finite adele with component $`1`$ at each place in $`A`$ and $`0`$ elsewhere.

Assume that $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`A`$. This means that $`A`$ is disjoint from its complex conjugate, that $`\pi(a)\in O`$ if and only if $`e_Aa`$ is integral at every finite place for every $`a\in\mathbb A_{E,f}`$, and that $`\pi`$ is continuous and admits a continuous additive section $`\sigma:F\to\mathbb A_{E,f}`$ satisfying $`\pi(\sigma(y))=y`$ for every $`y\in F`$ and $`\sigma(\pi(a))=e_Aa`$ for every $`a\in\mathbb A_{E,f}`$. Assume also that $`\varphi`$ lies in the Schwartz–Bruhat submodule $`\mathcal S(U)`$: $`\varphi`$ is locally constant, the closure of its nonzero locus is compact, and its nonzero locus is contained in $`U`$.

Then the function on $`(\mathbb A_{E,f})^{n'\times n}`$ given by

```math
\Psi(x)=\varphi\bigl((\pi(x(i,j)))_{i\in n',\,j\in n}\bigr)
```

is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`A`$. Explicitly, $`\Psi(e_Ax)=\Psi(x)`$ for every $`x`$, where multiplication by $`e_A`$ is coordinatewise, $`\Psi`$ is locally constant, and there is a compact set $`C\subseteq(\mathbb A_{E,f})^{n'\times n}`$ such that $`e_Ax\in C`$ whenever $`\Psi(x)\ne0`$. The matrix and function spaces carry their product topologies.

## Proof

Let $`P`$ apply $`\pi`$ entrywise and $`Q`$ apply the section $`\sigma`$ entrywise; both are continuous for the product topologies. Then $`\Psi=\varphi\circ P`$ is locally constant, $`\Psi(e_Ax)=\Psi(x)`$ because $`\pi(e_Aa)=\pi(\sigma(\pi(a)))=\pi(a)`$, and if $`\Psi(x)\neq0`$ then $`e_Ax=Q(P(x))`$ lies in the compact set $`C=Q(K)`$, where $`K`$ is the closure of the nonzero locus of $`\varphi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ThetaIntegralLaws.lean#L42-L45)

```lean
lemma ReadsAt.isSchwartzBruhat : ReadsAt A π → φ ∈ schwartzBruhat U →
  IsSchwartzBruhat A (φ <| vecToMat · |>.map π) | ⟨_, _, _, σ, _, k, h⟩, hφ => ⟨by
  simp [vecToMat, Matrix.map, ← h, k], hφ.1.comp_continuous (by continuity), (σ ∘ matToVec ·) '' _,
  hφ.2.1.image (by fun_prop [matToVec]), fun _ ↦ (⟨_, subset_closure ·, funext (by tauto)⟩)⟩
```
