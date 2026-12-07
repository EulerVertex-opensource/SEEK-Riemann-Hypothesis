---
type: lemma
title: "A continuous character of a compact group into the units of $\\overline{\\mathbb{Q}}_\\ell$ takes values of norm $1$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_the_prime]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "norm_eq_one_of_continuous"
  module: "Lib.GaloisRep.WeightCongruence.WeightCongruence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/WeightCongruence/WeightCongruence.lean"
  lines: "162-164"
  statement_hash: "ad9653a45322"
  proof_hash: "c4bf10aad03b"
---

## Statement

Let $`\ell`$ be a [prime](../definitions/grh_the_prime.md), so that $`\mathbb{Q}_\ell`$ is defined. Put $`K=\overline{\mathbb{Q}}_\ell`$, the algebraic closure of $`\mathbb{Q}_\ell`$, with its normed-field structure $`\|\cdot\|\colon K\to\mathbb{R}`$. Let $`H`$ be a group with a topology (no topological-group axiom is assumed) such that $`H`$ is compact. Let $`\psi\colon H\to K^\times`$ be a group homomorphism into the unit group $`K^\times`$, where $`K^\times`$ carries the standard unit topology (the subspace topology of $`K\times K^{\mathrm{op}}`$ via $`u\mapsto(u,u^{-1})`$). Assume $`\psi`$ is continuous. Then for every $`g\in H`$,

```math
\|\psi(g)\|=1,
```

where $`\psi(g)`$ denotes the underlying element of $`K`$ of the unit $`\psi(g)`$.

## Proof

Let $`v\colon K^\times\to K`$ be the map $`u\mapsto u`$ that sends a unit to its underlying field element.

**Step 1: a maximum is attained.** The map $`v\colon K^\times\to K`$ is continuous because it is the restriction of the first projection in the definition of the unit topology. The norm $`K\to\mathbb{R}`$ is continuous. Hence

```math
f:=\|\cdot\|\circ v\circ\psi\colon H\to\mathbb{R},\qquad f(x)=\|\psi(x)\|,
```

is continuous. $`H`$ is compact. It is nonempty because it is a group and contains $`1`$. A continuous real function on a nonempty compact space attains its maximum. So there is $`a\in H`$ with

```math
\|\psi(x)\|\le\|\psi(a)\|\quad\text{for all }x\in H. \qquad\text{(1)}
```

**Step 2: $`\|\psi(a)\|>0`$.** $`\psi(a)`$ is a unit of the field $`K`$, hence nonzero. So $`\|\psi(a)\|>0`$.

**Step 3: upper bound.** Fix $`g\in H`$. Apply (1) to $`x=ag`$. Since $`\psi`$ is a homomorphism and the norm is multiplicative,

```math
\|\psi(a)\|\,\|\psi(g)\|=\|\psi(ag)\|\le\|\psi(a)\|.
```

Dividing by $`\|\psi(a)\|>0`$ gives $`\|\psi(g)\|\le 1`$.

**Step 4: lower bound.** Apply (1) to $`x=a g^{-1}`$. Since $`\psi(ag^{-1})=\psi(a)\psi(g)^{-1}`$ and $`\|\cdot\|`$ is multiplicative on the field $`K`$,

```math
\frac{\|\psi(a)\|}{\|\psi(g)\|}=\|\psi(ag^{-1})\|\le\|\psi(a)\|.
```

$`\psi(g)\neq0`$ because it is a unit, so $`\|\psi(g)\|>0`$. Multiplying by $`\|\psi(g)\|`$ and dividing by $`\|\psi(a)\|>0`$ gives $`1\le\|\psi(g)\|`$.

**Step 5.** Steps 3 and 4 give $`\|\psi(g)\|\le1\le\|\psi(g)\|`$. Hence $`\|\psi(g)\|=1`$ by antisymmetry of $`\le`$ on $`\mathbb{R}`$. $`\qquad\blacksquare`$

The argument uses only compactness, continuity, multiplicativity of the norm, and nonvanishing of units. It does not use ultrametricity or any property of $`\ell`$ beyond the normed-field structure on $`K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/WeightCongruence/WeightCongruence.lean#L162-L164)

```lean
lemma norm_eq_one_of_continuous [CompactSpace H] {ψ : H →* (PadicAlgCl ℓ)ˣ} (h : Continuous ψ)
    g : ‖(ψ g).1‖ = 1 := have ⟨a, b⟩ := (continuous_val.comp h).norm.exists_forall_ge (by simp)
  by simpa [field, antisymm_iff] using max_le (b (a * g)) (b (a / g))
```
