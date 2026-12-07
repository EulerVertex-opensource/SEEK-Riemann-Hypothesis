---
type: definition
title: "Bijection from the $X_j$ and string indices to the $Y_j$ indices"
status: draft
depends_on: [grh_data_x, grh_data_u3f1, grh_data_y, grh_data_shape, grh_bessel_index_equiv, grh_data_2, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.indexEquivY"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "74-75"
  statement_hash: "fe121a5d7b2c"
  proof_hash: "bdf6d4b79ae1"
uses_definitions: []
---

## Statement

For parameters $`P`$ and admissible data $`D`$ for $`P`$, let $`m`$ be the number of theta lifts of $`D`$. To each $`j\in\mathbb N`$ with $`j< m`$ the definition assigns a bijection, which we write

```math
\sigma_j\colon X_j\sqcup\mathrm{Fin}(2\varrho+1-j)\xrightarrow{\sim}Y_j.
```

Here $`r`$ is the row rank of $`D`$, $`t=5r`$, $`k=(r+1)-m`$, $`n_j=k+j(t+1)`$, and $`\varrho=\lfloor m/2\rfloor-1`$ is the [truncated half-count](grh_data_u3f1.md). Natural-number subtraction and the quotient in the half-count follow items 7 and 8 of the [total-function conventions](grh_formalization_conventions.md). The set $`\mathrm{Fin}(a)`$ consists of the integers $`0\le i< a`$ and is empty when $`a=0`$. The symbol $`\sqcup`$ denotes tagged disjoint union. The [basis index set](grh_data_x.md) $`X_j`$ is $`\mathrm{Fin}(n_j-1)\sqcup\{\ast\}`$, where $`\ast`$ labels the last basis vector. The [index set](grh_data_y.md) $`Y_0`$ consists of the indices of $`X_0`$, the middle index $`z`$, and the two strings $`e_0,\ldots,e_{\varrho-1}`$ and $`e_0^*,\ldots,e_{\varrho-1}^*`$. Each $`Y_{j+1}`$ is $`Y_j\sqcup\mathrm{Fin}(t)`$.

At $`j=0`$, the forward map is the explicit [bijection for the Bessel basis indices](grh_bessel_index_equiv.md) for the [shape](grh_data_shape.md) with $`\varrho`$ hyperbolic pairs and middle indices $`X_0\sqcup\{z\}`$. It sends the $`X_0`$ summand to its corresponding indices in $`Y_0`$ and sends $`0,\ldots,2\varrho`$, in order, to

```math
e_0,\ldots,e_{\varrho-1},\ z,\ e_{\varrho-1}^*,\ldots,e_0^*.
```

If $`\varrho=0`$, this list consists of $`z`$ alone. The inverse sends each index to its indicated preimage in the appropriate summand.

For $`0< j< m`$, the definition uses a bijection and its inverse, chosen from the equality of cardinalities

```math
\bigl|X_j\sqcup\mathrm{Fin}(2\varrho+1-j)\bigr|=|Y_j|.
```

Write $`L`$ for the stored logarithmic scale $`\log x`$ of the [admissible datum](grh_data_2.md) $`D`$. Its power and size conditions give $`m=2^{e+1}`$ and $`22\le s=22(e+1)\le32L`$ for some $`e\in\mathbb N`$. In particular $`L\ge22/32`$, so $`\exp((9/2)L)\ge1+(9/2)L>2`$. The bounds on $`r`$ and $`m`$ give

```math
r\ge\exp(5L)>2\exp(L/2)\ge m.
```

Thus the natural-number difference $`k=(r+1)-m`$ is [positive](../assets/grh_k_pos.md). The [lift-count identity](../assets/grh_m_eq_two_mul_varrho_add_two.md) applies to this datum and its truncated half-count, giving $`2\varrho+1=m-1`$. Since $`n_j\ge k\ge1`$, the $`n_j-1`$ initial indices of $`X_j`$ together with its last index give $`|X_j|=n_j`$. Also $`j< m`$ gives $`j\le m-1`$, so the string length is the ordinary difference $`m-1-j`$. The source therefore has cardinality

```math
k+j(t+1)+(m-1-j)=k+m-1+jt.
```

The finite base $`Y_0`$ has $`k+2\varrho+1`$ elements, counting the $`k`$ indices of $`X_0`$, the two strings, and $`z`$. Each additional block is the finite set $`\mathrm{Fin}(t)`$, so the [block cardinality formula](../assets/grh_block_index_card.md) gives $`|Y_j|=k+2\varrho+1+jt=k+m-1+jt`$. In particular, the extra string summand is empty at $`j=m-1`$. In both branches the forward and inverse maps compose to the identity on their respective sets.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L74-L75)

```lean
/-- For j<m, a bijection from the indices of X_j plus 2ϱ+1−j string indices to those of Y_j:
explicit for j=0, arbitrary by cardinality otherwise. -/
def indexEquivY : ∀ j < D.m, D.X j ⊕ Fin (2 * D.ϱ + 1 - j) ≃ D.Y j
  | 0, _ => D.shape.besselIndexEquiv | _ + 1, _ => Fintype.equivOfCardEq (by simp; grind [n])
```
