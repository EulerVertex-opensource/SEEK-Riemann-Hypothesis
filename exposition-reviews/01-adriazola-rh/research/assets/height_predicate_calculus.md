---
type: lemma
title: "Calculus of the signed height predicate"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.1, eq. (11.3), p. 42"
depends_on: []
uses_definitions: [height_predicate]
tags: [part2_determinant, section11_lower_determinant]
---
The predicate $\operatorname{ht}(\cdot)\le C$ is additive under products (including nonnegative integer powers); multiplying by $N_{\eta_\iota}^{s_\iota}$ with rational exponents changes no finite bound for allowed twists. If $\operatorname{ht}(1)\le C$ then $C\ge0$. Consequently, if a nonzero constant $z$ satisfies $\operatorname{ht}(z)\le C$ and $|\sigma z|\le e^{C'}$ for every $\sigma$, then

$$
0\le C+C'. \tag{11.3}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

In particular $\alpha$ and $C$ may be negative. For products multiply
the multipliers and add both kinds of exponents. This proves the
additivity of the upper bounds, including powers with nonnegative
integer exponent. Multiplication by a family of powers
$N_{\eta_\iota}^{s_\iota}$ with rational exponents changes no finite
bound when the twist is allowed: the positive real root is an
$\iota$-adic unit because some integer power is a power of the
prime-to-$\ell$ integer $N_{\eta_\iota}$.

If $\operatorname{ht}(1)\le C$ then $C\ge0$. Indeed the multiplier
$q$ is algebraic: if it were transcendental, a field isomorphism
$\mathbb C\simeq\overline{\mathbb Q}_2$ could send it to a
transcendental element with arbitrarily large $2$-adic norm, contrary
to the uniform bound. To see the extension assertion, both fields
are algebraically closed of cardinality continuum and transcendence
degree continuum over $\mathbb Q$; extend the isomorphism of rational
function fields using transcendence bases and algebraic closures.
The set of elements algebraic over $\mathbb Q$ is countable, whereas
any nonempty $2$-adic ball contains uncountably many elements (already
in a translate of a ball in $\mathbb Q_2$). Thus the prescribed
transcendental elements exist. Set $K=\mathbb Q(q)$, $d_K=[K:\mathbb
Q]$, and $R=N_{K/\mathbb Q}(q)\ne0$. All embeddings of $K$ at a
finite or infinite place extend to identifications or automorphisms.
Consequently

$$
\log|R|\le d_K\alpha,\qquad
\log|R|_\ell\le d_K h_\ell\log\ell.
$$
The ordinary rational product formula, summed over the finite prime
set supporting the numerator and denominator of $R$, yields
$0\le d_K C$. In particular if a nonzero constant $z$ satisfies
$\operatorname{ht}(z)\le C$ and $|\sigma z|\le e^{C'}$
for every $\sigma$, then use multiplier $z$ to bound the height of
$z^{-1}$ by $C'$ and multiply to obtain *[the display that follows in the source is the one stated above]*
