---
type: definition
title: "Even Selmer cocycles with Tate-twisted coefficients"
status: draft
depends_on: [grh_coeff_ring, grh_selmer_module, grh_conj_gal_2]
uses_definitions: [grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "evenClasses"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "136-138"
  statement_hash: "e550a8f9353a"
  proof_hash: "1b1ed486e428"
---

## Statement

Let $`\ell`$ be a prime natural number. Let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$ and containing a primitive $`5040`$th root of unity. Let $`O\in\mathrm{Coef}_\ell`$ be a [coefficient ring](grh_coeff_ring.md), the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure $`\overline{\mathbb Q}_\ell`$, let $`S`$ be any subset of the finite places of $`E`$, and let $`\nu,e\in\mathbb N`$.

Put $`G=\mathrm{Gal}(\Omega/E)`$, $`B=O/\ell^\nu O`$ (the quotient by a principal ideal), and let $`\chi_\ell\colon G\to\mathbb Z_\ell^\times`$ be the $`\ell`$-adic cyclotomic character. Write $`\mathsf c`$ for the chosen complex conjugation in $`\mathrm{Gal}(\Omega/\mathbb Q)`$, $`g\mapsto g^{\mathsf c}=\mathsf c g\mathsf c`$ for [conjugation](grh_conj_gal_2.md) by $`\mathsf c`$, and $`\overline S`$ for the set of complex conjugates of the places in $`S`$. Let $`T`$ be the union of $`S`$, $`\overline S`$, and the set $`\{w\mid\ell\}`$ of finite places dividing $`\ell`$.

We write $`\mathrm{Sel}^+_S((O/\ell^\nu)(-e))`$ for the set of locally constant functions $`c\colon G\to B`$ satisfying all of the following conditions. In the [Selmer module](grh_selmer_module.md) for $`B(-e)`$ with allowed ramification set $`T`$ and empty relation set, take the submodule of cocycles vanishing on $`D_A\cap\ker\chi_\ell`$ for every valuation subring $`A`$ of $`\Omega`$ above $`\ell`$, where $`D_A`$ is its decomposition subgroup in $`G`$. The stated set is the part of this submodule fixed by precomposition with $`g\mapsto g^{\mathsf c}`$. A function to $`B^{\mathbf 1}`$, for a one-point index set $`\mathbf 1`$, is identified with its value in $`B`$.

- For every $`g,h\in G`$, the Tate-twisted cocycle identity holds:

  $`\displaystyle c(gh)=c(g)+\chi_\ell(g)^{-e}c(h),`$

  where the scalar acts through the coefficient map $`\mathbb Z_\ell\to O\to B`$.
- For every finite place $`v\notin T`$ and every valuation subring $`A`$ of $`\Omega`$ lying over $`v`$, the function $`c`$ vanishes on the inertia subgroup of $`A`$ in $`G`$. The additional relation set in the Selmer module is empty.
- For every $`g\in G`$, one has $`c(g^{\mathsf c})=c(g)`$, with $`g`$ viewed inside $`\mathrm{Gal}(\Omega/\mathbb Q)`$ for the conjugation.
- For every $`g\in G`$, if there exists a valuation subring $`A`$ of $`\Omega`$ whose maximal ideal contains the image of $`\ell`$ in $`\Omega`$ such that $`g`$ belongs to the decomposition subgroup of $`A`$ in $`G`$ and $`\chi_\ell(g)=1`$ in $`\mathbb Z_\ell^\times`$, then $`c(g)=0`$. This condition uses the cyclotomic kernel for every $`e`$, including $`e=0`$.

When $`\nu=0`$, $`B`$ is the zero ring, so the set consists of the zero function.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L136-L138)

```lean
/-- The even classes: locally constant cocycles c in (O/ℓ^ν)(−e), unramified off ℓ, S and S̄,
with c(g^c) = c(g), vanishing on the elements of decomposition groups above ℓ in ker cyc. -/
def evenClasses (O : CoeffRing ℓ) S ν e := {c ∈ selmerModule (tateTwist ℓ E O e)
  (placesDividing E ℓ ∪ .conjClosure S) ∅ (QuotSpan (ℓ ^ ν : ↑O)) |
  (∀ g, c (conjGal g) = c g) ∧ ∀ g ∈ shaLocalSet ℓ E 1, c g = 0}
```
