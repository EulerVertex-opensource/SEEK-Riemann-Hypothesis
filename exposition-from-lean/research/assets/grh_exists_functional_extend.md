---
type: lemma
title: "Extension of a lattice functional to the Witt-vector tensor product"
status: draft
source:
  kind: note
depends_on: [grh_period_ring_actions, lib_ker_theta_generated_by_xi]
uses_definitions: [grh_functional, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_bd_r_plus_2, lib_ainf, lib_fontaine_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.exists_functional_extend"
  module: "Lib.PadicHodge.WachKisin.FrameTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/FrameTheorem.lean"
  lines: "18-21"
  statement_hash: "10998d1645da"
  proof_hash: "5151aaa0d838"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`\Gamma`$. Let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$ and let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$ for $`k`$. Write $`T`$ for the underlying module of $`L`$, with its compatible $`\mathbb Z_p`$-module structure. Let $`\mathcal O^\flat`$ be the tilt of the ring of integers of $`C_p`$, let $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$, and set $`A_{\inf}=W(\mathcal O^\flat)`$, where $`W`$ denotes the $`p`$-typical Witt vectors. For every $`\mathbb Z_p`$-linear map $`f:T\to B_{\mathrm{dR}}`$, there exists an $`A_{\inf}`$-linear map, that is, a [functional](../definitions/grh_functional.md)
```math
\mu:W(C^\flat)\otimes_{\mathbb Z_p}T\longrightarrow B_{\mathrm{dR}}
```
such that $`\mu(1\otimes t)=f(t)`$ for every $`t\in T`$. Here $`A_{\inf}`$ acts on the tensor product through its action on the Witt-vector factor and on $`B_{\mathrm{dR}}`$ through its algebra structure.

## Proof

We first establish that $`A_{\inf}`$ is an integral domain and that the canonical maps $`A_{\inf}\to B_{\mathrm{dR}}`$ and $`A_{\inf}\to W(C^\flat)`$ are injective.

Recall from the construction of [Fontaine's ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) that $`A_{\inf}=W(\mathcal O^\flat)`$ is $`p`$-torsion-free and $`p`$-adically complete (hence $`p`$-adically separated) with $`A_{\inf}/pA_{\inf}\cong\mathcal O^\flat`$. Since $`\mathcal O^\flat`$ is a domain of characteristic $`p`$, $`p`$ is prime in $`A_{\inf}`$. If $`a,b\in A_{\inf}`$ are nonzero, factoring out maximal powers of $`p`$ yields $`a=p^ra'`$ and $`b=p^sb'`$ with $`p\nmid a'`$ and $`p\nmid b'`$; then $`p\nmid a'b'`$ because $`\mathcal O^\flat`$ is a domain, so $`ab=p^{r+s}a'b'\ne0`$ by $`p`$-torsion-freeness. Thus $`A_{\inf}`$ is an integral domain. Moreover, $`\mathcal O^\flat\to C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ is injective, so applying the $`p`$-typical Witt vector functor coordinatewise shows that the canonical map $`A_{\inf}=W(\mathcal O^\flat)\to W(C^\flat)`$ is injective.

To prove injectivity of $`A_{\inf}\to B_{\mathrm{dR}}`$, recall from the definition of the [positive de Rham period ring](../definitions/grh_bd_r_plus_2.md) that $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i\in A_{\inf}`$, where $`\varepsilon^{1/p}\in\mathcal O^\flat`$ has untilt $`(\varepsilon^{1/p})^\sharp=\zeta_p`$, a primitive $`p`$-th root of unity in $`\mathcal O_C`$; $`A_{\max}`$ is the $`p`$-adic completion of $`A_0=A_{\inf}[X]/(pX-\xi)`$; $`B^+=A_{\max}[1/p]`$; $`B_{\mathrm{dR}}^+=\varprojlim_{n\ge1}B^+/\xi^n B^+`$; and $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$. Let $`\bar\xi\in\mathcal O^\flat`$ be the reduction of $`\xi`$ modulo $`p`$. In $`\mathbb F_p[T]`$ one has $`(T-1)\sum_{i=0}^{p-1}T^i=T^p-1=(T-1)^p`$ and hence $`\sum_{i=0}^{p-1}T^i=(T-1)^{p-1}`$, so
```math
\bar\xi=(\varepsilon^{1/p}-1)^{p-1}\in\mathcal O^\flat.
```
Since $`(\varepsilon^{1/p})^\sharp=\zeta_p\ne1`$, we have $`\varepsilon^{1/p}\ne1`$, and therefore $`\bar\xi\ne0`$ in the domain $`\mathcal O^\flat`$. Since $`\xi-[\bar\xi]\in pA_{\inf}`$, applying [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$ gives $`\bar\xi^\sharp=\theta([\bar\xi])\equiv\theta(\xi)=\sum_{i=0}^{p-1}\zeta_p^i=0\pmod{p\mathcal O_C}`$, so the zeroth coordinate of $`\bar\xi`$ in $`\mathcal O^\flat=\varprojlim_{z\mapsto z^p}\mathcal O_C/p\mathcal O_C`$ vanishes.

We next examine $`A_{\max}`$ and $`B^+`$. In $`A_0=A_{\inf}[X]/(pX-\xi)`$, $`p`$ is not a zero divisor: if $`pq(X)=(pX-\xi)g(X)`$ in $`A_{\inf}[X]`$, reducing modulo $`p`$ gives $`-\bar\xi\,\bar g(X)=0`$ in $`\mathcal O^\flat[X]`$, so $`\bar g(X)=0`$ (as $`\bar\xi\ne0`$ in the domain $`\mathcal O^\flat`$), hence $`g(X)=ph(X)`$ for some $`h(X)\in A_{\inf}[X]`$, and cancelling $`p`$ in $`A_{\inf}[X]`$ gives $`q(X)=(pX-\xi)h(X)`$. Consequently $`p`$ is not a zero divisor in $`A_{\max}=\varprojlim_{n\ge1}A_0/p^nA_0`$: if $`x=(x_n+p^nA_0)_{n\ge1}`$ satisfies $`px=0`$, then $`px_{n+1}\in p^{n+1}A_0`$ for every $`n\ge1`$, so $`x_{n+1}\in p^nA_0`$ and hence $`x_n\in p^nA_0`$, giving $`x=0`$. Therefore the localization map $`A_{\max}\to B^+=A_{\max}[1/p]`$ is injective. By the same cancellation in $`A_0`$, the projection $`A_{\max}\to A_0/pA_0`$ has kernel $`pA_{\max}`$: if $`x=(x_n+p^nA_0)_{n\ge1}`$ has $`x_1\in pA_0`$, then $`x_{n+1}=py_n`$ for some $`y_n\in A_0`$, and $`p(y_{n+1}-y_n)=x_{n+2}-x_{n+1}\in p^{n+1}A_0`$ yields $`y_{n+1}\equiv y_n\pmod{p^nA_0}`$, so $`y=(y_n+p^nA_0)_{n\ge1}\in A_{\max}`$ satisfies $`py=x`$. Identifying $`A_0/pA_0=A_{\inf}[X]/(p,pX-\xi)\cong(A_{\inf}/(p,\xi))[X]`$ produces a ring homomorphism
```math
F\colon A_{\max}\longrightarrow (A_{\inf}/(p,\xi))[X]
```
with $`\ker F=pA_{\max}`$, sending the image of $`X`$ in $`A_{\max}`$ (still denoted $`X`$, so $`pX=\xi`$ in $`A_{\max}`$) to the indeterminate $`X`$. In addition, $`A_{\max}`$ is $`p`$-adically separated because any $`x=(x_n+p^nA_0)_{n\ge1}\in\bigcap_{m\ge1}p^mA_{\max}`$ satisfies $`x_n\in p^nA_0`$ for all $`n\ge1`$. From $`\ker F=pA_{\max}`$ and $`p`$-torsion-freeness of $`A_{\max}`$, it follows by induction on $`m\ge0`$ that for all $`n,m\in\mathbb N`$ and $`y\in A_{\max}`$, if $`p^m\mid X^ny`$ in $`A_{\max}`$ then $`p^m\mid y`$ in $`A_{\max}`$: the case $`m=0`$ is trivial, and if $`p^{m+1}\mid X^ny`$, then $`X^nF(y)=F(X^ny)=0`$ in $`(A_{\inf}/(p,\xi))[X]`$, so $`F(y)=0`$ (as $`X^n`$ is monic), whence $`y=py'`$ for some $`y'\in A_{\max}`$, giving $`p^m\mid X^ny'`$ and therefore $`p^m\mid y'`$ by induction.

Now we show that $`A_{\inf}\to B^+`$ is injective. Since $`\theta(\xi)=0=p\cdot 0`$ and $`\mathcal O_C`$ is $`p`$-adically complete, $`\theta\colon A_{\inf}\to\mathcal O_C`$ extends to $`A_0\to\mathcal O_C`$ via $`X\mapsto0`$ and hence to a ring homomorphism $`\theta_{A_{\max}}\colon A_{\max}\to\mathcal O_C`$ extending $`\theta`$ on $`A_{\inf}`$. By induction on $`m\ge0`$, if $`a\in A_{\inf}`$ has image divisible by $`p^m`$ in $`A_{\max}`$, then $`a\in(p,\xi)^m`$ in $`A_{\inf}`$: the case $`m=0`$ is immediate, and if $`p^{m+1}\mid a`$ in $`A_{\max}`$, then applying $`\theta_{A_{\max}}`$ gives $`p^{m+1}\mid\theta(a)`$ in $`\mathcal O_C`$. By surjectivity of $`\theta`$, choose $`c\in A_{\inf}`$ with $`\theta(a)=p^{m+1}\theta(c)`$; then $`a-p^{m+1}c\in\ker\theta=\xi A_{\inf}`$ since $`\xi`$ [generates](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) $`\ker\theta`$, so $`a-p^{m+1}c=\xi b`$ for some $`b\in A_{\inf}`$. In $`A_{\max}`$, $`p^{m+1}\mid \xi b=pXb`$, so $`p^m\mid Xb`$ by $`p`$-torsion-freeness and hence $`p^m\mid b`$ by the cancellation property above; the induction hypothesis yields $`b\in(p,\xi)^m`$, so $`a=p^{m+1}c+\xi b\in(p,\xi)^{m+1}`$. Next, $`\bigcap_{m\ge0}(p,\xi)^m=\{0\}`$ in $`A_{\inf}`$: if a nonzero $`a\in\bigcap_{m\ge0}(p,\xi)^m`$ is written $`a=p^ra_0`$ with $`r\ge0`$ and $`p\nmid a_0`$, note that whenever $`pu\in(p,\xi)^m=p(p,\xi)^{m-1}+\xi^mA_{\inf}`$ ($`m\ge1`$), writing $`pu=pv+\xi^mw`$ with $`v\in(p,\xi)^{m-1}`$ and reducing modulo $`p`$ gives $`\bar\xi^m\bar w=0`$ in $`\mathcal O^\flat`$, so $`p\mid w`$ and cancelling $`p`$ yields $`u\in(p,\xi)^{m-1}`$. Iterating $`r`$ times gives $`a_0\in(p,\xi)^m`$ and thus $`\bar a_0\in\bar\xi^m\mathcal O^\flat`$ for all $`m\ge0`$. Since the zeroth coordinate of $`\bar\xi`$ in $`\mathcal O^\flat=\varprojlim_{z\mapsto z^p}\mathcal O_C/p\mathcal O_C`$ is $`0`$, the $`k`$-th coordinate of $`\bar\xi^{p^k}`$ equals the zeroth coordinate of $`\bar\xi`$, which is $`0`$. Taking $`m=p^k`$ forces the $`k`$-th coordinate of $`\bar a_0`$ to vanish for every $`k\ge0`$, so $`\bar a_0=0`$, contradicting $`p\nmid a_0`$. Therefore any $`a\in A_{\inf}`$ mapping to $`0`$ in $`A_{\max}`$ lies in $`\bigcap_{m\ge0}(p,\xi)^m=\{0\}`$. Thus $`A_{\inf}\to A_{\max}`$ is injective, and composing with $`A_{\max}\to B^+`$ shows that $`A_{\inf}\to B^+`$ is injective.

Next we show that the completion map $`B^+\to B_{\mathrm{dR}}^+=\varprojlim_{n\ge1}B^+/\xi^nB^+`$ is injective. Let $`y\in B^+`$ lie in its kernel, so that $`\xi^n\mid y`$ in $`B^+`$ for every $`n\ge0`$, and suppose for contradiction that $`y\ne0`$. Since $`B^+=A_{\max}[1/p]`$, choose $`r\ge0`$ and $`b\in A_{\max}`$ with $`p^ry=b`$ in $`B^+`$; then $`b\ne0`$. Because $`A_{\max}`$ is $`p`$-adically separated, write $`b=p^kc`$ with $`k\ge0`$, $`c\in A_{\max}`$, and $`p\nmid c`$. Since $`p`$ is a unit in $`B^+`$ and $`\xi=pX`$, the divisibility $`\xi^n\mid y`$ gives $`X^n\mid c`$ in $`B^+`$ for every $`n\ge0`$. For each $`n\ge0`$, write $`c=X^nw`$ with $`w\in B^+`$, and pick $`m\ge0`$ and $`d\in A_{\max}`$ with $`p^mw=d`$ in $`B^+`$. Then $`p^mc=X^nd`$ in $`B^+`$, hence also in $`A_{\max}`$ by injectivity of $`A_{\max}\to B^+`$, so $`p^m\mid X^nd`$ in $`A_{\max}`$. By the cancellation property above, $`p^m\mid d`$ in $`A_{\max}`$; writing $`d=p^md'`$ and cancelling $`p^m`$ gives $`c=X^nd'`$, so $`X^n\mid c`$ in $`A_{\max}`$. Applying $`F`$ yields $`X^n\mid F(c)`$ in $`(A_{\inf}/(p,\xi))[X]`$ for every $`n\ge0`$, which forces the coefficient of $`X^j`$ in $`F(c)`$ to vanish for every $`j\ge0`$ (taking $`n=j+1`$). Hence $`F(c)=0`$, so $`p\mid c`$, contradicting $`p\nmid c`$. Thus $`y=0`$, proving that $`B^+\to B_{\mathrm{dR}}^+`$ is injective. Composing with $`A_{\inf}\to B^+`$ shows that $`A_{\inf}\to B_{\mathrm{dR}}^+`$ is injective, so $`A_{\inf}`$ acts faithfully on $`B_{\mathrm{dR}}^+`$. By part 14 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md) applied to $`R=A_{\inf}`$, $`A_{\inf}`$ acts faithfully on $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$. If two elements of $`A_{\inf}`$ have the same image in $`B_{\mathrm{dR}}`$, they act identically on all of $`B_{\mathrm{dR}}`$ and therefore coincide; hence the structure map $`A_{\inf}\to B_{\mathrm{dR}}`$ is injective.

Finally, we construct $`\mu`$. Let $`K=\mathrm{Frac}(A_{\inf})`$. Because $`A_{\inf}`$ is a domain and $`A_{\inf}\to B_{\mathrm{dR}}`$ is an injective homomorphism into a field, it extends uniquely to a field embedding $`K\hookrightarrow B_{\mathrm{dR}}`$, making $`B_{\mathrm{dR}}`$ a nonzero $`K`$-vector space. Because $`A_{\inf}\to W(C^\flat)`$ is injective, no nonzero element of $`A_{\inf}`$ annihilates $`1`$ in $`W(C^\flat)`$, so the localization $`K\otimes_{A_{\inf}}W(C^\flat)=(A_{\inf}\setminus\{0\})^{-1}W(C^\flat)`$ is a nonzero $`K`$-vector space in which $`1\otimes 1\ne0`$. Extending $`1\in B_{\mathrm{dR}}`$ and $`1\otimes 1\in K\otimes_{A_{\inf}}W(C^\flat)`$ to $`K`$-bases shows that $`1\otimes(1\otimes 1)\ne0`$ in $`B_{\mathrm{dR}}\otimes_K(K\otimes_{A_{\inf}}W(C^\flat))\cong B_{\mathrm{dR}}\otimes_{A_{\inf}}W(C^\flat)`$, so $`1\otimes 1\ne0`$ in the $`B_{\mathrm{dR}}`$-vector space $`B_{\mathrm{dR}}\otimes_{A_{\inf}}W(C^\flat)`$. Extending $`\{1\otimes 1\}`$ to a $`B_{\mathrm{dR}}`$-basis gives a $`B_{\mathrm{dR}}`$-linear map
```math
\Psi\colon B_{\mathrm{dR}}\otimes_{A_{\inf}}W(C^\flat)\longrightarrow\mathrm{Hom}_{\mathbb Z_p}(T,B_{\mathrm{dR}})
```
with $`\Psi(1\otimes 1)=f`$, where $`B_{\mathrm{dR}}`$ acts on the codomain by post-multiplication. Precomposing with $`w\mapsto 1\otimes w`$ yields an $`A_{\inf}`$-linear map $`\psi\colon W(C^\flat)\to\mathrm{Hom}_{\mathbb Z_p}(T,B_{\mathrm{dR}})`$ with $`\psi(1)=f`$. Since the $`\mathbb Z_p`$-actions on $`W(C^\flat)`$ and $`B_{\mathrm{dR}}`$ factor through $`\mathbb Z_p\to A_{\inf}`$ and each $`\psi(w)`$ is $`\mathbb Z_p`$-linear, the pairing $`(w,t)\mapsto\psi(w)(t)`$ is $`\mathbb Z_p`$-bilinear, so by the universal property of the tensor product it induces a $`\mathbb Z_p`$-linear map $`\mu\colon W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$ with $`\mu(w\otimes t)=\psi(w)(t)`$. For every $`a\in A_{\inf}`$, $`w\in W(C^\flat)`$, and $`t\in T`$, we have
```math
\mu(a\cdot(w\otimes t))=\mu((aw)\otimes t)=\psi(aw)(t)=(a\cdot\psi(w))(t)=a\cdot\mu(w\otimes t),
```
so $`\mu`$ is $`A_{\inf}`$-linear, and $`\mu(1\otimes t)=\psi(1)(t)=f(t)`$ for every $`t\in T`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/FrameTheorem.lean#L18-L21)

```lean
lemma exists_functional_extend (f : _ →ₗ[ℤ_[p]] BdR) : ∃ μ :
    L.Functional, ∀ t, μ (.mk 1 t) = f t := (exists_extend_of_notMem (p := ⊥) 0 (@NeZero.one _ _ (by
  apply_rules [nontrivial_of_algebraMap_injective_of_isDomain, algebraMap_injective])).1 f).rec
  fun Ψ h ↦ ⟨AlgebraTensorModule.lift ((liftBaseChangeEquiv BdR).2 Ψ), by bound⟩
```
