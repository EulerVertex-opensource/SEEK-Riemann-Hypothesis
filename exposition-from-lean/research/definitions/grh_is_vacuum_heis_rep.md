---
type: definition
title: "The Heisenberg representation on the vacuum reproducing space"
status: draft
depends_on: [grh_heisenberg_rep, grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.heisRep"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "82-96"
  statement_hash: "1a959d90f142"
  proof_hash: "f648e391c965"
---

## Statement

Let $`W`$ be an abelian group with a topology, and let $`H`$ be a Heisenberg structure on $`W`$. Its pairing $`\beta\colon W\times W\to\mathbb C`$ is jointly continuous, multiplicative in each variable with respect to addition in $`W`$, and satisfies $`\beta(x,x)=1`$ and $`|\beta(x,y)|=1`$ for every $`x,y\in W`$.

Equip $`W`$ with a measurable structure. Assume that addition and negation are continuous, that the topology is second-countable, and that the measurable structure is the Borel $`\sigma`$-algebra. Let $`\mu`$ be an additive Haar measure on $`W`$. Let $`e\colon W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. Thus $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, and $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$. For every $`y\in W`$ and then every $`x\in W`$, it satisfies
```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```
The integrals are Bochner integrals, with value zero for nonintegrable integrands.

The [vacuum model](grh_is_vacuum_model.md) $`M=\mathcal S(H)`$ consists of the $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ that satisfy, for every $`x\in W`$,
```math
v(x)=\int_W v(t)\,\beta(t,x)\,e(x-t)\,d\mu(t).
```
The functions have pointwise equality and pointwise vector space operations. The norm on $`M`$ is $`\|v\|_M=\int_W |v(x)|\,d\mu(x)`$.

We write $`\varrho`$ for the Heisenberg representation of $`H`$ on $`M`$ that assigns to every $`y\in W`$ the continuous complex-linear map $`\varrho(y)\colon M\to M`$ given, for every $`v\in M`$ and $`x\in W`$, by
```math
(\varrho(y)v)(x)=\beta(y,x)\,v(x-y).
```
As a [Heisenberg representation](grh_heisenberg_rep.md), it satisfies $`\varrho(y)(\varrho(z)v)=\beta(y,z)\,\varrho(y+z)v`$ for all $`y,z\in W`$ and $`v\in M`$, and $`\|\varrho(y)v\|_M=\|v\|_M`$ for all $`y\in W`$ and $`v\in M`$. Moreover $`(y,v)\mapsto\varrho(y)v`$ is jointly continuous from $`W\times M`$, with the product topology, to $`M`$ with its norm topology.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L82-L96)

```lean
/-- The Heisenberg representation on the reproducing space of the vacuum e, in which y in W acts
by the L¹ isometry sending v to x ↦ β(y,x)v(x−y). -/
def heisRep : H.Rep (Model H) :=
  let ρ y : _ →ₗᵢ[ℂ] _ := by
    use! fun v ↦ ⟨fun x ↦ H.β y x * v (x - y), (v.2.1.comp_sub_right y).mono
      (by fun_prop) (by simp), fun x ↦ (integral_add_right_eq_self _ y).symm.trans (by
      simp [↓← v.2.2 (x - _), ← integral_const_mul, sub_eq_add_neg]; ac_nf)⟩
    iterate 2 solve_by_elim [ext, mul_add, mul_left_comm]
    simp [↓norm_eq, coe, integral_sub_right_eq_self fun _ ↦ ‖_‖]
  ⟨(ρ · |>.toContinuousLinearMap), by
    simp [↓he.ext_iff, ↓smul_apply, ρ, coe, sub_eq_add_neg]; grind,
    (ρ · |>.2), continuous_prod_of_continuous_lipschitzWith' _ _ (ρ · |>.lipschitz) fun v ↦
    have h (w : Model H) := w.2.1.norm
    .of_at fun a ↦ tendsto_iff_norm_sub_tendsto_zero.2 (by
      simpa [norm_map, integral_sub, h, ← norm_eq, neg_add_eq_sub] using ((continuous_of_dominated
      (fun t ↦ ((h (ρ t v)).sub (h (-ρ a v + ρ t v))).1) (by simp [(abs_norm_sub_norm_le ..).trans])
      (h (-ρ a v)) (.of_forall (by simp [↓add_apply, ρ, coe]; fun_prop))).tendsto a).const_sub ‖v‖)⟩
```
