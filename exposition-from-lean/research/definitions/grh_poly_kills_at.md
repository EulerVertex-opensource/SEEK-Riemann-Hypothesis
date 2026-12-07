---
type: definition
title: "Polynomial annihilation at a valuation place"
status: draft
depends_on: [grh_is_killed_by, grh_induces_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyKillsAt"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "40-42"
  statement_hash: "01117dad7284"
  proof_hash: "ec0ecd0495b8"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime natural number, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a field with a specified algebra map $`E\to\Omega`$. Put $`F=\overline{\mathbb Q}_\ell`$. Let $`m`$ be a finite index set and let $`r\colon\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_m(F)`$ be a group homomorphism. Let $`A`$ be a valuation subring of $`\Omega`$, allowing $`A=\Omega`$ with the trivial valuation. Write $`v_A`$ for its multiplicative valuation and $`D_A`$ for its stabilizer in $`\mathrm{Gal}(\Omega/E)`$. Let $`s\in\mathrm{Gal}(\Omega/E)`$ and $`P(X)=\sum_i c_iX^i\in F[X]`$.

We say that $`P`$ annihilates $`r`$ at $`(A,s)`$ exactly when both of the following conditions hold.

1. If $`v_A(\ell)=1`$, then $`P(r(s))=0`$ in the matrix ring over $`F`$, with each coefficient $`c_i`$ acting as the scalar matrix $`c_i I`$.
2. For every $`\ell`$-adic embedding $`L\in\mathrm{Emb}_\ell(A)`$ inducing $`A`$ and every $`k\in\mathbb N`$, if $`s\in D_A`$, write $`t\in D_A`$ for $`s`$ viewed as an element of $`D_A`$. If $`(j(t),k)`$ is a Weil pair, then $`P`$ [kills](grh_is_killed_by.md) $`\beta_{t,k}`$ on $`\rho`$: the representation $`\rho=r|_{D_A}`$, the restriction of $`r`$ to $`D_A`$, is potentially crystalline relative to $`j`$, and $`\sum_i(1\otimes c_i)\beta_{t,k}^{\,i}=0`$ in $`\mathrm{End}_B(V)`$. Here $`j`$ is the group map of $`L`$, $`\rho`$ acts on the column vectors $`T=F^m`$ by $`\rho(g)x=r(g)x`$, and $`V=B\otimes_{\mathbb Z_\ell}T`$ for the crystalline period ring $`B=B_{\mathrm{cris}}`$ (Colmez’s $`B_{\max}`$). In the polynomial evaluation, $`1\otimes c_i`$ denotes the endomorphism $`b\otimes x\mapsto b\otimes(c_i x)`$, and powers are taken under composition.

An $`\ell`$-adic embedding $`L\in\mathrm{Emb}_\ell(A)`$ consists of a field embedding $`e\colon\Omega\to F`$, a group homomorphism $`j\colon D_A\to G_\ell=\mathrm{Gal}(F/\mathbb Q_\ell)`$ with open image, and the condition that $`(e,j)`$ [induces](grh_induces_place.md) $`A`$ and identifies $`D_A`$ with a decomposition group in $`G_\ell`$. This condition requires $`e^{-1}(\mathcal O_F)=A`$ for the valuation ring $`\mathcal O_F`$ of $`F`$, and $`j(g)(e(x))=e(g(x))`$ for all $`g\in D_A`$ and $`x\in\Omega`$. It also requires $`j`$ to be an open embedding with image equal to the subgroup of $`G_\ell`$ fixing the image of $`E`$ under $`E\to\Omega\xrightarrow{e}F`$ pointwise.

The pair $`(j(t),k)`$ is a Weil pair if $`j(t)^{-1}`$ stabilizes $`\mathcal O_F`$ and $`j(t)^{-1}(x)\equiv x^{\ell^k}\pmod{\mathfrak m_F}`$ for every $`x\in\mathcal O_F`$, where $`\mathfrak m_F`$ is the maximal ideal of $`\mathcal O_F`$. In particular, $`k=0`$ is the inertia case.

For the given $`j`$, let $`D_{\mathrm{pcris}}`$ be the set of $`d\in V`$ for which there exists a neighborhood $`U`$ of $`1`$ in $`G_\ell`$ such that $`(j(g)\otimes\rho(g))d=d`$ for every $`g\in D_A`$ with $`j(g)\in U`$. Potential crystallinity means that $`D_{\mathrm{pcris}}`$ spans $`V`$ over $`B`$. With $`\varphi`$ denoting Frobenius on $`B`$, the operator $`\beta_{t,k}`$ is the chosen $`B`$-linear endomorphism of $`V`$ satisfying

```math
\beta_{t,k}(d)=\bigl((\varphi^k\circ j(t))\otimes\rho(t)\bigr)d
\qquad\text{for every }d\in D_{\mathrm{pcris}},
```

if such an endomorphism exists. The definition assigns an arbitrary endomorphism otherwise. The universal condition in item 2 is vacuous when there is no place embedding or when $`s\notin D_A`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L40-L42)

```lean
/-- P kills s at A: P(r(s)) = 0 if ℓ is a unit at A, and `IsKilledBy` holds for every Weil
pair (s, k) along every embedding in ℚ̄_ℓ inducing A. -/
def PolyKillsAt s P := (A.valuation ℓ = 1 → Polynomial.aeval (r s).1 P = 0) ∧
  ∀ [L : PadicPlaceEmbedding ..] ⦃h k⦄, IsWeilPair (L.toGp ⟨s, h⟩) k →
  IsKilledBy (decompRep r A) ⟨s, h⟩ k P
```
