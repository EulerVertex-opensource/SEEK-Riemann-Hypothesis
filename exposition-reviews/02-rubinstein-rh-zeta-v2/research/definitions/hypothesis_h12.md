---
type: definition
title: "Definition (Hypothesis (H12) (supply on windows))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11 §7, Hypothesis (H12), p. 212–214"
depends_on: [mean_inequality_objects, hypothesis_h0, hypothesis_h1, hypothesis_h2, hypothesis_h3, hypothesis_h4, hypothesis_h5, hypothesis_h6, hypothesis_h7, hypothesis_h8, hypothesis_h9, hypothesis_h10, hypothesis_h11, auxiliary_prime_pair]
tags: [part-iii, assembly, hypothesis, quoted]
---

# Definition (Hypothesis (H12) (supply on windows))

One of the numbered Hypotheses to which §III.11 reduces (M) and the Riemann hypothesis; not proved in the paper (its status is given in the table of §III.11 §1 and in the text after it). Transcribed from the source:

*There are real numbers $C_{\rm abs}\ge0$, $e_L\ge0$ and $\varepsilon_1$ with $0<\varepsilon_1\le\frac1{52}$, and for every $\varepsilon$ with $0<\varepsilon<\varepsilon_1$ there are real numbers $K\ge0$, $C_H\ge0$, $e_K\ge0$ and $J\ge1$, such that the following holds. For every real number $y$ there is a real number $Z\ge y$ such that for every real $x$ with $Z\le x\le Z^{3/2}$ there exist*

1.  *a real number $Y$ with $x^{1/J}\le Y\le x$;*

2.  *primes $q$ and $d$ that have the properties (a), (b), (c) and (e) of Theorem III.1.1 for $M=1$, for this $\varepsilon$ and for this $Y$, and the property (d) of that theorem for $M=1$ at all $y'$ with $Y\le y'\le x$: for $\chi=\chi_q$, $\chi_d$ and $\chi_q\chi_d$,*
    $$
    |G_\chi(y')|\le y'^{\,1/2+\varepsilon/2}\qquad\text{and}\qquad\Big|\frac{L'}{L}(1,\chi)\Big|\le4\log y'
    \qquad(Y\le y'\le x); \tag{III.362}
    $$

3.  *data of the construction of §III.10 for this $\varepsilon$, this $x$ and these $q$, $d$: an integer $n=2^e$ with $e\ge2$ and $x^{2+8\varepsilon}\le n\le2x^{2+8\varepsilon}$; the field $E$ and the group $H$ of order $n$ formed with $q$, $d$ and $n$ III.10, §1)]{.upright}; and for every translate $u\in H$ the objects listed at the start of §4. The numbers $b$, $m$, $k$, the sets $T$ and $T_2$, and the orders $a_t$ are the same for all $u$; the set $T_2$ is regarded as a set of columns, that is, as a subset of $H$;*

4.  *such that (H0)--(H11) hold for every $u\in H$, with these $C_{\rm abs}$, $e_L$, $C_H$, $e_K$ and with constants $c_1,\dots,c_7\le K$;*

5.  *and such that $b=\exp(x^{\varepsilon})$; $a_t>0$ and $|a_t/b-x|\le1$ for $t\in T$; $m\ge x^{1/2-\varepsilon}$ and $k\le n^2x^{1/2-\varepsilon}$; and, for every $u\in H$ and every lift $j$, $b\le w_{u,j}(1,s)\le b\,(1+1/(nx^2))$ for $s\in uT_2$, and $a_t/w_{u,j}(v,s)\ge\frac13\exp(x^{\varepsilon/3})$ for every other cell $(v,s)$ and every $t\in T$.*


*How to read the quantifiers.* The numbers $C_{\rm abs}$, $e_L$, $\varepsilon_1$ come first and depend on nothing. The numbers $K$, $C_H$, $e_K$, $J$ may depend on $\varepsilon$. None of these depends on $x$, on the translate or on the word. The interval $[Z,Z^{3/2}]$ depends on $\varepsilon$ and $y$. Everything in (a)--(e) may depend on $x$: the scale $Y$, the primes, $n$, the field and all the data. The Hypothesis does not say that two points $x$ of one interval have the same primes. It does not say that $Y$ is the left end $Z$ of the interval.

*What "data" means.* In (c), "data" means the objects listed at the start of §4, with the types stated there, together with the sets $T,T_2\subset H$, the numbers $b$, $m$, $k$, $a_t$ ($t\in T$) and the weights $w_{u,j}$ on the $2n$ cells. Corollary M11 uses no property of them beyond (H0)--(H11) and (e). In the source they are the objects of §III.10, whose existence is Hypotheses O12, O19--O21, O23--O25 there; so (H12) contains those hypotheses for the scales of its intervals, to the extent that the dictionary of §III.10, §7 is correct.

*What each clause is for.* Clauses (c) and (d) are the hypotheses of Corollary M9 at the scale $x$; they give (M) at $x$. Clause (d) is for every $u\in H$; so the translates over which (M) takes its mean form the whole group $H$, which contains $T_2$. Clause (b) gives Estimate B at $x$ (take $y'=x$ in (d) of Theorem III.1.1), and it gives the hypotheses of Theorem III.2.1, hence Estimate C at $x$. Clause (a) ties the sizes of $q$ and $d$ to $x$. The proof of Corollary M11 uses only $1\le Y\le x$ from it; the lower bound $x^{1/J}\le Y$, and with it $J$, is what makes clause (b) available from Theorem III.1.1 (Status, (1)), and is not used in the proof. Likewise the lower bounds in (a), (b) of Theorem III.1.1, the small primes in (c) and the height of the region in (e) are not used there. Clause (e) lists the conditions under which Part II, §4--5 pass from (M) to Estimate A: the shape of the weights (Part II, §4.2), and the two inequalities that make the four errors of (M) at most $x^{1/2+\varepsilon}$.

*Status.* Assumed here, from the Lean development; §9, Remark (7) gives the statements of the source to which it corresponds. Three remarks say how much of it the paper supplies.

(1) *The pair.* Theorem III.1.1, proved in §III.1 from four cited theorems, gives for $M=1$, $A=J$ and every large $Y$ a pair $q$, $d$ with the properties (a)--(e) there. Such a pair has the properties of clause (b) for every $x$ with $Y\le x\le Y^J$, because then $[Y,x]\subset[Y,Y^J]$. And $Y\le x\le Y^J$ is clause (a). So the paper proves that pairs as in (b) exist, for every large scale $Y$ and every $x$ in $[Y,Y^J]$. §III.2 proves that Estimate C holds for such a pair (Theorem III.2.1; this is used in the proof of Corollary M11 and is not part of the Hypothesis).

(2) *What is not supplied.* First, that the construction can be carried out at $x$ with such a pair: that the primes $q$, $d$ of the data at $x$ are a pair as in (b). Hypothesis O23 asserts data at its admissible scales and says of their primes what (a)--(c) of Theorem III.1.1 say, at a scale $Y$ with $x^{1/J}\le Y\le x$; it does not say (d) or (e). The construction also asks more of the primes than Theorem III.1.1 gives, for instance $q,d>4t_0r+1$ (table of O23). Second, that these data satisfy (H0)--(H11); the table of §1 says what is known for each. Third, the uniformity: that $K$, $C_H$, $e_K$, $C_{\rm abs}$, $e_L$ do not depend on $x$, and that the scales $x$ at which all this holds fill intervals $[Z,Z^{3/2}]$ with $Z$ arbitrarily large. O23 speaks of an unbounded set of admissible scales and does not say that it contains intervals.


(3) *Clause (e) is not a new assumption on data as in Hypothesis O23.* It follows from the conditions of the table of O23 for $x$ large in terms of $\varepsilon$. Indeed $b=\exp(x^\varepsilon)$ is in the table. From $a\le a_t\le a(1+1/(kx^{13}))$ and $a=xb$ we get $0\le a_t/b-x\le1$. From $m\ge\sqrt{x\delta_1}=x^{1/2-\varepsilon/16}$ we get $m\ge x^{1/2-\varepsilon}$. From $k\le2x^{9/2+10\varepsilon}$ and $n\ge x^{2+8\varepsilon}$ we get $k\le n^2x^{1/2-\varepsilon}$ as soon as $x^{5\varepsilon}\ge2$. A thick cell has $b\le w\le b+\eta+1$ with $6f(x+1)(\eta+1)\le b/x$ and $f=2n$, so $\eta+1\le b/(nx^2)$. A top cell has $w\le b_t+b'/x+\eta\le3b'$ and a thin cell has $w\le w''+\eta\le b'$, for large $x$; and $a_t/(3b')\ge a/(3b')=\frac13X'=\frac13\exp(x^{\varepsilon/3})$.
