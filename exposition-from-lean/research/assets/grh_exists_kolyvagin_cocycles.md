---
type: lemma
title: "Existence of Kolyvagin cocycles with a Frobenius–inertia relation"
status: draft
source:
  kind: note
depends_on: [grh_exists_jacobi_family, grh_exists_is_tame_generator_for, lib_cyclotomic_character_inertia_surjective]
uses_definitions: [grh_floor_diff, grh_vanishing_cocycles, grh_inertia_off, grh_root_pow_hom, grh_is_frob_2, grh_ord_rat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_kolyvagin_cocycles"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "64-186"
  statement_hash: "629c5277ea2b"
  proof_hash: "01e8169a55eb"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$ and give $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ its profinite topology. Let $`B`$ be a valuation subring of $`\Omega`$. For any valuation subring $`A`$, write $`\lvert\cdot\rvert_A`$ for its multiplicative valuation and $`I_A\subseteq G`$ for its inertia group. For a positive integer $`d`$, write $`\bar\chi_d\colon G\to(\mathbb Z/d\mathbb Z)^\times`$ for the cyclotomic character modulo $`d`$, the action on the $`d`$-th roots of unity.

Let $`N,\ell,n\in\mathbb N`$, with $`N\ne0`$ and $`\ell`$ prime. Let $`O`$ be a commutative $`\mathbb Z_\ell`$-algebra and $`\psi`$ an $`O`$-valued Dirichlet character modulo $`N`$. Set $`M=N\ell^n`$ and $`R=O/\ell^nO`$. For $`j\in\mathbb N`$, let $`\psi\chi_\ell^j\colon G\to O^\times`$ be the product of the $`j`$-th power of the $`\ell`$-adic cyclotomic character, mapped to $`O^\times`$, and the unit-valued evaluation of $`\psi`$ on $`\bar\chi_N`$. Fix $`e,c\in\mathbb N`$ and $`\gamma\in G`$. For $`x\in\mathbb Q/\mathbb Z`$ let $`\{x\}`$ be its representative in $`[0,1)`$, and write $`m_c(x)=\lfloor c\{x\}\rfloor-\lfloor c\{-x\}\rfloor`$ for the [difference of floors](../definitions/grh_floor_diff.md).

Let $`P`$ be a finite set of natural primes satisfying $`q\equiv1\pmod{cM}`$ for every $`q\in P`$. Let $`p`$ be a natural prime such that $`p\equiv1\pmod{M\prod_{q\in P}q}`$ and $`\lvert p\rvert_B<1`$. Congruences here are equality of natural-number remainders, including $`a\bmod 0=a`$.

There exists a family of functions $`\kappa_S\colon G\to R`$ indexed by all finite sets $`S`$ of natural primes, with the following properties.

- If $`\kappa_\varnothing(\tau)=0`$ for every $`\tau\in I_B`$, then

  $`\displaystyle \overline{\bigl((\psi\chi_\ell^{e+1})(\gamma)-1\bigr)\sum_{a\in(\mathbb Z/M\mathbb Z)^\times} m_c([a_0/M])\,a_0^e\,\psi(a_0)}=0\quad\text{in }R.`$

  Here $`a_0\in\{0,\ldots,M-1\}`$ represents $`a`$, $`[a_0/M]`$ is the class in $`\mathbb Q/\mathbb Z`$, and the overline denotes quotient reduction.
- For every $`S\subseteq P`$, the map $`\kappa_S`$ is locally constant and satisfies $`\kappa_S(gh)=\kappa_S(g)+(\psi\chi_\ell^{e+1})(g)\kappa_S(h)`$ for all $`g,h\in G`$, with $`O`$ acting on $`R`$ through the quotient. For every valuation subring $`A`$ with $`\lvert \ell\rvert_A=1`$ and $`\lvert r\rvert_A\not<1`$ for all $`r\in S\cup\{p\}`$, it vanishes on $`I_A\cap\mathrm{Gal}(\Omega/\mathbb Q(\zeta_N))`$, where $`\mathrm{Gal}(\Omega/\mathbb Q(\zeta_N))`$ is the subgroup fixing the $`N`$-th roots of unity. Also $`\kappa_S(\gamma)=0`$. For every $`q\in P`$ with $`q\notin S`$, every valuation subring $`A`$ of $`\Omega`$, and every $`\phi\in G`$ that is a $`q`$-Frobenius at $`A`$ with $`\lvert q\rvert_A<1`$, there exists $`\tau\in I_A`$ with $`\kappa_{S\cup\{q\}}(\tau)=\kappa_S(\phi)`$. Here $`\phi`$ being a $`q`$-Frobenius at $`A`$ means that $`\phi`$ stabilizes $`A`$ and that $`\lvert \phi(z)-z^q\rvert_A<1`$ for every $`z\in\Omega`$ with $`\lvert z\rvert_A\le1`$.

## Proof

Put $`r=\ell^n`$, $`M_I=M\prod_{q\in I}q`$ for $`I\subseteq P`$, and $`X_d=(\mathbb Q/\mathbb Z)[d]`$ for $`d>0`$. Write $`\iota_d\colon\mathbb Z/d\mathbb Z\to X_d`$ for the isomorphism $`a\mapsto[a_0/d]`$ given by the embedding $`\iota_d`$ of $`\mathbb Z/d\mathbb Z`$ into $`\mathbb Q/\mathbb Z`$ and the lifting of classes annihilated by $`d`$. Write $`D`$ for $`\Omega^\times`$ in additive notation and $`1+\mathfrak m_A\subset D`$ for the principal units at $`A`$. Thus, in $`D`$, $`r y`$ means raising the underlying field element to the $`r`$-th power. The Galois action on $`D`$ is the representation $`\rho_{\Omega^\times}`$. It is given on each $`D[d]`$ by the scalar $`\bar\chi_d`$, by the action of the cyclotomic character on $`d`$-torsion units. In particular, any two Galois operators commute on the torsion subgroup of $`D`$. Let $`k\mapsto\zeta_r^k`$ be the [chosen power embedding](../definitions/grh_root_pow_hom.md), an isomorphism $`\mathbb Z/r\mathbb Z\overset{\sim}{\longrightarrow} D[r]`$. The quotient $`R`$ is killed by $`r`$, so scalars in $`\mathbb Z/r\mathbb Z`$ map canonically to $`R`$.

The congruence for $`p`$ implies $`p\equiv1\pmod{M_I}`$ for every $`I\subseteq P`$. For each $`q\in P`$ we have $`q\equiv1\pmod M`$, $`r\mid q-1`$, $`\gcd(c,q)=1`$, and $`q\mid p-1`$. These follow from $`cM\mid q-1`$ and $`M_P\mid p-1`$. If $`c=0`$, the congruence for $`q`$ forces $`q=1`$, so $`P=\varnothing`$. For $`q\in P`$, cyclicity of $`(\mathbb Z/q\mathbb Z)^\times`$ and $`r\mid q-1`$ give a surjective homomorphism $`L_q\colon(\mathbb Z/q\mathbb Z)^{\times}\to(\mathbb Z/r\mathbb Z,+)`$, by sending a generator to $`1`$. For $`q\in P\setminus I`$ we have $`\gcd(q,M_I)=1`$, since $`q`$ is coprime to $`M`$ and distinct from the primes in $`I`$.

Apply the [existence of a Jacobi family with Stickelberger orders](grh_exists_jacobi_family.md) to $`B,p,c`$, and write the resulting family as $`J\colon\mathbb Q/\mathbb Z\to D`$. We use the following parts of that theorem. Whenever $`p\equiv1\pmod d`$ and $`x\in X_d`$, it gives $`\sigma J(x)=J(bx)`$ if $`\bar\chi_d(\sigma)`$ is represented by $`b`$. The element $`J(x)`$ is a unit at every $`A`$ with $`\lvert p\rvert_A=1`$, and its normalized rational order at $`B`$ is $`m_c(x)`$. For $`s>0`$ dividing $`d`$ with $`\gcd(c,s)=1`$, it gives

```math
\sum_{b\in\mathbb Z/s\mathbb Z} J(x+\iota_s(b))-J(sx)\quad\text{of finite order in }D.
```

For a prime $`q\mid p-1`$, a valuation subring $`A`$ with $`\lvert q\rvert_A<1`$, and $`z\in X_q`$, it also gives $`J(x+z)-J(x)\in 1+\mathfrak m_A`$. Choose $`y(x)\in D`$ with $`r y(x)=J(x)`$ for every $`x\in\mathbb Q/\mathbb Z`$, using surjectivity of multiplication by a positive integer on $`D`$.

For $`g\in G`$ put $`\Delta_g=\gamma-g\gamma g^{-1}`$ as an endomorphism of the additive group $`D`$. This endomorphism kills the torsion subgroup. For $`x\in X_{M_P}`$, equivariance of $`J`$ gives $`\Delta_g J(x)=0`$, since $`\gamma`$ and $`g\gamma g^{-1}`$ have the same modular cyclotomic character. Thus $`\Delta_g y(x)\in D[r]`$. Define $`F_g\colon X_{M_P}\to\mathbb Z/r\mathbb Z`$ by $`\zeta_r^{F_g(x)}=\Delta_g y(x)`$.

For $`q\in P\setminus I`$ and $`x\in X_{M_I}`$, apply the distribution property of $`J`$ at level $`qM_I`$ with $`s=q`$. It implies that $`r`$ times the element $`\sum_{b\in\mathbb Z/q\mathbb Z}y(x+\iota_q(b))-y(qx)`$ is torsion, so the element itself is torsion. Applying $`\Delta_g`$ and using the injectivity of $`k\mapsto\zeta_r^k`$ gives

```math
\sum_{b\in\mathbb Z/q\mathbb Z}F_g(x+\iota_q(b))=F_g(qx).
```

For a unit $`a`$ modulo $`M`$, let $`w(a)=\overline{a_0^e\psi(a_0)}\in R`$. For $`J_0\subseteq P`$ and a tuple $`d=(d_q)_{q\in J_0}`$ in $`\mathbb Z/r\mathbb Z`$, define an $`R`$-valued sum on functions $`f\colon X_{M_{J_0}}\to\mathbb Z/r\mathbb Z`$ by

```math
\Lambda_{J_0,d}(f)=\sum_{a\in(\mathbb Z/M\mathbb Z)^\times}\ \sum_{(u_q)_{q\in J_0}\in\prod_{q\in J_0}(\mathbb Z/q\mathbb Z)^\times}
 w(a)\prod_{q\in J_0}(L_q(u_q)-d_q)\, f\!\left(\iota_M(a)+\sum_{q\in J_0}\iota_q(u_q)\right).
```

The values of $`f`$ and the factors in $`\mathbb Z/r\mathbb Z`$ are mapped to $`R`$ in this formula. For the empty set, the inner sum has one term and the product is $`1`$. Inserting a prime $`q`$ amounts to applying $`\Lambda_{J_0,d}`$ to the function $`x\mapsto\sum_{u\in(\mathbb Z/q\mathbb Z)^\times}(L_q(u)-d_q)f(x+\iota_q(u))`$, with the remaining offsets unchanged.

Suppose $`J_0\subseteq I\subseteq P`$ and $`b`$ represents $`\bar\chi_{M_I}(\sigma)`$ for some $`\sigma\in G`$. Multiplication by $`b`$ permutes the units modulo $`M`$ and those modulo every $`q\in J_0`$. Write $`b_q`$ for its residue modulo $`q`$. By the compatibility of the cyclotomic characters with divisors and the evaluation of the cyclotomic–Dirichlet character on elements annihilated by a modulus, the weight transforms as $`w(ba)=\overline{(\psi\chi_\ell^e)(\sigma)}w(a)`$. Indeed the Dirichlet factor is multiplicative after reduction modulo $`N`$, and the power factor in $`R`$ depends only on the residue modulo $`r`$. After reindexing by $`u_q\mapsto b_q u_q`$, the factor $`L_q(u_q)-d_q`$ becomes $`L_q(u_q)-d_q-L_q(b_q)`$ in the new variable. Consequently

```math
\overline{(\psi\chi_\ell^e)(\sigma)}\Lambda_{J_0,d}(f\circ[b])=\Lambda_{J_0,d+(L_q(b_q))_{q\in J_0}}(f),
```

where $`[b]`$ denotes multiplication by $`b`$ on $`X_{M_{J_0}}`$. The same reindexing applies when $`b`$ is a prime in $`P\setminus I`$, with weight factor $`1`$, because $`b\equiv1\pmod M`$.

For every $`J_0\subseteq P`$ and $`g\in G`$, the value $`\Lambda_{J_0,d}(F_g)`$ is independent of $`d`$, with $`F_g`$ restricted to the indicated torsion group. Prove this by induction on $`|J_0|`$. The empty case has no offsets. For $`q\in J_0`$, let $`K=J_0\setminus\{q\}`$, and let $`d'`$ differ from $`d`$ only at $`q`$. The insertion formula expresses the difference $`\Lambda_{J_0,d}(F_g)-\Lambda_{J_0,d'}(F_g)`$ as $`d'_q-d_q`$ times

```math
\Lambda_{K,d|_K}\!\left(x\mapsto\sum_{u\in(\mathbb Z/q\mathbb Z)^\times}F_g(x+\iota_q(u))\right)
=\Lambda_{K,d|_K}(F_g\circ[q])-\Lambda_{K,d|_K}(F_g).
```

The equality uses the distribution identity after removing the zero residue. By the prime reindexing formula, the first term on the right is $`\Lambda_{K,\tilde d}(F_g)`$ for a shifted tuple $`\tilde d`$. The induction hypothesis makes the difference zero. Changing offsets one at a time proves the assertion.

For $`I\subseteq P`$ define $`\kappa_I(g)=\Lambda_{I,0}(F_g)`$, and set the functions indexed by other finite prime sets equal to zero. For a fixed $`x`$, the function $`g\mapsto g\gamma g^{-1}y(x)`$ is locally constant because orbit maps of a profinite Galois action are locally constant, composed with continuous conjugation in the profinite group. The same holds for $`g\mapsto F_g(x)`$, since the value is uniquely determined by its image under $`k\mapsto\zeta_r^k`$. The finitely many arguments in the sum for $`\kappa_I`$ thus give local constancy. Also $`F_\gamma=0`$ because $`\Delta_\gamma=0`$.

For the cocycle law, fix $`g,h\in G`$ and choose a nonnegative representative $`b`$ of $`\bar\chi_{M_I}(g)`$. For $`x\in X_{M_I}`$, equivariance of $`J`$ implies $`g^{-1}y(bx)-y(x)\in D[r]`$. The operator identity $`\Delta_{gh}-\Delta_g=g\Delta_hg^{-1}`$ and the fact that $`\Delta_h`$ kills torsion imply

```math
\zeta_r^{F_{gh}(bx)-F_g(bx)}=g\,\zeta_r^{F_h(x)}=\zeta_r^{bF_h(x)}.
```

The last step uses the reduction of the cyclotomic character from $`M_I`$ to $`r`$, as in the equivariance of additive homomorphisms under the cyclotomic character. Apply the reindexing formula with $`\sigma=g`$ and $`f=F_{gh}-F_g`$, then use offset independence for both functions on its right-hand side. This gives

```math
\kappa_I(gh)-\kappa_I(g)=\overline{(\psi\chi_\ell^e)(g)}\,\overline b\,\kappa_I(h)=\overline{(\psi\chi_\ell^{e+1})(g)}\,\kappa_I(h).
```

The last equality follows from the cyclotomic scalar relation for $`\psi\chi_\ell^e`$ and $`\psi\chi_\ell^{e+1}`$ on elements annihilated by a modulus, at exponents $`e`$ and $`e+1`$ on the quotient killed by $`r`$.

For the vanishing condition, suppose $`A`$ is one of the valuation subrings specified for $`I`$ and $`t\in I_A\cap\ker\bar\chi_N`$. Natural integers belong to $`A`$, so the conditions $`\lvert s\rvert_A\not<1`$ for $`s\in I\cup\{p\}`$ give $`\lvert s\rvert_A=1`$. In particular $`\lvert r\prod_{q\in I}q\rvert_A=1`$. By cyclotomic rigidity for inertia, $`t`$ fixes the $`M_I`$-th roots of unity. Equivariance of $`J`$ gives $`t y(x)-y(x)\in D[r]`$ for $`x\in X_{M_I}`$. Since $`\lvert p\rvert_A=1`$, the element $`r y(x)=J(x)`$ is a unit at $`A`$. The inertia case of the Frobenius quotient is a principal unit now gives $`t y(x)-y(x)\in 1+\mathfrak m_A`$. With $`\lvert r\rvert_A=1`$, the principal-unit criterion for roots of unity says that the only element of $`D[r]`$ in $`1+\mathfrak m_A`$ is zero. Thus $`t`$ fixes every $`y(x)`$ for $`x\in X_{M_I}`$. If $`b`$ represents $`\bar\chi_{M_I}(\gamma)`$, then $`\gamma y(x)-y(bx)\in D[r]`$. The element $`t`$ fixes this difference as well, so $`t`$ fixes $`\gamma y(x)`$. It follows that $`\Delta_t y(x)=0`$ and $`\kappa_I(t)=0`$.

For the implication at $`B`$, since $`B`$ is a valuation subring of $`\Omega`$ with $`\lvert p\rvert_B<1`$, it contains $`\mathbb Z`$ and $`\mathfrak m_B\cap\mathbb Z=(p)`$, so $`B`$ lies over the finite place $`p`$ of $`\mathbb Q`$ with $`B\cap\mathbb Q=\mathbb Z_{(p)}`$. The [existence of a tame generator](grh_exists_is_tame_generator_for.md) then supplies $`\tau\in I_B`$, a uniformizer $`\pi\in\mathbb Q^\times`$ of $`\mathbb Q`$ for $`B`$, and $`Y\in D`$ with $`rY=\pi`$ in additive notation and $`(\tau-1)Y=\zeta_r^{1}`$. To establish the defining power comparison for the [rational-valued order](../definitions/grh_ord_rat.md) $`\mathrm{ord}_B\colon D\to\mathbb Q`$ normalized over $`\mathbb Q`$, take any $`z\in\Omega^\times`$ and a finite number field $`L\subset\Omega`$ containing $`z`$. Since $`B`$ is integrally closed in $`\Omega`$ and contains $`\mathbb Z`$, we have $`\mathcal O_L\subseteq B`$, and $`\mathfrak p_L=\mathfrak m_B\cap\mathcal O_L`$ is a nonzero prime ideal of $`\mathcal O_L`$ containing $`p`$. Because $`\mathcal O_{L,\mathfrak p_L}`$ is a maximal proper subring of $`L`$ contained in $`B\cap L`$ and $`p\in\mathfrak m_B\cap L`$ is a nonunit, $`B\cap L=\mathcal O_{L,\mathfrak p_L}`$ is a discrete valuation ring with normalized integer-valued order $`\mathrm{ord}_{\mathfrak p_L}\colon L^\times\to\mathbb Z`$ and ramification index $`e_L=\mathrm{ord}_{\mathfrak p_L}(p)>0`$. Set $`f(z)=\mathrm{ord}_{\mathfrak p_L}(z)/e_L\in\mathbb Q`$. On passage to a larger finite number field $`L'\subset\Omega`$ with prime $`\mathfrak p_{L'}=\mathfrak m_B\cap\mathcal O_{L'}`$, both $`\mathrm{ord}_{\mathfrak p_L}(z)`$ and $`\mathrm{ord}_{\mathfrak p_L}(p)`$ scale by the relative ramification index $`e(\mathfrak p_{L'}\mid\mathfrak p_L)\ge 1`$, so $`f`$ is well defined; since any two elements of $`\Omega^\times`$ lie in a common finite number field and $`\mathrm{ord}_{\mathfrak p_L}`$ is additive, $`f\colon D\to\mathbb Q`$ is an additive homomorphism. Every uniformizer $`\pi'\in\mathbb Q^\times`$ of $`\mathbb Q`$ for $`B`$ satisfies $`\lvert\pi'\rvert_B<1`$ (taking $`t=\pi'`$ in the uniformizer condition), and since $`B\cap\mathbb Q=\mathbb Z_{(p)}`$ has uniformizer $`p`$, the uniformizer conditions for $`\pi'`$ and $`p`$ give $`\lvert\pi'\rvert_B\le\lvert p\rvert_B\le\lvert\pi'\rvert_B`$, hence $`\lvert\pi'\rvert_B=\lvert p\rvert_B`$. Choosing a local uniformizer $`\varpi_L\in L^\times`$ of $`\mathcal O_{L,\mathfrak p_L}`$ and writing $`z=\varpi_L^k u`$ and $`p=\varpi_L^{e_L} v`$ with $`k=\mathrm{ord}_{\mathfrak p_L}(z)`$ and $`u,v\in(B\cap L)^\times`$, we have $`\lvert u\rvert_B=\lvert v\rvert_B=1`$ and $`0<\lvert\varpi_L\rvert_B<1`$; therefore, for all $`n\in\mathbb N`$ and $`a\in\mathbb Z`$, $`\lvert z\rvert_B^n=\lvert\varpi_L\rvert_B^{nk}`$ equals $`\lvert\pi'\rvert_B^a=\lvert p\rvert_B^a=\lvert\varpi_L\rvert_B^{ae_L}`$ if and only if $`nk=ae_L`$, i.e., $`n\,f(z)=a`$ in $`\mathbb Q`$. Thus $`f`$ witnesses the defining condition for $`\mathrm{ord}_B`$, so $`\mathrm{ord}_B`$ itself satisfies $`\lvert z\rvert_B^n=\lvert\pi'\rvert_B^a\iff n\mathrm{ord}_B(z)=a`$ for every uniformizer $`\pi'\in\mathbb Q^\times`$ of $`B`$, $`z\in D`$, $`n\in\mathbb N`$, and $`a\in\mathbb Z`$. Taking $`n=1,a=1`$ at $`z=\pi`$ gives $`\mathrm{ord}_B(\pi)=1`$, and taking $`n=1,a=0`$ gives $`\mathrm{ord}_B(z)=0\iff\lvert z\rvert_B=1`$. Since $`p\equiv1\pmod M`$, cyclotomic containment of the decomposition group shows that $`\tau`$ fixes the $`M`$-th roots of unity. Also $`p`$ is coprime to $`r`$, so $`\lvert r\rvert_B=1`$. For $`x\in X_M`$, we have $`r(y(x)-m_c(x)Y)=J(x)-m_c(x)\pi`$ in $`D`$, which has normalized rational order $`\mathrm{ord}_B(J(x))-m_c(x)\mathrm{ord}_B(\pi)=m_c(x)-m_c(x)=0`$ by the order formula for $`J(x)`$. It therefore has valuation $`1`$ at $`B`$. The inertia principal-unit lemma applied to $`y(x)-m_c(x)Y`$ gives

```math
(\tau-1)y(x)-\zeta_r^{m_c(x)\bmod r}\in 1+\mathfrak m_B.
```

The difference lies in $`D[r]`$ by equivariance of $`J`$ at level $`M`$, so it is zero by the principal-unit criterion for roots of unity. Let $`b`$ represent $`\bar\chi_M(\gamma)`$. The relation $`\gamma y(x)-y(bx)\in D[r]`$, together with the trivial action of $`\tau`$ on $`D[r]`$, gives

```math
F_\tau(x)=b\,m_c(x)-m_c(bx)\pmod r.
```

Indeed $`\tau^{-1}y(x)=y(x)-\zeta_r^{m_c(x)\bmod r}`$ and $`(\tau-1)\gamma y(x)=\zeta_r^{m_c(bx)\bmod r}`$. Substitution in $`\Delta_\tau y(x)`$ yields the formula. Write $`m`$ for $`m_c`$ reduced modulo $`r`$. Reindexing the empty-set sum gives $`\overline{(\psi\chi_\ell^e)(\gamma)}\Lambda_{\varnothing,0}(m\circ[b])=\Lambda_{\varnothing,0}(m)`$. Hence

```math
\overline{(\psi\chi_\ell^e)(\gamma)}\kappa_\varnothing(\tau)
=\bigl(\overline{(\psi\chi_\ell^{e+1})(\gamma)}-1\bigr)\Lambda_{\varnothing,0}(m).
```

If $`\kappa_\varnothing`$ vanishes on $`I_B`$, the left side is zero. The sum defining $`\Lambda_{\varnothing,0}(m)`$ is the quotient reduction of the sum in the conclusion.

Finally fix $`I\subseteq P`$, $`q\in P\setminus I`$, and $`A,\phi`$ with $`\lvert q\rvert_A<1`$ and $`\phi`$ a $`q`$-Frobenius at $`A`$. Choose $`v\in(\mathbb Z/q\mathbb Z)^\times`$ with $`L_q(v)=1`$. By the [prescribed values of the cyclotomic character on inertia](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_character_inertia_surjective.md), there is $`\tau\in I_A`$ whose $`q`$-adic cyclotomic character equals $`a`$, the least nonnegative integer representative of $`v^{-1}`$. By the divisibility criterion for $`\chi_q(\tau)-a`$, its modular cyclotomic character modulo $`q`$ is $`v^{-1}`$. Coprimality of $`q`$ with $`M_I`$ gives $`\lvert M_I\rvert_A=1`$, so the cyclotomic character of a Frobenius element modulo $`M_I`$ gives modular character $`1`$ for $`\tau`$ and $`q`$ for $`\phi`$ modulo $`M_I`$. In particular, $`\tau`$ fixes $`D[r]`$ and $`\lvert r\rvert_A=1`$.

Fix $`x\in X_{M_I}`$, and write $`Y_b=y(x+\iota_q(b))`$ for $`b\in\mathbb Z/q\mathbb Z`$, $`Y=y(x)`$, and $`Y'=y(qx)`$. For units $`u`$ modulo $`q`$ choose integer lifts $`\lambda(u)`$ of $`L_q(u)`$. Define

```math
\epsilon_u=\tau Y_{vu}-Y_u,\qquad i=\phi Y-Y'.
```

Both are in $`D[r]`$. For $`\epsilon_u`$, the modular action of $`\tau`$ at level $`qM_I`$ fixes $`x`$ and sends $`\iota_q(vu)`$ to $`\iota_q(u)`$, since the factors $`q`$ and $`M_I`$ are coprime. For $`i`$, the action of $`\phi`$ at level $`M_I`$ sends $`x`$ to $`qx`$. Equivariance of $`J`$ then annihilates both differences after multiplication by $`r`$.

Define elements of $`D`$ by

```math
C=\sum_u\lambda(u)(Y_u-Y_{vu})-Y'+qY+\sum_u\lambda(u)\epsilon_u-i,
\qquad
E_\eta=\sum_u\lambda(u)(\tau-1)\eta Y_{vu}-(\phi-q)\eta Y\quad(\eta\in G),
```

where these sums run over the units modulo $`q`$. Every $`E_\eta`$ lies in $`1+\mathfrak m_A`$. Indeed $`p\ne q`$, so $`\lvert p\rvert_{\eta^{-1}A}=1`$ by coprimality, and $`J`$ is a unit at $`\eta^{-1}A`$ on the arguments in question. Thus $`r\eta Y_{vu}`$ and $`r\eta Y`$ are units at $`A`$. Apply the principal-unit property of Frobenius quotients with exponent $`1`$ for $`\tau`$ and exponent $`q`$ for $`\phi`$. From the definitions of $`\epsilon_u`$ and $`i`$ we have $`C=E_1`$.

To control $`\gamma C`$, put

```math
C_0=\sum_{b\in\mathbb Z/q\mathbb Z}Y_b-Y'+\sum_u\lambda(u)\epsilon_u-i.
```

This is torsion by the distribution property at level $`qM_I`$, as the first difference becomes torsion after multiplication by $`r`$. Reindexing the first sum in $`C`$ by multiplication by $`v`$ gives

```math
C-C_0=\sum_u\bigl(\lambda(u)-\lambda(v^{-1}u)-1\bigr)(Y_u-Y).
```

Each coefficient is divisible by $`r`$, since $`L_q(v)=1`$. Also $`r(Y_u-Y)=J(x+\iota_q(u))-J(x)`$ is a principal unit at every place over $`q`$ by the last property of the Jacobi family. Therefore $`C-C_0`$ is principal at all such places. Since $`C=E_1\in 1+\mathfrak m_A`$, it follows that $`C_0\in 1+\mathfrak m_A`$. The action of $`\gamma`$ on the torsion element $`C_0`$ is multiplication by an integer, so $`\gamma C_0\in 1+\mathfrak m_A`$. And $`C-C_0`$ is principal at $`\gamma^{-1}A`$, which implies $`\gamma(C-C_0)\in 1+\mathfrak m_A`$. This transport follows from the strict valuation inequality under a group action applied to the underlying unit minus $`1`$. We conclude that $`\gamma C\in 1+\mathfrak m_A`$.

The identities $`\tau^{-1}Y_u=Y_{vu}-\tau^{-1}\epsilon_u`$ and $`\phi^{-1}Y'=Y-\phi^{-1}i`$, and commutativity of the Galois operators on torsion, give

```math
\sum_u\lambda(u)\Delta_\tau Y_u-\Delta_\phi Y'=\gamma C-E_\gamma\in 1+\mathfrak m_A.
```

The left side is $`\zeta_r^{k}`$ with $`k=\sum_u L_q(u)F_\tau(x+\iota_q(u))-F_\phi(qx)`$. Since $`\lvert r\rvert_A=1`$, the principal-unit criterion for roots of unity yields

```math
\sum_{u\in(\mathbb Z/q\mathbb Z)^\times}L_q(u)F_\tau(x+\iota_q(u))=F_\phi(qx).
```

Apply the insertion formula to $`\kappa_{I\cup\{q\}}(\tau)`$ and then this pointwise identity. The result is $`\Lambda_{I,0}(F_\phi\circ[q])`$. The reindexing formula for the prime $`q\notin I`$ turns this into $`\Lambda_{I,d}(F_\phi)`$ with $`d_s=L_s(q\bmod s)`$ for $`s\in I`$. Offset independence gives $`\Lambda_{I,d}(F_\phi)=\kappa_I(\phi)`$, proving the required relation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L64-L186)

```lean
/-- Kolyvagin derivatives. Let Υ* = cyc^{e+1}ψ, M = Nlⁿ, P a finite set of primes ≡ 1 mod cM, B
above a prime p ≡ 1 mod M∏P. There are Υ*-cocycles κ_S (S ⊆ P) in O/lⁿ, zero at γ and on
inertia over ℚ(μ_N) off l, p and S, such that: if κ_∅ kills inertia at B, then (Υ*(γ) − 1)∑
m_c(a/M)a^eψ(a) = 0 in O/lⁿ, summed over units a mod M (m_c = `floorDiff` c); and for q
in P∖S and a Frobenius φ at A above q, κ_S(φ) is a value of κ_{S∪{q}} on inertia at A.

Known result: Kolyvagin's derivative classes of the Euler system of Gauss sums. -/
lemma exists_kolyvagin_cocycles e c γ {P : Finset Nat.Primes} (hP : ∀ q ∈ P, q ≡ 1 [MOD c * (N * l ^
  n)]) {p : Nat.Primes} (h2 : p ≡ 1 [MOD N * l ^ n * ∏ q ∈ P, ↑q]) (h3 : B.valuation p < 1) : ∃ κ :
  _ → _ → QuotSpan (l ^ n : O), ((∀ τ ∈ inertiaGroup _ B, κ ∅ τ = 0) →
  (cycPowDirichlet l (e + 1) ψ γ - 1 : O) • ↑(∑ a : (ZMod (N * l ^ n))ˣ, floorDiff c (ofZMod _
  a.1) * (a.1.val ^ e * ψ a.1.val)) = (0 : QuotSpan (l ^ n : O))) ∧ ∀ S ⊆ P, κ S ∈ vanishingCocycles
  (cycPowDirichlet l (e + 1) ψ) _ (inertiaOff N l (insert p S)) ∧ κ S γ = 0 ∧ ∀ q ∈ P, q ∉ S → ∀ A
  φ, IsFrob A q φ → A.valuation (q : Ω) < 1 → ∃ τ ∈ inertiaGroup _ A, κ (insert q S) τ = κ S φ := by
  rcases exists_jacobi_family h3 c, exists_isPlaceOver_prime h3, @nsmul_quot_eq_zero O _ _ l n
    dvd_rfl, eμ : rootPowHom Ω (l ^ n) with ⟨⟨j, hj⟩, ⟨v, o, -⟩, hA, μ, hμ⟩
  let := @algebraOfModule _ _ _ (AddCommGroup.zmodModule hA)
  choose! L hL using fun q (h : q ∈ P) ↦ ((isCyclic_units_prime q.2).1.rec fun g a ↦ ⟨_, g,
    monoidHomOfForallMemZpowers_apply_gen a (by simp [orderOf_eq_card_of_forall_mem_zpowers a,
    Nat.totient_prime q.2, (hP q h).of_mul_left.of_mul_left.symm.dvd'])⟩ : ∃ L : _ →* _,
    ofAdd (1 : ZMod (l ^ n)) ∈ L.range)
  let Λ S (d : _ → _) := (∑ a : _ˣ, .smulRight (a.1.val ^ e • .proj (ofZMod (N * l ^ n) a.1))
    (ψ a.1.val : QuotSpan (l ^ n : O))) ∘ₗ asAlgebraHom (ofDistribMulAction _ _ᵈᵐᵃ (_ →
    ZMod (l ^ n))) (∏ q ∈ S, ∑ u, .single (.mk (ofAdd (ofZMod _ u.1))) ((L q u).toAdd - d q))
  have Λ1 {q S} (h : q ∉ S) d F : Λ (insert q S) d F = Λ S d fun x ↦ ∑ u, ((L q u).toAdd - d q) * F
    (x + ofZMod q u) := by simp [Λ, *, mul_comm _ (S.prod _), sum_fn, DomMulAct.smul_apply,
    add_comm, -MonoidAlgebra.single_sub]
  obtain ⟨X, y, hy⟩ :=
    fun {m u} [NeZero m] e g ↦ congr(galUnitsRep γ $(cycCharMod_eq_one_iff.1 (by simp [mul_comm] :
    γ⁻¹ * «conj» g γ ∈ cycloGalGroup m) u e)), skolem.1 (j · |>.exists_nsmul (ne (l ^ n)))
  let F g x := invFun μ (galUnitsRep γ (y x) - galUnitsRep (g * γ * g⁻¹) (y x))
  simp_rw [← sub_eq_zero (b := j _), ← hy, map_nsmul, ← smul_sum, ← smul_sub] at hj
  choose D T V Q _ W using @hj
  have S {M x g} [NeZero M] h hx : μ (F g x) = _ := invFun_eq ((hμ.2 _).2 (by
    simpa [smul_sub] using congr(-galUnitsRep γ $(@T M _ h x hx (γ⁻¹ * «conj» g γ) 1
      (by simp [mul_comm])))))
  refine ⟨(Λ · 0 <| F ·), (forall₂_and.1 fun I hI ↦ (?_ : _root_.id _ ∧ _)).imp_left (· ∅ nofun)⟩
  have h := h2.of_dvd (mul_dvd_mul_left _ (prod_dvd_prod_of_subset _ _ _ hI))
  generalize eM : (_ * _ : ℕ) = M at h
  obtain ⟨_, b, z, dv⟩ := (⟨by simp [← eM, ne, prod_eq_zero_iff]⟩ : NeZero M), Dvd.intro _ eM,
    (natCast_eq_zero_iff M · |>.2), fun {q} h ↦ eM ▸ (dvd_prod_of_mem (a := q) _ h).mul_left _
  have H {g} {a : ℕ} (hg : (cycCharMod Ω (N * l ^ n) g).1 = a) {S d f} (ha : ∀ q ∈ S, q ∈ I ∧
    ∃ v, f q = (L q v).toAdd + d q ∧ v.1 = a) {G F} (h : ∀ {x}, M • x = 0 → G x = F (a • x)) :
    (cycPowDirichlet l e ψ g).1 • Λ S d G = Λ S f F := by
    induction' S using Finset.induction with q _ _ ih generalizing F G
    · simpa [Λ, smul_sum] using Fintype.sum_equiv (.mulLeft (cycCharMod Ω _ g)) _ _ fun _ ↦ by
        simp [cycPowDirichlet_smul hg (hA _), Algebra.smul_def, ← map_nsmul, *]; ring
    obtain ⟨⟨i, v, _⟩, k⟩ := by simpa using ha
    simpa [*] using ih k fun x ↦ sum_equiv (.mulLeft v) (by simp) (by simp [dv i, ← map_nsmul, *])
  obtain ⟨⟨hΛ, U⟩, d, τ, i, π, r, u, hr, t⟩ := by simpa using And.intro (@H 1 1) (fun {r J d} k (j :
    J ⊆ I) n ↦ @H 1 _ (.trans (by simp) ((natCast_eq_natCast_iff ..).2 (hP r k).of_mul_left.symm)) J
    d _ fun q h ↦ ⟨j h, _, rfl, invFun_eq (CharP.cast_ne_zero_of_ne_of_prime _ r.2 (mt (Subtype.ext
    · ▸ h) n)).isUnit⟩), dvd_of_mul_left_dvd b, exists_isTameGeneratorFor Gal(Ω/ℚ) (l ^ n) o
  have hE {i J} : J ⊆ I → ∀ {d}, Λ J d (F i) = Λ J 0 (F i) := J.strongInductionOn fun J ih hS d ↦
    (hΛ (by simpa +contextual) (by simp)).trans (J.induction_on' (motive := fun T ↦ Λ J (T.piecewise
    d 0) _ = _) rfl @fun r T m _ k ↦ .trans (by
    obtain ⟨s, o, e⟩ := dv (hS m), hI (hS m), ih _ (erase_ssubset m)
    have D {x} w : ∑ b, F i (x + ofZMod r b) = F i (r.1 • x) := hμ.1 (have ⟨k + 1, _, e⟩ := ((@D
      _ _ h x w r _ s (hP r o).of_mul_right.coprime_of_modEq_one.symm).of_nsmul
        out).exists_nsmul_eq_zero
      by linear_combination (norm := simp [S h, ← map_nsmul, smul_comm M, *]) -X e i)
    rw [← insert_erase m, Λ1, Λ1, ← zero_add (Λ _ _ _), ← smul_zero (d r), ← sub_eq_zero.2
      (U o _ _ D), e, ← e, ← map_sub, ← _root_.map_smul, ← map_add, hΛ] <;> simp +contextual [k,
      mul_sum, @hS _, sum_eq_add_sum_units, sub_mul, subset_iff]))
  have ev {g A a} f hg (hi : IsFrob A 1 g) b r hk (hb : galUnitsRep g r - r = μ b) (E : ∀ {x},
    M • x = 0 → A (l ^ n • (y x - floorDiff c x • r)).toMul.1 = 1) {x} hx :
    a • (floorDiff c x * b) - F g x = floorDiff c (a • x) * b := eq_of_mem_principalUnits hk (by
    obtain ⟨t, u⟩ := @T M _ h x hx g 1 (by simpa), T h hx γ a f
    convert sub_mem (hi.sub_nsmul_mem_principalUnits (@E (a • x) (by simp [smul_comm M, *])))
      (nsmul_mem (hi.sub_nsmul_mem_principalUnits (E hx)) a)
    linear_combination (norm := (simp [eμ, S h hx, ← hb, ← zsmul_eq_mul,
       smul_sub, -nsmul_eq_mul]; abel)) cycCharMod_eq_iff_unitsRep.1 (hi.cycCharMod_eq hk) u -
      cycCharMod_eq_iff_unitsRep.1
      (cycCharMod_eq_of_dvd d f) t - X t g)
  refine ⟨fun R ↦ ?_, ⟨(IsLocallyConstant.iff_eventually_eq _).2 fun g ↦ .mono (.all fun b ↦
    ((isLocallyConstant_smul _).comp_continuous (by fun_prop)).eventually_eq g) fun _
    H ↦ hΛ (by simp) (exists_ofZMod · |>.rec fun b e ↦ congr(invFun μ (_ - $(DiscreteUnits.ext
    (e ▸ H b))))), fun g i ↦ ?_, fun g ⟨A, ⟨t, j, i⟩, hA⟩ ↦ ?_⟩, by simp [F, ← Pi.zero_def,
    μ.map_zero ▸ leftInverse_invFun hμ.1 0], fun q k hqI A φ hφ hB ↦ ?_⟩
  · linear_combination (norm := (simp [↓R τ i, ↓map_sub, ↓map_nsmul, ↓sub_smul,
      Λ, ↓cycPowDirichlet_smul (cycCharMod_eq_of_dvd b zmod_eq_natCast_val) (hA _),
      Algebra.smul_def, ↓nsmul_eq_mul', -natCast_val]; ring)) @H γ _ (cycCharMod_eq_of_dvd b
     zmod_eq_natCast_val) ∅ 0 0 nofun ((_ : ℕ) • _ - _) (floorDiff c · * 1) (ev zmod_eq_natCast_val
      (decompGroup_le_cycloGalGroup h3 h i.1) i _ _ ((h.of_dvd
      d).coprime_of_modEq_one.valuation_eq_one h3) (eμ ▸ t) (by simp [↓← o.ordRat_eq_zero_iff,
      smul_sub, smul_comm, Q h ·, o.ordRat_ofBase, o.isUniformiser_iff.1 u, hr]))
  · linear_combination (norm := (simp [↓cycPowDirichlet_smul (cycCharMod_eq_of_dvd b
      zmod_eq_natCast_val) (hA _), Algebra.smul_def, hE, ↓map_nsmul, -natCast_val]; ring)) -@H g _
      (cycCharMod_eq_of_dvd b zmod_eq_natCast_val) I 0 _ (fun q h ↦ ⟨h, _, rfl,
     cycCharMod_eq_of_dvd (dv h) zmod_eq_natCast_val⟩) ((_ : ℕ) • _) (F (g * i) - F g) @fun x w ↦
      hμ.1 (have u := X (T h w g _ zmod_eq_natCast_val)
      by linear_combination (norm := (simp [S h, smul_comm M, w,
        cycCharMod_eq_of_dvd d zmod_eq_natCast_val, -natCast_val]; abel)) u g - u (g * i) +
          map_cycCharMod_mul μ g (F i x))
  · simp [LE.le.ge_iff_eq] at hA
    exact (Λ I 0).map_zero ▸ hΛ (by simp) (by
      simpa using ev zmod_eq_natCast_val (mem_cycloGalGroup_of_inertia i (by simp +contextual [*])
        (N.mul_assoc .. ▸ eM) t) i 0 0 (by simp [j]) (by simp) (by simpa using V h · _ hA.1) ·)
  obtain ⟨⟨L, eL⟩, ⟨g, _⟩, p1, C⟩ := skolem.1 (intCast_surjective <| L q · |>.toAdd), hL q k,
    h2.of_mul_left.of_dvd (dvd_prod_of_mem _ k),
    eM ▸ (hP q k).of_mul_left.coprime_of_modEq_one.mul_right
    (.prod_right fun r a ↦ (Nat.coprime_primes q.2 Fact.out).2 (hqI <| Subtype.ext · ▸ a))
  obtain ⟨vM, ⟨τ, hτ, hτ'⟩, w⟩ := C.valuation_eq_one hB, exists_inertia_cycChar_eq hB
    (val_coe_unit_coprime g⁻¹).symm, (Nat.modEq_and_modEq_iff_modEq_mul C).1 ⟨p1, h⟩
  refine ⟨τ, hτ, (Λ1 hqI ..).trans ((U k le_rfl hqI @fun x z ↦ eq_of_mem_principalUnits
    ((C.of_dvd_right d).valuation_eq_one hB) ?_).trans (hE le_rfl))⟩
  have s b : (q * M) • (x + ofZMod q b) = 0 := by simp [← map_nsmul, mul_smul, z]
  have o γ : galUnitsRep γ⁻¹ _ ∈ principalUnits A := (val_smul_lt_one γ).1 (by
    have a := by simpa using (val_smul_lt_one γ).2 hB
    simpa using! p1.coprime_of_modEq_one.symm.valuation_eq_one a |> fun v ↦ sub_mem (sum_mem (t :=
      univ) fun u _ ↦ sub_mem (zsmul_mem ((hτ.conj γ).sub_nsmul_mem_principalUnits (V w (s ↑(g * u))
      _ v)) (L u)) (mem_comap.1 (Ideal.mem_of_dvd ((principalUnits _).toIntSubmodule.comap
      (.toSpanSingleton ..)) ((intCast_zmod_eq_zero_iff_dvd (L (g * u) - L u - 1) _).1
      (by simp [*])) (W h z q _ (ofZMod q (g * u)) (by simp [← map_nsmul]) p1.symm.dvd' a))))
      ((hφ.conj γ).sub_nsmul_mem_principalUnits (V h z _ v)))
  obtain ⟨i, t, m, b, rfl⟩ := T h z _ _ (hφ.cycCharMod_eq vM), fun u ↦
    T w (s (g * u)) τ _ zmod_eq_natCast_val,
    Equiv.sum_comp (.mulLeft g) fun u ↦ (L u - 1) • (y (x + ofZMod q u) - y x), exists_ofZMod z
  simp [← map_nsmul, ← cycCharMod_eq_of_dvd _ zmod_eq_natCast_val,
    cycCharMod_eq_of_dvd _ ((pow_dvd_cycChar_sub_iff 1).1 (sub_eq_zero.2
    hτ' ▸ dvd_zero _)), hτ.cycCharMod_eq, *, -inv_coe_unit] at t
  have ⟨k + 1, _, e⟩ :=
    (D w (s 0) q (by simp) (hP q k).of_mul_right.coprime_of_modEq_one.symm).exists_nsmul_eq_zero
  convert sub_mem (cycCharMod_eq_iff_unitsRep.1 (@zmod_eq_natCast_val _ _ (cycCharMod Ω (k.succ *
    l ^ n) γ).1) ?_ ▸ nsmul_mem (o 1) _) (o γ⁻¹)
  · linear_combination (norm := (simp [eμ, ← eL, ← zsmul_eq_mul, S w, s, z,
      mul_smul, smul_comm M, smul_sub]; abel)) congr(∑ u, L u • $(X (t u) τ)) - X i φ
  linear_combination (norm := (simp [sub_smul, smul_sub, sub_nsmul, q.2.one_le, Nat.totient_prime
    q.2, sum_eq_add_sum_units, smul_comm (L _), ← smul_sum]; module)) e + k.succ • (congr(∑ u,
    L u • $(t u)) - i - l ^ n • m)
```
