---
type: lemma
title: "The last Heisenberg measure can be convolved on the left"
status: draft
source:
  kind: note
depends_on: [grh_ae_mem_floor_unipotent, grh_asc_conv_heisenberg_measure_dirac_comm, grh_mconv_comm_of_ae, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_asc_conv, grh_heisenberg_measure, grh_place_2, grh_split_gram, grh_heisenberg_elem, grh_floor_of, grh_floor_unipotent]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ascConv_heisenbergMeasure_succ"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "451-453"
  statement_hash: "6217edc4b43c"
  proof_hash: "6bd5af105d0d"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$ for those choices. Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, where $`z`$ is a new index. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the two outer blocks of size $`\rho`$, with all remaining blocks zero. Write $`U(J_T)=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$ on this full index set, where $`g^*`$ denotes conjugate transpose.

Assume that $`J_T`$ is Hermitian and invertible. Fix $`j\in\mathbb N`$. For each $`\ell\in\mathbb N`$, write $`\eta_\ell`$ for the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at index $`\ell`$, a measure on $`U(J_T)`$. For $`\ell<\rho`$ this is the pushforward of the product of the coordinate volume on $`V_{\ell+1}`$ and $`\mathrm{vol}_{A^-}`$ under the [Heisenberg element](../definitions/grh_heisenberg_elem.md) map $`\nu_\ell`$ at index $`\ell`$. Here $`V_{\ell+1}`$ is the coordinate module on basis indices of [floor](../definitions/grh_floor_of.md) at least $`\ell+1`$, and $`\mathrm{vol}_{A^-}`$ is the measure on the skew-adjoint elements of $`A`$ supplied by $`P`$. For $`\ell\ge\rho`$, $`\eta_\ell=\delta_1`$. Define the [ascending convolutions](../definitions/grh_asc_conv.md) $`C_\ell=\eta_0\ast_m\cdots\ast_m\eta_{\ell-1}`$ by $`C_0=\delta_1`$ and $`C_{\ell+1}=C_\ell*\eta_\ell`$, using measure convolution on $`U(J_T)`$. Then, as measures on $`U(J_T)`$,

```math
C_{j+1}=\eta_j*C_j.
```

## Proof

The given place and the Hermitian invertible $`J_T`$ meet the hypotheses of [part 3 on Heisenberg measures](grh_big_cell_measurable_and_conv_sfinite.md). For $`\ell<\rho`$, the Haar measures on $`A`$ and $`A^-`$ are $`\sigma`$-finite by compact exhaustion. Indeed, the place makes $`A`$ locally compact and second countable, and $`A^-`$ is closed by continuity of the involution and negation, so it has the same two properties. The finite product of the coordinate Haar measures and the skew Haar measure is therefore $`\sigma`$-finite. Pushing forward its finite summands under the Heisenberg map, which is continuous by [part 5](grh_big_cell_measurable_and_conv_sfinite.md), shows that $`\eta_\ell`$ is s-finite. For $`\ell\ge\rho`$, $`\eta_\ell`$ is a finite Dirac measure.

Apply [part 7 on ascending convolutions](grh_big_cell_measurable_and_conv_sfinite.md) to the resulting s-finite family $`(\eta_\ell)`$. The initial measure $`C_0=\delta_1`$ is finite. At each successor step the product of the two s-finite factors is the countable sum of the products of their finite summands, whose pushforwards under multiplication give the s-finite convolution. Thus $`C_j`$ is s-finite.

For this same place and split Gram matrix, [almost-everywhere floor membership](grh_ae_mem_floor_unipotent.md) puts $`s`$ in the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_j`$ for $`\eta_j`$-almost every $`s`$. This subgroup lies in $`H_j`$, the subgroup fixing all basis vectors of floor less than $`j`$. The [Dirac commutation lemma](grh_asc_conv_heisenberg_measure_dirac_comm.md) applies to each such $`s\in H_j`$ and gives $`\delta_s*C_j=C_j*\delta_s`$.

The [almost-everywhere convolution commutation lemma](grh_mconv_comm_of_ae.md) now applies on $`U(J_T)`$ with its Borel measurable structure, with $`\eta_j`$ and $`C_j`$ both s-finite and the Dirac equality holding for $`\eta_j`$-almost every $`s`$. It gives $`\eta_j*C_j=C_j*\eta_j=C_{j+1}`$, where the last equality is the defining recursion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L451-L453)

```lean
lemma ascConv_heisenbergMeasure_succ : (ascConv heisenbergMeasure (j + 1) : Measure T.G) =
  heisenbergMeasure j ∗ₘ ascConv heisenbergMeasure j :=
  (mconv_comm_of_ae (ae_mem_floorUnipotent.mono (ascConv_heisenbergMeasure_dirac_comm · ·.1))).symm
```
