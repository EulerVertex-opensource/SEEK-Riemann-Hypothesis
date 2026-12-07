---
type: lemma
title: "Lemma L2 (multiplication of a lattice by a fractional ideal)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §1, Lemma L2, (III.103), p. 98"
depends_on: [sublattice_slope_lemma_l1]
uses_definitions: [number_field_lattice_slope]
tags: [part-iii, lattices, slopes]
---

# Lemma L2 (multiplication of a lattice by a fractional ideal)

Let $\Lambda$ be a lattice in $U$, $\dim U\ge1$, $z_w$ integers (almost all $0$), $I=\prod_w\mathfrak p_w^{-z_w}$.

(i) $I\Lambda$ is the unique lattice with $(I\Lambda)_w=\mathfrak p_w^{-z_w}\Lambda_w$ for every $w$.

(ii) $\mu(I\Lambda)=\mu(\Lambda)+2\sum_w\lambda_wz_w$.

(iii) If $\sigma_w$ are reals (almost all $0$), $z_w=\lfloor\sigma_w\rfloor$, and $\mathrm{Rd}$ is a finite set of primes containing $p_w$ whenever $\sigma_w\notin\mathbb Z$, then

$$
2\sum_w\lambda_w\sigma_w-2\sum_{p\in\mathrm{Rd}}\log p\le\mu(I\Lambda)-\mu(\Lambda)\le2\sum_w\lambda_w\sigma_w .
$$

## Proof

Transcribed from the source:

*Proof.* (i) Localisation commutes with products, and $I\mathfrak o_w=\mathfrak p_w^{-z_w}\mathfrak o_w$. A lattice is determined by its localisations: if $y\in U$ lies in $\Lambda_w$ for all $w$, the ideal $\{\beta\in\mathfrak o:\beta y\in\Lambda\}$ is contained in no $\mathfrak p_w$, so it is $\mathfrak o$ and $y\in\Lambda$. (ii) Suppose first that all $z_w\le0$, so that $I\subset\mathfrak o$ and $I\Lambda\subset\Lambda$. The module $\Lambda_w$ is finitely generated and torsion-free over the discrete valuation ring $\mathfrak o_w$, hence free of rank $\mathrm{rk}\,\Lambda$. So the localisation of $\Lambda/I\Lambda$ at $w$ is a sum of $\mathrm{rk}\,\Lambda$ copies of $\mathfrak o_w/\mathfrak p_w^{-z_w}\mathfrak o_w$, of length $-z_w\,\mathrm{rk}\,\Lambda$, and Lemma L1 gives (ii). In general write $I=I_1I_2^{-1}$ with ideals $I_1,I_2\subset\mathfrak o$. Then $I_2\cdot(I\Lambda)=I_1\Lambda$. The case just proved, applied to $(I_2,I\Lambda)$ and to $(I_1,\Lambda)$, gives $\mu(I\Lambda)-2\sum_w\lambda_wv_w(I_2)=\mu(\Lambda)-2\sum_w\lambda_wv_w(I_1)$, and $v_w(I_1)-v_w(I_2)=-z_w$. (iii) By (ii) the middle term is $2\sum_w\lambda_wz_w$. Now $0\le\sigma_w-z_w<1$, and $\sigma_w-z_w=0$ unless $p_w\in\mathrm{Rd}$. Finally $\sum_{w\mid p}\lambda_w\le\sum_{w\mid p}\lambda_we_w=\log p$. 
