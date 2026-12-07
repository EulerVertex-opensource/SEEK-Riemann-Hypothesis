---
type: lemma
title: "Schwartz–Bruhat membership of the standard row datum"
status: draft
source:
  kind: note
depends_on: [grh_std_col_datum_mem_schwartz_bruhat]
uses_definitions: [grh_std_row_datum, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdRowDatum_mem"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "98-101"
  statement_hash: "f6498f23242c"
  proof_hash: "c742a6fc392a"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`O`$. Let $`a,b,n`$ be index sets with $`n`$ finite, and fix a bijection $`e\colon b\sqcup a\to n`$, a multiplicative character $`\chi\colon F\to\mathbb C`$, and a matrix $`s\in\mathrm{Mat}_{b\times n}(F)`$. Assume that $`\chi`$ is tame. Write $`\iota_b\colon b\to b\sqcup a`$ and $`\iota_a\colon a\to b\sqcup a`$ for the two inclusions. For $`x\in\mathrm{Mat}_{a\times n}(F)`$, let $`A(x)`$ be the square matrix whose rows at $`e(\iota_b(i))`$ and $`e(\iota_a(j))`$ are the $`i`$-th row of $`s`$ and the $`j`$-th row of $`x`$, respectively. The [standard row datum](../definitions/grh_std_row_datum.md) $`\phi^{\mathrm{row}}_{\chi,s}(x)`$ (for the fixed bijection $`e`$) is $`\chi(\det A(x))^{-1}`$ when all entries of $`A(x)`$ lie in $`O`$ and $`\det A(x)\in O^\times`$, and is zero otherwise. This function is locally constant and compactly supported for the product topology on $`\mathrm{Mat}_{a\times n}(F)`$. It vanishes outside the set of matrices $`x`$ admitting a right inverse over $`F`$, that is, a matrix $`R\in\mathrm{Mat}_{n\times a}(F)`$ with $`xR=I_a`$.

## Proof

The row datum is $`\phi^{\mathrm{col}}_{\chi,I_n}\circ A`$, where the row assembly $`A`$ is continuous with continuous left inverse $`g`$, the extraction of the rows indexed by $`a`$. The column datum $`\phi^{\mathrm{col}}_{\chi,I_n}`$ is locally constant, compactly supported and nonzero only on invertible matrices, so its pullback along $`A`$ is locally constant and supported in the compact set $`g(K)`$, $`K`$ the support of $`\phi^{\mathrm{col}}_{\chi,I_n}`$. If it is nonzero at $`x`$, then $`A(x)`$ is invertible and $`x`$, being a block of rows of an invertible matrix, has a right inverse given by the corresponding columns of $`A(x)^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L98-L101)

```lean
/-- For tame χ, the function `stdRowDatum` e χ s is locally constant with compact support in the
matrices that have a right inverse. -/
lemma stdRowDatum_mem : stdRowDatum e χ s ∈ schwartzBruhat (HasLeftInv ·ᵀ) :=
  comp (stdColDatum_mem_schwartzBruhat χ .one) _ (fun _ ⟨_, h⟩ ↦ hasLeftInv_invLastRows_transpose e
  (.mkOfMulEqOne _ _ h)) (continuous_matrix ((reindex_equiv e).1.2 (by
    rintro (_ | _) _ <;> simp <;> fun_prop)))
```
