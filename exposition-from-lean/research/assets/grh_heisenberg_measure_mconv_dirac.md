---
type: lemma
title: "Two-sided Dirac convolution invariance of the Heisenberg measure"
status: draft
source:
  kind: note
depends_on: [grh_eq_one_of_mem_floor_group_inf, grh_exists_eq_heisenberg_elem_of_mem, grh_heisenberg_elem_mul_vec, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_floor_unipotent, grh_heisenberg_measure, grh_heisenberg_elem, grh_place_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heisenbergMeasure_mconv_dirac"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "356-364"
  statement_hash: "3618a26ee825"
  proof_hash: "f539b98596d6"
---

## Statement

Let $`A`$ be a commutative ring with involution. Fix a shape $`\mathfrak s`$ with $`\rho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`l\in\mathbb N`$. Equip $`A`$ with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$ for those choices. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), and let $`s\in G=U(J_T)`$. Assume that $`J_T`$ is a Hermitian unit, that is, Hermitian and invertible.

Write $`\eta_l`$ for the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at floor $`l`$ on $`G`$. For $`l<\rho`$, it is the pushforward of the product of coordinate volume and the place's skew Haar measure under the [Heisenberg parametrization](../definitions/grh_heisenberg_elem.md) $`(v,\beta)\mapsto\nu_l(v,\beta)`$ at floor $`l`$. For $`l\ge\rho`$, it is $`\delta_1`$. If $`s`$ lies in the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_l=H_l\cap\mathcal N_{< l+1}`$, then, with $`*_m`$ denoting multiplicative convolution of measures on $`G`$,
```math
\eta_l *_m \delta_s=\eta_l\qquad\text{and}\qquad\delta_s *_m\eta_l=\eta_l.
```

## Proof

If $`l\ge\rho`$, then $`s\in H_l\cap\mathcal N_{< l+1}`$, so the [trivial intersection lemma](grh_eq_one_of_mem_floor_group_inf.md) with $`j=l+1`$ gives $`s=1`$. Both convolutions then equal $`\delta_1`$. Suppose $`l<\rho`$. Since $`s\in\mathcal N_l`$ and $`J_T`$ is Hermitian and invertible, the [parametrization of floor unipotent elements](grh_exists_eq_heisenberg_elem_of_mem.md) gives $`s=\nu_l(v,t)`$.

Extend the parameter vectors $`v,w`$ by zero, put $`x=e_{l+1}`$, and write $`h(u,y)=u^*J_Ty`$. Let $`\tau`$ be the place's chosen element with $`\tau+\bar\tau=1`$. For an input $`y`$, set $`d=h(x,y)`$. The [action of a Heisenberg element on a vector](grh_heisenberg_elem_mul_vec.md) gives
```math
\nu_l(v,t)y=y+dv+\bigl((t-\tau h(v,v))d-h(v,y)\bigr)x.
```
The split Gram matrix gives $`h(x,x)=h(x,v)=h(w,x)=0`$, so the first action leaves $`d`$ unchanged. Applying $`\nu_l(w,\beta)`$ next contributes the cross term $`-d\,h(w,v)x`$ from pairing $`w`$ with $`dv`$. Comparing with the action for vector $`w+v`$ and expanding $`h(w+v,w+v)`$ gives
```math
\nu_l(w,\beta)s=\nu_l(w+v,\beta+t+C(w)),\qquad
C(w)=\tau h(v,w)+(\tau-1)h(w,v)=\tau h(v,w)-\bar\tau h(w,v).
```
Hermitian symmetry makes $`C(w)`$ the difference of $`\tau h(v,w)`$ and its conjugate, hence skew. For left multiplication the two factors exchange roles, giving the correction $`\tau h(w,v)-\bar\tau h(v,w)`$. Both corrections are continuous in $`w`$ because the form is a finite sum of products and the place has continuous ring operations and involution.

Since $`l<\rho`$ and $`J_T`$ is a Hermitian unit, the parametrization is continuous by [part 5 of the continuous Bruhat maps result](grh_big_cell_measurable_and_conv_sfinite.md). Test each convolution against a nonnegative measurable function on $`G`$ and use Tonelli's theorem on the parameter space. For fixed $`w`$, translation invariance of the skew Haar measure removes $`t`$ and the corresponding skew correction from the inner integral in $`\beta`$. Translation invariance of the coordinate volume then removes $`v`$ from the outer integral in $`w`$. In each order the remaining integral is the integral against $`\eta_l`$, proving both equalities.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L356-L364)

```lean
lemma heisenbergMeasure_mconv_dirac [H : IsHermUnit T.splitGram]
    (h : s ∈ floorUnipotent l) : heisenbergMeasure l ∗ₘ dirac s =
  heisenbergMeasure l ∧ dirac s ∗ₘ heisenbergMeasure l = heisenbergMeasure l := by
  fun_cases heisenbergMeasure; obtain ⟨⟨v, t⟩, rfl⟩ := exists_eq_heisenbergElem_of_mem (a :=
    ⟨_, ‹_›⟩) h; constructor <;> apply ext_of_lintegral <;> intro Φ _ <;> simp (disch := fun_prop)
    [heisenbergElem_mul, add_assoc, add_comm
    t, fun w ↦ lintegral_add_right_eq_self (μ := skewMeasure) (Φ <| heisenbergElem _ ⟨w, ·⟩)] <;> rw
    [← lintegral_add_right_eq_self _ (-v)] <;> simp
  simp_all [eq_one_of_mem_floorGroup_inf h]
```
