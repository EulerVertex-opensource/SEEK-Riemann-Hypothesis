---
type: lemma
title: "Lemma O6 (the discriminant)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Lemma O6, p. 172–173"
depends_on: [cm_field_e_structure]
uses_definitions: [cm_field_e, cm_field_number_field_facts]
tags: [part-iii, objects]
---

# Lemma O6 (the discriminant)

Transcribed from the source:

$$
|\mathrm{disc}\,E|=2^{4((e+1)n-1)}\,(qd)^{2n},\qquad \mathrm{rd}_E=2^{\,e+1-1/n}\sqrt{qd}=\frac N2\,2^{-1/n}\sqrt{qd}. \tag{III.282}
$$

## Proof

Transcribed from the source:

*Proof.* By Lemma O2 the characters in (C3) are the products $\psi\chi_q^{i}\chi_d^{i'}$ with $i,i'\in\{0,1\}$ and $\psi$ a character modulo $N$ with $\psi(-1)=1$. The conductor of the product is $\mathrm{cond}(\psi)\,q^{i}d^{i'}$. There are $2^{j-2}$ even characters modulo $2^j$ for $j\ge2$, so for $3\le j\le e+2$ there are $2^{j-2}-2^{j-3}=2^{j-3}$ even characters of conductor exactly $2^j$, and one, the trivial character, of conductor $1$. So $\prod_\psi\mathrm{cond}(\psi)$ is $2$ to the power $\sum_{j=3}^{e+2}j\,2^{j-3}=(e+1)2^e-1$. Each $\psi$ occurs four times, and $q$ (resp. $d$) occurs in $2n$ of the $4n$ characters. This gives the discriminant; take the $4n$th root. 
