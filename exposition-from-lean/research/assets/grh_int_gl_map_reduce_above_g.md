---
type: lemma
title: "Reduction of conjugated integral stabilizer elements as inverse adjoints"
status: draft
source:
  kind: note
depends_on: [grh_map_split_gram_lat_middle, grh_transpose_split_gram, grh_is_unimodular_lat_middle]
uses_definitions: [grh_reduce_above_g, grh_id_or_inv_adjoint, grh_cm_type_2, grh_bessel_index, grh_lat_middle, grh_split_gram, grh_filling_reduction, grh_int_gl_map, grh_lat_stabilizer, grh_reduce_at_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.intGL_map_reduceAboveG"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "130-136"
  statement_hash: "54998a39bf12"
  proof_hash: "a3046b09340b"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), let $`\mathfrak s`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Put $`n=I_{\mathrm{Bessel}}`$, the [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$, and $`O=\widehat{\mathcal O}_E`$, the ring of integral finite adeles. For $`i\in\{0,1\}`$, write $`\mathcal P_i`$ for the set of places chosen by the [filling datum](../definitions/grh_filling_2.md) $`S`$ above its $`i`$th level prime. For every $`k\in K^{\mathrm{lat}}`$, the lattice stabilizer, every $`i\in\{0,1\}`$, every $`w\in\mathcal P_i`$, and every Boolean $`b`$, the following identity holds in $`\mathrm{GL}_n(k_w)`$, where $`k_w`$ is the residue field at $`w`$.

Write $`\mathrm{red}_w:O\to k_w`$ for the reduction modulo $`w`$, $`M\in\mathrm{GL}_n(O)`$ for the integral representative of $`k`$, and
```math
s=\mathrm{red}(k)_{i,w}=\mathrm{red}_w(M),\qquad J_w=J_{T^{\mathrm{lat}}_{S,k_w}}.
```
Here $`\mathrm{red}`$ is the reduction homomorphism of $`S`$, $`T^{\mathrm{lat}}_{S,k_w}`$ is the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) over $`k_w`$, and $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$. Ring homomorphisms act entrywise on matrices. Define $`c_{\mathrm{false}}(a)=a`$ and $`c_{\mathrm{true}}(a)=a^\star`$ on $`O`$, where $`a\mapsto a^\star`$ is CM conjugation. Then
```math
(\mathrm{red}_w\circ c_b)(M)=
\begin{cases}
s,&b=\mathrm{false},\\
J_w^{-1}(s^{-1})^{\mathsf T}J_w,&b=\mathrm{true}.
\end{cases}
```
Equivalently, $`\mathrm{GL}_n(\mathrm{red}^{b}_w)(k)=\alpha_{J_w}^{\,b}(\mathrm{red}(k)_{i,w})`$, where $`\mathrm{red}^{b}_w=\mathrm{red}_w\circ c_b`$ is the [reduction](../definitions/grh_reduce_above_g.md) at $`w`$ with optional conjugation, $`\mathrm{GL}_n(\cdot)`$ denotes its entrywise application to the integral general linear group, and $`\alpha_{J_w}^{\,b}`$ is the [identity or twisted inverse transpose](../definitions/grh_id_or_inv_adjoint.md). The stabilizer is $`\mathrm{GL}_n(O)\cap G^{\mathrm{lat}}_f`$, so its elements belong to $`G^{\mathrm{lat}}_f`$ and admit integral invertible representatives. All inverses displayed above are inverses of invertible matrices.

## Proof

Fix $`k,i,w,b`$ in that order. The inclusion $`O\hookrightarrow\mathbb A_{E,f}`$ is injective, so its entrywise action on matrices is injective. Consequently the integral invertible representative $`M`$ of $`k`$ is unique.

If $`b=\mathrm{false}`$, then $`\mathrm{red}^{b}_w`$ is $`\mathrm{red}_w`$, $`\alpha_{J_w}^{\,b}`$ is the identity, and the definition of $`\mathrm{red}`$ identifies both sides with $`s`$.

Suppose $`b=\mathrm{true}`$, and put $`J_O=J_{T^{\mathrm{lat}}_{S,O}}`$. We first lift the form-preserving condition on $`k`$ to $`O`$. By [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), the middle block $`T=T^{\mathrm{lat}}_{S,O}`$ is invertible over $`O`$. Multiplying the split block matrices $`J_T`$ and $`J_{T^{-1}}`$ in either order gives the identity, so $`J_O`$ is invertible. Apply lifting of a unitary element with a prescribed matrix to the inclusion $`O\hookrightarrow\mathbb A_{E,f}`$, its injectivity, the invertibility of $`J_O`$, and the [entrywise change of rings for the split lattice Gram matrix](grh_map_split_gram_lat_middle.md). The equality identifying the image of $`M`$ with $`k`$ supplies the remaining hypothesis. This produces an element of $`U(J_O)`$ with underlying matrix $`M`$. Thus
```math
M^{\mathsf H}J_OM=J_O,
```
where $`\mathsf H`$ denotes conjugate transpose. Concretely, the lifting is valid because the inclusion commutes with the involution and matrix products, carries $`J_O`$ to the finite-adelic Gram matrix, and is injective on matrices.

By the intertwining of an element of $`U(J)`$ with its inverse, or by multiplying this equality on the right by $`M^{-1}`$,
```math
J_OM^{-1}=M^{\mathsf H}J_O.
```
Transpose both sides. Since the [split lattice Gram matrix is symmetric](grh_transpose_split_gram.md), $`J_O^{\mathsf T}=J_O`$, and $`(M^{\mathsf H})^{\mathsf T}=M^\star`$ entrywise, we obtain
```math
(M^{-1})^{\mathsf T}J_O=J_OM^\star.
```
Apply $`\mathrm{red}_w`$ entrywise. A ring homomorphism preserves matrix products and transposes, and sends the inverse of an invertible matrix to the inverse of its image. Moreover, the [entrywise change of rings for the split lattice Gram matrix](./grh_map_split_gram_lat_middle.md) gives $`\mathrm{red}_w(J_O)=J_w`$. Therefore
```math
(s^{-1})^{\mathsf T}J_w=J_w\,\mathrm{red}_w(M^\star).
```
The matrix $`J_w`$ is invertible because it is the image of the invertible matrix $`J_O`$ under $`\mathrm{red}_w`$. Multiplying on the left by $`J_w^{-1}`$ yields
```math
\mathrm{red}_w(M^\star)=J_w^{-1}(s^{-1})^{\mathsf T}J_w.
```
The left side is reduction through $`\mathrm{red}^{b}_w`$ for $`b=\mathrm{true}`$. On the right, the inverse-transpose automorphism sends $`s`$ to $`(s^{-1})^{\mathsf T}`$, and conjugation by $`J_w^{-1}`$ sends that matrix to $`J_w^{-1}(s^{-1})^{\mathsf T}J_w`$. This is precisely $`\alpha_{J_w}^{\,b}(s)`$ in the true case. Equality of the underlying matrices gives equality in the general linear group, completing both Boolean cases.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L130-L136)

```lean
lemma intGL_map_reduceAboveG (k : S.latStabilizer) i w b : intGL.map (S.reduceAboveG (⟨i, w⟩, b))
  ⟨k, k.2⟩ = S.idOrInvAdjoint b (S.reduction k i w) := b.rec rfl (k.rec fun k ⟨g, e⟩ ↦ by
  obtain ⟨g, -, ⟨⟩⟩ :=
    U.mem_range_map (by simp) (Ô E).subtype_injective isUnit (S.map_splitGram_latMiddle _) congr($e)
  simpa [idOrInvAdjoint, mul_assoc, eq_inv_mul_iff_mul_eq, Units.ext_iff, map_splitGram_latMiddle,
    transpose_splitGram, -coe_units_inv]
    using! congr($(U.form_mul_inv_eq g)ᵀ.map (reduceAt w)).symm)
```
