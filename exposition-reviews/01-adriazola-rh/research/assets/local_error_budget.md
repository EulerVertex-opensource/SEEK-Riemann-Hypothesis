---
type: lemma
title: "Summing the local errors"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.5, \"Summing the errors\", eq. (9.14), p. 29"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height]
tags: [part2_determinant, section9_short_forms]
---
Fix $p$ and $\iota$ over $p$. Write $M_\iota$ for the module of integral forms in $X$. In this subsection $v_\iota(F)\ge t$ means that the moved Weyl gauge of $F$ is at most $p^{-t}$ at every finite adelic argument. The level of a twist $\vartheta$ has norm $Q_\vartheta$. Write

$$
h_p=\frac{faL^2}{p}
\begin{cases}m,&p\equiv\pm1\pmod m,\\1,&\text{otherwise},\end{cases}
\qquad
\epsilon_p=\begin{cases}2h_p,&p\in\mathcal P,\\2mfb,&p=N,\\0,&\text{otherwise}.\end{cases}
$$
Here $\mathcal P$ is the set of primes $p<x_1$ nonsplit in $\mathbb Q(\sqrt{-d})$ (Section 9.3). Let $K=4faL^2\log x_1$ (here $K$ is a number, not the field $\mathbb Q(\sqrt{-d})$). Then for every finite set of primes $F$,

$$
\sum_{p\in F} \epsilon_p\log p\le4K(1+\log x_1)\le faL^3=U . \tag{9.14}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Let $K=4faL^2\log x_1$. For ordinary small primes, $\epsilon_p\log p\le K/p$. For $p\equiv\pm1\pmod m$, write $p=mc\pm1$, $1\le c\le x_1$. Then $m/p\le2/c$, giving $\epsilon_p\log p\le K/c$. The level term satisfies $2mfb\log N\le K$ by the upper level bound and $a=xb$. Charge it to $c=1$. For a given $c$, at most four entries $c,mc-1,mc+1,N$ have been charged. Hence for every finite set of primes $F$,

$$
\sum_{p\in F} \epsilon_p\log p\le4K(1+\log x_1)\le faL^3=U . \tag{9.14}
$$
The last inequality uses $16\log x_1(1+\log x_1)\le L$ from the admissible scales.
