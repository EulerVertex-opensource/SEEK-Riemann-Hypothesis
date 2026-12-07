---
type: lemma
title: "Positivity of the squared frame scale"
status: draft
source:
  kind: note
depends_on: [grh_varpi_ne_zero, grh_coe_kappa]
uses_definitions: [grh_frame_scale_sq, grh_filling_2, grh_formalization_conventions, grh_cm_type_2, grh_filling_g, grh_filling_kappa, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameScaleSq_pos"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "177-177"
  statement_hash: "55ccb420a040"
  proof_hash: "911bb1514ee0"
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place $`v`$, with a chosen complex embedding $`\Phi_v`$ inducing $`v`$. Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set, and a distinguished element of that set. Let $`S`$ be a filling datum for $`(E,\mathfrak s)`$. Then for every infinite place $`v`$ of $`E`$ and every $`a\in\mathbb N`$,

```math
\mathrm{frame\,scale\,sq}_S(v,a)=\frac{\kappa_v^{\,2\max\{\varrho-a,0\}}}{N}>0.
```

Here $`N=N_S`$ is viewed as a real number, $`\max\{\varrho-a,0\}`$ denotes natural-number subtraction, and $`\kappa_v=\mathrm{Re}\bigl(g\,\Phi_v(\varpi)/(2\pi i)\bigr)`$, where $`g=\mathbf{g}_S(0)\,\mathbf{g}_S(1)`$ and $`\varpi`$ is the different generator of $`S`$.

## Proof

Fix an infinite place $`v`$ of $`E`$ and $`a\in\mathbb N`$, and put $`m=\max\{\varrho-a,0\}`$. By [Definition A.612](../definitions/grh_filling_2.md), the filling datum $`S`$ for $`(E,\mathfrak s)`$ specifies a prime natural number $`N=N_S`$, a function $`i\mapsto p_i`$ from $`\{0,1\}`$ to $`\mathbb N`$ with each $`p_i`$ prime, and an element $`\varpi\in\mathcal O_E`$ generating the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$ and satisfying $`\varpi^\ast=-\varpi`$. In [Definition A.613](../definitions/grh_filling_g.md), the same level-prime function is written $`i\mapsto\mathbf{g}_S(i)`$, so $`q_0=\mathbf{g}_S(0)=p_0`$ and $`q_1=\mathbf{g}_S(1)=p_1`$. In the notation for the level product,

```math
g=g(S)=q_0q_1=\mathbf{g}_S(0)\mathbf{g}_S(1)\in\mathbb N.
```

Both $`\mathbf{g}_S(0)`$ and $`\mathbf{g}_S(1)`$ are prime and hence nonzero in $`\mathbb N`$. Their product $`g=p_0p_1`$ is therefore nonzero in $`\mathbb N`$ and in $`\mathbb C`$.

Since $`\varpi`$ is the different generator of $`S`$, the lemma “Nonvanishing in the field of the filling datum’s different generator” gives $`\varpi\ne 0`$ under the inclusion $`\mathcal O_E\hookrightarrow E`$. By [Definition A.96](../definitions/grh_cm_type_2.md), $`E`$ is a CM number field and $`\Phi_v\colon E\to\mathbb C`$ is a unital ring homomorphism. Every unital ring homomorphism from a field to $`\mathbb C`$ is injective, so $`\Phi_v(\varpi)\ne 0`$.

By [Definition A.612](../definitions/grh_filling_2.md), $`\varpi^\ast=-\varpi`$ in $`\mathcal O_E`$. The inclusion $`\mathcal O_E\hookrightarrow E`$ commutes with CM conjugation by the lemma “Complex conjugation commutes with the inclusion of the ring of integers”, so $`\varpi^\ast=-\varpi`$ also holds in $`E`$. By [Definition A.96](../definitions/grh_cm_type_2.md), $`E`$ is a totally imaginary quadratic extension of its maximal totally real subfield

```math
E^+=\{x\in E:\sigma(x)\in\mathbb R\text{ for every embedding }\sigma\colon E\to\mathbb C\}.
```

CM conjugation $`(\cdot)^\ast`$ is the nontrivial automorphism of $`E`$ fixing $`E^+`$, as in the conventions of [Definition A.117](../definitions/grh_gf_at_place.md). Both $`\Phi_v`$ and $`\overline{\Phi_v}`$ restrict to the same embedding $`\Phi_v|_{E^+}\colon E^+\hookrightarrow\mathbb R\subset\mathbb C`$. Since $`E`$ is totally imaginary, $`\Phi_v(E)\not\subseteq\mathbb R`$, so $`\overline{\Phi_v}\ne\Phi_v`$. Also, $`\Phi_v\circ(\cdot)^\ast`$ extends $`\Phi_v|_{E^+}`$ and differs from $`\Phi_v`$ because $`\Phi_v`$ is injective and $`(\cdot)^\ast`$ is nontrivial. Since $`[E:E^+]=2`$, at most two embeddings $`E\hookrightarrow\mathbb C`$ extend $`\Phi_v|_{E^+}`$. Thus $`\overline{\Phi_v}=\Phi_v\circ(\cdot)^\ast`$, and

```math
\overline{\Phi_v(\varpi)}=\Phi_v(\varpi^\ast)=\Phi_v(-\varpi)=-\Phi_v(\varpi),
```

so $`\Phi_v(\varpi)`$ is purely imaginary. Since $`g\in\mathbb N`$ gives $`\overline{g}=g`$ in $`\mathbb C`$, $`2\pi\in\mathbb R`$, and $`\overline{i}=-i`$, we have

```math
\overline{\left(\frac{g\,\Phi_v(\varpi)}{2\pi i}\right)}
=\frac{g\,(-\Phi_v(\varpi))}{-2\pi i}
=\frac{g\,\Phi_v(\varpi)}{2\pi i}.
```

Thus $`g\,\Phi_v(\varpi)/(2\pi i)`$ is real, so the image of $`\kappa_v=\mathrm{Re}\bigl(g\,\Phi_v(\varpi)/(2\pi i)\bigr)`$ in $`\mathbb C`$ equals $`g\,\Phi_v(\varpi)/(2\pi i)`$. The quotient is nonzero because $`g=\mathbf{g}_S(0)\mathbf{g}_S(1)`$ is a product of primes and hence nonzero in $`\mathbb C`$, $`\Phi_v(\varpi)\ne 0`$, and $`2\pi i\ne 0`$. Hence $`\kappa_v\ne 0`$ in $`\mathbb R`$, and nonvanishing of powers in $`\mathbb R`$ gives $`\kappa_v^m\ne 0`$. This includes $`m=0`$, when $`\kappa_v^m=1`$. By commutativity of multiplication of natural numbers and the law for raising a power to a power,

```math
\kappa_v^{2m}=\kappa_v^{m\cdot 2}=(\kappa_v^m)^2>0,
```

since the square of a nonzero real number is positive. By [Definition A.612](../definitions/grh_filling_2.md), $`N=N_S`$ is prime, so $`N`$ is a positive natural number and hence positive as a real number.

Finally, unfolding [Definition A.637](../definitions/grh_frame_scale_sq.md) gives

```math
\mathrm{frame\,scale\,sq}_S(v,a)
=\frac{\kappa_v(S)^{\,2(\varrho(\mathfrak s)-a)}}{N_S},
```

where $`\varrho(\mathfrak s)=\varrho`$, the difference $`\varrho-a`$ is truncated natural subtraction $`\max\{\varrho-a,0\}=m`$, and $`\kappa_v(S)=\mathrm{Re}\bigl(g\cdot\Phi_v(\varpi)/(2\pi i)\bigr)`$ with $`g=g_0g_1`$. The indexed level primes $`g_0,g_1`$ in this notation are $`q_0=\mathbf{g}_S(0)=p_0`$ and $`q_1=\mathbf{g}_S(1)=p_1`$ by [Definition A.613](../definitions/grh_filling_g.md), and [Definition A.635](../definitions/grh_filling_kappa.md) uses their product for $`\kappa_v(S)`$. Thus $`\kappa_v(S)=\kappa_v`$ and $`\mathrm{frame\,scale\,sq}_S(v,a)=\kappa_v^{2m}/N`$. Here $`\kappa_v^{2m}>0`$ and $`N>0`$ in $`\mathbb R`$, in particular $`N\ne 0`$, so the squared frame scale is the quotient of two positive real numbers and is positive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L177-L177)

```lean
@[simp] lemma frameScaleSq_pos : 0 < S.frameScaleSq v a := by simp [frameScaleSq, sq]
```
