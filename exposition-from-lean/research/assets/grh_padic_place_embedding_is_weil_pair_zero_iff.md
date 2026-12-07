---
type: lemma
title: "Weil pairs of exponent zero characterize inertia under a p-adic place embedding"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padic_place_embedding, grh_inertia_group, grh_is_weil_pair, grh_is_frob_2, grh_int_qp_bar, grh_induces_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "PadicPlaceEmbedding.isWeilPair_zero_iff"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "74-75"
---

## Statement

Let $`\ell`$ be a prime, $`E`$ a field with an algebra structure on $`\Omega`$, $`A`$ a valuation subring of $`\Omega`$, and $`h`$ a $`\ell`$-adic [place embedding](../definitions/grh_padic_place_embedding.md) for $`(E, A, \ell)`$ with homomorphism $`j : D_A \to \mathrm{Gal}(\overline{\mathbb{Q}}_\ell/\mathbb{Q}_\ell)`$. Then for every $`s \in D_A`$, $`(j(s),0)`$ is a [Weil pair](../definitions/grh_is_weil_pair.md) if and only if $`s`$ lies in the [inertia group](../definitions/grh_inertia_group.md) of $`A`$ in $`\mathrm{Gal}(\Omega/E)`$.

## Proof

Write $`K=\overline{\mathbb{Q}}_\ell`$, let $`B`$ be its [valuation ring](../definitions/grh_int_qp_bar.md), and let $`e:\Omega\to K`$ and $`j:D_A\to\mathrm{Gal}(K/\mathbb{Q}_\ell)`$ be the maps of $`h`$. Fix $`s\in D_A`$ and put $`g=j(s)`$. Since $`\ell^0=1`$, the [Weil pair](../definitions/grh_is_weil_pair.md) condition for $`(g,0)`$ says that $`g^{-1}`$ fixes the residue field of $`B`$. This is equivalent to $`g`$ fixing it, that is, to the [Frobenius condition with parameter one](../definitions/grh_is_frob_2.md) at $`B`$.

Because $`(e,j)`$ [induces](../definitions/grh_induces_place.md) $`A`$, we have $`A=e^{-1}(B)`$ and $`g(e(x))=e(sx)`$ for every $`x\in\Omega`$. Also $`\mathfrak m_A=e^{-1}(\mathfrak m_B)`$, since a nonzero $`x\in A`$ is a unit exactly when $`e(x^{-1})\in B`$. Thus, for $`x\in A`$, the congruence $`sx\equiv x\pmod{\mathfrak m_A}`$ is equivalent to $`g(e(x))\equiv e(x)\pmod{\mathfrak m_B}`$. In particular, if $`g`$ fixes the residue field of $`B`$, then $`s`$ satisfies the [same condition](../definitions/grh_is_frob_2.md) at $`A`$ and lies in inertia.

Conversely, suppose $`s`$ lies in inertia. Then $`g(y)-y\in\mathfrak m_B`$ for every $`y\in e(A)`$. For $`\alpha\in K`$, let $`P`$ be its monic minimal polynomial over $`\mathbb Q_\ell`$, of degree $`d\ge 1`$. By density of $`\mathbb Q`$ in $`\mathbb Q_\ell`$, choose monic degree-$`d`$ polynomials $`P_n`$ over $`\mathbb Q`$ converging coefficientwise to $`P`$. Each $`P_n`$ splits over $`e(\Omega)`$, since $`\Omega`$ is an algebraic closure of $`\mathbb Q`$ and $`e`$ fixes $`\mathbb Q`$. Factoring $`P_n(\alpha)`$ and choosing a root $`\beta_n`$ closest to $`\alpha`$ gives $`|\alpha-\beta_n|_\ell^d\le |P_n(\alpha)|_\ell`$. Since $`P_n(\alpha)\to P(\alpha)=0`$, the roots $`\beta_n\in e(\Omega)`$ converge to $`\alpha`$, proving density in $`K`$. Since $`B`$ is open, $`e(A)=e(\Omega)\cap B`$ is dense in $`B`$. The map $`y\mapsto g(y)-y`$ is continuous because $`g`$ is an $`\ell`$-adic isometry, and $`\mathfrak m_B=\{z\in K:|z|_\ell<1\}`$ is closed because every open ball in an ultrametric field is closed. Hence the congruence holds throughout $`B`$, so $`g`$ fixes its residue field.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L74-L75)

```lean
lemma PadicPlaceEmbedding.isWeilPair_zero_iff {s} : IsWeilPair (h.toGp s) 0 ↔
  s ∈ inertiaGroup _ A := _root_.isWeilPair_zero_iff.trans isFrob_iff
```
