---
type: definition
title: "Submodule of cocycles satisfying the linear relations from the family $u$"
status: draft
depends_on: [grh_obeying, grh_cocycle_rels]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "obeyingCocycles"
  module: "New.Selmer.BlocksAndCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/BlocksAndCocycles.lean"
  lines: "16-17"
  statement_hash: "daaf4cfbadef"
  proof_hash: "c55bf20c9ca6"
---

## Statement

Let $`O`$ be a commutative ring, $`G`$ a group, $`\sigma`$ and $`d`$ finite index sets, and $`X`$ an indexing set. Let $`u=(u_x)_{x\in X}`$ be a family of monoid homomorphisms $`u_x\colon G\to\mathrm{Mat}_{\sigma\times\sigma}(O)`$, and let $`\rho\colon G\to\mathrm{Mat}_{d\times d}(O)`$ be a monoid homomorphism, with matrix multiplication in both targets. For $`a\in O`$, set $`B=O/aO`$, the quotient by a principal ideal. We write $`Z^1_u(\rho,O/a)`$ for the $`O`$-submodule of the space of all functions $`c\colon G\to B^d`$ with pointwise module operations consisting of those $`c`$ satisfying both of the following conditions.

- For every $`g,h\in G`$,

  $`\displaystyle c(gh)=c(g)+\rho(g)c(h),`$

  where the entries of $`\rho(g)`$ act on $`B`$ through the quotient map $`O\to B`$.
- For every finitely supported function $`\theta\colon G\to O`$ such that

  $`\displaystyle \sum_{g\in\mathrm{supp}(\theta)}\theta(g)\bigl(u_x(g)-I_\sigma\bigr)=0 \quad\text{in }\mathrm{Mat}_{\sigma\times\sigma}(O)\text{ for every }x\in X,`$

  one has

  $`\displaystyle \sum_{g\in\mathrm{supp}(\theta)}\theta(g)c(g)=0 \quad\text{in }B^d.`$

Here $`I_\sigma`$ is the identity matrix indexed by $`\sigma`$, and the scalars in the last sum act through $`O\to B`$. The condition on $`\theta`$ is vacuous when $`X`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/BlocksAndCocycles.lean#L16-L17)

```lean
/-- The cocycles c: G → (O/a)^d for ρ, continuous or not, with Σθ(g)c(g) = 0 for every finitely
supported θ: G → O such that Σθ(g)(u_x(g) − 1) = 0 for all x. -/
def obeyingCocycles (a : O) := obeying (cocycleRels ρ) (QuotSpan a) ⊓
  ⨅ θ ∈ (linearCombination O fun g ↦ (u · g - 1)).ker, ((bilinearCombination O O).flip θ).ker
```
