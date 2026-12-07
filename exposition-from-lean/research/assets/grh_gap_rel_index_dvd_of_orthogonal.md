---
type: lemma
title: "Local duality bound for relative indices of crystalline cocycles"
status: draft
source:
  kind: note
depends_on: [grh_crys_cocycles_finrank_eq, grh_exists_has_jumps, grh_jump_eq_of_pairing, grh_crys_cocycles_eventually_eq_pow_smul, lib_finite_local_galois_cohomology]
uses_definitions: [grh_over_gp, grh_is_pot_crys, grh_crys_cocycles, grh_z1, grh_b2, grh_zmod_pow_to_units, grh_jump, grh_has_jumps]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsPotCrys.relIndex_dvd_of_orthogonal"
  module: "Lib.ClassField.LocalDuality.CrystallineDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/LocalDuality/CrystallineDuality.lean"
  lines: "61-132"
---

## Statement

Let $`\ell`$ be a prime, let $`R`$ be an $`\ell`$-adic integer ring, and let $`\Gamma`$ be a topological group that is a [group](../definitions/grh_over_gp.md) over $`G_\ell`$ whose homomorphism $`j\colon\Gamma\to G_\ell`$ is an open embedding. Let $`L`$ and $`L'`$ be Galois lattices over $`R`$ for $`\Gamma`$, with representations $`\rho`$ and $`\rho'`$, both [potentially crystalline](../definitions/grh_is_pot_crys.md). Let $`b\colon L'\to\mathrm{Hom}_{\mathbb Z_\ell}(L,\mathbb Z_\ell)`$ be a $`\mathbb Z_\ell`$-linear isomorphism with $`b(\rho'(g)x)(\rho(g)y)=\chi(g)\,b(x)(y)`$ for all $`g,x,y`$, where $`\chi`$ is the cyclotomic character of $`\Gamma`$.

Let $`m\in\mathbb N`$, let $`V`$ be a finite discrete $`\mathbb Z_\ell[\Gamma]`$-module with representation $`\rho_V`$, and let $`q\colon L\to V`$ be additive, $`\mathbb Z_\ell`$-linear, surjective and equivariant ($`q(\rho(g)x)=\rho_V(g)q(x)`$), with kernel $`\ell^mL`$ (the $`\ell^m`$-multiples). Let $`\mathcal A=\{q\circ c:c\in Z^1_f(L)\}`$ be the image of the [crystalline cocycles](../definitions/grh_crys_cocycles.md) of $`L`$. Let $`S`$ be an additive subgroup of the functions $`\Gamma\to V`$ and $`H`$ an additive subgroup of the functions $`\Gamma\to L'`$. Assume that $`\mathcal A\cup S\subseteq Z^1(\rho_V)`$ (the [continuous cocycles](../definitions/grh_z1.md)), and that every $`s\in\mathcal A\cup S`$ lifts to some $`a\colon\Gamma\to L`$ with $`q\circ a=s`$ such that for every $`c\in H`$ the function
```math
(g,h)\longmapsto\zeta_{\ell^m}^{\,b(\rho'(g)c(h))(a(g))\bmod\ell^m}
```
lies in $`B^2(\rho_{\Omega^\times}\circ j)`$, the [continuous](../definitions/grh_b2.md) $`2`$-coboundaries of the representation on the units $`\Omega^\times=\overline{\mathbb Q}_\ell^{\times}`$ pulled back along $`j`$, where $`a\mapsto\zeta_{\ell^m}^a`$ is the [chosen embedding](../definitions/grh_zmod_pow_to_units.md) of $`\mathbb Z_\ell/\ell^m`$ into the units. Then the relative index $`[S:S\cap\mathcal A]`$ divides $`[Z^1_f(L'):H\cap Z^1_f(L')]`$.

## Proof

**Conventions.** Write $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, $`\Omega=\overline{\mathbb Q}_\ell`$, and $`n=[G_\ell:j(\Gamma)]`$. In this proof we write $`\Omega^\times`$ multiplicatively. Then a function $`f\colon\Gamma\times\Gamma\to\Omega^\times`$ lies in $`B^2(\rho_{\Omega^\times}\circ j)`$ exactly when there is a continuous $`\varphi\colon\Gamma\to\Omega^\times`$ with $`f(g,h)=j(g)(\varphi(h))\,\varphi(gh)^{-1}\varphi(g)`$ for all $`g,h`$. Put $`e(a)=\zeta_{\ell^m}^{\,a\bmod\ell^m}`$ for $`a\in\mathbb Z_\ell`$. By the [chosen embedding](../definitions/grh_zmod_pow_to_units.md), $`e\colon\mathbb Z_\ell\to\mu_{\ell^m}`$ is a homomorphism with kernel exactly $`\ell^m\mathbb Z_\ell`$, and $`e(a)=e(1)^a`$. The cyclotomic character satisfies $`j(g)(\zeta)=\zeta^{\chi(g)}`$ for every $`\ell`$-power root of unity $`\zeta`$, so

```math
j(g)\bigl(e(a)\bigr)=e\bigl(\chi(g)a\bigr)\qquad(g\in\Gamma,\ a\in\mathbb Z_\ell).
```

All indices below are cardinalities of quotient groups. The assertion is a divisibility of natural numbers in which an infinite index is read as $`0`$, as in the formalization. So if $`[Z^1_f(L'):H\cap Z^1_f(L')]`$ is infinite there is nothing to prove, and from Step 7 on we assume it is finite.

**Step 1 (local field and ranks).** The group $`j(\Gamma)`$ is an open subgroup of the profinite group $`G_\ell`$. By infinite Galois theory, $`j(\Gamma)=G_K=\mathrm{Gal}(\Omega/K)`$ for the fixed field $`K`$, and $`[K:\mathbb Q_\ell]=[G_\ell:G_K]=n`$. Since $`j`$ is an open embedding, it is a homeomorphism onto $`G_K`$. So $`j`$ identifies $`\Gamma`$ with $`G_K`$ as topological groups, and $`\Omega`$ with an algebraic closure $`\bar K`$ of $`K`$. Under this identification, continuous cochains, cocycles and coboundaries of $`\Gamma`$ (as in the definitions of $`Z^1`$ [↗](../definitions/grh_z1.md) and $`B^2`$ [↗](../definitions/grh_b2.md)) are the usual continuous ones for $`G_K`$.

The ring $`R`$ is finite free over $`\mathbb Z_\ell`$, so the lattices $`L`$ and $`L'`$ are finite free over $`\mathbb Z_\ell`$. Let $`d=\mathrm{rk}_{\mathbb Z_\ell}L`$. Since $`b`$ is a $`\mathbb Z_\ell`$-isomorphism $`L'\cong\mathrm{Hom}_{\mathbb Z_\ell}(L,\mathbb Z_\ell)`$, also $`\mathrm{rk}_{\mathbb Z_\ell}L'=d`$. Since $`q`$ is surjective with kernel $`\ell^mL`$, $`V\cong L/\ell^mL\cong(\mathbb Z/\ell^m)^d`$ as groups, so $`\#V=\ell^{md}`$. Also $`\ell^mq(y)=q(\ell^my)=0`$, so $`V`$ is killed by $`\ell^m`$.

**Step 2 (the Cartier dual and the map $`r`$).** Let $`V^*=\mathrm{Hom}(V,\Omega^\times)`$ with $`(g\cdot f)(v)=j(g)\bigl(f(\rho_V(g)^{-1}v)\bigr)`$. Every $`f\in V^*`$ takes values in $`\mu_{\ell^m}`$, which is cyclic of order $`\ell^m`$. Since $`V`$ is a finite abelian group killed by $`\ell^m`$, it follows that $`\#V^*=\#V=\ell^{md}`$. The action on $`V^*`$ is continuous for the discrete topology. Indeed, $`g\cdot f=f`$ whenever $`g`$ lies in the kernel of the action on $`V`$ (open, since $`V`$ is a finite discrete module) and in $`j^{-1}\bigl(\mathrm{Gal}(\Omega/\mathbb Q_\ell(\mu_{\ell^m}))\bigr)`$ (open). So $`V^*`$ is a finite discrete $`\Gamma`$-module, and it is the module $`M^D=\mathrm{Hom}(M,\bar K^\times)`$ of local duality for $`M=V`$.

For $`x\in L'`$ define $`r(x)\in V^*`$ by $`r(x)(q(y))=e\bigl(b(x)(y)\bigr)`$. This is well defined: if $`q(y)=q(y')`$ then $`y-y'\in\ell^mL`$, so $`b(x)(y-y')\in\ell^m\mathbb Z_\ell=\ker e`$. Since $`q`$ is onto, it determines $`r(x)`$ on all of $`V`$. Clearly $`r(x)`$ is additive and $`r\colon L'\to V^*`$ is additive.

- *Kernel.* We have $`r(x)=1`$ iff $`b(x)(y)\in\ell^m\mathbb Z_\ell`$ for all $`y\in L`$. Taking a $`\mathbb Z_\ell`$-basis of $`L`$, this holds iff $`b(x)=\ell^m\phi`$ for some $`\phi\in\mathrm{Hom}(L,\mathbb Z_\ell)`$, that is, iff $`x=\ell^mb^{-1}(\phi)\in\ell^mL'`$. So $`\ker r=\ell^mL'`$.
- *Surjectivity.* $`r`$ induces an injection $`L'/\ell^mL'\to V^*`$. Both sets have $`\ell^{md}`$ elements, so $`r`$ is onto.
- *Equivariance.* For $`g\in\Gamma`$ and $`x\in L'`$, $`y\in L`$:

  $`\displaystyle r(\rho'(g)x)\bigl(\rho_V(g)q(y)\bigr)=r(\rho'(g)x)\bigl(q(\rho(g)y)\bigr)=e\bigl(\chi(g)\,b(x)(y)\bigr)=j(g)\bigl(r(x)(q(y))\bigr).`$

  So $`r(\rho'(g)x)=g\cdot r(x)`$.

**Step 3 (reduction of crystalline cocycles).** Let $`(T,\sigma)`$ be $`(L,\rho)`$ or $`(L',\rho')`$, let $`D`$ be $`V`$ or $`V^*`$ respectively, and let $`p`$ be $`q`$ or $`r`$. Then $`p\colon T\to D`$ is additive, $`p(\sigma(g)x)=g\cdot p(x)`$, and $`\ker p=\ell^mT`$ (Steps 1 and 2).

(a) *Every $`c\in Z^1_f(T)`$ satisfies $`c(gh)=c(g)+\sigma(g)c(h)`$.* Let $`y`$ be a witness, $`1\otimes c(g)=D_g(y)-y`$ with $`D_g=j(g)\otimes\sigma(g)`$. Then
```math
1\otimes c(gh)=D_g\bigl(D_h(y)-y\bigr)+D_g(y)-y=1\otimes\bigl(\sigma(g)c(h)+c(g)\bigr).
```
The map $`t\mapsto1\otimes t`$ from $`T`$ to $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}T`$ is injective, because $`T`$ is free over $`\mathbb Z_\ell`$ and $`\mathbb Z_\ell\to B_{\mathrm{cris}}`$ is injective ($`B_{\mathrm{cris}}`$ is a nonzero $`\mathbb Q_\ell`$-algebra).

(b) *$`p\circ c\in Z^1(D)`$.* By (a) and equivariance, $`p(c(gh))=p(c(g))+g\cdot p(c(h))`$. By [the near-identity divisibility of crystalline cocycles](grh_crys_cocycles_eventually_eq_pow_smul.md), applied with exponent $`m`$ to the potentially crystalline $`\sigma`$, there is a neighbourhood $`U_0`$ of $`1`$ in $`G_\ell`$ with $`c(h)\in\ell^mT=\ker p`$ whenever $`j(h)\in U_0`$. The set $`O=j^{-1}(U_0)`$ is a neighbourhood of $`1`$ in $`\Gamma`$, and $`p(c(gh))=p(c(g))`$ for $`h\in O`$. So $`p\circ c`$ is locally constant, hence continuous into the discrete $`D`$.

(c) *The map $`c\mapsto p\circ c`$ has kernel $`\ell^mZ^1_f(T)`$.* If $`c=\ell^mc'`$ with $`c'\in Z^1_f(T)`$, then $`p\circ c=0`$. Conversely, suppose $`p\circ c=0`$. Then $`c(g)\in\ell^mT`$ for all $`g`$, so $`c=\ell^mc'`$ for a unique $`c'\colon\Gamma\to T`$, since $`T`$ is torsion free. If $`y`$ is a witness for $`c`$, then $`\ell^{-m}y`$ is a witness for $`c'`$. Indeed, $`\ell`$ is invertible in $`B_{\mathrm{cris}}`$, and $`D_g`$ commutes with multiplication by $`\ell^{-m}`$ because $`G_\ell`$ acts $`\mathbb Z_\ell`$-linearly, hence $`\mathbb Q_\ell`$-linearly. So $`c'\in Z^1_f(T)`$.

Consequently $`\mathcal A=\{q\circ c:c\in Z^1_f(L)\}`$ has $`\#\mathcal A=[Z^1_f(L):\ell^mZ^1_f(L)]`$. Put $`K'=Z^1_f(L')`$, $`P'=\ell^mK'`$, $`H_{K'}=H\cap K'`$ and $`Y=\{r\circ c:c\in H_{K'}\}\subseteq Z^1(V^*)`$. Then $`\#Y=[H_{K'}:H_{K'}\cap P']`$.

**Step 4 (the Bloch–Kato count).** We claim
```math
[Z^1_f(L):\ell^mZ^1_f(L)]\cdot[Z^1_f(L'):\ell^mZ^1_f(L')]=\ell^{md(2+n)}.
```
Regard $`\rho`$ and $`\rho'`$ as $`\mathbb Z_\ell`$-linear representations, which does not change potential crystallinity, and let $`\iota\colon\mathbb Z_\ell\to\mathbb C_\ell`$ be the canonical map. By [the existence of the jump multiset](grh_exists_has_jumps.md) (coefficient ring $`\mathbb Z_\ell`$), there is a multiset $`J`$ of integers with $`\#J=d`$ whose multiplicities are the [jump multiplicities](../definitions/grh_jump.md) $`\dim\mathrm{HT}_u(\rho,\iota)`$. By [the jumps of a dual](grh_jump_eq_of_pairing.md), applied to $`b`$ with $`c=1`$, $`\dim\mathrm{HT}_u(\rho',\iota)=\dim\mathrm{HT}_{-u-1}(\rho,\iota)`$. So the multiset $`J'=\{-v-1:v\in J\}`$ has the jump multiplicities of $`\rho'`$. By [the Bloch–Kato rank formula](grh_crys_cocycles_finrank_eq.md), $`Z^1_f(L)`$ and $`Z^1_f(L')`$ are finitely generated over $`\mathbb Z_\ell`$. As submodules of maps into torsion-free modules they are torsion free, hence free, of ranks

```math
r_L=d+n\,\#\{v\in J:v<0\},\qquad r_{L'}=d+n\,\#\{u\in J':u<0\}=d+n\,\#\{v\in J:v\ge0\}.
```

Since $`\#J=d`$, $`r_L+r_{L'}=2d+nd`$. For a free $`\mathbb Z_\ell`$-module $`F`$ of rank $`r`$, $`[F:\ell^mF]=\ell^{mr}`$, and the claim follows. In particular $`[K':P']`$ is finite and $`\ell^{md(2+n)}=\#\mathcal A\cdot[K':P']`$.

**Step 5 (orthogonality).** For $`y\in Z^1(V^*)`$ and $`z\in Z^1(V)`$ define $`\alpha_{y,z}(g,h)=y(g)\bigl(\rho_V(g)z(h)\bigr)`$. This is the cochain cup product of $`y`$ and $`z`$ for the evaluation pairing $`V^*\times V\to\Omega^\times`$, a continuous $`2`$-cocycle. Its class in $`H^2(\Gamma,\Omega^\times)`$ depends only on the classes of $`y`$ and $`z`$, by the Leibniz rule for the cochain cup product (Neukirch–Schmidt–Wingberg, *Cohomology of Number Fields*, 2nd ed., I §4). Put
```math
\mathrm{Ann}(Y)=\{z\in Z^1(V):\alpha_{y,z}\in B^2\text{ for all }y\in Y\}.
```
It is a subgroup, because $`z\mapsto\alpha_{y,z}`$ is a homomorphism and $`B^2`$ is a subgroup. We show $`\mathcal A\cup S\subseteq\mathrm{Ann}(Y)`$, hence $`\mathcal A+S\subseteq\mathrm{Ann}(Y)`$.

Let $`s\in\mathcal A\cup S`$, so $`s\in Z^1(V)`$ by hypothesis. Let $`c\in H_{K'}`$ and $`y=r\circ c`$, which lies in $`Z^1(V^*)`$ by Step 3. Take the lift $`a`$ of $`s`$ given by the hypothesis, and put $`\beta(g,h)=e\bigl(b(\rho'(g)c(h))(a(g))\bigr)`$, which lies in $`B^2`$. By the definition of $`r`$ and Step 2,
```math
\beta(g,h)=r\bigl(\rho'(g)c(h)\bigr)\bigl(q(a(g))\bigr)=\bigl(g\cdot y(h)\bigr)\bigl(s(g)\bigr).
```
*Claim (anticommutativity).* With $`\psi(g)=y(g)(s(g))^{-1}`$, we have $`\alpha_{y,s}\beta=\delta\psi`$, where $`\delta\psi(g,h)=j(g)(\psi(h))\psi(gh)^{-1}\psi(g)`$. Indeed, $`j(g)(\psi(h))=(g\cdot y(h))(\rho_V(g)s(h))^{-1}`$. By the cocycle identities $`y(gh)=y(g)\,(g\cdot y(h))`$ and $`s(gh)=s(g)+\rho_V(g)s(h)`$, and bimultiplicativity of evaluation,
```math
\psi(gh)^{-1}=y(g)(s(g))\cdot y(g)\bigl(\rho_V(g)s(h)\bigr)\cdot(g\cdot y(h))(s(g))\cdot(g\cdot y(h))\bigl(\rho_V(g)s(h)\bigr).
```
Multiplying by $`j(g)(\psi(h))`$ and $`\psi(g)`$ leaves $`y(g)(\rho_V(g)s(h))\cdot(g\cdot y(h))(s(g))=\alpha_{y,s}(g,h)\beta(g,h)`$. The map $`\psi`$ is continuous because $`y`$ and $`s`$ are continuous into discrete sets. So $`\alpha_{y,s}=\delta\psi\cdot\beta^{-1}\in B^2`$, which proves the claim and shows $`s\in\mathrm{Ann}(Y)`$.

**Step 6 (local Tate duality).** Write $`D=V`$ and $`D^*=V^*`$. Let $`B^1(\cdot)`$ be the coboundaries $`g\mapsto g\cdot x-x`$, $`H^i(\cdot)=H^i(G_K,\cdot)`$, and $`H^1=Z^1/B^1`$. The groups $`Z^1(D)`$ and $`Z^1(D^*)`$ are finite by [finiteness of local Galois cohomology](../library/serre_galois_cohomology/assets/lib_finite_local_galois_cohomology.md). We use three textbook facts for a finite $`G_K`$-module $`M`$ with $`M^D=\mathrm{Hom}(M,\bar K^\times)`$ (Milne, *Arithmetic Duality Theorems*, 2nd ed., Cor. I.2.3 and Thm. I.2.8; Serre, *Galois Cohomology*, II §5.2 Thm. 2 and §5.7 Thm. 5):
(i) the cup product $`H^1(M^D)\times H^1(M)\to H^2(G_K,\bar K^\times)\cong\mathbb Q/\mathbb Z`$ is a perfect pairing of finite groups;
(ii) $`\#H^0(M^D)=\#H^2(M)`$;
(iii) $`\#H^0(M)\,\#H^2(M)/\#H^1(M)=(\mathcal O_K:\#M\,\mathcal O_K)^{-1}`$.
For $`M=D`$, with $`\#D=\ell^{md}`$ and $`(\mathcal O_K:\ell\mathcal O_K)=\ell^{[K:\mathbb Q_\ell]}=\ell^n`$, (iii) gives $`\#H^1(D)=\#H^0(D)\,\#H^2(D)\,(\#D)^n`$.

Let $`\bar Y`$ be the image of $`Y`$ in $`H^1(D^*)`$. Since $`\alpha_{y,z}`$ is a cocycle whose class depends only on the classes, $`z\in\mathrm{Ann}(Y)`$ iff the class of $`z`$ lies in $`\bar Y^\perp=\{\bar z\in H^1(D):\langle\bar y,\bar z\rangle=0\ \forall\bar y\in\bar Y\}`$. So $`\mathrm{Ann}(Y)`$ is the full preimage of $`\bar Y^\perp`$. By (i), $`\bar Y^\perp\cong\mathrm{Hom}(H^1(D^*)/\bar Y,\mathbb Q/\mathbb Z)`$ and $`\#H^1(D^*)=\#H^1(D)`$. Hence
```math
\#\mathrm{Ann}(Y)=\#B^1(D)\cdot\frac{\#H^1(D)}{\#\bar Y},\qquad \#Y=\#\bar Y\cdot\#(Y\cap B^1(D^*)).
```
So $`\#\mathrm{Ann}(Y)\cdot\#Y=\#B^1(D)\,\#H^1(D)\,\#(Y\cap B^1(D^*))`$, which divides $`\#B^1(D)\,\#H^1(D)\,\#B^1(D^*)`$ by Lagrange. Now $`\#B^1(D)=\#D/\#H^0(D)`$, and by Step 2 and (ii), $`\#B^1(D^*)=\#D^*/\#H^0(D^*)=\#D/\#H^2(D)`$. Together with (iii),
```math
\#\mathrm{Ann}(Y)\cdot\#Y\ \Big|\ \frac{\#D}{\#H^0(D)}\cdot\#H^0(D)\,\#H^2(D)\,(\#D)^n\cdot\frac{\#D}{\#H^2(D)}=(\#V)^{2+n}=\ell^{md(2+n)}.
```

**Step 7 (counting).** All groups in $`\mathcal A\subseteq\mathcal A+S\subseteq\mathrm{Ann}(Y)\subseteq Z^1(V)`$ are finite. By the second isomorphism theorem, $`(\mathcal A+S)/\mathcal A\cong S/(S\cap\mathcal A)`$, so $`\#(\mathcal A+S)=\#\mathcal A\cdot[S:S\cap\mathcal A]`$. By Step 5, Lagrange, Step 6 and Step 4,
```math
\#\mathcal A\cdot[S:S\cap\mathcal A]\cdot\#Y\ \Big|\ \#\mathrm{Ann}(Y)\cdot\#Y\ \Big|\ \ell^{md(2+n)}=\#\mathcal A\cdot[K':P'].
```
Cancelling $`\#\mathcal A\ge1`$ gives $`[S:S\cap\mathcal A]\cdot\#Y\mid[K':P']`$. Now assume $`[K':H_{K'}]`$ is finite. Then $`[K':H_{K'}\cap P']=[K':H_{K'}]\,[H_{K'}:H_{K'}\cap P']=[K':H_{K'}]\cdot\#Y`$ is finite (Step 3). Since $`H_{K'}\cap P'\subseteq P'\subseteq K'`$, also $`[K':P']`$ divides $`[K':H_{K'}\cap P']`$. Hence $`[S:S\cap\mathcal A]\cdot\#Y`$ divides $`[K':H_{K'}]\cdot\#Y`$. Cancelling $`\#Y\ge1`$ gives
```math
[S:S\cap\mathcal A]\ \Big|\ [Z^1_f(L'):H\cap Z^1_f(L')].
```
$`\blacksquare`$

*Relation to the Lean proof.* Steps 2 to 5 and 7 follow the Lean proof (the map `r` with kernel `k'`, `reducedCocycle` and `ker_reducedCocycle`, `index_mul_index_dual`, `cupProduct_flip`, and the final index arithmetic). In Step 6 the Lean avoids perfectness of Tate duality and the Euler characteristic formula. It goes down by a Sylow argument to an open subgroup acting on $`V`$ through an $`\ell`$-group, and uses the crystalline cocycles of the twists $`L(\chi^N)`$ and $`L'(\chi^{-N})`$ as a maximal orthogonal pair. Here the textbook theorems give the same divisibility directly.

## Formalization

```lean
lemma IsPotCrys.relIndex_dvd_of_orthogonal [IsTopologicalGroup Γ]
    {m} {V : DiscreteModule ℤ_[ℓ] Γ} [Finite V] {q :
  L →+ V} (l : IsLinearMap ℤ_[ℓ] q) (e₀ : ∀ g x, q (L.ρ g x) = V.ρ g (q x)) (o : Surjective q) (k :
  q.ker = pPowMultiples L m) {H S : AddSubgroup (Γ → _)} (hZ : ((crysCocycles L.ρ).toAddSubgroup.map
  (q.compLeft Γ)).carrier ∪ S ⊆ Z1 V.ρ) (hH : ∀ s ∈ ((crysCocycles L.ρ).toAddSubgroup.map
  (q.compLeft Γ)).carrier ∪ S, ∃ a, q ∘ a = s ∧ ∀ c ∈ H, (fun x ↦ zmodPowToUnits m (.mk'' (b
  (L'.ρ x.1 (c x.2)) (a x.1)))) ∈ B2 (unitsRep.comp toGp)) : ((crysCocycles L.ρ).toAddSubgroup.map
  (q.compLeft Γ)).relIndex S ∣ H.relIndex (crysCocycles L'.ρ).toAddSubgroup :=
```
