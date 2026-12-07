---
type: definition
title: "Projection of a constant tensor to a Kummer chart letter"
status: draft
depends_on: [grh_triv_lattice, grh_diag_tensor_mk, grh_pairing_side, grh_letter_teich, grh_letter_proj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.constantAt"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "57-58"
  statement_hash: "6a4e26aff8f3"
  proof_hash: "7dcd5504bcf9"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Write $`f`$ for the chart's residue degree, $`\mathbb F_{p^f}^{\times}`$ for its group of letters, and $`q=|\mathbb F_{p^f}^{\times}|=p^f-1`$. Fix a coefficient ring $`O`$ for $`k`$ with its specified element $`\zeta\in O`$ satisfying $`\zeta^q=1`$. For a [pairing side](grh_pairing_side.md) $`S`$ over $`O`$ and a letter $`i\in\mathbb F_{p^f}^{\times}`$, write $`C_S`$ for the underlying finite free $`O`$-module of the lattice $`C`$ of $`S`$. Use the [trivial-action jump lattice](grh_triv_lattice.md) $`L^{\mathrm{triv}}_S`$, which has carrier $`C_S`$, trivial $`\Gamma`$-action, and jump set $`\{0\}`$ both at every letter and at every coefficient embedding. Its ambient module is $`M=W(C^\flat)\otimes_{\mathbb Z_p}C_S`$, where $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$ and $`W(C^\flat)`$ is the ring of $`p`$-typical Witt vectors.

Let $`[i]`$ denote the [Teichmüller lift](grh_letter_teich.md) of $`i`$ in $`W(C^\flat)`$. Define the $`W(C^\flat)`$-linear endomorphism $`T_i`$ of $`M`$ on pure tensors by $`T_i(w\otimes c)=[i]^{-1}w\otimes(\zeta c)`$. We write $`c\mapsto\mathrm{pr}_i(1\otimes c)`$ for the $`\mathbb Z_p`$-linear map $`C_S\to M`$ given by

```math
\mathrm{pr}_i(1\otimes c)=q^{-1}\sum_{n=0}^{q-1}T_i^{\,n}(1\otimes c).
```

Here $`T_i^0`$ is the identity, the powers are taken by composition, and $`q^{-1}`$ is the inverse in $`\mathbb Z_p`$ of the image of $`q`$, acting through the scalar structure on $`M`$. Equivalently, the map sends $`c`$ to $`1\otimes c`$ and then applies the [letter projection](grh_letter_proj.md) $`\mathrm{pr}_i`$ of $`L^{\mathrm{triv}}_S`$ with scalars restricted to $`\mathbb Z_p`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L57-L58)

```lean
/-- For c in C and a letter i, the image of 1⊗c in W(C^♭)⊗C under the projector to the letter i. -/
noncomputable def constantAt : S.C →ₗ[ℤ_[p]] S.trivLattice.Ambient :=
  (S.trivLattice.letterProj i).restrictScalars _ ∘ₗ DiagTensor.mk (ρ := .of _) 1
```
