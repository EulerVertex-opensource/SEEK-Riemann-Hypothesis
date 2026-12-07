---
type: theorem
title: "Theorem III.3.1 (the set T_2, after Behrend)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.3, Theorem III.3.1, pp. 69–70"
tags: [part-iii, columns, combinatorics]
---

# Theorem III.3.1 (the set T_2, after Behrend)

Let $0<\varepsilon<\frac1{52}$, $x$ large, $x^{2+8\varepsilon}\le n\le2x^{2+8\varepsilon}$, and let $L\ge2$ be an integer with $L\le C_L\log x$. For $x$ large in terms of $\varepsilon$ and $C_L$ there is a set $T_2$ of positive integers with:

(a) $4Ls<n$ for every $s\in T_2$, and $|T_2|\ge x^{-\varepsilon}n$.

(b) *No relation.* If $s_1,s_2,s_3\in T_2$ are distinct and $i,j$ are integers with $0<|i|,|j|\le L$, $i\ne j$, then $j(s_2-s_1)\ne i(s_3-s_1)$.

(c) Let $u_0,t,h\in\mathbb Z/n\mathbb Z$. If the additive order of $h$ exceeds $4L$, then among any $L$ consecutive terms $t+ih$ at most two lie in $u_0+T_2$. If the order of $h$ is at most $4L$, at most one element of the progression lies in $u_0+T_2$.

## Proof

Transcribed from the source:

*Proof.* *A sphere.* Let $S,D\ge2$ be integers. The $D^S$ vectors $v\in\{0,\dots,D-1\}^S$ have $|v|^2<SD^2$, so some sphere $|v|^2=k$ contains at least $D^{S-2}/S$ of them. Call this set $\Sigma$. Three points of a sphere are never collinear. More precisely: *if $v_1,v_2,v_3\in\Sigma$ and $j(v_2-v_1)=i(v_3-v_1)$ with $i,j\ne0$, $i\ne j$, then $v_2=v_1$.* Indeed put $b=v_2-v_1$, $c=v_3-v_1$. Since $|v_1+b|^2=|v_1|^2$ we have $2v_1\cdot b+|b|^2=0$, and likewise for $c$. Substitute $b=\frac ijc$ in the first relation and multiply by $j^2/i$: this gives $2j\,v_1\cdot c+i|c|^2=0$. Subtract $j$ times the second relation: $(i-j)|c|^2=0$. So $c=0$ and then $b=0$.

*Base $B=4LD$.* Map $v\mapsto s(v)=\sum_mv_mB^m$, and let $T$ be the image of $\Sigma$. Suppose $j(s(v_2)-s(v_1))=i(s(v_3)-s(v_1))$ with $i,j$ as in (b). The digits $c_m=j(v_{2,m}-v_{1,m})-i(v_{3,m}-v_{1,m})$ satisfy $|c_m|\le2L(D-1)<B$ and $\sum_mc_mB^m=0$; hence every $c_m=0$ (look at the lowest nonzero digit modulo $B$). By the statement about the sphere, $v_2=v_1$. This is (b) for $T$.

*Parameters.* Put $u=\sqrt{\log n\,\log L}$, $S=\lfloor u/\log L\rfloor$, $a=(\log n-\log L-3)/S$ and $D=\lfloor e^a/(4L)\rfloor$. For large $x$ one has $S\ge32$, $a\ge7+\log L$, hence $D\ge e^a/(8L)\ge2$, and $a\le2u$. Then $B^S\le e^{Sa}<n/(4L)$, so $4Ls<n$ on $T$, and
$$
|T|\ge\frac{D^{S-2}}S\ge\frac nL\exp\big(-32\sqrt{\log n\,\log L}\big). \tag{III.30}
$$
 Since $\log L\le\log\log x+O(1)$, the right side exceeds $4x^{-\varepsilon}n$ for large $x$. Remove $0$ from $T$ to get $T_2$. This proves (a) and (b).

*Property (c).* Let the order of $h$ exceed $4L$, and suppose $t+ah$, $t+bh$, $t+ch$ lie in $u_0+T_2$ with $a<b<c<a+L$: they equal $u_0+s_a$, $u_0+s_b$, $u_0+s_c$. The $s$'s are distinct because $(b-a)h$, $(c-a)h$, $(c-b)h\ne0$. Eliminating $h$,
$$
X=(c-a)(s_b-s_a)-(b-a)(s_c-s_a)\equiv0\bmod n . \tag{III.31}
$$
 But $|X|<n$, because $4Ls<n$ for each $s$. So $X=0$, against (b). If the order $m$ of $h$ is at most $4L$ and two points of the progression are $u_0+s_1$, $u_0+s_2$, then $n\mid m(s_1-s_2)$ and $|m(s_1-s_2)|<n$, so $s_1=s_2$. 
