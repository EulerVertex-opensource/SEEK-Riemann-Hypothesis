---
type: definition
title: "Finite type at a valuation subring"
status: draft
depends_on: [grh_is_pot_crys]
uses_definitions: [grh_inertia_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsFiniteTypeAt"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "35-36"
  statement_hash: "a9e20e101f8d"
  proof_hash: "3cb4f75f6c2e"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a field with a specified embedding into $`\Omega`$. Let $`m`$ be a finite index set, let $`\Gamma=\mathrm{Gal}(\Omega/E)`$, and let $`r\colon\Gamma\to\mathrm{GL}_m(\overline{\mathbb Q}_\ell)`$ be a group homomorphism. Here $`\mathrm{GL}_m`$ consists of the invertible matrices with rows and columns indexed by $`m`$. Let $`A`$ be any valuation subring of $`\Omega`$, including $`\Omega`$ itself, and write $`v_A`$ for its multiplicative valuation. Let $`D_A`$ be the subgroup of $`\Gamma`$ stabilizing $`A`$, and let $`I_A`$ be the inertia group, the subgroup of $`D_A`$ whose elements act trivially on the residue field of $`A`$.

We say that $`r`$ is of finite type at $`A`$ if both conditions hold.

1. If $`v_A(\ell)=1`$, with $`\ell`$ viewed in $`\Omega`$, then there is an identity neighborhood $`U`$ in the Krull topology of $`\Gamma`$ such that $`r(s)`$ is the identity matrix for every $`s\in U\cap I_A`$.

2. For every pair consisting of a field embedding $`e\colon\Omega\to\overline{\mathbb Q}_\ell`$ and a group homomorphism $`j\colon D_A\to G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ with the following properties, the restriction $`r|_{D_A}`$ of $`r`$ to $`D_A`$ is [potentially crystalline](grh_is_pot_crys.md) with respect to $`j`$. The properties are that the inverse image under $`e`$ of the valuation ring of $`\overline{\mathbb Q}_\ell`$ is $`A`$, that $`j(g)(e(x))=e(g(x))`$ for every $`g\in D_A`$ and $`x\in\Omega`$, and that $`j`$ is an open embedding whose image is exactly the subgroup of $`G_\ell`$ fixing $`e(E)`$ pointwise. This condition is vacuous if there is no such pair.

In condition 2, let $`T=(\overline{\mathbb Q}_\ell)^m`$ be the column-vector space with action $`\rho(g)t=r(g)t`$ for $`g\in D_A`$. Let $`B`$ be the period ring $`B_{\mathrm{cris}}=B^+[1/\mu]`$, Colmez's $`B_{\max}`$. Potential crystallinity means that $`B\otimes_{\mathbb Z_\ell}T`$ is spanned over $`B`$ by the elements $`z`$ with the following property. There is an identity neighborhood $`V`$ in $`G_\ell`$, which may depend on $`z`$, such that $`(j(g)\otimes\rho(g))z=z`$ for every $`g\in D_A`$ with $`j(g)\in V`$. On pure tensors this action sends $`b\otimes t`$ to $`j(g)(b)\otimes r(g)t`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L35-L36)

```lean
/-- r is trivial on the inertia elements near 1 if ℓ is a unit at A, and potentially crystalline
along every embedding in Q̄_ℓ inducing A. -/
def IsFiniteTypeAt := (A.valuation ℓ = 1 → ∀ᶠ s in nhds 1, s ∈ inertiaGroup _ A → r s = 1) ∧
  ∀ [PadicPlaceEmbedding E A ℓ], IsPotCrys (decompRep r A)
```
