---
type: lemma
title: "A unit period trivializing a cyclotomic twist under the Frobenius–Galois action"
status: draft
source:
  kind: note
depends_on: [lib_t_frobenius_galois_amax, lib_amax_bmax_inclusions, grh_is_unit_smul_of_dvd_mu]
uses_definitions: [grh_the_prime, grh_over_gp, grh_frob_gal, lib_amax_bmax, lib_ainf_cyclotomic_elements]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_tate_twist_unit"
  module: "Lib.PadicHodge.Crystalline.HodgeTateFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/HodgeTateFrame.lean"
  lines: "78-86"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image. Write $`\chi\colon\Gamma\to\mathbb Z_p^\times`$ for the $`p`$-adic cyclotomic character of $`G_p`$ composed with $`j`$. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and $`T`$ an $`R`$-module with a compatible $`\mathbb Z_p`$-module structure (a scalar tower $`\mathbb Z_p\to R\to T`$). Let $`\rho`$ and $`\sigma`$ be $`R`$-linear representations of $`\Gamma`$ on $`T`$, let $`c\in\mathbb Z`$, and assume $`\sigma(g)x=\chi(g)^c\cdot\rho(g)x`$ for all $`g\in\Gamma`$ and $`x\in T`$.

Let $`B=B_{\max}`$ be [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), with its action of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) $`\varphi^{\mathbb N}\times G_p`$, the pair $`(\varphi^n,g)`$ acting as $`\varphi^n\circ g`$. For $`n\in\mathbb N`$, $`g\in\Gamma`$ and an $`R`$-linear endomorphism $`f`$ of $`T`$, let $`D_{n,g}(f)`$ be the $`\mathbb Z_p`$-linear endomorphism of $`B\otimes_{\mathbb Z_p}T`$ with $`D_{n,g}(f)(b\otimes x)=\varphi^n(j(g)(b))\otimes f(x)`$. Then there are units $`t,P\in B^\times`$ with $`P=p`$ in $`B`$ such that for every $`n\in\mathbb N`$, $`g\in\Gamma`$ and $`y\in B\otimes_{\mathbb Z_p}T`$,

```math
D_{n,g}(\sigma(g))(t\,y)=t\,P^{-nc}\,D_{n,g}(\rho(g))(y),
```

where $`B`$ acts on $`B\otimes_{\mathbb Z_p}T`$ through the first factor.

## Proof

**Notation.** Write $`\iota\colon A_{\max}\to B^+=A_{\max}[1/p]\to B`$ for the composite of the canonical ring homomorphisms of [the period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), and $`\lambda\colon\mathbb Z_p\to B`$ for the structure map. Since $`\mathbb Z_p\to A_{\max}\to B^+\to B`$ is the structure map of $`B`$, we have $`\lambda=\iota\circ(\mathbb Z_p\to A_{\max})`$. For $`n\in\mathbb N`$ and $`g\in\Gamma`$, put

```math
F_{n,g}\colon B\to B,\qquad F_{n,g}(b)=\varphi^n\bigl(j(g)(b)\bigr),
```

the action of the pair $`(\varphi^n,j(g))`$ of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md). By [the compatibility](../library/colmez_theorie_iwasawa_representations/assets/lib_amax_bmax_inclusions.md) of $`A_{\max}`$ and $`B_{\max}`$ with Frobenius and Galois, $`\varphi`$ and every element of $`G_p`$ act on $`A_{\max}`$ and on $`B`$ by $`\mathbb Z_p`$-algebra endomorphisms, and $`\iota`$ intertwines the actions: $`\iota(\varphi^n(h(a)))=\varphi^n(h(\iota(a)))`$ for $`a\in A_{\max}`$, $`h\in G_p`$, $`n\in\mathbb N`$. In particular $`F_{n,g}`$ is a unital ring endomorphism of $`B`$ with $`F_{n,g}(\lambda(a))=\lambda(a)`$ for all $`a\in\mathbb Z_p`$. For $`g\in\Gamma`$ write $`\chi(g)=\chi_{\mathrm{cyc}}(j(g))\in\mathbb Z_p^\times`$, as in the statement, and $`k_g=\lambda(\chi(g))`$. Since $`\lambda`$ is a ring homomorphism and $`\chi(g)`$ is a unit of $`\mathbb Z_p`$, $`k_g\in B^\times`$, and $`k_g^m=\lambda(\chi(g)^m)`$ for every $`m\in\mathbb Z`$.

**Step 1 (the units $`u`$ and $`P`$).** Let $`\tau=\log[\varepsilon]\in A_{\max}`$ be Fontaine's element, built from the [cyclotomic element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) $`\varepsilon`$, and put $`u=\iota(\tau)\in B`$. By the definition of the period rings, $`B=B^+[1/\tau]`$ is the localization of $`B^+`$ at the powers of the image of $`\tau`$. The image of every element of the inverted multiplicative set is a unit in the localization, so $`u\in B^\times`$. Likewise $`B^+`$ is the localization of $`A_{\max}`$ at the powers of $`p`$, so the image of $`p`$ in $`B^+`$ is a unit. A unital ring homomorphism maps units to units and the integer $`p`$ to the integer $`p`$, so $`p`$ is a unit of $`B`$. Let $`P\in B^\times`$ be this unit; its underlying element is $`p`$.

**Step 2 (eigenvalues of $`u`$).** By [the Frobenius and Galois action](../library/colmez_theorie_iwasawa_representations/assets/lib_t_frobenius_galois_amax.md) on $`t`$ in $`A_{\max}`$, $`\varphi(\tau)=p\tau`$ and $`h(\tau)=\chi_{\mathrm{cyc}}(h)\tau`$ for every $`h\in G_p`$, in $`A_{\max}`$. We first show $`\varphi^n(\tau)=p^n\tau`$ for all $`n\in\mathbb N`$, by induction. For $`n=0`$, $`\varphi^0`$ is the identity. If $`\varphi^n(\tau)=p^n\tau`$, then, since $`\varphi`$ is a ring endomorphism and so fixes the integer $`p^n`$,

```math
\varphi^{n+1}(\tau)=\varphi(p^n\tau)=p^n\varphi(\tau)=p^{n+1}\tau .
```

Now fix $`n`$ and $`g\in\Gamma`$, with $`h=j(g)`$. Since $`\varphi^n`$ is $`\mathbb Z_p`$-linear (an iterate of a $`\mathbb Z_p`$-algebra endomorphism),

```math
\varphi^n(h(\tau))=\varphi^n(\chi(g)\cdot\tau)=\chi(g)\cdot\varphi^n(\tau)=\chi(g)\cdot p^n\tau .
```

Applying $`\iota`$, which is a $`\mathbb Z_p`$-algebra homomorphism intertwining the actions, gives

```math
F_{n,g}(u)=\iota\bigl(\varphi^n(h(\tau))\bigr)=k_g\,p^n\,u=k_g\,P^n\,u .
```

**Step 3 (the twisting unit).** Set $`t=u^{-c}\in B^\times`$. Let $`F=F_{n,g}`$. A unital ring endomorphism of a commutative ring maps units to units and satisfies $`F(a^{-1})=F(a)^{-1}`$ for a unit $`a`$ (apply $`F`$ to $`aa^{-1}=1`$). Hence $`F(a^m)=F(a)^m`$ for every unit $`a`$ and every $`m\in\mathbb Z`$: for $`m\ge0`$ by multiplicativity, and for $`m<0`$ by $`F(a^m)=F((a^{-m})^{-1})=F(a^{-m})^{-1}=(F(a)^{-m})^{-1}=F(a)^m`$. With Step 2 and commutativity of $`B^\times`$,

```math
F(t)=F(u)^{-c}=(k_gP^nu)^{-c}=k_g^{-c}\,P^{-nc}\,u^{-c}=k_g^{-c}\,P^{-nc}\,t .
```

**Step 4 (pure tensors).** Fix $`n\in\mathbb N`$, $`g\in\Gamma`$, $`b\in B`$, $`x\in T`$. The element $`t`$ acts on $`B\otimes_{\mathbb Z_p}T`$ through the first factor, so $`t\cdot(b\otimes x)=(tb)\otimes x`$. By the definition of $`D_{n,g}`$, the multiplicativity of $`F`$ and the hypothesis on $`\sigma`$,

```math
D_{n,g}(\sigma(g))\bigl((tb)\otimes x\bigr)=F(t)F(b)\otimes\sigma(g)x=F(t)F(b)\otimes\bigl(\chi(g)^c\cdot\rho(g)x\bigr).
```

Here $`\chi(g)^c\in\mathbb Z_p`$ acts on $`T`$ through its $`\mathbb Z_p`$-module structure. The tensor product is over $`\mathbb Z_p`$, so a scalar $`a\in\mathbb Z_p`$ moves across the tensor sign: $`b'\otimes(a\cdot y')=(a\cdot b')\otimes y'=(\lambda(a)b')\otimes y'`$, the last equality because $`\mathbb Z_p`$ acts on $`B`$ through $`\lambda`$. With $`a=\chi(g)^c`$, so $`\lambda(a)=k_g^c`$, and with Step 3,

```math
\begin{aligned}
D_{n,g}(\sigma(g))\bigl(t\cdot(b\otimes x)\bigr)
&=\bigl(k_g^{c}F(t)F(b)\bigr)\otimes\rho(g)x
=\bigl(k_g^{c}k_g^{-c}P^{-nc}\,t\,F(b)\bigr)\otimes\rho(g)x\\
&=\bigl(tP^{-nc}\bigr)\cdot\bigl(F(b)\otimes\rho(g)x\bigr)
=\bigl(tP^{-nc}\bigr)\cdot D_{n,g}(\rho(g))(b\otimes x).
\end{aligned}
```

**Step 5 (all tensors).** Fix $`n`$ and $`g`$. The two maps $`y\mapsto D_{n,g}(\sigma(g))(t\cdot y)`$ and $`y\mapsto (tP^{-nc})\cdot D_{n,g}(\rho(g))(y)`$ are additive: each is a composite of the additive map $`D_{n,g}(\cdot)`$ with multiplication by a fixed element of $`B`$ on the first factor, which is additive. By Step 4 they agree on pure tensors $`b\otimes x`$. Every element of $`B\otimes_{\mathbb Z_p}T`$ is a finite sum of pure tensors, so the two maps agree everywhere.

The units $`t=u^{-c}`$ and $`P`$ (with underlying element $`p`$) were chosen independently of $`n`$, $`g`$ and $`y`$, so they have all the required properties. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/HodgeTateFrame.lean#L78-L86)

```lean
lemma exists_tate_twist_unit : ∃ t P : Bcrisˣ, P.1 = p ∧ ∀ (n : ℕ) g y, tensorAction Bcris (ofAdd n,
  toGp g) (σ g) (t.1 • y) = (t * P ^ (n * -c)).1 • tensorAction _ (ofAdd n, toGp g) (ρ g) y
```
