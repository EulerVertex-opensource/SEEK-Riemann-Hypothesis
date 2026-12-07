---
type: lemma
title: "Free coordinates send the Bessel subgroup measure to Lebesgue measure"
status: draft
source:
  kind: note
depends_on: [grh_bessel_frame_cast_succ, grh_frame_matrix_mul, grh_lift_unitri_mem_bessel_u, grh_mem_bessel_u0_iff, grh_mem_bessel_u0_iff_apply]
uses_definitions: [grh_free_entries, grh_is_free_entry, grh_bessel_haar, grh_bessel_frame, grh_frame_matrix, grh_fi_level, grh_bessel_haar0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "measurePreserving_freeEntries_besselHaar"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "197-207"
  statement_hash: "18e6d34461c9"
  proof_hash: "764795b69de8"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be any shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`\Lambda=\{0,\ldots,\rho-1\}`$. Use the basis indexed by the disjoint union $`B=\{e_a:a\in \Lambda\}\sqcup(\kappa\sqcup\{z\})\sqcup\{e_a^*:a\in \Lambda\}`$. The Hermitian form pairs $`e_a`$ with $`e_b^*`$ by $`\delta_{ab}`$, has the identity matrix on the $`\kappa`$ block and value $`-1`$ at $`z`$, and has all other Gram entries zero. Give the first, middle, and last blocks levels $`a`$, $`\rho`$, and $`2\rho-a`$, respectively; this is the [level function](../definitions/grh_fi_level.md) $`\mathrm{lev}`$. Let $`\mathsf U`$ be the subgroup of the complex unitary group of this form consisting of matrices $`u`$ with $`u_{ij}=\delta_{ij}`$ whenever the level of $`j`$ is at most the level of $`i`$. Equip $`\mathsf U`$ with its Borel structure and the [measure](../definitions/grh_bessel_haar.md) $`du_{\mathfrak s}`$, with the normalization specified by that definition.

Let $`P\subseteq \Lambda\times B`$ consist of the pairs $`(a,j)`$ with $`j`$ in the middle block, together with $`(a,e_b)`$ and $`(a,e_b^*)`$ for $`a< b`$. Define

```math
F:\mathsf U\longrightarrow \mathbb C^P\times\mathbb R^\Lambda,\qquad F(u)=\bigl((u_{e_a,j})_{(a,j)\in P},(\mathrm{Im}u_{e_a,e_a^*})_{a\in \Lambda}\bigr).
```

Then $`F`$ is measurable and $`F_*(du_{\mathfrak s})`$ is the product Lebesgue measure on $`\mathbb C^P\times\mathbb R^\Lambda`$, using planar Lebesgue measure on each complex factor. An empty product of coordinate spaces is a singleton with measure one.

## Proof

The map $`F`$ is continuous, hence measurable. By definition, $`du_{\mathfrak s}`$ is the image of $`\lambda\otimes du^0_{\mathfrak s}`$ under $`(x,y)\mapsto yg_x`$, where $`\lambda`$ is Lebesgue measure on $`\mathbb C^{\{(a,b):0\le a< b\le\rho\}}`$ and $`g_x\in\mathsf U`$ is the unitriangular lift of $`I+x`$. The [definition](../definitions/grh_bessel_haar0.md) of $`du^0_{\mathfrak s}`$ expresses this measure as the pushforward under $`(a,b)\mapsto y(a,b)`$ of product Lebesgue measure in the parameters $`a\in\mathbb C^{\Lambda\times\kappa}`$ and $`b\in\mathbb R^{\Lambda\times\Lambda}`$. The rows of $`y`$ indexed by the $`e_i`$ have blocks $`(I,a,0,C)`$ in the column order $`((e_i),\kappa,z,(e_i^*))`$, where $`C=\mathrm{sk}(b)-aa^*/2`$ and $`*`$ denotes conjugate transpose. For $`i< j`$, the real and imaginary parts of $`\mathrm{sk}(b)_{ij}`$ are $`(b_{ij}-b_{ji},b_{ij}+b_{ji})/\sqrt 2`$. This change of two real coordinates has determinant one, and $`\mathrm{Im}\mathrm{sk}(b)_{ii}=b_{ii}`$. These disjoint pairs and diagonal entries exhaust $`b`$. At fixed $`a`$, subtracting $`aa^*/2`$ translates the recorded coordinates, so the $`C_{ij}`$ for $`i< j`$ and the $`\mathrm{Im} C_{ii}`$ carry product Lebesgue measure.

Fix $`x`$ and write $`I+x=\left(\begin{smallmatrix}A&v\\0&1\end{smallmatrix}\right)`$. By the [block formula for the lift](grh_lift_unitri_mem_bessel_u.md), the corresponding rows of $`yg_x`$ are $`(A,a,v,C')`$, with $`C'=(C+vv^*/2)D`$ and $`D=(A^*)^{-1}`$, since $`A`$ is upper unitriangular and has determinant one. Thus the strictly upper frame entries are exactly $`x`$, and the $`\kappa`$ entries remain $`a`$. Since $`D`$ is lower unitriangular, for $`i\le j`$ we have
```math
C'_{ij}=C_{ij}+(vv^*D/2)_{ij}+\sum_{k>j}C_{ik}D_{kj}.
```
Every $`C_{ik}`$ in the sum is recorded in a later column, since $`i\le j< k`$. In decreasing column order the map therefore translates each complex entry above the diagonal and, on taking imaginary parts, each real diagonal coordinate by amounts determined by $`x`$ and earlier processed columns. Translation invariance and Fubini's theorem give product Lebesgue measure on these coordinates for every fixed $`x,a`$. Integrating in $`a`$ and $`x`$ and reordering the factors gives the asserted pushforward.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/RealMeasures.lean#L197-L207)

```lean
/-- The free entries (`freeEntries` at `IsFreeEntry`) carry the measure `Shape.besselHaar` on 𝖴 to
Lebesgue measure.

Known result: Bessel subgroup of a real unitary group: coordinates, Haar measure, Bessel
functions. -/
lemma measurePreserving_freeEntries_besselHaar : MeasurePreserving (freeEntries IsFreeEntry ·.1.1.1)
  𝔰.besselHaar := by refine (.map_of_comp (((((volume_measurePreserving_piCongrLeft _
  (.ofBijective (Subtype.coind ((fun y ↦ (y.1.1.castPred (by grind), 𝔰.besselFrame y.1.2)) ⊕ᵥ
  (↑)) ?_) ?_)).symm.trans (volume_measurePreserving_sumPiEquivProdPi _)).prod (.id _)).trans (e :=
  .prodCongr _ (.refl _)) volume_preserving_prodAssoc).comp_left_iff.1 (.congr (.skew_product
  (.id _) ?_ (.of_forall fun x ↦ (exists_measurePreserving_freeEntries mem_besselU0_iff_apply
  (by simp; lia) (liftUnitri_mem_besselU x)).elim fun _ t ↦ congr(map $(funext (t.2 _ ·.2)) _).trans
  (t.1.comp besselHaar₀_spec.2).2)) ?_ (.of_forall fun x ↦ Prod.ext (funext fun y ↦
  .trans ?_ (congr($(frameMatrix_mul (liftUnitri_mem_besselU x.1)) y.1.1 y.1.2).symm.trans (by
  erw [frameMatrix, submatrix_apply, besselFrame_castSucc ⟨_, _⟩]; rfl))) rfl))) ?_ ?_) <;> first
  | fun_prop | simp [Bijective, Surjective, Subtype.coind, mem_besselU0_iff.1, unitriMatrix]; lia
```
