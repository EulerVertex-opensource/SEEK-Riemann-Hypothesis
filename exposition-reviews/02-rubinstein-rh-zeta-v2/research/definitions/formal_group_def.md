---
type: definition
title: "Definition (formal groups, homomorphisms, logarithm and height)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Definition, p. 234"
tags: [part-iii, lemniscate, illustration]
---

# Definition (formal groups, homomorphisms, logarithm and height)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

Let $R$ be a subring of a field $K$ of characteristic zero. A *formal group law* over $R$ is a power series $F(X,Y)\in R[[X,Y]]$ with
$$
F(X,0)=X,\qquad F(X,Y)=F(Y,X),\qquad F(X,F(Y,Z))=F(F(X,Y),Z). \tag{III.398}
$$
 A *logarithm* of $F$ is a series $l(X)=X+\cdots\in K[[X]]$ with $l(F(X,Y))=l(X)+l(Y)$; its inverse series $e$ is the *exponential*, and $F(X,Y)=e(l(X)+l(Y))$. Conversely, for any $l(X)=X+\cdots\in K[[X]]$ with inverse $e$, the series $e(l(X)+l(Y))$ satisfies the three identities; it is a formal group law over $K$, and the question is whether its coefficients lie in $R$. For a formal group law $F$ with a logarithm $l$ and an integer $m$ put $[m](X)=e(m\,l(X))$: the multiplication by $m$. If $F$ is a formal group law over $R$, then $[m](X)$ has coefficients in $R$ for every $m\ge0$, by induction from $[0](X)=0$ and $[m+1](X)=F([m](X),X)$. The series $[m]$, and the height defined below, are defined here through a logarithm, so they presuppose one. Every formal group law of this section is given together with its logarithm. (A formal group law over a field of characteristic zero always has a logarithm; this is not proved here and not needed.) Two formal group laws $F,F'$ over $R$ with logarithms $l,l'$ are *strictly isomorphic over $R$* if the series $\iota=l'^{-1}\circ l$, which satisfies $\iota(F(X,Y))=F'(\iota(X),\iota(Y))$ and $\iota(X)=X+\cdots$, has coefficients in $R$; then $\iota^{-1}$ has coefficients in $R$ as well. Let $p$ be a prime and let $F$ be a formal group law over $R=\mathbb Z_{(p)}$ that has a logarithm, so that $[p](X)\in\mathbb Z_{(p)}[[X]]$. If $[p](X)\equiv aX^{p^h}+(\text{higher terms})$ modulo $p$ with $a\not\equiv0$, then $h$ is the *height* of $F$ at $p$.
