---
type: lemma
title: "Bessel subgroup membership via frame coordinates"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitri_group, grh_bessel_frame_cast_succ]
uses_definitions: [grh_fi_level, grh_frame_image, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.mem_besselS_iff_frameImage"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "278-279"
  statement_hash: "b04a22a7a308"
  proof_hash: "f5b5ba3d6fc4"
---

## Statement

Let $`R`$ be a commutative ring with involution and let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$. Write $`e_{b+1}`$ and $`e^*_{b+1}`$ for the indices labelled by $`b`$ in the first and last blocks of $`I`$, respectively. The [level function](../definitions/grh_fi_level.md) $`\mathrm{lev}\colon I\to\mathbb N`$ has values $`b`$ on $`e_{b+1}`$, $`\rho`$ on the middle block, and $`2\rho-b`$ on $`e^*_{b+1}`$. The last formula uses natural-number subtraction, with $`b<\rho`$.

Let $`T`$ be an arbitrary $`M\times M`$ matrix over $`R`$. Write $`G_T`$ for the group of invertible $`I\times I`$ matrices $`g`$ satisfying $`g^*Jg=J`$, where $`g^*`$ is the conjugate transpose and $`J`$ is the split Gram matrix with middle block $`T`$ and identity blocks pairing the first and last blocks. Let $`\mathsf S(T)`$ be the Bessel subgroup of $`G_T`$, namely the [unitriangular subgroup](grh_mem_unitri_group.md) $`Q_{\rho+1}`$. For $`a\in\{0,\ldots,\rho\}`$ let $`f(a)=e_{a+1}`$ when $`a<\rho`$ and $`f(\rho)=z`$. Then for every $`s\in G_T`$,

```math
s\in \mathsf S(T)\quad\Longleftrightarrow\quad
\forall i\in I\;\forall a\in\{0,\ldots,\rho\},\qquad
a\le\mathrm{lev}(i)\ \Longrightarrow\ s_{i,f(a)}=\delta_{i,f(a)}.
```

Here $`s_{i,f(a)}`$ is the $`(i,a)`$ entry of the image of the frame under $`s`$, and $`\delta_{i,f(a)}`$ is the corresponding entry for the identity matrix.

## Proof

Put $`n=\rho+1`$ and let $`d(j)=\mathrm{fl}(j)`$ be the [floor](../definitions/grh_floor_of.md) of $`j`$. By definition, the Bessel subgroup is the subgroup $`Q_n`$ unitriangular on the first $`n`$ frame vectors. [The entrywise criterion for membership in the unitriangular subgroup](grh_mem_unitri_group.md) at $`n`$ says that $`s\in \mathsf S(T)`$ if and only if, for every $`i,j\in I`$, one has $`s_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ and $`\max\{d(j),\mathrm{lev}(j)\}< n`$. The other disjunct in the criterion is $`n< n`$, which is false.

For a first-block column $`j=e_{b+1}`$, both $`d(j)`$ and $`\mathrm{lev}(j)`$ equal $`b<\rho`$, so the strict bound holds. For $`j=z`$ they both equal $`\rho`$, so the bound holds there as well. For a column indexed by $`\kappa`$, the floor is $`n`$, which makes the strict bound false. For a last-block column $`j=e^*_{b+1}`$, the inequality $`b<\rho`$ gives $`b+1\le\rho`$ and hence $`2\rho-b\ge\rho+1=n`$. Thus the level alone makes the strict bound false. These cases show that the columns satisfying the bound are exactly the indices $`f(a)`$ for $`a\in\{0,\ldots,\rho\}`$. [The description of the Bessel frame on the first](grh_bessel_frame_cast_succ.md) $`\rho`$ positions, together with $`f(\rho)=z`$, identifies these as the frame columns, and $`\mathrm{lev}(f(a))=a`$ in both the first-block and last-position cases.

If $`s\in \mathsf S(T)`$, apply the membership criterion with $`j=f(a)`$ whenever $`a\le\mathrm{lev}(i)`$. This gives the required entry equality, since the [frame image](../definitions/grh_frame_image.md) $`s[\ast,f]`$ selects the column $`f(a)`$ and leaves the row $`i`$ unchanged. Conversely, assume the entry equalities on the frame and take any $`i,j`$ satisfying the two bounds in the membership criterion. The column classification gives $`j=f(a)`$, and then $`a=\mathrm{lev}(j)\le\mathrm{lev}(i)`$. The assumed equality gives $`s_{ij}=\delta_{ij}`$, so the criterion yields $`s\in \mathsf S(T)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L278-L279)

```lean
/-- An isometry s lies in the Bessel subgroup S if and only if, for every vector f_a of the
frame (e₁, …, e_ϱ, z), the difference s f_a − f_a lies in the span of the earlier frame
vectors. -/
lemma mem_besselS_iff_frameImage : s ∈ besselS ↔ ∀ i a, a.1 ≤ FI.level i → frameImage s.1.1 i a =
  frameImage 1 i a := by simp [mem_unitriGroup, FI.level]; grind
```
