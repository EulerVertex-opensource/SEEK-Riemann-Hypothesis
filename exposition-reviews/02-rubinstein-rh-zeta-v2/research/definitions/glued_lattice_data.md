---
type: definition
title: "Definition (members of a record and the glued lattice)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §2, 'The data', (III.105)–(III.108), pp. 99–100"
depends_on: [number_field_lattice_slope]
tags: [part-iii, lattices]
---

# Definition (members of a record and the glued lattice)

Fix $x$ and a record (one choice of the data of the construction, with one translate $u$). Its maps are indexed by *members* $\alpha$ (Lean `Word`). For each $\alpha$ the source gives: an $L_0$-space $U_\alpha$ ($\dim\ge1$) with a *source lattice* $\Lambda^{\rm src}_\alpha$; a lattice $\Lambda^{\rm div}_\alpha\subset\Lambda^{\rm src}_\alpha$; a space $U'$ with a lattice $\mathcal R$ (the same for all $\alpha$) and an $L_0$-bilinear pairing $\langle\ ,\ \rangle_\alpha:U_\alpha\times U'\to L_0$, the period pairing of the chain; a level prime $\mathrm{Lv}_\alpha$; an integer $\mathrm{rk}^*_\alpha\ge\mathrm{rk}\,\Lambda^{\rm src}_\alpha$. The chain of each member consists of a fixed number $m\ge1$ of maps (the parameter $m$ of §III.5), indexed by $1\le j\le m$. There are reals, zero outside finitely many places: $\mathrm{gain}(j,w)\ge0$, $\phi(j,w)$, $\mathrm{err}(\alpha,j,w)$, $\tau(w)\ge0$, $\mathrm{io}(w)\ge0$; here $\mathrm{gain}$ and $\tau$ are the numbers of (III.80) (the top-level inequality `LinkG_at`). Put

$$
\mathrm{sg}_\alpha(w)=\sum_{j=1}^m\big(\mathrm{gain}(j,w)+\phi(j,w)-\mathrm{err}(\alpha,j,w)\big),
$$

$$
G_{\rm top}=\sum_w\mathrm{sz}_w\Big(\sum_j\mathrm{gain}(j,w)-\tau(w)\Big),\quad F_0=\sum_{j,w}\mathrm{sz}_w(\phi(j,w)),\quad E_{\rm err}(\alpha)=\sum_{j,w}\mathrm{sz}_w(\mathrm{err}(\alpha,j,w)),
$$

so $\sum_w\mathrm{sz}_w(\mathrm{sg}_\alpha(w)-\tau(w))=G_{\rm top}+F_0-E_{\rm err}(\alpha)$. The *glued lattice* is $\Lambda^{\rm gl}_\alpha=I_\alpha\Lambda^{\rm div}_\alpha$ with $I_\alpha=\prod_w\mathfrak p_w^{-\lfloor e_w\mathrm{sg}_\alpha(w)\rfloor}$.
