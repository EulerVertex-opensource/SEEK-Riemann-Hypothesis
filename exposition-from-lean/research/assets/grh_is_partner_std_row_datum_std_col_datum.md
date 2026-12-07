---
type: lemma
title: "The standard row and column data are partners"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_matrix_of_std_col_datum_ne_zero, grh_gap_hermite, grh_exists_first_cols_eq_mul]
uses_definitions: [grh_is_partner, grh_std_row_datum, grh_std_col_datum, grh_semilocal_field, grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isPartner_stdRowDatum_stdColDatum"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "80-86"
  statement_hash: "76b36940b736"
  proof_hash: "3713723e362b"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished subring $`O`$. Let $`A,B,N`$ be finite index sets, let $`e:B\sqcup A\to N`$ be a bijection, and let $`\chi:F\to\mathbb C`$ be a multiplicative character of $`F`$. Suppose every entry of $`s\in\mathrm{Mat}_{B\times N}(F)`$ lies in $`O`$. Write $`e_B`$ and $`e_A`$ for the restrictions of $`e`$ to the two summands, and let $`G=\mathrm{GL}_N(O)`$, viewed as the subgroup of $`\mathrm{GL}_N(F)`$ whose matrices and inverses have entries in $`O`$.

For $`x\in\mathrm{Mat}_{A\times N}(F)`$, let $`M_x`$ be the $`N\times N`$ matrix whose row $`e_B(i)`$ is row $`i`$ of $`s`$ and whose row $`e_A(i)`$ is row $`i`$ of $`x`$. Define $`U_\chi(t)=(\chi(t))^{-1}`$ when $`t`$ is a unit of $`O`$, and $`U_\chi(t)=0`$ otherwise; this is the reciprocal of $`\chi`$ on integral units, $`U_\chi=\chi^{-1}\mathbf 1_{O^\times}`$. The [standard row datum](../definitions/grh_std_row_datum.md) $`\Phi(x)=\phi^{\mathrm{row}}_{\chi,s}(x)`$ is $`U_\chi(\det M_x)`$ when $`M_x`$ has entries in $`O`$, and zero otherwise. For $`y\in\mathrm{Mat}_{N\times B}(F)`$, the [standard column datum](../definitions/grh_std_col_datum.md) $`\Psi(y)=\phi^{\mathrm{col}}_{\chi,s}(y)`$ is $`U_\chi(\det(sy))`$ when $`y`$ has entries in $`O`$, and zero otherwise.

For $`k\in G`$, let $`X_k`$ be the matrix formed by the rows of $`k^{-1}`$ indexed by $`e_A`$, with row indices in $`A`$, and let $`Y_k`$ be the matrix formed by the columns of $`k`$ indexed by $`e_B`$, with column indices in $`B`$. Then $`\Phi`$ and $`\Psi`$ are [partners](../definitions/grh_is_partner.md) for $`(O,e,\chi)`$ in the following sense.

- For every $`x\in\mathrm{Mat}_{A\times N}(F)`$, if $`\Phi(x)\ne 0`$, there exists $`k\in G`$ with $`x=X_k`$.
- For every $`y\in\mathrm{Mat}_{N\times B}(F)`$, if $`\Psi(y)\ne 0`$, there exists $`k\in G`$ with $`y=Y_k`$.
- For every $`k\in G`$, $`\Phi(X_k)=\chi(\det k)\,\Psi(Y_k)`$.

## Proof

If $`\Phi(x)\neq0`$, then $`M_x`$ is integral with unit determinant, so $`M_x\in\mathrm{GL}_N(O)`$ and $`k=M_x^{-1}`$ gives $`X_k=x`$. If $`\Psi(y)\neq0`$, then since $`s`$ has entries in $`O`$, [primitivity from a nonzero standard column datum](grh_is_primitive_matrix_of_std_col_datum_ne_zero.md) implies that $`y`$ has entries in $`O`$ and admits a left inverse $`L\in\mathrm{Mat}_{B\times N}(F)`$ with entries in $`O`$ ($`Ly=I_B`$). Because $`F`$ is a commutative ring, $`O\subseteq F`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md) (by the [semilocal field](../definitions/grh_semilocal_field.md) axioms), $`B`$ and $`N`$ are finite, and $`e_B\colon B\hookrightarrow N`$ is injective, [Hermite normal form over a valuation pair](grh_gap_hermite.md) (with constant weight $`0`$) yields $`U\in\mathrm{GL}_N(O)`$ and $`D\in\mathrm{Mat}_{B\times B}(F)`$ such that $`y=Y_U D`$ and $`D=(U^{-1})^{e_B}y`$, where $`(U^{-1})^{e_B}`$ consists of the rows of $`U^{-1}`$ indexed by $`e_B`$. Since $`U\in\mathrm{GL}_N(O)`$, both $`Y_U`$ and $`(U^{-1})^{e_B}`$ have entries in $`O`$; hence $`D=(U^{-1})^{e_B}y`$ has entries in $`O`$, and $`(LY_U)D=Ly=I_B`$ gives an integral left inverse $`LY_U\in\mathrm{Mat}_{B\times B}(F)`$ of the square matrix $`D`$. Over the commutative ring $`F`$, $`\det(LY_U)\det D=1`$ shows that $`\det D`$ is a unit of $`O`$, so $`(\det D)^{-1}\mathrm{adj}(D)`$ is a two-sided inverse of $`D`$ with entries in $`O`$ (and equals $`LY_U`$); hence $`D\in\mathrm{GL}_B(O)`$. Applying [changing the first columns and inverse last rows of an invertible matrix over a subring](grh_exists_first_cols_eq_mul.md) to $`U\in\mathrm{GL}_N(O)`$, $`D\in\mathrm{GL}_B(O)`$, and $`I_A\in\mathrm{GL}_A(O)`$ along $`e\colon B\sqcup A\to N`$ yields $`k\in\mathrm{GL}_N(O)`$ with $`Y_k=Y_UD=y`$. Finally, for $`k\in\mathrm{GL}_N(O)`$, reindexing rows and columns by $`e`$ makes $`M_{X_k}k`$ block upper triangular with diagonal blocks $`sY_k`$ and $`I_A`$, so $`\det M_{X_k}\det k=\det(sY_k)`$, and since $`t=\det k`$ is a unit of $`O`$, multiplicativity of $`\chi`$ gives $`U_\chi(d)=\chi(t)U_\chi(dt)`$ for all $`d\in F`$, hence $`\Phi(X_k)=\chi(\det k)\Psi(Y_k)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L80-L86)

```lean
lemma isPartner_stdRowDatum_stdColDatum [Fintype a]
    (hs : IsIntMatrix O s) : IsPartner O e χ (stdRowDatum e χ s)
  (stdColDatum χ s) := ⟨fun x h ↦ (isPrimitiveMatrix_iff.1 (isIntMatrix_of_stdColDatum_ne_zero .one
  h).2).imp' (·⁻¹) (by aesop), ((valPair.exists_firstCols_iff e).2 ∘
  isPrimitiveMatrix_of_stdColDatum_ne_zero hs ·), fun k h ↦ by simp_all [stdRowDatum, stdColDatum,
  IsIntMatrix, mem_intGL, reindex_equiv e, ← det_fromRows_invLastRows, ← invOnUnits_eq_mul_of_unit,
  isPrimitiveMatrix_iff_isIntegralUnit_det.1 ((isPrimitiveMatrix_iff_mem_intGL k).2 h)]⟩
```
