---
type: lemma
title: "Injectivity of the free-entry coordinates on the Bessel unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_bessel_u, grh_mem_bessel_u0_iff_apply]
uses_definitions: [grh_middle_gram, grh_free_entries, grh_is_free_entry, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "injective_freeEntries_besselU"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "151-157"
  statement_hash: "ad239b9fae88"
  proof_hash: "206ceae44593"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be any shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`A=\{0,\ldots,\rho-1\}`$, and write the basis index set as the disjoint union of the indices $`e_a`$ for $`a\in A`$, the middle indices $`x_k`$ for $`k\in\kappa`$ together with $`z`$, and the indices $`e_a^*`$ for $`a\in A`$. Let $`G_1`$ be the complex unitary group for the Hermitian form that pairs $`e_a`$ with $`e_b^*`$ by $`\delta_{ab}`$, has Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$ on the middle block, and has all other pairings zero apart from the Hermitian transposes of the stated pairings. Give $`e_a`$ level $`a`$, each middle index level $`\rho`$, and $`e_a^*`$ level $`2\rho-a`$; this is the [level function](../definitions/grh_fi_level.md) $`\mathrm{lev}`$. Let $`\mathsf U\le G_1`$ consist of the matrices $`u`$ with $`u_{ij}=\delta_{ij}`$ whenever the level of $`j`$ is at most the level of $`i`$.

Let $`P`$ be the set of pairs $`(a,j)`$ with $`a\in A`$ for which $`j`$ is a middle index or $`j=e_b`$ or $`e_b^*`$ with $`a< b`$. Then the following map is injective.
```math
\mathsf U\longrightarrow \mathbb C^P\times\mathbb R^A,\qquad u\longmapsto \left((u_{e_a,j})_{(a,j)\in P},\ (\mathrm{Im}u_{e_a,e_a^*})_{a\in A}\right).
```

## Proof

Write $`u\in\mathsf U`$ in block form for the decomposition into first, middle and last blocks: the diagonal blocks are $`A`$, $`I`$, $`A'`$ with $`A`$ upper unitriangular, and the blocks above the diagonal are $`B`$ (first to middle), $`C`$ (first to last) and $`E`$ (middle to last). With $`D=\mathrm{diag}(I_\kappa,-1)`$, unitarity for the given form gives $`A'=(A^{\mathrm H})^{-1}`$, $`E=-DB^{\mathrm H}(A^{\mathrm H})^{-1}`$ and $`X+X^{\mathrm H}=-E^{\mathrm H}DE`$ for $`X=A^{-1}C`$, so $`u`$ is determined by $`A`$, $`B`$ and the anti-Hermitian part $`S`$ of $`X`$. The entries of $`A`$ and $`B`$ are among the coordinates, and the coordinates $`C_{ab}`$ ($`a< b`$) and $`\mathrm{Im}C_{aa}`$ then determine $`(AS)_{ab}`$ ($`a< b`$) and $`\mathrm{Im}(AS)_{aa}`$, from which $`S`$ is recovered row by row starting from the last row, because $`A`$ is upper unitriangular and $`S`$ is anti-Hermitian.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/RealMeasures.lean#L151-L157)

```lean
/-- The free-entry coordinates for `IsFreeEntry` are injective on the unipotent group U
(`besselU`) of G₁. -/
lemma injective_freeEntries_besselU : Injective fun u : (𝔰.middleGram 1).besselU ↦
  freeEntries IsFreeEntry u.1.1.1 := fun u v h ↦ by
  have ⟨T, _, t⟩ := exists_measurePreserving_freeEntries (p :=
    IsFreeEntry) mem_besselU (by simp; lia) v⁻¹.2; apply_fun T at h
  simp_all [← t]; simpa [mul_inv_eq_one] using
    @besselHaar₀_spec.1 ⟨_, mem_besselU0_iff_apply.2 fun i j c ↦ by_cases
    (mem_besselU.1 (u * v⁻¹).2 i j) (by revert i j; simp_all; lia)⟩ 1 (by aesop)
```
