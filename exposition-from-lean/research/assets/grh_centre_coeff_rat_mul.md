---
type: lemma
title: "Central Fourier coefficients at a rational translate change the index by congruence"
status: draft
source:
  kind: note
depends_on: [lib_adele_ring_self_dual, lib_haar_measure_uniqueness]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_gamma, grh_splitting, grh_k_adelic, grh_g_of_mat, grh_std_add_char, grh_to_adele_2, grh_g, grh_g_mat, grh_to_unitary, grh_std_form_2, grh_rat_embed, grh_a]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.centreCoeff_rat_mul"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "107-112"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with signs $`s,s_0`$, let $`W,W_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of these signs, with [rational subgroup](../definitions/grh_space_gamma.md) $`\Gamma_W\subseteq G(E,s)`$, and let $`H\in\mathrm{Spl}_p(W,W_0)`$ be a [splitting](../definitions/grh_splitting.md) with [adelic isotropic frame](../definitions/grh_k_adelic.md) $`\tilde k`$. Put $`\tilde l=\tilde k^*J_{s,\mathbb A}`$, let $`\mathsf z_H(N)`$ be the [element with matrix](../definitions/grh_g_of_mat.md) $`1+\tilde k(N-N^*)\tilde l`$, and for $`f\colon G(E,s)\to\mathbb C`$, $`T\in\mathrm{Mat}_{p\times p}(E)`$, $`g\in G(E,s)`$ let

```math
f^H_T(g)=\int_{\mathrm{Mat}_{p\times p}(\mathbb A_E)/\mathrm{Mat}_{p\times p}(E)}\psi_E\bigl(\mathrm{tr}(\iota(T)\hat N)\bigr)\,f\bigl(\mathsf z_H(\hat N)g\bigr)\,dq
```

(Haar probability measure, $`\hat N`$ a chosen representative, $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md), $`\iota`$ the [diagonal embedding](../definitions/grh_to_adele_2.md)).

Let $`f`$ be continuous with $`f(\gamma g)=f(g)`$ for all $`\gamma\in\Gamma_W`$, $`g\in G(E,s)`$. Let $`T\in\mathrm{Mat}_{p\times p}(E)`$, $`\gamma\in\Gamma_W`$ and $`c\in\mathrm{Mat}_{p\times p}(E)`$ with $`\mathrm{mat}(\gamma)\tilde k=\tilde k\,\iota(c)`$, where $`\mathrm{mat}(\gamma)`$ is the [underlying adelic matrix](../definitions/grh_g_mat.md) of $`\gamma`$. Then for every $`g\in G(E,s)`$,

```math
f^H_T(\gamma g)=f^H_{c^*Tc}(g).
```

## Proof

Throughout, $`J=J_W\in\mathrm{Mat}_n(E)`$ and $`x=x_W\in\mathrm{GL}_n(\mathbb A_E)`$ are the data of $`W`$, so $`x^*\iota(J)x=J_{s,\mathbb A}`$; $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ are the frames of $`H`$, with $`k^*Jk=0`$ and $`l^*Jk=1_p`$; $`\tilde k=x^{-1}\iota(k)`$ and $`\tilde l=\tilde k^*J_{s,\mathbb A}`$. For $`g\in G(E,s)`$ write $`\mathrm{mat}(g)\in\mathrm{Mat}_n(\mathbb A_E)`$ for its [adelic matrix](../definitions/grh_g_mat.md). Through the [identification](../definitions/grh_to_unitary.md) of $`G(E,s)`$ with $`U(J_{s,\mathbb A})`$, $`\mathrm{mat}`$ is injective and multiplicative, and $`\mathrm{mat}(g)^*J_{s,\mathbb A}\mathrm{mat}(g)=J_{s,\mathbb A}`$. Put $`\Lambda=\iota(\mathrm{Mat}_p(E))\subseteq\mathrm{Mat}_p(\mathbb A_E)`$, let $`Q=\mathrm{Mat}_p(\mathbb A_E)/\Lambda`$ with projection $`\pi`$, and let $`\mu`$ be the Haar probability measure on $`Q`$. Put $`a=\iota(c)`$.

**Claim 0 (conventions).** (i) $`\iota`$ is an injective ring homomorphism with $`\iota(\bar t)=\overline{\iota(t)}`$ for $`t\in E`$. Applied entrywise, it satisfies $`\iota(XY)=\iota(X)\iota(Y)`$, $`\iota(X+Y)=\iota(X)+\iota(Y)`$, $`\iota(X^*)=\iota(X)^*`$ and $`\mathrm{tr}\iota(X)=\iota(\mathrm{tr}X)`$. (ii) $`J_{s,\mathbb A}^*=J_{s,\mathbb A}`$. (iii) $`(AB)^*=B^*A^*`$ and $`(A^*)^*=A`$ for matrices over $`\mathbb A_E`$.

*Proof.* (i) $`\iota`$ [↗](../definitions/grh_to_adele_2.md) is a ring homomorphism from a field to a nonzero ring, so it is injective. At an infinite place, $`\Phi_w(\bar t)=\overline{\Phi_w(t)}`$ because $`E`$ is a CM field: complex conjugation induces the same automorphism of $`E`$ under every complex embedding. At the finite places the involution of $`\mathbb A_{E,f}`$ is the one induced by CM conjugation, so it extends conjugation on $`E`$. The matrix identities follow entrywise because $`\iota`$ is a ring homomorphism compatible with the involution. (ii) The entries of the [standard form](../definitions/grh_std_form_2.md) are $`s_i\in\{\pm1\}`$ at the infinite places and $`1`$ at the finite part, and these are fixed by the involution. (iii) holds because the involution of $`\mathbb A_E`$ is a ring automorphism of order $`2`$ and $`\mathbb A_E`$ is commutative. $`\square`$

**Claim 1 (frame identities).** (a) $`x^{-*}J_{s,\mathbb A}=\iota(J)x`$, and $`x^{-*}J_{s,\mathbb A}x^{-1}=\iota(J)`$. (b) $`J^*=J`$. (c) $`\tilde l\tilde k=0`$. (d) For $`\hat l=x^{-1}\iota(l)`$, we have $`\hat l^*J_{s,\mathbb A}\tilde k=1_p`$.

*Proof.* (a) Multiply the Gram condition $`x^*\iota(J)x=J_{s,\mathbb A}`$ of the [space](../definitions/grh_space_2.md) $`W`$ on the left by $`x^{-*}=(x^*)^{-1}`$. This gives the first identity; multiplying on the right by $`x^{-1}`$ gives the second. (b) By (a) and Claim 0, $`\iota(J^*)=\iota(J)^*=(x^{-*}J_{s,\mathbb A}x^{-1})^*=(x^{-1})^*J_{s,\mathbb A}^*(x^{-*})^*=x^{-*}J_{s,\mathbb A}x^{-1}=\iota(J)`$, and $`\iota`$ is injective. (c) $`\tilde l\tilde k=\iota(k)^*x^{-*}J_{s,\mathbb A}x^{-1}\iota(k)=\iota(k^*)\iota(J)\iota(k)=\iota(k^*Jk)=0`$ by the [splitting](../definitions/grh_splitting.md) condition $`k^*Jk=0`$. (d) The same computation gives $`\hat l^*J_{s,\mathbb A}\tilde k=\iota(l^*Jk)=\iota(1_p)=1_p`$. $`\square`$

**Claim 2 (the centre map).** For $`N\in\mathrm{Mat}_p(\mathbb A_E)`$ put $`m(N)=1+\tilde k(N-N^*)\tilde l`$. (a) $`m(N)^*J_{s,\mathbb A}m(N)=J_{s,\mathbb A}`$, so $`\mathsf z_H(N)`$ is a well-defined [element](../definitions/grh_g_of_mat.md) of $`G(E,s)`$. (b) $`\mathsf z_H(N+N')=\mathsf z_H(N)\mathsf z_H(N')`$, $`\mathsf z_H(0)=1`$ and $`\mathsf z_H(-N)=\mathsf z_H(N)^{-1}`$. (c) $`N\mapsto\mathsf z_H(N)`$ is continuous into $`G(E,s)`$.

*Proof.* Write $`Y=N-N^*`$, so $`Y^*=-Y`$. (a) By Claim 0, $`\tilde l^*=J_{s,\mathbb A}\tilde k`$. Hence

```math
m(N)^*J_{s,\mathbb A}m(N)=(1+J_{s,\mathbb A}\tilde kY^*\tilde k^*)J_{s,\mathbb A}(1+\tilde kY\tilde k^*J_{s,\mathbb A}) .
```

Expanding, this equals $`J_{s,\mathbb A}+J_{s,\mathbb A}\tilde k(Y+Y^*)\tilde k^*J_{s,\mathbb A}+J_{s,\mathbb A}\tilde kY^*(\tilde l\tilde k)Y\tilde l`$. The middle term vanishes since $`Y+Y^*=0`$, and the last term vanishes by Claim 1(c). (b) We have $`m(N)m(N')=1+\tilde k(Y+Y')\tilde l+\tilde kY(\tilde l\tilde k)Y'\tilde l=m(N+N')`$ by Claim 1(c), with $`Y'=N'-N'^*`$, and $`m(0)=1`$. Since $`\mathrm{mat}`$ is injective and multiplicative, $`\mathsf z_H`$ is a homomorphism from $`(\mathrm{Mat}_p(\mathbb A_E),+)`$ to $`G(E,s)`$, which gives all three identities. (c) The entries of $`m(N)`$ are polynomials in the entries of $`N`$ and of $`N^*`$. Conjugation is continuous on $`\mathbb A_E`$ (complex conjugation at the infinite places, and an automorphism of the topological ring $`\mathbb A_{E,f}`$ at the finite part). So $`N\mapsto m(N)`$ is continuous. By (b), $`N\mapsto m(N)^{-1}=m(-N)`$ is continuous as well. Each component of $`G(E,s)`$ [↗](../definitions/grh_g.md) carries the topology of a group of invertible matrices, that is, the topology of the pair $`(g,g^{-1})`$. Hence $`N\mapsto\mathsf z_H(N)`$ is continuous. $`\square`$

**Claim 3 (rational centre elements are rational).** For $`X\in\mathrm{Mat}_p(E)`$, $`\mathsf z_H(\iota(X))\in\Gamma_W`$.

*Proof.* Put $`Y=X-X^*\in\mathrm{Mat}_p(E)`$, so $`Y^*=-Y`$ and $`\iota(X)-\iota(X)^*=\iota(Y)`$ by Claim 0. By Claim 1(a), $`\tilde l=\iota(k)^*x^{-*}J_{s,\mathbb A}=\iota(k^*)\iota(J)x`$. Hence

```math
m(\iota(X))=1+x^{-1}\iota(k)\iota(Y)\iota(k^*J)x=x^{-1}\iota(u)x,\qquad u=1_n+kYk^*J\in\mathrm{Mat}_n(E).
```

We have $`(kYk^*J)^2=kY(k^*Jk)Yk^*J=0`$, so $`u(1_n-kYk^*J)=(1_n-kYk^*J)u=1_n`$ and $`u\in\mathrm{GL}_n(E)`$. Using $`J^*=J`$ (Claim 1(b)), $`Y^*=-Y`$ and $`k^*Jk=0`$, we get

```math
u^*Ju=(1+JkY^*k^*)J(1+kYk^*J)=J+Jk(Y+Y^*)k^*J+JkY^*(k^*Jk)Yk^*J=J .
```

So $`u\in U(J)(E)`$. Its image under the [rational embedding](../definitions/grh_rat_embed.md) is the element of $`G(E,s)`$ with matrix $`x^{-1}\iota(u)x=m(\iota(X))`$. Since $`\mathrm{mat}`$ is injective, this element is $`\mathsf z_H(\iota(X))`$, which therefore lies in the range $`\Gamma_W`$ ([rational subgroup](../definitions/grh_space_gamma.md)). $`\square`$

**Claim 4 (the integrands).** For $`S\in\mathrm{Mat}_p(E)`$ and $`h\in G(E,s)`$ put $`F_{S,h}(N)=\psi_E(\mathrm{tr}(\iota(S)N))\,f(\mathsf z_H(N)h)`$ on $`\mathrm{Mat}_p(\mathbb A_E)`$. Then $`F_{S,h}`$ is continuous and $`\Lambda`$-periodic. Hence it descends to a continuous function $`\bar F_{S,h}`$ on $`Q`$ with $`\bar F_{S,h}(\pi(N))=F_{S,h}(N)`$, and

```math
f^H_S(h)=\int_Q\bar F_{S,h}\,d\mu ,
```

whatever representatives $`\hat N`$ are chosen.

*Proof.* By the [Relation to the standard definition](../definitions/grh_std_add_char.md) ($`E`$ is totally complex), $`\psi_E`$ is the standard additive character of the adele ring of $`E`$, and $`\iota`$ is the diagonal embedding. By [the self-duality theorem for the adeles](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md), part 1, $`\psi_E`$ is continuous and $`\psi_E(\iota(t))=1`$ for every $`t\in E`$. Continuity of $`F_{S,h}`$: the maps $`N\mapsto\mathrm{tr}(\iota(S)N)`$ (ring operations of $`\mathbb A_E`$), $`\psi_E`$, $`N\mapsto\mathsf z_H(N)h`$ (Claim 2(c) and continuity of multiplication in $`G(E,s)`$) and $`f`$ are all continuous. Periodicity: let $`X\in\mathrm{Mat}_p(E)`$. By additivity of $`\psi_E`$, Claim 0 and Claim 2(b),

```math
F_{S,h}(\iota(X)+N)=\psi_E\bigl(\iota(\mathrm{tr}(SX))\bigr)\,\psi_E(\mathrm{tr}(\iota(S)N))\,f\bigl(\mathsf z_H(\iota(X))\,\mathsf z_H(N)h\bigr)=F_{S,h}(N).
```

Here the first factor is $`1`$, and $`f(\mathsf z_H(\iota(X))g')=f(g')`$ by Claim 3 and the $`\Gamma_W`$-invariance of $`f`$. Thus $`F_{S,h}`$ is constant on cosets of $`\Lambda`$, and $`\bar F_{S,h}`$ is well defined. It is continuous because $`\bar F_{S,h}\circ\pi=F_{S,h}`$ is continuous and $`\pi`$ is a quotient map. The integrand in the definition of $`f^H_S(h)`$ is $`q\mapsto F_{S,h}(\hat N)`$ with $`\pi(\hat N)=q`$, and this equals $`\bar F_{S,h}(q)`$. $`\square`$

**Claim 5 ($`c`$ is invertible).** $`c\in\mathrm{GL}_p(E)`$, and $`a^{-1}=\iota(c^{-1})`$.

*Proof.* Let $`\hat l`$ be as in Claim 1(d) and put $`L=\hat l^*J_{s,\mathbb A}\mathrm{mat}(\gamma)^{-1}\tilde k\in\mathrm{Mat}_p(\mathbb A_E)`$. By hypothesis $`\mathrm{mat}(\gamma)\tilde k=\tilde ka`$, so

```math
La=\hat l^*J_{s,\mathbb A}\mathrm{mat}(\gamma)^{-1}\mathrm{mat}(\gamma)\tilde k=\hat l^*J_{s,\mathbb A}\tilde k=1_p
```

by Claim 1(d). Taking determinants over the commutative ring $`\mathbb A_E`$ gives $`\det L\cdot\iota(\det c)=1`$. So $`\iota(\det c)\ne0`$, and therefore $`\det c\ne0`$. Hence $`c`$ is invertible over $`E`$, and $`\iota(c^{-1})a=\iota(1_p)=1_p`$. $`\square`$

**Claim 6 (commutation with the centre).** For every $`M\in\mathrm{Mat}_p(\mathbb A_E)`$, $`\gamma\,\mathsf z_H(M)=\mathsf z_H(aMa^*)\,\gamma`$.

*Proof.* Write $`\Gamma=\mathrm{mat}(\gamma)`$, so $`\Gamma\tilde k=\tilde ka`$ and $`\Gamma^*J_{s,\mathbb A}\Gamma=J_{s,\mathbb A}`$. Then

```math
a^*\tilde l\,\Gamma=(\tilde ka)^*J_{s,\mathbb A}\Gamma=(\Gamma\tilde k)^*J_{s,\mathbb A}\Gamma=\tilde k^*\Gamma^*J_{s,\mathbb A}\Gamma=\tilde k^*J_{s,\mathbb A}=\tilde l .
```

Since $`(aMa^*)^*=aM^*a^*`$, we get

```math
m(aMa^*)\,\Gamma=\Gamma+\tilde ka(M-M^*)(a^*\tilde l\,\Gamma)=\Gamma+\Gamma\tilde k(M-M^*)\tilde l=\Gamma\,m(M).
```

By injectivity and multiplicativity of $`\mathrm{mat}`$, this is the claimed identity. $`\square`$

**Claim 7 (change of variables).** Let $`\varphi(M)=aMa^*`$ on $`\mathrm{Mat}_p(\mathbb A_E)`$. For every continuous $`\Lambda`$-periodic $`F`$ with induced function $`\bar F`$ on $`Q`$,

```math
\int_Q\overline{F\circ\varphi}\,d\mu=\int_Q\bar F\,d\mu ,
```

where $`F\circ\varphi`$ is again continuous and $`\Lambda`$-periodic.

*Proof.* $`\varphi`$ is additive and continuous. It is bijective with continuous inverse $`\varphi'(M)=a'Ma'^*`$, where $`a'=\iota(c^{-1})=a^{-1}`$ (Claim 5). By Claim 0, $`\varphi(\iota(X))=\iota(cXc^*)`$ and $`\varphi'(\iota(X))=\iota(c^{-1}Xc^{-*})`$, so $`\varphi(\Lambda)=\Lambda`$. Hence $`F\circ\varphi`$ is $`\Lambda`$-periodic and continuous. Moreover $`\varphi`$ induces a group automorphism $`\bar\varphi`$ of $`Q`$ with $`\bar\varphi\circ\pi=\pi\circ\varphi`$, whose inverse is induced by $`\varphi'`$. Both $`\bar\varphi`$ and $`\bar\varphi^{-1}`$ are continuous, because $`\bar\varphi\circ\pi`$ and $`\bar\varphi^{-1}\circ\pi`$ are continuous and $`\pi`$ is a quotient map. Now $`Q\cong(\mathbb A_E/E)^{p\times p}`$ is a compact Hausdorff abelian group ([self-duality theorem](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md), part 3), and $`\bar\varphi`$ is an isomorphism of locally compact groups. By [existence and uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), $`\bar\varphi_*\mu=\kappa\mu`$ for some $`\kappa>0`$. Evaluating on $`Q`$ gives $`\kappa=\mu(\bar\varphi^{-1}(Q))=1`$, so $`\bar\varphi_*\mu=\mu`$. Finally $`\overline{F\circ\varphi}=\bar F\circ\bar\varphi`$, since both send $`\pi(M)`$ to $`F(\varphi(M))`$. Hence $`\int_Q\bar F\circ\bar\varphi\,d\mu=\int_Q\bar F\,d(\bar\varphi_*\mu)=\int_Q\bar F\,d\mu`$. The function $`\bar F`$ is continuous on a compact space, hence bounded and Borel, so all integrals exist. $`\square`$

**Conclusion.** Fix $`g\in G(E,s)`$ and let $`M\in\mathrm{Mat}_p(\mathbb A_E)`$. By Claim 6 and the $`\Gamma_W`$-invariance of $`f`$ (recall $`\gamma\in\Gamma_W`$),

```math
f\bigl(\mathsf z_H(aMa^*)\gamma g\bigr)=f\bigl(\gamma\,\mathsf z_H(M)g\bigr)=f(\mathsf z_H(M)g).
```

By the cyclicity of the trace and Claim 0, $`\mathrm{tr}(\iota(T)aMa^*)=\mathrm{tr}(a^*\iota(T)aM)=\mathrm{tr}(\iota(c^*Tc)M)`$. Therefore

```math
F_{T,\gamma g}(\varphi(M))=\psi_E(\mathrm{tr}(\iota(c^*Tc)M))\,f(\mathsf z_H(M)g)=F_{c^*Tc,g}(M)\qquad\text{for all }M .
```

Note that $`c^*Tc\in\mathrm{Mat}_p(E)`$. By Claim 4 (twice) and Claim 7 applied to $`F=F_{T,\gamma g}`$,

```math
f^H_{c^*Tc}(g)=\int_Q\bar F_{c^*Tc,g}\,d\mu=\int_Q\overline{F_{T,\gamma g}\circ\varphi}\,d\mu=\int_Q\bar F_{T,\gamma g}\,d\mu=f^H_T(\gamma g).
```

$`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L107-L112)

```lean
lemma centreCoeff_rat_mul T {γ} (hγ : γ ∈ W.Γ) c (h : H.ActsOnFrame γ (c.map toAdele)) g :
  H.centreCoeff T D (γ * g) =
  H.centreCoeff (cᴴ * T * c) D g :=
```
