---
type: definition
title: "Groups over the absolute Galois group of $\\mathbb{Q}_p$ with open image"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "OverGp"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "16-17"
  statement_hash: "1d0ca126391f"
  proof_hash: "6088224ca728"
---

## Statement

Let $`\Gamma`$ be a group and let $`p\in\mathbb{N}`$ be prime. Write $`G_p=\mathrm{Gal}(\overline{\mathbb{Q}}_p/\mathbb{Q}_p)`$, where $`\overline{\mathbb{Q}}_p`$ is the fixed algebraic closure of $`\mathbb{Q}_p`$. We say that $`\Gamma`$ is a group over $`G_p`$ if it comes with a group homomorphism $`j\colon\Gamma\to G_p`$ whose image $`\{j(\gamma)\mid\gamma\in\Gamma\}`$ is open in $`G_p`$. The prime $`p`$ is determined by $`\Gamma`$ together with this structure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L16-L17)

```lean
/-- A group Γ together with a homomorphism j from Γ to G_p = Gal(Q̄_p over Q_p) whose image is
open. -/
class OverGp Γ (p : outParam ℕ) [Fact p.Prime] [Group Γ] where
  (toGp : Γ →* Gp p) isOpen_range : Fact (IsOpen (SetLike.coe toGp.range))
```
