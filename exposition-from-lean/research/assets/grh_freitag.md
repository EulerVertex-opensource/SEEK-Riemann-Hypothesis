---
type: lemma
title: "Freitag's vanishing: central coefficients vanish if they vanish at unimodular indices"
status: draft
source:
  kind: note
depends_on: [grh_splitting_iwasawa, grh_exists_eq_radical_elt_mul_levi, grh_centre_coeff_rat_mul, grh_centre_coeff_sub, grh_eq_zero_of_coeff, grh_gap_is_dual_family_rat_matrices, grh_forall_psi0_mul_eq_one_iff, lib_strong_approximation, lib_adele_fundamental_domain_volume]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_gamma, grh_splitting, grh_splitting_comp, grh_is_base_adapted, grh_k_adelic, grh_i_adelic, grh_splitting_levi, grh_g_of_mat, grh_std_add_char, grh_to_adele_2, grh_scale_idele, grh_supported_on, grh_std_form_2, grh_std_lattice_psi0, grh_is_dual_family_2, grh_quot_mean, grh_is_ortho_integral]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "freitag"
  module: "Lib.SiegelWeil.SingularForms.SingularForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/SingularForms.lean"
  lines: "248-326"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) with distinguished element $`\jmath`$. Let $`n,n_1,n_2,p`$ be finite index sets with signs $`s,s_1,s_2`$, and let $`W,W_1,W_2`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of these signs; let $`W_0`$ be a further such space on the index set $`n_0=(p\sqcup p)\sqcup n_2`$ with signs $`s_0`$ equal to $`+1`$ on the first copy of $`p`$, $`-1`$ on the second copy of $`p`$, and $`s_2`$ on $`n_2`$. Write $`G=G(E,s)`$, $`\Gamma_W`$ for the [rational subgroup](../definitions/grh_space_gamma.md), $`K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, and $`\mathrm{mat}(g)`$ for the adelic matrix of $`g\in G`$.

Notation. For a set $`P`$ of finite places, $`e_P\in\mathbb A_E`$ is the idempotent adele with component $`0`$ at every infinite place, $`1`$ at the finite places in $`P`$ and $`0`$ at the other finite places; the bar is the adelic involution, so $`\bar e_P=e_{\bar P}`$. Let $`S`$ be a set of finite places, $`\hat S=S\cup\bar S`$, $`G_{f,S}`$ the subgroup of $`G_f`$ [supported](../definitions/grh_supported_on.md) on $`S\cup\bar S`$, and $`O_{\hat S}=\{x\in\mathbb A_E:(e_{\hat S}x)_f\in\widehat{\mathcal O}_E\}`$, a subring of $`\mathbb A_E`$. A square matrix over a ring $`O'\subseteq\mathbb A_E`$ is primitive over $`O'`$ if its entries lie in $`O'`$ and it has a left inverse with entries in $`O'`$. Let $`\delta=\iota(\jmath)\,\xi\,\bar\xi`$ with $`\xi`$ the [scaling idele](../definitions/grh_scale_idele.md) and $`\iota`$ the [diagonal embedding](../definitions/grh_to_adele_2.md), and for $`T\in\mathrm{Mat}_{p\times p}(E)`$ and $`\gamma\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ put $`T[\gamma]=\delta^{-1}\gamma^*\iota(T)\gamma`$. For a [splitting](../definitions/grh_splitting.md) $`H`$ of $`W`$ indexed by $`q`$, write $`\tilde k_H`$ for its [adelic isotropic frame](../definitions/grh_k_adelic.md), $`\tilde\iota_H`$ for its [adelic embedding](../definitions/grh_i_adelic.md), $`\tilde l_H=\tilde k_H^*J_{s,\mathbb A}`$, $`\mathsf z_H(N)\in G`$ for the [element with matrix](../definitions/grh_g_of_mat.md) $`1+\tilde k_H(N-N^*)\tilde l_H`$ ($`N\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$), and, for $`f\colon G\to\mathbb C`$ and $`R\in\mathrm{Mat}_{q\times q}(E)`$,

```math
f^H_R(g)=\int_{\mathrm{Mat}_{q\times q}(\mathbb A_E)/\mathrm{Mat}_{q\times q}(E)}\psi_E\bigl(\mathrm{tr}(\iota(R)\hat N)\bigr)\,f\bigl(\mathsf z_H(\hat N)g\bigr)\,du
```

(Haar probability measure, $`\hat N`$ a chosen representative of $`u`$, $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md)).

Let $`f\colon G\to\mathbb C`$ be continuous with $`f(\gamma g)=f(g)`$ for $`\gamma\in\Gamma_W`$, $`g\in G`$, and with $`f(g(1,k))=f(g)`$ for all $`g\in G`$ and $`k\in K_f\cap G_{f,S}`$. Let $`D\in\mathrm{Spl}_p(W,W_1)`$, $`A\in\mathrm{Spl}_{\{*\}}(W,W_0)`$ and $`B\in\mathrm{Spl}_p(W_0,W_2)`$, with $`A`$ and $`B`$ [base-adapted](../definitions/grh_is_base_adapted.md) and $`\tilde k_D=\tilde\iota_A\tilde k_B`$. Let $`T\in\mathrm{Mat}_{p\times p}(E)`$ with $`\det T\ne0`$, and let $`U`$ be a nonempty set of finite places with $`e_{\hat S}e_U=0`$. For $`\sigma\in\mathrm{Mat}_{\{*\}\times(\{*\}\sqcup p)}(E)`$ let $`R_\sigma\in\mathrm{Mat}_{\{*\}\sqcup p}(E)`$ have first row $`\sigma`$ and remaining rows $`(0\mid T)`$. Assume:

1. (radical invariance) for every $`A'\in\mathrm{Spl}_{\{*\}}(W,W_0)`$ with $`\tilde k_D=\tilde\iota_{A'}\tilde k_B`$ and every $`g\in G`$ with $`\mathrm{mat}(g)(1-e_{\hat S})\tilde k_D=(1-e_{\hat S})\tilde k_D`$: for all $`\sigma`$ as above, $`\nu\in G`$, $`c\in\mathrm{Mat}_{\{*\}\times n}(\mathbb A_E)`$ and $`a\in\mathrm{Mat}_{n\times n}(\mathbb A_E)`$ with $`c\,\tilde k_{A'}=0`$ and $`\mathrm{mat}(\nu)=1+\bar e_U\,\tilde k_{A'}c-e_U\,a`$, one has $`f^{A'\circ B}_{R_\sigma}(\nu g)=f^{A'\circ B}_{R_\sigma}(g)`$, where $`A'\circ B`$ is the [composite splitting](../definitions/grh_splitting_comp.md);
2. (unimodular indices) for every $`X\in G`$ and $`\gamma\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ with $`\mathrm{mat}(X)\tilde k_D=\tilde k_D\,(e_{\hat S}\gamma+(1-e_{\hat S}))`$ and $`T[\gamma]`$ primitive over $`O_{\hat S}`$, one has $`f^D_T(X)=0`$.

Then $`f^D_T((1,g))=0`$ for every $`g\in G_{f,S}`$.

## Proof

The argument follows the Lean proof (after Freitag, *Singular Modular Forms and Theta Relations*, LNM 1487): a strong induction on the scalar denominator index $`\nu(\gamma)`$ of $`(e(\det T[\gamma])^{-1})_f`$ in $`\widehat{\mathcal O}_E`$ (defined in Step 4(c)), run over all base-adapted line splittings at once. Throughout, $`e=e_{\hat S}`$, $`J=J_{s,\mathbb A}`$, $`J_0=J_{s_0,\mathbb A}`$ where $`s_0`$ are the signs of $`W_0`$, $`x=x_W`$, $`x_0=x_{W_0}`$, and $`a_\infty,a_f`$ are the infinite and finite parts of an adele $`a`$. A matrix over $`\mathbb A_E`$ is *integral* if all its entries have finite part in $`\widehat{\mathcal O}_E`$. Square matrices indexed by $`\{*\}\sqcup p`$ are written in blocks $`\begin{pmatrix}a&b\\c&d\end{pmatrix}`$ with $`a`$ of size $`1\times1`$ and $`d`$ of size $`p\times p`$. Thus $`R_\sigma=\begin{pmatrix}\sigma_*&\sigma_p\\0&T\end{pmatrix}`$ for $`\sigma=(\sigma_*\mid\sigma_p)`$. A function $`h\colon G\to\mathbb C`$ is *automorphic* if it is continuous and $`h(\gamma g)=h(g)`$ for $`\gamma\in\Gamma_W`$. For $`\gamma\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ we write $`T[\gamma]=\delta^{-1}\gamma^*\iota(T)\gamma`$, and more generally $`R[c]=\delta^{-1}c^*\iota(R)c`$ for square $`R`$ over $`E`$ and $`c`$ over $`\mathbb A_E`$ of the same size.

**Step 0 (elementary facts).**

(a) *The idempotent and the ring $`O_{\hat S}`$.* We have $`e^2=e`$, $`\bar e=e`$, $`e_\infty=0`$, $`e_f\in\widehat{\mathcal O}_E`$, and $`e\,e_U=0`$ by hypothesis. Adelic scalars commute with matrices. $`O_{\hat S}`$ is a subring of $`\mathbb A_E`$. It is stable under the involution, since $`(e\bar y)_f=\overline{(ey)_f}`$ and $`\widehat{\mathcal O}_E`$ is stable. It contains every adele whose finite part lies in $`\widehat{\mathcal O}_E`$, since $`e_f\in\widehat{\mathcal O}_E`$. Hence sums, products, conjugate transposes, determinants and adjugates of matrices over $`O_{\hat S}`$ are over $`O_{\hat S}`$, and integral matrices are over $`O_{\hat S}`$.

(b) *Frames and coordinates.* Let $`W'`$ be a space of signs $`s'`$ and let $`H=(k,l,i)\in\mathrm{Spl}_q(W,W')`$. Put $`\tilde k_H=x^{-1}\iota(k)`$, $`\tilde\ell_H=x^{-1}\iota(l)`$, $`\tilde\iota_H=x^{-1}\iota(i)x_{W'}`$, $`\tilde l_H=\tilde k_H^*J`$ (as in the statement), $`C^H_k=\tilde\ell_H^*J`$ and $`C^H_i=J_{s',\mathbb A}\tilde\iota_H^*J`$. From $`x^{-*}Jx^{-1}=\iota(J_W)`$, $`x_{W'}^*\iota(J_{W'})x_{W'}=J_{s',\mathbb A}`$, $`J_{s',\mathbb A}^2=1`$ and the splitting identities we get

```math
\tilde l_H\tilde k_H=0,\quad \tilde l_H\tilde\ell_H=1,\quad \tilde l_H\tilde\iota_H=0,\quad C^H_k\tilde k_H=1,\quad C^H_k\tilde\ell_H=0,\quad C^H_k\tilde\iota_H=0,\quad C^H_i\tilde k_H=0,\quad C^H_i\tilde\ell_H=0,\quad C^H_i\tilde\iota_H=1 .
```

For example, $`C^H_k\tilde k_H=\iota(l)^*x^{-*}Jx^{-1}\iota(k)=\iota(l^*J_Wk)=1`$, and $`C^H_i\tilde\iota_H=J_{s',\mathbb A}x_{W'}^*\iota(i^*J_Wi)x_{W'}=J_{s',\mathbb A}^2=1`$. Since $`|n|=|n'|+2|q|`$, the square matrix $`(\tilde k_H\mid\tilde\iota_H\mid\tilde\ell_H)`$ has the left inverse with row blocks $`C^H_k,C^H_i,\tilde l_H`$. Hence it is invertible and

```math
\tilde k_HC^H_k+\tilde\iota_HC^H_i+\tilde\ell_H\tilde l_H=1 .
```

$`J_W`$ is Hermitian, because $`\iota(J_W)=x^{-*}Jx^{-1}`$ is. So the *opposite* $`H^{\mathrm{op}}=(l,k,i)`$ is again in $`\mathrm{Spl}_q(W,W')`$, with $`\tilde k_{H^{\mathrm{op}}}=\tilde\ell_H`$, $`\tilde\ell_{H^{\mathrm{op}}}=\tilde k_H`$, $`\tilde\iota_{H^{\mathrm{op}}}=\tilde\iota_H`$ and $`\tilde l_{H^{\mathrm{op}}}=C^H_k`$. For $`A'\in\mathrm{Spl}_{\{*\}}(W,W_0)`$, the [composite splitting](../definitions/grh_splitting_comp.md) has $`\tilde k_{A'\circ B}=(\tilde k_{A'}\mid\tilde\iota_{A'}\tilde k_B)`$ and $`\tilde\ell_{A'\circ B}=(\tilde\ell_{A'}\mid\tilde\iota_{A'}\tilde\ell_B)`$ (insert $`x_0x_0^{-1}`$). So $`\tilde l_{A'\circ B}`$ has the row blocks $`\tilde l_{A'}`$ and $`(\tilde\iota_{A'}\tilde k_B)^*J`$.

Call $`A'\in\mathrm{Spl}_{\{*\}}(W,W_0)`$ *aligned* if $`\tilde k_D=\tilde\iota_{A'}\tilde k_B`$, and *admissible* if it is aligned and base-adapted. If $`A'`$ is aligned (admissible), so is $`A'^{\mathrm{op}}`$, since $`\tilde\iota`$ is unchanged and the matrix $`[\tilde\ell\mid\tilde k\mid\tilde\iota]`$ only has two column blocks swapped. In particular $`A`$ and $`A^{\mathrm{op}}`$ are admissible. For aligned $`A'`$ we have $`\tilde k_{A'\circ B}=(\tilde k_{A'}\mid\tilde k_D)`$ and $`\tilde k_{A'^{\mathrm{op}}\circ B}=(\tilde\ell_{A'}\mid\tilde k_D)`$. Since $`\tilde k_{A'}^*J\tilde\iota_{A'}=0`$, $`\tilde\ell_{A'}^*J\tilde\iota_{A'}=0`$, $`\tilde\iota_{A'}^*J\tilde\iota_{A'}=x_0^*\iota(J_{W_0})x_0=J_0`$ and $`\tilde k_B^*J_0\tilde k_B=\iota(k_B^*J_{W_0}k_B)=0`$, we get

```math
\tilde k_D^*J\tilde k_{A'}=0,\qquad \tilde k_D^*J\tilde\ell_{A'}=0,\qquad \tilde k_D^*J\tilde k_D=0,\qquad\text{hence}\qquad \tilde l_{A'\circ B}\tilde k_D=0,\quad \tilde l_{A'^{\mathrm{op}}\circ B}\tilde k_D=0. \tag{0.1}
```

(c) *Central elements.* For a splitting $`H`$ indexed by $`q`$ and $`N\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$, set $`Z=\tilde k_H(N-N^*)\tilde l_H=\tilde k_H(N-N^*)\tilde k_H^*J`$. By (b), $`\tilde l_H\tilde k_H=\tilde k_H^*J\tilde k_H=0`$, so $`Z^2=0`$ and $`(1+Z)(1-Z)=(1-Z)(1+Z)=1`$. Since the [standard form](../definitions/grh_std_form_2.md) $`J=J_{s,\mathbb A}`$ satisfies $`J^*=J`$ (its diagonal entries are $`\pm1`$ at infinite places and $`1`$ at the finite part) and $`(N-N^*)^*=-(N-N^*)`$, we have $`Z^*J=(\tilde k_H^*J)^*(N-N^*)^*\tilde k_H^*J=-J\tilde k_H(N-N^*)\tilde k_H^*J=-JZ`$, whence $`Z^*JZ=-JZ^2=0`$ and

```math
(1+Z)^*J(1+Z)=J+Z^*J+JZ+Z^*JZ=J .
```

Thus $`1+Z`$ preserves $`J`$ (with inverse $`1-Z`$), so $`\mathsf z_H(N)\in G`$ is well defined by the [matrix-to-group construction](../definitions/grh_g_of_mat.md) with $`\mathrm{mat}\mathsf z_H(N)=1+\tilde k_H(N-N^*)\tilde l_H`$. For $`N,N'\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$, using $`\tilde l_H\tilde k_H=0`$ gives $`(1+\tilde k_H(N-N^*)\tilde l_H)(1+\tilde k_H(N'-N'^*)\tilde l_H)=1+\tilde k_H\bigl((N+N')-(N+N')^*\bigr)\tilde l_H`$, so $`\mathsf z_H(N)\mathsf z_H(N')=\mathsf z_H(N+N')`$ (since $`\mathrm{mat}`$ is an injective homomorphism); because both $`N\mapsto 1+Z`$ and $`N\mapsto(1+Z)^{-1}=1-Z`$ are continuous, $`\mathsf z_H`$ is a continuous homomorphism from $`(\mathrm{Mat}_{q\times q}(\mathbb A_E),+)`$ to $`G`$. By (0.1), for aligned $`A'`$ and every $`M`$, both $`\mathsf z_{A'\circ B}(M)`$ and $`\mathsf z_{A'^{\mathrm{op}}\circ B}(M)`$ fix $`\tilde k_D`$: $`\mathrm{mat}(\cdot)\tilde k_D=\tilde k_D`$. For aligned $`A'`$ the second row block of $`\tilde l_{A'\circ B}`$ is $`\tilde k_D^*J=\tilde l_D`$, so $`\mathsf z_{A'\circ B}\bigl(\begin{smallmatrix}0&0\\0&N\end{smallmatrix}\bigr)=\mathsf z_D(N)`$ and $`\mathrm{mat}\mathsf z_{A'\circ B}\bigl(\begin{smallmatrix}m&0\\0&0\end{smallmatrix}\bigr)=1+\tilde k_{A'}(m-\bar m)\tilde l_{A'}`$.

(d) *Rational elements.* If $`h\in G`$ and $`\mathrm{mat}(h)=x^{-1}\iota(\gamma)x`$ with $`\gamma\in\mathrm{Mat}_{n\times n}(E)`$, then $`h\in\Gamma_W`$. Indeed, $`\iota(\gamma^*J_W\gamma)=x^{-*}\mathrm{mat}(h)^*J\mathrm{mat}(h)x^{-1}=x^{-*}Jx^{-1}=\iota(J_W)`$. Since $`\iota`$ is injective, $`\gamma^*J_W\gamma=J_W`$, and $`\gamma`$ is invertible because $`J_W`$ is. So $`h`$ is the image of $`\gamma\in U(J_W)(E)`$, which lies in the [rational subgroup](../definitions/grh_space_gamma.md). Since $`\tilde l_H=\iota(k^*J_W)x`$, we get $`\mathrm{mat}\mathsf z_H(\iota(N))=x^{-1}\iota(1+k(N-N^*)k^*J_W)x`$, so $`\mathsf z_H(\iota(N))\in\Gamma_W`$ for $`N`$ over $`E`$.

(e) *Radical elements of a line splitting.* For $`A'\in\mathrm{Spl}_{\{*\}}(W,W_0)`$, $`c\in\mathrm{Mat}_{n_0\times\{*\}}(\mathbb A_E)`$ and $`b\in\mathbb A_E`$, let $`\mathsf n_{A'}(c,b)\in G`$ be the radical element of [the radical–Levi decomposition](grh_exists_eq_radical_elt_mul_levi.md):

```math
\mathrm{mat}\mathsf n_{A'}(c,b)=1-\tilde\iota c\tilde l+\tilde kc^*J_0C_i-\tilde k\,\beta(c,b)\,\tilde l,\qquad \beta(c,b)=\iota(\tfrac12)\bigl(\iota(\jmath^{-1})(b+\bar b)+c^*J_0c\bigr),
```

with $`\tilde k,\tilde\iota,\tilde l,C_i`$ those of $`A'`$. Consider the product of the non-identity part of $`\mathsf n_{A'}(c,b)`$ with that of $`\mathsf n_{A'}(c',b')`$. Each term of the first ends in $`\tilde l`$ or $`C_i`$, and each term of the second begins with $`\tilde\iota`$ or $`\tilde k`$. By (b), only $`C_i\tilde\iota=1`$ survives, so the product is $`-\tilde kc^*J_0c'\tilde l`$. Since $`\bar\jmath=-\jmath`$ ([Weil datum](../definitions/grh_weil_data.md)), one checks $`\beta(c,b)+\beta(c',b')+c^*J_0c'=\beta\bigl(c+c',\,b+\iota(\jmath)c^*J_0c'+b'\bigr)`$. Hence

```math
\mathsf n_{A'}(c,b)\,\mathsf n_{A'}(c',b')=\mathsf n_{A'}\bigl(c+c',\,b+\iota(\jmath)c^*J_0c'+b'\bigr). \tag{0.2}
```

In particular $`\mathsf n_{A'}(c,b)^{-1}=\mathsf n_{A'}(-c,-b)`$ and $`\mathsf n_{A'}(0,b)\mathsf n_{A'}(c,0)=\mathsf n_{A'}(c,b)`$. Also $`\mathrm{mat}\mathsf n_{A'}(c,b)\tilde k_{A'}=\tilde k_{A'}`$ and $`\mathrm{mat}\mathsf n_{A'}(c,b)\tilde\iota_{A'}=\tilde\iota_{A'}+\tilde k_{A'}c^*J_0`$. By (c), $`\mathsf n_{A'}(0,b)=\mathsf z_{A'\circ B}\bigl(\begin{smallmatrix}m&0\\0&0\end{smallmatrix}\bigr)`$ for $`m=-\iota(2\jmath)^{-1}b`$, since $`m-\bar m=-\iota(2\jmath)^{-1}(b+\bar b)`$. Finally, for $`Y\in\mathrm{Mat}_{n_0\times\{*\}}(E)`$ and $`c_1=x_0^{-1}\iota(Y)`$, the identities $`x_0^{-*}J_0x_0^{-1}=\iota(J_{W_0})`$ and $`J_0^2=1`$ give

```math
\mathrm{mat}\mathsf n_{A'}(c_1,0)=x^{-1}\iota\bigl(1-i'Yk'^*J_W+k'Y^*i'^*J_W-\tfrac12k'Y^*J_{W_0}Yk'^*J_W\bigr)x,
```

where $`A'=(k',l',i')`$. So $`\mathsf n_{A'}(c_1,0)\in\Gamma_W`$ by (d).

(f) *The closure part.* For $`g\in G`$ let $`\pi(g)\in G`$ be the element with matrix $`e\mathrm{mat}(g)+(1-e)`$. It is unitary for $`J`$, since $`e(1-e)=0`$ and $`\bar e=e`$ give $`(e\mathrm{mat}g+1-e)^*J(e\mathrm{mat}g+1-e)=eJ+(1-e)J`$. The map $`\pi`$ is a homomorphism with $`\pi\circ\pi=\pi`$, and $`\pi(g)`$ has infinite component $`1`$ and component $`1`$ at every finite place outside $`\hat S`$. If $`g\in G_{f,S}`$ then $`\pi((1,g))=(1,g)`$. If $`\pi(X)=\pi(g)`$ then $`e\mathrm{mat}(X)=e\mathrm{mat}(g)`$. From the formulas in (c) and (e), $`\mathrm{mat}\mathsf z_H(eM)=e\mathrm{mat}\mathsf z_H(M)+(1-e)`$, that is $`\pi(\mathsf z_H(M))=\mathsf z_H(eM)`$, and likewise $`\pi(\mathsf n_{A'}(c,b))=\mathsf n_{A'}(ec,eb)`$.

(g) *Characters and compactness.* For finite index sets $`a,b`$ and $`R\in\mathrm{Mat}_{b\times a}(E)`$ put $`\chi_R(N)=\psi_E(\mathrm{tr}(\iota(R)N))`$ on $`\mathrm{Mat}_{a\times b}(\mathbb A_E)`$. By [the dual-family lemma](grh_gap_is_dual_family_rat_matrices.md), $`(\chi_R)_R`$ is a [dual family](../definitions/grh_is_dual_family_2.md) for $`\mathrm{Mat}_{a\times b}(E)`$. So each $`\chi_R`$ is continuous and $`\mathrm{Mat}(E)`$-periodic, $`\chi_R(N+N')=\chi_R(N)\chi_R(N')`$, $`\chi_{R+R'}=\chi_R\chi_{R'}`$, $`|\chi_R|=1`$, and $`\chi_R\equiv1`$ forces $`R=0`$. As $`E`$ is totally complex, $`\mathbb A_E`$ is the full adele ring, and $`\mathbb A_E/E`$ is compact ([fundamental domain of the adele quotient](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md)). Hence $`\mathrm{Mat}_{a\times b}(\mathbb A_E)/\mathrm{Mat}_{a\times b}(E)`$ is compact, and [means](../definitions/grh_quot_mean.md) over it use the Haar probability measure. If $`y\in\mathbb A_E`$ has $`y_\infty=0`$, the [standard character](../definitions/grh_std_add_char.md) gives $`\psi_E(y)=\psi_{E,f}(y_f)`$. Since $`\delta_f=\jmath\alpha\bar\alpha`$, this is $`\psi_0((\delta^{-1}y)_f)`$ with $`\psi_0`$ the [Weil character](../definitions/grh_std_lattice_psi0.md). $`\psi_0`$ is a character of modulus one, and it is trivial on $`\widehat{\mathcal O}_E`$ by self-duality of $`\widehat{\mathcal O}_E`$ [↗](grh_forall_psi0_mul_eq_one_iff.md) applied with $`z=1`$.

(h) *Coefficients are well defined and continuous.* Let $`h`$ be automorphic, $`H`$ a splitting indexed by $`q`$ and $`R\in\mathrm{Mat}_{q\times q}(E)`$. The integrand $`N\mapsto\chi_R(N)h(\mathsf z_H(N)g)`$ is jointly continuous in $`(N,g)`$. It is $`\mathrm{Mat}(E)`$-periodic in $`N`$ by (c), (d), (g). So it descends to a continuous function on $`Q\times G`$, where $`Q`$ is the compact quotient. Hence $`h^H_R(g)`$ does not depend on the choice of representatives, and it is continuous in $`g`$: by the tube lemma, the integrand is uniformly close to its value at $`g_0`$ for $`g`$ near $`g_0`$. The same applies to every mean of a continuous periodic function below.

**Step 1 (coefficient identities).** Let $`h`$ be automorphic.

*Claim 1 (translation).* For a splitting $`H`$ indexed by $`q`$, $`R\in\mathrm{Mat}_{q\times q}(E)`$, $`M\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$ and $`g\in G`$: $`\chi_R(M)\,h^H_R(\mathsf z_H(M)g)=h^H_R(g)`$.
*Proof.* By (c), $`h^H_R(\mathsf z_H(M)g)`$ is the mean of $`N\mapsto\chi_R(N)h(\mathsf z_H(N+M)g)=\chi_R(M)^{-1}\chi_R(N+M)h(\mathsf z_H(N+M)g)`$. The Haar measure of $`Q`$ is invariant under translation by $`M`$. $`\square`$

*Claim 2 (conjugation).* Let $`H`$ be a splitting indexed by $`q`$, and let $`g\in G`$, $`c\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$ with $`\mathrm{mat}(g)\tilde k_H=\tilde k_Hc`$. Then $`c`$ is invertible and $`g\,\mathsf z_H(M)=\mathsf z_H(cMc^*)\,g`$ for every $`M`$. If moreover $`X\in G`$ has $`\pi(X)=\pi(g)`$, then for every $`R\in\mathrm{Mat}_{q\times q}(E)`$ and $`M`$,

```math
\psi_0\bigl((e\mathrm{tr}(M\,R[c]))_f\bigr)\;h^H_R\bigl(X\,\pi(\mathsf z_H(M))\bigr)=h^H_R(X).
```

*Proof.* $`C^H_k\mathrm{mat}(g)^{-1}\tilde k_H\cdot c=C^H_k\tilde k_H=1`$, so $`c`$ is invertible. From $`\mathrm{mat}(g)^*J\mathrm{mat}(g)=J`$ we get $`\tilde l_H\mathrm{mat}(g)=(\mathrm{mat}(g)^{-1}\tilde k_H)^*J=c^{-*}\tilde l_H`$. Hence $`\mathrm{mat}(g)\tilde k_H(M-M^*)\tilde l_H=\tilde k_Hc(M-M^*)c^*\tilde l_H\mathrm{mat}(g)`$, which gives the first identity. For the second, put $`Z=\mathsf z_H(cMc^*)`$. Using (f), $`e\mathrm{mat}X=e\mathrm{mat}g`$ and the first identity,

```math
\mathrm{mat}(X\pi(\mathsf z_H(M)))=e\mathrm{mat}(g)\mathrm{mat}\mathsf z_H(M)+(1-e)\mathrm{mat}X=\bigl(e\mathrm{mat}Z+(1-e)\bigr)\mathrm{mat}X=\mathrm{mat}\bigl(\mathsf z_H(ecMc^*)X\bigr).
```

Claim 1 with $`ecMc^*`$ gives $`\chi_R(ecMc^*)\,h^H_R(X\pi(\mathsf z_H(M)))=h^H_R(X)`$. Finally, $`\chi_R(ecMc^*)=\psi_E(e\mathrm{tr}(c^*\iota(R)cM))=\psi_E(e\delta\mathrm{tr}(MR[c]))`$, and by (g) this equals $`\psi_0((e\mathrm{tr}(MR[c]))_f)`$, since the argument has infinite part $`0`$. $`\square`$

*Claim 3 (level).* Let $`\kappa\in G`$ have integral matrix. Then $`f^H_R(Y\pi(\kappa))=f^H_R(Y)`$ for every splitting $`H`$, index $`R`$ and $`Y\in G`$.
*Proof.* $`\pi(\kappa)=(1,k)`$ with $`k=e_f\kappa_f+(1-e_f)`$. This $`k`$ has entries in $`\widehat{\mathcal O}_E`$ and component $`1`$ outside $`\hat S`$, so $`k\in K_f\cap G_{f,S}`$. By the level hypothesis, $`f(\mathsf z_H(N)Y(1,k))=f(\mathsf z_H(N)Y)`$ for all $`N`$. $`\square`$

*Claim 4 (density).* Let $`a,b`$ be finite index sets and $`y_0\in\mathrm{GL}_a(\mathbb A_E)`$. Then the matrices $`y_0^{-1}\iota(Y)+e_Uy`$, with $`Y\in\mathrm{Mat}_{a\times b}(E)`$ and $`y\in\mathrm{Mat}_{a\times b}(\mathbb A_E)`$, are dense in $`\mathrm{Mat}_{a\times b}(\mathbb A_E)`$.
*Proof.* Fix $`w_0\in U`$, so $`e_U`$ has component $`1`$ at $`w_0`$. As topological rings, $`\mathbb A_E=\mathbb A_E^{(w_0)}\times E_{w_0}`$. By [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md), $`E`$ is dense in $`\mathbb A_E^{(w_0)}`$. Given $`a'\in\mathbb A_E`$, choose $`r\in E`$ close to $`a'`$ away from $`w_0`$, and let $`y'`$ be the adele with component $`a'_{w_0}-r`$ at $`w_0`$ and $`0`$ elsewhere. Then $`e_Uy'=y'`$ and $`r+e_Uy'`$ is close to $`a'`$. So $`\iota(E)+e_U\mathbb A_E`$ is dense, and entrywise so is $`\iota(\mathrm{Mat}(E))+e_U\mathrm{Mat}(\mathbb A_E)`$. Left multiplication by $`y_0^{-1}`$ is a homeomorphism mapping this set into the given one, because $`y_0^{-1}e_Uy=e_U(y_0^{-1}y)`$. $`\square`$

*Claim 5 (iterated coefficient).* Let $`A'`$ be aligned, $`R\in\mathrm{Mat}_{\{*\}\sqcup p}(E)`$ with lower right block $`R_{22}`$, and $`X\in G`$. Then $`(h^D_{R_{22}})^{A'\circ B}_R(X)=h^{A'\circ B}_R(X)`$.
*Proof.* Write $`j(N')=\begin{pmatrix}0&0\\0&N'\end{pmatrix}`$. By (c), $`\mathsf z_D(N')\mathsf z_{A'\circ B}(N)=\mathsf z_{A'\circ B}(N+j(N'))`$, and $`\chi_R(N)\chi_{R_{22}}(N')=\chi_R(N+j(N'))`$. So the left side is

```math
\int_{Q_1}\int_{Q_2}\Psi\bigl(\hat N+j(\hat N')\bigr)\,dq_2\,dq_1,\qquad \Psi(N)=\chi_R(N)\,h(\mathsf z_{A'\circ B}(N)X),
```

with $`Q_1,Q_2`$ the compact quotients for $`\{*\}\sqcup p`$ and $`p`$. $`\Psi`$ is continuous and $`\mathrm{Mat}(E)`$-periodic (Step 0(h)), and $`j`$ maps rational matrices to rational matrices. So $`(q_1,q_2)\mapsto\Psi(\hat N+j(\hat N'))`$ is a well-defined continuous function on $`Q_1\times Q_2`$. By Fubini and translation invariance of the Haar probability measure on $`Q_1`$, the double integral equals $`\int_{Q_2}\int_{Q_1}\Psi(\hat N)\,dq_1\,dq_2=h^{A'\circ B}_R(X)`$. $`\square`$

**Step 2 (shear criterion).** For aligned $`A'`$ and $`x\in\mathrm{Mat}_{\{*\}\times p}(\mathbb A_E)`$ put $`s^{A'}_x=\mathsf z_{A'^{\mathrm{op}}\circ B}\bigl(\begin{smallmatrix}0&x\\0&0\end{smallmatrix}\bigr)`$.

*Claim 6a.* $`\mathrm{mat}(s^{A'}_x)\tilde k_{A'\circ B}=\tilde k_{A'\circ B}\begin{pmatrix}1&0\\-x^*&1\end{pmatrix}`$.
*Proof.* $`\tilde k_{A'^{\mathrm{op}}\circ B}=(\tilde\ell_{A'}\mid\tilde k_D)`$ and $`\tilde l_{A'^{\mathrm{op}}\circ B}`$ has row blocks $`C^{A'}_k`$ and $`\tilde k_D^*J`$. With $`N=\begin{pmatrix}0&x\\0&0\end{pmatrix}`$ we get $`\tilde k_{A'^{\mathrm{op}}\circ B}(N-N^*)\tilde l_{A'^{\mathrm{op}}\circ B}=-\tilde k_Dx^*C^{A'}_k+\tilde\ell_{A'}x\tilde k_D^*J`$. Apply this to $`\tilde k_{A'}`$ and to $`\tilde k_D`$, using $`C^{A'}_k\tilde k_{A'}=1`$, $`C^{A'}_k\tilde k_D=C^{A'}_k\tilde\iota_{A'}\tilde k_B=0`$ and (0.1). $`\square`$

*Claim 6.* Let $`h`$ be automorphic, $`A'`$ aligned and $`X\in G`$. If $`h^{A'\circ B}_{R_\sigma}(s^{A'}_xX)=0`$ for all $`x\in\mathrm{Mat}_{\{*\}\times p}(\mathbb A_E)`$ and all $`\sigma`$, then $`h^D_T(X)=0`$.
*Proof.* Let $`\Phi(N)=h^D_T(\mathsf z_{A'\circ B}(N)X)`$ on $`\mathrm{Mat}_{\{*\}\sqcup p}(\mathbb A_E)`$. It is continuous (Step 0(h)). It is $`\mathrm{Mat}(E)`$-periodic: for rational $`N_0`$, $`\mathsf z_{A'\circ B}(\iota N_0)\in\Gamma_W`$ fixes $`\tilde k_D`$ ((c), (d)), so [the rational-translate lemma](grh_centre_coeff_rat_mul.md) with $`c=1`$ gives $`h^D_T(\mathsf z_{A'\circ B}(\iota N_0)Y)=h^D_T(Y)`$. To apply [the vanishing criterion](grh_eq_zero_of_coeff.md) to $`\Phi`$ and the dual family $`(\chi_R)_{R\in\mathrm{Mat}_{\{*\}\sqcup p}(E)}`$, fix $`R`$ and assume its compatibility hypothesis: $`\chi_R(a)=c`$ whenever $`c\,\Phi(N+a)=\Phi(N)`$ for all $`N`$.

First, $`R_{22}=T`$. For $`a=j(N')`$, (c) gives $`\Phi(N+a)=h^D_T(\mathsf z_D(N')\mathsf z_{A'\circ B}(N)X)`$, so Claim 1 gives $`\chi_T(N')\Phi(N+a)=\Phi(N)`$. Hence $`\chi_{R_{22}}(N')=\chi_R(j(N'))=\chi_T(N')`$ for all $`N'`$, so $`\chi_{R_{22}-T}\equiv1`$ and $`R_{22}=T`$ by (g).

Second, by Claim 5 the mean of $`\chi_R\Phi`$ equals $`h^{A'\circ B}_R(X)`$.

Third, $`\det T\ne0`$, so $`T`$ is invertible over $`E`$. Put $`x_1=-(T^{-1}R_{21})^*\in\mathrm{Mat}_{\{*\}\times p}(E)`$, $`\sigma'=(R_{11}+R_{12}x_1^*\mid R_{12}+x_1T)`$ and $`c_1=\begin{pmatrix}1&0\\-x_1^*&1\end{pmatrix}`$. A block computation gives $`c_1^*R_{\sigma'}c_1=R`$: the lower blocks are $`-Tx_1^*=R_{21}`$ and $`T`$, the upper right block is $`\sigma'_p-x_1T=R_{12}`$, and the upper left block is $`\sigma'_*-\sigma'_px_1^*+x_1Tx_1^*=R_{11}`$. Now $`s^{A'}_{\iota x_1}\in\Gamma_W`$ by (d), and it acts on $`\tilde k_{A'\circ B}`$ by $`\iota(c_1)`$ (Claim 6a). So [the rational-translate lemma](grh_centre_coeff_rat_mul.md) gives $`h^{A'\circ B}_R(X)=h^{A'\circ B}_{R_{\sigma'}}(s^{A'}_{\iota x_1}X)=0`$.

Thus the mean of $`\chi_R\Phi`$ vanishes for every $`R`$ satisfying the compatibility hypothesis. Applying [the vanishing criterion](grh_eq_zero_of_coeff.md) therefore gives $`\Phi\equiv0`$, and in particular $`h^D_T(X)=\Phi(0)=0`$. $`\square`$

**Step 3 (consequence of radical invariance).** For aligned $`A'`$ write $`F^{A'}_\sigma=f^{A'\circ B}_{R_\sigma}`$.

*Claim 7.* Let $`A'`$ be aligned and $`g\in G`$ with $`\mathrm{mat}(g)(1-e)\tilde k_D=(1-e)\tilde k_D`$, and suppose $`F^{A'}_\sigma(g)\ne0`$. Then $`\sigma=0`$, and $`F^{A'}_0(\mathsf n_{A'}(c,b)g)=F^{A'}_0(g)`$ for all $`c\in\mathrm{Mat}_{n_0\times\{*\}}(\mathbb A_E)`$ and $`b\in\mathbb A_E`$.
*Proof.* Hypothesis 1 applies to $`(A',g)`$.

(i) Let $`r_1\in\mathrm{Mat}_{(\{*\}\sqcup p)\times\{*\}}(E)`$ and $`r_2\in\mathrm{Mat}_{(\{*\}\sqcup p)\times\{*\}}(\mathbb A_E)`$. Let $`M`$ be the square matrix with first column $`e_Ur_2`$ and all other columns $`0`$. By (b), $`\tilde k_{A'\circ B}M\tilde l_{A'\circ B}=e_U\tilde k_{A'\circ B}r_2\tilde l_{A'}`$ and $`\tilde k_{A'\circ B}M^*\tilde l_{A'\circ B}=\bar e_U\tilde k_{A'}r_2^*\tilde l_{A'\circ B}`$. So $`\mathrm{mat}\mathsf z_{A'\circ B}(M)=1+\bar e_U\tilde k_{A'}c_0-e_Ua_0`$ with $`c_0=-r_2^*\tilde l_{A'\circ B}`$ and $`a_0=-\tilde k_{A'\circ B}r_2\tilde l_{A'}`$. Here $`c_0\tilde k_{A'}=0`$ by (b) and (0.1). Hypothesis 1 gives $`F^{A'}_\sigma(\mathsf z_{A'\circ B}(M)g)=F^{A'}_\sigma(g)`$, and Claim 1 gives $`\chi_{R_\sigma}(M)F^{A'}_\sigma(\mathsf z_{A'\circ B}(M)g)=F^{A'}_\sigma(g)`$. As $`F^{A'}_\sigma(g)\ne0`$, we get $`1=\chi_{R_\sigma}(M)=\psi_E(\iota(\sigma)e_Ur_2)`$, since the first row of $`R_\sigma`$ is $`\sigma`$. Therefore $`\chi_\sigma(\iota(r_1)+e_Ur_2)=\psi_E(\iota(\sigma)e_Ur_2)=1`$, where $`\chi_\sigma`$ is the character of $`\mathrm{Mat}_{(\{*\}\sqcup p)\times\{*\}}(\mathbb A_E)`$ indexed by $`\sigma`$. By Claim 4 (with $`y_0=1`$) and continuity, $`\chi_\sigma\equiv1`$, so $`\sigma=0`$ by (g).

(ii) Since $`c\mapsto\mathsf n_{A'}(c,b)`$ is continuous and $`F^{A'}_0`$ is continuous (Step 0(h)), it suffices by Claim 4 (with $`y_0=x_0`$) to treat $`c=c_1+c_2`$ with $`c_1=x_0^{-1}\iota(Y)`$, $`Y`$ rational, and $`c_2=e_Uy`$. By (0.2), $`\mathsf n_{A'}(c,b)=\gamma_0\,\mathsf n_{A'}(0,b_2)\,\mathsf n_{A'}(c_2,0)`$ with $`\gamma_0=\mathsf n_{A'}(c_1,0)`$ and $`b_2=b-\iota(\jmath)c_1^*J_0c_2`$.

By (e), $`\gamma_0\in\Gamma_W`$. It acts on $`\tilde k_{A'\circ B}=(\tilde k_{A'}\mid\tilde\iota_{A'}\tilde k_B)`$ by $`\iota(c')`$ with $`c'=\begin{pmatrix}1&Y^*J_{W_0}k_B\\0&1\end{pmatrix}`$, since $`c_1^*J_0\tilde k_B=\iota(Y^*J_{W_0}k_B)`$. As $`c'^*R_0c'=R_0`$, [the rational-translate lemma](grh_centre_coeff_rat_mul.md) gives $`F^{A'}_0(\gamma_0g')=F^{A'}_0(g')`$ for all $`g'`$.

By (e), $`\mathsf n_{A'}(0,b_2)=\mathsf z_{A'\circ B}\bigl(\begin{smallmatrix}m&0\\0&0\end{smallmatrix}\bigr)`$, and $`\chi_{R_0}\bigl(\begin{smallmatrix}m&0\\0&0\end{smallmatrix}\bigr)=\psi_E(0)=1`$. So Claim 1 gives $`F^{A'}_0(\mathsf n_{A'}(0,b_2)g')=F^{A'}_0(g')`$.

Finally, $`\mathrm{mat}\mathsf n_{A'}(e_Uy,0)=1+\bar e_U\tilde k_{A'}c_3-e_Ua_3`$ with $`c_3=y^*J_0(C_i-\iota(\tfrac12)e_Uy\tilde l_{A'})`$ and $`a_3=\tilde\iota_{A'}y\tilde l_{A'}`$. Here $`c_3\tilde k_{A'}=0`$, so hypothesis 1 gives $`F^{A'}_0(\mathsf n_{A'}(c_2,0)g)=F^{A'}_0(g)`$. Combining the three steps proves the claim. $`\square`$

**Step 4 (admissible splittings, Iwasawa data, a relation).**

(a) *Integrality.* Let $`A'`$ be admissible. By [base-adaptedness](../definitions/grh_is_base_adapted.md) of $`A'`$ and $`B`$, the frame matrix $`(\tilde\ell\mid\tilde k\mid\tilde\iota)`$ of each is [orthonormal at every infinite place and integral](../definitions/grh_is_ortho_integral.md); in particular, the finite-integrality condition gives that $`\tilde\ell,\tilde k,\tilde\iota`$ of each are integral. Separately, $`J_f=1`$ by the definition of the [standard form](../definitions/grh_std_form_2.md), so $`J`$ is integral. Since $`\widehat{\mathcal O}_E`$ is closed under multiplication and conjugation, Step 0(b) shows that $`\tilde k_{A'\circ B},\tilde\ell_{A'\circ B},\tilde l_{A'\circ B},C_k^{A'\circ B}`$ are integral, and so are those of $`A'^{\mathrm{op}}\circ B`$, which consist of the same blocks. Consequently $`\mathsf z_{A'\circ B}(M)`$ has integral matrix whenever $`M`$ is integral.

(b) *Iwasawa data.* For each admissible $`A'`$ and $`g\in G`$, apply [the Iwasawa decomposition](grh_splitting_iwasawa.md) to $`A'\circ B\in\mathrm{Spl}_{\{*\}\sqcup p}(W,W_2)`$, to $`g`$, and to the weight that is $`0`$ on $`*`$ and $`1`$ on $`p`$. Fix the resulting $`\kappa_{A',g}\in K`$ (so $`\kappa_{A',g}`$ has integral matrix with integral inverse) and $`b_{A',g}\in\mathrm{GL}_{\{*\}\sqcup p}(\mathbb A_E)`$ with lower left block $`0`$ and $`\mathrm{mat}(g\kappa_{A',g})\tilde k_{A'\circ B}=\tilde k_{A'\circ B}b_{A',g}`$. Let $`\gamma_{A',g}`$ be the lower right block of $`b_{A',g}`$. It is invertible, since $`\det b_{A',g}=(b_{A',g})_{**}\det\gamma_{A',g}`$.

(c) *The denominator index.* For invertible $`\gamma\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$, $`\det T[\gamma]=\delta^{-|p|}\,\overline{\det\gamma}\,\iota(\det T)\det\gamma`$ is a unit, because $`\det T\ne0`$. Let $`\nu(\gamma)\in\mathbb N`$ be the scalar denominator index of $`(e(\det T[\gamma])^{-1})_f`$ in $`\widehat{\mathcal O}_E`$, namely the index in $`\widehat{\mathcal O}_E`$ of the additive subgroup $`\Lambda_\gamma=\{r\in\widehat{\mathcal O}_E:(e(\det T[\gamma])^{-1})_fr\in\widehat{\mathcal O}_E\}`$ if it is finite, and $`0`$ otherwise.

(d) *The relation.* For $`X,g\in G`$ write $`X\sim g`$ if $`\pi(X)=\pi(g)`$ and $`\mathrm{mat}(X)(1-e)\tilde k_D=(1-e)\tilde k_D`$. Then: (R1) $`\pi(g)\sim g`$, since $`\pi\circ\pi=\pi`$ and $`\mathrm{mat}\pi(g)(1-e)=1-e`$. (R2) $`X\sim g`$ and $`Y\sim h`$ imply $`XY\sim gh`$. (R3) If $`h`$ fixes $`\tilde k_D`$, then $`h\sim h`$. (R4) For aligned $`A'`$ and $`eM=0`$, $`\mathsf z_{A'\circ B}(M)\sim1`$, by (c) and (f). Also $`X\sim g`$ implies $`\mathrm{mat}(X)(1-e)\tilde k_D=(1-e)\tilde k_D`$, so hypothesis 1 applies to $`(A',X)`$ for aligned $`A'`$.

**Step 5 (induction).** For $`n\in\mathbb N`$ let $`P(n)`$ be the assertion: for every admissible $`A'`$, all $`X,g\in G`$ with $`X\sim g`$ and every $`\sigma`$, if [$`T[\gamma_{A',g}]`$ is over $`O_{\hat S}`$ $`\Rightarrow`$ $`\nu(\gamma_{A',g})<n`$], then $`F^{A'}_\sigma(X)=0`$. We prove $`P(n)`$ assuming $`P(m)`$ for all $`m<n`$. Fix $`A',X,g,\sigma`$ as in $`P(n)`$, and write $`\kappa=\kappa_{A',g}`$, $`\gamma=\gamma_{A',g}`$ and $`b_{A',g}=\begin{pmatrix}t_0&b_{12}\\0&\gamma\end{pmatrix}`$.

(i) *Levi decomposition.* Reading off the first column block, $`\mathrm{mat}(g\kappa)\tilde k_{A'}=\tilde k_{A'}t_0`$. By [the radical–Levi decomposition](grh_exists_eq_radical_elt_mul_levi.md), $`g\kappa=\mathsf n_{A'}(c,z)\,u`$ with $`u=m_{A'}(t,y)`$, $`t=t_0`$ and $`\mathrm{mat}(y)=C_i\mathrm{mat}(g\kappa)\tilde\iota_{A'}`$. From the [Levi formula](../definitions/grh_splitting_levi.md) and (b): $`\mathrm{mat}(u)\tilde k_{A'}=\tilde k_{A'}t`$ and $`\mathrm{mat}(u)\tilde\ell_{A'}=\tilde\ell_{A'}t^{-*}`$. Moreover $`\mathrm{mat}(u)\tilde k_D=\tilde\iota_{A'}C_i\mathrm{mat}(g\kappa)\tilde k_D=\tilde\iota_{A'}C_i(\tilde k_{A'}b_{12}+\tilde k_D\gamma)=\tilde k_D\gamma`$. Hence

```math
\mathrm{mat}(u)\tilde k_D=\tilde k_D\gamma,\qquad \mathrm{mat}(u)\tilde k_{A'\circ B}=\tilde k_{A'\circ B}\begin{pmatrix}t&0\\0&\gamma\end{pmatrix},\qquad \mathrm{mat}(u)\tilde k_{A'^{\mathrm{op}}\circ B}=\tilde k_{A'^{\mathrm{op}}\circ B}\begin{pmatrix}t^{-*}&0\\0&\gamma\end{pmatrix}.
```

(ii) *The point $`X'`$.* Put $`X'=\pi(\mathsf n_{A'}(c,z)^{-1})\,X\,\pi(\kappa)`$. By (R1), (R2) and $`\mathsf n_{A'}(c,z)^{-1}g\kappa=u`$, we have $`X'\sim u`$.

(iii) *Reduction to $`\sigma=0`$ at $`X'`$.* If $`F^{A'}_\sigma(X)=0`$ we are done. Otherwise Claim 7 (applicable by Step 4(d)) gives $`F^{A'}_\sigma(X)=F^{A'}_0(\mathsf n_{A'}(-ec,-ez)X)`$. By (e) and (f), $`\mathsf n_{A'}(-ec,-ez)=\pi(\mathsf n_{A'}(c,z)^{-1})`$, and Claim 3 removes the right factor $`\pi(\kappa)`$. So $`F^{A'}_\sigma(X)=F^{A'}_0(X')`$, and it remains to show $`F^{A'}_0(X')=0`$. Suppose instead $`F^{A'}_0(X')\ne0`$. We derive a contradiction in steps (iv) to (ix).

(iv) *Claim D.* If $`h`$ is automorphic and $`h^D_T(Y)=0`$ for every $`Y\sim u`$, then $`h^{A'\circ B}_{R_0}(X')=0`$.
*Proof.* By Claim 5, $`h^{A'\circ B}_{R_0}(X')=(h^D_T)^{A'\circ B}_{R_0}(X')`$, which is the mean of $`\chi_{R_0}\Phi`$ with $`\Phi(N)=h^D_T(\mathsf z_{A'\circ B}(N)X')`$. As in the proof of Claim 6, $`\Phi`$ is continuous and $`\mathrm{Mat}(E)`$-periodic. For $`N=\iota(r_1)+e_Ur_2`$, with $`r_1\in\mathrm{Mat}_{\{*\}\sqcup p}(E)`$ and $`r_2\in\mathrm{Mat}_{\{*\}\sqcup p}(\mathbb A_E)`$, we get $`\Phi(N)=h^D_T(\mathsf z_{A'\circ B}(e_Ur_2)X')=0`$, because $`\mathsf z_{A'\circ B}(e_Ur_2)X'\sim1\cdot u`$ by (R4) (as $`e\,e_U=0`$) and (R2). By Claim 4 (with $`y_0=1`$) and continuity, $`\Phi\equiv0`$. $`\square`$

(v) *$`T[\gamma]`$ is over $`O_{\hat S}`$.* Let $`i,j\in p`$ and $`u_0\in\widehat{\mathcal O}_E`$. Let $`M`$ be the matrix whose only nonzero entry is the adele $`(0,u_0)`$ in row $`j`$, column $`i`$ of the $`p`$ block. By (i), Claim 2 applies to $`H=A'\circ B`$, $`g=u`$, $`c=\mathrm{diag}(t,\gamma)`$, $`X=X'`$ and $`R=R_0`$. Here $`R_0[c]=\mathrm{diag}(0,T[\gamma])`$, so $`\mathrm{tr}(MR_0[c])=(0,u_0)T[\gamma]_{ij}`$. By Step 4(a), $`\mathsf z_{A'\circ B}(M)`$ has integral matrix, so Claim 3 gives $`F^{A'}_0(X'\pi(\mathsf z_{A'\circ B}(M)))=F^{A'}_0(X')`$. Hence $`\psi_0(u_0(eT[\gamma]_{ij})_f)F^{A'}_0(X')=F^{A'}_0(X')\ne0`$, so $`\psi_0(u_0(eT[\gamma]_{ij})_f)=1`$ for all $`u_0\in\widehat{\mathcal O}_E`$. By self-duality of $`\widehat{\mathcal O}_E`$ [↗](grh_forall_psi0_mul_eq_one_iff.md), $`(eT[\gamma]_{ij})_f\in\widehat{\mathcal O}_E`$, that is $`T[\gamma]_{ij}\in O_{\hat S}`$. Consequently, by the hypothesis of $`P(n)`$, $`m:=\nu(\gamma)<n`$, and $`P(m)`$ is available. Also $`T[\gamma]`$ is invertible by Step 4(c).

(vi) *Claim S.* Let $`A''`$ be admissible, $`Z,g''\in G`$ with $`Z\sim g''`$, $`\tau\in\mathbb A_E`$, $`\zeta\in\mathrm{Mat}_{p\times\{*\}}(\mathbb A_E)`$ and $`\sigma''`$, and suppose $`\mathrm{mat}(g'')\tilde k_{A''\circ B}=\tilde k_{A''\circ B}\begin{pmatrix}\tau&0\\\zeta&\gamma\end{pmatrix}`$. If $`F^{A''}_{\sigma''}(Z)\ne0`$, then $`\gamma^{-1}\zeta`$ is over $`O_{\hat S}`$.
*Proof.* Suppose $`\gamma^{-1}\zeta`$ is not over $`O_{\hat S}`$. Let $`\kappa'=\kappa_{A'',g''}`$ and $`b'=b_{A'',g''}=\begin{pmatrix}b'_{11}&b'_{12}\\0&\gamma'\end{pmatrix}`$. Put $`a=b'^{-1}\begin{pmatrix}\tau&0\\\zeta&\gamma\end{pmatrix}`$, so that $`\tilde k_{A''\circ B}\,a=\mathrm{mat}(g''\kappa')^{-1}\mathrm{mat}(g'')\tilde k_{A''\circ B}=\mathrm{mat}(\kappa')^{-1}\tilde k_{A''\circ B}`$. Hence $`a=C_k^{A''\circ B}\mathrm{mat}(\kappa')^{-1}\tilde k_{A''\circ B}`$ is integral by Step 4(a), and so it is over $`O_{\hat S}`$. Comparing lower row blocks of $`\begin{pmatrix}\tau&0\\\zeta&\gamma\end{pmatrix}=b'a`$ gives $`\zeta=\gamma'a_{21}`$ and $`\gamma=\gamma'a_{22}`$, so $`a_{22}`$ is invertible and $`\gamma^{-1}\zeta=a_{22}^{-1}a_{21}`$.

We show: if $`T[\gamma']`$ is over $`O_{\hat S}`$, then $`\nu(\gamma')<m`$. Then $`P(m)`$ applied to $`(A'',Z,g'',\sigma'')`$ gives $`F^{A''}_{\sigma''}(Z)=0`$, as required. So let $`T[\gamma']`$ be over $`O_{\hat S}`$. Put $`\tau'=\det T[\gamma']`$ and $`d_2=\det a_{22}`$, both units of $`\mathbb A_E`$ over $`O_{\hat S}`$. Since $`T[\gamma]=a_{22}^*T[\gamma']a_{22}`$, $`\det T[\gamma]=\bar d_2\tau'd_2`$. Then:
- $`\Lambda_\gamma\subseteq\Lambda_{\gamma'}`$, since $`(e\tau'^{-1})_fr=(e(\bar d_2\tau'd_2)^{-1})_fr\cdot(e\bar d_2)_f(ed_2)_f`$.
- $`\Lambda_{\gamma'}\not\subseteq\Lambda_\gamma`$. The element $`r_0=(e\bar d_2\tau')_f`$ lies in $`\widehat{\mathcal O}_E`$ and satisfies $`(e\tau'^{-1})_fr_0=(e\bar d_2)_f\in\widehat{\mathcal O}_E`$, so $`r_0\in\Lambda_{\gamma'}`$. If $`r_0\in\Lambda_\gamma`$, then $`(ed_2^{-1})_f\in\widehat{\mathcal O}_E`$, so $`d_2^{-1}\in O_{\hat S}`$. Then $`a_{22}^{-1}=d_2^{-1}\mathrm{adj}(a_{22})`$ and $`a_{22}^{-1}a_{21}=\gamma^{-1}\zeta`$ would be over $`O_{\hat S}`$, contrary to assumption.
- $`\Lambda_\gamma`$ is an open subgroup of the compact group $`\widehat{\mathcal O}_E`$, as the preimage of the open set $`\widehat{\mathcal O}_E`$ under a continuous multiplication. So it has finite index.

Hence $`\nu(\gamma)=[\widehat{\mathcal O}_E:\Lambda_{\gamma'}]\,[\Lambda_{\gamma'}:\Lambda_\gamma]`$ with $`[\Lambda_{\gamma'}:\Lambda_\gamma]\ge2`$, so $`\nu(\gamma')<\nu(\gamma)=m`$. $`\square`$

(vii) *$`T[\gamma]^{-1}`$ is over $`O_{\hat S}`$.* Fix $`i\in p`$, let $`d\in\mathrm{Mat}_{\{*\}\times p}(\mathbb A_E)`$ be the $`i`$-th row of $`T[\gamma]^{-1}`$, and put $`h_d=s^{A'}_d`$. Define $`f_2(Y)=f(Y\pi(h_d))-f(Y)`$. By [the subtraction lemma](grh_centre_coeff_sub.md), $`f_2`$ is automorphic and $`(f_2)^H_R(Y)=f^H_R(Y\pi(h_d))-f^H_R(Y)`$ for every splitting $`H`$ and index $`R`$.

First, $`(f_2)^D_T(Y)=0`$ for every $`Y\sim u`$. By Claim 6 applied to $`f_2`$ and the aligned splitting $`A'^{\mathrm{op}}`$ (whose shear is $`s^{A'^{\mathrm{op}}}_x=\mathsf z_{A'\circ B}\bigl(\begin{smallmatrix}0&x\\0&0\end{smallmatrix}\bigr)`$), it suffices to show $`(f_2)^{A'^{\mathrm{op}}\circ B}_{R_{\sigma'}}(Z)=0`$ for $`Z=s^{A'^{\mathrm{op}}}_xY`$, all $`x`$ and all $`\sigma'`$. Write $`\Theta=f^{A'^{\mathrm{op}}\circ B}_{R_{\sigma'}}`$, so the claim is $`\Theta(Z\pi(h_d))=\Theta(Z)`$. By (R3) and (R2), $`Z\sim g''`$ with $`g''=s^{A'^{\mathrm{op}}}_xu`$. By Claim 6a for $`A'^{\mathrm{op}}`$ and (i), $`\mathrm{mat}(g'')\tilde k_{A'^{\mathrm{op}}\circ B}=\tilde k_{A'^{\mathrm{op}}\circ B}c''`$ with $`c''=\begin{pmatrix}t^{-*}&0\\\zeta&\gamma\end{pmatrix}`$ and $`\zeta=-x^*t^{-*}`$. Claim 2, with $`H=A'^{\mathrm{op}}\circ B`$, $`M=\begin{pmatrix}0&d\\0&0\end{pmatrix}`$ (so $`\mathsf z_H(M)=h_d`$) and $`R=R_{\sigma'}`$, gives $`\psi_0((e\mathrm{tr}(MR_{\sigma'}[c'']))_f)\,\Theta(Z\pi(h_d))=\Theta(Z)`$. The lower left block of $`R_{\sigma'}[c'']`$ is $`\delta^{-1}\gamma^*\iota(T)\zeta`$, so

```math
\mathrm{tr}(MR_{\sigma'}[c''])=\delta^{-1}d\gamma^*\iota(T)\zeta=d\,T[\gamma]\,\gamma^{-1}\zeta=(\gamma^{-1}\zeta)_i .
```

If $`\Theta(Z)\ne0`$, Claim S (for $`A'^{\mathrm{op}}`$, $`Z\sim g''`$, $`\tau=t^{-*}`$) shows that $`\gamma^{-1}\zeta`$ is over $`O_{\hat S}`$. Then $`(e(\gamma^{-1}\zeta)_i)_f\in\widehat{\mathcal O}_E`$, so $`\psi_0(\cdot)=1`$ and $`\Theta(Z\pi(h_d))=\Theta(Z)`$. If $`\Theta(Z)=0`$, then $`\Theta(Z\pi(h_d))=0`$, since $`\psi_0`$ does not vanish. This proves the first point.

Second, Claim D for $`f_2`$ gives $`(f_2)^{A'\circ B}_{R_0}(X')=0`$, that is $`F^{A'}_0(X'\pi(h_d))=F^{A'}_0(X')\ne0`$.

Third, $`X'\pi(h_d)\sim uh_d`$ by (R1) and (R2). By Claim 6a and (i), $`\mathrm{mat}(uh_d)\tilde k_{A'\circ B}=\tilde k_{A'\circ B}\begin{pmatrix}t&0\\-\gamma d^*&\gamma\end{pmatrix}`$. Claim S for $`A'`$ shows that $`\gamma^{-1}(-\gamma d^*)=-d^*`$ is over $`O_{\hat S}`$, hence so is $`d`$ (Step 0(a)). As $`i`$ was arbitrary, $`T[\gamma]^{-1}`$ is over $`O_{\hat S}`$, and $`T[\gamma]^{-1}T[\gamma]=1`$. With (v), $`T[\gamma]`$ is primitive over $`O_{\hat S}`$.

(viii) *Vanishing along $`u`$.* Let $`Y\sim u`$. By (f), $`e\mathrm{mat}(Y)=e\mathrm{mat}(u)`$, so

```math
\mathrm{mat}(Y)\tilde k_D=e\mathrm{mat}(u)\tilde k_D+\mathrm{mat}(Y)(1-e)\tilde k_D=e\tilde k_D\gamma+(1-e)\tilde k_D=\tilde k_D\bigl(e\gamma+(1-e)\bigr).
```

Hypothesis 2 (unimodular indices), applied with $`X=Y`$ and this $`\gamma`$, gives $`f^D_T(Y)=0`$ by (vii).

(ix) *Contradiction.* By (viii), Claim D for $`h=f`$ gives $`F^{A'}_0(X')=0`$, contradicting the assumption in (iii). Hence $`F^{A'}_0(X')=0`$ and $`F^{A'}_\sigma(X)=0`$. This proves $`P(n)`$, so $`P(n)`$ holds for all $`n`$ by strong induction.

**Step 6 (conclusion).** Let $`g\in G_{f,S}`$ and $`X_0=(1,g)`$, so that $`\pi(X_0)=X_0`$ by (f). Let $`x\in\mathrm{Mat}_{\{*\}\times p}(\mathbb A_E)`$ and $`\sigma`$ be arbitrary. The element $`s^A_x`$ fixes $`\tilde k_D`$ ((c)), and $`\mathrm{mat}(X_0)(1-e)=1-e`$. Hence $`s^A_xX_0\sim s^A_xX_0`$. Since $`A`$ is admissible, $`P(n)`$ with $`n=\nu(\gamma_{A,s^A_xX_0})+1`$ gives $`F^A_\sigma(s^A_xX_0)=0`$. By Claim 6 for $`h=f`$ and $`A'=A`$, $`f^D_T((1,g))=f^D_T(X_0)=0`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/SingularForms.lean#L248-L326)

```lean
variable {E n n₁ n₂ p : Type} [Field E] [CMType E]
  [Fintype n] [Fintype n₁] [Fintype n₂] [Fintype p] {s : n → ℤˣ} {s₁ : n₁ → ℤˣ}
  (S : Set (FinPlace E)) {W : Space E n s} {W₁ : Space E n₁ s₁} {f : G E s → ℂ}
  {D : W.Splitting W₁ p} (hK : HasLevel f (Kf E n ⊓ supportedOn n S)) (hf : IsAutFunction W f)

lemma freitag {T U s₂ W₀} {W₂ : Space E n₂ s₂} (A : W.Splitting W₀ Unit) (B : W₀.Splitting W₂ p)
    [IsBaseAdapted A] [IsBaseAdapted B] (hD : D.kAdelic = A.iAdelic * B.kAdelic) (hT :
  T.det ≠ 0) (he : U.Nonempty) (hl : ∀ A : W.Splitting .., D.kAdelic = A.iAdelic * B.kAdelic → ∀ g,
  mat g * (1 - idemAdele S.conjClosure) • D.kAdelic = (1 - idemAdele S.conjClosure) • D.kAdelic →
  A.RadicalInvariant B T f (idemAdele U) g) (base : ∀ X γ, D.ActsOnFrame X (idemAdele
  S.conjClosure • γ + (1 - idemAdele S.conjClosure) • 1) → IsPrimitiveMatrix (closureIntegers S)
  (siegelBracket T γ) → D.centreCoeff T f X = 0) (hU : idemAdele S.conjClosure * idemAdele U = 0)
  {g} (hg : g ∈ supportedOn n S) : D.centreCoeff T f g = 0 := by
```
