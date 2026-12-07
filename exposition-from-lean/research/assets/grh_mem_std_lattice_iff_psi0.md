---
type: lemma
title: "Self-duality of the standard finite adelic lattice"
status: draft
source:
  kind: note
depends_on: [lib_local_character_annihilator_inverse_different, grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [grh_std_lattice_psi0, grh_weil_data, grh_std_lattice_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "stdLattice.mem_stdLattice_iff_psi₀"
  module: "Lib.Weil.Construction.FiniteVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteVacuum.lean"
  lines: "62-64"
  statement_hash: "47ae00547144"
  proof_hash: "0579860d30ed"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type (a chosen complex embedding inducing each infinite place) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set and $`x\in\mathbb A_{E,f}^{I}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place and $`\widehat{\mathcal O}_E^{\,I}`$ for the [standard lattice](../definitions/grh_std_lattice_2.md). Write $`\overline{u}`$ for the involution on finite adeles induced by CM conjugation. Let $`\psi_0\colon\mathbb A_{E,f}\to\mathbb C`$ be the [additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0(t)=\psi_f(j\alpha\overline{\alpha}\,t)`$, where $`j`$ and $`\alpha`$ come from the Weil datum, $`j`$ is viewed as a finite adele, and $`\psi_f`$ is the standard finite adelic additive character viewed as complex-valued. Then

```math
x\in \widehat{\mathcal O}_E^{\,I}\quad\Longleftrightarrow\quad
\forall y\in \widehat{\mathcal O}_E^{\,I},\quad \psi_0\!\left(\sum_{i\in I}\overline{y_i}\,x_i\right)=1.
```

## Proof

The cited [local annihilator result](../library/tate_fourier_analysis/assets/lib_local_character_annihilator_inverse_different.md) enters through its finite-adelic form for the twisted character, [the annihilator](grh_forall_psi0_mul_eq_one_iff.md) of $`\widehat{\mathcal O}_E`$ under $`\psi_0`$: the twist $`j\alpha\overline\alpha`$ of the Weil datum absorbs the different, so $`\widehat{\mathcal O}_E`$ is its own annihilator. The only remaining difference is the Hermitian pairing $`\sum_i\overline{y_i}x_i`$, which is handled with the fact that CM conjugation preserves $`\widehat{\mathcal O}_E`$ (conjugation preserves integral adeles).

If $`x\in\widehat{\mathcal O}_E^{\,I}`$ and $`y\in\widehat{\mathcal O}_E^{\,I}`$, then $`u=\sum_i\overline{y_i}x_i\in\widehat{\mathcal O}_E`$, and $`\psi_0(u)=\psi_0(1\cdot u)=1`$ by the cited annihilator statement applied to $`z=1`$. Conversely, assume the right-hand side, and fix $`i\in I`$ and $`u\in\widehat{\mathcal O}_E`$. Let $`y`$ have $`i`$th coordinate $`\overline u\in\widehat{\mathcal O}_E`$ and all other coordinates $`0`$; then $`y\in\widehat{\mathcal O}_E^{\,I}`$ and $`\sum_k\overline{y_k}x_k=ux_i`$, so $`\psi_0(x_iu)=1`$. As $`u`$ was arbitrary, the cited annihilator statement gives $`x_i\in\widehat{\mathcal O}_E`$. Hence $`x\in\widehat{\mathcal O}_E^{\,I}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteVacuum.lean#L62-L64)

```lean
lemma mem_stdLattice_iff_psi₀ : x ∈ stdLattice .. ↔ ∀ y ∈ stdLattice .., psi₀ E (star y ⬝ᵥ x) = 1 :=
  ⟨by grind [psi₀_eq_one_of_mem, dot_mem], fun h i ↦ (forall_psi₀_mul_eq_one_iff _).1 fun _ k ↦ by
    simpa [mul_comm] using h _ (smul_mem_stdLattice (star_mem_Ô k) (single_mem_intVectors i))⟩
```
