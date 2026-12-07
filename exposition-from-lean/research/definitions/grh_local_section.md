---
type: definition
title: "Determinant-weighted local section functional"
status: draft
depends_on: [grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localSection"
  module: "New.Exchange.BlockPartners"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/BlockPartners.lean"
  lines: "33-34"
  statement_hash: "fefdcac38439"
  proof_hash: "200f040b03b0"
uses_definitions: []
---

## Statement

Let $`F`$ be a [semilocal field](grh_semilocal_field.md) with distinguished subring $`O`$. Let $`b`$ and $`n`$ be finite index sets, let $`\chi`$ be a complex-valued multiplicative character of $`F`$, and let $`y\in\mathrm{Mat}_{n\times b}(F)`$. Put $`G=\mathrm{GL}_b(F)`$ and $`Q=G/\mathrm{GL}_b(O)`$, where $`\mathrm{GL}_b(O)`$ is viewed in $`G`$ via the inclusion $`O\hookrightarrow F`$. Write $`\bar g`$ for the underlying matrix of $`g\in G`$.

For the fixed $`F,b,n`$, choose a complex-linear functional $`\ell`$ on all functions $`G\to\mathbb C`$ by the existence theorem for common coset representatives for primitive matrix products (proved below). Fix a map $`r\colon Q\to G`$ witnessing its two properties. First, for every finite subset $`t\subseteq Q`$ and every $`f\colon G\to\mathbb C`$ with $`f(r(q))=0`$ for all $`q\notin t`$, one has $`\ell(f)=\sum_{q\in t}f(r(q))`$. Second, for every $`z\in\mathrm{Mat}_{n\times b}(F)`$ with a left inverse over $`F`$, there is a unique $`q\in Q`$ for which $`z\overline{r(q)}`$ is primitive over $`O`$, and there is a unique $`q\in Q`$ for which $`z(\overline{r(q)})^{-1}`$ is primitive over $`O`$. Here a matrix is primitive over $`O`$ if its entries lie in $`O`$ and it has a left inverse whose entries lie in $`O`$.

To prove existence, put $`K=\mathrm{GL}_b(O)`$ and take $`g\in q`$ for each $`q\in Q`$. Since $`O\subseteq F`$ is a valuation pair and $`b`$ is finite, [Smith normal form](../assets/grh_smith_normal_form.md) gives $`g=aDc`$ with $`a,c\in K`$ and $`D`$ diagonal, identifying group elements with their matrices. Right multiplication by $`c^{-1}a^{\mathsf T}\in K`$ gives a symmetric representative $`s(q)=aDa^{\mathsf T}`$ of $`q`$. The automorphism $`g\mapsto(g^{\mathsf T})^{-1}`$ preserves $`K`$, so it permutes $`Q`$. It takes $`s(q)`$ to $`s(q)^{-1}`$, hence these inverses also meet each coset exactly once.

For a left-invertible $`z`$, [primitive reduction](../assets/grh_gap_exists_is_primitive_matrix_mul.md) applies to the same valuation pair with finite index sets $`n,b`$ and weight zero. It gives $`u\in G`$ with $`zu`$ primitive. If $`zg`$ is also primitive, integral left inverses $`A`$ of $`zu`$ and $`B`$ of $`zg`$ give $`u^{-1}g=A(zg)`$ and $`g^{-1}u=B(zu)`$, so $`g\in uK`$. Conversely, for $`g=uk`$ with $`k\in K`$, the matrix $`(zu)k`$ is integral and has integral left inverse $`k^{-1}A`$, where $`A`$ is an integral left inverse of $`zu`$. Thus each of the families $`s(q)`$ and $`s(q)^{-1}`$ meets the required coset $`uK`$ exactly once. Finally, the inclusion of the finitely supported functions on $`Q`$ into $`\mathbb C^Q`$ is injective, so by linear duality their summation functional extends to a linear functional $`S`$ on $`\mathbb C^Q`$. The pair consisting of $`f\mapsto S(f\circ s)`$ and $`s`$ witnesses the existence theorem.

We write $`\mathsf L_{\chi,y}`$ for the local section, the complex-linear map from all functions $`\mathrm{Mat}_{n\times b}(F)\to\mathbb C`$ to $`\mathbb C`$ defined by

```math
\mathsf L_{\chi,y}(\Psi)=\ell\bigl(g\mapsto\chi(\det\bar g)\,\Psi(y\bar g)\bigr).
```

Thus, whenever only finitely many $`q\in Q`$ give nonzero summands, its value is

```math
\sum_{q\in Q}\chi(\det\overline{r(q)})\,\Psi(y\overline{r(q)}),
```

interpreted as the finite sum over those indices. For infinite support the defining formula still uses the selected $`\ell`$. The definition applies to every $`y`$ of the stated size.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/BlockPartners.lean#L33-L34)

```lean
/-- The functional Ψ ↦ ℓ(g ↦ χ(det g)Ψ(yg)), with ℓ chosen from `exists_common_coset_reps`: the sum
of χ(det r_q)Ψ(y·r_q) over the representatives r_q whenever finitely many terms are non-zero. -/
def localSection :=
  (@exists_common_coset_reps F _ b n).choose ∘ₗ .mulLeft ℂ (χ ·.1.det) ∘ₗ .funLeft ℂ ℂ (y * ·.1)
```
