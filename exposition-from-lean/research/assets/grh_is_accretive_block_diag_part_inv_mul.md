---
type: lemma
title: "Invertibility and accretivity for the sign-block diagonal part"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isAccretive_blockDiagPart_inv_mul"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "225-228"
  statement_hash: "fd2d1e76ada4"
  proof_hash: "d027756bebf6"
---

## Statement

Let $`n`$ be a finite index type, let $`\varepsilon\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ over $`\mathbb C`$ be the sign matrix. Let $`g\in\mathrm{GL}_n(\mathbb C)`$ satisfy $`g^*J_\varepsilon g=J_\varepsilon`$, where $`*`$ denotes conjugate transpose. Let $`B=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ be the block-diagonal part of $`g`$, so $`B_{ij}=g_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and $`B_{ij}=0`$ otherwise. Then $`\det B\ne 0`$ and $`B^{-1}g`$ is accretive, meaning that $`B^{-1}g+(B^{-1}g)^*`$ is positive definite.

## Proof

Since $`J_\varepsilon^*=J_\varepsilon`$ and $`J_\varepsilon^2=I`$, the identity $`g^*J_\varepsilon g=J_\varepsilon`$ gives $`g^{-1}=J_\varepsilon g^*J_\varepsilon`$ by multiplication on the left by $`J_\varepsilon`$ and on the right by $`g^{-1}`$. Thus, with $`A=g^{-1}`$, we have $`A^*=J_\varepsilon gJ_\varepsilon`$. The $`(i,j)`$ entry of $`J_\varepsilon gJ_\varepsilon`$ is $`\varepsilon_i\varepsilon_jg_{ij}`$. The factor $`\varepsilon_i\varepsilon_j`$ equals $`1`$ for equal signs and $`-1`$ for opposite signs, so $`B=\tfrac12(g+J_\varepsilon gJ_\varepsilon)`$, as in the block-diagonal projection by averaging over the sign matrix. Consequently,

```math
H:=g^{-1}B=\tfrac12(I+AA^*).
```

The matrix $`H`$ is Hermitian, and for every nonzero $`v\in\mathbb C^n`$,

```math
v^*Hv=\tfrac12\bigl(\|v\|_2^2+\|A^*v\|_2^2\bigr)>0.
```

In particular, $`H`$ has trivial kernel and is invertible in finite dimension. Since $`B=gH`$ and $`g`$ is invertible, $`\det B\ne0`$. Also $`B^{-1}g=H^{-1}`$. The inverse of $`H`$ is Hermitian because $`(H^{-1})^*=(H^*)^{-1}=H^{-1}`$. For each nonzero $`v`$, set $`w=H^{-1}v`$. Then $`w\ne0`$ and $`v=Hw`$, so

```math
v^*H^{-1}v=(Hw)^*w=w^*Hw>0.
```

Therefore $`H^{-1}+(H^{-1})^*=2H^{-1}`$ is positive definite, giving the asserted accretivity. The argument also covers the empty index type, where the condition on nonzero vectors is vacuous and the unique linear endomorphism is invertible.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L225-L228)

```lean
@[simp] lemma isAccretive_blockDiagPart_inv_mul : (blockDiagPart ε g).det ≠ 0 ∧
  ((blockDiagPart ε g)⁻¹ * g).IsAccretive := (PosDef.isAccretive (by
  simpa [blockDiagPart_eq, isHermitian.eq, congr($(inv_mat g)ᴴ)] using (PosDef.one.add_posSemidef
  g.1.1⁻¹.posSemidef_self_mul_conjTranspose).smul (one_half_pos (α := ℂ)))).det_ne_zero_and_inv_mul
```
