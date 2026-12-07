---
type: lemma
title: "The minors congruence modulo a square root of p"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.3, 'A local calculation from the source', (II.45), p. 44"
tags: [part-ii, divisibility]
---

# The minors congruence modulo a square root of p

Let $A$ be a commutative ring with an element $\pi_0$ satisfying $\pi_0^2=p$, $p$ prime. For an integer $e\ge0$ put $P=p^e$. Let $M,N'$ be square matrices with $N'_{bc}\equiv M_{bc}^P\bmod p$. Suppose all but the zeroth coordinates of row vectors $u,u'$ are divisible by $\pi_0$. With $X=uM$, $Y=u'N'$,

$$
\pi_0\mid Y_c X_0^P-Y_0 X_c^P .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**A local calculation from the source.** Let $A$ be a commutative ring with an element $\pi_0$ satisfying $\pi_0^2=p$, where $p$ is prime. For an integer $e\ge0$ put $P=p^e$. Let $M,N'$ be square matrices with $N'_{bc}\equiv M_{bc}^P\bmod p$. Suppose all but the zeroth coordinates of row vectors $u,u'$ are divisible by $\pi_0$. Write $X=uM$, $Y=u'N'$. The minor used in \[15\] satisfies
$$
\pi_0\mid Y_c X_0^P-Y_0 X_c^P . \tag{II.45}
$$
 Indeed, modulo $\pi_0$, $X_c=u_0M_{0c}$ and $Y_c=u'_0 M_{0c}^P$. Substitution makes the two products equal. For $p=3$, $\pi_0=\sqrt3$, take $P=3$, $M=N'=\left(\begin{smallmatrix}1&1\\0&1\end{smallmatrix}\right)$, $u=(1,\pi_0)$, $u'=(1,0)$. The minor for $c=1$ is $1-(1+\pi_0)^3=-3\pi_0-3\pi_0^2-\pi_0^3$, visibly divisible by $\pi_0$. The estimate on the full lift requires many such congruences and their behavior under differentiation.
