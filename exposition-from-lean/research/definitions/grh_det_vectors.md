---
type: definition
title: "Determinant vectors in the pair Fock space"
status: draft
depends_on: [grh_pair_fock, grh_is_rapid_datum, grh_det_vector_fn, grh_weil_data, grh_is_vacuum_model, grh_real_heis, grh_pos_coord_matrix, grh_real_vec_2, grh_vec_to_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detVectors"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "41-42"
  statement_hash: "20e709d9a067"
  proof_hash: "57eee3ac91ae"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for the set of infinite places and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the adele ring, where $`\mathbb A_{E,f}`$ is the finite adele ring. Let $`n`$ and $`r`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon r\to\mathbb Z^\times`$. Put $`J=V_E^\infty\times(r\times n)`$ and $`\varepsilon_{w,a,i}=t(a)s(i)`$. The ambient space is the [Fock space for the pair](grh_pair_fock.md) $`\mathcal F_{s,t}`$, the [vacuum model](grh_is_vacuum_model.md) of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ on $`\mathbb C^J`$ for the sign array $`\varepsilon`$. Its vectors are evaluated pointwise as complex-valued functions on $`\mathbb C^J`$.

For $`k\in\mathbb N`$ and $`m\colon V_E^\infty\to\mathbb N`$, we write $`\mathcal V^{\det}_{k,m}`$ for the subset of $`\mathcal F_{s,t}`$ consisting of the vectors $`v`$ satisfying both of the following conditions.

1. The vector $`v`$ is [rapid](grh_is_rapid_datum.md): for every $`N\in\mathbb N`$, the extended nonnegative integral

   $`\displaystyle \int_{\mathbb C^J}(1+\|u\|_\infty)^N |v(u)|\,d\mu(u)`$

   is finite. Here $`\|\cdot\|_\infty`$ is the coordinate sup norm and $`\mu`$ is Lebesgue measure scaled by $`\pi^{-|J|}`$.

2. There exist $`c\in\mathbb C`$ and $`F\in\mathrm{Mat}_{n\times r}(\mathbb A_E)`$ such that for every $`u\in\mathbb C^J`$,

   $`\displaystyle v(u)=c\exp\!\left(-\frac12\sum_{j\in J}|u_j|^2\right) \overline{\prod_{w\in V_E^\infty} \det\bigl(\mathsf M_w(u)[R_+,R_+]\bigr)^{m(w)} \det\bigl(\mathsf M_w(u)[R_-,R_-]\bigr)^{m(w)+2k}}.`$

   That is, $`v=f^{\det}_{k,m,c,F}`$ is a [Gaussian-weighted product of determinant powers](grh_det_vector_fn.md). Here $`R_+=\{a\in r:t(a)=1\}`$ and $`R_-=\{a\in r:t(a)=-1\}`$, and the two determinants use the indicated principal submatrices. The square matrix $`\mathsf M_w(u)`$ is the [equal-sign coordinate matrix](grh_pos_coord_matrix.md) at $`w`$ for $`s`$, $`t`$ and $`F`$. It is obtained by applying the positive projection $`P_+`$ for $`\varepsilon`$ to $`u`$ by matrix–vector multiplication, which retains the coordinates that join equal signs, then the [archimedean vector embedding](grh_real_vec_2.md) $`\lambda_\infty`$ followed by the [matrix of a function on index pairs](grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$ to form an $`r\times n`$ adelic matrix, multiplying that matrix on the right by $`F`$, and taking its component at the infinite place $`w`$. The determinant of an empty principal submatrix and the empty product are both $`1`$. A zeroth power is $`1`$, including when the base is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L41-L42)

```lean
/-- Determinant vectors: v is rapid and equals the function `detVectorFn` s t k m c F for some
constant c and matrix F. -/
def detVectors k m :=
  {v : PairFock E s t | IsRapidDatum v ∧ ∃ c F, ∀ u, v u = detVectorFn s t k m c F u}
```
