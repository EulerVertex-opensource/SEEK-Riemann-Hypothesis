---
type: definition
title: "Defining identity for a local Artin homomorphism"
status: draft
depends_on: [grh_class_of_inv, grh_cyclic_class, grh_of_base, grh_is_class_of_inv, grh_h2, grh_frac_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLocalArtin"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "82-84"
  statement_hash: "0b77dc0c3c9b"
  proof_hash: "2c761135b525"
uses_definitions: []
---

## Statement

Let $`\Gamma`$ be a topological group acting on a field $`\Omega`$ by ring automorphisms. Let $`K`$ and $`L`$ be fields equipped with algebra maps to $`\Omega`$, and let $`A`$ be a valuation subring of $`\Omega`$. Assume that the $`\Gamma`$-action commutes with scalar multiplication by $`L`$. Let $`\Gamma^{\mathrm{ab}}_{\mathrm{top}}=\Gamma/\overline{[\Gamma,\Gamma]}`$, and let $`f\colon L^\times\to\Gamma^{\mathrm{ab}}_{\mathrm{top}}`$ be a group homomorphism.

Write $`M`$ for $`\Omega^\times`$ in additive notation with the discrete topology and the induced $`\Gamma`$-action. Let $`\mathrm{inv}_A^{-1}\colon\mathbb Q/\mathbb Z\to H^2(\Gamma,M)`$ be the [chosen inverse invariant map](grh_class_of_inv.md) for $`\Gamma`$, $`K`$ and $`A`$. By definition it is chosen among additive homomorphisms that are [inverse invariant maps](grh_is_class_of_inv.md) at $`A`$ if any exist. Otherwise it is an arbitrary additive homomorphism $`\mathbb Q/\mathbb Z\to H^2(\Gamma,M)`$. Here $`H^2(\Gamma,M)`$ is the [second continuous cohomology](grh_h2.md), the quotient of continuous $`2`$-cocycles by coboundaries of continuous $`1`$-cochains.

We say that $`f`$ is a local Artin homomorphism for $`K`$ at $`A`$ if and only if, for every continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ with discrete target and every $`x\in L^\times`$,

```math
\mathrm{inv}_A^{-1}\bigl(\chi^{\mathrm{ab}}(f(x))\bigr)
= -\,\delta\chi\cup w_x= -\bigl[(g,h)\mapsto \lfloor \{\chi(g)\}+\{\chi(h)\}\rfloor\,w_x\bigr]
\quad\text{in }H^2(\Gamma,M).
```

Here $`\chi^{\mathrm{ab}}\colon\Gamma^{\mathrm{ab}}_{\mathrm{top}}\to\mathbb Q/\mathbb Z`$ is the homomorphism induced by $`\chi`$, with values written additively. The element $`w_x\in M^\Gamma`$ is the image of $`x`$ under the [map on units](grh_of_base.md) $`L^\times\to(\Omega^\times)^\Gamma`$ induced by $`L\to\Omega`$, written additively. The function $`a\mapsto\{a\}`$ assigns to each class in $`\mathbb Q/\mathbb Z`$ its unique [rational representative](grh_frac_rep.md) in $`[0,1)`$. The floor is the integer carry, acting on $`w_x`$ by integer scalar multiplication, and the brackets denote the cohomology class of the displayed cocycle, the [cyclic class](grh_cyclic_class.md) $`\delta\chi\cup w_x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L82-L84)

```lean
/-- The homomorphism f : L^× → Γ^ab satisfies χ(f x) = −inv(δχ ∪ x) for all characters χ and all
x, inv the local invariant; for L = K, the local Artin map. -/
def IsLocalArtin {L} [Field L] [Algebra L Ω] [SMulCommClass Γ L Ω] (f :
  Lˣ →* TopologicalAbelianization Γ) := ∀ χ x, classOfInv Γ K A
  (QZChar.abelianLift χ (f x)).toAdd = -cyclicClass _ χ (DiscreteUnits.ofBase _ Ω (.ofMul x))
```
