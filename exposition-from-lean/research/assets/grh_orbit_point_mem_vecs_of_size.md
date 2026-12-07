---
type: lemma
title: "Size bound for an orbit point under a near-box condition"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply_bessel_frame]
uses_definitions: [grh_is_near, grh_orbit_point, grh_place_2, grh_split_gram, grh_level_2, grh_bessel_frame, grh_floor_of, grh_vecs_of_size, grh_gauge, grh_size_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.orbitPoint_mem_vecsOfSize"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "196-199"
  statement_hash: "967bae459827"
  proof_hash: "079b5f99105f"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for the unitary group of $`J_T`$. For $`m,i\in\mathbb N`$, let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) and $`\Gamma`$ a gauge of $`F`$. Write $`B_j`$ for the size sets of $`\Gamma`$ and let $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$ be the Bessel frame, viewed as coordinate vectors in the split basis.

Let $`b\in\{0,\ldots,\varrho\}`$ and $`g,\sigma\in G`$. Assume $`\sigma\in H_b`$, where $`H_b`$ is the floor subgroup fixing the basis below floor $`b`$, and assume every matrix entry of $`g`$ belongs to $`B_i`$. If $`\sigma g`$ is near at $`b+1`$ for $`F`$, meaning that there exists $`\xi\in Q_{b+1}`$, the subgroup unitriangular on the first $`b+1`$ frame vectors, with $`\xi\sigma g\in B_{\mathrm{box}}`$, the box of $`F`$, then every coordinate of $`\sigma^{-1}f_{b+1}`$ belongs to $`B_{i+6}`$.

## Proof

Choose a witness $`\xi\in Q_{b+1}`$ and set $`x=\xi\sigma g\in B_{\mathrm{box}}`$. By the box condition of the [gauge](../definitions/grh_gauge.md), every entry of $`x`$ lies in $`B_1`$. Since $`x^*J_Tx=J_T`$ and $`J_T`$ is invertible, $`x^{-1}=J_T^{-1}(x^*J_T)`$. The [size axioms](../definitions/grh_size_2.md) put every entry of $`J_T`$ and $`J_T^{-1}`$ in $`B_1`$. They also put every entry of the conjugate transpose $`x^*`$ in $`B_1`$ by stability under involution. For matrices of sizes $`p`$ and $`q`$, each entry of their product is a sum of $`r`$ terms in $`B_{p+q}`$, where $`r`$ is the number of split-basis indices. The sum axiom allows up to $`r+1`$ terms, so each entry lies in $`B_{p+q+1}`$. Thus $`x^*J_T`$ has size $`1+1+1=3`$, and $`x^{-1}`$ has size $`1+3+1=5`$. Since $`g`$ has size $`i`$, every entry of $`gx^{-1}`$ lies in $`B_{i+5+1}=B_{i+6}`$. In $`G`$ we have

```math
gx^{-1}=g(\xi\sigma g)^{-1}=gg^{-1}\sigma^{-1}\xi^{-1}=\sigma^{-1}\xi^{-1}.
```

Let $`c=f_{\mathfrak s}(b)`$ be the basis index of $`f_{b+1}`$ given by the [Bessel frame](../definitions/grh_bessel_frame.md). Since $`f_{b+1}`$ is the coordinate vector with a single $`1`$ at $`c`$, the $`k`$-th coordinate of $`\sigma^{-1}f_{b+1}`$ is the matrix entry $`(\sigma^{-1})_{kc}`$. The subgroup inverse property gives $`\sigma^{-1}\in H_b`$ and $`\xi^{-1}\in Q_{b+1}`$. Apply [the coordinates of a Bessel frame vector under the floor subgroup](grh_floor_group_apply_bessel_frame.md) to these two elements. If $`\mathrm{fl}(k)< b`$, it gives $`(\sigma^{-1})_{kc}=0`$, which lies in $`B_{i+6}`$ since $`0\in B_{i+6}`$. If $`\mathrm{fl}(k)\ge b`$, it gives $`(\sigma^{-1})_{kc}=(\sigma^{-1}\xi^{-1})_{kc}=(gx^{-1})_{kc}`$, which lies in $`B_{i+6}`$ by the product bound. Here $`\mathrm{fl}`$ is the [floor of a basis index](../definitions/grh_floor_of.md). This holds for every split-basis index $`k`$, so $`\sigma^{-1}f_{b+1}\in B_{i+6}^I`$, the set of [vectors of size](../definitions/grh_vecs_of_size.md) $`i+6`$ on the split index set $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L196-L199)

```lean
/-- In a gauge, let b ≤ ϱ, σ lie in H_b and g have entries of size i. If σg is near at b+1, then
the vector σ⁻¹f_{b+1} has size i+6. -/
lemma orbitPoint_mem_vecsOfSize (hσ : σ ∈ GT b) (hg : Γ.HasMatSize i g.1.1) :
    F.IsNear (b + 1) (σ * g) → orbitPoint b σ ∈ Γ.vecsOfSize (i + 6) := fun ⟨ξ, a, c⟩ k ↦ by
  simpa [orbitPoint, by simpa using floorGroup_apply_besselFrame (inv_mem hσ) (inv_mem a) k] using
    fun _ ↦ hg.mul (Γ.hasMatSize_box c).inv ..
```
