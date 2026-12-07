---
type: definition
title: "Locally constant cocycles vanishing on a subset of the absolute Galois group"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vanishingCocycles"
  module: "Lib.Cyclotomic.Kolyvagin.Components"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/Components.lean"
  lines: "22-24"
  statement_hash: "cb623b8aea73"
  proof_hash: "89f6e0ee474a"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$ and put $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$. Let $`O`$ be a commutative ring, let $`\chi:G\to O^\times`$ be a monoid homomorphism, let $`B`$ be an $`O`$-module, and let $`s\subseteq G`$. Write $`\overline{\chi(g)}\in O`$ for the ring element underlying the unit $`\chi(g)`$.

We write $`Z^1(G,B(\chi))^{s=0}`$ for the $`O`$-submodule of the function module $`G\to B`$ whose elements are the functions $`x:G\to B`$ that are locally constant with respect to the topology on $`G`$ and satisfy both conditions below.

```math
\forall g,h\in G,\qquad x(gh)=x(g)+\overline{\chi(g)}\cdot x(h).
```

```math
\forall g\in s,\qquad x(g)=0.
```

Here $`\cdot`$ denotes the scalar action of $`O`$ on $`B`$. The submodule is the intersection of $`C_{\mathrm{lc}}(G,B)`$, the submodule of locally constant functions, with the submodule defined by the two displayed conditions. It contains the zero function and is closed under pointwise addition and pointwise multiplication by scalars in $`O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/Components.lean#L22-L24)

```lean
/-- The O-module of locally constant maps x : Gal(Ω/ℚ) → B with x(gh) = x(g) + χ(g)x(h) (cocycles
for the character χ) that vanish on the set s. -/
noncomputable def vanishingCocycles (χ : Gal(Ω/ℚ) →* Oˣ) B [AddCommGroup B] [Module O B] (s :
  Set _) := locConst (O := O) B ⊓ ⟨⟨⟨{x | (∀ g h, x (g * h) = x g + (χ g).1 • x h) ∧ ∀ g ∈ s,
  x g = 0}, by simp_all; grind⟩, by simp⟩, by simp_all [smul_comm (χ _).1]⟩
```
