---
type: lemma
title: "Integrability of a continuous function times a Schwartz–Bruhat function on an integral box"
status: draft
source:
  kind: note
depends_on: [grh_is_open_integral_box]
uses_definitions: [grh_lattice_measure, grh_is_schwartz_bruhat_2, grh_std_lattice_2, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSchwartzBruhat.integrableOn"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "143-146"
  statement_hash: "0f43f46701ad"
  proof_hash: "df046383ed29"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice at each infinite place of a complex embedding inducing that place. Let $`n`$ be a finite index set, let $`X=(\mathbb A_{E,f})^n`$ be the space of finite adelic vectors indexed by $`n`$, and let $`S`$ be any subset of the finite places of $`E`$. For a set $`T`$ of finite places, let $`P_T`$ retain the components at places in $`T`$ and set all other components to zero. Let $`\Psi\colon X\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$, meaning that $`\Psi(P_Sx)=\Psi(x)`$ for every $`x\in X`$, that $`\Psi`$ is locally constant, and that there exists a compact set $`C\subseteq X`$ such that $`P_Sx\in C`$ whenever $`\Psi(x)\ne 0`$.

Let $`\Lambda_{S^c}`$ be the integral box of $`S^c`$, the subgroup of $`X`$ consisting of vectors integral at every finite place in $`S^c`$. Let $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`X`$ normalized to give mass one to the [standard lattice](../definitions/grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,n}`$, the subgroup of vectors integral at every finite place. For every continuous function $`F\colon X\to\mathbb C`$, the function $`x\mapsto F(x)\Psi(x)`$ is integrable with respect to $`\mu_f`$ restricted to $`\Lambda_{S^c}`$.

## Proof

The function $`F\Psi`$ is continuous, and its support inside $`\Lambda_{S^c}`$ lies in the compact set $`C+\widehat{\mathcal O}_E^{\,n}`$, since $`x=P_Sx+P_{S^c}x`$ with $`P_Sx\in C`$ and $`P_{S^c}x\in\widehat{\mathcal O}_E^{\,n}`$. A continuous function is integrable on a compact set for the Haar measure $`\mu_f`$, and $`\Lambda_{S^c}`$ is open, hence measurable.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L143-L146)

```lean
lemma integrableOn {F} (f : Continuous F) : IntegrableOn (fun x ↦ F x * Ψ x) (integralBox n Sᶜ)
  (latticeMeasure ..) := hΨ.3.elim fun _ ⟨c, k⟩ ↦ .of_inter_support isOpen_integralBox.measurableSet
  (((c.add isCompact_stdLattice).integrableOn _ (f.mul hΨ.2.continuous)).mono_set fun _ h ↦ ⟨_, k _
  (right_ne_zero_of_mul h.2), _, h.1, by aesop⟩)
```
