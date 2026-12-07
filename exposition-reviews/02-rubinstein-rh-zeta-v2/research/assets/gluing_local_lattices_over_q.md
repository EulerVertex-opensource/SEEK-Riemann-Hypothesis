---
type: example
title: "Gluing local lattices over Q (illustration, not used in the proof)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.8, box 'Illustration — not used in the proof', p. 52"
tags: [part-ii, lattices, illustration]
---

# Gluing local lattices over Q (illustration, not used in the proof)

Let $L_p\subset\mathbb Q_p^r$ be full $\mathbb Z_p$-lattices, equal to $\mathbb Z_p^r$ outside a finite set. Then there is a lattice $L\subset\mathbb Q^r$ with $L\otimes\mathbb Z_p=L_p$ for every $p$. For example, a denominator $2$ in the first coordinate at $2$ and a denominator $3$ in the second at $3$ give $\tfrac12\mathbb Z\oplus\tfrac13\mathbb Z$, of covolume $1/6$.

## Proof

Transcribed from the source (the passage that gives the argument):

Over $\mathbb Q$ the last operation has a short proof. Let $L_p$ be a full lattice over $\mathbb Z_p$ inside $\mathbb Q_p^r$, equal to $\mathbb Z_p^r$ outside a finite set. Here $\mathbb Q_p$ is the completion of $\mathbb Q$ for the $p$-adic absolute value, and $\mathbb Z_p$ its ring of integers. Choose a positive integer $D$ with $D\mathbb Z_p^r\subseteq L_p\subseteq D^{-1}\mathbb Z_p^r$ at all primes. Let $L$ be the set of $x$ in $D^{-1}\mathbb Z^r$ whose image in $D^{-1}\mathbb Z_p^r/D\mathbb Z_p^r$ lies in $L_p/D\mathbb Z_p^r$ for every $p\mid D$. The Chinese remainder theorem applied after multiplying by $D$ identifies the ambient finite quotient with $(\mathbb Z/D^2\mathbb Z)^r$, the product of its prime parts. The resulting lattice has the prescribed localization at every prime. For example allow a denominator $2$ in the first coordinate only at $2$, and a denominator $3$ in the second only at $3$. The result is $\tfrac12\mathbb Z\oplus\tfrac13\mathbb Z$. Its covolume is $1/6$. This proves the gluing step over $\mathbb Q$. The source uses the corresponding construction over a number field, with its locally chosen character twists.
