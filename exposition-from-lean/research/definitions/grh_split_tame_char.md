---
type: definition
title: "Positive-weight norm-one adelic character with nonempty tame support disjoint from its conjugate"
status: draft
depends_on: [grh_has_weight, grh_aut_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "29-35"
  statement_hash: "f30587ea0cd0"
  proof_hash: "b3128eea806f"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`V_E^\infty`$ and $`\Sigma_f`$ for its infinite and finite places, respectively, and fix a function $`e\colon V_E^\infty\to\mathbb Z`$. A split tame character $`\mathfrak c`$ of weight $`e`$ consists of the following data, and it is required that the following conditions hold.

- A continuous character $`\nu\colon U(1)(\mathbb A)\to\mathbb S^1`$ on the group of norm-one adeles of $`E`$, with $`\nu(u)=1`$ whenever the underlying adele of $`u`$ is the diagonal image of an element of $`E`$; that is, $`\nu\in\widehat{[U(1)]}`$ is an [automorphic character](grh_aut_char.md).
- For every $`w\in \Sigma_f`$, a complex-valued multiplicative character $`\psi_w`$ of the residue field $`k_w`$ of the completion $`E_w`$. These characters are defined on the whole residue field, with value zero at zero. The trivial character $`1`$ is one on $`k_w^\times`$ and zero at zero.
- It is required that $`\nu`$ [has weight](grh_has_weight.md) $`e`$ and tame part $`(\psi_w)_w`$: the set $`\{w\in \Sigma_f\mid\psi_w\ne 1\}`$ is finite and, for every $`u=(u_\infty,u_f)\in U(1)(\mathbb A)`$ whose finite part $`u_f`$ is integral, the following equality holds in $`\mathbb C`$:

  $`\displaystyle \nu(u)=\left(\prod_{v\in V_E^\infty}u_v^{e(v)}\right)\left(\prod_{w\in \Sigma_f}^{\mathrm f}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right).`$

  Here $`u_v`$ is the complex coordinate at $`v`$, $`\mathrm{red}_w`$ is the reduction of an integral finite adele into $`k_w`$, and $`\prod^{\mathrm f}`$ is the finite-support product. It multiplies the factors different from $`1`$ when their index set is finite and has value $`1`$ when that set is infinite.
- A finite set $`S\subseteq \Sigma_f`$; it is required that $`S`$ is nonempty and that $`\bar w\notin S`$ for every $`w\in S`$, where $`\bar w`$ is the conjugate place.
- It is required that, for every $`w\in \Sigma_f`$, $`\psi_w\ne 1\iff w\in S`$.
- It is required that, for every $`v\in V_E^\infty`$, $`0< e(v)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L29-L35)

```lean
/-- A character ν of [U(1)] of positive weight e with tame part ψ non-trivial exactly on a
non-empty finite set S of places disjoint from its conjugate. -/
structure SplitTameChar e where
  (ν : AutChar E) (ψ) hasWeight : ν.HasWeight e ψ
  S : Finset (FinPlace E)
  nonempty : S.Nonempty
  star_notMem : ∀ w ∈ S, star w ∉ S
  ne_one_iff w : ψ w ≠ 1 ↔ w ∈ S
  weight_pos v : 0 < e v
```
