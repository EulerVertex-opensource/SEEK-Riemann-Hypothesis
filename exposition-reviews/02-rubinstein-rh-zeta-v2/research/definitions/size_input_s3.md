---
type: definition
title: "Definition (input (S3) of the size bound: the eigenvalues of a lift)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §2, input (S3), pp. 120–122"
depends_on: [size_bound_setup]
tags: [part-iii, size, hypothesis, quoted]
---

# Definition (input (S3) of the size bound: the eigenvalues of a lift)

Input (S3) of Theorem III.7.1, in the notation of the size-bound setup; assumed in the paper, taken from the source (Lean record of `divClausesR_of`). Transcribed from the source:

*The eigenvalues of a lift.* The right side of (III.142) vanishes for $\mathbf u\in U_0$. There are a finite nonempty index set $\mathcal I$, $K$-subspaces $\bar U_p\subseteq\bar U$ $(p\in\mathcal I)$ with $\sum_p\bar U_p=\bar U$, and positive numbers $\varkappa_v$ and $\lambda_{j,p}(v)$ such that at every $v$
$$
\langle\iota\mathbf x,\iota\mathbf x'\rangle_{Y,v}
=\varkappa_v\prod_{j\in\mathcal J}\lambda_{j,p}(v)\ \langle\mathbf x,\mathbf x'\rangle_{\bar U,v}
\qquad(\mathbf x\in\bar U_p,\ \mathbf x'\in\bar U). \tag{III.158}
$$
 There are real numbers $l_{6,j}$ with $l_{6,j}\le\log\lambda_{j,p}(v)$ for all $j,p,v$, and $\sum_jh_{X,j}\le\sum_jl_{6,j}$.
