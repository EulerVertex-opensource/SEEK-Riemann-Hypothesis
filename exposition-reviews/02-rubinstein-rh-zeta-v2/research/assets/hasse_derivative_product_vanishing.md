---
type: lemma
title: "Product vanishing for directional Hasse derivatives"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.4, first paragraph, p. 45"
tags: [part-ii, divisibility]
---

# Product vanishing for directional Hasse derivatives

For a polynomial $Q$, its directional Hasse derivative of exponent $\beta$ along vectors $b_j$ is the coefficient of $Z^\beta$ in $Q(X+\sum_jb_jZ_j)$. Let $S$ be a set of directions. If for each factor $Q_c$ the coefficient vanishes whenever $\sum_{j\in S}(\beta_c)_j>m_c$, then the coefficient for $\prod_cQ_c$ vanishes whenever $\sum_{j\in S}\beta_j>\sum_cm_c$.

## Proof

Transcribed from the source (the passage that gives the argument):

Here is a calculation which accounts for the positive part in (II.14). A directional Hasse derivative of a polynomial $Q$ is the coefficient of $Z^\beta$ in $Q(X+\sum_j b_j Z_j)$, where $b_j$ are vectors, $Z_j$ indeterminates, and $\beta$ a list of nonnegative exponents. It has no factorial denominator. For a product $\prod_c Q_c$ the coefficient is the sum of products over decompositions $\beta=\sum_c\beta_c$. If for a given set $S$ of directions the coefficient for $Q_c$ vanishes whenever $\sum_{j\in S}(\beta_c)_j>m_c$, then the coefficient for the product vanishes whenever $\sum_{j\in S}\beta_j>\sum_c m_c$: each term exceeds the allowance of some factor. This is the product-vanishing lemma in \[21\].

For a determinant the allowance has a simple origin. In $\det(X+s b,Y+t b)$, where $X,Y,b$ are columns of length two, the coefficient of $st$ is $\det(b,b)=0$, and there is no term in $s^2$ or $t^2$. Each minor can take at most one such hit. Products of $C$ minors can take at most $C$. With several directions confined to specified columns, the number of available columns provides another upper bound. These are constraints on nonvanishing terms before any prime estimate is made.
