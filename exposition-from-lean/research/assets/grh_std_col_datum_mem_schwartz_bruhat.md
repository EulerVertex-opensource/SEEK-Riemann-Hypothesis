---
type: lemma
title: "The standard column datum is a Schwartz–Bruhat function on the left-invertible matrix locus"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_matrix_of_std_col_datum_ne_zero]
uses_definitions: [grh_std_col_datum, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdColDatum_mem_schwartzBruhat"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "90-93"
  statement_hash: "518fa90e11ae"
  proof_hash: "d4c34a9fcf11"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md). Thus $`F`$ is a locally compact Polish commutative topological ring with its Borel σ-algebra and an additive Haar measure. The structure specifies a compact open subring $`O\subseteq F`$ of volume one and a unit $`\varpi\in F^\times`$ lying in $`O`$ whose powers tend to zero. It also requires that for every $`u,v\in F`$ there be an idempotent $`e\in O`$ with $`Ou+Ov\subseteq O(u-e(u-v))`$.

Let $`b,n`$ be finite index sets, let $`\chi:F\to\mathbb C`$ be a multiplicative character that is tame, with residue datum $`(R,\pi,\eta)`$, and let $`s\in\mathrm{Mat}_{b\times n}(F)`$. Write $`I_\chi(x)=\chi(x)^{-1}`$ for $`x\in O^\times`$ and $`I_\chi(x)=0`$ otherwise, viewing $`O^\times`$ inside $`F`$; this is the reciprocal of $`\chi`$ on integral units, $`I_\chi=\chi^{-1}\mathbf 1_{O^\times}`$. Tameness means that $`R`$ is a finite commutative ring, $`\pi:O\to R`$ is a surjective ring map with $`\pi(x)=0`$ if and only if $`\varpi^{-1}x\in O`$ for every $`x\in O`$, and $`\eta:R\to\mathbb C`$ is a primitive multiplicative character such that $`I_\chi(x)=\eta(\pi(x))`$ for every $`x\in O`$. Primitivity of $`\eta`$ means that for every nonzero $`a\in R`$ there is a $`c\in R`$ with $`\eta(1+ca)\notin\{0,1\}`$.

Suppose every entry of $`s`$ lies in $`O`$. Then the [standard column datum](../definitions/grh_std_col_datum.md) $`f=\phi^{\mathrm{col}}_{\chi,s}`$ on $`\mathrm{Mat}_{n\times b}(F)`$, given by

```math
f(y)=\begin{cases}
I_\chi(\det(sy)), & \text{if every entry of }y\text{ lies in }O,\\
0, & \text{otherwise},
\end{cases}
```

is locally constant, has compact topological support, and satisfies

```math
\{y:f(y)\ne 0\}\subseteq
\{y\in\mathrm{Mat}_{n\times b}(F):\exists L\in\mathrm{Mat}_{b\times n}(F),\ Ly=I_b\}.
```

These are the conditions for membership in $`\mathcal S(S)`$, the Schwartz–Bruhat functions supported in $`S`$, where $`S`$ is the set of matrices that have a left inverse over $`F`$. The index sets may be empty, with the usual empty determinant equal to $`1`$.

## Proof

First we show that $`I_\chi\colon F\to\mathbb C`$ is locally constant. Let $`U=\varpi O=\{z\in F:\varpi^{-1}z\in O\}`$; since $`\varpi\in F^\times`$ is a unit lying in $`O`$, we have $`0\in U\subseteq O`$, and $`U`$ is open in $`F`$ because $`O`$ is open and multiplication by $`\varpi^{-1}`$ is continuous on the topological ring $`F`$. For any $`x\in F`$ and $`z=\varpi t\in U`$ (with $`t\in O`$), if $`x\in O`$ then $`x+z\in O`$, the kernel condition gives $`\pi(z)=0`$ since $`\varpi^{-1}z=t\in O`$ (so $`\ker\pi=\varpi O`$), and therefore $`\pi(x+z)=\pi(x)+\pi(z)=\pi(x)`$ and $`I_\chi(x+z)=\eta(\pi(x+z))=\eta(\pi(x))=I_\chi(x)`$; if instead $`x\notin O`$, then $`x+z\notin O`$ because $`z\in O`$ and $`O`$ is a subring, so neither $`x`$ nor $`x+z`$ lies in $`O^\times`$ and $`I_\chi(x+z)=0=I_\chi(x)`$. Hence $`I_\chi`$ is constant on the open neighborhood $`x+\varpi O`$ of each $`x\in F`$ (the preimage of $`U`$ under the continuous map $`y\mapsto y-x`$), so $`I_\chi`$ is locally constant on $`F`$.

Next, the map $`y\mapsto\det(sy)`$ from $`\mathrm{Mat}_{n\times b}(F)`$ to $`F`$ is continuous (being a polynomial in the entries of $`y`$ over the topological ring $`F`$, or the constant $`1`$ when $`b`$ is empty), so its composite $`y\mapsto I_\chi(\det(sy))`$ is locally constant on $`\mathrm{Mat}_{n\times b}(F)`$. Because $`b`$ and $`n`$ are finite and $`O`$ is compact and open in the Hausdorff (Polish) space $`F`$, the integral matrix locus $`K=\mathrm{Mat}_{n\times b}(O)`$ is compact, open, and closed in $`\mathrm{Mat}_{n\times b}(F)`$. Since $`f`$ agrees with the locally constant function $`y\mapsto I_\chi(\det(sy))`$ on the open set $`K`$ and vanishes identically on its open complement, $`f`$ is locally constant on $`\mathrm{Mat}_{n\times b}(F)`$.

Finally, because every entry of $`s`$ lies in $`O`$, [primitivity from a nonzero standard column datum](grh_is_primitive_matrix_of_std_col_datum_ne_zero.md) shows that whenever $`f(y)\neq 0`$, the matrix $`y`$ is primitive relative to $`O`$: every entry of $`y`$ lies in $`O`$ (so $`y\in K`$) and there exists $`L\in\mathrm{Mat}_{b\times n}(O)\subseteq\mathrm{Mat}_{b\times n}(F)`$ with $`Ly=I_b`$. In particular, $`\{y:f(y)\neq 0\}\subseteq K`$, so its closure (the topological support of $`f`$) is a closed subset of the compact closed set $`K`$ and is therefore compact, and every matrix in $`\{y:f(y)\neq 0\}`$ has a left inverse over $`F`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L90-L93)

```lean
lemma stdColDatum_mem_schwartzBruhat (hs : IsIntMatrix O s) :
  stdColDatum χ s ∈ schwartzBruhat HasLeftInv := of_support_primitive (LocallyConstant.indicator ⟨_,
  hχ.isLocallyConstant_invOnUnits.comp_continuous (by fun_prop)⟩ ⟨isCompact_O.matrix.isClosed,
  isOpen_O.matrix⟩).2 (isPrimitiveMatrix_of_stdColDatum_ne_zero hs)
```
