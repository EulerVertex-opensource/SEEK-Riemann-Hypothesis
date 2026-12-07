---
type: definition
title: "Local multiplicative character attached to a split tame character"
status: draft
depends_on: [grh_local_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar.χ"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "108-108"
  statement_hash: "d7f8a1ad4cc6"
  proof_hash: "4f3c37414643"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`\mu`$ be an integer-valued function on the infinite places of $`E`$. Fix a split tame character $`\mathfrak c`$ of weight $`\mu`$. Its data consist of a continuous circle-valued character $`\nu`$ of the norm-one adeles of $`E`$ that is trivial on the diagonal norm-one elements of $`E`$, a residue-field multiplicative character $`\psi_w\colon k_w\to\mathbb C`$ for each finite place $`w`$, and a finite set $`S`$ of finite places. The set $`S`$ is nonempty, $`\bar w\notin S`$ for every $`w\in S`$, and $`\psi_w\ne 1`$ exactly when $`w\in S`$. The weight satisfies $`\mu(v)>0`$ at every infinite place $`v`$.

The weight condition requires that $`\{w\mid\psi_w\ne 1\}`$ be finite and that every norm-one adele $`u`$ with integral finite part satisfy

```math
\nu(u)=\left(\prod_{v\mid\infty}u_v^{\mu(v)}\right)\left(\prod_{w\text{ finite}}^{\mathrm f}\psi_w(\mathrm{red}_w(u))\right),
```

where $`\mathrm{red}_w(u)`$ is the reduction of the finite component at $`w`$ and $`\prod^{\mathrm f}`$ denotes the finite-support product. The trivial residue-field multiplicative character is $`1`$ on units and $`0`$ at zero.

For each $`w\in S`$, let $`E_w`$ be the completion of $`E`$ at $`w`$. For a unit $`t=(t_w)_{w\in S}`$ of $`\prod_{w\in S}E_w`$, let $`\iota_S(t)`$ be the idele with component $`t_w`$ at each $`w\in S`$ and component $`1`$ at every other finite place and every infinite place. We write $`\chi_{\mathfrak c}\colon\prod_{w\in S}E_w\to\mathbb C`$ for the function

```math
\chi_{\mathfrak c}(t)=
\begin{cases}
\nu\!\left(\iota_S(t)/\overline{\iota_S(t)}\right), & t_w\ne 0\text{ for every }w\in S,\\
0, & t_w=0\text{ for some }w\in S.
\end{cases}
```

The bar is the adelic involution induced by CM conjugation. On units, the formula evaluates the base-change Hecke character $`\xi`$ at $`\iota_S(t)`$. Thus $`\chi_{\mathfrak c}`$ is the [local character](grh_local_char_2.md) $`\xi_{S,0}`$ with exponent zero, so each local norm factor is $`1`$. The resulting multiplicative character of $`\prod_{w\in S}E_w`$ sends $`1`$ to $`1`$, preserves multiplication, and vanishes on every nonunit.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L108-L108)

```lean
/-- The character t ↦ ν(t/t̄) of ∏_{w∈S} E_w, t read as an idele supported on S, extended by 0
to non-invertible elements. -/
abbrev χ := localChar 𝔠.S 𝔠.ν.baseChange 0
```
