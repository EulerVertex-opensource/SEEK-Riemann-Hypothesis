---
type: lemma
title: "Measurable factorization through an orbit point"
status: draft
source:
  kind: note
depends_on: [grh_inv_mul_mem_of_orbit_point_eq, grh_measurable_set_floor_group, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_orbit_point, grh_place_2, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_factor_orbitPoint"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "434-440"
  statement_hash: "9916b087ddb9"
  proof_hash: "fd57b2d85a65"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\dots,\varrho-1\}\sqcup M\sqcup\{0,\dots,\varrho-1\}`$. Let $`T`$ be an $`M\times M`$ matrix over $`A`$ and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), with middle block $`T`$, identity blocks pairing the first and last blocks, and zero blocks elsewhere. Write $`G=U(J_T)=\{g\in\mathrm{GL}_I(A)\mid g^*J_Tg=J_T\}`$, with the inherited measurable structure, and give $`A^I`$ the product measurable structure.

Let $`b\in\{0,\dots,\varrho\}`$. Let $`H=H_b`$ and $`N=Q_{b+1}\cap H`$. Here $`H_l`$ consists of the matrices in $`G`$ whose entries agree with the identity in every column $`j`$ with $`\mathrm{fl}(j)< l`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). The subgroup $`Q_l`$ consists of the matrices in $`G`$ whose entries agree with the identity at every pair $`(i,j)`$ satisfying $`\lambda(j)\leq\lambda(i)`$ and either $`\max(\mathrm{fl}(j),\lambda(j))< l`$ or $`\varrho+1< l`$. The floor is $`a`$ on each outer-block index numbered $`a\in\{0,\dots,\varrho-1\}`$, $`\varrho`$ at $`z`$, and $`\varrho+1`$ on $`\kappa`$. The level $`\lambda`$ is $`a`$ on the first block, $`\varrho`$ on the middle block, and $`2\varrho-a`$ on the last block. Let $`f_b`$ be the $`(b+1)`$st standard basis vector in the frame $`(e_1,\ldots,e_\varrho,z)`$ and set $`p_b(g)=g^{-1}f_b`$, the [moved frame vector](../definitions/grh_orbit_point.md).

Let $`Z`$ be a nonempty standard Borel space. If $`\Phi\colon G\to Z`$ is measurable and $`\Phi(\gamma g)=\Phi(g)`$ for every $`\gamma\in N`$ and every $`g\in G`$, then there exists a measurable map $`a\colon A^I\to Z`$ such that
```math
\Phi(\sigma)=a(p_b(\sigma))\qquad\text{for every }\sigma\in G\text{ with }\sigma\in H.
```

## Proof

The place structure makes $`A`$ a Polish topological ring with continuous involution and Borel measurable structure. Give $`\mathrm{GL}_I(A)`$ the topology of the closed space of pairs $`(g,h)`$ of matrices satisfying $`gh=hg=1`$ in the product of two Polish matrix spaces. The first projection is continuous and injective by uniqueness of the inverse, so Lusin–Souslin identifies the Borel structure on this pair space with the measurable structure inherited from the matrix space. The equation $`g^*J_Tg=J_T`$ cuts out a closed subspace of the pair space by continuity of the matrix operations. Thus $`G`$ is Polish with the stated inherited Borel structure, including when $`T`$ is singular. The [measurability of the floor subgroup](grh_measurable_set_floor_group.md) applies to this place and Gram matrix at $`l=b`$, so $`H`$ is a Borel subspace of $`G`$ and hence standard Borel. Part 2 of [measurable parameter integrals and continuous Bruhat maps](grh_big_cell_measurable_and_conv_sfinite.md) applies to this place, shape, and frame index. In the pair topology the continuous orbit map is $`(g,h)\mapsto h f_b`$. Its restriction $`p=p_b|_H`$ is Borel because the product measurable structure on $`A^I`$ is the Borel structure of the finite Polish product.

If $`\sigma,\tau\in H`$ and $`p(\sigma)=p(\tau)`$, then $`\sigma^{-1},\tau^{-1}\in H`$ since $`H`$ is a subgroup. Applying the [criterion for equal orbit points of inverses](grh_inv_mul_mem_of_orbit_point_eq.md) to these two inverses gives $`\sigma\tau^{-1}\in N`$. Left $`N`$-invariance, applied at $`\tau`$, gives $`\Phi(\sigma)=\Phi(\tau)`$. Thus $`\Phi|_H`$ induces a function $`c`$ on $`p(H)`$ with $`\Phi|_H=c\circ p`$.

Give $`p(H)`$ the trace Borel structure. For any Borel set $`E`$ in $`Z`$, the two Borel sets $`(\Phi|_H)^{-1}(E)`$ and its complement in $`H`$ have disjoint analytic images under $`p`$, by constancy on fibres. A Borel separator in $`A^I`$ intersects $`p(H)`$ in $`c^{-1}(E)`$, so $`c`$ is measurable. The measurable factorization lemma applied to the inclusion $`p(H)\hookrightarrow A^I`$ and the measurable map $`c`$ into the nonempty standard Borel space $`Z`$ yields a measurable extension $`a`$ to $`A^I`$. Then $`\Phi|_H=a\circ p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L434-L440)

```lean
lemma exists_factor_orbitPoint [StandardBorelSpace Z] [Nonempty Z] {Φ : T.G → Z} (hF : Measurable Φ)
    (hi : (unitriGroup (b + 1) ⊓ GT b).FixesLeft Φ) : ∃ A, Measurable A ∧ ∀ σ ∈ GT b, Φ σ =
  A (orbitPoint b σ) := have := (measurableSet_floorGroup (l := b)).standardBorel
  ((factorsThrough_iff (Φ ∘ (·.1) : GT b → _)).1 fun σ τ h ↦ by simpa using
    (hi _ (inv_mul_mem_of_orbitPoint_eq σ⁻¹.2
    τ⁻¹.2 h) τ)).elim fun _ f ↦ ((Measurable.measurable_comp_iff_restrict (by fun_prop)).1 (f ▸
    hF.comp (by fun_prop))).exists_eq_measurable_comp.imp (by aesop (add simp funext_iff))
```
