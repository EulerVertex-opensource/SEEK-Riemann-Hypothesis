---
type: lemma
title: "Uniqueness of the integrated invariant form on the Heisenberg vacuum model"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_hom_ext, grh_map_eq_integral, grh_conj_model_inner, grh_map_integrated_eq_integral, grh_weil_model_complete_schwartz_bruhat, grh_gap_integrated_eq_smul]
uses_definitions: [grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_model_inner, grh_is_vacuum_heis_rep, grh_rep_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.integral_form_eq_mul_modelInner"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "229-239"
  statement_hash: "d0ff196bae8d"
  proof_hash: "9e168cce2392"
---

## Statement

Let $`W`$ be a locally compact, second-countable topological abelian group, written additively and equipped with its Borel measurable structure. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous map $`\beta:W\times W\to\mathbb C`$ that is multiplicative in each variable and satisfies $`|\beta(x,y)|=1`$ and $`\beta(x,x)=1`$ for all $`x,y\in W`$. Let $`\mu`$ be an additive Haar measure on $`W`$. Let $`e:W\to\mathbb C`$ be continuous, $`\mu`$-integrable, even, and real-valued, with $`e(0)=1`$, and suppose that for every $`y,x\in W`$,

```math
\int_W e(t)\beta(t,y)\beta(t+y,x)e(x-(t+y))\,d\mu(t)=e(y)e(x).
```

Write $`M=\mathcal S(H)`$ for the [vacuum model](../definitions/grh_is_vacuum_model.md), the space of $`\mu`$-integrable functions $`v:W\to\mathbb C`$ satisfying

```math
v(x)=\int_W v(t)\beta(t,x)e(x-t)\,d\mu(t)\qquad(x\in W),
```

with its $`L^1(\mu)`$ norm. Write $`\varphi^\circ_H\in M`$ for the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md), given by the function $`e`$. For $`x\in W`$, let $`\varrho(x)`$ be the [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md), $`(\varrho(x)v)(t)=\beta(x,t)v(t-x)`$, and write

```math
\langle v,w\rangle_H=\int_W\overline{v(t)}w(t)\,d\mu(t)
```

for the [model sesquilinear form](../definitions/grh_model_inner.md).

Let $`(Z,\mathcal M)`$ be a measurable space with a measure $`\nu`$. Let $`B`$ assign to each $`z\in Z`$ a bounded sesquilinear form $`B_z:M\times M\to\mathbb C`$, conjugate-linear in the first argument and linear in the second. Suppose that $`z\mapsto B_z(v,w)`$ is $`\nu`$-integrable for every $`v,w\in M`$, and that for every $`x\in W`$ and $`f,g\in M`$,

```math
\int_Z B_z(\varrho(x)f,\varrho(x)g)\,d\nu(z)=\int_Z B_z(f,g)\,d\nu(z).
```

Then for every $`v,w\in M`$,

```math
\int_Z B_z(v,w)\,d\nu(z)=\left(\int_Z B_z(\varphi^\circ_H,\varphi^\circ_H)\,d\nu(z)\right)\langle v,w\rangle_H.
```

## Proof

Set $`A(v,w)=\int_Z B_z(v,w)\,d\nu(z)`$ and $`c=A(\varphi^\circ_H,\varphi^\circ_H)`$. Since $`W`$, $`H`$, $`\mu`$, and $`e`$ satisfy its hypotheses, the model $`M`$ is a complex Banach space for its $`L^1(\mu)`$ norm by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md). We observe that for any family of bounded complex-linear functionals $`F_z:M\to\mathbb C`$ ($`z\in Z`$) such that $`z\mapsto F_z(w)`$ is $`\nu`$-integrable for every $`w\in M`$, the map $`w\mapsto\int_Z F_z(w)\,d\nu(z)`$ is a bounded complex-linear functional on $`M`$. Indeed, sending $`w\in M`$ to the equivalence class of $`z\mapsto F_z(w)`$ in $`L^1(\nu)`$ defines a complex-linear map $`M\to L^1(\nu)`$ with sequentially closed graph: if $`w_k\to w`$ in $`M`$ and the classes of $`z\mapsto F_z(w_k)`$ converge in $`L^1(\nu)`$ to $`g\in L^1(\nu)`$, then convergence in $`L^1(\nu)`$ implies convergence in measure, so a subsequence $`F_z(w_{k_j})`$ converges $`\nu`$-almost everywhere to $`g(z)`$, while continuity of each $`F_z`$ gives $`F_z(w_{k_j})\to F_z(w)`$ for every $`z\in Z`$; hence $`g(z)=F_z(w)`$ $`\nu`$-almost everywhere. Because both $`M`$ and $`L^1(\nu)`$ are complex Banach spaces, the closed graph theorem shows that this map $`M\to L^1(\nu)`$ is bounded and linear, and composing with the bounded complex-linear Bochner integral $`L^1(\nu)\to\mathbb C`$ yields boundedness and linearity of $`w\mapsto\int_Z F_z(w)\,d\nu(z)`$. Applying this to the family of bounded linear functionals $`w\mapsto B_z(v,w)`$ for each fixed $`v\in M`$, using the assumed $`\nu`$-integrability at each $`w`$, shows that $`L_v(w)=A(v,w)`$ is a bounded linear functional on $`M`$. For each fixed $`b\in M`$, apply the same result to the family $`s\mapsto\overline{B_z(s,b)}`$. These functionals are bounded and complex-linear because $`B_z`$ is bounded and conjugate-linear in its first argument and conjugation is a conjugate-linear isometry; their values are $`\nu`$-integrable by the hypothesis and preservation of integrability under conjugation. Conjugation commutes with the complex Bochner integral, so the resulting bounded linear functional is $`s\mapsto\overline{A(s,b)}`$.

The multiplication law of the [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) $`\varrho`$, together with $`\beta(x,-x)=\beta(-x,x)=1`$ and the fact that a Heisenberg representation acts as the identity at zero, gives $`\varrho(-x)=\varrho(x)^{-1}`$. The two values of $`\beta`$ follow from multiplicativity and $`\beta(x,x)=1`$. Applying the assumed invariance to $`(\varrho(-x)f,g)`$ gives

```math
A(f,\varrho(x)g)=A(\varrho(-x)f,g).
```

Take $`T(s)=\overline{A(s,\varphi^\circ_H)}`$, the bounded linear functional constructed above. Write $`I_\varrho`$ for the [integrated form](../definitions/grh_rep_integrated.md) of the model representation $`\varrho`$. Under our hypotheses on $`W`$, $`H`$, $`\mu`$, and $`e`$, [the integrated Heisenberg action on the vacuum model is evaluation at zero](grh_gap_integrated_eq_smul.md), so for every $`u\in M`$ we have $`I_\varrho(\varphi^\circ_H)u=u(0)\varphi^\circ_H`$. Since $`M`$ and $`\mathbb C`$ are complex Banach spaces and $`T:M\to\mathbb C`$ is bounded and complex-linear, applying the [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) with $`T`$, $`\varphi^\circ_H`$, and $`u`$ gives

```math
u(0)\overline c=T(u(0)\varphi^\circ_H)=\int_W e(x)\,\overline{A(\varrho(x)u,\varphi^\circ_H)}\,d\mu(x).
```

The invariance identity rewrites $`A(\varrho(x)u,\varphi^\circ_H)`$ as $`A(u,\varrho(-x)\varphi^\circ_H)`$. Inversion preserves the additive Haar integral. Changing $`x`$ to $`-x`$, using the evenness and reality of $`e`$, and moving conjugation outside the integral therefore gives

```math
u(0)\overline c=\overline{\int_W e(x)L_u(\varrho(x)\varphi^\circ_H)\,d\mu(x)}.
```

The orbit functions in these integrals are continuous by continuity of the representation and of the functionals. Their absolute values before multiplication by $`e`$ are bounded by the corresponding functional norm times the norm of the orbit vector, which is constant because each $`\varrho(x)`$ is an isometry. Thus the weighted integrands are integrable. Now the [integral formula for bounded linear maps on the vacuum model](grh_map_eq_integral.md) applied to $`\varphi^\circ_H`$ and $`L_u`$ identifies the last integral with $`L_u(\varphi^\circ_H)=A(u,\varphi^\circ_H)`$. Taking conjugates yields $`A(u,\varphi^\circ_H)=c\,\overline{u(0)}`$.

Fix $`v\in M`$. For every $`y\in W`$, invariance and the preceding formula give

```math
L_v(\varrho(y)\varphi^\circ_H)=A(\varrho(-y)v,\varphi^\circ_H)=c\,\overline{(\varrho(-y)v)(0)}=c\,\overline{v(y)},
```

where the last equality uses the formula for $`\varrho`$ and $`\beta(-y,0)=1`$. For every $`t\in W`$, bimultiplicativity and $`\beta(a,a)=1`$ give $`\beta(y,t)\beta(t,y)=\beta(y+t,y+t)=1`$, so $`|\beta(y,t)|=1`$ implies $`\overline{\beta(y,t)}=\beta(y,t)^{-1}=\beta(t,y)`$; since $`e`$ is real-valued and even, $`\overline{e(t-y)}=e(t-y)=e(y-t)`$. By the definition of the [model sesquilinear form](../definitions/grh_model_inner.md) and the reproducing identity for $`v\in M`$,

```math
\langle\varrho(y)\varphi^\circ_H,v\rangle_H=\int_W\overline{\beta(y,t)e(t-y)}\,v(t)\,d\mu(t)=\int_W v(t)\beta(t,y)e(y-t)\,d\mu(t)=v(y).
```

[Conjugate symmetry of the model form](grh_conj_model_inner.md) then gives $`\langle v,\varrho(y)\varphi^\circ_H\rangle_H=\overline{v(y)}`$. Since $`w\mapsto\langle v,w\rangle_H`$ is a bounded complex-linear functional on $`M`$ by definition of the [model sesquilinear form](../definitions/grh_model_inner.md), the bounded linear functionals $`L_v`$ and $`w\mapsto c\langle v,w\rangle_H`$ from $`M`$ to the Banach space $`\mathbb C`$ agree on every $`\varrho(y)\varphi^\circ_H`$. Since [bounded linear maps on the vacuum model are determined by the vacuum translates](grh_is_vacuum_hom_ext.md), the two functionals are equal. Evaluating the resulting equality at $`w`$ proves the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L229-L239)

```lean
/-- Uniqueness of the invariant form: if B_z are bounded sesquilinear forms on the reproducing
space, z ↦ B_z(v,w) is integrable and ∫B_z dν is invariant under all ρ(x), then ∫B_z(v,w) dν
= (∫B_z(vac,vac) dν)·⟨v,w⟩. -/
lemma integral_form_eq_mul_modelInner [LocallyCompactSpace W] {Z m} {ν : @Measure Z m} (B : Z →
  Model H →L⋆[ℂ] _ →L[ℂ] ℂ) (hi : ∀ v w, Integrable (B · v w) ν) (hB : ∀ x f g, ∫ z,
  B z (heisOp x f) (heisOp x g) ∂ν = ∫ z, B z f g ∂ν) v w : ∫ z, B z v w ∂ν = (∫ z,
  B z vacElem vacElem ∂ν) * modelInner v w := have k v := strongIntegral_apply _ _ (hi v)
  have h x f := by simpa using hB x (heisOp (-x) f)
  have t u := strongIntegral_apply _ (fun z ↦
    innerSLFlip ℂ 1 ∘SL (B z).flip u) (hi · _ |>.inner_const _)
  k .. ▸ congr($(hom_ext (L' := (_ : ℂ) • _) fun y ↦ star_injective (by
    rw [k, h, ← k, map_eq_integral, ← integral_neg_eq_self]
    simpa [*, he.3, he.4, conj_modelInner, mul_comm, ← integral_conj] using
      (heisRep.map_integrated_eq_integral _ vacElem (heisOp (-y) v)).symm.trans (t ..))) w)
```
