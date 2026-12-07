---
type: proposition
title: "Proposition M4 (many maps: the mean-slope inequality from a rank bound; proved here from (C6))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Proposition M4, p. 200–202"
depends_on: [slope_inequality_one_map_m3, slope_filtration_c6]
uses_definitions: [lattices_with_norms_m2]
tags: [part-iii, assembly]
---

# Proposition M4 (many maps: the mean-slope inequality from a rank bound; proved here from (C6))

Transcribed from the source:

*Let $\mathsf W$ be a finite nonempty set. For $\mathsf w\in\mathsf W$ let $\Lambda_{\mathsf w}\subset V_{\mathsf w}$ be a lattice with norms of rank $d_{\mathsf w}\ge1$, let $Q\subset V'$ be a lattice with norms of rank $D\ge1$, and let $\beta_{\mathsf w}:V_{\mathsf w}\to V'$ be $K$-linear with $\beta_{\mathsf w}(\Lambda_{\mathsf w})\subset Q$. Let $h_{\mathsf w}$ be real numbers with $\mathrm{ht}(\beta_{\mathsf w})\le h_{\mathsf w}$ whenever $\beta_{\mathsf w}\ne0$. Put*
$$
s=\frac{\sum_{\mathsf w}d_{\mathsf w}\big(\mu(\Lambda_{\mathsf w})-h_{\mathsf w}\big)}{\sum_{\mathsf w}d_{\mathsf w}},\qquad
\mathrm{sp}=\max_{\mathsf w}\big(\mu_{\max}(\Lambda_{\mathsf w})-h_{\mathsf w}\big)-s\ \ (\ge0). \tag{III.315}
$$
 *Assume the following* rank bound*, with numbers $\eta_*\ge0$ and $0\le\delta_*<1$: for every $0\le\alpha_*\le1$ and every choice of $K$-subspaces $V^\circ_{\mathsf w}\subset V_{\mathsf w}$ with $\sum_{\mathsf w}(d_{\mathsf w}-\dim V^\circ_{\mathsf w})\le\alpha_*\sum_{\mathsf w}d_{\mathsf w}$, the subspace $\sum_{\mathsf w}\beta_{\mathsf w}(V^\circ_{\mathsf w})$ of $V'$ has codimension at most $(\eta_*+4\alpha_*)D/(1-\delta_*)$. Let $\mathsf R>0$ with $s-\mu_{\min}(Q)\le\mathsf R$. Then*
 $$
 \mu(Q)\ \ge\ s-\frac1{1-\delta_*}\Big(4\,\mathrm{sp}\,\log\Big(1+\frac{\mathsf R}{\mathrm{sp}}\Big)+\eta_*\,\mathsf R\Big), \tag{III.316}
 $$
  *where $\mathrm{sp}\log(1+\mathsf R/\mathrm{sp})$ means $0$ if $\mathrm{sp}=0$.*


This is the inequality (III.241) of §III.8, without the term $-\log|\mathsf W|$. It replaces (III.313) when the sources are smaller than the target. It will be used for (H8). The numbers $\alpha_*$ and $\delta_*$ are called $\alpha'$ and $\delta_{\rm p}$ in Corollary T2 of §III.8; in Part II, §6.9--6.10 the first is $\alpha$.

## Proof

Transcribed from the source:

*Proof.* *Step 1: the filtration of the target.* Let $0=Q_0\subsetneq\dots\subsetneq Q_l=Q$ and $\mu_1>\dots>\mu_l$ be as in (C6)(ii), and $y_1\ge\dots\ge y_D$ the slopes of $Q$ with multiplicity. Fix $\vartheta\ge0$. Let $i$ be the largest index with $\mu_i\ge s-\vartheta$, or $i=0$ if there is none, and put $F=Q_i$. The number of $j$ with $y_j<s-\vartheta$ is
> $$
> \mathcal N(\vartheta)=D-\mathrm{rk}\,F . \tag{III.317}
> $$
>  If $F\ne Q$, then $\mu_{\max}(Q/F)=\mu_{i+1}<s-\vartheta$.
> 
> *Step 2: few directions are discarded.* Let $V'_F$ be the $K$-span of $F$. For each word put $V^\circ_{\mathsf w}=\beta_{\mathsf w}^{-1}(V'_F)$, $\Lambda'_{\mathsf w}=\Lambda_{\mathsf w}\cap V^\circ_{\mathsf w}$, a saturated submodule, and $r_{\mathsf w}=d_{\mathsf w}-\dim V^\circ_{\mathsf w}$, the rank of $\Lambda''_{\mathsf w}=\Lambda_{\mathsf w}/\Lambda'_{\mathsf w}$. We claim
> $$
> (\mathrm{sp}+\vartheta)\sum_{\mathsf w}r_{\mathsf w}\ \le\ \mathrm{sp}\sum_{\mathsf w}d_{\mathsf w}. \tag{III.318}
> $$
>  Let $\mathsf w$ be a word with $r_{\mathsf w}\ge1$. Then $\beta_{\mathsf w}\ne0$ and $F\ne Q$. The map $\beta_{\mathsf w}$ induces an injective map $\bar\beta:V_{\mathsf w}/V^\circ_{\mathsf w}\to V'/V'_F$, which carries $\Lambda''_{\mathsf w}$ into $Q/F$. By Lemma M3, applied to $\bar\beta$, and by its last assertion,
>  $$
>  \mu(\Lambda''_{\mathsf w})\le\mu_{\max}(Q/F)+\mathrm{ht}(\bar\beta)\le(s-\vartheta)+h_{\mathsf w}. \tag{III.319}
>  $$
>   By (C6)(iii) and the definition of $\mu_{\max}$,
>  $$
>  d_{\mathsf w}\,\mu(\Lambda_{\mathsf w})=\deg \Lambda'_{\mathsf w}+\deg \Lambda''_{\mathsf w}
>  \le(d_{\mathsf w}-r_{\mathsf w})\,\mu_{\max}(\Lambda_{\mathsf w})+r_{\mathsf w}\,(s-\vartheta+h_{\mathsf w}). \tag{III.320}
>  $$
>   Since $\mu_{\max}(\Lambda_{\mathsf w})\le s+\mathrm{sp}+h_{\mathsf w}$ by (III.315),
>  $$
>  d_{\mathsf w}\big(\mu(\Lambda_{\mathsf w})-h_{\mathsf w}\big)\le d_{\mathsf w}(s+\mathrm{sp})-r_{\mathsf w}(\mathrm{sp}+\vartheta). \tag{III.321}
>  $$
>   This holds also when $r_{\mathsf w}=0$, because $\mu\le\mu_{\max}$. Sum over the words. By (III.315) the left side becomes $s\sum_{\mathsf w}d_{\mathsf w}$, and (III.318) follows.
> 
> *Step 3: the rank bound.* Suppose $\mathrm{sp}+\vartheta>0$ and put $\alpha_*=\mathrm{sp}/(\mathrm{sp}+\vartheta)$, a number in $[0,1]$. By (III.318), $\sum_{\mathsf w}(d_{\mathsf w}-\dim V^\circ_{\mathsf w})\le\alpha_*\sum_{\mathsf w}d_{\mathsf w}$. The space $\sum_{\mathsf w}\beta_{\mathsf w}(V^\circ_{\mathsf w})$ lies in $V'_F$, whose codimension is $\mathcal N(\vartheta)$. By the rank bound,
> $$
> \frac{\mathcal N(\vartheta)}D\ \le\ \frac1{1-\delta_*}\Big(\eta_*+\frac{4\,\mathrm{sp}}{\mathrm{sp}+\vartheta}\Big)\qquad(\mathrm{sp}+\vartheta>0). \tag{III.322}
> $$
> 
> 
> *Step 4: integration.* For a real number $y\ge s-\mathsf R$, $(s-y)_+=\int_0^{\mathsf R}[\,y<s-\vartheta\,]\,d\vartheta$, where the bracket is $1$ if the inequality holds and $0$ otherwise. All $y_j$ are at least $\mu_{\min}(Q)\ge s-\mathsf R$. So, by (C6)(iii),
> $$
> \mu(Q)=\frac1D\sum_jy_j\ \ge\ s-\frac1D\sum_j(s-y_j)_+=s-\int_0^{\mathsf R}\frac{\mathcal N(\vartheta)}D\,d\vartheta . \tag{III.323}
> $$
>  This is (II.69) of Part II. Insert (III.322) and use $\int_0^{\mathsf R}\frac{\mathrm{sp}}{\mathrm{sp}+\vartheta}\,d\vartheta=\mathrm{sp}\log(1+\mathsf R/\mathrm{sp})$ for $\mathrm{sp}>0$; for $\mathrm{sp}=0$ the integrand vanishes for $\vartheta>0$. 
