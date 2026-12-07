---
type: lemma
title: "Chosen tableau minor products span the Borel semi-invariant module"
status: draft
source:
  kind: note
depends_on: [grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_nabla_combination, grh_nabla_fam, grh_nabla_basis, grh_tableau_poly, grh_det_pow_2, grh_nabla_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "span_nablaBasis"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "84-86"
---

## Statement

Let $`R`$ be a commutative ring, $`\Phi`$ a finite set, $`n=(n_\tau)_{\tau\in\Phi}`$ a family of finite sets, and $`\kappa : \Phi \to \mathbb{N} \to \mathbb{N}`$ a family of column-multiplicity functions. Write $`\mathbf b^{R,n,\kappa}`$ for the [linear combination map](../definitions/grh_nabla_combination.md) of the [family of minor products](../definitions/grh_nabla_basis.md) $`(b_i^{R,n,\kappa})_i`$. Its range is the [Borel semi-invariant module](../definitions/grh_nabla_fam.md) $`\nabla_{R,n,\kappa}`$.
```math
\mathrm{range}(\mathbf b^{R,n,\kappa})=\nabla_{R,n,\kappa}.
```

## Proof

Put $`r_\tau=|n_\tau|`$. Each $`b_i^{R,n,\kappa}`$ is a product of [tableau polynomials](../definitions/grh_tableau_poly.md). Consider a height-$`h`$ minor in the factor of colour $`\tau`$, and let $`A`$ be its matrix of selected rows and first $`h`$ columns. Under the generic Borel substitution, column $`j< h`$ becomes $`\sum_{s=0}^j A_{\bullet,s}\beta_{\tau,s,j}`$. The new matrix is therefore $`A`$ times the leading $`h\times h`$ block of the upper triangular matrix $`\beta_\tau`$. By multiplicativity of the determinant, the minor acquires the factor $`\prod_{s< h}\beta_{\tau,s,s}`$. There are $`\kappa(\tau,h)`$ such minors for each $`h< r_\tau`$, so the exponent of $`\beta_{\tau,s,s}`$ in the product of these factors is $`\lambda(\tau,s)=\sum_{s< h< r_\tau}\kappa(\tau,h)`$. This is the diagram weight, proving [semi-invariance of each product](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L25-L27). The map sends the $`i`$th coordinate vector to $`b_i^{R,n,\kappa}`$, so its range is their $`R`$-span and is contained in $`\nabla_{R,n,\kappa}`$.

For the reverse inclusion, take all exponents $`e(\tau)=0`$ in the [determinant-twisted spanning argument](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L66-L76). The weight shift is zero and the [determinant twist](../definitions/grh_det_pow_2.md) is $`1`$. The coloured minor-product theorem used there applies over every commutative ring to a finite set of coloured rows and a finite list of columns with prescribed colours and heights. It asserts that products of flag minors with those colours and heights span the semi-invariants of the corresponding column weight. Here the rows are $`(\tau,a)`$ with $`a\in n_\tau`$, and the columns are $`(\tau,h,j)`$ with $`h< r_\tau`$ and $`j<\kappa(\tau,h)`$. Both sets are finite, and counting the columns of colour $`\tau`$ taller than $`s`$ gives precisely $`\lambda(\tau,s)`$.

The spanning assertion follows by induction on the number of rows. With no rows the polynomials are constants. If any height is positive, the generic diagonal character is a nonconstant monomial, so comparison of coefficients forces a semi-invariant constant to vanish. If all heights are zero, the product of empty minors is $`1`$. For the induction step, choose a row $`x`$ and expand a nonzero semi-invariant in that row's variables, ordering monomials lexicographically from the highest column index. Let $`f`$ be this polynomial, $`\gamma`$ its leading row exponent, and $`\tau`$ the colour of $`x`$. Fix $`s`$ and write $`U,V`$ for columns $`s,s+1`$ of colour $`\tau`$, suppressing the other columns. Specializing the [Borel semi-invariance identity](../definitions/grh_nabla_2.md) to a generic diagonal matrix shows that $`f`$ is homogeneous in $`U`$ and $`V`$ of respective degrees $`A=\lambda(\tau,s)`$ and $`B=\lambda(\tau,s+1)`$. The upper unitriangular substitution adding a multiple of $`U`$ to $`V`$ fixes $`f`$. Introduce an indeterminate $`t`$ and put $`W=U+tV`$. Over the Laurent polynomial ring, subtracting $`t^{-1}W`$ from the second column gives
```math
f(U+tV,V)=f(W,V-t^{-1}W)=f(W,-t^{-1}U)=(-1)^B t^{A-B} f(V+t^{-1}U,U).
```
The last factor contains only nonpositive powers of $`t`$, so no power above $`A-B`$ occurs on the left.

Put $`p=\gamma(s)`$ and $`q=\gamma(s+1)`$. In $`f(U+tV,V)`$, take the coefficient of $`t^p`$ and of the row-$`x`$ monomial obtained from $`\gamma`$ by replacing $`(p,q)`$ with $`(0,p+q)`$. A contributing row monomial with exponents $`(a,b)`$ in these two positions must shift all $`a`$ copies of $`U_x`$ to $`tV_x`$. Thus $`a\le p`$ and $`a+b=p+q`$, so $`b\ge q`$. All other row-$`x`$ exponents are unchanged. Since $`\gamma`$ is maximal at the highest differing index, $`b>q`$ is impossible. Hence $`(a,b)=(p,q)`$, and the shifts in row $`x`$ use all $`p`$ powers of $`t`$. The extracted coefficient is exactly the original nonzero coefficient of $`\gamma`$, as a polynomial in the remaining rows. It follows that $`\gamma(s)\le A-B`$. This difference counts the columns of colour $`\tau`$ of height exactly $`s+1`$, so we may shorten $`\gamma(s)`$ distinct such columns by one for each $`s`$.

In the generic Borel substitution, replacing a row variable by one of smaller column index lowers its row monomial. Thus only the diagonal choices in the leading row monomial contribute to the coefficient of $`\gamma`$. Cancelling their factor $`\prod_j\beta_{\tau,j,j}^{\gamma(j)}`$, a monomial in independent indeterminates, gives the semi-invariance identity on the remaining rows for the shortened column weight. Row induction expands that coefficient in minor products. Append $`x`$ to each shortened column of those fillings. Expansion along the appended row gives each lifted product the prescribed leading term. In each bordered minor the last column contributes the variable of highest index and its cofactor is the original minor with positive sign. Subtracting the lifted linear combination cancels the leading term and preserves semi-invariance. Induction in the well-founded monomial order finishes the expansion.

Every resulting filling splits by colour. For each $`\tau`$, apply the [theorem on the chosen standard tableau set](grh_is_std_tableau_set_epsilon.md) to the finite row set $`n_\tau`$, height bound $`r_\tau`$ and multiplicities $`\kappa(\tau,\cdot)`$. Its spanning property over $`R`$ writes the tableau polynomial of any filling in that colour as an $`R`$-linear combination of the chosen ones. Relabel the rows by $`a\mapsto(\tau,a)`$ in each identity, then multiply the identities over $`\tau`$ and distribute. Each term is indexed by a family of chosen fillings and is a scalar multiple of $`b_i^{R,n,\kappa}`$ for that family $`i`$. Thus every element of $`\nabla_{R,n,\kappa}`$ belongs to the stated range.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L84-L86)

```lean
lemma span_nablaBasis : (nablaCombination κ).range = nablaFam R n κ := le_antisymm
  (by simp [span_le, nablaBasis, prod_tableauPoly_mem_nabla, -tableauPoly])
  (by simpa using nabla_le_span_nablaBasis_mul_detPow 0)
```
