---
type: lemma
title: "Integrality after scaling by the inverse level idele"
status: draft
source:
  kind: note
depends_on: [grh_g_idele_val]
uses_definitions: [grh_g_idele, grh_reduce_above_g]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.inv_gIdele_smul_mem_iff"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "150-152"
  statement_hash: "e954261db306"
  proof_hash: "30f930dffd4a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape, consisting of a natural number, a finite index set, and a distinguished element of that set, and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`g_0,g_1`$ be the level primes of $`S`$ and $`\mathcal P_0,\mathcal P_1`$ its sets of chosen places. Let $`g`$ also denote the [finite idele](../definitions/grh_g_idele.md) whose underlying adele is the diagonal image of $`g=g_0g_1`$.

For a finite place $`w`$, let $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to k_w`$ be evaluation at $`w`$ followed by reduction to the residue field of the local ring of integers. Let $`\overline r`$ denote the adelic conjugate of $`r`$ induced by CM conjugation. For $`x=((i,w),\varepsilon)\in(\coprod_{i\in\{0,1\}}\mathcal P_i)\times\{\mathrm{false},\mathrm{true}\}`$, let $`\mathrm{red}^{\varepsilon}_w`$ be the [reduction with optional conjugation](../definitions/grh_reduce_above_g.md): $`\mathrm{red}^{\varepsilon}_w(r)=\mathrm{red}_w(r)`$ when $`\varepsilon=\mathrm{false}`$ and $`\mathrm{red}^{\varepsilon}_w(r)=\mathrm{red}_w(\overline r)`$ when $`\varepsilon=\mathrm{true}`$. Then for every $`r\in\widehat{\mathcal O}_E`$,

```math
g^{-1}\cdot r\in\widehat{\mathcal O}_E\quad\Longleftrightarrow\quad \mathrm{red}^{\varepsilon}_w(r)=0\text{ for every }((i,w),\varepsilon)\in\left(\coprod_{i\in\{0,1\}}\mathcal P_i\right)\times\{\mathrm{false},\mathrm{true}\}.
```

Here the action of a finite idele is multiplication by its underlying finite adele.

## Proof

Let $`j\colon\widehat{\mathcal O}_E\hookrightarrow\mathbb A_{E,f}`$ be the subring inclusion, and let $`\hat g`$ be the image of the natural number $`g`$ in $`\widehat{\mathcal O}_E`$. By the [description of the underlying finite adele of the level-product idele](grh_g_idele_val.md), the underlying adele of the idele $`g`$ is $`j(\hat g)`$.

If $`g^{-1}\cdot j(r)`$ is integral at every finite place, it is $`j(t)`$ for some $`t\in\widehat{\mathcal O}_E`$. Acting by $`g`$ gives $`j(r)=j(\hat g)j(t)=j(\hat gt)`$. Injectivity of $`j`$ gives $`r=\hat gt`$, so $`\hat g`$ divides $`r`$ in $`\widehat{\mathcal O}_E`$. Conversely, if $`\hat g`$ divides $`r`$ in that ring, write $`r=\hat gt`$ with $`t\in\widehat{\mathcal O}_E`$. Then $`j(r)=g\cdot j(t)`$, and acting by $`g^{-1}`$ gives $`g^{-1}\cdot j(r)=j(t)`$, which is integral at every finite place.

The divisibility requirement of the filling datum says that this divisibility holds exactly when, for every $`(i,w)`$ in the disjoint union of the $`\mathcal P_i`$, both $`\mathrm{red}_w(r)=0`$ and $`\mathrm{red}_w(\overline r)=0`$. The map $`\mathrm{red}^{\varepsilon}_w`$ applies the identity before reduction for $`\mathrm{false}`$ and conjugation before reduction for $`\mathrm{true}`$. Thus vanishing for every $`x`$ gives the two equalities by taking the two Boolean values in turn. Conversely, the two equalities imply vanishing for each $`x`$ by taking the equality corresponding to its Boolean value. Combining the equivalences proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L150-L152)

```lean
lemma inv_gIdele_smul_mem_iff r : S.gIdele⁻¹ • r.1 ∈ Ô E ↔ ∀ x, S.reduceAboveG x
  r = 0 := by simpa [dvd_def, Subtype.ext_iff,
  ← gIdele_val, -Nat.cast_mul, reduceAboveG, ← S.gIdele.inv_mul_eq_iff_eq_mul] using! S.g_dvd_iff r
```
