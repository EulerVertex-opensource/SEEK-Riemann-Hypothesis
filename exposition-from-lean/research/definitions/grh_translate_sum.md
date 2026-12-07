---
type: definition
title: "Finite Heisenberg translation sum on consecutive Hom spaces"
status: draft
depends_on: [grh_std_space_2, grh_residue_over_n, grh_weil_data, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "translateSum"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "345-347"
  statement_hash: "fe623b243cb5"
  proof_hash: "e360c22502b1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`n'`$ be finite index sets, let $`P`$ be a finite set of finite places of $`E`$, let $`N`$ be a prime natural number, and let $`m`$ be a finite index set. Write $`n_+=n\sqcup\{\ast_n\}`$ and $`m_+=m\sqcup\{\ast_m\}`$ for the disjoint unions with one extra coordinate.

For a finite index set $`X`$, let $`I_X`$ be the [standard definite Hermitian space](grh_std_space_2.md) over $`E`$ on $`X`$, with identity Gram matrix and identity adelic frame. Put $`V=\mathrm{Hom}(I_{n_+},I_{n'})`$ and $`W=\mathrm{Hom}(I_{n'},I_{m_+})`$, viewed as [Hermitian Hom spaces](grh_space_hom.md) with rows indexed by the target and columns by the source. For $`U=V,W`$, let $`\mathcal W_f(U)`$ be the complex span in $`\mathcal S(U)`$ of the translates of its vacuum by the [finite Heisenberg operators](grh_fin_heis_op.md) $`\varrho_f`$. For a matrix $`z`$ of finite adeles with the row and column indices of $`U`$, write $`H_U(z)`$ for $`\varrho_f(z)`$ restricted to $`\mathcal W_f(U)`$.

For each function $`y\colon n'\times P\to\mathbb Z/N\mathbb Z`$ and each $`i\in n'`$, let $`y_i=y(i,\cdot)\colon P\to\mathbb Z/N\mathbb Z`$ and let $`a(y_i)`$ be the [finite adele attached to the residues divided](grh_residue_over_n.md) by $`N`$. Its component at $`w\in P`$ is $`\widetilde y(i,w)/N`$ in the completion $`E_w`$, where $`\widetilde y(i,w)\in\{0,\ldots,N-1\}`$ is the least nonnegative representative of $`y(i,w)`$, and its components outside $`P`$ are zero. Define $`A_y`$ on $`n'\times n_+`$ by $`A_y(i,\ast_n)=-a(y_i)`$ and zero in all other columns. Define $`B_y`$ on $`m_+\times n'`$ by $`B_y(\ast_m,i)=-\overline{a(y_i)}`$ and zero in all other rows. The bar is the involution of the finite adeles induced by CM conjugation on $`E`$, applied after extension by zero.

We write $`\tau_N`$ for the translation sum, the complex-linear endomorphism of the algebraic tensor product $`\mathcal W_f(V)\otimes_{\mathbb C}\mathcal W_f(W)`$ given by

```math
\tau_N=\sum_{y\colon n'\times P\to\mathbb Z/N\mathbb Z} H_V(A_y)\otimes H_W(B_y).
```

Each summand sends a pure tensor $`u\otimes v`$ to $`H_V(A_y)u\otimes H_W(B_y)v`$. If $`n'`$ or $`P`$ is empty, the sum has one term, indexed by the unique function with empty domain.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L345-L347)

```lean
/-- The operator τ_N = ∑_y ϱ_f(−y/N as last column) ⊗ ϱ_f(−ȳ/N as last row) on finite data of
two consecutive Hom spaces, y over n'-vectors of residues mod N at P. -/
def translateSum := ∑ y : n' → P → ZMod N, TensorProduct.map (((stdSpace E (n ⊕ Unit)).hom
  (stdSpace ..)).heisFinPart fun p ↦ ite p.2.isRight (-residueOverN (y p.1)) 0) (((stdSpace ..).hom
  (stdSpace E (m ⊕ Unit))).heisFinPart fun p ↦ ite p.1.isRight (-star (residueOverN (y p.2))) 0)
```
