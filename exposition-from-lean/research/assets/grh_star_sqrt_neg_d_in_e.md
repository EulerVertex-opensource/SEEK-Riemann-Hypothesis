---
type: lemma
title: "Complex conjugation negates the distinguished square root of −d"
status: draft
source:
  kind: note
depends_on: [grh_map_star_cm]
uses_definitions: [grh_sqrt_neg_d_in_e, grh_tower_deg, grh_cm_type_2, grh_to_cyclo_field, grh_gal_of_place, grh_formalization_conventions, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.star_sqrtNegDInE"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "279-280"
  statement_hash: "2fff2af13439"
  proof_hash: "9f374f09c3cd"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$. Set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=\mathrm{Cyc}(N_1(s),K)`$, where $`N_1(s)=N_0\mathrm{tower\,degree}(s)`$. At $`s=0`$ the tower degree is $`3^5`$, since the base-$`3`$ natural-number logarithm of $`0`$ is $`0`$. Let $`\alpha=\bigl(t\mapsto\iota_{\mathcal O_{E(P,t)}/\mathcal O_K}(\sqrt{-d})\bigr)(s)\in\mathcal O_E`$ be the image of the algebraic integer $`i\sqrt d\in\mathcal O_K`$ under the natural map $`\mathcal O_K\to\mathcal O_E`$, denoted by $`\iota_{\mathcal O_{E(P,s)}/\mathcal O_K}`$ with $`E(P,s)=E`$. Then the CM complex conjugation on $`\mathcal O_E`$ satisfies

```math
\overline{\alpha}=-\alpha.
```

## Proof

By [Definition A.367](../definitions/grh_parameters_e.md), the field $`E`$ is the compositum of $`K`$ and $`\mathbb Q(\zeta_{N_1(s)})`$. The factors are abelian Galois over $`\mathbb Q`$, so the compositum is abelian Galois as well. It is totally imaginary because it contains $`K`$. Ordinary conjugation under the chosen $`K`$-embedding $`\lambda\colon E\hookrightarrow\mathbb C`$ induces a central involution of $`E`$. Its fixed field is totally real, since every embedding of $`E`$ commutes with that involution in these coordinates. Thus it is the CM conjugation of $`E`$.

Write $`f\colon K\to E`$ for the structure map, $`j\colon\mathcal O_E\hookrightarrow E`$ for the inclusion, and $`u=\sqrt{-d}=i\sqrt d\in K`$. By construction, $`j(\alpha)=f(u)`$. Both $`K`$ and $`E`$ have ordinary conjugation in the embedding $`\lambda`$ extending $`K\subseteq\mathbb C`$, so $`f`$ commutes with the two conjugations and $`\bar u=-u`$. The map $`j`$ also commutes with conjugation by its definition on $`\mathcal O_E`$. Consequently,

```math
\begin{aligned}
j(\overline{\alpha})
 &=\overline{j(\alpha)}\\
 &=\overline{f(u)}\\
 &=f(\overline{u})\\
 &=f(-u)=-f(u)=j(-\alpha).
\end{aligned}
```

The last equalities use preservation of additive inverses by the ring maps. Injectivity of $`j`$ gives the equality in $`\mathcal O_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L279-L280)

```lean
lemma star_sqrtNegDInE : star (P.sqrtNegDInE s) = -P.sqrtNegDInE s :=
  ext (by simp [← map_star_CM, -sqrtNegDInE])
```
