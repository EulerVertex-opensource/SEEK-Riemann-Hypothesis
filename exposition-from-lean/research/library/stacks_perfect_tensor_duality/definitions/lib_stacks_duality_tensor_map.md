---
type: definition
title: "Definition (right-adjoint tensor comparison)"
status: draft
source:
  kind: paper
  paper_id: stacks_perfect_tensor_duality
  location: "Section 48.8 (tag 0B6N), paragraph before Lemma 48.8.1; Equation (48.8.0.1) (tag 0A9S); pp. 21-22 (PDF pp. 21-22) (checked 2026-12-01)"
depends_on: []
tags: [batch13_source_registration, coherent_duality, primary_source]
---

## Statement

Let $`f:X\to Y`$ be a morphism of quasi-compact quasi-separated schemes. Let $`D_{\mathrm{qc}}(Y)`$ denote the derived category of $`\mathcal O_Y`$-modules with quasi-coherent cohomology, and let $`a:D_{\mathrm{qc}}(Y)\to D_{\mathrm{qc}}(X)`$ be the right adjoint of $`Rf_*`$. Write $`\epsilon:Rf_*a\to\mathrm{id}`$ for its counit. For $`K,L\in D_{\mathrm{qc}}(Y)`$ the canonical tensor comparison

```math
\chi_f(K,L):Lf^*K\otimes^{\mathbf L}_{\mathcal O_X}a(L)\longrightarrow a(K\otimes^{\mathbf L}_{\mathcal O_Y}L)
```

is adjoint to the composite of the projection isomorphism and $`\mathrm{id}_K\otimes\epsilon_L`$:

```math
Rf_*(Lf^*K\otimes^{\mathbf L}a(L))\simeq K\otimes^{\mathbf L}Rf_*a(L)\longrightarrow K\otimes^{\mathbf L}L.
```

Taking $`L=\mathcal O_Y`$ gives (48.8.0.1).
