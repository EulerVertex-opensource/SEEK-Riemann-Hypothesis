---
type: definition
title: "Local Galois action at a valuation subring"
status: draft
depends_on: [grh_is_pro_galois]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLocalGalois"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "61-65"
  statement_hash: "268cf9290abe"
  proof_hash: "d478195aae19"
---

## Statement

Let $`K`$ and $`\Omega`$ be fields, let $`\Omega`$ be a $`K`$-algebra with structure map $`\iota\colon K\to\Omega`$, and let $`\Gamma`$ be a group equipped with a topology and an action on $`\Omega`$ by ring automorphisms. Fix a valuation subring $`A`$ of $`\Omega`$. Write $`R=A\cap K=\iota^{-1}(A)`$ for the valuation subring of $`K`$ below $`A`$, obtained by pulling back the valuation of $`A`$ along $`\iota`$, and write $`\mathfrak m_R`$ for its maximal ideal. We say that $`\Gamma=\mathrm{Gal}(\Omega/K)`$ is a local Galois group at $`A`$ if the following conditions hold.

- $`\Gamma`$ is a [profinite Galois group](grh_is_pro_galois.md) of $`\Omega/K`$. This requires that $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$ for the given action, that $`\Omega/K`$ is Galois, that $`\Gamma`$ is a compact, totally disconnected topological group, and that for every $`x\in\Omega`$ the stabilizer $`\{g\in\Gamma : g\cdot x=x\}`$ is open in $`\Gamma`$.
- The field $`\Omega`$ is algebraically closed and has characteristic zero.
- For every $`g\in\Gamma`$, we have $`g\in D_A`$, where $`D_A=\{h\in\Gamma : h\cdot A=A\}`$ is the decomposition group of $`A`$ and $`h\cdot A=\{h\cdot a : a\in A\}`$.
- The ring $`R`$ is a discrete valuation ring.
- The residue field $`R/\mathfrak m_R`$ is finite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L61-L65)

```lean
/-- Γ = Gal(Ω/K) with Ω algebraically closed of characteristic 0 stabilises A, and A ∩ K is a
discrete valuation ring with finite residue field: K is a henselian local field. -/
class IsLocalGalois (A : outParam (ValuationSubring Ω)) [TopologicalSpace Γ] extends IsProGalois Γ K
  Ω, IsAlgClosed Ω, CharZero Ω where
  mem_decompGroup g : g ∈ decompGroup Γ A
  dvr : IsDiscreteValuationRing (valRingBelow K A)
  finite_residue : Finite (IsLocalRing.ResidueField (valRingBelow K A))
```
