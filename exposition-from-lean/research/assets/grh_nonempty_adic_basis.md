---
type: lemma
title: "A_max has a topological basis with coordinate forms over a p-adically complete base"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_the_prime, lib_amax_bmax]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Amax.nonempty_adicBasis"
  module: "Lib.PadicHodge.PeriodRings.BdRPlus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/BdRPlus.lean"
  lines: "154-156"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`A_{\max}`$ be [Colmez's ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md). Let $`\Lambda`$ be a commutative ring together with a $`\Lambda`$-algebra structure on $`A_{\max}`$, and let $`I`$ be an ideal of $`\Lambda`$ with $`I=p\Lambda`$. Assume that $`I`$ is a maximal ideal and that $`\Lambda`$ is $`I`$-adically complete (Hausdorff and complete for the $`I`$-adic topology). Then there exist an index set $`\mathcal J`$, elements $`b_i\in A_{\max}`$ and $`\Lambda`$-linear maps $`\lambda_i\colon A_{\max}\to\Lambda`$ ($`i\in\mathcal J`$) such that:

1. every element of $`A_{\max}/IA_{\max}`$ is the class of a finite $`\Lambda`$-linear combination $`\sum_{i}f_ib_i`$ (with $`f\colon\mathcal J\to\Lambda`$ finitely supported);
2. $`\lambda_i\bigl(\sum_kf_kb_k\bigr)=f_i`$ for every $`i\in\mathcal J`$ and every finitely supported $`f\colon\mathcal J\to\Lambda`$.

## Proof

Put $`M=A_{\max}`$, viewed as a $`\Lambda`$-module through the specified algebra structure, and put $`k=\Lambda/p\Lambda`$. Since $`I=p\Lambda`$ is maximal, $`k`$ is a field. The action of the scalar $`p\in\Lambda`$ on $`M`$ is multiplication by the ordinary integer $`p`$, because the algebra map is unital. In particular $`IM=pM`$. By the [definition of the period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), $`M`$ is $`p`$-torsion-free, so multiplication by $`p`$ on $`M`$ is injective.

Choose a $`k`$-basis $`(\bar b_i)_{i\in\mathcal J}`$ of $`M/pM`$, and choose a lift $`b_i\in M`$ of every $`\bar b_i`$. Here $`\mathcal J`$ may be infinite or empty. Already these lifts satisfy conclusion 1, because every vector in the quotient is a finite linear combination of basis elements and its coefficients can be lifted from $`k`$ to $`\Lambda`$.

For each integer $`n\ge1`$, consider the $`\Lambda`$-linear map

```math
\alpha_n:(\Lambda/p^n\Lambda)^{(\mathcal J)}\longrightarrow M/p^nM,
\qquad (c_i)_i\longmapsto\sum_i c_i b_i\pmod{p^nM},
```

where the parentheses mean finitely supported families. The sum is independent of the representatives chosen for the $`c_i`$. We claim that $`\alpha_n`$ is an isomorphism for every $`n`$.

For $`n=1`$ this is the chosen residue basis. Suppose that the claim holds for $`n`$. For any $`m\in M`$, the residue basis gives a finitely supported family $`(f_i)_i`$ in $`\Lambda`$ and $`v\in M`$ such that

```math
m=\sum_i f_i b_i+pv.
```

Surjectivity of $`\alpha_n`$ gives a finitely supported family $`(g_i)_i`$ in $`\Lambda`$ with $`v-\sum_i g_i b_i\in p^nM`$. Hence

```math
m-\sum_i(f_i+pg_i)b_i\in p^{n+1}M,
```

proving surjectivity of $`\alpha_{n+1}`$.

To prove injectivity, let $`(f_i)_i`$ be finitely supported with $`\sum_i f_i b_i\in p^{n+1}M`$. Reduction modulo $`p`$ gives $`f_i\in p\Lambda`$ for every $`i`$, by independence of the residue basis. Choose a finitely supported family $`(g_i)_i`$ with $`f_i=pg_i`$. Then for some $`v\in M`$,

```math
p\sum_i g_i b_i=p^{n+1}v.
```

Cancelling $`p`$ on the $`p`$-torsion-free module $`M`$ gives $`\sum_i g_i b_i=p^nv`$. Injectivity of $`\alpha_n`$ implies $`g_i\in p^n\Lambda`$, so $`f_i\in p^{n+1}\Lambda`$ for every $`i`$. Thus $`\alpha_{n+1}`$ is injective and the induction is complete.

For $`m\in M`$, let $`c^{(n)}(m)=\alpha_n^{-1}(m\bmod p^nM)`$. These are finite coefficient families. The maps $`\alpha_n`$ commute with reduction from $`n+1`$ to $`n`$, so uniqueness of coefficients gives

```math
c_i^{(n+1)}(m)\equiv c_i^{(n)}(m)\pmod{p^n\Lambda}
\qquad(i\in\mathcal J).
```

Since $`I^n=p^n\Lambda`$, the assumed Hausdorff $`I`$-adic completeness identifies $`\Lambda`$ with $`\varprojlim_n\Lambda/p^n\Lambda`$. For each $`i`$, define $`\lambda_i(m)\in\Lambda`$ to be the unique element whose residue modulo $`p^n\Lambda`$ is $`c_i^{(n)}(m)`$ for every $`n\ge1`$. Each coordinate $`c_i^{(n)}`$ is $`\Lambda`$-linear, as the composite of the quotient map, $`\alpha_n^{-1}`$, and a coordinate projection. Consequently its compatible inverse-limit value $`\lambda_i`$ is $`\Lambda`$-linear: the required equalities for sums and scalar multiples hold modulo every $`p^n\Lambda`$, and hence hold in $`\Lambda`$ by the Hausdorff property.

Finally, for a finitely supported $`f:\mathcal J\to\Lambda`$, uniqueness in $`\alpha_n`$ gives

```math
c_i^{(n)}\left(\sum_k f_k b_k\right)=f_i\pmod{p^n\Lambda}
\qquad(n\ge1).
```

It follows that $`\lambda_i(\sum_kf_kb_k)=f_i`$, proving conclusion 2. The construction and the induction also apply to an empty residue basis, using the zero finitely supported module and empty sums. This proves both assertions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/BdRPlus.lean#L154-L156)

```lean
lemma Amax.nonempty_adicBasis (Λ : Type) [CommRing Λ] [Algebra Λ Amax] {I} (h : I = span {(p : Λ)})
    [I.IsMaximal] [IsAdicComplete I Λ] : Nonempty (Lift.AdicBasis I Amax)
```
