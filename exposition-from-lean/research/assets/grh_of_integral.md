---
type: lemma
title: "The standard adelic lattice is integral after scaling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_lattice_2, grh_integral_after, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.integralAfter.of_integral"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "25-26"
  statement_hash: "c77a3691566e"
  proof_hash: "6cc7108ff694"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For any $`s\in\mathbb N`$, let $`K=\mathbb Q(i\sqrt d)`$ and let $`E`$ be the cyclotomic field of order $`N_1(s)`$ over $`K`$. For every finite index set $`n`$, every $`\delta\in\mathcal O_K`$, and every set $`S`$ of finite places of $`E`$, the [standard lattice](../definitions/grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,n}`$ is contained in $`\mathcal X_{\delta,S}`$ as an additive subgroup of $`\mathbb A_{E,f}^{\,n}`$. Here $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place, and the [group of vectors integral after scaling](../definitions/grh_integral_after.md) $`\mathcal X_{\delta,S}`$ consists of the vectors $`x`$ such that for every $`i\in n`$ and every finite place $`w\in S`$,
```math
v_w\bigl(\mathrm{ev}_w(\delta x_i)\bigr)\le 1,
```
where $`v_w`$ is the multiplicative valuation on the completion $`E_w`$, $`\mathrm{ev}_w`$ is projection to that completion, and $`\delta`$ acts through the canonical maps $`K\to E\to\mathbb A_{E,f}`$.

## Proof

Take $`x\in\widehat{\mathcal O}_E^{\,n}`$ and fix $`i\in n`$ and a finite place $`w\in S`$. By the definition of the standard lattice as the vectors with all entries integral, $`x_i`$ lies in $`\widehat{\mathcal O}_E`$. The image of $`\delta`$ in $`E`$ lies in $`\mathcal O_E`$, since a monic polynomial over $`\mathbb Z`$ satisfied by $`\delta`$ in $`K`$ is still satisfied by its image in $`E`$. Since the diagonal finite adele of an algebraic integer is integral, the diagonal finite adele associated to this image lies in $`\widehat{\mathcal O}_E`$. The subring is closed under multiplication, so $`\delta x_i\in\widehat{\mathcal O}_E`$. By the description of $`\widehat{\mathcal O}_E`$ by local valuations, evaluating this product at $`w`$ gives $`v_w(\mathrm{ev}_w(\delta x_i))\le 1`$. This holds for every required coordinate and place, which is precisely membership in $`\mathcal X_{\delta,S}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L25-L26)

```lean
lemma integralAfter.of_integral {n} [Fintype n] {δ S} : stdLattice (E P s) n ≤ integralAfter δ S :=
  fun _ h i w _ ↦ mem_Ô.1 (mul_mem (coe_mem_Ô (algebraMap _ _ δ)) (h i)) w
```
