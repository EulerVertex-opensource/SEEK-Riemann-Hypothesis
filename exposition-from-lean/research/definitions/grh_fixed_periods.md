---
type: definition
title: "Periods fixed along a filter"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "fixedPeriods"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "41-42"
  statement_hash: "f5931d7b75d3"
  proof_hash: "2883a018e78a"
---

## Statement

Let $`p\in\mathbb N`$ be prime and write $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ for the absolute Galois group of $`\mathbb Q_p`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ whose image is open in $`G_p`$. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and $`T`$ an additive commutative group equipped with an $`R`$-module structure and a $`\mathbb Z_p`$-module structure compatible through $`\mathbb Z_p\to R`$. Fix an $`R`$-linear representation $`\rho`$ of $`\Gamma`$ on $`T`$.

Let $`B`$ be a commutative $`\mathbb Z_p`$-algebra equipped with an action of $`G_p`$ by unital ring endomorphisms that commutes with $`\mathbb Z_p`$-scalar multiplication. For each $`g\in\Gamma`$, let $`A_g`$ be the $`\mathbb Z_p`$-linear endomorphism of $`B\otimes_{\mathbb Z_p}T`$ defined on pure tensors by

```math
A_g(b\otimes t)=(j(g)\cdot b)\otimes\rho(g)(t).
```

For any filter $`F`$ on $`\Gamma`$, we write $`(B\otimes_{\mathbb Z_p}T)^{F}`$ for the set of periods fixed along $`F`$:

```math
(B\otimes_{\mathbb Z_p}T)^{F}=\bigl\{x\in B\otimes_{\mathbb Z_p}T\mid \{g\in\Gamma\mid A_g(x)=x\}\in F\bigr\}.
```

Thus each element belongs to the set exactly when it is fixed for $`F`$-almost all $`g`$. For the bottom filter, every element of the tensor product belongs to the set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L41-L42)

```lean
/-- For a filter F on Γ, the set of elements of B⊗T (over Z_p) fixed by j(g)⊗ρ(g) for F-almost
all g. -/
def fixedPeriods [MulSemiringAction (Gp p) B] [SMulCommClass (Gp p) ℤ_[p] B] F :=
  {x | ∀ᶠ g in F, tensorAction B (toGp g) (ρ g) x = x}
```
