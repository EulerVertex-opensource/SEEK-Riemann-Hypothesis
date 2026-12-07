---
type: lemma
title: "Lemma Le5 (Euler's addition theorem)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le5, p. 227"
depends_on: [lemniscate_le2_properties_of_sl]
uses_definitions: [lemniscate_sine_def]
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le5 (Euler's addition theorem)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*As an identity of meromorphic functions of $(u,u')\in\mathbb C^2$,*
$$
\mathrm{sl}(u+u')=\frac{\mathrm{sl}(u)\,\mathrm{sl}'(u')+\mathrm{sl}(u')\,\mathrm{sl}'(u)}{1+\mathrm{sl}(u)^2\,\mathrm{sl}(u')^2}. \tag{III.376}
$$

## Proof

Transcribed from the source:

*Proof.* Here $\mathrm{sl}'$ is the derivative of $\mathrm{sl}$, and $u'$ is a second variable. Write $s_1=\mathrm{sl}(u)$, $s_2=\mathrm{sl}(u')$, $s_1'=\mathrm{sl}'(u)$, $s_2'=\mathrm{sl}'(u')$, and let $N=s_1s_2'+s_2s_1'$, $D=1+s_1^2s_2^2$. By Proposition Le2 (a), $\partial_uN=s_1's_2'-2s_1^3s_2$ and $\partial_uD=2s_1s_1's_2^2$. So $D^2\,\partial_u(N/D)$ equals
 $$
 (s_1's_2'-2s_1^3s_2)(1+s_1^2s_2^2)-2s_1s_1's_2^2\,(s_1s_2'+s_2s_1')
 =s_1's_2'\,(1-s_1^2s_2^2)-2s_1s_2\,(s_1^2+s_2^2), \tag{III.377}
 $$
  where $s_1'^2=1-s_1^4$ was used once. The result is symmetric in $u$ and $u'$. So $\partial_u(N/D)=\partial_{u'}(N/D)$, and $N/D$ is a function of $u+u'$ alone. At $u'=0$ it is $\mathrm{sl}(u)$. 
