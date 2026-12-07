---
type: definition
title: "Definition (lattices over a number field, place weights and slopes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §1, (III.100)–(III.101), pp. 97–98"
tags: [part-iii, lattices, slopes]
---

# Definition (lattices over a number field, place weights and slopes)

Let $L_0$ be a totally complex number field of degree $n_0$ with ring of integers $\mathfrak o$. A *place* $w$ is a nonzero prime $\mathfrak p_w$ of $\mathfrak o$, with residue characteristic $p_w$, ramification index $e_w$, valuation $v_w$, localisation $\mathfrak o_w$. Put

$$
\lambda_w=\frac{\log\operatorname{Norm}(\mathfrak p_w)}{n_0},\qquad\sum_{w\mid p}\lambda_we_w=\log p,\qquad\mathrm{sz}_w(\sigma)=2\lambda_we_w\sigma .
$$

Let $U$ be an $L_0$-vector space of finite dimension $\dim U\ge1$ and fix a Haar measure on the real vector space $U\otimes_{\mathbb Q}\mathbb R$ (covolumes are taken for it; differences $\mu(\Lambda)-\mu(\Lambda')$ of slopes of lattices in the same space do not depend on this choice or on $\mathrm{cst}_{L_0}$). A *lattice* in $U$ is a finitely generated $\mathfrak o$-submodule spanning $U$; $\mathrm{rk}\,\Lambda=\dim U$. Its slope (squared-norm normalisation) is

$$
\mu(\Lambda)=-\frac{2}{n_0\,\mathrm{rk}\,\Lambda}\log\operatorname{covol}(\Lambda)+\mathrm{cst}_{L_0},\qquad\mathrm{cst}_{L_0}=-\log2+\frac{\log|\mathrm{disc}\,L_0|}{n_0}.
$$

$\lg_w$ of a finite $\mathfrak o$-module is the length of its localisation at $w$; $\Lambda_w=\mathfrak o_w\Lambda$. (Lean: `lw`, `muDef`.)
