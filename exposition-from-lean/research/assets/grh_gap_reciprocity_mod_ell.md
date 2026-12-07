---
type: lemma
title: "Reciprocity modulo l kills a cocycle on inertia"
status: draft
source:
  kind: note
depends_on: [grh_artin_law_component, grh_cyc_char_mod_surjective, lib_hilbert90_multiplicative]
uses_definitions: [grh_component_2, grh_vanishing_cocycles, grh_inertia_off, grh_ord_rat]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "reciprocity_mod_ell"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "279-317"
---

## Statement

Let $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ for the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`\ell`$ and $`q`$ be primes, let $`N\ge1`$ and $`e,\nu\in\mathbb N`$, let $`O`$ be an $`\ell`$-adic integer ring, let $`\psi`$ be an $`O`$-valued Dirichlet character modulo $`N`$, and let $`M`$ be a finite $`O`$-module. Assume that $`\varphi(N\ell)`$ is a unit in $`O`$ and that $`q\equiv1\pmod{N\ell}`$. Let $`a\in\mathbb N`$ be prime to $`\ell`$ with $`a\equiv1\pmod N`$. Let $`B\in\mathrm{Spv}(\Omega)`$ be a valuation subring with $`v_B(q)<1`$, and let $`\phi\in G`$ be a $`q`$-Frobenius at $`B`$. Let $`x\in Z^1_{\psi,e,\nu}`$ be in the [component](../definitions/grh_component_2.md) at $`\nu`$, with $`\ell x=0`$.

Let $`T`$ be a finite set of primes and let $`\kappa\in Z^1(G,M(\psi\chi_\ell^{e+1}))^{s=0}`$ be a [locally constant cocycle](../definitions/grh_vanishing_cocycles.md) for the character $`\psi\chi_\ell^{e+1}`$ vanishing on the set $`s=I^{(T)}_{N,\ell}`$ of [cyclotomic elements in inertia away](../definitions/grh_inertia_off.md) from $`T`$, with $`\ell\,\kappa(g)=0`$ for every $`g\in G`$. Let $`\tau\in I_B`$ be in the inertia group of $`B`$. Assume that for every valuation subring $`A`$ of $`\Omega`$ with $`v_A(q)=1`$, either $`v_A(r)<1`$ holds for no $`r\in T`$, or $`x(g)=0`$ for every $`g`$ in the decomposition group $`D_A`$. If $`2(a^e-1)\,x(\phi)\ne0`$, then $`\kappa(\tau)=0`$.

## Proof

**Notation.** Write $`\chi=\psi\chi_\ell^{e+1}`$, so $`\chi(g)=\chi_\ell(g)^{e+1}\psi(\bar\chi_N(g))\in O^\times`$, where $`\chi_\ell`$ is the $`\ell`$-adic cyclotomic character and $`\bar\chi_m\colon G\to(\mathbb Z/m)^\times`$ is the cyclotomic character modulo $`m`$. For $`m\ge1`$ put $`G_m=\ker\bar\chi_m=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_m))`$, a closed normal subgroup of $`G`$, open because $`\mathbb Q(\zeta_m)`$ is a finite extension of $`\mathbb Q`$. Put $`U=(\mathbb Z/N\ell)^\times`$, and for $`u\in U`$ let $`\tilde u\in\mathbb N`$ be its least nonnegative representative. Put $`M[\ell]=\{z\in M:\ell z=0\}`$, an $`\mathbb F_\ell`$-vector space; by hypothesis $`\kappa(g)\in M[\ell]`$ for all $`g`$. Fix a primitive $`\ell`$-th root of unity $`\zeta\in\Omega`$. Let $`\mathfrak m_B`$ be the maximal ideal of $`B`$, $`D_B`$ the stabilizer of $`B`$ in $`G`$, and $`I_B\subseteq D_B`$ its inertia group. Since $`O`$ is an $`\ell`$-adic integer ring, it is a discrete valuation ring, in particular a local ring; let $`\mathfrak m_O`$ be its maximal ideal. Write $`d=2(a^e-1)x(\phi)\in O/\ell^\nu O`$, so $`d\ne0`$ by hypothesis.

**Claim 1.** Let $`g\in G`$ with $`\bar\chi_{N\ell}(g)=u`$, and let $`z`$ be an element of an $`O`$-module with $`\ell z=0`$. Then $`\chi(g)z=\tilde u^{e+1}\psi(\tilde u)z`$. In particular, $`\chi(g)z=z`$ for $`g\in G_{N\ell}`$.

*Proof.* Reducing modulo $`N`$ gives $`\bar\chi_N(g)=\tilde u\bmod N`$, so the Dirichlet factor of $`\chi(g)`$ is $`\psi(\tilde u)`$. Reducing modulo $`\ell`$ gives $`\bar\chi_\ell(g)=\tilde u\bmod\ell`$. Since $`\chi_\ell(g)\bmod\ell`$ is the action of $`g`$ on $`\mu_\ell`$, this means $`\chi_\ell(g)\equiv\tilde u\pmod{\ell\mathbb Z_\ell}`$. Hence $`\chi_\ell(g)^{e+1}-\tilde u^{e+1}\in\ell\mathbb Z_\ell`$, and its image in $`O`$ lies in $`\ell O`$, so it kills $`z`$. Thus $`\chi(g)z=\psi(\tilde u)\chi_\ell(g)^{e+1}z=\psi(\tilde u)\tilde u^{e+1}z`$. For $`g\in G_{N\ell}`$ we have $`u=1`$ and $`\tilde u=1`$. $`\square`$

**Claim 2.** Let $`\tau'\in G_{N\ell}`$ and $`g\in G`$. Then $`\kappa(g\tau'g^{-1})=\chi(g)\kappa(\tau')`$.

*Proof.* From $`\kappa(1)=\kappa(1\cdot1)=2\kappa(1)`$ we get $`\kappa(1)=0`$, hence $`0=\kappa(gg^{-1})=\kappa(g)+\chi(g)\kappa(g^{-1})`$. The cocycle identity gives $`\kappa(g\tau'g^{-1})=\kappa(g)+\chi(g)\kappa(\tau')+\chi(g)\chi(\tau')\kappa(g^{-1})`$. By Claim 1, $`\chi(\tau')\kappa(g^{-1})=\kappa(g^{-1})`$, because $`\kappa(g^{-1})\in M[\ell]`$. So the expression equals $`\kappa(g)+\chi(g)\kappa(g^{-1})+\chi(g)\kappa(\tau')=\chi(g)\kappa(\tau')`$. $`\square`$

**Claim 3.** Every integer $`n`$ prime to $`q`$ satisfies $`v_B(n)=1`$. If $`m\ge1`$ is prime to $`q`$, then distinct $`m`$-th roots of unity $`\omega\ne\omega'`$ satisfy $`v_B(\omega-\omega')=1`$; in particular they are incongruent modulo $`\mathfrak m_B`$. Both statements apply to $`\ell`$ and to $`N\ell`$, because $`q\equiv1\pmod{N\ell}`$ makes $`N\ell`$ prime to $`q`$.

*Proof.* Write $`1=\alpha n+\beta q`$ with $`\alpha,\beta\in\mathbb Z`$. Integers lie in $`B`$, so $`v_B(n)\le1`$. If $`v_B(n)<1`$, then $`1=v_B(1)\le\max(v_B(\alpha n),v_B(\beta q))<1`$, a contradiction. For the roots of unity, write $`\omega'=\omega\xi`$ with $`\xi\ne1`$ a root of unity of order dividing $`m`$. Evaluating $`(X^m-1)/(X-1)=\prod_{\xi'}(X-\xi')`$ at $`X=1`$, where $`\xi'`$ runs over the $`m`$-th roots of unity other than $`1`$, gives $`\prod_{\xi'}(1-\xi')=m`$. Each factor has valuation at most $`1`$, since roots of unity are integral, and the product has valuation $`v_B(m)=1`$. So every factor has valuation $`1`$, and $`v_B(\omega-\omega')=v_B(\omega)v_B(1-\xi)=1`$. $`\square`$

**Claim 4.** $`D_B\subseteq G_{N\ell}`$. In particular $`\tau\in G_{N\ell}`$.

*Proof.* Let $`g\in D_B`$ and $`\omega\in\mu_{N\ell}`$. Since $`g(B)=B`$ and $`g(\mathfrak m_B)=\mathfrak m_B`$, $`g`$ induces a ring automorphism $`\bar g`$ of the residue field $`k_B=B/\mathfrak m_B`$, which has characteristic $`q`$ because $`q\in\mathfrak m_B`$. Since $`N\ell\mid q-1`$, the residue $`\bar\omega`$ is a root of $`X^q-X`$. In $`k_B`$ this polynomial has at most $`q`$ roots, and the $`q`$ elements of the prime field $`\mathbb F_q`$ are roots, so $`\bar\omega\in\mathbb F_q`$. A ring automorphism fixes the prime field, so $`g(\omega)\equiv\omega\pmod{\mathfrak m_B}`$. Both are $`N\ell`$-th roots of unity, so $`g(\omega)=\omega`$ by Claim 3. Hence $`g`$ fixes $`\mu_{N\ell}`$, that is, $`g\in G_{N\ell}`$. $`\square`$

**Claim 5.** The rational order $`\mathrm{ord}_B=\mathrm{ord}_{\mathbb Q,B}`$ (the [rational order normalized](../definitions/grh_ord_rat.md) on $`\mathbb Q`$) satisfies $`\mathrm{ord}_B(q)=1`$. Every $`z\in\Omega^\times`$ with $`\mathrm{ord}_B(z)=0`$ has $`v_B(z)=1`$.

*Proof.* By Claim 3, every $`t\in\mathbb Q^\times`$, written $`t=q^kn/n'`$ with $`n,n'`$ prime to $`q`$, has $`v_B(t)=v_B(q)^k`$. Since $`v_B(q)<1`$, $`v_B(t)<1`$ holds exactly when $`k\ge1`$, that is, when $`v_B(t)\le v_B(q)`$. So $`q`$ is a uniformiser for $`B`$ in $`\mathbb Q`$. Any uniformiser $`\pi_0\in\mathbb Q^\times`$ has $`v_B(\pi_0)=v_B(q)`$: it satisfies $`v_B(\pi_0)<1`$, so $`v_B(q)\le v_B(\pi_0)=v_B(q)^k`$ with $`k\ge1`$, which forces $`k=1`$.

Next, every $`z\in\Omega^\times`$ has $`v_B(z)^n=v_B(q)^a`$ for some $`n\ge1`$ and $`a\in\mathbb Z`$. Indeed, $`z`$ satisfies $`\sum_{i=0}^na_iz^i=0`$ with $`a_i\in\mathbb Q`$, not all zero. If the nonzero terms $`a_iz^i`$ had pairwise distinct valuations, the term of largest valuation would determine the valuation of the sum, which is impossible since the sum is $`0`$. So $`v_B(a_iz^i)=v_B(a_{i'}z^{i'})\ne0`$ for some $`i< i'`$, and $`v_B(z)^{i'-i}=v_B(a_i/a_{i'})\in v_B(q)^{\mathbb Z}`$. Put $`f(z)=a/n`$. This is well defined: if also $`v_B(z)^{n'}=v_B(q)^{a'}`$, then $`v_B(q)^{an'}=v_B(z)^{nn'}=v_B(q)^{a'n}`$, and $`v_B(q)<1`$ gives $`an'=a'n`$. The map $`f\colon\Omega^\times\to\mathbb Q`$ is additive: if $`z,w\in\Omega^\times`$ satisfy $`v_B(z)^{n_1}=v_B(q)^{a_1}`$ and $`v_B(w)^{n_2}=v_B(q)^{a_2}`$ with $`n_1,n_2\ge1`$ and $`a_1,a_2\in\mathbb Z`$, then $`v_B(zw)^{n_1n_2}=v_B(z)^{n_1n_2}v_B(w)^{n_1n_2}=v_B(q)^{a_1n_2+a_2n_1}`$, so well-definedness gives $`f(zw)=(a_1n_2+a_2n_1)/(n_1n_2)=a_1/n_1+a_2/n_2=f(z)+f(w)`$; moreover $`v_B(1)^1=1=v_B(q)^0`$ gives $`f(1)=0`$. It satisfies the defining condition of the rational order for every uniformiser $`\pi_0`$ (equivalently, by the above, for $`q`$). For $`n'\ge1`$: if $`v_B(z)^{n'}=v_B(q)^{a'}`$ then $`n'f(z)=a'`$ by well-definedness. Conversely, if $`n'f(z)=a'`$ with $`f(z)=a/n`$, then $`v_B(z)^{nn'}=v_B(q)^{an'}=v_B(q)^{a'n}`$, and $`v_B(z)^{n'}=v_B(q)^{a'}`$ because the value group is torsion-free. For $`n'=0`$ both sides say $`a'=0`$. Since a homomorphism with the defining property exists, $`\mathrm{ord}_B`$ is one such homomorphism. With $`z=q`$, $`n'=1`$, $`a'=1`$ we get $`\mathrm{ord}_B(q)=1`$. With $`n'=1`$, $`a'=0`$ we get that $`\mathrm{ord}_B(z)=0`$ implies $`v_B(z)=1`$. $`\square`$

**Step 1 (coordinates).** Let $`V=O\kappa(\tau)\subseteq M[\ell]`$. It is a finite $`\mathbb F_\ell`$-vector space, since $`M`$ is finite and $`\ell V=0`$. Choose a basis $`b_1,\dots,b_{d_V}`$ of $`V`$ over $`\mathbb F_\ell`$, with coordinate forms $`\beta_1,\dots,\beta_{d_V}`$, so that $`w=\sum_i\beta_i(w)b_i`$ for $`w\in V`$. Choose a complement of $`V`$ in $`M[\ell]`$ and extend each $`\beta_i`$ by zero on it, obtaining $`\mathbb F_\ell`$-linear forms $`\lambda_i\colon M[\ell]\to\mathbb F_\ell`$ with $`\lambda_i|_V=\beta_i`$. (If $`\kappa(\tau)=0`$ there is nothing to prove; the argument below also covers this case with $`d_V=0`$.)

**Step 2 (Hilbert 90).** Fix $`i`$ and define $`f_i\colon G_{N\ell}\to\Omega^\times`$ by $`f_i(g)=\zeta^{\lambda_i(\kappa(g))}`$. For $`g,h\in G_{N\ell}`$, Claim 1 gives $`\kappa(gh)=\kappa(g)+\chi(g)\kappa(h)=\kappa(g)+\kappa(h)`$, so $`f_i(gh)=f_i(g)f_i(h)`$. Moreover $`g`$ fixes $`\mu_\ell\subseteq\mu_{N\ell}`$, so $`f_i(gh)=f_i(g)\,g(f_i(h))`$. Since $`\kappa`$ is locally constant, $`f_i`$ is continuous for the discrete topology on $`\Omega^\times`$. Let $`K=\Omega^{G_{N\ell}}`$. Since $`G_{N\ell}`$ is closed, $`\mathrm{Gal}(\Omega/K)=G_{N\ell}`$ by infinite Galois theory. By [Hilbert's Theorem 90](../library/serre_galois_cohomology/assets/lib_hilbert90_multiplicative.md) there is $`r_i\in\Omega^\times`$ with

```math
\zeta^{\lambda_i(\kappa(g))}=g(r_i)/r_i\qquad(g\in G_{N\ell}).
```

Put $`y_i=r_i^\ell`$. For $`g\in G_{N\ell}`$ we get $`g(y_i)/y_i=\zeta^{\ell\lambda_i(\kappa(g))}=1`$, so $`y_i`$ is fixed by $`G_{N\ell}`$.

**Step 3 (the Artin law).** By [surjectivity of the cyclotomic character](grh_cyc_char_mod_surjective.md), choose $`s\colon U\to G`$ with $`\bar\chi_{N\ell}(s(u))=u`$. Apply [the Artin law for the component](grh_artin_law_component.md) with $`m=\ell`$, $`y=y_i`$, the section $`s`$, and the given $`N,\ell,e,q,\nu,O,\psi,a,B,\phi,x`$. Its hypotheses hold:

- $`O`$ carries the structure of an $`\ell`$-adic integer ring, and $`x\in Z^1_{\psi,e,\nu}`$.
- $`\gcd(\ell,a)=1`$ and $`a\equiv1\pmod N`$; $`v_B(q)<1`$ and $`\phi`$ is a $`q`$-Frobenius at $`B`$.
- $`q\equiv1\pmod{N\ell}`$ and $`\ell x(g)=0`$ for all $`g`$.
- $`y_i`$ is fixed by $`G_{N\ell}`$ (Step 2).

It remains to check the condition at a valuation subring $`A`$ with $`v_A(\ell)=v_A(q)=1`$. By the hypothesis of the statement (since $`v_A(q)=1`$), either $`x(g)=0`$ for all $`g\in D_A`$, which is the second alternative, or $`v_A(r')<1`$ for no $`r'\in T`$. In the latter case take $`r=r_i`$. Then $`v_A(y_i/r_i^\ell)=v_A(1)=1`$. For $`g\in I_A\cap G_{N\ell}`$ we have $`g\in G_N`$, $`v_A(\ell)=1`$, $`g\in I_A`$, and $`\neg(v_A(r')<1)`$ for all $`r'\in T`$. So $`g`$ lies in the set $`I^{(T)}_{N,\ell}`$ of [cyclotomic elements in inertia away](../definitions/grh_inertia_off.md) from $`T`$, on which $`\kappa`$ [vanishes](../definitions/grh_vanishing_cocycles.md). Hence $`g(r_i)/r_i=\zeta^{\lambda_i(0)}=1`$, which is the first alternative.

The Artin law gives $`k_i\colon U\to\mathbb Z`$ with $`\mathrm{ord}_B(s(u)(y_i))=k_i(u)`$ for all $`u`$, and $`c_i\,d=0`$, where

```math
c_i=\sum_{u\in U}k_i(u)\,\tilde u^{e}\psi(\tilde u)\in O.
```

If $`c_i`$ were a unit of $`O`$, then $`d=c_i^{-1}c_id=0`$, contrary to the hypothesis. Hence $`c_i\in\mathfrak m_O`$ for every $`i`$.

**Step 4 (local computation at $`B`$).** Since $`\Omega`$ is algebraically closed, choose $`\pi\in\Omega`$ with $`\pi^\ell=q`$. Then $`\tau(\pi)^\ell=\tau(q)=q`$, so $`\tau(\pi)/\pi`$ is an $`\ell`$-th root of unity: $`\tau(\pi)/\pi=\zeta^j`$ for a unique $`j\in\mathbb F_\ell`$. Fix $`u\in U`$ and put $`\tau_u=s(u)^{-1}\tau s(u)`$. By Claim 4 and normality, $`\tau_u\in G_{N\ell}`$, and $`s(u)\tau_u=\tau s(u)`$.

*(a) $`\tilde u\,\beta_i(\kappa(\tau_u))=j\,k_i(u)`$ in $`\mathbb F_\ell`$ for each $`i`$.* By Claim 2 (with $`g=s(u)^{-1}`$), $`\kappa(\tau_u)=\chi(s(u))^{-1}\kappa(\tau)\in V`$, so $`\lambda_i(\kappa(\tau_u))=\beta_i(\kappa(\tau_u))`$. Put $`w=s(u)(r_i)`$. Applying $`s(u)`$ to Step 2 at $`g=\tau_u`$, and using that $`s(u)`$ acts on $`\mu_\ell\subseteq\mu_{N\ell}`$ by $`\omega\mapsto\omega^{\tilde u}`$, we get

```math
\frac{\tau(w)}{w}=s(u)\Bigl(\frac{\tau_u(r_i)}{r_i}\Bigr)=\zeta^{\tilde u\,\beta_i(\kappa(\tau_u))}.
```

On the other hand $`\mathrm{ord}_B(w^\ell)=\mathrm{ord}_B(s(u)(y_i))=k_i(u)`$. Put $`\eta=w\,\pi^{-k_i(u)}`$. By additivity and Claim 5, $`\mathrm{ord}_B(\eta^\ell)=k_i(u)-k_i(u)\mathrm{ord}_B(q)=0`$, so $`v_B(\eta)^\ell=v_B(\eta^\ell)=1`$ and hence $`v_B(\eta)=1`$. Thus $`\eta`$ is a unit of $`B`$. Since $`\tau\in I_B`$, we have $`v_B(\tau(\eta)-\eta)<1`$, that is, $`\tau(\eta)/\eta\equiv1\pmod{\mathfrak m_B}`$. Therefore

```math
\frac{\tau(w)}{w}=\Bigl(\frac{\tau(\pi)}{\pi}\Bigr)^{k_i(u)}\frac{\tau(\eta)}{\eta}\equiv\zeta^{j k_i(u)}\pmod{\mathfrak m_B}.
```

So the $`\ell`$-th roots of unity $`\zeta^{\tilde u\beta_i(\kappa(\tau_u))}`$ and $`\zeta^{jk_i(u)}`$ are congruent modulo $`\mathfrak m_B`$. By Claim 3 they are equal, and since $`\zeta`$ is primitive, $`\tilde u\,\beta_i(\kappa(\tau_u))=jk_i(u)`$ in $`\mathbb F_\ell`$.

*(b) The identity for $`\kappa(\tau)`$.* By Claim 2, $`\kappa(\tau)=\chi(s(u))\kappa(\tau_u)`$. Since $`\kappa(\tau_u)\in M[\ell]`$, Claim 1 gives $`\kappa(\tau)=\tilde u^{e}\psi(\tilde u)\cdot\tilde u\,\kappa(\tau_u)`$. Expanding $`\kappa(\tau_u)\in V`$ in the basis and using (a),

```math
\kappa(\tau)=\tilde u^{e}\psi(\tilde u)\sum_{i=1}^{d_V} k_i(u)\,(j\,b_i)\qquad(u\in U),
```

where $`jb_i\in V`$ is the $`\mathbb F_\ell`$-multiple and the integers $`k_i(u)`$ act through $`\mathbb Z\to O`$.

**Step 5 (summation).** Sum the identity of Step 4(b) over the $`|U|=\varphi(N\ell)`$ elements $`u\in U`$ and exchange the sums:

```math
\varphi(N\ell)\,\kappa(\tau)=\sum_{i=1}^{d_V}\Bigl(\sum_{u\in U}k_i(u)\tilde u^{e}\psi(\tilde u)\Bigr)(j\,b_i)=\sum_{i=1}^{d_V}c_i\,(j\,b_i).
```

Each $`jb_i`$ lies in $`V=O\kappa(\tau)`$, say $`jb_i=o_i\kappa(\tau)`$ with $`o_i\in O`$. So the right-hand side is $`y\kappa(\tau)`$ with $`y=\sum_ic_io_i\in\mathfrak m_O`$, because each $`c_i\in\mathfrak m_O`$ (Step 3). Hence $`(\varphi(N\ell)-y)\kappa(\tau)=0`$. By hypothesis $`\varphi(N\ell)`$ is a unit of $`O`$. If $`\varphi(N\ell)-y`$ were not a unit, it would lie in $`\mathfrak m_O`$, and so would $`\varphi(N\ell)=(\varphi(N\ell)-y)+y`$, which is impossible. So $`\varphi(N\ell)-y`$ is a unit, and $`\kappa(\tau)=0`$. $`\blacksquare`$

## Formalization

```lean
lemma reciprocity_mod_ell [Finite M] (hN : IsUnit ((N * l).totient : O)) (hq' : q ≡ 1 [MOD N * l])
    (hM : l • x = 0) {κ T} (hκ :
  κ ∈ vanishingCocycles (cycPowDirichlet l (e + 1) ψ) M (inertiaOff N l T)) (hK : ∀ g, l • κ g = 0)
  (hτ : τ ∈ inertiaGroup _ B) (H : ∀ A, A.valuation (q : Ω) = 1 → (∀ r ∈ T, ¬A.valuation r < 1) ∨
  ∀ g ∈ decompGroup _ A, x g = 0) (h0 : (2 * (a ^ e - 1) : O) • x φ ≠ 0) : κ τ = 0 :=
```
