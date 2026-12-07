---
type: definition
title: "Chosen basic double-coset representative with prescribed residue kernel"
status: draft
depends_on: [lib_spherical_hecke_operators_gln, grh_residue_or_zero]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "basicCosetRep"
  module: "Lib.Weil.Unramified.HeckeGL"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeGL.lean"
  lines: "133-134"
  statement_hash: "e6c3762f25ae"
  proof_hash: "c59e89fa3411"
uses_definitions: []
---

## Statement

Let $`I`$ be a finite index set, let $`E`$ be a number field, and let $`w`$ be a finite place of $`E`$. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its valuation ring, $`k_w`$ for its residue field, and $`K_w=\mathrm{GL}_I(\mathcal O_w)\subseteq\mathrm{GL}_I(E_w)`$. For a $`k_w`$-linear subspace $`U\subseteq k_w^I`$, we write $`g_U\in\mathrm{GL}_I(E_w)`$ for the basic coset representative with residue kernel $`U`$, a matrix chosen as follows.

Set $`j=\dim_{k_w}U`$. Since $`j\leq\dim_{k_w}k_w^I=|I|`$, choose a subset $`S\subseteq I`$ of cardinality $`j`$. Let $`d_S`$ be the diagonal matrix with entry $`\varpi_w`$ at each index in $`S`$ and entry $`1`$ elsewhere, where $`\varpi_w`$ is the fixed chosen uniformizer at $`w`$. Write $`K_w\varpi^{(j)}K_w`$ for the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) of level $`j`$: the set of invertible matrices $`g`$ with integral entries, with $`\varpi_w g^{-1}`$ integral entrywise, and with $`\mathrm{ord}_w(\det g)=j`$ for the normalization $`\mathrm{ord}_w(\varpi_w)=1`$.

The matrix $`d_S`$ lies in $`K_w\varpi^{(j)}K_w`$, and the kernel of its entrywise reduction on column vectors in $`k_w^I`$ has dimension $`j`$. Apply the realization of a prescribed residue kernel in the same left coset to $`U`$ and $`d_S`$ with this equality of dimensions. The definition takes the chosen matrix from the resulting existence statement

```math
\exists g\in\mathrm{GL}_I(E_w),\qquad g\in K_w\varpi^{(j)}K_w\ \land\ \ker\mathrm{red}_w(g)=U\ \land\ g^{-1}d_S\in K_w.
```

Here $`\ker\mathrm{red}_w(g)\subseteq k_w^I`$ is the kernel after reduction: the kernel of the linear map $`k_w^I\to k_w^I`$ given by the entrywise image $`\mathrm{red}_w(g)`$ of $`g`$, where the [entrywise map](grh_residue_or_zero.md) $`\mathrm{red}_w`$ reduces elements of $`\mathcal O_w`$ modulo its maximal ideal and sends nonintegral elements to zero. For matrices in $`K_w\varpi^{(j)}K_w`$, every entry is integral, so $`\mathrm{red}_w(g)`$ is ordinary entrywise reduction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeGL.lean#L133-L134)

```lean
/-- For a subspace U of k_w^n, a chosen element of the double coset of diag(ϖ 1_j, 1), j = dim
U, whose reduction modulo w has kernel U. -/
def basicCosetRep := (((exists_subset_card_eq (U.finrank_le.trans_eq (finrank_pi _))).choose_spec.2
  ▸ diagGL_mem_basicDoubleCoset (v_uniformizer w) _).elim (exists_residueKer_mul_eq U)).choose
```
