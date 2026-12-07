---
type: lemma
title: "The Flensted–Jensen coefficient of the negated parameter is the complex conjugate"
status: draft
source:
  kind: note
depends_on: [grh_has_gap_neg, grh_lowest_k_type_neg, grh_two_mul_param_add_rho, grh_weight_minors_neg, grh_weight_minors_unitary_inv, grh_exists_polar, grh_ds_coeff_polar]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_ds_coeff]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "dsCoeff_neg"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean"
  lines: "44-50"
---

## Statement

Let $`I`$ be a finite index set, $`\varepsilon\colon I\to\mathbb Z^\times`$ a sign vector, $`l\colon I\to\mathbb Z`$ a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, and $`h\in\mathbb R`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$: $`l`$ is injective, $`l_i+|I|-1`$ is even for every $`i`$, and $`2h\le|l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. Write $`\lambda=l/2`$ and let $`\psi_\lambda`$ be the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md). Then for every $`g`$ in the indefinite unitary group $`U(J_\varepsilon)`$,

```math
\psi_{-\lambda}(g)=\overline{\psi_\lambda(g)},
```

where $`\psi_{-\lambda}`$ is the coefficient of the parameter $`-l`$.

## Proof

By [negation preserves gaps](grh_has_gap_neg.md), $`-l`$ has gap $`h`$, so the results below apply to both parameters. By [the lowest](grh_lowest_k_type_neg.md) $`K`$-type of $`-l`$, $`\Lambda(-l)=-\Lambda`$, where $`\Lambda=\Lambda(l)`$. The signed count $`2\rho_\top`$ of $`-l`$ is the negative of that of $`l`$, since negating $`l`$ exchanges the two counts; so [twice the shifted parameter](grh_two_mul_param_add_rho.md), applied to $`l`$ and to $`-l`$, gives $`(\lambda+\rho)(-l)=-\mu`$, where $`\mu=(\lambda+\rho)(l)`$.

Write $`J=J_\varepsilon`$. For an invertible $`x\in U(J)`$ and any weight $`w`$, [weight minors of the negated weight](grh_weight_minors_neg.md) and [weight minors of an inverse](grh_weight_minors_unitary_inv.md) give

```math
m_{-w}(x)=m_w(x^{-1})=\overline{m_w(x)}.
```

Applied on $`K_\varepsilon`$ this gives $`c_{-\Lambda}=c_\Lambda`$, where $`c_w=\int_{K_\varepsilon}|m_w(u)|^2\,du`$.

Fix $`g\in U(J)`$. By [the polar decomposition](grh_exists_polar.md), $`g=kz`$ with $`k\in K_\varepsilon`$ and $`z\in U(J)`$ positive definite. For $`u\in K_\varepsilon`$ put $`A_u=u^*zu`$; it lies in $`U(J)`$ and is positive definite. By [the polar formula for the coefficient](grh_ds_coeff_polar.md), with compact factors $`k`$ and $`1`$,

```math
\psi_\lambda(g)=\frac{1}{c_\Lambda}\int_{K_\varepsilon}\frac{m_\Lambda(ku)\,\overline{m_\Lambda(u)}}{m_{-\mu}(A_u)}\,du,\qquad
\psi_{-\lambda}(g)=\frac{1}{c_{\Lambda}}\int_{K_\varepsilon}\frac{m_{-\Lambda}(ku)\,\overline{m_{-\Lambda}(u)}}{m_{\mu}(A_u)}\,du.
```

Every principal submatrix of the positive definite matrix $`A_u`$ is positive definite, so its determinant is a positive real number; hence $`m_w(A_u)`$ is positive real for every $`w`$, and the identity above at $`A_u`$ gives $`m_\mu(A_u)=\overline{m_{-\mu}(A_u)}=m_{-\mu}(A_u)`$. The same identity at $`ku`$ and at $`u`$ shows that the numerator of the second integrand is the complex conjugate of the numerator of the first. So the two integrands are pointwise complex conjugate, and since complex conjugation commutes with the integral and $`c_\Lambda`$ is real, $`\psi_{-\lambda}(g)=\overline{\psi_\lambda(g)}`$.

## Formalization

```lean
@[simp] lemma dsCoeff_neg : (-l).dsCoeff g = conj (l.dsCoeff g) :=
```
