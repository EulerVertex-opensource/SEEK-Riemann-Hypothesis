---
type: definition
title: "Definition (O4: the CM type, places, cells)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Definition O4, p. 171"
depends_on: [cm_field_e, galois_group_coordinates_e]
tags: [part-iii, objects]
---

# Definition (O4: the CM type, places, cells)

Transcribed from the source:

The *CM type* is the set
$$
\Phi=\{\tau:E\to\mathbb C\ :\ \tau(\sqrt{-d})=+i\sqrt d\}. \tag{III.279}
$$
 It has $f=2n$ elements, and every embedding of $E$ is in $\Phi$ or is the complex conjugate of exactly one element of $\Phi$. The elements of $\Phi$ are the *places* (the "weight places" of §III.4--III.8). Fix the *base embedding* $\tau_{\rm b}\in\Phi$ with $\tau_{\rm b}(\sqrt{-q})=+i\sqrt q$ and $\tau_{\rm b}(\zeta_N+\zeta_N^{-1})=2\cos(2\pi/N)$. Every embedding is $\tau_{\rm b}\circ\sigma$ for one $\sigma\in G$, and $\tau_{\rm b}\circ\sigma\in\Phi$ exactly when $\varepsilon_d(\sigma)=1$. A *cell* is a pair $(v,s)$ with $v\in\{0,1\}$ (the row) and $s\in H$ (the column). The cell of the place $\tau_{\rm b}\circ\sigma$ is
 $$
 (v,s),\qquad (-1)^v=\varepsilon_q(\sigma),\quad s=[\sigma]. \tag{III.280}
 $$
  This is a bijection between $\Phi$ and the $2n$ cells $\{0,1\}\times H$ (the cells of the table of §I.5). Here $G$, $H$, $[\sigma]$, $\varepsilon_q$, $\varepsilon_d$ are as in the definition of the coordinates on $\mathrm{Gal}(E/\mathbb Q)$ (Lemma O2(a)).
