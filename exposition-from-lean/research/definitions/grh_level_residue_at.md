---
type: definition
title: "Reduction from the level residue ring at a chosen or twist place"
status: draft
depends_on: [grh_level_places, grh_level_modulus]
uses_definitions: [grh_modulus_residue]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "levelResidueAt"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "150-151"
  statement_hash: "f65dd451cb56"
  proof_hash: "77375e16ff7d"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. Let $`S`$ be a [datum of chosen and twist places](grh_level_places.md), consisting of two finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ and two families of finite places $`w_{\mathrm{ch}}`$ and $`w_{\mathrm{tw}}`$ indexed by them, respectively. Write $`i\mapsto w_i`$ for the combined family on $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$. It is required that the places $`w_i`$ are apart: this family is injective and $`\overline{w_i}\ne w_j`$ for every pair of indices $`i,j`$, where $`\overline{w_i}`$ denotes complex conjugation of the place.

Let $`c\in\mathbb N`$ satisfy $`c\ge 1`$. For a finite place $`w`$, let $`\mathfrak p_w`$ be its corresponding nonzero prime ideal in $`\mathcal O_E`$. Set

```math
M=\prod_{j\in I_{\mathrm{ch}}}\mathfrak p_{w_{\mathrm{ch}}(j)},\qquad Q=\prod_{j\in I_{\mathrm{tw}}}\mathfrak p_{w_{\mathrm{tw}}(j)}.
```

An empty product is the unit ideal. The [level modulus](grh_level_modulus.md) $`\mathfrak m_S(c)`$ uses the default choice that includes the twist factor, so its ideal is $`M^cQ`$.

For $`i\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, let $`E_{w_i}`$ be the completion at $`w_i`$ and let $`k_{w_i}`$ be the residue field of its ring of integers $`\mathcal O_{E_{w_i}}`$, with maximal ideal $`\mathfrak m_{w_i}`$. With $`\mathfrak m=\mathfrak m_S(c)`$, we write $`\mathrm{red}_{\mathfrak m,i}`$ for the unital ring homomorphism defined by

```math
\mathrm{red}_{\mathfrak m,i}\colon \mathcal O_E/(M^cQ)\longrightarrow k_{w_i}=\mathcal O_{E_{w_i}}/\mathfrak m_{w_i},\qquad x+M^cQ\longmapsto x+\mathfrak m_{w_i},
```

where $`x`$ on the right denotes the image of the representative $`x\in\mathcal O_E`$ in $`\mathcal O_{E_{w_i}}`$. This is the map induced on the quotient by the canonical reduction map $`\mathcal O_E\to k_{w_i}`$. One has $`M^cQ\subseteq\mathfrak p_{w_i}`$ because $`w_i`$ [is a place of the level modulus](../assets/grh_places_level_modulus.md), and $`\mathfrak p_{w_i}`$ is the kernel of that reduction map because an integer reduces to zero exactly when it lies in $`\mathfrak p_{w_i}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L150-L151)

```lean
/-- For a place i among the chosen and twist places, the reduction homomorphism from the residue
ring modulo M^c·Q (c ≥ 1) to the residue field at that place. -/
noncomputable abbrev levelResidueAt {S : LevelPlaces E} {c : ℕ} [NeZero c] i :=
  modulusResidue (S.levelModulus c) (places_levelModulus.ge ⟨i, rfl⟩)
```
