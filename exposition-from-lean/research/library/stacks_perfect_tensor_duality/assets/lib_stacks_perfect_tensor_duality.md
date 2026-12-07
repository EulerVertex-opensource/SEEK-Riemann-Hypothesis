---
type: lemma
title: "Perfect tensor factors commute with the right adjoint of derived pushforward"
status: draft
source:
  kind: paper
  paper_id: stacks_perfect_tensor_duality
  location: "Tag 0A9T, Lemma 48.8.1 (chapter PDF: Lemma 8.1, Section 8), p. 22 (PDF p. 22) (checked 2026-12-01)"
depends_on: []
uses_definitions: ["lib_stacks_perfect_complex", "lib_stacks_duality_tensor_map"]
tags: [batch13_source_registration, coherent_duality, primary_source]
---

## Statement

Let $`f:X\to Y`$ be a morphism of quasi-compact quasi-separated schemes, and $`a`$ the right adjoint of $`Rf_*:D_{\mathrm{qc}}(X)\to D_{\mathrm{qc}}(Y)`$. For $`K,L\in D_{\mathrm{qc}}(Y)`$ with $`K`$ [perfect](../definitions/lib_stacks_perfect_complex.md), the [canonical tensor comparison](../definitions/lib_stacks_duality_tensor_map.md) is an isomorphism:

```math
Lf^*K\otimes^{\mathbf L}_{\mathcal O_X}a(L)\xrightarrow{\sim}a(K\otimes^{\mathbf L}_{\mathcal O_Y}L).
```

In particular $`Lf^*K\otimes^{\mathbf L}a(\mathcal O_Y)\xrightarrow{\sim}a(K)`$.

## Proof

The source applies adjunction and the projection formula using the perfect dual $`K^\vee`$. For $`M\in D_{\mathrm{qc}}(X)`$,

```math
\mathrm{Hom}(Rf_*M,K\otimes^{\mathbf L}L)
\simeq\mathrm{Hom}(Rf_*M\otimes^{\mathbf L}K^\vee,L)
\simeq\mathrm{Hom}(M\otimes^{\mathbf L}Lf^*K^\vee,a(L))
\simeq\mathrm{Hom}(M,Lf^*K\otimes^{\mathbf L}a(L)).
```

Yoneda identifies the canonical comparison as an isomorphism. The perfectness assumption concerns $`K`$, with no perfectness assumption on $`f`$.
