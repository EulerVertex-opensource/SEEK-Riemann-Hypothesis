---
type: definition
title: "Tame generator at a valuation subring for a given exponent"
status: draft
depends_on: [grh_of_base, grh_root_pow_hom, grh_is_pro_galois]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameGeneratorFor"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "20-21"
  statement_hash: "7cedfdf8c057"
  proof_hash: "d22a3471aeda"
uses_definitions: [grh_closure_place, grh_inertia_group]
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding $`\iota:K\hookrightarrow\Omega`$. Let $`G`$ be a group equipped with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ [is a profinite Galois group](grh_is_pro_galois.md) of $`\Omega/K`$ with open stabilizers. Thus the action realizes $`G`$ as the Galois group of the Galois extension $`\Omega/K`$, the topology makes $`G`$ a compact, totally disconnected topological group, and the stabilizer of every element of $`\Omega`$ is open. Fix $`m\in\mathbb N`$ with $`m\ne 0`$, a valuation subring $`A\in\mathrm{Spv}(\Omega)`$ (allowing $`A=\Omega`$, the trivial valuation; see valuation subrings of $`\Omega`$), and $`\gamma\in G`$. Write $`\lvert\cdot\rvert_A`$ for the multiplicative valuation attached to $`A`$ and $`\mathfrak m_A`$ for its maximal ideal. Let $`\zeta_m\in\Omega^\times`$ be the image of $`1\in\mathbb Z/m\mathbb Z`$ under the [chosen isomorphism](grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$ of $`\mathbb Z/m\mathbb Z`$ onto the $`m`$-th roots of unity. This homomorphism is injective and has image the group of $`m`$-th roots of unity.

We say that $`\gamma`$ is a tame generator at $`A`$ for the exponent $`m`$ if both of the following conditions hold.

1. $`\gamma(A)=A`$, and $`\gamma(x)-x\in\mathfrak m_A`$ for every $`x\in A`$. This is membership in the inertia group $`I_A`$.
2. There exist $`\pi\in K^\times`$ and $`y\in\Omega^\times`$ such that

```math
\bigl(\forall x\in K,\quad \lvert\iota(x)\rvert_A<1\ \Longleftrightarrow\ \lvert\iota(x)\rvert_A\le \lvert\iota(\pi)\rvert_A\bigr),\qquad
y^m=\iota(\pi),\qquad
\frac{\gamma(y)}{y}=\zeta_m.
```

The first clause says that $`\pi`$ is a uniformiser for $`\lvert\cdot\rvert_A`$ on $`K`$. The equation for $`y^m`$ uses the image of $`\pi`$ under the [inclusion](grh_of_base.md) $`K^\times\hookrightarrow(\Omega^\times)^G`$ into the $`G`$-invariant units of $`\Omega`$. When the unit group $`\Omega^\times`$ is written additively, multiplication by $`m`$ represents taking the $`m`$-th power and subtracting $`y`$ from its translate represents the quotient $`\gamma(y)/y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L20-L21)

```lean
/-- γ lies in inertia at A, and γy/y = `rootPowHom` 1 for some m-th root y of some uniformiser π of
K for A. -/
def IsTameGeneratorFor (A : ClosurePlace) γ := γ ∈ inertiaGroup G A ∧ ∃ π y, IsUniformiser A (π :
  Kˣ).1 ∧ m • y = ↑(DiscreteUnits.ofBase G Ω (.ofMul π)) ∧ unitsRep γ y - y = (rootPowHom Ω m).1 1
```
