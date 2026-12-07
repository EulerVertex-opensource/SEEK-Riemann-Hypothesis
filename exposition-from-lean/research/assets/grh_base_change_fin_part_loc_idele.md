---
type: lemma
title: "Base change on local units at a split finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_base_change_u1_gl1, grh_has_weight, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.baseChange_finPart_locIdele"
  module: "Lib.ClassField.HeckeCharacter.SplittingCharOnU1"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/SplittingCharOnU1.lean"
  lines: "34-37"
  statement_hash: "18b322579a79"
  proof_hash: "f0ce8f1fb27d"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`w`$ be a finite place of $`E`$, and let $`\mu`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on the norm-one points coming from $`E`$. Let $`e`$ assign an integer to each infinite place, and let $`\psi=(\psi_u)_u`$ be a family of complex-valued multiplicative characters of the residue fields $`k_u`$ of the completions $`E_u`$, with the characters extended by zero at zero. Assume that $`\mu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$, so that $`\psi_u`$ is trivial for all but finitely many $`u`$ and, on norm-one adeles with integral finite part, $`\mu`$ is given by the product of the infinite components raised to the powers $`e`$ and the finite residue-character factors $`\psi_u`$.

Assume that the conjugate place $`\bar w`$ is distinct from $`w`$ and that $`\psi_{\bar w}`$ is the trivial multiplicative character. Then for every $`x\in E_w^\times`$ with multiplicative valuation $`v_w(x)=1`$,

```math
\mathrm{BC}(\mu)_f\bigl([x]_w\bigr)=\psi_w(x\bmod w).
```

Here $`\mathrm{BC}(\mu)(y)=\mu(y/\bar y)`$ is the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) of $`\mu`$, its finite part $`\mathrm{BC}(\mu)_f`$ is its restriction to finite ideles embedded with infinite components equal to $`1`$, and $`[x]_w`$ is the finite idele with component $`x`$ at $`w`$ and $`1`$ at every other finite place. The reduction $`x\bmod w`$ is taken in the residue field of the valuation ring of $`E_w`$, and the equality is in $`\mathbb C`$.

## Proof

Let $`y`$ be the idele with component $`x`$ at $`w`$ and $`1`$ elsewhere. Since $`\bar w\ne w`$, the norm-one adele $`z=y/\bar y`$ has archimedean part $`1`$, component $`x`$ at $`w`$, the inverse of the conjugate of $`x`$ at $`\bar w`$, and $`1`$ elsewhere; its finite part is integral because $`v_w(x)=1`$. The weight formula gives $`\mathrm{BC}(\mu)_f([x]_w)=\mu(z)=\psi_w(x\bmod w)\,\psi_{\bar w}(\cdot)=\psi_w(x\bmod w)`$, since $`\psi_{\bar w}`$ is trivial and is evaluated at a nonzero residue.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/SplittingCharOnU1.lean#L34-L37)

```lean
/-- Let μ have weight e and tame part ψ, and let w be a finite place with w̄ ≠ w and ψ_{w̄}
trivial. Then the base change y ↦ μ(y/ȳ), at a local unit x placed at w, equals ψ_w(x mod
w). -/
lemma AutChar.HasWeight.baseChange_finPart_locIdele (h : μ.HasWeight e ψ) (hw : w.IsSplit) (h' :
  ψ (star w) = 1) {x} (hx : v x.1 = 1) :
  μ.baseChange.finPart (locIdele w x) = ψ w (IsLocalRing.residue _ ⟨x, hx.le⟩) := by
  simp [↓(h.exists_baseChange_finPart_locIdele ..).2, reduceAt, locFullIdele, ← map_inv, *, symm]
```
