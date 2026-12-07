---
type: definition
title: "Cutoff-weighted Haar measure on the Bessel subgroup"
status: draft
depends_on: [grh_rat_bessel, grh_bessel_group, grh_grading_2, grh_graded_gram, grh_is_cutoff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.besselMeasure"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "101-101"
  statement_hash: "229045e29e76"
  proof_hash: "2db3b062116d"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, let $`X`$ be an index set, and take $`s\in\mathbb N`$, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,\iota,\varepsilon)`$, with Gram matrix $`J\in M_\iota(E)`$ and adelic point $`x\in\mathrm{GL}_\iota(\mathbb A_E)`$. Its defining equation is that $`x^*J_{\mathbb A_E}x`$ equals $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite adeles, where $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding entrywise.

Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`N,X,s`$. Its data are a bijection $`e\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$, the equation $`J=J_{e,N}`$ with the [graded Gram matrix](grh_graded_gram.md) $`J_{e,N}`$, the conditions $`N\ne0`$ and $`\bar N=N`$, and an element $`c\in E`$ with $`c\ne0`$ and $`\bar c=c`$. In the indexing given by $`e`$, the graded Gram matrix has identity block on $`X`$, zero mixed blocks, and string entries at $`(a,b)`$ equal to $`0`$ if $`a+b\ne s-1`$, to $`-N`$ if $`a+b=s-1`$ and $`a=b`$, and to $`1`$ otherwise.

Write $`d(i)=0`$ on the $`X`$ summand and $`d(e(a))=s-1-2a`$ on the string, with the latter expression evaluated in $`\mathbb Z`$. Let $`B_Y`$ be the [Bessel subgroup](grh_bessel_group.md) of $`Y`$, the subgroup of the standard adelic unitary group consisting of elements $`g`$ for which $`(xgx^{-1})_{ik}=\delta_{ik}`$ whenever $`d(i)\le d(k)`$ and $`d(k)\ge t(k)`$, where $`t(k)=0`$ for a string index and $`t(k)=1`$ for an $`X`$ index. Let $`H=\Gamma_V\cap B_Y`$, viewed as a subgroup of $`B_Y`$, where $`\Gamma_V`$ is the image of the rational unitary group under the diagonal adelic embedding followed by conjugation by $`x^{-1}`$; this is the [rational Bessel subgroup](grh_rat_bessel.md) $`B_Y(E)`$.

Let $`\mu_{B_Y}`$ be a fixed Haar measure on $`B_Y`$. For the left multiplication action of $`H`$ on $`B_Y`$, let $`\beta\colon B_Y\to[0,\infty]`$ be a fixed choice of function with the [cutoff property](grh_is_cutoff.md) for counting measure on $`H`$. This choice is a cutoff when one exists and an unspecified function otherwise. We write $`\mu_Y`$ for the Bessel measure, the measure on $`B_Y`$ defined by

```math
d\mu_Y(b)=\beta(b)\,d\mu_{B_Y}(b).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L101-L101)

```lean
/-- The measure on the Bessel (Fourier–Jacobi) subgroup B of Y that computes integrals over the
quotient of B by its rational points: Haar measure times a chosen cutoff. -/
noncomputable abbrev besselMeasure := (Y.ratBessel.subgroupOf Y.besselGroup).qms haar
```
