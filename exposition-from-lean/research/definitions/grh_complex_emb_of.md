---
type: definition
title: "Complex embedding associated to an ℓ-adic embedding and a Galois element"
status: draft
depends_on: [grh_padic_iso]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "complexEmbOf"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "59-60"
  statement_hash: "c33686772ae9"
  proof_hash: "2b14723f8b69"
---

## Statement

Let $`E'`$ be a field and let $`\ell`$ be a prime natural number. Fix the [chosen ring isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$, where $`\overline{\mathbb Q}_\ell`$ is the chosen algebraic closure of $`\mathbb Q_\ell`$. For a unital ring homomorphism $`e\colon E'\to\overline{\mathbb Q}_\ell`$ and an element $`g`$ of the absolute Galois group $`\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, we write $`\iota_\ell^{-1}\circ g^{-1}\circ e\colon E'\to\mathbb C`$ for the associated complex embedding, the composite unital ring homomorphism. Thus it sends each $`x\in E'`$ to $`\iota_\ell^{-1}\bigl(g^{-1}(e(x))\bigr)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L59-L60)

```lean
/-- The complex embedding ι⁻¹ ∘ g⁻¹ ∘ e of E, for e: E → ℚ̄_ℓ and g in G_ℓ. -/
def complexEmbOf {ℓ} [Fact ℓ.Prime] [PadicIso ℓ] e (g : Gp ℓ) := ιℓ.symm.toRingHom.comp
    (g⁻¹.toRingHom.comp (α := E') e)
```
