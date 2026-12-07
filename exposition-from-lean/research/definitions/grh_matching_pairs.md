---
type: definition
title: "Submodule of matching Schwartz–Bruhat pairs"
status: draft
depends_on: [grh_local_section, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "matchingPairs"
  module: "New.Exchange.BlockPartners"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/BlockPartners.lean"
  lines: "39-41"
  statement_hash: "0114cdbb6da1"
  proof_hash: "7b8d7563725b"
uses_definitions: []
---

## Statement

Let $`F`$ be a [semilocal field](grh_semilocal_field.md), with underlying commutative ring $`F`$ and distinguished compact open subring $`O`$. Let $`a,b,n`$ be finite index sets, let $`\chi`$ be a complex-valued multiplicative character of $`F`$, and let $`e:b\sqcup a\xrightarrow{\sim}n`$ be a bijection. Write $`M_{u,v}(F)`$ for matrices with row indices $`u`$ and column indices $`v`$, and $`\mathrm{GL}_u(F)`$ for the group of invertible matrices in $`M_{u,u}(F)`$.

For finite index sets $`c,d`$, let $`\ell_{c,d}`$ be the complex-linear functional on all functions $`\mathrm{GL}_c(F)\to\mathbb C`$ chosen by the existence of common coset representatives for primitive matrix products for $`F,c,d`$. With the accompanying family $`(r_q)`$ indexed by $`\mathrm{GL}_c(F)/\mathrm{GL}_c(O)`$, where $`\mathrm{GL}_c(O)`$ denotes its image in $`\mathrm{GL}_c(F)`$, the functional satisfies $`\ell_{c,d}(f)=\sum_{q\in T} f(r_q)`$ for every finite set $`T`$ of cosets containing every $`q`$ with $`f(r_q)\ne0`$. For arbitrary inputs the definition uses the chosen functional itself. For $`Y\in M_{d,c}(F)`$ and $`H:M_{d,c}(F)\to\mathbb C`$, the [local section](grh_local_section.md) is
```math
\mathsf L_{\chi,Y}(H)=\ell_{c,d}\bigl(g\mapsto\chi(\det g)H(Yg)\bigr).
```

We write $`\mathcal M_{\chi,e}`$ for the complex submodule of $`(M_{a,n}(F)\to\mathbb C)\times(M_{n,b}(F)\to\mathbb C)`$ consisting of the pairs $`(\Phi,\Psi)`$ satisfying all of the following conditions, with pointwise linear operations in each coordinate.

- $`\Phi`$ is locally constant, has compact support, and vanishes at every $`X`$ for which $`X^{\mathsf T}`$ has no left inverse over $`F`$. Equivalently, $`\Phi`$ can be nonzero only at matrices $`X`$ admitting $`R\in M_{n,a}(F)`$ with $`XR=I_a`$.
- $`\Psi`$ is locally constant, has compact support, and can be nonzero only at matrices $`Y`$ admitting $`L\in M_{b,n}(F)`$ with $`LY=I_b`$.
- For every $`k\in\mathrm{GL}_n(F)`$, let $`X_k=k^{-1}[a,\ast]\in M_{a,n}(F)`$ be the rows of the inverse selected by the right summand, given by $`(X_k)_{i,j}=(k^{-1})_{e(i),j}`$ for $`i\in a`$, and let $`Y_k=k[\ast,b]\in M_{n,b}(F)`$ be the column submatrix indexed by the left summand, given by $`(Y_k)_{j,i}=k_{j,e(i)}`$ for $`i\in b`$. Here elements of $`a`$ and of $`b`$ are viewed in $`b\sqcup a`$ through the two summand inclusions. The pair satisfies

  $`\displaystyle \mathsf L_{\chi,X_k^{\mathsf T}}(Z\mapsto\Phi(Z^{\mathsf T})) =\chi(\det k)\,\mathsf L_{\chi,Y_k}(\Psi).`$

The first two conditions say that $`(\Phi,\Psi)`$ lies in the product of the two Schwartz–Bruhat submodules. The last condition defines the kernel of the linear map whose $`k`$-coordinate is the left side minus the right side of the displayed equality. Thus $`\mathcal M_{\chi,e}`$ is the intersection of that product and that kernel.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/BlockPartners.lean#L39-L41)

```lean
/-- Pairs of Schwartz–Bruhat functions Φ on surjective, Ψ on injective matrices whose
χ(det)-averages over GL_a(F), GL_b(F) satisfy Φˇ(x_k) = χ(det k)Ψˇ(y_k) for all k in
GL_n(F), x_k the rows of k⁻¹ indexed by a, y_k the columns of k indexed by b. -/
def matchingPairs := .prod (schwartzBruhat (HasLeftInv ·ᵀ)) (schwartzBruhat HasLeftInv) ⊓
  (LinearMap.pi fun k ↦ (localSection χ (invLastRows e k)ᵀ ∘ₗ .funLeft ℂ ℂ transpose).coprod
  (-(χ k.1.det • localSection χ (firstCols e k)))).ker
```
