---
type: lemma
title: "Every element of the Bessel subgroup H is in the image of the embedding of U(1_κ) when N is a unit"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply]
uses_definitions: [grh_to_bessel_h, grh_u_of, grh_middle_gram, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_toBesselH_eq"
  module: "Lib.Adelic.Poincare.MiddleGroupEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/MiddleGroupEmbedding.lean"
  lines: "26-30"
  statement_hash: "5241a14aaa38"
  proof_hash: "14ad14210a99"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto x^*`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\kappa`$ finite, and let $`N\in A`$. Let $`T_N`$ be the [middle Gram matrix](../definitions/grh_middle_gram.md), the block-diagonal matrix on $`\kappa\sqcup\{z\}`$ equal to $`1`$ on $`X_0`$ (indexed by $`\kappa`$) and $`-N`$ at $`z`$. Let $`J=J_{T_N}`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on the index set $`\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$ (hyperbolic pairing of $`e_a`$ with $`e^*_a`$, $`T_N`$ in the middle). Let $`G=U(J)=\{g\in\mathrm{GL}(A) : g^{\mathrm H}Jg=J\}`$. Let $`\mathsf H=H_{\varrho+1}\le G`$ be the Bessel middle subgroup, the set of $`g\in G`$ with $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)<\varrho+1`$, that is, whenever $`j`$ is an $`e_a`$, $`e^*_a`$ or $`z`$ index. Here the [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ is $`a`$ on $`e_{a+1}`$ and $`e^*_{a+1}`$, $`\varrho`$ on $`z`$, and $`\varrho+1`$ on the indices of $`X_0`$. Let $`\iota_{\mathfrak s,N}\colon U(1_\kappa)\to G`$ be the [block embedding](../definitions/grh_to_bessel_h.md), the group homomorphism sending a matrix $`M`$ with $`M^{\mathrm H}M=1`$ to the block matrix acting as $`M`$ on $`X_0`$ and as the identity on all other basis indices. If $`h\in G`$ lies in $`\mathsf H`$ and $`N`$ is a unit in $`A`$, then there exists $`u\in U(1_\kappa)`$ with $`h=\iota_{\mathfrak s,N}(u)`$.

## Proof

An element $`h\in\mathsf H`$ has identity columns at the $`e_a`$, $`e^*_a`$ and $`z`$ indices, and unitarity forces its rows at the $`e_a`$ and $`e^*_a`$ indices to be identity rows, since $`\langle he_b,hx\rangle_J=\langle e_b,x\rangle_J`$ and $`J`$ pairs $`e_b`$ with $`e^*_b`$. For $`j\in\kappa`$, the $`(z,j)`$ entry of $`h^{\mathrm H}Jh=J`$ reads $`-Nh_{zj}=0`$, so $`h_{zj}=0`$ because $`N`$ is a unit. Then the $`\kappa\times\kappa`$ block $`M`$ of $`h`$ satisfies $`M^{\mathrm H}M=1`$, and $`h=\iota_{\mathfrak s,N}(M)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/MiddleGroupEmbedding.lean#L26-L30)

```lean
lemma exists_toBesselH_eq {h} (hh : h ∈ besselH) (hN : IsUnit N := by simp) : ∃ u, h =
  toBesselH 𝔰 N u := by
  cases by simpa [floorGroup_apply hh, mem_U, middleGram, hN.mul_right_eq_zero] using h.2
  use U.of (by simp)
    (h.1.1.submatrix 𝔰.indexX₀ 𝔰.indexX₀) ?_ <;> ext : 2 <;> simp [floorGroup_apply hh] <;> aesop
```
