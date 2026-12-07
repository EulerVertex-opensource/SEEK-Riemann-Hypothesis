---
type: lemma
title: "Layer-cake bound for a mean slope from a count of low slopes"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.10, (II.69)–(II.71), p. 55"
tags: [part-ii, rank, slopes]
---

# Layer-cake bound for a mean slope from a count of low slopes

Let $d_1,\dots,d_D$ be real, $a$ real, $H\ge0$, with $d_j\ge a-H$, and $N(t)=\#\{j:d_j<a-t\}$. Then

$$
\frac1D\sum_jd_j\ge a-\frac1D\sum_j(a-d_j)_+=a-\int_0^H\frac{N(t)}D\,dt .
$$

Consequently, if $u>0$, $L,H,\eta,e\ge0$, $d_j\ge s-h-H$ and $\#\{j:d_j<s-h-L-t\}/D\le2\eta+\frac{4u}{u+t}+4\sqrt e$ for $0\le t\le H$, then

$$
\frac1D\sum_jd_j\ge s-h-L-u\big(1+8\log(1+H/u)\big)-(4\eta+8\sqrt e)H .
$$

Also: if $R$ numbers have mean at least $s$ and are all at most $s+u$, the fraction below $s-t$ is at most $u/(u+t)$.

## Proof

Transcribed from the source (the passage that gives the argument):

It remains to see why a count of directions can control a mean slope. In this section $H$ is a bound for heights and $u$ is a spread of slopes; they are not the target space $H$ of section 6.9 and the translate $u$ of section 4. Let $d_1,\ldots,d_D$ be real slopes, $a$ a reference value, and assume $d_j\ge a-H$ with $H\ge0$. Put $N(t)=\#\{j:d_j<a-t\}$. Integrating the indicator of each deficit gives
$$
\frac1D\sum_j d_j\ge a-\frac1D\sum_j(a-d_j)_+
=a-\int_0^H \frac{N(t)}D\,dt . \tag{II.69}
$$
 For example, slopes $2,3,5$ and $a=4$ give $N(t)=2$ on $0<t<1$, $1$ on $1<t<2$, and $0$ thereafter. The mean deficit is $(2+1)/3=1$. The lower bound $3$ is below the true mean $10/3$ because the largest slope exceeded $4$. This is the layer-cake formula; the form used by the final theorem is in \[19\].

Here is how an integrable count is obtained in \[20\]. If $R$ slopes $y_j$ have mean at least $s$ and all are at most $s+u$, $u>0$, the fraction below $s-t$ is at most $u/(u+t)$. Indeed, with fraction $z$ below, their mean is at most $z(s-t)+(1-z)(s+u)$. Apply the rank bound of section 6.9 after discarding those directions; so $\alpha=u/(u+t)$ in the lemma of section 6.9, which gives the term $4u/(u+t)$ below.

(Passing from the bound on the missing directions to a count of the slopes of the target below a given level uses a slope inequality for the maps induced on quotients, and properties of the filtration of a lattice by slopes. This step is no longer quoted as a whole: it is derived in Part III, §III.11, Proposition M4. There the slope inequality is Lemma M3, which is proved, and the properties of the filtration are a cited fact, (C6) of that section (Stuhler, Grayson; cited from memory), which is not proved in this paper. Proposition M4 takes a rank bound of the form of section 6.9 (the conclusion of Corollary T2 of §III.8) as a hypothesis. The derivation there is not the one of the source, which uses the statements of \[25\].)

In the notation of \[20\], for numbers $s,h,L,u,H,\eta,e$ with $u>0$ and $L,H,\eta,e\ge0$, the hypotheses take the form
$$
d_j\ge s-h-H,\quad
\frac{\#\{j:d_j<s-h-L-t\}}{D}\le 2\eta+\frac{4u}{u+t}+4\sqrt e
\quad(0\le t\le H). \tag{II.70}
$$
 Putting $a=s-h-L$ in (II.69) and integrating gives an error at most $(2\eta+4\sqrt e)H+4u\log(1+H/u)$. In particular it proves the looser bound stated in \[20\] (the chain of the source uses a variant of it, which is a hypothesis in \[7\] and is applied for each translate in \[28\]; see below)
 $$
 \frac1D\sum_j d_j\ge s-h-L-u\big(1+8\log(1+H/u)\big)
 -(4\eta+8\sqrt e)H . \tag{II.71}
 $$
  The trace estimates make $\sqrt e$ exponentially small on the chosen intervals: $e=2e_0$ with $\sqrt{e_0}\le\exp(-x^{\varepsilon/8})$, where $e_0$ is the constant in the bound for the diagonal Gram blocks (Part III, §III.8). For $\eta$ the source has $\eta=5x^{-C_H}+3\sqrt{\alpha_{\rm ram}}$. Here $\alpha_{\rm ram}$ is a bound for the proportion of source directions lost at the level primes (it is not the $\alpha=u/(u+t)$ above), the source takes $\sqrt{\alpha_{\rm ram}}=\exp(-x^{\varepsilon/8})$, and $C_H$ is the exponent in the bound $H\le x^{C_H}b$. For all sufficiently large $x$, $(3+4\sqrt2)\exp(-x^{\varepsilon/8})\,x^{C_H}\le1$. Since $\eta=5x^{-C_H}+3\sqrt{\alpha_{\rm ram}}$ and $e=2e_0$, this gives $(\eta+4\sqrt e)x^{C_H}\le6$, and so $(\eta+4\sqrt e)H\le6b$. So $\eta$ is bounded only by a negative power of $x$, chosen to match $H$. The power of $x$ comes from the number of maps, $\lceil3\mathsf G^2x^{C_H}\rceil$, where $\mathsf G=\exp(C_{\mathsf G}\,m^5f\,x^{\varepsilon})$ is the constant in the quoted bounds for the Gram blocks, with a constant $C_{\mathsf G}>0$ (Part III, §III.8). In the variant the chain uses, the error bracket is $4u\log(1+H/u)+(\eta+4\sqrt e)H$, with $\eta$ and not $2\eta$. It is multiplied by $1/(1-\delta_{\rm p})$, where $\delta_{\rm p}$ is the proportion of the target not spanned by its lattice (exponentially small, quoted). The lower bound also has $-\log|\mathsf W|$ as a separate term, which this factor does not multiply. Here $\mathsf W$ is the set of words and $\log|\mathsf W|\le(k-3)\log2$, which is negligible; the sizes of $H$ and of $E_{\rm cnt}$ are part of the quoted statements and are not derived here. The bound for the spread $u$ and the arithmetic control of $L$ are also needed. This argument uses a mean slope of the target, where the elementary inequality of section 6.8 by itself would only control a maximal slope.
