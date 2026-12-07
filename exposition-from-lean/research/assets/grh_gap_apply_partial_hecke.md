---
type: lemma
title: "Partial Hecke operators act on exponents by elementary symmetric functions"
status: draft
source:
  kind: note
depends_on: [grh_partial_hecke_hyperplane_count, grh_partial_hecke_mem_level_space, grh_gap_apply_monomial_translate]
uses_definitions: [grh_is_exponent, grh_torus_char_2, grh_partial_hecke, grh_partial_cosets, grh_compact_mean]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsExponent.apply_partialHecke"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "159-168"
---

## Statement

Let $`E`$ be a number field, $`w`$ a finite place of $`E`$ with completion $`E_w`$ and residue cardinality $`q_w`$, and let $`N\in\mathbb N`$. Let $`\rho`$ be a smooth complex representation of $`\mathrm{GL}_N(E_w)`$ on $`V`$, let $`\varpi\in E_w^\times`$ with $`v(\varpi)=\exp(-1)`$, and let $`x\in V`$ lie in the space of vectors fixed by $`K_w=\mathrm{GL}_N(\mathcal O_w)`$. Let $`\theta=(\theta_i)_{0\le i< N}`$ be characters of $`E_w^\times`$ and let $`\ell`$ be an [exponent](../definitions/grh_is_exponent.md) for the [torus character](../definitions/grh_torus_char_2.md) $`\chi_\theta`$ relative to $`\rho`$. Let $`r\le N`$. Then for every $`j\in\mathbb N`$, with $`T^r_j`$ the [partial Hecke operator](../definitions/grh_partial_hecke.md),

```math
\ell(T^r_jx)=\frac{e_j\bigl(\theta_r(\varpi),\theta_{r+1}(\varpi),\dots,\theta_{N-1}(\varpi)\bigr)}{q_w^{\binom j2}}\,\ell(x),
```

where $`e_j`$ is the elementary symmetric function of degree $`j`$ (zero if $`j`$ exceeds the number of arguments).

## Proof

Write $`y_i=\theta_i(\varpi)`$ and $`q=q_w`$. We argue by decreasing induction on $`r`$, from $`r=N`$ down, and for each $`r`$ by cases on $`j`$.

Two routine facts give the base cases. A matrix $`g`$ with $`g`$ and $`g^{-1}`$ integral lies in $`K_w`$, so its determinant is a unit. Hence the [partial Hecke locus](../definitions/grh_partial_cosets.md) $`P^r_0`$ is $`K_w`$ and $`T^r_0x=x`$, which is the claim for $`j=0`$, since $`e_0=1`$ and $`\binom02=0`$. For $`r=N`$ and $`j\ge1`$, every column of $`g^{-1}`$ is integral, so $`P^N_j`$ is empty and $`T^N_jx=0`$, while $`e_j`$ of the empty list vanishes.

The form $`\ell`$ is invariant under $`I(1)`$: for $`k\in I(1)`$ and $`z\in V`$, the [mean operator](../definitions/grh_compact_mean.md) satisfies $`e_{I(1)}(\rho(k)z)=e_{I(1)}z`$, so the [exponent](../definitions/grh_is_exponent.md) property with $`t=1`$ gives $`\ell(\rho(k)z)=\ell(e_{I(1)}\rho(k)z)=\ell(e_{I(1)}z)=\ell(z)`$.

Now let $`r< N`$, assume the claim for $`r+1`$ and all $`j`$, and fix $`j`$. Let $`b`$ be the diagonal matrix with $`\varpi`$ at index $`r`$ and $`1`$ elsewhere. By the invariance just shown, [the hyperplane count for partial Hecke operators](grh_partial_hecke_hyperplane_count.md) applies with $`\psi=\ell`$ and gives
```math
q^{N-1-r}\,\ell\bigl(\rho(b)T^{r+1}_jx\bigr)=q^j\bigl(\ell(T^r_{j+1}x)-\ell(T^{r+1}_{j+1}x)\bigr).
```
The vector $`T^{r+1}_jx`$ is fixed by the block parahoric attached to $`i\mapsto\max(i-r,0)`$, by [the level of partial Hecke images](grh_partial_hecke_mem_level_space.md). Apply [monomial translation of exponents](grh_gap_apply_monomial_translate.md) with $`\sigma`$ the identity, this function as $`c`$, and $`t`$ the diagonal of $`b`$. Its hypothesis holds: for $`b'< a`$, either $`b'=r`$ and $`v(t_{b'})=\exp(-1)\le1=v(t_a)`$, or $`b'\ne r`$, and then $`v(t_{b'})=1`$, so the first alternative holds unless $`a=r`$, in which case $`c(r)=0=c(b')`$ and $`v(t_{b'})=1=v(t_a)v(\varpi)^{-1}`$. Since $`\lvert\varpi\rvert_F=q^{-1}`$ (see the normalized absolute value on $`E_w`$), the [torus character](../definitions/grh_torus_char_2.md) gives $`\chi_\theta(t)=y_r\,q^{-(N-1-r)}`$, so
```math
q^{N-1-r}\,\ell\bigl(\rho(b)T^{r+1}_jx\bigr)=y_r\,\ell(T^{r+1}_jx).
```
Combining the two identities with the induction hypothesis for $`r+1`$ and using $`\binom{j+1}2=\binom j2+j`$,
```math
\ell(T^r_{j+1}x)=\frac{e_{j+1}(y_{r+1},\dots,y_{N-1})+y_r\,e_j(y_{r+1},\dots,y_{N-1})}{q^{\binom{j+1}2}}\,\ell(x)=\frac{e_{j+1}(y_r,\dots,y_{N-1})}{q^{\binom{j+1}2}}\,\ell(x),
```
by the recursion for elementary symmetric functions.

## Formalization

```lean
lemma IsExponent.apply_partialHecke [IsSmoothRep ρ] {θ l} (hl :
  IsExponent (.of ρ) (torusChar θ) l) {r} (h : r ≤ N) : ∀ j, l (_root_.partialHecke
  ρ r j x) = esymm ((List.ofFn fun i ↦ (θ i ϖ).1).drop r) j / w.q ^ j.choose 2 * l x :=
```
