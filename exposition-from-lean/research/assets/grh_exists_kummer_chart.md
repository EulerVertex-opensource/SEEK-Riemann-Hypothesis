---
type: lemma
title: "Existence of a Kummer chart for a group with open Galois image"
status: draft
source:
  kind: note
depends_on: [grh_is_local_galois_of_finite, grh_exists_chart_of_pow_mul_eq_neg, grh_frobenius_spec, grh_period_ring_actions, lib_witt_vectors_finite_field, lib_witt_vectors_char_p_components, lib_infinite_galois_theory, lib_teichmuller_multiplicative]
uses_definitions: [lib_fontaine_theta, grh_over_gp, grh_kummer_chart, grh_kummer_chart_is_unramified, grh_is_local_galois, grh_eps_tilt, grh_chart_e, grh_different_exp, grh_fixes_theta_z, grh_fixes_lambda, grh_inertia_group, grh_int_qp_bar, grh_is_frob_2, lib_tilt_oc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.exists_kummer_chart"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "173-211"
  statement_hash: "9d42f45e8564"
  proof_hash: "06feec2ae9bb"
---

## Statement

Let $`p`$ be a prime and let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, that is, a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ whose image $`H`$ is open. Let $`\mathcal O_{\overline{\mathbb Q}_p}`$ be the valuation ring of $`\overline{\mathbb Q}_p`$ and $`I_p=I_{\mathcal O_{\overline{\mathbb Q}_p}}`$ its inertia subgroup in $`G_p`$. Then there exists a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`(\Gamma,j)`$ with the following properties.

1. For every $`g\in\Gamma`$, $`j(g)`$ [fixes the image of the coefficient ring](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise and fixes $`\theta(z)`$.
2. The chart parameters satisfy $`ef=[G_p:H]`$.
3. If $`I_p\subseteq H`$, then $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md): $`E=z+p`$ in the chart ring $`S`$, $`e=1`$, and the chart's [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$ is zero.
4. There exists $`\varphi\in H`$ that stabilizes $`\mathcal O_{\overline{\mathbb Q}_p}`$ and satisfies $`\varphi(x)\equiv x^{p^f}\pmod{\mathfrak m_{\overline{\mathbb Q}_p}}`$ for every $`x\in\mathcal O_{\overline{\mathbb Q}_p}`$, where $`\mathfrak m_{\overline{\mathbb Q}_p}`$ is its maximal ideal; that is, $`\varphi`$ is a $`p^f`$-Frobenius at $`\mathcal O_{\overline{\mathbb Q}_p}`$.

Here $`\mathcal O_C`$ is the ring of integers of $`\mathbb C_p`$, $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$, and $`A_{\inf}=W(\mathcal O^\flat)`$. The map $`\theta\colon A_{\inf}\to\mathcal O_C`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) is Fontaine's map, with $`\theta([x])=x^\sharp`$ for the Teichmüller lift $`[x]`$. A chart consists of a positive integer $`f`$, a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, a unit $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$, an element $`\varpi^\flat\in\mathcal O^\flat`$, and an integer $`e\in\mathbb N`$. The field $`\mathbb F_{p^f}`$ in $`W(\mathbb F_{p^f})`$ is the subfield of $`\mathcal O^\flat`$ cut out by $`a^{p^f}=a`$. The element $`z=\alpha(X)=[\varpi^\flat]`$ is a nonunit, and the [chart element](../definitions/grh_chart_e.md) $`E=\alpha(X^e A(X)+p)`$ differs from $`\xi`$ by a unit in $`A_{\inf}`$. Here $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ for the chosen compatible system of $`p`$-power roots of unity $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\ldots)`$ [↗](../definitions/grh_eps_tilt.md). The chart ring $`S`$ is the image of $`\alpha`$. The exponent $`\delta_k`$ is defined to be $`0`$ when $`e=1`$ and $`v_p(e)+1`$ otherwise, where $`v_p(e)`$ is the exponent of $`p`$ in $`e`$, with $`v_p(0)=0`$.

A Kummer chart also specifies a subgroup $`\Gamma'\subseteq\Gamma`$ whose index is coprime to $`p`$ and which contains $`j^{-1}(U)`$ for some neighborhood $`U`$ of $`1`$ in $`G_p`$. Its image $`j(\Gamma')`$ is the subgroup of $`G_p`$ fixing both the image of $`W(\mathbb F_{p^f})`$ pointwise and $`\theta(z)`$. For every $`\ell\in\mathbb N`$ there is some $`g\in\Gamma'`$ with $`j(g)\cdot z=[\varepsilon]^\ell z`$ in $`A_{\inf}`$.

## Proof

Put $`K=\overline{\mathbb Q}_p^{\,H}`$ and $`R=\mathcal O_{\overline{\mathbb Q}_p}\cap K`$. The open subgroup $`H`$ is closed, and its fixed field $`K`$ is finite over $`\mathbb Q_p`$. Apply [the local Galois structure on finite extensions in a local Galois tower](grh_is_local_galois_of_finite.md) to $`H`$, using the local Galois structure of $`G_p`$ over $`\mathbb Q_p`$ and the residue field cardinality of the valuation ring of $`\mathbb Q_p`$. It gives the local Galois structure for $`H`$ over $`K`$, in particular the discrete valuation ring $`R`$, and natural numbers $`e,f`$ satisfying

```math
ef=[G_p:H],\qquad |R/\mathfrak m_R|=p^f,\qquad
\mathrm{ord}_K=e\,\mathrm{ord}_{\mathbb Q_p}.
```

The same result gives $`e=1`$ if $`I_p\subseteq H`$. Since the residue field of $`R`$ has at least two elements, $`f>0`$. Write $`q=p^f`$. By [the existence of an arithmetic Frobenius and density modulo inertia](grh_frobenius_spec.md) there is an element $`\varphi\in H`$ acting as the $`q`$-power map on the residue field of $`\mathcal O_{\overline{\mathbb Q}_p}`$. The same result says that the elements $`\varphi^n\tau`$, with $`n\in\mathbb N`$ and $`\tau`$ in the inertia subgroup for the action of $`H`$ on $`\mathcal O_{\overline{\mathbb Q}_p}`$, are dense in $`H`$.

Choose an irreducible element $`\pi`$ of $`R`$. By the equivalence of uniformisers and irreducible elements it is a uniformizer of $`K`$, so $`\mathrm{ord}_K(\pi)=1`$. The scaling formula therefore gives $`e\mathrm{ord}_{\mathbb Q_p}(\pi)=1`$, so $`e>0`$. Since $`p`$ is a uniformizer of $`\mathbb Q_p`$, the comparison of valuations of powers with the normalized order gives equality of the valuation of $`\pi^e`$ and that of $`p`$ in $`\overline{\mathbb Q}_p`$. Thus $`v=-p/\pi^e`$ has valuation one in the multiplicative convention, so $`v\in R^\times`$ and $`\pi^e v=-p`$. If $`e=1`$, replace $`\pi`$ by the uniformizer $`\pi v`$ and take $`v=1`$. We henceforth use this normalized pair.

Every element of $`H`$ fixes the image of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise. To see this, fix $`\zeta\in\overline{\mathbb Q}_p`$ with $`\zeta^{q-1}=1`$. Each $`\varphi^n\tau`$ in the dense family acts as the $`q^n`$-power map on the residue field, since $`\tau`$ acts trivially there. As $`p`$ is coprime to $`q-1`$, the action of a Frobenius by the $`q`$-th power on prime-to-$`p`$ roots of unity shows that $`\varphi^n\tau`$ sends $`\zeta`$ to $`\zeta^{q^n}`$. Because $`q^n\equiv1\pmod{q-1}`$, this equals $`\zeta`$. The stabilizer of $`\zeta`$ is closed by the closedness of orbit preimages under a profinite Galois action, so it contains all of $`H`$. To pass from fixing these roots of unity to fixing the image of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise, let $`\iota\colon W(\mathbb F_{p^f})\to A_{\inf}`$ be the coefficient homomorphism induced coordinatewise by the inclusion $`\mathbb F_{p^f}=\{a\in\mathcal O^\flat:a^q=a\}\hookrightarrow\mathcal O^\flat`$ via Witt-vector functoriality; it is injective because $`\mathbb F_{p^f}\hookrightarrow\mathcal O^\flat`$ is injective. Since $`\mathbb F_{p^f}`$ is finite and $`W(\mathbb F_{p^f})`$ is $`p`$-adically complete and separated with $`W(\mathbb F_{p^f})/pW(\mathbb F_{p^f})\cong\mathbb F_{p^f}`$ spanned over $`\mathbb Z_p`$ by the Teichmüller lifts $`[a]`$ ($`a\in\mathbb F_{p^f}`$), the $`\mathbb Z_p`$-linear map $`\mathbb Z_p^{\mathbb F_{p^f}}\to W(\mathbb F_{p^f})`$ sending the $`a`$-th basis vector to $`[a]`$ is surjective modulo $`p`$ and hence surjective (by successive $`p`$-adic approximation, as $`\mathbb Z_p^{\mathbb F_{p^f}}`$ is $`p`$-adically complete and $`W(\mathbb F_{p^f})`$ is $`p`$-adically separated); thus $`W(\mathbb F_{p^f})`$ is a finite $`\mathbb Z_p`$-module, so every element of $`W(\mathbb F_{p^f})`$ is integral over $`\mathbb Z_p`$. Because $`\mathcal O_C`$ is $`p`$-adically separated and every $`u\in\mathbb Z_p`$ is congruent to an integer modulo $`p^n\mathbb Z_p`$ for all $`n\ge 1`$, the ring homomorphism $`\theta\circ\iota\colon W(\mathbb F_{p^f})\to\mathcal O_C`$ is a $`\mathbb Z_p`$-algebra homomorphism. Viewing its values in $`\mathbb C_p`$, every $`\theta(\iota(c))`$ is integral over $`\mathbb Z_p`$ and therefore lies in the algebraically closed subfield $`\overline{\mathbb Q}_p\subseteq\mathbb C_p`$. Consequently, $`\theta\circ\iota`$ factors uniquely through a $`\mathbb Z_p`$-algebra homomorphism $`\psi\colon W(\mathbb F_{p^f})\to\overline{\mathbb Q}_p`$ satisfying $`\psi(c)=\theta(\iota(c))`$ in $`\mathbb C_p`$ for all $`c\in W(\mathbb F_{p^f})`$. Moreover, $`\psi`$ is injective: since $`\mathbb F_{p^f}`$ is a field, $`W(\mathbb F_{p^f})`$ is an integral domain integral over $`\mathbb Z_p`$; if $`x\in\ker\psi`$ were nonzero, it would satisfy a monic polynomial over $`\mathbb Z_p`$ of minimal degree, whose constant term $`a_0\in\mathbb Z_p`$ has nonzero image in $`W(\mathbb F_{p^f})`$ (otherwise factoring out $`x`$ in the domain $`W(\mathbb F_{p^f})`$ would lower the degree), hence $`a_0\ne 0`$, whereas applying the $`\mathbb Z_p`$-algebra map $`\psi`$ gives $`a_0=0`$ in $`\overline{\mathbb Q}_p`$, contradicting the injectivity of $`\mathbb Z_p\hookrightarrow\overline{\mathbb Q}_p`$.

Next, we compare Galois fixation in $`A_{\inf}`$ and in $`\overline{\mathbb Q}_p`$. The monoid $`\mathbb N\times G_p`$ acts by ring endomorphisms on $`\mathcal O^\flat`$ (via $`g\in G_p`$ followed by Frobenius iterates) and on $`A_{\inf}=W(\mathcal O^\flat)`$ by Witt-vector functoriality, so restricting along $`g\mapsto(0,g)`$ induces the $`G_p`$-action by ring endomorphisms on both rings by [part 7 of the period-ring actions](grh_period_ring_actions.md). For any $`g\in G_p`$ and $`a\in\mathbb F_{p^f}`$, we have $`(g\cdot a)^q=g\cdot(a^q)=g\cdot a`$, so $`g\cdot a\in\mathbb F_{p^f}`$. Hence, for any $`c\in W(\mathbb F_{p^f})`$ with Witt coordinates $`(c_n)_{n\ge 0}`$, the vector $`b\in W(\mathbb F_{p^f})`$ with coordinates $`(g\cdot c_n)_{n\ge 0}`$ satisfies $`g\cdot\iota(c)=\iota(b)`$. Using the injectivity of $`\iota`$, $`\psi`$, and $`\overline{\mathbb Q}_p\hookrightarrow\mathbb C_p`$, together with the $`G_p`$-equivariance of [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) and the fact that the $`G_p`$-action on $`\mathbb C_p`$ extends that on $`\overline{\mathbb Q}_p`$, we obtain for every $`g\in G_p`$ and $`c\in W(\mathbb F_{p^f})`$:

```math
g\cdot\iota(c)=\iota(c)
\iff \iota(b)=\iota(c)
\iff b=c
\iff \psi(b)=\psi(c)
\iff \theta(\iota(b))=\theta(\iota(c))
\iff g\cdot\theta(\iota(c))=\theta(\iota(c))
\iff g(\psi(c))=\psi(c).
```

Now fix $`g\in H`$ and $`c\in W(\mathbb F_{p^f})`$. For each Witt coordinate $`a=c_n\in\mathbb F_{p^f}`$, we have $`a^q=a`$, so multiplicativity of the Teichmüller lift gives $`[a]^q=[a]`$ in $`W(\mathbb F_{p^f})`$, and hence $`\psi([a])^q=\psi([a])`$ in $`\overline{\mathbb Q}_p`$. Since $`q=p^f\ge 2`$, either $`\psi([a])=0`$ or $`\psi([a])^{q-1}=1`$; in either case $`g(\psi([a]))=\psi([a])`$, because $`g\in H`$ fixes every $`(q-1)`$-st root of unity in $`\overline{\mathbb Q}_p`$. By the fixedness equivalence above, $`g\cdot\iota([a])=\iota([a])`$ in $`A_{\inf}`$. Comparing the $`0`$-th Witt coordinates of both sides gives $`g\cdot a=a`$ in $`\mathcal O^\flat`$. Since this holds for every Witt coordinate $`c_n`$ of $`c`$, Witt-vector extensionality gives $`g\cdot\iota(c)=\iota(c)`$. Therefore every $`g\in H`$ fixes the image of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise.

Let $`\kappa\colon R\hookrightarrow\mathcal O_C`$ be the inclusion obtained from $`K\subseteq\overline{\mathbb Q}_p\subseteq\mathbb C_p`$, and put $`\varpi=\kappa(\pi)`$. By [the existence of a chart from a factorization](grh_exists_chart_of_pow_mul_eq_neg.md) of $`-p`$, the equation $`\varpi^e\kappa(v)=-p`$ gives a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon P=W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$ with $`\theta(\alpha(X))=\varpi`$. The same result constructs a chart with this map and these parameters as soon as we supply a unit $`A(X)\in P^\times`$ with $`\theta(\alpha(A(X)))=\kappa(v)`$. Write $`F=\theta\circ\alpha`$.

First we show that each $`\kappa(x)`$ for $`x\in R`$ lies in the image of $`F`$. For $`a\in\mathbb F_q`$, the comparison above identifies $`\psi([a])`$ in $`\mathbb C_p`$ with $`\theta(\iota([a]))=a^\sharp`$. This is zero for $`a=0`$ and a $`(q-1)`$-st root of unity for $`a\ne0`$. The fixed-root argument puts each of these integral elements in $`R`$. For $`c=\sum_{j\ge0}p^j[a_j]\in W(\mathbb F_q)`$, [Fontaine's formula](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) gives $`\psi(c)=\theta(\iota(c))=\sum_{j\ge0}p^j a_j^\sharp`$ in $`\mathbb C_p`$. The partial sums lie in $`R`$ and are Cauchy there, so their limit belongs to $`R`$, the closed valuation ring of the complete field $`K`$.

Reduce $`\psi\colon W(\mathbb F_q)\to R`$ modulo $`\mathfrak m_R`$. For $`a\ne b`$ in $`\mathbb F_q`$, the first Witt coordinate of $`[a]-[b]`$ is $`a-b\ne0`$, so $`[a]-[b]`$ is a unit because reduction in the [Witt ring of the finite field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md) is the [first Witt coordinate](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md). Its image in $`R/\mathfrak m_R`$ is therefore nonzero. The $`q`$ elements $`\psi([a])`$ thus have distinct residues, and $`|R/\mathfrak m_R|=q`$, so for each $`x\in R`$ one of them has the same residue as $`x`$. Since $`\mathfrak m_R=\pi R`$, there is a $`y\in R`$ such that

```math
\kappa(x)=F([a])+\varpi\kappa(y),
```

where $`[a]`$ is viewed as a constant series.

Start with $`x_0=x`$ and recursively choose $`a_j\in\mathbb F_q`$ and $`x_{j+1}\in R`$ with $`x_j=\psi([a_j])+\pi x_{j+1}`$. Put $`B=\sum_{j\ge0}[a_j]X^j\in P`$. For each $`n`$, the tail after the first $`n`$ terms is $`X^n B_n`$, where $`B_n=\sum_{r\ge0}[a_{n+r}]X^r`$. Iterating the recurrence for $`n`$ steps and subtracting the image under $`F`$ of this decomposition of $`B`$ gives

```math
\kappa(x)-F(B)=\varpi^n\bigl(\kappa(x_n)-F(B_n)\bigr).
```

Indeed, the first $`n`$ terms agree because $`F([a_j])=\kappa(\psi([a_j]))`$ and $`F(X)=\varpi`$. Since $`\varpi^e\kappa(v)=-p`$ with $`\kappa(v)`$ a unit, taking $`n=em`$ puts the difference in $`p^m\mathcal O_C`$ for every $`m`$. By $`p`$-adic separatedness it vanishes. Thus for each $`x\in R`$ we may take $`V(x)=B`$, with $`F(V(x))=\kappa(x)`$.

Set $`A_0=V(v)-V(1)+1`$. Then $`F(A_0)=\kappa(v)`$ and $`F(A_0V(v^{-1}))=1`$. Consequently $`1-A_0V(v^{-1})`$ maps to zero and is a nonunit in $`P`$, since a ring homomorphism to the nonzero ring $`\mathcal O_C`$ sends units to units. The ring $`P`$ is local. The Witt coefficient ring of the finite field is local, with units characterized by a nonzero first Witt coordinate, and a formal power series is a unit exactly when its constant term is a unit. Thus $`A_0V(v^{-1})`$ is a unit, so $`A_0`$ is a unit. Use this unit as $`A(X)`$ in the existence of a chart from a factorization of $`-p`$. We obtain a chart $`c`$ with the chosen $`f`$, $`e`$, and $`\alpha`$, and with $`z=[\varpi^\flat]`$ and $`(\varpi^\flat)^\sharp=\varpi`$. When $`e=1`$ our normalization gives $`v=1`$, so $`A_0=1`$ and $`E=z+p`$.

Take $`\Gamma'=\Gamma`$. Its index is $`1`$, and the neighborhood condition is automatic. Every element of $`H`$ fixes the coefficient ring pointwise and fixes $`\theta(z)=\kappa(\pi)`$ because $`\pi\in K`$. Conversely, suppose $`\sigma\in G_p`$ fixes the image of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise and fixes $`\theta(z)=\varpi`$. We show that $`\sigma`$ fixes $`\theta(S)`$ pointwise. Let $`s=\alpha(B)\in S`$ with $`B=\sum_{k=0}^\infty b_k X^k\in P`$, so that $`\theta(s)=F(B)`$. For each $`n\in\mathbb N`$, write $`B=B_n+X^n Q_n`$, where $`B_n=\sum_{k=0}^{n-1} b_k X^k`$ and $`Q_n=\sum_{k=0}^\infty b_{n+k} X^k\in P`$. Since $`F=\theta\circ\alpha`$ is a ring homomorphism sending $`b_k`$ to $`\theta(\iota(b_k))`$ and $`X`$ to $`\varpi`$, we have $`F(B)=\sum_{k=0}^{n-1}\theta(\iota(b_k))\varpi^k+\varpi^n F(Q_n)`$. Because $`\sigma`$ acts on $`\mathcal O_C`$ by ring endomorphisms, fixes $`\varpi`$, and fixes each $`\theta(\iota(b_k))`$ by $`G_p`$-equivariance of $`\theta`$ and pointwise fixation of $`\iota(W(\mathbb F_{p^f}))`$, it fixes $`F(B_n)`$ and satisfies $`\sigma\cdot(\varpi^n F(Q_n))=\varpi^n(\sigma\cdot F(Q_n))\in\varpi^n\mathcal O_C`$. Hence $`\sigma\cdot\theta(s)-\theta(s)=\varpi^n(\sigma\cdot F(Q_n)-F(Q_n))\in\varpi^n\mathcal O_C`$ for every $`n\in\mathbb N`$. By the $`\varpi`$-adic separatedness of $`\mathcal O_C`$ already proved above (from $`\varpi^e\kappa(v)=-p`$ with $`\kappa(v)\in\mathcal O_C^\times`$ and $`p`$-adic separatedness), it follows that $`\sigma\cdot\theta(s)=\theta(s)`$. Thus $`\sigma`$ fixes $`\theta(S)`$ pointwise. Every $`\kappa(x)`$ for $`x\in R`$ is in $`\theta(S)`$ by the image calculation for $`F`$. The action on $`\mathbb C_p`$ extends the action on $`\overline{\mathbb Q}_p`$, so $`\sigma`$ fixes $`R`$. Every nonzero element of $`K`$ or its inverse belongs to $`R`$, and therefore $`\sigma`$ fixes $`K`$ pointwise. By the description of the fixing subgroup of the fixed field of a closed subgroup for $`H`$, this implies $`\sigma\in H`$. This verifies the chart condition for the restricted homomorphism on $`\Gamma'`$.

Finally, fix $`\ell\in\mathbb N`$ and put $`u=\varpi^\flat`$ and $`w=\varepsilon^\ell u`$. Since $`\varepsilon^\sharp=1`$, both have sharp equal to $`\varpi`$. In the [description of the tilt by compatible roots](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), their $`n`$-th entries are $`s_n=(u^{1/p^n})^\sharp`$ and $`t_n=(w^{1/p^n})^\sharp`$. Both solve $`T^{p^n}=\pi`$ in $`\mathbb C_p`$, identifying $`\pi`$ with $`\varpi`$ under the embedding. This polynomial splits over $`\overline{\mathbb Q}_p`$, so both entries belong to $`\overline{\mathbb Q}_p`$.

Let $`I`$ be the inertia subgroup of $`H`$. For fixed $`n`$, put $`N=p^n`$ and let $`d`$ be the size of the $`I`$-orbit of $`s_n`$. The orbit is contained in the roots of $`T^N-\pi`$, so $`1\le d\le N`$. Its product $`b`$ is fixed by $`I`$ and satisfies $`b^N=\pi^d`$. The stabilizer of $`b`$ in $`H`$ is open because $`b`$ is algebraic. Its fixed field $`L`$ is therefore finite over $`K`$ and contains $`b`$ by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). Since the stabilizer contains $`I`$, the [finite-extension formula for normalized orders](grh_is_local_galois_of_finite.md) gives ramification index one for $`L/K`$. Thus $`\mathrm{ord}_K(b)=\mathrm{ord}_L(b)\in\mathbb Z`$, as $`b\in L^\times`$. Taking orders in $`b^N=\pi^d`$ gives $`N\mathrm{ord}_K(b)=d`$, so $`d=N`$. The orbit exhausts the roots and in particular contains $`t_n`$.

It follows that $`C_n=\{h\in H:h(s_n)=t_n\}`$ is nonempty. It is a coset of the open stabilizer of $`s_n`$ in $`H`$, hence closed. The relations $`s_{n+1}^p=s_n`$ and $`t_{n+1}^p=t_n`$ give $`C_{n+1}\subseteq C_n`$. Compactness of $`H`$ gives an $`h`$ in every $`C_n`$. Reducing $`h(s_n)=t_n`$ modulo $`p`$ at each $`n`$ gives $`h\cdot u=w`$ coordinatewise in the tilt. By [functoriality of Teichmüller representatives](../library/serre_local_fields/assets/lib_teichmuller_multiplicative.md), this $`h`$ satisfies

```math
h\cdot z=[\varepsilon^\ell\varpi^\flat]=[\varepsilon]^\ell z,
```

using multiplicativity of the Teichmüller lift. Choose a preimage of $`h`$ in $`\Gamma'=\Gamma`$. This proves the required existence for every $`\ell`$ and completes the Kummer chart. Its index formula is the one obtained from the local extension. If $`I_p\subseteq H`$, we have $`e=1`$ and $`E=z+p`$ as above, and then $`\delta_k=0`$ by definition. The chosen $`\varphi\in H`$ has the required $`p^f`$-power residue action.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L173-L211)

```lean
/-- If j(Γ) is open, there is a chart over Λ = W(F_{p^f}) with ef = [G_p : j(Γ)] such that j(Γ)
fixes Λ and θ(z), contains the fixer of θ(S), a p^f-Frobenius and elements with gz = [ε]^l z
for all l ≥ 0; e = 1, E = z + p if j(Γ) contains inertia. -/
lemma Lift.exists_kummer_chart Γ [Group Γ] [𝒥 : OverGp Γ p] : ∃ k : KummerChart ⟨Γ⟩,
  (∀ g, k.FixesThetaZ (𝒥.toGp g)) ∧ k.e * k.f = 𝒥.toGp.range.index ∧ (inertiaGroup _ (intQpBar p) ≤
  𝒥.toGp.range → k.IsUnramified) ∧ ∃ φ ∈ 𝒥.toGp.range, IsFrob (intQpBar p) (p ^ k.f.val) φ := by
  obtain ⟨L, ⟨⟨e, f, ⟨⟨_, ⟨h2⟩⟩⟩⟩⟩⟩ := @residueCard_padic p _ ▸ IsLocalGalois.of_finite ⟨_, 𝒥.2.1⟩
  lift f to ℕ+ using Ne.pos (by simpa [·, *] using L.6.one_lt_card)
  obtain ⟨⟨⟨φ, hφ⟩, ⟨D⟩⟩, ⟨⟩, π, hπ⟩ := h2 ▸ L.frobenius_spec, id L, L.5.exists_irreducible
  let ⟨v, hv⟩ : Associated (π ^ e) (-p) := by simpa [← dvd_dvd_iff_associated, ← ge_antisymm_iff,
    dvd_iff_valuationVia_le, valuationVia] using! ((isUniformiser_ell.val_pow_eq_iff_mul_ordRat
    isLocalGalois_padic _ 1).2 (by simpa [*] using
    (isUniformiser_iff_irreducible.2 ⟨_, hπ⟩).ordRat_eq_one L (π := .mk0 π (mod_cast hπ.ne_zero))))
  wlog v₁ : e = 1 → v = 1 generalizing π v
  apply this _ ((irreducible_mul_units v).2 hπ) 1 <;> simp [of_not_imp v₁, ← hv]
  have hf (g : 𝒥.toGp.range) := (@fixes_roots_iff_fixesLambda p _ f g).1 fun ζ e ↦
    (D hφ).induction_on g
    (isClosed_setOf_smul _ (· = _)) fun n ↦ (apply_eq_pow_of_isFrob ((hφ.pow _).mul_iff.2 n.2.2)
    not_dvd_pow_sub_one e).trans (by simp [pow_eq_pow_of_modEq ((Nat.modEq_sub one_le).pow _) e])
  let κ := ((algebraMap ..).comp (localFieldOf Γ).val.1).restrict
    (valRingBelow _ (intQpBar p)) 𝓞_ℂ_[p] (by simp [← coe_nnnorm])
  obtain ⟨ev, _, H⟩ := exists_chart_of_pow_mul_eq_neg f (v.map κ) (by simpa using congr(κ $hv))
  have : IsHausdorff (span {κ π}) OC := ⟨fun x h ↦
    eq_of_forall_pow_dvd_sub p fun _ ↦ by grw [← map_natCast κ,
    neg_dvd.1 (Associated.dvd' ⟨v, hv⟩), map_pow, ← pow_mul, smodEq_span_pow_iff_dvd.1 (h _)]⟩
  choose V hV using dsimp% mem_range_of_approx (π := @X (WittFq f) _) (π' := κ π) (theta.comp
    ev.1).toAddMonoidHom (by simp [*]) κ fun x ↦ let ⟨a, h⟩ := (exists_flatFq_root ((residue _).comp
    ((wittToQpBar.1.codRestrict (localFieldOf _) fun _ _ ↦ smul_witt_eq_iff.1 (hf ..)).codRestrict _
      fun _ ↦ by simpa using! coe_wittToQpBar ▸ (_ : OC).2)) (residue _ x) (by simp [·, ← h2,
      FiniteField.pow_card_sub_one_eq_one]))
    ⟨C (teichmuller p a), ((hπ.maximalIdeal_eq ▸ mk_span_eq_iff_dvd_sub.1 :) h.symm).imp
    fun y e ↦ by simpa [eq_add_of_sub_eq' e, C_eq_algebraMap] using Subtype.ext coe_wittToQpBar⟩
  obtain ⟨c, rfl, rfl, _, _, a⟩ := H (IsUnit.mul_iff.1 (isUnit_of_mem_nonunits_one_sub_self ((V v -
    V 1 + 1) * V v.2) (by simpa [*, ← map_mul κ] using ·.map ev |>.map theta))).1.unit (by simp [*])
  refine ⟨⟨c, ⊤, ?_, ?_, fun σ H ↦ cast ?_ ((fixingSubgroup_fixedFieldOf _).le fun x ↦ by
    obtain h | h := (valRingBelow (localFieldOf Γ) (intQpBar p)).2 x <;> simpa [*, κ, ← coe_eq,
      Subtype.ext_iff] using c.smul_theta_of_fixesThetaZ H ⟨_, V ⟨_, h⟩, rfl⟩), ?_, fun l ↦
    cast ?_ (exists_smul_teichmuller_eq 𝒥.toGp.range (L.exists_inertia_smul_eq_of_pow_eq (π :=
    .mk0 π.1 (mod_cast hπ.ne_zero)) (isUniformiser_iff_irreducible.2 ⟨_, hπ⟩) · · · |>.imp' (↑) ?_)
    c.varpiFlat (epsTilt ^ l * c.varpiFlat) 1 ?_ ?_)⟩, ?_, ?_, ?_, φ, φ.2, hφ⟩ <;> simp +contextual
    [*, a.eq, c.z_eq_teichmuller, κ, Chart.E, ← coe_eq, mem_localFieldOf.1, Subtype.ext_iff,
    KummerChart.IsUnramified, KummerChart.differentExp, Chart.FixesThetaZ, FixesLambda, hf ⟨_, _⟩]
```
