---
type: lemma
title: "Conjugate-product identity for the image of $\\pi_G$"
status: draft
source:
  kind: note
depends_on: [grh_coe_star_ring_of_integers, grh_map_star_cm]
uses_definitions: [grh_pi_g_bar, grh_g_prod, grh_data_e, grh_parameters_2, grh_data_2, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piGBar_mul_star"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "47-48"
  statement_hash: "f85b9dfade18"
  proof_hash: "87190909798e"
---

## Statement

For every admissible parameter tuple $`P=(N_0,d_P)`$ and every admissible datum $`D`$ over $`P`$, let $`K=K_P=\mathbb Q(i\sqrt{d_P})`$ and let $`E=E_D=\bigl(E(P,\cdot)\bigr)(s_D)`$ be the cyclotomic extension of $`K`$ of order $`N_1(s_D)`$. Write $`\iota:\mathcal O_K\to\mathcal O_E`$ for the induced map on rings of integers and $`\overline{x}`$ for CM conjugation. Set $`b=\overline{\iota(\pi_G)}`$ and $`g=g_{\mathrm{lev}}(D)=\mathbf g_D(0)\mathbf g_D(1)\in\mathbb N`$. Then, in $`\mathcal O_E`$,

```math
b\,\overline b=g.
```

## Proof

Write $`g_D=\mathbf g_D`$ for the prime-valued function of $`D`$, denoted by $`g`$ in [Definition A.373](../definitions/grh_data_2.md) and by $`g_D`$ in [Definition A.358](../definitions/grh_g_prod.md). Put $`\pi=\pi_G`$ and $`g_i=g_D(i)`$ for $`i\in\{0,1\}`$. The scalar $`g`$ in the statement is $`g_{\mathrm{lev}}(D)=g_0g_1`$. For each ring $`R`$ used below, write $`(n)_R`$ for the image of $`n\in\mathbb N`$ in $`R`$.

The parameter $`d_P`$ is prime by [Definition A.363](../definitions/grh_parameters_2.md). Hence $`X^2+d_P`$ has no rational root, and both roots are nonreal. Thus $`K=\mathbb Q(i\sqrt{d_P})`$ is a totally imaginary quadratic extension of $`\mathbb Q`$, so it is a CM field. Its CM conjugation sends $`i\sqrt{d_P}`$ to $`-i\sqrt{d_P}`$ and agrees with ordinary complex conjugation under the inclusion $`K\subseteq\mathbb C`$. The norm condition in [Definition A.373](../definitions/grh_data_2.md) therefore gives

```math
\pi\overline\pi=(g_0g_1)_{\mathcal O_K}.
```

The field $`E=E_D`$ is CM by [Definition A.351](../definitions/grh_data_e.md). Let $`f\colon K\to E`$ be the structural embedding from [Definition A.367](../definitions/grh_parameters_e.md), and let $`j_K\colon\mathcal O_K\hookrightarrow K`$ and $`j_E\colon\mathcal O_E\hookrightarrow E`$ be the inclusions. Set $`x=f(j_K(\pi))`$. Conjugation commutes with both inclusions by [Complex conjugation commutes with the inclusion of the ring of integers](grh_coe_star_ring_of_integers.md). It commutes with $`f`$ by [Ring homomorphisms of CM number fields commute with complex conjugation](grh_map_star_cm.md). Since unital ring maps preserve the images of natural numbers, applying $`f\circ j_K`$ to the norm identity gives

```math
x\overline x=(g_0g_1)_E=(g)_E.
```

By [Definition A.302](../definitions/grh_pi_g_bar.md), the map $`\iota`$ is induced by $`f`$, so $`j_E\circ\iota=f\circ j_K`$. By the definition of $`b`$ and compatibility of $`j_E`$ with conjugation, $`j_E(b)=\overline x`$. CM conjugation is involutive, so $`j_E(\overline b)=x`$. Commutativity gives

```math
j_E(b\overline b)=\overline x x=(g)_E=j_E((g)_{\mathcal O_E}).
```

Injectivity of $`j_E`$ proves $`b\overline b=(g)_{\mathcal O_E}`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L47-L48)

```lean
lemma piGBar_mul_star : D.piGBar * star D.piGBar = D.gProd := by
  ext; simpa [gProd, map_star_CM, mul_comm] using! congr(algebraMap P.K D.E $D.norm_piG)
```
