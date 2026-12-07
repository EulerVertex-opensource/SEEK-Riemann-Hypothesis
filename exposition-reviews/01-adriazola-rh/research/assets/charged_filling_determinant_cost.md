---
type: lemma
title: "The determinant cost for a charged filling"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.2, pp. 58-59"
depends_on: []
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
Let $N$ be the number of target rows and $B$ the number of boxes in columns of height $h<N$. Fix the marked places and the nonnegative integral charges $w_{\tau h r}$ for output row $r$. For each $\tau$ let $t_\tau$ count the unmarked height-one columns, $c_\tau$ the remaining columns of heights $2,\ldots,N-1$, and $b_\tau$ their boxes.
Fix an exponent $e\in I^\circ$, write $Q=p^e$, $\tau'=\tau_e$, and set

$$
K_e(\tau)=\min(t_\tau/Q,t_{\tau'}+c_{\tau'})
+c_\tau/Q+\min(b_\tau/Q,b_{\tau'}).
$$
We construct matrices on the $h$ given directions at $(\tau,h)$ which make the pairing $\sum_a \beta_a^Q\beta'_a$ divisible by $\pi$. A pair of heights $(h,h')$ is exempt precisely if $h=1$ and either $\tau$ is marked or both $h'=1$ and $\tau'$ is marked. For every exempt pair and each $r$ the hypothesis is $w_{\tau 1 r}>0$ or $w_{\tau' h'r}>0$. Charges at heights absent from the diagram can be set to one.

Then there are change matrices $g_{\tau h}$ making every required pairing divisible by $\pi$, with

$$
\sum_{\tau,h<N}\kappa(\tau,h)v(\det g_{\tau h})
\le v(\pi)\sum_{e\ \mathrm{retained}}\sum_\tau K_e(\tau).
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

A coordinate condition on the powered side costs $v(\pi)/Q$, since it can be imposed modulo a $Q$-th root of $\pi$. A coordinate condition on the other side costs $v(\pi)$. Pairing against a fixed first direction on the powered side gives an ordinary linear condition on the other side. For a variable powered side and fixed direction $y'_0$, impose the linear condition
$\sum_a\beta_a(y'_{0,a})^{1/Q}\equiv0\pmod{\pi^{1/Q}}$.
All the roots may be chosen in $\mathcal O$. Raising to the $Q$th power gives the desired pairing congruence modulo $\pi$.

For $h\ne1$ impose on the powered side a pairing condition against the first direction of the other side. This covers $h'=1$ and contributes $c_\tau/Q$.
For $h=1$, choose the cheaper of imposing the single coordinate condition at each unmarked source column and imposing a pairing with the first source direction at each nonexempt partner column. This covers all required pairs with $h=1$ and costs the first minimum. Finally for $h,h'\ne1$ impose all row-coordinate conditions on the cheaper side. These conditions account for the second minimum.

All these conditions can be imposed simultaneously even if a place is its own partner. Each is a linear condition on the row coefficients of a change matrix against an original direction or a fixed coordinate. For a single form, select a row whose value has least valuation, subtract integral multiples of it from the other rows to annul their values, then multiply the selected row by the prescribed modulus. The resulting determinant costs at most the valuation of that modulus. A zero form needs no change. Repeat on the current rows for every condition. Integral combinations preserve each earlier divisibility condition. On a height-one side the new direction is just a multiple of the original one, which verifies the imposed first-direction pairings. Multilinearity counts each change determinant once per column of the relevant height. Restrict to $e\le\lfloor\log_p\max(B,1)\rfloor$ since the order of $\Gamma_e$ is at least $p^e+1$. We have proved *[the display that follows in the source is the one stated above]*
