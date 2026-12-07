---
type: lemma
title: "Codimension of the joint image from first and second moments"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.9, (II.64)–(II.68), p. 54"
tags: [part-ii, rank, linear-algebra]
---

# Codimension of the joint image from first and second moments

For a positive Hermitian $Q\ne0$, $\operatorname{rank}Q\ge(\operatorname{tr}Q)^2/\operatorname{tr}(Q^2)$.

Let $B_i:V_i\to H$ be maps of finite-dimensional complex inner product spaces, $D=\dim H>0$, $S=\sum_i\dim V_i>0$, $c_i>0$, $K_i=c_iB_i^\dagger B_i$, $Q=\sum_ic_iB_iB_i^\dagger$. Let $U_i\subset V_i$ be subspaces with $\sum_i(\dim V_i-\dim U_i)\le\alpha S$, and suppose

$$
\sum_i\|K_i-I\|_{\rm HS}^2\le eS,\quad0\le e\le1/4,\qquad\operatorname{tr}(Q^2)\le(1+\eta)(\operatorname{tr}Q)^2/D .
$$

Then $\operatorname{codim}\big(\sum_iB_iU_i\big)\le(\eta+4\alpha+4\sqrt e)D$ (the source states $2\eta$ and proves the sharper form with $\eta$, which is the one used).

## Proof

Transcribed from the source:

**Proof.** We may take $0\le\alpha\le1$, since losing the entire space makes a larger bound automatic. Let $P$ project onto the missing target space, of dimension $zD$. Then $PB_i$ vanishes on $U_i$. Hence $\operatorname{tr}(PQ)$ is at most the sum of the traces of $K_i$ over the omitted source directions, since $c_iB_i^\dagger PB_i\le K_i$ and it vanishes on $U_i$. Write $K_i=I+(K_i-I)$ there and apply Cauchy--Schwarz. Also apply it to the total trace:
$$
\operatorname{tr}(PQ)\le(\alpha+\sqrt{\alpha e})S,\qquad
\operatorname{tr}Q\ge (1-\sqrt e)S\ge S/2 . \tag{II.67}
$$
 Writing $\bar q=\operatorname{tr}Q/D$, the second-moment hypothesis gives $\|Q-\bar q I\|_{\rm HS}^2\le\eta(\operatorname{tr}Q)^2/D$. Pairing with $P$ yields
 $$
 z\le\operatorname{tr}(PQ)/\operatorname{tr}Q+\sqrt{\eta z}
 \le 2\alpha+2\sqrt e+(\eta+z)/2. \tag{II.68}
 $$
  This proves even $z\le\eta+4\alpha+4\sqrt e$.
