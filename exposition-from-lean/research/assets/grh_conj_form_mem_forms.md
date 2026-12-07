---
type: lemma
title: "Conjugation preserves equivariance on the unit tensors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_jump_lattice_forms, grh_jump_lattice_conj_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.conjForm_mem_forms"
  module: "Lib.PadicHodge.WachGamma.GaloisOnFrames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/GaloisOnFrames.lean"
  lines: "26-27"
  statement_hash: "f55e4f526364"
  proof_hash: "c2e6b333f00b"
---

## Statement

Let $`p`$ be a prime natural number and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, write $`\Gamma'\le\Gamma`$ for its distinguished subgroup, and let $`O`$ be coefficient data for $`k`$. Let $`L`$ be a jump lattice over $`O`$, with underlying module $`T`$ and representation $`\rho`$. Write $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, with its diagonal $`\Gamma`$-action, and let $`G_p`$ act on $`B_{\mathrm{dR}}`$ by its usual action.

Let $`\mu\colon M\to B_{\mathrm{dR}}`$ be $`A_{\inf}`$-linear and let $`g\in\Gamma`$. Suppose that $`gsg^{-1}\in\Gamma'`$ for every $`s\in\Gamma'`$ and that $`\mu`$ lies in the set $`\mathcal F_L`$ of [de Rham forms](../definitions/grh_jump_lattice_forms.md) on $`L`$, meaning that for every $`t\in T`$ and every $`s\in\Gamma'`$,
```math
\mu(1\otimes\rho(s)t)=j(s)\cdot\mu(1\otimes t).
```
Then the [conjugate functional](../definitions/grh_jump_lattice_conj_form.md) $`\mu^g\colon M\to B_{\mathrm{dR}}`$, defined by $`\mu^g(x)=j(g)^{-1}\cdot\mu(g\cdot x)`$, also belongs to $`\mathcal F_L`$.

## Proof

For $`v\in T`$, since $`g`$ fixes $`1`$ in the Witt ring, $`\mu^g(1\otimes v)=j(g)^{-1}\cdot\mu(1\otimes\rho(g)v)`$. For $`s\in\Gamma'`$ put $`u=gsg^{-1}\in\Gamma'`$; then $`\rho(g)\rho(s)t=\rho(u)\rho(g)t`$, and the equivariance of $`\mu`$ at $`u`$ together with $`j(g)^{-1}j(u)=j(s)j(g)^{-1}`$ gives $`\mu^g(1\otimes\rho(s)t)=j(s)\cdot\mu^g(1\otimes t)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/GaloisOnFrames.lean#L26-L27)

```lean
lemma conjForm_mem_forms (h : μ ∈ L.forms) : conjForm μ g ∈ L.forms := fun t s ↦ by
  simpa [mul_smul, inv_smul_eq_iff] using h (L.ρ g t) ⟨_, hg _ s.2⟩
```
