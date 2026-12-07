---
type: definition
title: "Ring homomorphism from the complex numbers to the p-adic complex field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "complexToCp"
  module: "Lib.ClassField.Places.UnramifiedCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/UnramifiedCharacters.lean"
  lines: "44-44"
  statement_hash: "daaf57def18c"
  proof_hash: "269beadd3daa"
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`\iota:\mathbb C\simeq\overline{\mathbb Q}_p`$ be a ring isomorphism onto the fixed algebraic closure of $`\mathbb Q_p`$. Write $`\kappa_p:\overline{\mathbb Q}_p\to\mathbb C_p`$ for the canonical algebra map. We write $`j_\iota`$ for the ring homomorphism $`\mathbb C\to\mathbb C_p`$ with underlying function

```math
j_\iota(z)=\kappa_p(\iota(z))\qquad(z\in\mathbb C).
```

It preserves zero, one, addition, and multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/UnramifiedCharacters.lean#L44-L44)

```lean
/-- The ring homomorphism from ℂ to ℂ_p obtained by composing an isomorphism ι from ℂ onto the
algebraic closure of ℚ_p with the inclusion into ℂ_p. -/
noncomputable abbrev complexToCp (ι : ℂ ≃+* PadicAlgCl p) := (algebraMap _ ℂ_[p]).comp ι.toRingHom
```
