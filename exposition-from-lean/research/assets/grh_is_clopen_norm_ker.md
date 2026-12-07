---
type: lemma
title: "The kernel of a character pulled back along the finite idèle norm is clopen"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_step, grh_norm_ker]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsStep.isClopen_normKer"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "154-155"
  statement_hash: "7b6760487343"
  proof_hash: "ed154a47eb23"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`E'`$ be a field equipped with an $`E`$-algebra structure, and let $`\mu\colon (\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a multiplicative homomorphism, where $`\mathbb A_{K,f}`$ denotes the ring of finite adèles of a number field $`K`$. Assume that $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. Explicitly, $`E`$ contains a primitive root of unity of order $`5040`$, and $`E'`$ is a CM number field and a Galois extension of $`E`$ of prime degree. The kernel of $`\mu`$ is open in the finite idèle group of $`E`$, and $`\mu(\iota_E(x))=1`$ for every $`x\in E^\times`$, where $`\iota_E`$ is the diagonal map to the finite idèles. For every $`z\in(\mathbb A_{E,f})^\times`$, one has

```math
\mu(z\bar z)=1\quad\Longleftrightarrow\quad
\exists x\in E^\times\;\exists y\in(\mathbb A_{E',f})^\times,
\quad z=\iota_E(x)N_{E'/E}(y),
```

where $`\bar z`$ is CM conjugation on finite idèles and $`N_{E'/E}\colon(\mathbb A_{E',f})^\times\to(\mathbb A_{E,f})^\times`$ is induced by the finite adèle algebra norm. There also exists $`c\in\mathcal O_{E'}`$ with $`\mathrm{Tr}_{E'/E}(c)=1`$. Then the underlying set of the [kernel](../definitions/grh_norm_ker.md) $`\ker(\mu\circ N_{E'/E})`$ is both open and closed in $`(\mathbb A_{E',f})^\times`$.

## Proof

The norm on finite adeles is continuous and multiplicative, so $`N_{E'/E}`$ is a continuous homomorphism of finite idèle groups, and $`\ker(\mu\circ N_{E'/E})=N_{E'/E}^{-1}(\ker\mu)`$ is an open subgroup because $`\ker\mu`$ is open. An open subgroup of a topological group is also closed, its complement being a union of open cosets.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L154-L155)

```lean
lemma IsStep.isClopen_normKer (hμ : IsStep E' μ) : IsClopen (normKer E' μ).carrier :=
  OpenSubgroup.isClopen ⟨_, hμ.6.preimage_of_continuous⟩
```
