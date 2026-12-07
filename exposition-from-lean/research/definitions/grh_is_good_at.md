---
type: definition
title: "Goodness of a Galois representation at a valuation subring"
status: draft
depends_on: [grh_is_crystalline]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsGoodAt"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "30-31"
  statement_hash: "6f0c2cb42de6"
  proof_hash: "9b0102e187cc"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`E`$ be a field equipped with a field map $`\iota:E\to\Omega`$, and let $`m`$ be a finite index type. Let $`r:\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_m(\overline{\mathbb Q}_\ell)`$ be a group homomorphism. Let $`A`$ be a valuation subring of $`\Omega`$, allowing $`A=\Omega`$ with the trivial valuation, and write $`v_A`$ for its multiplicative valuation. Let $`D_A`$ be the subgroup of $`\mathrm{Gal}(\Omega/E)`$ stabilizing $`A`$, and let $`I_A`$ be the subgroup of $`D_A`$ acting trivially on the residue field of $`A`$.

We say that $`r`$ is good at $`A`$ if the following two conditions hold.

1. If $`v_A(\ell)=1`$, where $`\ell`$ is viewed in $`\Omega`$, then $`r(s)=1`$ for every $`s\in I_A`$, with $`1`$ denoting the identity matrix.
2. For every pair $`(e,j)`$ satisfying the conditions below, the restriction $`r|_{D_A}`$ of $`r`$ to $`D_A`$ is [crystalline](grh_is_crystalline.md) for the action on the period ring induced by $`j`$. Here $`e:\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$ is a field embedding and $`j:D_A\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ is a group homomorphism with open image. The inverse image under $`e`$ of the $`\ell`$-adic valuation ring in $`\overline{\mathbb Q}_\ell`$ must equal $`A`$, and $`j(g)(e(x))=e(g(x))`$ must hold for all $`g\in D_A`$ and $`x\in\Omega`$. In addition, $`j`$ must be an open embedding whose image is exactly the subgroup of $`G_\ell`$ fixing $`e(\iota(E))`$ pointwise.

In condition 2, set $`T=(\overline{\mathbb Q}_\ell)^m`$, with $`D_A`$ acting on column vectors by $`g\cdot t=r(g)t`$, and let $`B=B_{\mathrm{cris}}`$ be the period ring, Colmez’s $`B_{\max}=B^+[1/\mu]`$. On $`B\otimes_{\mathbb Z_\ell}T`$, the action associated with $`(e,j)`$ sends $`b\otimes t`$ to $`j(g)(b)\otimes r(g)t`$ for $`g\in D_A`$. Crystallinity means that the elements fixed by every $`g\in D_A`$ span $`B\otimes_{\mathbb Z_\ell}T`$ over $`B`$. The second condition holds vacuously if there is no such pair $`(e,j)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L30-L31)

```lean
/-- r is trivial on the inertia group of A if ℓ is a unit at A, and crystalline along every
embedding in Q̄_ℓ inducing A. -/
def IsGoodAt := (A.valuation ℓ = 1 → ∀ s ∈ inertiaGroup _ A, r s = 1) ∧
  ∀ [PadicPlaceEmbedding E A ℓ], IsCrystalline (decompRep r A)
```
