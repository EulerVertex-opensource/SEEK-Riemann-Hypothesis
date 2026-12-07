---
type: lemma
title: "The source mixed term of a radical element acts by a character and a translation"
status: draft
source:
  kind: note
depends_on: [grh_gap_hom_source_zero_term_pair_weil, grh_space_omega_u3f1, grh_std_add_char_half, grh_zero_term_apply, grh_u3f1_apply, grh_is_theta_functional_raw_theta, grh_gap_injective_apply_heis_op]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_space_hom, grh_pair_weil, grh_g, grh_k_adelic, grh_i_adelic, grh_std_form_2, grh_splitting_zero_term, grh_heis_rep, grh_mat_to_vec, grh_std_add_char, grh_adelic_heis, grh_raw_theta, grh_quot_mean, grh_space_omega, grh_upsilon_u1, grh_space_char, grh_to_adele_2, grh_hom_signs, grh_space_rat_vectors, grh_g_mat, grh_g_of_mat]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.sourceTerm_radicalElt"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "332-339"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

Let $`T`$ be a Hermitian space with a chosen adelic point for $`(E,n',s')`$, let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md), and let $`\omega_{a,b}`$ be the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of $`G(E,s)\times G(E,s')`$ on $`\mathcal S(\mathrm{Hom}(V,T))`$, for the [Hom space](../definitions/grh_space_hom.md). Write $`\tilde\ell,\tilde k,\tilde\iota`$ for the frames of $`D`$ in standard adelic coordinates (the [isotropic frame](../definitions/grh_k_adelic.md) $`\tilde k`$ and the [inclusion](../definitions/grh_i_adelic.md) $`\tilde\iota`$ are defined there, and $`\tilde\ell`$ likewise) and $`\tilde\ell^\vee,\tilde k^\vee,\tilde\iota^\vee`$ for the dual coordinate maps, $`J_{s_0,\mathbb A}`$ and $`J_{s',\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md), and $`j\in E`$ for the element of the Weil datum. For $`c\in M_{n_0\times p}(\mathbb A_E)`$ and $`z\in M_p(\mathbb A_E)`$ let $`\mathsf n_D(c,z)\in G(E,s)`$ be the element of the [adelic unitary group](../definitions/grh_g.md) with matrix
```math
1-\tilde\iota\,c\,\tilde\ell^\vee+\tilde k\,c^*J_{s_0,\mathbb A}\,\tilde\iota^\vee-\tilde k\cdot\tfrac12\bigl(j^{-1}(z+z^*)+c^*J_{s_0,\mathbb A}c\bigr)\tilde\ell^\vee .
```
For $`x\in M_{n'\times p}(\mathbb A_E)`$ and $`f\in\mathcal S(\mathrm{Hom}(V,T))`$ write $`f[x]_{D,T}=Z_{\mathrm{Hom}(D,T)}\bigl(\varrho(\mathrm{vec}(x\tilde k^\vee))f\bigr)\in\mathcal S(\mathrm{Hom}(V_0,T))`$, where $`\mathrm{Hom}(D,T)`$ is the splitting of $`\mathrm{Hom}(V,T)`$ induced by $`D`$, $`Z`$ is its [zero term](../definitions/grh_splitting_zero_term.md), $`\varrho`$ is the [Heisenberg representation](../definitions/grh_heis_rep.md) and $`\mathrm{vec}`$ the [matrix-to-vector map](../definitions/grh_mat_to_vec.md). Then for all $`c`$, $`z`$, $`x`$ and $`f`$ as above,
```math
\bigl(\omega_{a,b}(\mathsf n_D(c,z),1)f\bigr)[x]_{D,T}=\psi_E\Bigl(\tfrac12\mathrm{tr}\bigl(z\,x^*J_{s',\mathbb A}\,x\bigr)\Bigr)\,\varrho\bigl(\mathrm{vec}(x\,c^*J_{s_0,\mathbb A})\bigr)\bigl(f[x]_{D,T}\bigr),
```
where $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$ and $`\tfrac12`$ is embedded diagonally. No hermitian condition on $`z`$ is assumed.

## Proof

**Step 0 (notation and conventions).** Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), applied entrywise to matrices, and $`{}^*`$ for the conjugate transpose with respect to the involution of $`\mathbb A_E`$. Since $`E`$ is a CM field and each $`\Phi_w`$ intertwines the CM involution with complex conjugation, $`\iota(N)^*=\iota(N^*)`$ for every matrix $`N`$ over $`E`$. Put $`J_s=J_{s,\mathbb A}`$, $`J_{s_0}=J_{s_0,\mathbb A}`$ and $`J'=J_{s',\mathbb A}`$. By the definition of the [standard form](../definitions/grh_std_form_2.md), these are diagonal with entries $`\pm1`$ at infinity and $`1`$ at the finite places, so $`J_s^*=J_s`$, $`J_s^2=1`$, and the same holds for $`J_{s_0}`$ and $`J'`$. Let $`x_V,x_{V_0},x_T`$ be the adelic frames and $`J,J_0,J_T`$ the Gram matrices of $`V,V_0,T`$. Then $`x_V^*\iota(J)x_V=J_s`$, so

```math
\iota(J)=x_V^{-*}J_sx_V^{-1},
```

and in particular $`\iota(J)`$ is hermitian. Since $`\iota`$ is injective, $`J^*=J`$; likewise $`J_0^*=J_0`$ and $`J_T^*=J_T`$. Let $`(k,\ell,i)`$ be the matrices of $`D`$ and put $`\tilde k=x_V^{-1}\iota(k)`$, $`\tilde\ell=x_V^{-1}\iota(\ell)`$, $`\tilde\iota=x_V^{-1}\iota(i)x_{V_0}`$ (the [isotropic frame](../definitions/grh_k_adelic.md) and the [inclusion](../definitions/grh_i_adelic.md)). The dual coordinate maps are

```math
\tilde k^\vee=\tilde\ell^*J_s,\qquad\tilde\ell^\vee=\tilde k^*J_s,\qquad\tilde\iota^\vee=J_{s_0}\tilde\iota^*J_s .
```

For rational $`n\times q`$ and $`n\times q'`$ matrices $`a,b`$ we have $`(x_V^{-1}\iota(a))^*J_s(x_V^{-1}\iota(b))=\iota(a)^*x_V^{-*}J_sx_V^{-1}\iota(b)=\iota(a^*Jb)`$. We use this identity repeatedly; call it $`(\dagger)`$.

Write $`C=c^*J_{s_0}c`$,

```math
M=\tfrac12\bigl(j^{-1}(z+z^*)+C\bigr)\in M_p(\mathbb A_E),
```

with $`\tfrac12`$ and $`j^{-1}`$ embedded diagonally, and $`u=1-\tilde\iota c\tilde\ell^\vee+\tilde kc^*J_{s_0}\tilde\iota^\vee-\tilde kM\tilde\ell^\vee\in M_n(\mathbb A_E)`$. (We verify in Claim 2 below that $`u`$ preserves $`J_s`$ and thus defines the element $`\mathsf n_D(c,z)\in G(E,s)`$.)

**Claim 1 (duality and resolution of the identity).** The following hold:

```math
\tilde k^\vee\tilde k=1,\ \tilde k^\vee\tilde\ell=0,\ \tilde k^\vee\tilde\iota=0,\quad \tilde\ell^\vee\tilde k=0,\ \tilde\ell^\vee\tilde\ell=1,\ \tilde\ell^\vee\tilde\iota=0,\quad \tilde\iota^\vee\tilde k=0,\ \tilde\iota^\vee\tilde\ell=0,\ \tilde\iota^\vee\tilde\iota=1,
```

```math
\tilde k\tilde k^\vee+\tilde\iota\tilde\iota^\vee+\tilde\ell\tilde\ell^\vee=1_n .
```

*Proof.* By $`(\dagger)`$ and the [splitting](../definitions/grh_splitting.md) identities $`k^*Jk=\ell^*J\ell=0`$, $`\ell^*Jk=1`$, $`i^*Jk=i^*J\ell=0`$, $`i^*Ji=J_0`$ (together with their conjugate transposes, using $`J^*=J`$):
- $`\tilde k^\vee\tilde k=\iota(\ell^*Jk)=1`$, $`\tilde k^\vee\tilde\ell=\iota(\ell^*J\ell)=0`$ and $`\tilde k^\vee\tilde\iota=\iota(\ell^*Ji)x_{V_0}=0`$;
- $`\tilde\ell^\vee\tilde k=\iota(k^*Jk)=0`$, $`\tilde\ell^\vee\tilde\ell=\iota(k^*J\ell)=1`$ and $`\tilde\ell^\vee\tilde\iota=\iota(k^*Ji)x_{V_0}=0`$;
- $`\tilde\iota^\vee\tilde k=J_{s_0}x_{V_0}^*\iota(i^*Jk)=0`$ and $`\tilde\iota^\vee\tilde\ell=0`$, similarly;
- $`\tilde\iota^\vee\tilde\iota=J_{s_0}x_{V_0}^*\iota(J_0)x_{V_0}=J_{s_0}J_{s_0}=1`$.

Let $`F=(\tilde k\mid\tilde\iota\mid\tilde\ell)`$, an $`n\times(p\sqcup n_0\sqcup p)`$ matrix, and let $`G`$ be the matrix with row blocks $`\tilde k^\vee,\tilde\iota^\vee,\tilde\ell^\vee`$. The nine relations say $`GF=1`$. Since $`|n|=|n_0|+2|p|`$, $`F`$ and $`G`$ are square matrices over the commutative ring $`\mathbb A_E`$, so $`\det G\det F=1`$ and $`F`$ is invertible with inverse $`G`$. Hence $`FG=1`$, which is the displayed sum. $`\square`$

**Claim 2 (unitarity of the radical element and its action on the frames).** For arbitrary $`c\in M_{n_0\times p}(\mathbb A_E)`$ and $`z\in M_p(\mathbb A_E)`$, the matrix $`u`$ is invertible and satisfies $`u^*J_su=J_s`$, so it defines the element $`\mathsf n_D(c,z)\in G(E,s)`$ via [the construction of an element](../definitions/grh_g_of_mat.md) of $`G(E,s)`$ from an isometric matrix. Moreover, letting $`Y=x\,\tilde k^\vee u\in M_{n'\times n}(\mathbb A_E)`$,

```math
u\tilde k=\tilde k,\qquad \tilde\iota^\vee u\tilde\iota=1,\qquad Y\tilde k=x,\qquad Y\tilde\iota=xc^*J_{s_0},\qquad Y\tilde\ell=-xM .
```

*Proof.* By Claim 1, $`u\tilde k=\tilde k-\tilde\iota c(\tilde\ell^\vee\tilde k)+\tilde kc^*J_{s_0}(\tilde\iota^\vee\tilde k)-\tilde kM(\tilde\ell^\vee\tilde k)=\tilde k`$. Next, $`u\tilde\iota=\tilde\iota+\tilde kc^*J_{s_0}`$, because $`\tilde\ell^\vee\tilde\iota=0`$ and $`\tilde\iota^\vee\tilde\iota=1`$; hence $`\tilde\iota^\vee u\tilde\iota=1+(\tilde\iota^\vee\tilde k)c^*J_{s_0}=1`$. Similarly, $`u\tilde\ell=\tilde\ell-\tilde\iota c-\tilde kM`$, because $`\tilde\ell^\vee\tilde\ell=1`$ and $`\tilde\iota^\vee\tilde\ell=0`$. With the invertible matrix $`F=(\tilde k\mid\tilde\iota\mid\tilde\ell)`$ and $`F^{-1}=G`$ from Claim 1, these three identities read $`uF=FB`$ (so $`u=FBF^{-1}`$), where

```math
B=\begin{pmatrix} 1_p & c^*J_{s_0} & -M \\ 0 & 1_{n_0} & -c \\ 0 & 0 & 1_p \end{pmatrix}.
```

Being block upper triangular with identity diagonal blocks, $`B`$ is invertible over $`\mathbb A_E`$ (with explicit inverse obtained by replacing $`c^*J_{s_0},-M,-c`$ with $`-c^*J_{s_0},M-C,c`$), and hence $`u=FBF^{-1}`$ is invertible.

In the ordered frame $`F`$, the Gram matrix $`H_F=F^*J_sF`$ is computed using $`\tilde k^*J_s=\tilde\ell^\vee`$, $`\tilde\iota^*J_s=J_{s_0}\tilde\iota^\vee`$ (as $`J_{s_0}^2=1`$), $`\tilde\ell^*J_s=\tilde k^\vee`$, and Claim 1:

```math
H_F=F^*J_sF=\begin{pmatrix} 0 & 0 & 1_p \\ 0 & J_{s_0} & 0 \\ 1_p & 0 & 0 \end{pmatrix}.
```

Since $`J_{s_0}^*=J_{s_0}`$, block multiplication gives

```math
B^*H_FB=\begin{pmatrix} 1_p & 0 & 0 \\ J_{s_0}c & 1_{n_0} & 0 \\ -M^* & -c^* & 1_p \end{pmatrix}\begin{pmatrix} 0 & 0 & 1_p \\ 0 & J_{s_0} & -J_{s_0}c \\ 1_p & c^*J_{s_0} & -M \end{pmatrix}=\begin{pmatrix} 0 & 0 & 1_p \\ 0 & J_{s_0} & 0 \\ 1_p & 0 & C-M-M^* \end{pmatrix},
```

so the only possibly nonzero block of $`B^*H_FB-H_F`$ is the bottom-right block $`C-M-M^*`$. Here $`C^*=(c^*J_{s_0}c)^*=c^*J_{s_0}^*c=C`$ and $`(z+z^*)^*=z+z^*`$ are Hermitian. By the [Weil datum](../definitions/grh_weil_data.md), $`\bar j=-j`$ with $`j\ne 0`$, so $`\overline{j^{-1}}=-j^{-1}`$, while $`\overline{2^{-1}}=2^{-1}`$. Since $`\iota`$ intertwines the CM involution of $`E`$ with the involution of $`\mathbb A_E`$, we have $`\overline{\iota(j^{-1})}=-\iota(j^{-1})`$ and $`\overline{\iota(2^{-1})}=\iota(2^{-1})`$, whence

```math
M^*=\iota(2^{-1})\bigl(-\iota(j^{-1})(z+z^*)+C\bigr)
```

and therefore $`M+M^*=\iota(2^{-1})(2C)=C`$. Thus $`C-M-M^*=0`$, so $`B^*H_FB=H_F`$. Since $`u=FBF^{-1}`$ and $`J_s=F^{-*}H_FF^{-1}`$, it follows that

```math
u^*J_su=F^{-*}B^*F^*\bigl(F^{-*}H_FF^{-1}\bigr)FBF^{-1}=F^{-*}(B^*H_FB)F^{-1}=F^{-*}H_FF^{-1}=J_s.
```

By [the construction of an element](../definitions/grh_g_of_mat.md) of $`G(E,s)`$ from an isometric matrix, the matrix $`u`$ therefore defines the element $`\mathsf n_D(c,z)\in G(E,s)`$ (with [adelic matrix](../definitions/grh_g_mat.md) $`u`$) for arbitrary $`c`$ and $`z`$.

Finally $`\tilde k^\vee u=\tilde k^\vee+c^*J_{s_0}\tilde\iota^\vee-M\tilde\ell^\vee`$, using $`\tilde k^\vee\tilde\iota=0`$ and $`\tilde k^\vee\tilde k=1`$. Multiplying on the right by $`\tilde k,\tilde\iota,\tilde\ell`$ and using Claim 1 gives $`\tilde k^\vee u\tilde k=1`$, $`\tilde k^\vee u\tilde\iota=c^*J_{s_0}`$ and $`\tilde k^\vee u\tilde\ell=-M`$. Multiply these on the left by $`x`$. $`\square`$

**Claim 3 (Heisenberg law of a zero term).** Let $`U`$, $`U_0`$ be Hermitian spaces with chosen adelic points (signs $`t`$ on $`N`$ and $`t_0`$ on $`N_0`$, frames $`X`$, $`X_0`$, Gram matrices $`J_U`$, $`J_{U_0}`$), and let $`D'`$ be a splitting of $`U`$ over $`U_0`$ indexed by $`r`$, with matrices $`(k',\ell',i')`$ and adelic frames $`\tilde k'=X^{-1}\iota(k')`$ and $`\tilde\iota'=X^{-1}\iota(i')X_0`$. Then for every $`F\in\mathcal S(U)`$, $`b\in\mathbb A_E^r`$ and $`w\in\mathbb A_E^{N_0}`$,

```math
Z_{D'}\bigl(\varrho_U(\tilde k'b)F\bigr)=Z_{D'}F,\qquad Z_{D'}\bigl(\varrho_U(\tilde\iota'w)F\bigr)=\varrho_{U_0}(w)\,Z_{D'}F .
```

*Proof.* Write $`\beta_U,\beta_{U_0}`$ for the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md), so $`\beta_U(v,v')=\psi_E(\iota(j/2)\,v'^*J_{t,\mathbb A}v)`$. Write $`\widetilde G(y)=\theta^{\mathrm{raw}}(\varrho(y)G)`$ for the theta evaluation, as in [the pointwise formula for the zero term](grh_zero_term_apply.md). As in $`(\dagger)`$, with $`X`$ in place of $`x_V`$, the splitting identities give

```math
\tilde k'^*J_{t,\mathbb A}\tilde k'=0,\qquad \tilde\iota'^*J_{t,\mathbb A}\tilde k'=0,\qquad \tilde\iota'^*J_{t,\mathbb A}\tilde\iota'=X_0^*\iota(J_{U_0})X_0=J_{t_0,\mathbb A}.
```

Hence for all $`b,\eta\in\mathbb A_E^r`$ and $`y,w\in\mathbb A_E^{N_0}`$, we have $`\beta_U(\tilde k'b,\tilde\iota'y+\tilde k'\eta)=\beta_U(\tilde\iota'y+\tilde k'\eta,\tilde k'b)=1`$, $`\beta_U(\tilde\iota'y,\tilde\iota'w)=\beta_{U_0}(y,w)`$, and $`\beta_U(\tilde k'\eta,\tilde\iota'w)=1`$. By [the pointwise formula for the Heisenberg action](grh_u3f1_apply.md), $`(\varrho(v)G)^\sim(y)=\beta(y,v)\widetilde G(y+v)`$.

*Periodicity.* For $`y\in\mathbb A_E^{N_0}`$ put $`\phi_y(t')=\widetilde F(\tilde\iota'y+\tilde k't')`$ for $`t'\in\mathbb A_E^r`$. For $`\xi\in E^r`$ the vector $`\gamma=\tilde k'\iota(\xi)=X^{-1}\iota(k'\xi)`$ lies in the [rational vectors](../definitions/grh_space_rat_vectors.md) $`R_U`$. The Heisenberg law $`\varrho(\gamma)\varrho(v)=\beta_U(\gamma,v)\varrho(\gamma+v)`$ of the [Heisenberg representation](../definitions/grh_heis_rep.md) and the invariance $`\theta^{\mathrm{raw}}(\varrho(\gamma)G)=\theta^{\mathrm{raw}}(G)`$ ([raw theta is invariant](grh_is_theta_functional_raw_theta.md)) give, with $`v=\tilde\iota'y+\tilde k't'`$,

```math
\phi_y(t'+\iota(\xi))=\beta_U(\gamma,v)^{-1}\theta^{\mathrm{raw}}\bigl(\varrho(\gamma)\varrho(v)F\bigr)=\theta^{\mathrm{raw}}(\varrho(v)F)=\phi_y(t').
```

So $`\phi_y`$ descends to a function $`\bar\phi_y`$ on $`Q=\mathbb A_E^r/\iota(E^r)`$, and $`\phi_y(\tilde q+b)=\bar\phi_y(q+[b])`$ for every representative $`\tilde q`$ of $`q`$.

*First identity.* By the zero-term formula and the facts above, for every $`y`$,

```math
\bigl(Z_{D'}\varrho(\tilde k'b)F\bigr)^\sim(y)=\int_Q\beta_U(\tilde\iota'y+\tilde k'\tilde q,\tilde k'b)\,\phi_y(\tilde q+b)\,d\mu_Q(q)=\int_Q\bar\phi_y(q+[b])\,d\mu_Q(q).
```

Translation by $`[b]`$ is a homeomorphism of $`Q`$ preserving the Haar probability $`\mu_Q`$. So $`q\mapsto\bar\phi_y(q+[b])`$ is integrable if and only if $`\bar\phi_y`$ is, and then the integrals agree. Both sides are $`0`$ otherwise, by the convention of the [quotient mean](../definitions/grh_quot_mean.md). The result is $`\int_Q\phi_y(\tilde q)\,d\mu_Q=(Z_{D'}F)^\sim(y)`$.

*Second identity.* Similarly,

```math
\bigl(Z_{D'}\varrho(\tilde\iota'w)F\bigr)^\sim(y)=\int_Q\beta_U(\tilde\iota'y+\tilde k'\tilde q,\tilde\iota'w)\,\widetilde F\bigl(\tilde\iota'(y+w)+\tilde k'\tilde q\bigr)\,d\mu_Q=\beta_{U_0}(y,w)\,(Z_{D'}F)^\sim(y+w),
```

and the right side is $`\bigl(\varrho_{U_0}(w)Z_{D'}F\bigr)^\sim(y)`$ by the pointwise formula again.

In both cases the two vectors of $`\mathcal S(U_0)`$ have the same theta evaluation everywhere. The raw theta functional of $`U_0`$ is a theta functional ([invariance and normalization](grh_is_theta_functional_raw_theta.md)), so [it separates vectors](grh_gap_injective_apply_heis_op.md) and the vectors coincide. $`\square`$

**Claim 4 (the Hom splitting in coordinates).** Write $`H_{\mathrm{rat}}=J_T\otimes(J^{-1})^{\mathsf T}`$ and $`H_{0,\mathrm{rat}}=J_T\otimes(J_0^{-1})^{\mathsf T}`$ for the rational Gram matrices of the [Hom spaces](../definitions/grh_space_hom.md) $`\mathrm{Hom}(V,T)`$ and $`\mathrm{Hom}(V_0,T)`$. The normalized source-induced splitting $`\mathrm{Hom}(D,T)`$ of $`\mathrm{Hom}(V,T)`$ over $`\mathrm{Hom}(V_0,T)`$, indexed by $`n'\times p`$ (whose zero term $`Z_H=Z_{\mathrm{Hom}(D,T)}`$ is used in Steps A–C below), is defined by the three rational matrices

```math
K_H=J_T^{-1}\otimes(k^*J)^{\mathsf T},\qquad L_H=1\otimes(\ell^*J)^{\mathsf T},\qquad I_H=1\otimes(J_0^{-1}i^*J)^{\mathsf T}.
```

Indeed, using $`J^*=J`$, $`J_0^*=J_0`$, $`J_T^*=J_T`$, and $`(M_1^{\mathsf T})^*(J^{-1})^{\mathsf T}M_2^{\mathsf T}=(M_2J^{-1}M_1^*)^{\mathsf T}`$ together with the splitting identities for $`D`$ ($`k^*Jk=\ell^*J\ell=0`$, $`k^*J\ell=\ell^*Jk=1`$, $`i^*Jk=i^*J\ell=0`$, $`i^*Ji=J_0`$), we verify all six splitting identities: $`K_H^*H_{\mathrm{rat}}K_H=J_T^{-1}\otimes(k^*Jk)^{\mathsf T}=0`$, $`L_H^*H_{\mathrm{rat}}L_H=J_T\otimes(\ell^*J\ell)^{\mathsf T}=0`$, $`L_H^*H_{\mathrm{rat}}K_H=(1\cdot J_TJ_T^{-1})\otimes(k^*J\ell)^{\mathsf T}=1_{n'\times p}`$, $`I_H^*H_{\mathrm{rat}}I_H=J_T\otimes(J_0^{-1}i^*JiJ_0^{-1})^{\mathsf T}=J_T\otimes(J_0^{-1})^{\mathsf T}=H_{0,\mathrm{rat}}`$, $`I_H^*H_{\mathrm{rat}}K_H=1\otimes(k^*JiJ_0^{-1})^{\mathsf T}=0`$, and $`I_H^*H_{\mathrm{rat}}L_H=J_T\otimes(\ell^*JiJ_0^{-1})^{\mathsf T}=0`$. Together with the cardinality identity $`|n'||n|=|n'||n_0|+2|n'||p|`$, this shows that $`(K_H,L_H,I_H)`$ is the normalized source-induced splitting $`\mathrm{Hom}(D,T)`$.

Write $`J_H=J'\otimes J_s`$ for the standard form of the signs $`s'\otimes s`$, $`\beta_H,\beta_0`$ for the bicharacters of $`\mathrm{Hom}(V,T)`$ and $`\mathrm{Hom}(V_0,T)`$, and $`\varrho_H,\varrho_0`$ for their Heisenberg representations. Then for $`B\in M_{n'\times p}(\mathbb A_E)`$, $`W\in M_{n'\times n_0}(\mathbb A_E)`$ and $`U,U'\in M_{n'\times n}(\mathbb A_E)`$,

```math
\tilde k_H\mathrm{vec}B=\mathrm{vec}\bigl(J'x_T^*B\,\tilde\ell^\vee\bigr),\qquad \tilde\iota_H\mathrm{vec}W=\mathrm{vec}\bigl(W\tilde\iota^\vee\bigr),\qquad \beta_H(\mathrm{vec}U,\mathrm{vec}U')=\psi_E\bigl(\iota(j/2)\mathrm{tr}(U'^*J'UJ_s)\bigr).
```

*Proof.* For the Kronecker product, $`(A\otimes B'^{\mathsf T})\mathrm{vec}X=\mathrm{vec}(AXB')`$, since $`\sum_{k,l}A_{ik}B'_{lj}X_{kl}=(AXB')_{ij}`$ (see [the matrix-to-vector map](../definitions/grh_mat_to_vec.md)). The frame of $`\mathrm{Hom}(V,T)`$ has inverse $`x_T^{-1}\otimes x_V^{\mathsf T}`$, and $`\mathrm{Hom}(V_0,T)`$ has frame $`x_T\otimes(x_{V_0}^{-1})^{\mathsf T}`$. Using $`(A\otimes B)(A'\otimes B')=AA'\otimes BB'`$, we get the following.
- $`\tilde k_H=x_T^{-1}\iota(J_T)^{-1}\otimes(\iota(k^*J)x_V)^{\mathsf T}`$. Here $`x_T^{-1}\iota(J_T)^{-1}=x_T^{-1}x_TJ'x_T^*=J'x_T^*`$ and $`\iota(k)^*\iota(J)x_V=\iota(k)^*x_V^{-*}J_s=\tilde k^*J_s=\tilde\ell^\vee`$.
- $`\tilde\iota_H=1\otimes(x_{V_0}^{-1}\iota(J_0)^{-1}\iota(i)^*\iota(J)x_V)^{\mathsf T}`$. Here $`x_{V_0}^{-1}\iota(J_0)^{-1}=J_{s_0}x_{V_0}^*`$, so the right factor is $`(J_{s_0}\tilde\iota^*J_s)^{\mathsf T}=(\tilde\iota^\vee)^{\mathsf T}`$.

Apply the Kronecker–vec identity. Finally, $`\mathrm{vec}U'^*J_H\mathrm{vec}U=\sum_{a,b}\overline{U'_{ab}}(J'UJ_s)_{ab}=\mathrm{tr}(U'^*J'UJ_s)`$. $`\square`$

**Step A (moving the Heisenberg operator).** By the definition of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), $`\omega_{a,b}(u,1)=\chi\,\omega_H(\gamma)`$ with a scalar $`\chi`$ and $`\gamma=\rho_{\mathrm{Hom}}(u,1)`$. The element $`\gamma`$ acts on $`n'\times n`$ matrices by $`X\mapsto Xu^{-1}`$, and $`\gamma^{-1}`$ by $`X\mapsto Xu`$. [The intertwining identity](grh_space_omega_u3f1.md) $`\omega_H(\gamma)\varrho_H(v')=\varrho_H(\gamma v')\omega_H(\gamma)`$, with $`v'=\gamma^{-1}\mathrm{vec}(x\tilde k^\vee)=\mathrm{vec}(Y)`$, gives

```math
\varrho_H\bigl(\mathrm{vec}(x\tilde k^\vee)\bigr)\,\omega_{a,b}(u,1)f=\omega_{a,b}(u,1)\,\varrho_H(\mathrm{vec}Y)f .
```

Applying $`Z_H=Z_{\mathrm{Hom}(D,T)}`$ gives $`\bigl(\omega_{a,b}(u,1)f\bigr)[x]_{D,T}=Z_H\bigl(\omega_{a,b}(u,1)\varrho_H(\mathrm{vec}Y)f\bigr)`$.

**Step B (the zero term absorbs $`u`$).** The group $`\widehat{[U(1)]}`$ contains the [restricted splitting character](../definitions/grh_upsilon_u1.md) $`\upsilon_{U(1)}`$. Put $`a'=a\,\upsilon_{U(1)}^{-|p|}\in\widehat{[U(1)]}`$, so $`a'\upsilon_{U(1)}^{|p|}=a`$. By Claim 2, $`u\tilde k=\tilde k\cdot1`$ and $`J_{s_0}\tilde\iota^*J_su\tilde\iota=\tilde\iota^\vee u\tilde\iota=1`$. These are the hypotheses of [the zero term of the Hom splitting under the Weil representation](grh_gap_hom_source_zero_term_pair_weil.md) for $`(a',b)`$, $`g=u`$, $`g_0=1`$, $`m=1`$. With $`h=1`$ that result gives, for every $`F\in\mathcal S(\mathrm{Hom}(V,T))`$,

```math
Z_H\bigl(\omega_{a,b}(u,1)F\bigr)=\chi_{b,|n'|}(1)^{-1}\bigl(\sqrt{|1|_{\mathbb A}}\bigr)^{|n'|}\,\omega_{a',b}(1,1)\,Z_HF=Z_HF,
```

because a character takes the value $`1`$ at $`1`$, $`|1|_{\mathbb A}=1`$, and $`\omega_{a',b}`$ sends the identity pair to the identity operator. With Step A,

```math
\bigl(\omega_{a,b}(u,1)f\bigr)[x]_{D,T}=Z_H\bigl(\varrho_H(\mathrm{vec}Y)f\bigr).
```

**Step C (splitting $`\mathrm{vec}Y`$).** By Claim 1 and Claim 2,

```math
Y=Y\tilde k\,\tilde k^\vee+Y\tilde\iota\,\tilde\iota^\vee+Y\tilde\ell\,\tilde\ell^\vee=x\tilde k^\vee+w\,\tilde\iota^\vee-xM\tilde\ell^\vee,\qquad w=xc^*J_{s_0}.
```

Put $`P=\mathrm{vec}(x\tilde k^\vee)`$, $`Q=\mathrm{vec}(w\tilde\iota^\vee)`$ and $`R=\mathrm{vec}(-xM\tilde\ell^\vee)`$, so $`\mathrm{vec}Y=R+Q+P`$. By Claim 4, $`Q=\tilde\iota_H\mathrm{vec}w`$ and $`R=\tilde k_H\mathrm{vec}B`$ with $`B=-x_T^{-*}J'xM`$, since $`J'x_T^*x_T^{-*}J'=1`$. The Heisenberg law $`\varrho_H(v)\varrho_H(v')=\beta_H(v,v')\varrho_H(v+v')`$ gives

```math
\varrho_H(\mathrm{vec}Y)=\beta_H(R,Q+P)^{-1}\beta_H(Q,P)^{-1}\,\varrho_H(R)\,\varrho_H(Q)\,\varrho_H(P).
```

Apply $`Z_H`$ and Claim 3 for the splitting $`\mathrm{Hom}(D,T)`$: first its first identity (for $`R`$), then its second identity (for $`Q`$). Since $`Z_H(\varrho_H(P)f)=f[x]_{D,T}`$ by definition,

```math
Z_H\bigl(\varrho_H(\mathrm{vec}Y)f\bigr)=\beta_H(R,Q+P)^{-1}\beta_H(Q,P)^{-1}\,\varrho_0(\mathrm{vec}w)\bigl(f[x]_{D,T}\bigr).
```

We compute the bicharacters with Claim 4 and cyclicity of the trace, using $`\tilde k^{\vee*}=J_s\tilde\ell`$, $`\tilde\ell^{\vee*}=J_s\tilde k`$, $`\tilde\iota^{\vee*}=J_s\tilde\iota J_{s_0}`$, $`J_s^2=1`$ and $`(\dagger)`$.
- $`\beta_H(Q,P)`$ has trace $`\mathrm{tr}(\tilde k^{\vee*}x^*J'w\tilde\iota^\vee J_s)=\mathrm{tr}(x^*J'w\,J_{s_0}\tilde\iota^*J_s\tilde\ell)`$, and $`\tilde\iota^*J_s\tilde\ell=x_{V_0}^*\iota(i^*J\ell)=0`$. So $`\beta_H(Q,P)=1`$.
- $`\beta_H(R,Q)`$ has trace $`-\mathrm{tr}(\tilde\iota^{\vee*}w^*J'xM\tilde\ell^\vee J_s)=-\mathrm{tr}(w^*J'xM\,\tilde k^*J_s\tilde\iota\,J_{s_0})`$, and $`\tilde k^*J_s\tilde\iota=\iota(k^*Ji)x_{V_0}=0`$. So $`\beta_H(R,Q)=1`$.
- $`\beta_H(R,P)`$ has trace $`-\mathrm{tr}(\tilde k^{\vee*}x^*J'xM\tilde\ell^\vee J_s)=-\mathrm{tr}(x^*J'xM\,\tilde k^*J_s\tilde\ell)=-\mathrm{tr}(HM)`$, with $`H=x^*J'x`$, since $`\tilde k^*J_s\tilde\ell=\iota(k^*J\ell)=1`$. So $`\beta_H(R,P)=\psi_E(-\iota(j/2)\mathrm{tr}(HM))`$.

Since $`\psi_E`$ is an additive character and $`\beta_H`$ is multiplicative in its second variable,

```math
\bigl(\omega_{a,b}(u,1)f\bigr)[x]_{D,T}=\psi_E\bigl(\iota(j/2)\mathrm{tr}(HM)\bigr)\,\varrho_0\bigl(\mathrm{vec}(xc^*J_{s_0})\bigr)\bigl(f[x]_{D,T}\bigr).
```

**Step D (the phase).** It remains to show $`\psi_E(\alpha)=\psi_E(\alpha')`$ for $`\alpha=\iota(j/2)\mathrm{tr}(HM)`$ and $`\alpha'=\iota(1/2)\mathrm{tr}(zH)`$; note $`\mathrm{tr}(zH)=\mathrm{tr}(z\,x^*J'x)`$ is the trace in the statement. For a square matrix $`N`$, $`\overline{\mathrm{tr}N}=\mathrm{tr}N^*`$.
- The matrices $`H=x^*J'x`$ and $`C=c^*J_{s_0}c`$ are hermitian ($`J'^*=J'`$, $`J_{s_0}^*=J_{s_0}`$), and so is $`z+z^*`$. Hence $`\mathrm{tr}((z+z^*)H)`$ and $`\mathrm{tr}(CH)`$ are fixed by the involution: for instance, $`\overline{\mathrm{tr}(CH)}=\mathrm{tr}(HC)=\mathrm{tr}(CH)`$.
- The [Weil datum](../definitions/grh_weil_data.md) gives $`\bar j=-j`$, so $`\overline{\iota(j)}=-\iota(j)`$.
- Expanding $`M`$ gives $`\alpha=\iota(1/4)\mathrm{tr}((z+z^*)H)+\iota(j/4)\mathrm{tr}(CH)`$. Therefore $`\alpha+\bar\alpha=\iota(1/2)\mathrm{tr}((z+z^*)H)`$.
- Also $`\overline{\mathrm{tr}(zH)}=\mathrm{tr}(Hz^*)=\mathrm{tr}(z^*H)`$, so $`\alpha'+\overline{\alpha'}=\iota(1/2)\mathrm{tr}((z+z^*)H)`$ as well.

By [the half-trace lemma for the standard additive character](grh_std_add_char_half.md), applied twice,

```math
\psi_E(\alpha)=\psi_E\bigl(\iota(1/2)(\alpha+\bar\alpha)\bigr)=\psi_E\bigl(\iota(1/2)(\alpha'+\overline{\alpha'})\bigr)=\psi_E(\alpha').
```

Substituting into Step C gives the statement. The hermitian condition on $`z`$ was never used. $`\blacksquare`$

## Formalization

```lean
lemma sourceTerm_radicalElt c z x f : D.sourceTerm T x (pairWeil V T a b (D.radicalElt c z, 1) f) =
  (stdAddChar E (toAdele (2⁻¹) * (z * (xᴴ * stdForm E s' * x)).trace)).1 • ϱ _
  (matToVec (x * cᴴ * stdForm E s₀)) (D.sourceTerm T x f) :=
```
