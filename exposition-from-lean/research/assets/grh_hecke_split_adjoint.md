---
type: lemma
title: "The adjoint of the split Hecke operator at w is the one at the conjugate place"
status: draft
source:
  kind: note
depends_on: [lib_valuation_ring_elementary_divisor]
uses_definitions: [grh_hecke_split, lib_unitary_group_hermitian_adelic, grh_hecke_gl]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "heckeSplit_adjoint"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "77-83"
---

## Statement

Let $`n`$ be a finite index set, $`E`$ a CM number field, and $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$, where $`^*`$ is the conjugate transpose for the involution induced by CM conjugation. Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). For a finite place $`w`$ of $`E`$ with conjugate $`\bar w`$, let $`K_w`$ be the subgroup of $`K_0`$ whose elements have component $`1`$ at every finite place outside $`\{w,\bar w\}`$.

Let $`A`$ be a commutative ring, let $`W`$, $`W'`$ and $`Z`$ be $`A`$-modules, and let $`\pi`$ and $`\pi'`$ be $`A`$-linear representations of $`G_f`$ on $`W`$ and $`W'`$. Let $`\sigma\colon A\to A`$ be a ring homomorphism, and let $`B\colon W\times W'\to Z`$ be $`\sigma`$-semilinear in its first variable and $`A`$-linear in its second, that is, additive in each variable with $`B(av,v')=\sigma(a)B(v,v')`$ and $`B(v,av')=aB(v,v')`$ for $`a\in A`$. Assume $`B`$ is $`G_f`$-invariant:

```math
B(\pi(g)v,\pi'(g)v')=B(v,v')\qquad\text{for all }g\in G_f,\ v\in W,\ v'\in W'.
```

Let $`w`$ be a split finite place, meaning $`\bar w\ne w`$ (so $`\bar w`$ is split as well), and let $`j\in\mathbb N`$. For a split finite place $`u`$ write $`T^{\pi}_{u,j}`$ for the [Hecke operator](../definitions/grh_hecke_split.md) at $`u`$ of the representation $`\pi`$. If $`v\in W`$ is fixed by $`\pi(k)`$ for every $`k\in K_w`$ and $`v'\in W'`$ is fixed by $`\pi'(k)`$ for every $`k\in K_w`$, then

```math
B\bigl(T^{\pi}_{w,j}v,\,v'\bigr)=B\bigl(v,\,T^{\pi'}_{\bar w,j}v'\bigr).
```

## Proof

First the Hecke operator at $`\bar w`$ is moved to the place $`w`$ (Claims 3 and 7). Then the local adjointness of bi-invariant Hecke operators for $`\mathrm{GL}_n`$ over a valuation ring is applied (Claim 6). It rests on the transpose trick (Claim 5).

**Step 0 (Setup and conventions).** For a finite place $`u`$ of $`E`$ let $`E_u`$ be the completion, $`v_u`$ its normalized multiplicative valuation with values in $`\{0\}\cup\exp(\mathbb Z)`$, $`\mathcal O_u=\{x:v_u(x)\le1\}`$ its valuation ring (a discrete valuation ring), and $`\varpi_u`$ a uniformizer, $`v_u(\varpi_u)=\exp(-1)`$. Then $`v_u(x)\le\exp(1)`$ if and only if $`\varpi_ux\in\mathcal O_u`$. The residue field $`k_u=\mathcal O_u/\varpi_u\mathcal O_u`$ is finite. It is the residue field $`\mathcal O_E/\mathfrak p_u`$ of the prime $`\mathfrak p_u`$ of $`u`$, and $`\mathcal O_E/\mathfrak p_u`$ is a quotient of $`\mathcal O_E/p\mathcal O_E`$, which has $`p^{[E:\mathbb Q]}`$ elements, where $`p\mathbb Z=\mathfrak p_u\cap\mathbb Z`$. Put $`K_u^{\mathrm{loc}}=\mathrm{GL}_n(\mathcal O_u)`$: the matrices with entries in $`\mathcal O_u`$ whose inverse also has entries in $`\mathcal O_u`$. Such a matrix has $`v_u(\det)=1`$, since $`\det`$ and $`\det^{-1}`$ are both integral.

The conjugate place $`\bar u`$ is defined by $`v_{\bar u}(c(x))=v_u(x)`$ for $`x\in E`$, where $`c`$ is CM conjugation. Hence $`c`$ extends by continuity to an isomorphism of valued fields $`c_u\colon E_u\to E_{\bar u}`$, with $`v_{\bar u}(c_u(x))=v_u(x)`$, $`c_u(\mathcal O_u)=\mathcal O_{\bar u}`$ and $`c_{\bar u}\circ c_u=\mathrm{id}`$. The involution of $`\mathbb A_{E,f}`$ induced by $`c`$ acts on components by $`(\bar a)_{\bar u}=c_u(a_u)`$. So for an adelic matrix $`h`$ we have $`(h^*)_{u}=c_{\bar u}(h_{\bar u})^{T}`$, with $`c`$ applied entrywise. Entrywise application of the ring isomorphism $`c_u`$ commutes with products, inverses, transposes and determinants. An element of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ is determined by its components, and it lies in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ exactly when every component lies in $`K_u^{\mathrm{loc}}`$.

Write $`G=\mathrm{GL}_n(E_w)`$, $`K=K_w^{\mathrm{loc}}`$, $`G'=\mathrm{GL}_n(E_{\bar w})`$, $`K'=K_{\bar w}^{\mathrm{loc}}`$, $`D=D_{w,j}`$, $`D'=D_{\bar w,j}`$, and $`f=\mathbf 1_D\colon G\to A`$. Note that $`\bar w`$ is split, since $`\bar{\bar w}=w\ne\bar w`$, so $`T^{\pi'}_{\bar w,j}`$ is defined. For a group $`\Gamma`$ with subgroup $`\Delta`$ and fixed coset representatives $`\tilde q`$, a representation $`\eta`$ of $`\Gamma`$ on an $`A`$-module and $`\varphi\colon\Gamma\to A`$, write

```math
H_\Delta(\eta,\varphi)=\sum^{\mathrm{fin}}_{q\in\Gamma/\Delta}\varphi(\tilde q)\,\eta(\tilde q).
```

By the [Hecke operator at a split place](../definitions/grh_hecke_split.md) and the [local Hecke operator](../definitions/grh_hecke_gl.md), $`T^{\pi}_{w,j}=H_K(\rho,f)`$ with $`\rho=\pi\circ\iota_w`$, and $`T^{\pi'}_{\bar w,j}=H_{K'}(\pi'\circ\iota_{\bar w},\mathbf 1_{D'})`$. Put $`\rho'=\pi'\circ\iota_w`$.

*Finite sums.* Suppose the set $`S`$ of cosets $`q`$ with $`\varphi(\tilde q)\ne0`$ is finite. Every nonzero term of the finitary sum has $`\varphi(\tilde q)\ne0`$, so the support of the terms is a subset of $`S`$ and is finite. Hence $`H_\Delta(\eta,\varphi)=\sum_{q\in S'}\varphi(\tilde q)\eta(\tilde q)`$ for every finite set $`S'\supseteq S`$, and $`H_\Delta(\eta,\varphi)x=\sum_{q\in S'}\varphi(\tilde q)\eta(\tilde q)x`$ for every vector $`x`$.

**Claim 1 (components of $`\iota`$).** Let $`u`$ be a split place and $`g\in\mathrm{GL}_n(E_u)`$. Then $`\iota_u(g)`$ has component $`g`$ at $`u`$, component $`c_u(g^{-1})^T`$ at $`\bar u`$, and $`I_n`$ at every other finite place. In particular $`\iota_u`$ is a group homomorphism.

*Proof.* We have $`\iota_u(g)=g^{(u)}\bigl((g^{-1})^{(u)}\bigr)^*`$. The factor $`g^{(u)}`$ has component $`g`$ at $`u`$ and $`I_n`$ elsewhere. By Step 0 the component at $`x`$ of $`\bigl((g^{-1})^{(u)}\bigr)^*`$ is $`c_{\bar x}\bigl(((g^{-1})^{(u)})_{\bar x}\bigr)^T`$. This is $`c_u(g^{-1})^T`$ when $`\bar x=u`$, that is $`x=\bar u`$, and $`I_n`$ otherwise. Since $`\bar u\ne u`$, multiplying componentwise gives the three components. For the homomorphism property, compare components: at $`u`$, $`gh=g\cdot h`$. At $`\bar u`$, $`c_u((gh)^{-1})^T=c_u(h^{-1}g^{-1})^T=c_u(g^{-1})^Tc_u(h^{-1})^T`$. Elsewhere, $`I_n=I_nI_n`$. $`\square`$

**Claim 2 (the spherical hypotheses).** $`\iota_w(K)\subseteq K_w`$. Hence $`\rho(k)v=v`$ and $`\rho'(k)v'=v'`$ for all $`k\in K`$. Moreover $`B(\rho(h)x,\rho'(h)y)=B(x,y)`$ for all $`h\in G`$, $`x\in W`$, $`y\in W'`$.

*Proof.* Let $`k\in K`$. By Claim 1 the components of $`\iota_w(k)`$ are $`k`$, $`c_w(k^{-1})^T`$ and $`I_n`$. The first lies in $`K`$. The second has integral entries, and so does its inverse $`c_w(k)^T`$, since $`c_w(\mathcal O_w)=\mathcal O_{\bar w}`$. So $`\iota_w(k)\in\mathrm{GL}_n(\widehat{\mathcal O}_E)\cap G_f=K_0`$. Its components outside $`\{w,\bar w\}`$ are $`1`$, so $`\iota_w(k)\in K_w`$. The fixedness follows from the hypotheses on $`v`$ and $`v'`$. The invariance is the $`G_f`$-invariance of $`B`$ at $`g=\iota_w(h)`$. $`\square`$

**Claim 3 (moving $`\bar w`$ to $`w`$).** Define $`\tau\colon G'\to G`$ by $`\tau(h)=c_{\bar w}(h^{-1})^T`$. Then:

- (a) $`\tau`$ is a group isomorphism with $`\tau(K')=K`$, more precisely $`\tau(h)\in K\iff h\in K'`$;
- (b) $`\iota_{\bar w}(h)=\iota_w(\tau(h))`$ for all $`h\in G'`$;
- (c) $`h\in D'\iff\tau(h)^{-1}\in D`$ for all $`h\in G'`$.

*Proof.* (a) $`\tau(h_1h_2)=c_{\bar w}(h_2^{-1}h_1^{-1})^T=c_{\bar w}(h_1^{-1})^Tc_{\bar w}(h_2^{-1})^T=\tau(h_1)\tau(h_2)`$. It is bijective, because $`c_{\bar w}`$, inversion and transposition are. The entries of $`\tau(h)`$ are the images under $`c_{\bar w}`$ of the entries of $`h^{-1}`$, and the entries of $`\tau(h)^{-1}=c_{\bar w}(h)^T`$ are the images of the entries of $`h`$. Since $`c_{\bar w}`$ preserves valuations, $`\tau(h)\in K`$ iff $`h\in K'`$.

(b) By Claim 1 at $`\bar w`$, $`\iota_{\bar w}(h)`$ has component $`h`$ at $`\bar w`$, component $`c_{\bar w}(h^{-1})^T=\tau(h)`$ at $`w`$, and $`I_n`$ elsewhere. By Claim 1 at $`w`$, $`\iota_w(\tau(h))`$ has component $`\tau(h)`$ at $`w`$, component $`c_w(\tau(h)^{-1})^T=c_w(c_{\bar w}(h)^T)^T=c_w(c_{\bar w}(h))=h`$ at $`\bar w`$, and $`I_n`$ elsewhere. The components agree.

(c) Put $`g=\tau(h)^{-1}=c_{\bar w}(h)^T`$. Then $`g_{ab}=c_{\bar w}(h_{ba})`$, $`(g^{-1})_{ab}=c_{\bar w}((h^{-1})_{ba})`$ and $`\det g=c_{\bar w}(\det h)`$. Since $`v_w\circ c_{\bar w}=v_{\bar w}`$, each of the three defining conditions of $`D`$ for $`g`$ is equivalent to the corresponding condition of $`D'`$ for $`h`$. $`\square`$

**Claim 4 (the basic double coset is bi-invariant and finite modulo $`K`$).** Let $`u`$ be any finite place, $`G_u=\mathrm{GL}_n(E_u)`$, $`K_u^{\mathrm{loc}}`$ as above, and $`D_u=D_{u,j}`$.

- (a) For $`k,k'\in K_u^{\mathrm{loc}}`$ and $`g\in G_u`$: $`g\in D_u\iff kgk'\in D_u`$. Hence $`\mathbf 1_{D_u}(kgk')=\mathbf 1_{D_u}(g)`$.
- (b) Only finitely many cosets $`q\in G_u/K_u^{\mathrm{loc}}`$ meet $`D_u`$. In particular $`\{q:\mathbf 1_{D_u}(\tilde q)\ne0\}`$ is finite.

*Proof.* (a) Let $`g\in D_u`$. Then $`kgk'`$ has integral entries. Also $`\varpi_u(kgk')^{-1}=k'^{-1}(\varpi_ug^{-1})k^{-1}`$ is integral, which means every entry of $`(kgk')^{-1}`$ has valuation at most $`\exp(1)`$. Finally $`v_u(\det(kgk'))=v_u(\det k)\,v_u(\det g)\,v_u(\det k')=\exp(-j)`$. So $`kgk'\in D_u`$. The converse is the same argument applied to $`kgk'`$ with $`k^{-1},k'^{-1}`$.

(b) For $`g\in G_u`$ put $`L_g=g\mathcal O_u^n\subseteq E_u^n`$. If $`g\in D_u`$, then $`L_g\subseteq\mathcal O_u^n`$ because $`g`$ is integral, and $`\varpi_u\mathcal O_u^n=g(\varpi_ug^{-1})\mathcal O_u^n\subseteq L_g`$ because $`\varpi_ug^{-1}`$ is integral. A module $`L`$ with $`\varpi_u\mathcal O_u^n\subseteq L\subseteq\mathcal O_u^n`$ is determined by its image in $`\mathcal O_u^n/\varpi_u\mathcal O_u^n\cong k_u^n`$, which is a finite set. So there are only finitely many such $`L`$. Next, $`L_{gk}=L_g`$ for $`k\in K_u^{\mathrm{loc}}`$, because $`k\mathcal O_u^n=\mathcal O_u^n`$. Conversely, suppose $`L_g=L_h`$. Then $`h^{-1}g`$ maps $`\mathcal O_u^n`$ onto $`\mathcal O_u^n`$. Its columns are images of standard basis vectors, so it is integral, and the same holds for its inverse $`g^{-1}h`$. Thus $`h^{-1}g\in K_u^{\mathrm{loc}}`$ and $`gK_u^{\mathrm{loc}}=hK_u^{\mathrm{loc}}`$. So $`gK_u^{\mathrm{loc}}\mapsto L_g`$ is injective on the cosets meeting $`D_u`$ and takes finitely many values, and there are finitely many such cosets. If $`\mathbf 1_{D_u}(\tilde q)\ne0`$, then $`\tilde q\in D_u`$, so $`q`$ meets $`D_u`$. $`\square`$

**Claim 5 (transpose trick).** For every $`g\in G`$ there is $`k\in K`$ with $`g^T=(k^T)^{-1}gk`$.

*Proof.* Choose $`m\in\mathbb N`$ with $`\varpi_w^mg`$ integral. Since $`\mathcal O_w`$ is a valuation ring, [valuation rings are elementary divisor rings](../library/kaplansky_elementary_divisors_modules/assets/lib_valuation_ring_elementary_divisor.md): there are $`P,Q\in K`$ with $`P(\varpi_w^mg)Q=d`$ diagonal. Put $`k_1=P^{-1}`$, $`l_1=Q^{-1}`$ and $`\delta=\varpi_w^{-m}d`$, a diagonal matrix, so $`g=k_1\delta l_1`$ and $`g^T=l_1^T\delta k_1^T`$. Put $`k=l_1^{-1}k_1^T\in K`$. Then $`(k^T)^{-1}=(k_1(l_1^{-1})^T)^{-1}=l_1^Tk_1^{-1}`$, and

```math
(k^T)^{-1}gk=l_1^Tk_1^{-1}\,k_1\delta l_1\,l_1^{-1}k_1^T=l_1^T\delta k_1^T=g^T.\qquad\square
```

**Claim 6 (local adjointness).** Put $`f^\dagger(g)=\sigma(f(g^{-1}))`$ for $`g\in G`$. Then $`B(H_K(\rho,f)v,v')=B(v,H_K(\rho',f^\dagger)v')`$.

*Proof.* Let $`S`$ be the finite set (Claim 4(b) at $`u=w`$) of $`q\in G/K`$ with $`f(\tilde q)\ne0`$. By the remark on finite sums and the additivity and $`\sigma`$-semilinearity of $`B`$ in its first variable,

```math
B(H_K(\rho,f)v,v')=\sum_{q\in S}\sigma(f(\tilde q))\,B(\rho(\tilde q)v,v')=\sum_{q\in S}\sigma(f(\tilde q))\,B(v,\rho'(\tilde q^{-1})v').
```

For the second equality apply the invariance of Claim 2 with $`h=\tilde q^{-1}`$: $`B(\rho(\tilde q)v,v')=B(\rho(\tilde q^{-1})\rho(\tilde q)v,\rho'(\tilde q^{-1})v')=B(v,\rho'(\tilde q^{-1})v')`$.

Let $`\theta(g)=(g^{-1})^T=(g^T)^{-1}`$. This is an automorphism of $`G`$ with $`\theta(K)=K`$, so $`\Theta(gK)=\theta(g)K`$ is a well-defined bijection of $`G/K`$. Fix $`q\in G/K`$. By Claim 5 applied to $`\tilde q^{-1}`$ there is $`b=b_q\in K`$ with $`(\tilde q^{-1})^T=(b^T)^{-1}\tilde q^{-1}b`$, that is,

```math
\theta(\tilde q)=\theta(b)\,\tilde q^{-1}\,b,\qquad\theta(b)\in K.
```

Let $`r`$ be the fixed representative of $`\Theta(q)`$, so $`r=\theta(\tilde q)k`$ with $`k\in K`$. Then $`r^{-1}=k^{-1}b^{-1}\,\tilde q\,\theta(b)^{-1}`$. By Claim 4(a), $`f(r^{-1})=f(\tilde q)`$, so $`f^\dagger(r)=\sigma(f(\tilde q))`$. By Claim 2, $`\rho'(r)v'=\rho'(\theta(b))\rho'(\tilde q^{-1})\rho'(b)\rho'(k)v'=\rho'(\theta(b))\rho'(\tilde q^{-1})v'`$. For every $`y\in W'`$, the invariance with $`h=\theta(b)^{-1}\in K`$ and $`\rho(\theta(b)^{-1})v=v`$ give $`B(v,\rho'(\theta(b))y)=B(\rho(\theta(b)^{-1})v,\,y)=B(v,y)`$.

Since $`\Theta`$ is a bijection and $`f^\dagger(\widetilde{\Theta(q)})=\sigma(f(\tilde q))`$ vanishes for $`q\notin S`$, the coefficients of $`H_K(\rho',f^\dagger)`$ vanish outside the finite set $`\Theta(S)`$. Hence, by additivity and $`A`$-linearity of $`B`$ in its second variable,

```math
B(v,H_K(\rho',f^\dagger)v')=\sum_{q\in S}\sigma(f(\tilde q))\,B\bigl(v,\rho'(\theta(b_q))\rho'(\tilde q^{-1})v'\bigr)=\sum_{q\in S}\sigma(f(\tilde q))\,B(v,\rho'(\tilde q^{-1})v').
```

This equals the first display. $`\square`$

**Claim 7 (the operator at $`\bar w`$ on $`v'`$).** Put $`f^\vee(g)=f(g^{-1})`$. Then $`T^{\pi'}_{\bar w,j}v'=H_K(\rho',f^\vee)v'`$.

*Proof.* By Claim 3(a), $`\Phi(hK')=\tau(h)K`$ is a well-defined bijection $`G'/K'\to G/K`$. Let $`q'\in G'/K'`$ and let $`r`$ be the fixed representative of $`\Phi(q')`$, so $`\tau(\tilde q')=rk`$ with $`k\in K`$. By Claim 3(c) and Claim 4(a), $`\mathbf 1_{D'}(\tilde q')=f(\tau(\tilde q')^{-1})=f(k^{-1}r^{-1})=f(r^{-1})=f^\vee(r)`$. By Claim 3(b) and Claim 2, $`\pi'(\iota_{\bar w}(\tilde q'))v'=\rho'(\tau(\tilde q'))v'=\rho'(r)\rho'(k)v'=\rho'(r)v'`$. So the $`q'`$-term of $`T^{\pi'}_{\bar w,j}`$ applied to $`v'`$ equals the $`\Phi(q')`$-term of $`H_K(\rho',f^\vee)`$ applied to $`v'`$, and the coefficients agree. The set $`S'`$ of $`q'`$ with $`\mathbf 1_{D'}(\tilde q')\ne0`$ is finite by Claim 4(b) at $`u=\bar w`$. The coefficients of $`H_K(\rho',f^\vee)`$ are nonzero exactly on $`\Phi(S')`$. Both sides are therefore finite sums matched term by term by the bijection $`\Phi`$. $`\square`$

**Conclusion.** The values of $`f`$ are $`0_A`$ and $`1_A`$, and $`\sigma(0_A)=0_A`$, $`\sigma(1_A)=1_A`$. Hence $`f^\dagger=f^\vee`$. By the definition, Claim 6 and Claim 7,

```math
B\bigl(T^{\pi}_{w,j}v,v'\bigr)=B\bigl(H_K(\rho,f)v,v'\bigr)=B\bigl(v,H_K(\rho',f^\vee)v'\bigr)=B\bigl(v,T^{\pi'}_{\bar w,j}v'\bigr).\qquad\blacksquare
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L77-L83)

```lean
/-- The adjoint of T_{w,j} is T_{w̄,j}: for w split, v, v' fixed by the part of K₀ at w, w̄, and
B a G_f-invariant pairing, σ-semilinear in the first variable, B(T_{w,j}v, v') = B(v,
T_{w̄,j}v'). -/
lemma heckeSplit_adjoint (hv' : v' ∈ sphericalAt π' w) (hB : ∀ g x y, B (π g x) (π' g y) = B x y) :
    B (heckeSplit π hw j v) v' = B v (heckeSplit (A := A) π' hw.star j v') := by apply
  ((isBiInvariant_basicDoubleCoset j).heckeFun_adjoint B _ _ ((mem_sphericalAt_iff _).1
  hv')).2.trans <;> simp [heckeSplit_star, *, indicator, ↓← mem_sphericalAt_iff]
```
