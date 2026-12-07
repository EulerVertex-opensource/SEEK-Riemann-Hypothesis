---
type: definition
title: "Split-level character function on the last row of a matrix"
status: draft
depends_on: [grh_is_split_level_lift_fn, grh_is_split_level_psi_n, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.charDatum"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "136-136"
  statement_hash: "f3449eb26d48"
  proof_hash: "e09b6681f995"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with Weil data. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Fix split-level data $`\Lambda`$ for $`(P,N)`$. Thus $`\bar w\notin P`$ for every $`w\in P`$, the residue field at every $`w\in P`$ has order $`N`$, the local valuation of $`N`$ at every $`w\in P`$ is $`\exp(-1)`$ in the multiplicative normalization, and a finite place $`w`$ divides $`N`$ exactly when $`w\in P`$ or $`\bar w\in P`$.

Let $`n`$ and $`n'`$ be finite index sets, and put $`A=\prod_{w\in P}E_w`$ and $`B=\prod_{w\in P}\mathbb Z/N\mathbb Z`$, where $`E_w`$ is the completion of $`E`$ at $`w`$. Write $`\mathcal O_w`$ for its valuation ring. Let $`\mathrm{red}_\Lambda\colon\prod_{w\in P}\mathcal O_w\to B`$ be the ring homomorphism that reduces each component to its residue field and then identifies that field with $`\mathbb Z/N\mathbb Z`$ via $`\Lambda`$.

For $`b\in B`$, let $`a(b)`$ be the finite adele whose component at $`w\in P`$ is $`\widetilde b_w/N\in E_w`$, where $`\widetilde b_w\in\{0,\ldots,N-1\}`$ is the least nonnegative representative of $`b_w`$. Its component at every other finite place is zero. With $`j\in E`$ and the finite idele $`\alpha`$ from the Weil data, define the [additive character at level](grh_is_split_level_psi_n.md) $`N`$

```math
\psi_N(b)=\psi_f\bigl(-j\alpha\bar\alpha\,a(b)\bigr)\in\mathbb C,
```

where $`\psi_f`$ is the finite adelic additive character used in the [additive character](grh_std_lattice_psi0.md) $`\psi_0`$ of the Weil data and $`j`$ is embedded diagonally into the finite adeles.

For every $`y\colon n\to B`$, we write $`\psi^{\mathrm{row}}_y\colon\mathrm{Mat}_{(n'\sqcup\{*\})\times n}(A)\to\mathbb C`$ for the last-row character function, with $`\Lambda`$ implicit. Here $`*`$ denotes the distinguished row from the singleton summand. A matrix $`X`$ is integral if every entry belongs to $`\prod_{w\in P}\mathcal O_w`$. For an integral matrix, set $`r_i=\mathrm{red}_\Lambda(X_{*,i})`$ for each $`i\in n`$. Then

```math
\psi^{\mathrm{row}}_y(X)=
\begin{cases}
\displaystyle\psi_N\!\left(\sum_{i\in n}r_i y(i)\right),&\text{if }X\text{ is integral},\\
0,&\text{otherwise}.
\end{cases}
```

The sum and products in the argument of $`\psi_N`$ are computed componentwise in $`B`$. The sum is zero when $`n`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L136-L136)

```lean
/-- The function on matrices S over ∏_{w∈P} E_w equal to `IsSplitLevel.psiN`(r·y) for integral S
with last row r modulo N, and to 0 for non-integral S. -/
def charDatum y := Λ.liftFn (n := n) (n' := n' ⊕ _) (psiN <| · (.inr ()) ⬝ᵥ y)
```
