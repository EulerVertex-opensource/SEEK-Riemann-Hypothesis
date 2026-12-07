---
type: lemma
title: "A nonzero terminal discriminant implies the last level"
status: draft
source:
  kind: note
depends_on: [grh_map_term_disc_eq_norm]
uses_definitions: [grh_term_disc, grh_filling_has_level, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.hasLevel_last"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "230-231"
  statement_hash: "6740dfe4730a"
  proof_hash: "d509cf25b4b4"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Write $`\overline{x}`$ for CM conjugation. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$, let $`N`$ be its prime, and put $`n=\varrho+1`$.

Let $`\gamma\in G_S(E)`$, the unitary group over $`E`$ for the Gram matrix $`J`$ with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$ and middle block $`\mathrm{diag}(I_\kappa,-N)`$, with $`-N`$ on the basis vector $`z`$. Let $`F`$ be the matrix with ordered columns $`(e_1,\ldots,e_\varrho,z)`$, indexed from $`0`$, and let $`Z=F^*J\gamma F`$, where $`F^*`$ is the conjugate transpose. For $`0\le j\le n`$, write $`D_j`$ for the determinant of the upper-left $`j\times j`$ submatrix of $`Z`$, with $`D_0=1`$. Define the terminal discriminant by

```math
\mathfrak d_S(\gamma)=D_n\overline{D_n}-N^2D_{n-1}\overline{D_{n-1}}\in E.
```

For an integer $`0\le j\le n`$, $`\gamma`$ has level $`j`$ if all of the following hold:

- There exists $`c\in E`$ with $`c\overline c=1`$ such that, for every integer $`a`$ with $`j\le a< n`$, there exist $`x,y\in E^n`$ with $`Fx=\gamma Fy`$, $`x_a=c`$, $`y_a=1`$, and $`x_b=y_b=0`$ for every integer $`b`$ with $`a< b< n`$.
- $`D_j\ne0`$.
- $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$.

If $`\mathfrak d_S(\gamma)\ne0`$, then $`\gamma`$ has level $`n`$, the last index of $`\{0,\ldots,\varrho+1\}`$.

## Proof

Assume $`\mathfrak d_S(\gamma)\ne0`$. At $`j=n`$, choose $`c=1`$. Then $`c\overline c=1`$, and the condition on the coefficient vectors is vacuous because there is no integer $`a`$ with $`n\le a< n`$.

To prove $`D_n\ne0`$, choose an infinite place $`v`$ of $`E`$. Such a place exists because $`E`$ is a number field. Indeed, a primitive element for $`E/\mathbb Q`$ can be sent to a complex root of its minimal polynomial to obtain an embedding into $`\mathbb C`$, which induces an infinite place. By [the identification of the term discriminant with its complex absolute value](grh_map_term_disc_eq_norm.md),

```math
\Phi_v(\mathfrak d_S(\gamma))=|\Phi_v(\mathfrak d_S(\gamma))|,
```

where the absolute value on the right is viewed in $`\mathbb C`$ via the inclusion $`\mathbb R\hookrightarrow\mathbb C`$. The embedding $`\Phi_v`$ is injective, so $`\mathfrak d_S(\gamma)\ne0`$ makes this common value a strictly positive real number.

By the compatibility of complex embeddings with CM conjugation, $`\Phi_v`$ carries CM conjugation to complex conjugation. It also preserves the image of the natural number $`N`$. Applying it to the definition of $`\mathfrak d_S(\gamma)`$ and using $`w\overline w=|w|^2`$ in $`\mathbb C`$ gives

```math
\Phi_v(\mathfrak d_S(\gamma))=|\Phi_v(D_n)|^2-N^2|\Phi_v(D_{n-1})|^2.
```

If $`D_n=0`$, the right-hand side is nonpositive, contradicting strict positivity. Thus $`D_n\ne0`$. Finally, both sides of $`\varrho< n\iff\mathfrak d_S(\gamma)\ne0`$ hold, since $`n=\varrho+1`$ and $`\mathfrak d_S(\gamma)\ne0`$ by hypothesis. This verifies every condition for level $`n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L230-L231)

```lean
lemma hasLevel_last (h : S.termDisc γ ≠ 0) : S.HasLevel (last _) γ := ⟨⟨1, by simp; lia⟩, fun e ↦ by
  have := map_termDisc_eq_norm (γ := γ) ofNonempty; simp_all [leadingMinor, neg_eq_self], by grind⟩
```
