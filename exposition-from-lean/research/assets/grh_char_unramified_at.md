---
type: lemma
title: "Unramifiedness of base change when both conjugate residue characters are trivial"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_base_change_u1_gl1, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.charUnramifiedAt"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "73-74"
  statement_hash: "ba998254a71d"
  proof_hash: "16547197dbf4"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\nu`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on the diagonal norm-one elements of $`E^\times`$. Let $`e`$ assign an integer to each infinite place, and let $`\psi_v\colon k_v\to\mathbb C`$ be a multiplicative character for each finite place $`v`$, where $`k_v`$ is the residue field of the completion $`E_v`$. These residue characters are extended by zero at zero.

Assume that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$. Thus $`S=\{v:\psi_v\ne 1\}`$ is finite, and every norm-one adele $`u`$ whose finite part is integral satisfies

```math
\nu(u)=\left(\prod_{\tau\text{ infinite}}u_\tau^{e(\tau)}\right)\prod_{v\in S}\psi_v(u_v\bmod v).
```

Let $`w`$ be a finite place and write $`\bar w`$ for its complex conjugate. If $`\psi_w=1`$ and $`\psi_{\bar w}=1`$, then the finite part $`\chi_f`$ of the base-change Hecke character $`\chi(t)=\nu(t/\bar t)`$ is unramified at $`w`$. Explicitly, for every $`x\in E_w^\times`$ whose multiplicative valuation is $`1`$, one has $`\chi_f([x]_w)=1`$ in $`\mathbb C^\times`$, where $`[x]_w`$ is the finite idele with component $`x`$ at $`w`$ and component $`1`$ elsewhere.

## Proof

For $`x\in E_w^\times`$ with valuation $`1`$, the norm-one adele $`[x]_w/\overline{[x]_w}`$ has archimedean part $`1`$ and an integral finite part, which is a unit at $`w`$ and at $`\bar w`$ and is $`1`$ elsewhere. The weight formula therefore evaluates $`\chi_f([x]_w)`$ as a product of values of $`\psi_w`$ and $`\psi_{\bar w}`$ at nonzero residues, and both characters are trivial, so the value is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/AutCharLFunction.lean#L73-L74)

```lean
lemma charUnramifiedAt : CharUnramifiedAt ν.baseChange.finPart w :=
  fun _ _ ↦ by ext; simp [(h.exists_baseChange_finPart_locIdele ..).2, MulChar.one_apply, *]
```
