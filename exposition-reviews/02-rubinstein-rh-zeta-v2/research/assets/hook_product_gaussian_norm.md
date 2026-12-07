---
type: lemma
title: "Gaussian norm of the product of leading minors equals the hook product"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The hook product', (III.59)–(III.61), pp. 77–78"
depends_on: [determinant_shift_isometry]
tags: [part-iii, size, gaussian-norms]
---

# Gaussian norm of the product of leading minors equals the hook product

For integers $\lambda_1\ge\dots\ge\lambda_s\ge0$ let $H(\lambda)$ be the product of the hook lengths of the Young diagram of $\lambda$ (empty product $1$), and $p_\lambda(X)=\prod_{i=1}^s\det(X_{1:i,1:i})^{\lambda_i-\lambda_{i+1}}$ ($\lambda_{s+1}=0$) for a square complex matrix of size $s$. With the Gaussian probability norm,

$$
\|p_\lambda\|_G^2=H(\lambda).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**The hook product.** The hook product enters as an exact Gaussian integral. Given integers $\lambda_1\ge\cdots\ge\lambda_s\ge0$, form a diagram with $\lambda_i$ boxes in row $i$, left justified. The hook length of a box is one plus the numbers of boxes to its right in the same row and below it in the same column. Let $H(\lambda)$ be the product of all hook lengths, with empty product one. For a square complex matrix $X$ of size $s$ put
$$
p_\lambda(X)=\prod_{i=1}^s
\det(X_{1:i,1:i})^{\lambda_i-\lambda_{i+1}},
\qquad \lambda_{s+1}=0 . \tag{III.59}
$$
 With the Gaussian probability norm used above, $\|p_\lambda\|_G^2=H(\lambda)$.

Here is a proof by removing full columns. Write $X=QR$ as in the proof of the polynomial estimate. Conditional on the preceding columns, $R_{ii}^2$ is the squared length of a standard complex Gaussian vector in dimension $s-i+1$. Its density is $t^{s-i}e^{-t}/(s-i)!$ on $t>0$, by polar integration. This conditional law is constant, so the $R_{ii}^2$ are independent. Averaging first over unitary matrices on the left as above gives
$$
\|p_\lambda\|_G^2=
\left(\int_{U(s)}|p_\lambda(U)|^2\,dU\right)
\prod_{i=1}^s\frac{(\lambda_i+s-i)!}{(s-i)!}, \tag{III.60}
$$
 where $dU$ has total mass one. Put $a=\lambda_s$ and $\mu_i=\lambda_i-a$. Then $p_\lambda=(\det X)^a p_\mu$, so the unitary integrals for $\lambda$ and $\mu$ agree. The ratio of their squared Gaussian norms is consequently
 $$
 \prod_{i=1}^s\frac{(\lambda_i+s-i)!}{(\lambda_i-a+s-i)!}. \tag{III.61}
 $$
  These are exactly the hook lengths in the first $a$ columns, since the hook at $(i,j)$ there has length $\lambda_i-j+1+s-i$. Deleting those columns leaves all other hook lengths unchanged. The last row is now empty, and $p_\mu$ depends only on the upper left $(s-1)$ by $(s-1)$ matrix. Induction on $s$ proves the formula, including $a=0$.
