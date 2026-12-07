---
type: definition
title: "The reduced vacuum tensor of a translation family"
status: draft
depends_on: [grh_data_2, grh_tensor_chain_pure, grh_translate_datum, grh_data_u3f1, grh_pair_translates, grh_vacuum_scale, grh_data_n_2, grh_pi_places, grh_residue_over_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.reducedVacuum"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "215-216"
  statement_hash: "e9e124b5bf11"
  proof_hash: "299ef6f3a148"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an [admissible datum](grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$, $`m`$ its number of theta lifts, and $`r`$ its row rank. For each $`j\in\mathbb N`$, set $`n_j=\max(r+1-m,0)+j(5r+1)`$ and $`X_j=\{0,\ldots,\max(n_j-1,0)-1\}\sqcup\{*_j\}`$, where $`*_j`$ is the distinguished last index. A translation family $`t=(t_j)_{j\in\mathbb N}`$ consists of one matrix with entries in the finite adele ring $`\mathbb A_{E,f}`$ for each $`j`$, with rows indexed by $`X_{j+1}`$ and columns indexed by $`X_j`$.

Let $`V_j`$ be the standard definite Hermitian space on $`X_j`$, with identity Gram matrix and identity adelic frame, and put $`M_j=\mathrm{Hom}(V_j,V_{j+1})`$. Let $`F_j`$ be the finite part of the Weil model of $`M_j`$, namely the complex span of the finite Heisenberg translates of its vacuum $`e_j`$. Write $`H_j(x)`$ for the finite Heisenberg operator of a finite adelic matrix $`x`$, restricted to $`F_j`$. With $`c_{\mathrm{vac}}`$ the [rank-one vacuum scaling factor](grh_vacuum_scale.md) at the exponent $`s`$ of $`D`$, the [translated normalized vacuum](grh_translate_datum.md) at index $`j`$ is

```math
u_j=t\cdot\Upsilon_j=H_j(t_j)\bigl(c_{\mathrm{vac}}^{|X_{j+1}|\,|X_j|}e_j\bigr)\in F_j.
```

Let $`N`$ be the [chosen prime level](grh_data_n_2.md) of $`D`$, and let $`\mathcal P_\pi`$ be the [finite set of places](grh_pi_places.md) of $`E`$ dividing $`\pi`$. Write $`a(x)`$ for the [finite adele attached to the residues divided](grh_residue_over_n.md) by $`N`$ of a residue family $`x\colon\mathcal P_\pi\to\mathbb Z/N\mathbb Z`$. For each $`i\in\mathbb N`$, sum over all functions $`y\colon X_{2i+1}\to (\mathbb Z/N\mathbb Z)^{\mathcal P_\pi}`$. For such a $`y`$, let $`A_y`$ be the matrix with rows $`X_{2i+1}`$ and columns $`X_{2i}`$ whose entry in row $`v`$ and column $`*_{2i}`$ is $`-a(y(v))`$, with all other columns zero. Let $`B_y`$ be the matrix with rows $`X_{2i+2}`$ and columns $`X_{2i+1}`$ whose entry in row $`*_{2i+2}`$ and column $`v`$ is $`-\overline{a(y(v))}`$, with all other rows zero. The bar denotes CM conjugation on the finite adeles. Define the [pair translate sum](grh_pair_translates.md)

```math
q_i=\mathrm{Pair}_D(u,i)=\sum_{y\colon X_{2i+1}\to(\mathbb Z/N\mathbb Z)^{\mathcal P_\pi}}
\bigl(H_{2i}(A_y)u_{2i}\bigr)\otimes_{\mathbb C}
\bigl(H_{2i+1}(B_y)u_{2i+1}\bigr)
\in S_i,\qquad S_i=F_{2i}\otimes_{\mathbb C}F_{2i+1}.
```

Set $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$, the [truncated half-count of lifts](grh_data_u3f1.md). Define the tensor chain by $`C_0=\mathbb C`$ and $`C_{i+1}=S_i\otimes_{\mathbb C}C_i`$. Starting with $`c_0=1\in\mathbb C`$, set $`c_{i+1}=q_i\otimes_{\mathbb C}c_i`$, so $`c_{i}=q^{\otimes}_{< i}`$ is the [pure tensor in the tensor chain](grh_tensor_chain_pure.md). We write $`v^{\mathrm{red}}(t)`$ for the reduced vacuum, $`v^{\mathrm{red}}(t)=c_{\varrho+1}\in C_{\varrho+1}`$. The pair factors occur in decreasing order from $`q_{\varrho}`$ to $`q_0`$, with the terminal scalar $`1`$ in $`C_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L215-L216)

```lean
/-- The pure tensor over i ≤ ϱ of τ_N (at the places dividing π) applied to the tensor of the
translated vacua `Data.translateDatum` t of lifts 2i + 1 and 2i + 2. -/
def Data.reducedVacuum {P} (D : Data P) t :=
  TensorChain.pure (D.pairTranslates (D.translateDatum t)) (D.ϱ + 1)
```
