---
type: lemma
title: "The split-level lift agrees with the adelic residue datum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_split_level_lift_fn, grh_vec_to_mat, grh_residue_datum, grh_is_split_level, grh_lift_integral_fn, grh_residue_or_zero, grh_is_split_level_reduction, grh_eval_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.liftFn_eq_residueDatum"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "419-421"
  statement_hash: "b9bc1b1bb927"
  proof_hash: "73a50aedad74"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`I`$ and $`J`$ be finite row and column index sets, respectively. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Write $`E_w`$ for the completion at $`w`$, $`\mathcal O_w`$ for its valuation ring, $`k_w`$ for its residue field, and $`\bar w`$ for the conjugate place. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md), with split-level data $`\Lambda`$: for every $`w\in P`$, one has $`\bar w\notin P`$, the absolute norm of $`w`$ is $`N`$, and $`N`$ is a uniformizer in $`E_w`$. Assume also that for every finite place $`w`$, the image of $`N`$ in $`\mathcal O_E`$ belongs to the prime ideal corresponding to $`w`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

For each $`w\in P`$, let $`\iota_w\colon k_w\to\mathbb Z/N\mathbb Z`$ be the inverse of the canonical prime-field isomorphism, which gives the identification $`k_w=\mathbb Z/N\mathbb Z`$. For any function $`f\colon\mathrm{Mat}_{I,J}((\mathbb Z/N\mathbb Z)^P)\to\mathbb C`$, let $`\mathrm{infl}_\Lambda f`$ be its [split-level lift](../definitions/grh_is_split_level_lift_fn.md) to matrices over $`\prod_{w\in P}E_w`$, obtained by applying $`f`$ to the entrywise reductions through $`\mathcal O_w\to k_w\xrightarrow{\iota_w}\mathbb Z/N\mathbb Z`$ when every entry is integral at every $`w\in P`$, and by returning $`0`$ otherwise. Define the function $`F_f`$ on families $`T=(T_w)_{w\in P}`$ with $`T_w\in\mathrm{Mat}_{I,J}(k_w)`$ by

```math
F_f(T)=f\left(\left((\iota_w((T_w)_{ij}))_{w\in P}\right)_{i\in I,\,j\in J}\right).
```

On the domain of functions $`x\colon I\times J\to\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$, the function

```math
x\longmapsto (\mathrm{infl}_\Lambda f)\left(\left((x(i,j)_w)_{w\in P}\right)_{i\in I,\,j\in J}\right)
```

is equal to the [residue datum](../definitions/grh_residue_datum.md) $`F_f\circ\mathrm{red}_P`$ at the places in $`P`$ with test function $`F_f`$. This datum sends $`x`$ to $`F_f`$ of the family of entrywise reductions at those places when $`x(i,j)_w\in\mathcal O_w`$ for every $`w\in P`$ and $`(i,j)\in I\times J`$, and to $`0`$ otherwise.

## Proof

Fix $`x\colon I\times J\to\mathbb A_{E,f}`$ and let $`S`$ be the matrix obtained by forming the [matrix](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}(x)`$ and then applying the restriction $`a\mapsto a_P`$ to each entry. By these definitions, the $`w`$-component of $`S_{ij}`$ is $`x(i,j)_w`$. The integer subring of $`\prod_{w\in P}E_w`$ is the intersection of the inverse images of the valuation rings under the coordinate projections, so an entry $`S_{ij}`$ belongs to that subring exactly when $`x(i,j)_w\in\mathcal O_w`$ for every $`w\in P`$. Thus the condition that every entry of $`S`$ is integral is equivalent to the condition in the residue datum, which quantifies over $`w\in P`$ and pairs $`(i,j)\in I\times J`$.

If this condition fails, both functions have value $`0`$ by the defining branches of the [lift by zero outside the subring](../definitions/grh_lift_integral_fn.md) and of the residue datum. Suppose it holds and write $`\rho_w\colon\mathcal O_w\to k_w`$ for the residue map. Then the [reduction extended by zero](../definitions/grh_residue_or_zero.md) $`\mathrm{red}_w`$ takes its integral branch at each $`x(i,j)_w`$ and gives $`\rho_w(x(i,j)_w)`$. Consequently the family passed to $`F_f`$ has entries $`(T_w)_{ij}=\rho_w(x(i,j)_w)`$.

On the lift side, $`\mathrm{infl}_\Lambda`$ is the lift by zero outside the subring $`\mathrm{infl}_\pi`$ for $`\pi=\mathrm{red}_\Lambda`$, the [componentwise residue reduction](../definitions/grh_is_split_level_reduction.md). On an integral entry $`S_{ij}`$, the $`w`$-coordinate of this reduction is the reduction at $`w`$ $`\mathrm{res}_w`$ followed by the identification $`k_w=\mathbb Z/N\mathbb Z`$. The first map evaluates the $`w`$-component in $`\mathcal O_w`$ and applies $`\rho_w`$. The second is $`\iota_w`$ by definition, using the cardinality of the residue field and the norm hypothesis to identify the cardinality of $`k_w`$ with $`N`$. The matrix passed to $`f`$ on the lift side therefore has $`w`$-coordinate $`\iota_w(\rho_w(x(i,j)_w))`$ in entry $`(i,j)`$, exactly the coordinate of the matrix passed to $`f`$ in $`F_f(T)`$. Equality of these coordinates gives equality of the matrices and hence equality of the values. Since the two functions agree at every $`x`$, they are equal. The argument also covers empty index sets or an empty $`P`$, since the corresponding universal conditions are vacuous and empty families are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L419-L421)

```lean
lemma liftFn_eq_residueDatum : h.liftFn f ∘ (vecToMat · |>.map (evalPlaces _)) = residueDatum _
    fun T ↦ f (of fun i j w ↦ residueEquiv w (T w i j)) := funext fun x ↦ .symm (dite_congr
  (by simp; tauto) (by congr!; exact congrArg _ (dite_eq_left _)) (by simp))
```
