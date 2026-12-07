---
type: definition
title: "The chosen Galois representation of an isotypic space"
status: draft
depends_on: [grh_attached, grh_hecke_poly_at, grh_space_2, grh_isotypic_2, grh_hecke_eigenvalues, grh_most_frobenii]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Isotypic.galRep"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "68-68"
  statement_hash: "ed5e7e57cf25"
  proof_hash: "4db82fb34c65"
uses_definitions: []
---

## Statement

Let $`\ell\in\mathbb N`$ be prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$, where $`\overline{\mathbb Q}_\ell`$ is the algebraic closure of $`\mathbb Q_\ell`$. Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set and put $`N=|n|`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) over $`E`$ with index set $`n`$ and all signs equal to $`1`$, with matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and point $`u\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`u^*J_{\mathbb A_E}u=I_n`$. Here $`u^*`$ is the conjugate transpose, and $`J_{\mathbb A_E}`$ is obtained by applying the adelic embedding entrywise, using the chosen complex embeddings at the infinite places. Let $`\kappa`$ be a weight for $`E`$, consisting of a function $`\mathbb N\to\mathbb N`$ giving column counts by height and an integer determinant exponent at each infinite place.

Let $`x\in\mathrm{Isot}_\kappa(V)`$ be an [isotypic subspace](grh_isotypic_2.md). It is a complex subspace of $`\mathcal A_\kappa(V)`$, possibly zero, with the property that there exists a family of sequences $`t_w\colon\mathbb N\to\mathbb C`$ indexed by the finite places of $`E`$ such that, for every form $`f`$ in the ambient space, $`f\in x`$ if and only if the following holds at all but finitely many finite places $`w`$: if $`w`$ is split, then $`f`$ is spherical at $`w`$ and $`T_{w,j}f=t_w(j)f`$ for every $`j\in\mathbb N`$. Here $`T_{w,j}`$ is the split Hecke operator. Now equip the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$ with an $`E`$-algebra structure and write $`G=\mathrm{Gal}(\Omega/E)`$.

Let $`(t_{x,w})_w`$ be the [chosen system of Hecke eigenvalues](grh_hecke_eigenvalues.md) of $`x`$, a choice of such a family. For each finite place $`w`$, let $`q_w`$ be its residue field cardinality, and let $`H_{x,w}`$ be the [Hecke polynomial](grh_hecke_poly_at.md)

```math
H_{x,w}(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t_{x,w}(j)X^{N-j}.
```

We write $`\rho_{x,\ell}\colon G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ for a group homomorphism chosen, by Hilbert's choice operator, among the homomorphisms $`\rho\colon G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ that are [attached](grh_attached.md) to the polynomial family $`(H_{x,w})_w`$ with the comparison map $`j=\mathrm{id}_G`$, in the sense of $`\mathrm{Attached}_{\ell,\iota_\ell}`$. Attachment requires that $`\rho`$ be continuous, that $`j`$ be open, and that any matrix $`A`$ in the $`\overline{\mathbb Q}_\ell`$-linear span of $`\rho(G)`$ with $`\mathrm{tr}(A\rho(g))=0`$ for every $`g\in G`$ be zero. The identity comparison map is open.

It also requires that for every real $`\eta>0`$, eventually along the [filter](grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenii, a Frobenius datum $`y=(w,\mathcal A,s)`$ satisfies the following condition. For every $`g\in G`$ with $`j(g)=s`$ and every $`i\in\mathbb N`$,

```math
\left\|[X^i]\bigl(\det(XI_n-\rho(g))-\iota_\ell(H_{x,w})(X)\bigr)\right\|_\ell\le \eta.
```

Here $`\iota_\ell`$ acts on polynomial coefficients. The datum has $`q_w`$ prime, a valuation ring $`\mathcal A`$ of $`\Omega`$ above $`w`$, and a geometric Frobenius $`s\in G`$ at $`\mathcal A`$, meaning that the Frobenius condition at $`\mathcal A`$ is imposed on $`s^{-1}`$. A property holds eventually along $`\mathcal F_E`$ if every nonempty open subset $`U`$ of $`G`$ contains a nonempty open subset $`O\subseteq U`$ such that, for all but finitely many finite places $`w`$, every Frobenius datum over $`w`$ with $`s\in O`$ has the property.

If some homomorphism is attached in this sense, $`\rho_{x,\ell}`$ is one that is. If none exists, $`\rho_{x,\ell}`$ is an arbitrary homomorphism $`G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L68-L68)

```lean
/-- A chosen representation Gal(Ω/E) → GL_n(Q̄_ℓ) attached to the Hecke polynomials of the
isotypic space x; arbitrary if none exists. -/
def Isotypic.galRep [Algebra E Ω] := epsilon (Attached (n := n) x.heckePolyAt)
```
