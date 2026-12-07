---
type: definition
title: "Block loss modulo a power of a prime"
status: draft
depends_on: [grh_obeying_cocycles, grh_obeying, grh_crys_rels, grh_crys_cocycles]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "blockLoss"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "47-48"
  statement_hash: "794f39167ac3"
  proof_hash: "9fba800b506d"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime, let $`n`$ be a finite index set, and let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Write $`G=\mathrm{Gal}(\Omega/E)`$ and let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure of $`\mathbb Q_\ell`$. Fix a monoid homomorphism $`u\colon G\to\mathrm{Mat}_{n\times n}(O)`$, with matrix multiplication on the target. Let $`X`$ be any set, let $`\sigma`$ be a finite index set, let $`w=(w_x)_{x\in X}`$ be a family of monoid homomorphisms $`w_x\colon G\to\mathrm{Mat}_{\sigma\times\sigma}(O)`$, and let $`M\in\mathbb N`$. Set $`B=O/\ell^M O`$, with $`\ell^M`$ viewed in $`O`$. This includes $`M=0`$, when $`B`$ is the zero ring.

Let $`S`$ be the $`O`$-submodule of functions $`c\colon G\to B^n`$ satisfying the cocycle identity $`c(gh)=c(g)+u(g)c(h)`$ for all $`g,h\in G`$. In addition, require every $`c\in S`$ to satisfy

```math
\sum_{g\in G}\theta(g)c(g)=0
```

for every finitely supported $`\theta\colon G\to O`$ such that $`\sum_{g\in G}\theta(g)(w_x(g)-I_\sigma)=0`$ in $`\mathrm{Mat}_{\sigma\times\sigma}(O)`$ for every $`x\in X`$. The cocycle identity here uses the action of $`O`$ on $`B`$ and imposes no continuity condition. Thus $`S`$ is the module $`Z^1_w(u,O/\ell^M)`$ of [cocycles obeying the relations](grh_obeying_cocycles.md) from $`w`$.

For each finite place $`v`$ of $`E`$ whose prime ideal contains $`\ell`$, let $`D_v\subseteq G`$ be the stabilizer of the chosen valuation subring of $`\Omega`$ above $`v`$. Let $`Z^1_f(D_v,u)`$ be the $`O`$-submodule of [crystalline cocycles](grh_crys_cocycles.md) for the action of $`D_v`$ on $`O^n`$ through the restriction of $`u`$. Let $`T`$ be the $`O`$-submodule of functions $`c\colon G\to B^n`$ such that, for every such $`v`$ and every finitely supported $`f\colon D_v\to\mathrm{Mat}_{n\times n}(O)`$ satisfying

```math
\sum_{g\in D_v} f(g)z(g)=0\quad\text{in }O^n\quad\text{for every }z\in Z^1_f(D_v,u),
```

one has $`\sum_{g\in D_v} f(g)c(g)=0`$ in $`B^n`$. These relations, extended by zero, are the [crystalline relations](grh_crys_rels.md) $`\mathrm{Rel}_f(u)`$. The evaluation of $`c`$ here uses the inclusion $`D_v\subseteq G`$, which extends each relation by zero to $`G`$.

The block loss is the extended natural number, given by the relative length of $`S`$ and $`T`$,

```math
\mathrm{loss}_{\mathrm{blk}}(u,w;M)=\mathrm{length}_O\bigl(S/(S\cap T)\bigr)\in\mathbb N\cup\{\infty\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L47-L48)

```lean
/-- The loss of the block u modulo ℓ^M: the length of the cocycles obeying the relations among
the w_x(g) − 1, modulo those that obey `crysRels`. -/
abbrev blockLoss {X σ} [Fintype σ] (w : X → Gal(Ω/E) →* Matrix σ σ O) (M : ℕ) := relLength
    (obeyingCocycles w u (ℓ ^ M)) (obeying (crysRels u) _)
```
