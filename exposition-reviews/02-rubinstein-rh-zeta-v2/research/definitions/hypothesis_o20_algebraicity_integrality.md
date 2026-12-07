---
type: definition
title: "Definition (Hypothesis O20: algebraicity and integrality)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Hypothesis O20, p. 182–183"
depends_on: [hypothesis_o19_maps_of_chain, hypothesis_b_integrality, galois_group_coordinates_e, cm_type_places_cells, theta_kernel_shape_data, height_two_logarithm]
tags: [part-iii, objects, hypothesis, quoted]
---

# Definition (Hypothesis O20: algebraicity and integrality)

Assumed in the paper, taken from the Lean development (not proved). Transcribed from the source:

*Notation used in (b)* (source §III.10 §1 and §III.5): $G=\mathrm{Gal}(E/\mathbb Q)$ with coordinates $\sigma=([\sigma],\varepsilon_q(\sigma),\varepsilon_d(\sigma))$, complex conjugation $c=([1],-1,-1)$, and for a prime $\ell\nmid Nqd$ its Frobenius $\sigma_\ell=([\ell],\chi_q(\ell),\chi_d(\ell))$; $\Phi$ is the CM type (Definition O4). "A function of the form (III.81)" means
$$
U(g(Z))\cdot\exp\Big(\pm\sum_{q,c}\beta\big((Z_{s,q,c})_s\big)\Big)
$$
with $U$ a power series with coefficients of valuation $\ge0$, $g$ the inverse of the height-two logarithm (III.85) for the variables $Z_{s,q,c}$ with $\pi(s,q,c)=(s-2,q,c)$, and $\beta$ a series in $d'$ variables satisfying (B); in (B) the fields are $K$ (the completion above, containing a primitive root of unity $\zeta$ of order $\ell^{d'}-1$) and a subfield $K_0$ with $\mathrm{ord}_\ell(K_0^\times)=\mathbb Z$.

*Let $1\le j\le m$, $L\in\mathrm{Cl}_{j-1}(\mathsf w)$, $L'\in\mathrm{Cl}_j(\mathsf w)$, and let $F=F_{L,L'}$ be the function of O19 $($for the index $j-1$ there$)$.*

1.  *There is a number field $L_0\supset E$, Galois over $\mathbb Q$ and without real embeddings, the same for all $j,L,L'$ and all words, such that after a linear change of the variables $z_\tau$ with coefficients in $L_0$ all Taylor coefficients of $F$ at $0$ lie in $L_0$.*

2.  *Let $\ell\ge5$ be a prime with $\chi_d(\ell)=-1$ and let $\sigma_\ell$ have order $d'$ in $G$. Suppose $c$ is not a power of $\sigma_\ell$. Fix a place $\tau_1\in\Phi$, and an embedding of $L_0$ into an algebraic closure of $\mathbb Q_\ell$; let $\mathrm{ord}_\ell$ be the valuation there with $\mathrm{ord}_\ell(\ell)=1$. Call the place $\tau_1\circ(c\,\sigma_\ell)^{\varsigma}$ the place of the *site* $\varsigma\in\mathbb Z/d'$. Restrict the series of (a) to the variables at the places of the $d'$ sites, the others being set to $0$, and write these variables as $Z_{\varsigma,i,i'}$ with $i<N_{j-1}$ and $i'<N_j$. Then there are bases of $L$ and $L'$ at the primes above $\ell$ and a number $\epsilon_\ell$ with $\mathrm{ord}_\ell(\epsilon_\ell)=0$ such that, after the change to these bases and the multiplication of the variables by $\epsilon_\ell$, the restricted series is a function $\Theta$ of the form (III.81) of §III.5, with $d=d'$, $N_0=N_{j-1}$, $N_1=N_j$: a power series $U$ whose coefficients have $\mathrm{ord}_\ell\ge0$, composed with the map $g$ of §III.5, times the exponential of a sum of values of a series $\beta$ that satisfies hypothesis (B) of §III.5, §3.*


Part (a) is not a transcription of one statement of the source; the field $L_0$ and its two properties are in the record. Part (b) is the standing assumption of §III.5, with its variables made explicit: the $N_{j-1}\times N_j$ matrix variables at the $d'$ places of one orbit of $\tau\mapsto\tau\circ c\circ\sigma_\ell$. To read it one needs §III.5, §1--3, where $g$, $\beta$ and (B) are defined; §III.5 writes $s$ for the site, $Z_{s,q,c}$ for the variables and $v$ for the valuation. The order $d'$ is even, because $\sigma_\ell^{d'}=1$ gives $\chi_d(\ell)^{d'}=1$. The $d'$ places are distinct: if $(c\sigma_\ell)^i=1$ with $i$ odd, then $c=\sigma_\ell^{-i}$, which is excluded; so $i$ is even, and then $\sigma_\ell^i=1$ and $d'\mid i$. By Remark (2) after Lemma O3, $c$ is a power of $\sigma_\ell$ only when $\sigma_\ell=c$; then the orbit has one element, and the source treats these primes by a separate statement with one site, which §III.5 does not cover. We did not locate in the source the passage from its statement about $F$ to hypothesis (B).
