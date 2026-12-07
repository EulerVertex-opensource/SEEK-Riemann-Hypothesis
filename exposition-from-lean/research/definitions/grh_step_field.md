---
type: definition
title: "Fixed field of the symmetrised character"
status: draft
depends_on: [grh_symmetrise]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZChar.stepField"
  module: "Lib.GaloisRep.Main.AttachedDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDeterminant.lean"
  lines: "29-29"
  statement_hash: "159acc662efb"
  proof_hash: "1dc3a198d749"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$. Write $`G=\mathrm{Gal}(\Omega/E)`$ with its profinite topology. Let $`\chi\colon G\to\mathbb Q/\mathbb Z`$ be a continuous homomorphism to the additive group $`\mathbb Q/\mathbb Z`$ with the discrete topology. For the chosen complex conjugation $`c`$ on $`\Omega`$, write $`g^c=cgc`$, viewed as an element of $`G`$.

We write $`\Omega^{\ker(\chi+\chi^c)}`$ for the intermediate field of $`\Omega/E`$ that is the fixed field of the kernel of the [symmetrized character](grh_symmetrise.md) $`\chi+\chi^c\colon g\mapsto\chi(g)+\chi(g^c)`$. Explicitly,

```math
\Omega^{\ker(\chi+\chi^c)}=\{x\in\Omega\mid \forall g\in G,\ \chi(g)+\chi(g^c)=0\text{ in }\mathbb Q/\mathbb Z\ \Longrightarrow\ g(x)=x\}.
```

Its field operations are inherited from $`\Omega`$, and it contains the image of $`E`$ under the chosen embedding.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDeterminant.lean#L29-L29)

```lean
/-- The extension of the CM field E inside Ω cut out by the character g ↦ χ(g) + χ(g^c), that
is, the fixed field of its kernel. -/
noncomputable abbrev QZChar.stepField := fixedFieldOf (ker (symmetrise χ))
```
