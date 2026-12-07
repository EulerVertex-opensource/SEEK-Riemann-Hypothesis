---
type: lemma
title: "Slope inequality for an injective map of lattices over Z"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.8, (II.60)–(II.62), p. 52"
tags: [part-ii, lattices, slopes]
---

# Slope inequality for an injective map of lattices over Z

For a lattice $L$ of rank $r$ in a Euclidean space put $\mu(L)=-\log(\operatorname{covol}L)/r$. Let $T$ be an injective linear map with $T(L)\subset M$ and operator norm $\|T\|$. Then

$$
\mu(L)\le\mu(T(L))+\log\|T\| .
$$

If $M$ has rank $r$, then $\mu(L)+\frac1r\log[M:T(L)]\le\mu(M)+\log\|T\|$. In general $\mu(L)\le\mu_{\max}(M)+\log\|T\|$, where $\mu_{\max}$ is the supremum of slopes of nonzero sublattices.

## Proof

Transcribed from the source (the passage that gives the argument):

A lattice $L$ of rank $r$ in a Euclidean space is the integer span of $r$ independent vectors. Its covolume, measured in its span, is the volume of the parallelepiped on a basis. Put $\mu(L)=-\log(\operatorname{covol}L)/r$. Let $T$ be an injective linear map with $T(L)\subset M$, and let $\|T\|$ be its Euclidean operator norm. (This section uses the plain normalisation, $\mu$ and $\log\|T\|$. In (II.58)--(II.59) the height $h$ is the logarithm of the *squared* norm, and $\mu_{\rm CC}$ is normalised to match, so it is twice a slope in the present sense, up to an additive constant depending only on the field. The two normalisations must not be mixed.) The volume of $T(L)$ is at most $\|T\|^r$ times that of $L$, as one sees using an orthonormal basis of the span and Hadamard's inequality. Taking logarithms,
$$
\mu(L)\le \mu(T(L))+\log\|T\| . \tag{II.60}
$$
 Suppose first that $M$ has the same rank $r$. Then $T(L)$ has finite index in $M$ and $\operatorname{covol}T(L)=[M:T(L)]\operatorname{covol}M$, so
 $$
 \mu(L)+\frac1r\log[M:T(L)]\le \mu(M)+\log\|T\| . \tag{II.61}
 $$
  This is the exact form of the principle that divisibility is bounded by size: the index is on the left and the norm on the right. For $T=\operatorname{diag}(6,10)$ and $L=M=\mathbb Z^2$ the index is $60$, both slopes are zero and $\|T\|=10$. The inequality reads $\tfrac12\log60\le\log10$, that is, $60\le100$. The factors $2,3,5$ of the index and the two column lengths refer to the same map.

If $L$ has smaller rank than $M$, the image $T(L)$ is only a sublattice of smaller rank, and the first inequality gives
$$
\mu(L)\le \mu_{\max}(M)+\log\|T\|, \tag{II.62}
$$
 where $\mu_{\max}$ is the supremum of slopes of nonzero sublattices. A single map of small rank therefore controls only the maximal slope of its target. Sections 6.9 and 6.10 use many maps together in order to reach the mean slope $\mu(M)$.

A rational matrix presents a further problem: local divisibility may apply at different primes in different bases. The source uses equality of a period pairing under changes of intermediate twists to place the local lattices in a common rational vector space. One can then choose a favorable lattice at each prime and put these choices together.
