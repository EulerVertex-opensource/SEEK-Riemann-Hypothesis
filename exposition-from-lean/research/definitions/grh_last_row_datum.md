---
type: definition
title: "Indicator of integral matrices with prescribed last row modulo $N$"
status: draft
depends_on: [grh_is_split_level_lift_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.lastRowDatum"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "127-128"
  statement_hash: "ca12ce2b5934"
  proof_hash: "7cc128578ffb"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n`$ and $`n'`$ be finite index sets, let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume the split-level conditions $`\Lambda`$ for $`(P,N)`$. For every $`w\in P`$, its conjugate is outside $`P`$, its residue field has order $`N`$, and $`N`$ is a uniformizer of the completion $`E_w`$. For every finite place $`w`$ of $`E`$, the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or its conjugate belongs to $`P`$.

Write $`E_P=\prod_{w\in P}E_w`$ and $`\mathcal O_P=\prod_{w\in P}\mathcal O_{E_w}`$, where $`\mathcal O_{E_w}`$ is the valuation ring of $`E_w`$. The map $`\rho_\Lambda\colon\mathcal O_P\to\prod_{w\in P}\mathbb Z/N\mathbb Z`$ reduces each component to its residue field and identifies that field with $`\mathbb Z/N\mathbb Z`$ via the split-level residue equivalence. Let $`I=n'\sqcup\{\ast\}`$ and $`J=n\sqcup\{\ast\}`$, with $`\ast`$ denoting the added index in each disjoint union. Let $`e_\ast\in(\prod_{w\in P}\mathbb Z/N\mathbb Z)^J`$ be the last standard basis vector, whose $`\ast`$-coordinate is the constant tuple $`1`$ and whose other coordinates are the zero tuple.

We write $`\mathbf 1^{\mathrm{row}}\colon\mathrm{Mat}_{I\times J}(E_P)\to\mathbb C`$ for the function defined by

```math
\mathbf 1^{\mathrm{row}}(S)=
\begin{cases}
1, & \text{if every entry of }S\text{ lies in }\mathcal O_P\text{ and }(\rho_\Lambda(S_{\ast j}))_{j\in J}=e_\ast,\\
0, & \text{otherwise.}
\end{cases}
```

The reduction in the first case is evaluated only for integral matrices. When $`P=\varnothing`$, the products are singletons, so the function is identically $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L127-L128)

```lean
/-- The indicator function, on matrices S over ∏_{w∈P} E_w, of those S that are integral with
last row congruent to the last basis vector modulo N. -/
def lastRowDatum :=
  Λ.liftFn (n' := n' ⊕ _) (if · (.inr ()) = lastBasisVector (n := n) then 1 else 0)
```
