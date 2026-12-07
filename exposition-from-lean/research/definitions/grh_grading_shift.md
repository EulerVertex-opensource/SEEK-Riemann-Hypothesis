---
type: definition
title: "Adelic shift matrix of a grading"
status: draft
depends_on: [grh_graded_blocks, grh_to_adele_2, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.shift"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "42-43"
  statement_hash: "a8374e4a54ad"
  proof_hash: "2991c9d65183"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen complex embedding $`\Phi_w`$ inducing $`w`$. Let $`n`$ be a finite index set, $`X`$ a set, $`s\in\mathbb N`$, $`\varepsilon\colon n\to\mathbb Z^\times`$, $`N\in E`$, and $`V`$ a [space](grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`\varepsilon`$. Take a [grading](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$. Its data are an indexing bijection $`e\colon X\sqcup\{0,\ldots,s-1\}\to n`$, the required equality of the Gram matrix $`J_V`$ with the graded Gram matrix, the required conditions $`N\ne 0`$ and $`\bar N=N`$, and a scalar $`c\in E`$ with $`c\ne 0`$ and $`\bar c=c`$. In the indexing given by $`e`$, the graded Gram matrix is the identity on $`X`$, has zero mixed blocks, and pairs string indices $`a,b`$ by $`1`$ when $`a+b=s-1`$ and $`a\ne b`$, by $`-N`$ when $`a+b=s-1`$ and $`a=b`$, and by $`0`$ otherwise. Here the string index set $`\{0,\ldots,s-1\}`$ is empty for $`s=0`$.

Define a matrix over $`E`$ on $`X\sqcup\{0,\ldots,s-1\}`$ whose $`X`$-to-$`X`$ block and both mixed blocks are zero. For string row $`a`$ and string column $`b`$, using their natural-number values, set

```math
B_{ab}=\begin{cases}
0 & \text{if }a\ne b+1,\\
c(-N) & \text{if }a=b+1\text{ and }2b+1=s,\\
c(-Nc) & \text{if }a=b+1,\ 2b+1\ne s,\text{ and }2a=s,\\
c & \text{if }a=b+1,\ 2b+1\ne s,\text{ and }2a\ne s.
\end{cases}
```

The equality $`a=b+1`$ uses ordinary natural-number addition, so the last string column is zero when $`s>0`$. Reindex both rows and columns along $`e`$, then apply the [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ entrywise. This embedding uses $`\Phi_w`$ at each infinite place and the canonical map to the finite adeles for the finite component. We write $`\mathsf L_Y\in\mathrm{Mat}_{n\times n}(\mathbb A_E)`$ for the resulting matrix, the adelic shift matrix of $`Y`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L42-L43)

```lean
/-- The rational matrix killing X and sending string vector b to c times string vector b + 1,
with a further factor −N at grade 0 and −Nc at grade 1. -/
noncomputable def Grading.shift := (gradedBlocks Y.indexEquiv Y.indexEquiv 0 (.of fun a b ↦
  ite (a.1 = b + 1) (Y.c * ite (2 * b + 1 = s) (-N) (ite (2 * a = s) (-N * Y.c) 1)) 0)).map toAdele
```
