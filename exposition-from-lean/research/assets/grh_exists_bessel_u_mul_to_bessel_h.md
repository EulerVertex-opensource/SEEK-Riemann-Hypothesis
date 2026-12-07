---
type: lemma
title: "Factorization through the middle unitary-group embedding"
status: draft
source:
  kind: note
depends_on: [grh_exists_to_bessel_h_eq, grh_mem_bessel_s, grh_mem_floor_group]
uses_definitions: [grh_trace_one_2, grh_to_bessel_h, grh_middle_gram, grh_split_gram, grh_bessel_u, grh_is_herm_unit]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "exists_besselU_mul_toBesselH"
  module: "Lib.Adelic.Poincare.MiddleGroupEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/MiddleGroupEmbedding.lean"
  lines: "32-34"
  statement_hash: "4203bdb8db6c"
  proof_hash: "120e03e56792"
---

## Statement

Let $`A`$ be a commutative star ring, that is, a commutative ring with a ring involution $`a\mapsto a^\star`$, equipped with an element $`\tau\in A`$ satisfying $`\tau+\tau^\star=1`$. Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index type $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`N\in A`$, put $`T=T_{\mathrm{mid}}(N)`$, the middle Gram matrix for $`\mathfrak{s}`$, and assume that $`J_T=J_{\mathrm{Fin}\varrho,T}`$, the full Gram matrix $`J_N`$ of the preceding definition, is Hermitian and invertible.

Write $`G=U(J_T)`$ for the ambient unitary group and $`S=\mathsf S`$ and $`U_B=\mathsf{U}`$ for its specified Bessel subgroups. Let $`U(I_\kappa)`$ denote the group of invertible $`\kappa\times\kappa`$ matrices $`g`$ over $`A`$ satisfying $`g^{\mathrm H}g=I_\kappa`$, and let

```math
\iota:U(I_\kappa)\longrightarrow G
```

be the block embedding acting by $`g`$ on $`X_0`$ and fixing the other basis vectors. For every $`s\in G`$, if $`s\in S`$ and $`N`$ is a unit of $`A`$, then there exists $`u\in G`$ with $`u\in U_B`$, and there exists $`g\in U(I_\kappa)`$, such that

```math
s=u\,\iota(g).
```

## Proof

Fix $`s\in G`$ with $`s\in S`$, and suppose that $`N`$ is a unit. Set $`F=\mathrm{Fin}\varrho`$ and use the full basis in the order $`F,\kappa,\{z\},F`$. The middle block of $`J_T`$ is $`T`$, and the middle block of $`J_N`$ in [Definition A.156](../definitions/grh_to_bessel_h.md) is $`T_N=\mathrm{diag}(I_\kappa,-N)`$. Comparing middle blocks in the assumed equality $`J_T=J_N`$ gives $`T=T_N`$.

Since $`\star`$ is a ring involution, $`\tau+\tau^\star=1`$ makes $`\tau`$ a trace-one element ([Definition A.71](../definitions/grh_trace_one_2.md)). Apply the Bessel subgroup product decomposition with $`S=\mathsf S=Q_{\varrho+1}`$ and with $`J_T`$ Hermitian and invertible. It gives $`u,h\in G`$ such that

```math
u\in U_B,\qquad h\in H_{\varrho+1},\qquad s=uh.
```

The unipotent factor belongs to $`U_B`$ because the decomposition uses the same level-block subgroup $`\mathsf U`$.

By the floor subgroup criterion, $`h_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)<\varrho+1`$. These columns are precisely those of the two outer blocks and the $`z`$ column, including when both outer blocks are empty. Since $`T=T_N`$, these are the identity columns required by the image lemma in the same ambient group. As $`N`$ is a unit, that lemma gives $`g\in U(I_\kappa)`$ such that $`h=\iota_{\mathfrak{s},N}(g)`$. In the chosen basis, the block formula in [Definition A.156](../definitions/grh_to_bessel_h.md) gives

```math
\iota_{\mathfrak{s},N}(g)=\iota(g)=\mathrm{diag}(I_F,g,1,I_F).
```

Thus $`s=uh=u\,\iota(g)`$ with $`u\in U_B`$, as required.

The proof uses the following knowledge-base entries.
- [Split Gram matrix with a prescribed middle block](../definitions/grh_split_gram.md)
- [Bessel subgroup S equals U·H](grh_mem_bessel_s.md)
- [Block unitriangular subgroup of the split unitary group](../definitions/grh_bessel_u.md)
- [Entrywise criterion for membership in the floor subgroup](grh_mem_floor_group.md)
- Every element of $`H_{\varrho+1}`$ lies in the image of the block embedding when $`N`$ is a unit [↗](grh_exists_to_bessel_h_eq.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/MiddleGroupEmbedding.lean#L32-L34)

```lean
lemma exists_besselU_mul_toBesselH [TraceOne A] [IsHermUnit (𝔰.middleGram N).splitGram] {s} (h :
  s ∈ besselS) (hN : IsUnit N := by simp) :
  ∃ u ∈ besselU, ∃ g, s = u * toBesselH 𝔰 N g := by grind [mem_besselS, exists_toBesselH_eq]
```
