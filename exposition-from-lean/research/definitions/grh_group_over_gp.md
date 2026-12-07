---
type: definition
title: "A group with a homomorphism to the absolute Galois group of the p-adic numbers with open image"
status: draft
depends_on: [grh_over_gp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GroupOverGp"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "21-21"
  statement_hash: "f3d12d195988"
  proof_hash: "f3d12d195988"
---

## Statement

Let $`p\in\mathbb N`$ be prime and set $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. A group over $`G_p`$ is a group $`\Gamma`$ with a homomorphism $`j\colon\Gamma\to G_p`$ of open image, bundled as one object. It consists of three pieces of data. The first is an underlying set $`\Gamma`$. The second is a group structure on $`\Gamma`$. The third is a structure of a [group with a homomorphism](grh_over_gp.md) to $`G_p`$ with open image on $`\Gamma`$, consisting of a group homomorphism $`j\colon \Gamma\to G_p`$ together with the requirement that its image $`j(\Gamma)=\{j(g)\mid g\in \Gamma\}`$ be open in $`G_p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L21-L21)

```lean
/-- A group G with a homomorphism j onto an open subgroup of G_p = Gal(Q̄_p over Q_p), bundled
as one object. -/
class GroupOverGp (p : outParam ℕ) [Fact p.Prime] where (G) [group : Group G] [overGp : OverGp G p]
```
