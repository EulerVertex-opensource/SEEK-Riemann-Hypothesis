---
type: lemma
title: "Archimedean unitarity and finite integrality of the hyperbolic frame and its inverse"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_ortho_integral, grh_hyp_space, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isOrthoIntegral_hypSpace"
  module: "Lib.Weil.MixedModel.HyperbolicSpace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/HyperbolicSpace.lean"
  lines: "38-39"
  statement_hash: "c90bc6ce4c10"
  proof_hash: "79ade3dbe9e3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`p`$ be any finite index set and put $`S=p\sqcup p`$. Let $`x\in\mathrm{GL}_S(\mathbb A_E)`$ be the adelic frame of the [hyperbolic Hermitian space](../definitions/grh_hyp_space.md) $`\mathbb H_p`$, whose Gram matrix is $`\begin{pmatrix}0&I_p\\ I_p&0\end{pmatrix}`$ and whose signs are $`+1`$ on the first copy of $`p`$ and $`-1`$ on the second. Then for each $`M\in\{x,x^{-1}\}`$ and every infinite place $`w`$ of $`E`$, the complex component $`M_w`$ satisfies $`M_w^*M_w=I_S`$, where $`*`$ denotes conjugate transpose. For each of these two matrices and every $`i,k\in S`$, the finite component of $`M_{ik}`$ belongs to $`\widehat{\mathcal O}_E`$, the subring of finite adeles integral at every finite place.

## Proof

At each infinite place the frame component is $`A=\frac1{\sqrt2}\begin{pmatrix}I_p&-I_p\\ I_p&I_p\end{pmatrix}`$, a real orthogonal matrix, so $`A`$ and $`A^{-1}=A^*`$ are unitary. The finite components of the frame and of its inverse are block matrices whose entries are $`0`$, $`\pm1`$ and products of the chosen integral unit $`\varepsilon`$ of norm $`-1`$, the trace-one adele $`\tau_{\mathcal W}`$ and their conjugates; all of these lie in $`\widehat{\mathcal O}_E`$, which conjugation preserves.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/HyperbolicSpace.lean#L38-L39)

```lean
lemma isOrthoIntegral_hypSpace : IsOrthoIntegral (hypSpace E p).x.1 ∧ IsOrthoIntegral (hypSpace E
  p).x⁻¹.1 := by simp [hypSpace, ← map_inv, ite_mem, star_mem_Ô, traceOneAdele_mem]; grind
```
