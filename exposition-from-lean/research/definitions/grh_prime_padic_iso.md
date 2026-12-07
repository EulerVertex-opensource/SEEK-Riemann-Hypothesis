---
type: definition
title: "Choices of field isomorphisms from the complex numbers to the algebraic closures of the p-adic fields, indexed by primes"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "PrimePadicIso"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "17-17"
  statement_hash: "4f77c19f046c"
  proof_hash: "f92fcae5dd1a"
---

## Statement

We write $`\mathcal I`$ for the set of pairs consisting of a prime number together with a ring isomorphism from the complex numbers onto an algebraic closure of the corresponding $`p`$-adic field.

Scope and conventions: $`\mathbb{P}`$ denotes the set of prime numbers $`\{p\in\mathbb{N} : p \text{ prime}\}`$. For $`p\in\mathbb{P}`$, $`\mathbb{Q}_p`$ is the field of $`p`$-adic numbers and $`\overline{\mathbb Q}_p`$ is a fixed algebraic closure of $`\mathbb{Q}_p`$ (not completed). A ring isomorphism $`\mathbb{C} \simeq_{\text{ring}} \overline{\mathbb Q}_p`$ is a bijective map preserving addition, multiplication, $`0`$ and $`1`$, with no continuity or $`\mathbb{Q}`$-algebra compatibility requirement beyond what ring maps automatically satisfy.

Definition (disjoint union over the primes):

```math
\mathcal I \;:=\; \coprod_{p\in\mathbb{P}} \left(\mathbb{C} \simeq_{\text{ring}} \overline{\mathbb Q}_p\right),
```

so an element is a pair $`(p,\varphi)`$ with $`p`$ a prime and $`\varphi:\mathbb{C}\to\overline{\mathbb Q}_p`$ a ring isomorphism. No claim is made here that $`\mathcal I`$ is nonempty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/Heights.lean#L17-L17)

```lean
abbrev PrimePadicIso := Σ l : Nat.Primes, ℂ ≃+* PadicAlgCl l
```
