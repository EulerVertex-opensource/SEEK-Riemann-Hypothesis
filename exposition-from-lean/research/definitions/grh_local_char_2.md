---
type: definition
title: "Local character t ↦ ξ(t)|t|^{k/2} on ∏_{w∈P} E_w, extended by zero off the units"
status: draft
depends_on: [grh_hecke_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localChar"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "53-54"
  statement_hash: "d27c38c47af5"
  proof_hash: "e504ee7844e7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type. Let $`P`$ be a finite set of finite places of $`E`$, that is, a finite subset of $`\Sigma_f`$. For $`w\in P`$, let $`E_w`$ be the completion of $`E`$ at $`w`$. Let $`\xi\in\widehat{C}_E`$ be a [unitary Hecke character](grh_hecke_char.md) of $`E`$, a continuous circle-valued character of the idele group, trivial on principal ideles. Let $`k`$ be an integer.

We write $`\xi_{P,k}`$ for the following multiplicative character of the product ring $`R_P=\prod_{i\in P}E_i`$ with values in $`\mathbb C`$ ($`P`$ explicit, $`E`$ implicit). It is built from a group homomorphism $`R_P^\times\to\mathbb C^\times`$ by extension by zero: it equals that homomorphism on units and is $`0`$ on non-units. A tuple is a unit exactly when every component is a unit in $`E_i`$.

The homomorphism on units is the following product over $`i\in P`$, taken as a pointwise product of homomorphisms into the commutative group $`\mathbb C^\times`$. Let $`\mathrm{ev}_i\colon R_P^\times\to E_i^\times`$ be the map induced on units by the coordinate projection at $`i`$. Let $`t\mapsto[t]_i`$, $`E_i^\times\to(\mathbb A_{E,f})^\times`$, be the homomorphism sending $`t`$ to the finite idele with component $`t`$ at $`i`$ and $`1`$ elsewhere. Let $`\xi_f\colon(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be the finite part of $`\xi`$, its restriction to the finite ideles, viewed in $`\mathbb C^\times`$ via the circle. Let $`N_i\colon E_i^\times\to\mathbb C^\times`$ be the homomorphism $`t\mapsto\sqrt{\lVert t\rVert}`$, the real square root of the norm $`\lVert\cdot\rVert`$ on $`E_i`$, regarded as a complex number. For $`t\in E_i^\times`$, the norm is $`\lVert t\rVert=q_i^{-\mathrm{ord}_i(t)}`$, where $`q_i`$ is the cardinality of the residue field of $`E_i`$ and $`\mathrm{ord}_i`$ is the additive valuation normalized by $`\mathrm{ord}_i(\pi_i)=1`$ for a uniformizer $`\pi_i`$. Thus for $`(t_i)_{i\in P}\in R_P^\times`$, the product $`\prod_{i\in P}\lVert t_i\rVert`$ is the idelic absolute value of the idele with component $`t_i`$ at each $`i\in P`$ and $`1`$ at every other place. The map $`N_i`$ is a homomorphism since $`\sqrt{\lVert 1\rVert}=1`$ and $`\sqrt{\lVert\cdot\rVert}`$ is multiplicative.

Then, for $`t=(t_i)_{i\in P}`$ in $`R_P^\times`$,

```math
\xi_{P,k}(t)=\prod_{i\in P}\xi_f([t_i]_i)\,\bigl(\sqrt{\lVert t_i\rVert}\bigr)^k=\prod_{i\in P}\xi_f([t_i]_i)\,\lVert t_i\rVert^{k/2},
```

and $`\xi_{P,k}(t)=0`$ if $`t`$ is not a unit of $`R_P`$. The integer power $`k`$ is taken in the group $`\mathbb C^\times`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L53-L54)

```lean
/-- The multiplicative character of ∏_{w∈P} E_w that is t ↦ ξ(t)|t|^{k/2} on invertible
elements, t read as an idele, and 0 on the others. -/
def localChar (ξ : HeckeChar E) (k : ℤ) := ofUnitHom (∏ i : P, (ξ.finPart.comp (locIdele i) *
  .toHomUnits ⟨⟨(√‖·.1‖), by simp⟩, by simp⟩ ^ k).comp (Units.map (evalMonoidHom _ i)))
```
