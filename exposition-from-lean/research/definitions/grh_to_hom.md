---
type: definition
title: "The group homomorphism associated to a continuous character"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZChar.toHom"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "42-42"
  statement_hash: "1963ea8a23c8"
  proof_hash: "7125d9461c0b"
---

## Statement

Let $`\Gamma`$ be a group equipped with a topology, and let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be continuous for the discrete topology on $`\mathbb Q/\mathbb Z`$ and satisfy $`\chi(gh)=\chi(g)+\chi(h)`$ for all $`g,h\in\Gamma`$. We write $`\chi`$ also for the group homomorphism from $`\Gamma`$ to $`\mathbb Q/\mathbb Z`$ written multiplicatively. In this notation the product of two classes $`a,b`$ is the class $`a+b`$, and the identity is the class $`0`$. Its underlying function is

```math
g\longmapsto\chi(g)\in\mathbb Q/\mathbb Z\ \ (\text{written multiplicatively})\qquad(g\in\Gamma).
```

It preserves multiplication by the character law, and it preserves the identity because $`\chi(1)=\chi(1)+\chi(1)`$ gives $`\chi(1)=0`$ by cancellation. Continuity is part of the input character. The output is an ordinary group homomorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L42-L42)

```lean
/-- A continuous character χ : Γ → ℚ/ℤ as a group homomorphism to ℚ/ℤ written multiplicatively. -/
def QZChar.toHom := MonoidHom.mk' (Multiplicative.ofAdd <| χ.1 ·) χ.2.2
```
