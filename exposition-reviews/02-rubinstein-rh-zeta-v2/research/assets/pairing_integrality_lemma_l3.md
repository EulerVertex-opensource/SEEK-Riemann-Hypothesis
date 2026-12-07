---
type: lemma
title: "Lemma L3 (integrality of a pairing after multiplication by an ideal)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §1, Lemma L3, (III.104), pp. 98–99"
uses_definitions: [number_field_lattice_slope]
tags: [part-iii, lattices]
---

# Lemma L3 (integrality of a pairing after multiplication by an ideal)

Let $\langle\ ,\ \rangle:U\times U'\to L_0$ be bilinear, $\Lambda\subset U$, $\mathcal R\subset U'$ lattices, $\mathrm{Gen}_w\subset U'$ generating $\mathcal R_w$ over $\mathfrak o_w$, and $z_w$ integers (almost all $0$) with $\langle y,y'\rangle=0$ or $v_w(\langle y,y'\rangle)\ge z_w$ for all $y\in\Lambda$, $y'\in\mathrm{Gen}_w$. With $I=\prod_w\mathfrak p_w^{-z_w}$: $\langle\tilde y,\tilde y'\rangle\in\mathfrak o$ for all $\tilde y\in I\Lambda$, $\tilde y'\in\mathcal R$. If $v_{w_0}(\langle y,y'\rangle)=z_{w_0}$ for some $w_0$, $y\in\Lambda$, $y'\in\mathrm{Gen}_{w_0}$, then $\mathfrak p_{w_0}^{-1}I\Lambda$ does not have this property.

## Proof

Transcribed from the source:

*Proof.* An element of $L_0$ lies in $\mathfrak o$ if its valuation is $\ge0$ at every place. Fix $w$. The element $\tilde y$ is a finite sum of products $\beta y$ with $\beta\in I$ and $y\in\Lambda$. The element $\tilde y'$ is a finite sum of products $\beta'y'$ with $\beta'\in\mathfrak o_w$ and $y'\in\mathrm{Gen}_w$. So $\langle\tilde y,\tilde y'\rangle$ is a sum of terms $\beta\beta'\langle y,y'\rangle$, and each term is zero or has valuation at least $-z_w+0+z_w=0$ at $w$. For the second assertion take $\beta\in\mathfrak p_{w_0}^{-1}I$ with $v_{w_0}(\beta)=-z_{w_0}-1$, and $\beta'\in\mathfrak o\smallsetminus\mathfrak p_{w_0}$ with $\beta'y'\in\mathcal R$. Then $v_{w_0}(\langle\beta y,\beta'y'\rangle)=-1$. 
