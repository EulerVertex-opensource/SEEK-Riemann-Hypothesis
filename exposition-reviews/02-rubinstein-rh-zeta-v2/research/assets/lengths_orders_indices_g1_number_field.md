---
type: lemma
title: "Lemma G1 (lengths, orders and indices)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.9 §2, Lemma G1, p. 153"
tags: [part-iii, galois-cohomology, algebra]
---

# Lemma G1 (lengths, orders and indices)

(i) Let $T$ be a finite abelian group and $h_\ell$ the length of its $\ell$-primary part as a $\mathbb Z_\ell$-module. Then $\log|T|=\sum_\ell h_\ell\log\ell$. (ii) Let $O$ be the ring of integers of a finite extension of $\mathbb Q_\ell$, with ramification index $e_O$ and residue degree $f_O$. If $T$ is an $O$-module of finite length, then $\operatorname{length}_{\mathbb Z_\ell}T=f_O\operatorname{length}_OT$ and $|T|=\ell^{f_O\operatorname{length}_OT}$. If $T_0$ is a finite $\mathbb Z_\ell$-module, then $\operatorname{length}_O(O\otimes_{\mathbb Z_\ell}T_0)=e_O\operatorname{length}_{\mathbb Z_\ell}T_0$. (iii) Let $M'\subset M$ be lattices of the same rank over the ring of integers $O_K$ of a number field $K$. Then $\log[M:M']=\sum_w\operatorname{length}_{O_{K,w}}\big((M/M')_w\big)\log N(w)$, the sum over the primes $w$ of $K$; here $N(w)$ is the norm and the subscript $w$ is the completion.

## Proof

Transcribed from the source:

*Proof.* (i) A finite $\mathbb Z_\ell$-module of length $h$ has a chain of submodules with $h$ successive quotients $\mathbb Z/\ell$, so it has $\ell^{h}$ elements; and $T$ is the product of its primary parts. (ii) The simple $O$-module is the residue field, which has $\ell^{f_O}$ elements and length $f_O$ over $\mathbb Z_\ell$. For $T_0=\mathbb Z/\ell^{s}$ the module $O/\ell^{s}O$ has length $e_Os$, because $\ell O$ is the $e_O$th power of the maximal ideal; a general $T_0$ is a product of such groups. (iii) $M/M'$ is the product of its completions, by the Chinese remainder theorem, and a module of length $h$ over $O_{K,w}$ has $N(w)^{h}$ elements.
