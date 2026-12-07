---
type: lemma
title: "Multiplication by a power of the determinant is an isometry in the normalised norm"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Why the norm factors cancel', p. 74"
depends_on: [polynomial_substitution_norm_bound]
tags: [part-iii, size, gaussian-norms]
---

# Multiplication by a power of the determinant is an isometry in the normalised norm

For a degree vector $\mu$ let $p_\mu=\prod_i\det(X_{1:i,1:i})^{\mu_i-\mu_{i+1}}$ ($\mu_{r+1}=0$) and give $W_\mu$ the norm $\|f\|_G/\|p_\mu\|_G$. Then multiplication by $\det^e$ ($e\ge0$) is an isometry from $W_\mu$ onto its image in $W_{\mu+e}$, padding $\nu$ with zeros preserves the norm of $p_\nu$, and the normalised substitution has norm at most $\prod_is_i^{\nu_i}$; for independent blocks the norms multiply.

## Proof

Transcribed from the source (the passage that gives the argument):

**Why the norm factors cancel.** In the application the input degree vector is $\mu$, and the polynomial is multiplied by $\det(X)^e$ before substitution, for an integer $e\ge0$. This gives precisely $\nu_i=\mu_i+e$. For a degree vector $\mu$ let $p_\mu$ be the product of the leading $i$ by $i$ minors raised to $\mu_i-\mu_{i+1}$, where $\mu_{r+1}=0$. The norm on $W_\mu$ is $\|f\|_G/\|p_\mu\|_G$. In this norm multiplication by $\det^e$ is an isometry from $W_\mu$ to its image in $W_\nu$.

Indeed, write a nonsingular Gaussian matrix as $X=QR$ by Gram--Schmidt on its columns, with $Q$ unitary and $R$ upper triangular with positive diagonal. The defining column operations give $f(QR)=f(Q)\prod_i R_{ii}^{\mu_i}$. In computing $\|f\|_G^2$, we may first average $|f(UX)|^2$ over unitary $U$ with its invariant probability measure, since the Gaussian measure of $X$ is unchanged. The average of $|f(UQ)|^2$ is the average of $|f(U)|^2$. Hence the squared Gaussian norm is the unitary average of $|f(U)|^2$ times a factor depending only on $\mu$. Singular matrices have measure zero. Dividing by the same formula for $p_\mu$ cancels the factor. Since $p_\nu=\det^e p_\mu$ and $|\det U|=1$, the normalised norm is unchanged by the shift. Padding $\nu$ with zeros to length $b$ preserves the norm of $p_\nu$, because it then depends only on the upper left $r$ by $r$ variables. Thus the normalised substitution has norm at most $\prod_i s_i^{\nu_i}$. For independent matrix blocks the maps form a tensor product; its norm is the product of the individual norms, as follows by singular value decomposition. On each unit sphere $\sum_i s_i^2=1$. This supplies the polynomial bound used in the coefficient estimate.
