---
type: lemma
title: "Lipschitz bound for the Flensted–Jensen coefficient near the identity"
status: draft
source:
  kind: note
depends_on: [grh_norm_ds_coeff_le_one, grh_gap_is_unitary_casimir_ge_ds_action, grh_is_k_highest_ds_generator, grh_gap_casimir_k_eq_smul, grh_inner_casimir]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_ds_coeff]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "norm_dsCoeff_sub_le"
  module: "Lib.DiscreteSeries.FlenstedJensen.TailBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/TailBounds.lean"
  lines: "18-42"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`B\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that has a [large gap relative](../definitions/grh_has_large_gap.md) to $`B`$. Let $`L\in\mathbb N`$ with $`|l(a)|\le L`$ for every $`a\in n`$, and let $`\psi_\lambda`$ be the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md). Then for all $`x,g`$ in the indefinite unitary group $`U(J_\varepsilon)`$,

```math
|\psi_\lambda(xg)-\psi_\lambda(x)|\le 100\,(|n|+L+1)^5\,\lVert g-1\rVert,
```

where $`\lVert\cdot\rVert`$ is the operator norm on $`\mathbb C^n`$.

## Proof

Write $`N=|n|\ge1`$, $`\psi=\psi_\lambda`$, $`G=U(J_\varepsilon)`$, $`J=J_\varepsilon`$, $`A=g-1`$ and $`r=\lVert A\rVert`$. If $`r\ge1`$, the [uniform bound](grh_norm_ds_coeff_le_one.md) $`|\psi|\le1`$ gives $`|\psi(xg)-\psi(x)|\le2\le100(N+L+1)^5r`$. Assume from now on $`r<1`$.

**A curve from $`1`$ to $`g`$.** For $`t`$ near $`[0,1]`$ put $`D(t)=1+\tfrac{1-t}2A`$, $`R(t)=D(t)^{-1}`$, $`M(t)=1+\tfrac{1+t}2A`$ and $`c(t)=M(t)R(t)=1+tAR(t)`$. On $`[0,1]`$, $`\lVert\tfrac{1-t}2A\rVert\le\tfrac12`$, so the Neumann series gives $`\lVert R(t)\rVert\le2`$. Expanding $`g^*Jg=J`$ gives $`A^*J+JA=-A^*JA`$, hence $`(1+sA)^*J(1+sA)=J+(s^2-s)A^*JA`$ for real $`s`$. As $`s^2-s`$ is invariant under $`s\mapsto1-s`$, $`M(t)^*JM(t)=D(t)^*JD(t)`$, and therefore $`c(t)^*Jc(t)=J`$: the curve $`c`$ is smooth with values in $`G`$, $`c(0)=1`$ and $`c(1)=g`$. From $`R'=\tfrac12RAR`$,

```math
c'(t)=AR(t)+\tfrac t2AR(t)AR(t),\qquad\lVert c'(t)\rVert\le2r+2r^2\le4r,\qquad\lVert c(t)\rVert\le1+2r\le3
```

on $`[0,1]`$. Since $`c(t)^{-1}=Jc(t)^*J`$, $`\lVert c(t)^{-1}\rVert=\lVert c(t)\rVert`$. Put $`Y(t)=c(t)^{-1}c'(t)`$, which lies in the Lie algebra of $`G`$ and satisfies $`\lVert Y(t)\rVert\le12r`$, and $`\gamma(t)=xc(t)`$, so $`\gamma'(t)=\gamma(t)Y(t)`$.

**The derivative.** Let $`F(t)=\psi(\gamma(t))`$. Since $`\psi`$ is the restriction of a smooth function on matrices and $`(dR(Y)\psi)(h)`$ is the derivative of $`\psi`$ at $`h`$ in the direction $`hY`$, the chain rule gives $`F'(t)=(dR(Y(t))\psi)(\gamma(t))`$. Give $`D_\lambda=\mathcal U(\mathfrak g)\psi_\lambda`$ the inner product of [unitarity and Casimir bound for the module](grh_gap_is_unitary_casimir_ge_ds_action.md). That result gives $`\lVert\psi\rVert=1`$, $`|w(h)|\le\lVert w\rVert`$ for $`w\in D_\lambda`$ and $`h\in G`$, and that $`dR`$ is infinitesimally unitary with Casimir bounded below by $`\mathrm{cas}(l)`$. Hence

```math
|F'(t)|\le\lVert dR(Y(t))\psi\rVert .
```

**Bound for $`dR(Y)\psi`$.** Write $`E_{ab}=dR(e_{ab})`$ for the action of the $`(a,b)`$ matrix unit $`e_{ab}`$, and let $`\Lambda`$ be the lowest $`K`$-type. By the [highest weight property of the generator](grh_is_k_highest_ds_generator.md), $`\psi`$ is $`K`$-highest of weight $`\Lambda`$. By the [compact Casimir eigenvalue](grh_gap_casimir_k_eq_smul.md), $`\sum_{\varepsilon_a=\varepsilon_b}E_{ab}E_{ba}\psi=\mathrm{cas}_{\mathfrak k,l}(\Lambda)\psi`$. The [Casimir pairing identity](grh_inner_casimir.md), for the relation of equal signs and for the full relation, gives

```math
\sum_{\varepsilon_a=\varepsilon_b}\lVert E_{ba}\psi\rVert^2=\mathrm{cas}_{\mathfrak k,l}(\Lambda),\qquad
\Bigl\langle\psi,\sum_{a,b}E_{ab}E_{ba}\psi\Bigr\rangle=\sum_{\varepsilon_a=\varepsilon_b}\lVert E_{ba}\psi\rVert^2-\sum_{\varepsilon_a\ne\varepsilon_b}\lVert E_{ba}\psi\rVert^2 .
```

With the Casimir lower bound, $`\sum_{a,b}\lVert E_{ab}\psi\rVert^2\le2\mathrm{cas}_{\mathfrak k,l}(\Lambda)-\mathrm{cas}(l)`$. By parity $`l_a+d_a`$ is even, where $`d_a=\#\{b:l_b< l_a\}-\#\{b:l_a< l_b\}`$, so $`\Lambda_a=\tfrac12(l_a+d_a)-d^{\mathfrak k}_a`$ with $`d^{\mathfrak k}_a`$ the same count restricted to $`\varepsilon_b=\varepsilon_a`$. Hence $`\tfrac12d_a-d^{\mathfrak k}_a`$ is half the difference between the opposite-sign and same-sign counts, with absolute value at most $`\tfrac{N-1}2`$, and $`|\Lambda_a|\le L+N`$. As $`|d_a|,|d^{\mathfrak k}_a|\le N`$,

```math
2\mathrm{cas}_{\mathfrak k,l}(\Lambda)-\mathrm{cas}(l)\le2N(L+N)(L+2N)+\tfrac14N^3\le3N(L+2N)^2\le12(N+L+1)^3 .
```

For $`Y=\sum_{a,b}Y_{ab}e_{ab}`$, Cauchy–Schwarz and $`\sum_{a,b}|Y_{ab}|^2\le N\lVert Y\rVert^2`$ give

```math
\lVert dR(Y)\psi\rVert\le\Bigl(\sum_{a,b}|Y_{ab}|^2\Bigr)^{1/2}\Bigl(\sum_{a,b}\lVert E_{ab}\psi\rVert^2\Bigr)^{1/2}\le\sqrt{12}\,(N+L+1)^2\lVert Y\rVert .
```

**Conclusion.** For $`t\in[0,1]`$, $`|F'(t)|\le12\sqrt{12}\,(N+L+1)^2r\le100(N+L+1)^5r`$. By the mean value inequality, $`|\psi(xg)-\psi(x)|=|F(1)-F(0)|\le100(N+L+1)^5\lVert g-1\rVert`$.

## Formalization

```lean
lemma norm_dsCoeff_sub_le : ‖l.dsCoeff (x * g :) - l.dsCoeff x‖ ≤ 100 *
  (card n + L + 1) ^ 5 * ‖g.1.1 - 1‖ :=
```
