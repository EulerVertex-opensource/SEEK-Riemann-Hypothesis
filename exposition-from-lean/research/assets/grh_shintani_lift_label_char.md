---
type: lemma
title: "Shintani lifting of Green label characters over a prime-degree extension"
status: draft
source:
  kind: note
depends_on: [grh_lift_mul_2, grh_rank_inner_label_char, grh_exists_lift_brauer_lift, grh_exists_is_char_descends_to_label_char, grh_rank_inner_label_char_mul_const_one, grh_lift_det_char, grh_gap_rank_part_mul_mu_mul_const_one, grh_gap_card_mul_class_inner, grh_gap_extend_semidirect, grh_green_tau_eq, grh_label_char_degree_bounds, grh_irreducible_criteria_of_is_class_function, grh_is_cuspidal_green_cuspidal, grh_exists_charpoly_eq_pow]
uses_definitions: [grh_lift_2, grh_label_char, grh_theta_char_2, grh_descends_to, grh_descends_on_coset, grh_char_name, grh_brauer_lift, grh_is_irr_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "shintani_lift_labelChar"
  module: "Lib.LocalGL.Shintani.ShintaniLifting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/ShintaniLifting.lean"
  lines: "174-197"
  statement_hash: "3393adeb96b8"
  proof_hash: "090380d2c620"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a specified embedding $`k\hookrightarrow k'`$, and let $`K`$ be an algebraically closed field with specified embeddings of $`k`$ and $`k'`$ into $`K`$ that agree on $`k`$. Let $`r\in\mathbb N`$ and suppose that $`[k':k]`$ is prime. For every injective complex-valued multiplicative character $`T`$ of $`K`$, extended by $`T(0)=0`$, and every monic squarefree polynomial $`c\in k[X]`$ of degree $`r`$ with $`c(0)\ne0`$, write $`c'`$ for the polynomial obtained by applying $`k\hookrightarrow k'`$ to its coefficients. Then the Green label function $`\Xi_c`$ over $`k`$ [lifts to](../definitions/grh_lift_2.md) the Green label function $`\Xi_{c'}`$ over $`k'`$ over $`\mathbb N`$. Both label functions use the same $`T`$.

Here $`\Xi_a`$ is the [label character](../definitions/grh_label_char.md) of $`a`$ attached to $`T`$, a complex function on similarity classes of endomorphisms in all dimensions over the coefficient field of $`a`$. It is the Hall product of the Green factors $`\tau_P`$ over the monic irreducible factors $`P`$ of $`a`$, counted with multiplicity. The Hall product sums over invariant subspaces, using the first function on the restriction and the second on the induced quotient. For a factor $`P`$ of degree $`d`$ over a field $`F`$, its Green factor is $`(-1)^d`$ times the rank-$`d`$ part of $`C_\theta`$, where $`\theta`$ is the [character from a chosen exponent](../definitions/grh_theta_char_2.md) attached to $`T`$, $`|F|^d`$ and a root $`x`$ of $`P`$ in $`K`$. The function $`C_\theta`$ is $`(\beta_\theta\cdot\mu_F)*\mathbf 1_F`$, where $`\beta_\theta`$ sums $`\theta`$ over the roots of the characteristic polynomial with multiplicity, $`\mu_F`$ is the Hall inverse of the constant function $`\mathbf 1_F`$, the dot denotes pointwise multiplication, and $`*`$ denotes the Hall product. Taking the rank-$`d`$ part sets the function to zero in every other dimension. The empty Hall product is the function equal to $`1`$ in dimension zero and $`0`$ elsewhere.

Explicitly, put $`\Gamma=\mathrm{Gal}(k'/k)`$. For every $`m\in\mathbb N`$, including $`m=0`$, there exists a genuine complex character $`\Phi_m`$ of $`E_m=\mathrm{GL}_m(k')\rtimes\Gamma`$, with $`\Gamma`$ acting on matrix entries, satisfying the following two conditions with the same $`\Phi_m`$. For each $`F\in\{k,k'\}`$, set $`a_k=c`$ and $`a_{k'}=c'`$, and let $`j_F\colon\mathrm{GL}_m(F)\to E_m`$ be the inclusion through the matrix factor. For every $`\sigma\in\Gamma`$ whose fixed field is exactly the image of $`F`$ in $`k'`$, every $`s\in E_m`$ over $`\sigma`$, and every $`g\in\mathrm{GL}_m(F)`$ with $`s^{\mathrm{ord}(\sigma)}=j_F(g)`$, one has $`\Phi_m(s)=\Xi_{a_F}(g)`$. Here $`\Xi_{a_F}(g)`$ means evaluation on the similarity class of $`g`$. In particular, the condition for $`F=k'`$ is restriction to the matrix factor. A genuine character here includes the zero character, and is equivalently a finite nonnegative integral combination of characters of finite-dimensional complex representations.

## Proof

Write $`R_d`$ for the operation of taking the rank-$`d`$ part of a Hall function. For a function $`U`$ on a semidirect product, write $`U_0`$ for its restriction to the matrix factor. Use $`\langle\ ,\ \rangle`$ for the normalized character inner product, conjugate-linear in its first argument. Inner products of Hall functions in rank $`d`$ mean their inner products after evaluation on $`\mathrm{GL}_d`$, as in the class-function inner product on a finite general linear group.

By induction on labels by multiplying monic irreducible factors, it suffices to prove the result for the empty product and for a monic irreducible polynomial $`P`$ with $`P(0)\ne0`$. Indeed, coefficient extension preserves products, $`a\mapsto\Xi_a`$ is multiplicative for the Hall product, and the [product rule for common lifts](grh_lift_mul_2.md) combines the lifts of two factors. The empty product is covered by the lift of the Hall unit to itself. Its witnesses are the trivial character in dimension zero and the zero character in every positive dimension.

Let $`d=\deg P>0`$ and let $`P'`$ be its coefficient extension to $`k'`$. An irreducible polynomial over a finite field is squarefree, since the field is perfect. Thus $`P`$ is a label of degree $`d`$, and since labels are preserved under field extension, so is $`P'`$. If $`P(1)=0`$, monicity and irreducibility give $`P=X-1`$, and hence $`P'=X-1`$. Work over either field $`F\in\{k,k'\}`$, writing $`\iota_F\colon F\hookrightarrow K`$ for its specified embedding and $`\chi_F`$ for the trivial multiplicative character of $`F`$ (equal to $`1`$ on $`F^\times`$ and $`0`$ at $`0`$). Since $`X-1\in F[X]`$ is monic and irreducible of degree $`1`$ with unique root $`1\in K`$, the definition of the label character gives $`\Xi_{X-1}=\tau_{X-1}=(-1)^1 R_1(C_{\theta_F})`$, where $`\theta_F`$ is the [character from a chosen exponent](../definitions/grh_theta_char_2.md) attached to $`T`$, $`|F|`$, and $`1=\iota_F(1)`$. Because the isomorphism $`\mathrm{name}_T`$, [naming multiplicative characters by units](../definitions/grh_char_name.md), is multiplicative, it sends $`\chi_F`$ to the unit $`1\in F^\times`$, so by definition of its inverse $`\theta_F(\iota_F(a))=\chi_F(a)`$ for all $`a\in F`$ (including $`a=0`$, where both sides vanish). We now compute $`\Xi_{X-1}([g])`$ for an endomorphism $`g`$ of any finite-dimensional $`F`$-vector space $`V`$. If $`\dim_F V\ne 1`$, both $`\Xi_{X-1}([g])=-R_1(C_{\theta_F})([g])`$ and $`R_1(\chi_F\circ\det)([g])`$ vanish by definition of $`R_1`$. If $`\dim_F V=1`$, then $`g`$ has exactly two invariant subspaces: the zero subspace $`0`$ and the full line $`V`$. The Hall Möbius inverse identity $`\mu_F*\mathbf 1_F=1_{\mathrm{Hall}(F)}`$ gives $`\mu_F([0])=1`$ in dimension $`0`$, and summing over $`0`$ and $`V`$ in dimension $`1`$ gives $`0=(\mu_F*\mathbf 1_F)([g])=\mu_F([0])\cdot 1+\mu_F([g])\cdot 1=1+\mu_F([g])`$, so $`\mu_F([g])=-1`$. For the [Brauer lift](../definitions/grh_brauer_lift.md) $`\beta_{\theta_F}`$, the characteristic polynomial on $`0`$ is $`1`$ (with no roots), so $`\beta_{\theta_F}([0])=0`$, while on the line $`V`$ the characteristic polynomial of $`g`$ is $`X-\det g`$, whose unique root in $`K`$ is $`\iota_F(\det g)`$, so $`\beta_{\theta_F}([g])=\theta_F(\iota_F(\det g))=\chi_F(\det g)`$. Expanding $`C_{\theta_F}([g])=((\beta_{\theta_F}\cdot\mu_F)*\mathbf 1_F)([g])`$ over the two invariant subspaces $`0`$ and $`V`$ therefore yields

```math
C_{\theta_F}([g])=\beta_{\theta_F}([0])\mu_F([0])\cdot 1+\beta_{\theta_F}([g])\mu_F([g])\cdot 1=-\chi_F(\det g),
```

and multiplying by the sign $`(-1)^1=-1`$ gives

```math
\Xi_{X-1}([g])=-C_{\theta_F}([g])=\chi_F(\det g)=R_1(\chi_F\circ\det)([g]).
```

Thus $`\Xi_{X-1}=R_1(\chi_F\circ\det)`$ as Hall functions over $`F`$ for both $`F=k`$ and $`F=k'`$ (in particular, on $`\mathrm{GL}_1(F)`$ this is the trivial determinant character, and both rank-one parts vanish in all other dimensions). Since $`\mathrm{name}_T(\chi_k)=1`$ maps to $`1=\mathrm{name}_T(\chi_{k'})`$ under $`k\hookrightarrow k'`$, the [common lifts for determinant characters](grh_lift_det_char.md) give a natural-coefficient lift from $`\chi_k\circ\det`$ to $`\chi_{k'}\circ\det`$. Reusing its common witness in dimension $`1`$ (where every invertible $`1\times 1`$ matrix has similarity class of dimension $`1`$, so the rank-one parts agree with $`\chi_k\circ\det`$ and $`\chi_{k'}\circ\det`$) and taking the zero character in every dimension $`m\ne 1`$ (where both rank-one parts vanish on all classes of dimension $`m`$) gives the required natural-coefficient lift from $`\Xi_P=R_1(\chi_k\circ\det)`$ to $`\Xi_{P'}=R_1(\chi_{k'}\circ\det)`$.

Assume now that $`P(1)\ne0`$. Choose a root $`x\in K`$ of $`P`$. The field $`L=k(x)`$ is isomorphic to $`k[X]/(P)`$, so it is finite and has degree $`d`$ over $`k`$. Put $`\varepsilon=(-1)^d`$ and let $`\theta`$ be the character from a chosen exponent attached to $`T`$, $`|k|^d`$ and $`x`$. Let $`\beta=\beta_\theta`$ be the [Brauer lift](../definitions/grh_brauer_lift.md) of $`\theta`$ over $`k`$ and put $`C=(\beta\cdot\mu_k)*\mathbf 1_k`$. Write $`X=\Xi_P`$ and $`Y=\Xi_{P'}`$. By the label character of a monic irreducible polynomial and [Green's class function from any root](./grh_green_tau_eq.md), $`X=\varepsilon R_d C`$. Since each Green factor $`\tau_S`$ vanishes outside dimension $`\deg S`$, the Hall unit is supported in dimension $`0`$, and the Hall product sums over invariant subspaces $`W\le V`$ (where $`\dim W+\dim(V/W)=\dim V`$), induction on the irreducible factorization shows that $`\Xi_a`$ is supported in dimension $`\deg a`$; in particular, both $`X`$ and $`Y`$ are supported in rank $`d`$. From here on let $`H=\mathrm{GL}_d(k')`$, $`E=H\rtimes\Gamma`$, and $`N=|\Gamma|`$.

By the [existence of a character with prescribed Shintani descents for an irreducible label](grh_exists_is_char_descends_to_label_char.md), applied with $`L`$ and $`x`$, there is a genuine character $`V`$ of $`E`$ that [descends](../definitions/grh_descends_to.md) to $`C\cdot\mu_k`$ over $`k`$ and to $`\varepsilon Y\cdot\mu_{k'}`$ over $`k'`$. With functions on $`H`$ understood by evaluation, the latter assertion gives $`V_0=\varepsilon Y\cdot\mu_{k'}`$ by the equivalence of descent to the coefficient field with equality on the general linear subgroup.

By the [existence of an integral Shintani lift of the Brauer lift](grh_exists_lift_brauer_lift.md), there is a Hall function $`B`$ over $`k'`$ with an integral lift from $`\beta`$ to $`B`$. Take an integral virtual character $`b`$ of $`E`$ witnessing this lift in dimension $`d`$. It descends to $`\beta`$ and has $`b_0=B`$ on $`H`$. Applying the [compatibility of lifts with the operation](grh_gap_rank_part_mul_mu_mul_const_one.md) $`F\mapsto\varepsilon R_d((F\cdot\mu)*\mathbf 1)`$ to the same integral lift gives an integral virtual character $`U`$ of $`E`$ descending to

```math
\varepsilon R_d((\beta\cdot\mu_k)*\mathbf 1_k)=X
```

over $`k`$, with restriction

```math
U_0=\varepsilon R_d((B\cdot\mu_{k'})*\mathbf 1_{k'})\big|_H.
```

The witnesses $`b`$ and $`U`$ enter different inner products. To compute the mixed inner product required for extending $`Y`$, use that the inner product of a character with an integral virtual character is an integer, applied to $`V`$ and $`b`$. It gives an integer $`t`$ with $`\langle V,b\rangle_E=t`$. Then the [inner-product formula for functions with descents](grh_gap_card_mul_class_inner.md) over $`k`$, applied to their descents over $`k`$, gives

```math
Nt=\langle V_0,b_0\rangle_H+(N-1)\langle C\cdot\mu_k,\beta\rangle_{\mathrm{GL}_d(k)}.
```

The use of this formula is valid because $`V`$ and $`b`$ are class functions and $`[k':k]`$ is prime. We compute both terms. The Möbius functions are real-valued (taking complex conjugates in $`\mu_F*\mathbf 1_F=1_{\mathrm{Hall}(F)}`$ gives $`\overline{\mu_F}*\mathbf 1_F=1_{\mathrm{Hall}(F)}`$, so $`\overline{\mu_F}=\mu_F`$ by uniqueness of the Hall inverse), so their pointwise factors can be moved from the first slot of an inner product to the second. The rank-$`d`$ evaluation of $`C`$ is $`\varepsilon X`$. Since $`P(1)\ne0`$, the [invariance of the rank inner product with a label character under multiplication](grh_rank_inner_label_char_mul_const_one.md) by $`\mathbf 1`$ and the [orthonormality of label characters](grh_rank_inner_label_char.md) give, with the inner products taken over $`\mathrm{GL}_d(k)`$,

```math
\begin{aligned}
\langle C\cdot\mu_k,\beta\rangle
&=\varepsilon\langle X,\beta\cdot\mu_k\rangle\\
&=\varepsilon\langle X,(\beta\cdot\mu_k)*\mathbf 1_k\rangle\\
&=\varepsilon\langle X,C\rangle
=\varepsilon^2\langle X,X\rangle=1.
\end{aligned}
```

Likewise, $`P'(1)\ne0`$ because the coefficient map is injective. Moving $`\mu_{k'}`$ to the second slot and applying the [invariance under multiplication](grh_rank_inner_label_char_mul_const_one.md) by $`\mathbf 1`$ to $`Y`$ gives

```math
\begin{aligned}
\langle V_0,b_0\rangle_H
&=\varepsilon\langle Y,B\cdot\mu_{k'}\rangle_H\\
&=\varepsilon\langle Y,(B\cdot\mu_{k'})*\mathbf 1_{k'}\rangle_H
=\langle Y,U_0\rangle_H.
\end{aligned}
```

Substitution yields $`\langle Y,U_0\rangle_H=1+N(t-1)`$, where $`t-1`$ is an integer. Also, applying the same formula to $`U`$ twice, using its descent to $`X`$ and the norm identity $`\langle X,X\rangle=1`$, gives

```math
N\langle U,U\rangle_E=\langle U_0,U_0\rangle_H+N-1.
```

We next verify that the evaluation $`Y|_H`$ of $`Y=\Xi_{P'}`$ on $`H=\mathrm{GL}_d(k')`$ is an [irreducible character](../definitions/grh_is_irr_char_2.md) of $`H`$. First we show that $`Y|_H\in\mathrm{vchar}_{\mathbb Z}(H)`$. Viewing $`k'`$ as a trivial extension of itself via the identity map (with trivial Galois group), we show by induction on labels $`a\in k'[w]`$ that $`\Xi_a`$ lifts over $`\mathbb Z`$ to some function in $`\mathrm{Hall}(k')`$. For $`a=1`$, the Hall unit over $`k'`$ lifts to itself over $`\mathbb N`$ (and hence over $`\mathbb Z`$), witnessed by the trivial character in dimension $`0`$ and the zero character in every positive dimension. For an inductive step $`a=Sa_0`$ with $`S\in k'[w]`$ monic and irreducible of degree $`m=\deg S>0`$ and $`S(0)\ne0`$, choose a root $`z\in K`$ of $`S`$ and let $`\theta_S`$ be the [character from a chosen exponent](../definitions/grh_theta_char_2.md) attached to $`T`$, $`|k'|^m`$ and $`z`$. By the label character of a monic irreducible polynomial and [Green's class function from any root](grh_green_tau_eq.md), $`\tau_S=(-1)^m R_m((\beta_{\theta_S}\cdot\mu_{k'})*\mathbf 1_{k'})`$, where $`\beta_{\theta_S}`$ is the [Brauer lift](../definitions/grh_brauer_lift.md) of $`\theta_S`$ over $`k'`$. By the [existence of an integral Shintani lift of the Brauer lift](grh_exists_lift_brauer_lift.md) applied to the trivial extension $`k'/k'`$ and $`\theta_S`$, there is $`B_S\in\mathrm{Hall}(k')`$ such that $`\beta_{\theta_S}`$ lifts to $`B_S`$ over $`\mathbb Z`$. Applying [compatibility of lifts with the operation](grh_gap_rank_part_mul_mu_mul_const_one.md) $`F\mapsto(-1)^m R_m((F\cdot\mu)*\mathbf 1)`$ shows that $`\tau_S`$ lifts to $`(-1)^m R_m((B_S\cdot\mu_{k'})*\mathbf 1_{k'})`$ over $`\mathbb Z`$, and the [product rule for common lifts](grh_lift_mul_2.md) together with $`\Xi_{Sa_0}=\tau_S*\Xi_{a_0}`$ completes the induction. Applying this to the degree-$`d`$ label $`P'`$ over $`k'`$ gives, in dimension $`d`$, an integral virtual character $`\Psi\in\mathrm{vchar}_{\mathbb Z}(H\rtimes\{1\})`$ descending to $`Y`$ over $`k'`$. Since the Galois group of $`k'/k'`$ is trivial, descent over $`k'`$ says that $`\Psi((g,1))=Y(g)`$ for all $`g\in H`$; pulling back along the group homomorphism $`g\mapsto(g,1)`$ preserves integral virtual characters, so $`Y|_H\in\mathrm{vchar}_{\mathbb Z}(H)`$. Consequently, $`\langle\chi,Y|_H\rangle_H\in\mathbb Z`$ for every character $`\chi`$ of $`H`$. Now apply part (1) of the [criteria for irreducible characters](grh_irreducible_criteria_of_is_class_function.md) on $`H`$ with $`f=I=Y|_H`$: the evaluation $`Y|_H`$ is a class function on $`H`$ because conjugate matrices are similar; [orthonormality of label characters](grh_rank_inner_label_char.md) for the degree-$`d`$ label $`P'`$ over $`k'`$ gives $`\langle Y|_H,Y|_H\rangle_H=1`$ (and hence $`\langle I,f\rangle_H=1\ne0`$); and the first inequality of the [bounds for the Green label character at the identity](grh_label_char_degree_bounds.md) for $`P'`$ over $`k'`$ gives $`\mathrm{Re}(Y(1_H))\ge0`$. Therefore $`Y|_H`$ is an irreducible character of $`H`$.

We also verify that $`Y|_H`$ is $`\Gamma`$-invariant. Fix $`\sigma\in\Gamma`$. Since $`k'/k`$ is a finite extension of finite fields, $`\sigma`$ is a power of the $`|k|`$-Frobenius: there is $`j\in\mathbb N`$ with $`\sigma(y)=y^{q^j}`$ for all $`y\in k'`$, where $`q=|k|`$. The map $`\varphi\colon K\to K`$, $`\varphi(u)=u^{q^j}`$, is a ring homomorphism extending $`\sigma`$ along $`k'\hookrightarrow K`$. For any monic polynomial $`f\in k'[w]`$, applying $`\varphi`$ to the coefficients of its factorization into linear factors in $`K[w]`$ shows that the multiset of roots of $`\sigma(f)`$ in $`K`$ is the image of that of $`f`$ under $`\varphi`$. View the upper copy of $`k'`$ as an algebra over the lower copy via the field isomorphism $`\sigma\colon k'\xrightarrow{\sim}k'`$; its automorphism group fixing $`\sigma(k')=k'`$ is trivial. We show by induction on labels $`a\in k'[w]`$ that $`\Xi_{\sigma(a)}`$ lifts to $`\Xi_a`$ over $`\mathbb C`$ for this algebra structure. The base case $`a=1`$ holds since $`\sigma(1)=1`$ and the Hall unit lifts to itself over $`\mathbb N`$ (hence over $`\mathbb C`$). For an inductive step $`a=Sa_0`$ with $`S\in k'[w]`$ monic and irreducible of degree $`m=\deg S>0`$, $`S(0)\ne0`$, and a root $`z\in K`$ of $`S`$, the polynomial $`\sigma(S)`$ is monic and irreducible of degree $`m`$ with $`\sigma(S)(0)\ne0`$ and root $`z^{q^j}\in K`$. Write $`q'=|k'|`$, $`\theta_S`$ for the character from a chosen exponent attached to $`T`$, $`q'^m`$ and $`z`$, $`\theta_{\sigma(S)}`$ for that attached to $`T`$, $`q'^m`$ and $`z^{q^j}`$, and $`\eta(u)=\theta_S(u^{q^j})`$. By [Green's class function from any root](grh_green_tau_eq.md), $`\tau_S=(-1)^m R_m(C_{\theta_S})`$ and $`\tau_{\sigma(S)}=(-1)^m R_m(C_{\theta_{\sigma(S)}})`$, where $`C_\xi=(\beta_\xi\cdot\mu_{k'})*\mathbf 1_{k'}`$. On any endomorphism $`h`$ of a $`k'`$-space of dimension $`m`$ where either $`C_{\theta_{\sigma(S)}}(h)`$ or $`C_\eta(h)`$ is nonzero, [cuspidality of the Green class function](grh_is_cuspidal_green_cuspidal.md) and [characteristic polynomials on the support of cuspidal Hall functions](grh_exists_charpoly_eq_pow.md) show that the characteristic polynomial $`\chi_h`$ is a power of an irreducible polynomial $`R\in k'[w]`$, so $`\deg R\mid m`$. Every root $`\lambda\in K`$ of $`\chi_h`$ (and hence of $`\chi_{h|_W}`$ for every $`h`$-stable subspace $`W`$) lies in the finite field $`k'(\lambda)`$ of order $`q'^{\deg R}`$ and therefore satisfies $`\lambda^{q'^m}=\lambda`$. For every such $`\lambda`$, one has $`\theta_{\sigma(S)}(\lambda)=\theta_S(\lambda^{q^j})=\eta(\lambda)`$: both sides vanish when $`\lambda=0`$ (as $`q^j\ge1`$), while for $`\lambda\ne0`$ we have $`\lambda^{q'^m-1}=1`$ and $`z^{q'^m-1}=1`$, so with $`\zeta=\exp(2\pi i/(q'^m-1))`$, $`T(\lambda)=\zeta^\ell`$, and $`T(z)=\zeta^u`$ (where $`\theta_S=T^u`$), we get $`T(z^{q^j})=\zeta^{q^j u}`$, whence the chosen exponent $`u'`$ for $`\theta_{\sigma(S)}=T^{u'}`$ satisfies $`u'\equiv q^j u\pmod{q'^m-1}`$ and thus $`\theta_{\sigma(S)}(\lambda)=T(\lambda)^{u'}=\zeta^{\ell q^j u}=T(\lambda^{q^j})^u=\theta_S(\lambda^{q^j})`$. Hence $`\beta_{\theta_{\sigma(S)}}(h|_W)=\beta_\eta(h|_W)`$ for every $`h`$-stable $`W`$, giving $`C_{\theta_{\sigma(S)}}(h)=C_\eta(h)`$ and therefore $`\tau_{\sigma(S)}=(-1)^m R_m(C_\eta)`$. Moreover, for every $`n\in\mathbb N`$ and $`g\in\mathrm{GL}_n(k')`$, we have $`\chi_{\sigma(g)}=\sigma(\chi_g)`$, so $`\beta_{\theta_S}([\sigma(g)])=\beta_\eta([g])`$. The class function $`g\mapsto\beta_{\theta_S}([g])`$ on $`\mathrm{GL}_n(k')`$ lies in $`\mathrm{vchar}_{\mathbb C}(\mathrm{GL}_n(k'))`$ by part (2) of the [criteria for irreducible characters](grh_irreducible_criteria_of_is_class_function.md) with $`Z=\mathbb C`$, so (since the Galois group for $`\sigma`$ is trivial) it witnesses a $`\mathbb C`$-lift from $`\beta_\eta`$ to $`\beta_{\theta_S}`$ in every rank. Applying [compatibility of lifts with the operation](grh_gap_rank_part_mul_mu_mul_const_one.md) $`F\mapsto(-1)^m R_m((F\cdot\mu)*\mathbf 1)`$ over $`\mathbb C`$ yields a $`\mathbb C`$-lift from $`\tau_{\sigma(S)}`$ to $`\tau_S`$, and the [product rule for common lifts](grh_lift_mul_2.md) completes the induction. Applying the resulting $`\mathbb C`$-lift for $`a=P'`$ in dimension $`d`$ gives a function $`\Psi_\sigma`$ on $`H\rtimes\{1\}`$ whose descents over the upper and lower copies of $`k'`$ satisfy $`\Xi_{P'}(\sigma(g))=\Psi_\sigma((\sigma(g),1))=\Xi_{\sigma(P')}(g)`$ for all $`g\in H`$. Since every coefficient of $`P'`$ comes from $`k`$ and is fixed by $`\sigma`$, we have $`\sigma(P')=P'`$, and hence $`Y(\sigma(g))=Y(g)`$.

Thus the integral virtual character $`U`$, the two inner-product identities, and the integer $`t-1`$ meet the hypotheses of the [criterion for extending](grh_gap_extend_semidirect.md) a $`\Gamma`$-invariant irreducible character of $`H`$ to an irreducible character of $`E`$. The resulting genuine irreducible character $`W`$ of $`E`$ equals $`Y`$ on $`H`$ and equals $`U`$ at every element with nonidentity Galois component.

Every Galois element whose fixed field is $`k`$ is nonidentity by the fixed points of an automorphism of a prime-degree extension. Therefore whenever the power relation in [descent on a coset](../definitions/grh_descends_on_coset.md) tests descent to $`k`$, the tested value of $`W`$ is the value of $`U`$, which descends to $`X`$. The restriction $`W_0=Y`$ gives descent to $`k'`$ by the equivalence of descent to the coefficient field with equality on the general linear subgroup. Hence $`W`$ is a common natural-coefficient witness in dimension $`d`$. Now the lift of rank parts from a common lift in one rank gives the lift of $`R_dX`$ to $`R_dY`$, using zero characters in the other dimensions. These rank parts are $`X`$ and $`Y`$, so the irreducible step is complete. The Hall product induction gives the claim for $`c`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/ShintaniLifting.lean#L174-L197)

```lean
/-- Shintani lifting: let k'/k be an extension of finite fields of prime degree, T injective and
c a label over k. Then Ξ_c lifts by characters (`Lift` ℕ) to Ξ_c formed over k'.

Known result: Shintani descent for GL_n(F_q), with the lift named. -/
lemma shintani_lift_labelChar (hp : (finrank k k').Prime) T [IsFaithfulMulChar K T] {c} (hc :
  IsLabel r c) : Lift ℕ (labelChar T c) (labelChar T (c.map (algebraMap k k'))) :=
  hc.induction_irreducible_mul K (by simp) fun P _ _ x hm hP h0 hx ↦ by
  simp; apply Lift.mul
  obtain ⟨h1 | h1, _, hL : IsLabel ..⟩ := em' (P.IsRoot 1), NeZero.of_pos hP.natDegree_pos,
    ⟨hm, hP.squarefree, rfl, h0⟩
  obtain ⟨hθ, u, M, ⟨B, b⟩, J, v, j, i⟩ := labelChar_eq_greenTau T hP hm ▸ greenTau_eq hP h0 hx,
    rankInner_labelChar T hL _ hL, hL.map k', exists_lift_brauerLift k k' (thetaChar T ..),
    exists_isChar_descendsTo_labelChar k' T hP hL hx (finrank_extension ..)
  obtain ⟨⟨β, b, d, _⟩, Φ, l, o, _⟩ := b _, hθ ▸ b.rankPart_mulMu_mul_constOne _
  obtain ⟨⟨N, t⟩, _⟩ := v.exists_classInner_eq b, j.card_mul_classInner hp v.isClassFunction
    (isClassFunction_of_mem_virtualChars b) d, rankInner_labelChar_mul_constOne T M (by
    simpa [aeval_def]), rankInner_labelChar_mul_constOne T hL h1
  refine rankPart_labelChar T M ▸ rankPart_labelChar T hL ▸ .rankPart_of_descendsTo ⟨_,
    ((IsLabel.isIrrChar_labelChar T (by simpa)).extend_semidirect (fun σ g
    ↦ by erw [labelChar_gal_map T σ M]; congr with; simp) l
    (by grind [isClassFunction_of_mem_virtualChars l, Nat.card_fin,
    o.card_mul_classInner hp]) (N - 1) ?_).1.mem_virtualChars, by simpa +contextual [DescendsTo,
    DescendsOnCoset, fixed_eq_range_iff_ne_one, *] using o, by simp⟩
  simp_all [-brauerLift, classInner_evalGL, greenCuspidal, comp_def, rankInner.eq_1, mul_assoc,
    mul_left_comm]
  grind [neg_one_pow_eq_or]
  simpa [← labelChar_X_sub_C T, eq_of_irreducible_of_monic hP h1 hm] using
    Lift.rankPart_of_descendsTo (@lift_detChar k k' K _ _ _ _ _ _ _ _ _ T _ 1 1 (by simp) 1)
```
