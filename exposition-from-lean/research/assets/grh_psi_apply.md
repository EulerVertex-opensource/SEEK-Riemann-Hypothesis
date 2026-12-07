---
type: lemma
title: "Evaluation of the induced additive character on projected finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_reads_at_2, grh_reads_at_psi, grh_std_lattice_psi0, grh_weil_data, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt.psi_apply"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "74-75"
  statement_hash: "a4ee9ae09373"
  proof_hash: "765ba02ebe22"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md). Let $`S`$ be a set of finite places of $`E`$ and let $`\pi\colon\mathbb A_{E,f}\to F`$ be a unital ring homomorphism, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Suppose that $`\pi`$ [reads the components](../definitions/grh_reads_at_2.md) at $`S`$. Thus $`S`$ is disjoint from its complex conjugate, $`\pi`$ is continuous, and $`\pi(x)`$ belongs to the distinguished subring of $`F`$ if and only if $`e_S x`$ is integral at every finite place. There is also a continuous additive section $`\sigma\colon F\to\mathbb A_{E,f}`$ of $`\pi`$ satisfying $`\sigma(\pi(x))=e_S x`$ for every $`x\in\mathbb A_{E,f}`$. Here $`e_S`$ is the idempotent finite adele with component $`1`$ on $`S`$ and $`0`$ elsewhere. Let $`\psi_\pi\colon F\to\mathbb C`$ be the [additive character induced](../definitions/grh_reads_at_psi.md) by $`\pi`$, obtained by composing the [Weil-data character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$ with the chosen section. Then for every $`z\in\mathbb A_{E,f}`$,
```math
\psi_\pi(\pi(z))=\psi_0(e_S z).
```

## Proof

By definition $`\psi_\pi=\psi_0\circ\sigma`$ for the chosen section $`\sigma`$, and $`\sigma(\pi(z))=e_Sz`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L74-L75)

```lean
lemma ReadsAt.psi_apply (h : ReadsAt S π) z : h.ψ (π z) =
  psi₀ E (idem S * z) := congr(psi₀ E $(by grind))
```
