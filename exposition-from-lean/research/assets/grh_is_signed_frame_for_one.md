---
type: lemma
title: "Finite adelic unitary elements are signed frames for the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_signed_frame_for]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isSignedFrameFor_one"
  module: "Lib.Shimura.IntegralModel.NeatLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/IntegralModel/NeatLevel.lean"
  lines: "229-230"
  statement_hash: "2aed6b4b153c"
  proof_hash: "1af4bbf2f7dc"
---

## Statement

Let $`E`$ be a CM number field with at least two infinite places, a distinguished infinite place $`v_0`$, and, for each infinite place $`w`$, a chosen complex embedding $`\Phi_w`$ inducing $`w`$. Let $`n`$ be a finite index set, possibly empty. Write $`I_R`$ for the $`n\times n`$ identity matrix over $`R`$, and let $`A=\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$, with the involution induced by CM conjugation. For every $`g`$ in the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,n)=\{x\in\mathrm{GL}_n(A):x^*x=I_A\}`$, the underlying invertible matrix $`x`$ of $`g`$ is a [signed frame](../definitions/grh_is_signed_frame_for.md) for $`(I_{\mathbb C},I_E)`$, where $`*`$ denotes conjugate transpose.

Explicitly, there exists a unit $`\varepsilon\in\widehat{\mathbb Z}^{\times}`$ such that

```math
x^*\,\iota_E(I_E)\,x=\iota_f(\varepsilon)I_A,
```

and for every infinite place $`w`$ the complex matrix

```math
\Phi_w(I_E)\begin{cases} I_{\mathbb C},&w=v_0,\\ I_{\mathbb C},&w\ne v_0 \end{cases}
```

is positive definite. Here $`\widehat{\mathbb Z}`$ is the subring of rational finite adeles integral at every finite place, $`\iota_f\colon\mathbb A_{\mathbb Q,f}\to A`$ is the map induced by $`\mathbb Q\hookrightarrow E`$, $`\iota_E\colon E\to A`$ is the canonical diagonal map, and $`\iota_E`$ and $`\Phi_w`$ act entrywise on matrices.

## Proof

Take $`\varepsilon=1`$: then $`\iota_E(I_E)=I_A`$ and $`x^*x=I_A`$ by membership in $`G_f(E,n)`$, which is the frame condition. At every infinite place the matrix to test is $`\Phi_w(I_E)I_{\mathbb C}=I_{\mathbb C}`$, which is positive definite, including for empty $`n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/IntegralModel/NeatLevel.lean#L229-L230)

```lean
lemma isSignedFrameFor_one (g : Gf E n) : IsSignedFrameFor g.1 1 1 :=
  ⟨⟨1, by simpa [U] using g.2⟩, by simpa using .one⟩
```
