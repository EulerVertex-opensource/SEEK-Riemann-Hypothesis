---
type: lemma
title: "Splittings with orthogonal isotropic frames and the same inclusion have the same zero term"
status: draft
source:
  kind: note
depends_on: [grh_apply_vec_at_point_add, grh_gram_at_point_eq_map, grh_map_mul_vec_mem_rat_vectors, grh_data_ext, grh_is_unit_j, grh_conj_transpose_j, grh_exists_has_fund_domain_to_adele]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_splitting_zero_term, grh_heis_rep, grh_raw_theta, grh_to_adele_2, grh_std_form_2, grh_adelic_heis]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.zeroTerm_congr"
  module: "Lib.Weil.MixedModel.AdaptedSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdaptedSplitting.lean"
  lines: "52-58"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

Let $`q`$ be a finite index set and $`D'\in\mathrm{Spl}_q(V,V_0)`$ a second splitting of $`V`$ over $`V_0`$, indexed by $`q`$. Write $`k_D,i_D`$ and $`k_{D'},i_{D'}`$ for the isotropic frames and inclusions of $`D`$ and $`D'`$, and $`J`$ for the Gram matrix of $`V`$. If $`k_D^*Jk_{D'}=0`$ and $`i_{D'}=i_D`$, then the [zero terms](../definitions/grh_splitting_zero_term.md) agree: $`Z_{D'}=Z_D`$ as maps $`\mathcal S(V)\to\mathcal S(V_0)`$.

## Proof

Write $`l_D`$ for the second isotropic frame of $`D`$, $`J_0`$ for the Gram matrix of $`V_0`$, $`X`$ and $`X_0`$ for the adelic frames of $`V`$ and $`V_0`$, and, for a model vector $`g`$ and an adelic vector $`z`$, $`g(z)=\theta^{\mathrm{raw}}(\varrho(z)g)`$ for its evaluation by the [raw theta functional](../definitions/grh_raw_theta.md) of the corresponding space. Write $`\iota`$ for the [diagonal adelic embedding](../definitions/grh_to_adele_2.md), $`M_{\mathbb A}`$ for its entrywise application to a matrix $`M`$, and $`J_{s,\mathbb A}`$ and $`J_{s_0,\mathbb A}`$ for the respective [standard forms](../definitions/grh_std_form_2.md). The adelic Gram identities $`X^*J_{\mathbb A}X=J_{s,\mathbb A}`$ and $`X_0^*J_{0,\mathbb A}X_0=J_{s_0,\mathbb A}`$ with the invertible frames $`X,X_0`$ give [invertibility of both Gram matrices](grh_is_unit_j.md) over $`E`$.

**Step 1: $`k_{D'}=k_Da`$ for an invertible $`a\in\mathrm{Mat}_{p\times q}(E)`$.** The same Gram identity for $`X`$ gives $`J^*=J`$ [↗](grh_conj_transpose_j.md). Taking conjugate transposes of $`l_D^*Jk_D=I_p`$, $`i_D^*Jk_D=0`$, and $`i_D^*Jl_D=0`$ gives $`k_D^*Jl_D=I_p`$, $`k_D^*Ji_D=0`$, and $`l_D^*Ji_D=0`$, respectively. Hence the Gram matrix of the columns of $`(l_D,k_D,i_D)`$ for $`J`$ is
```math
\begin{pmatrix}
0&I_p&0\\
I_p&0&0\\
0&0&J_0
\end{pmatrix}.
```
It is invertible, so the columns are linearly independent. The splitting dimension condition $`2|p|+|n_0|=|n|`$ then makes them a basis of $`E^n`$. Reading off coordinates with the [splitting](../definitions/grh_splitting.md) identities gives, for every $`v\in E^n`$,
```math
v=l_D\,(k_D^*Jv)+k_D\,(l_D^*Jv)+i_D\,J_0^{-1}(i_D^*Jv).
```
Apply this to the columns of $`k_{D'}`$. By hypothesis $`k_D^*Jk_{D'}=0`$, and $`i_D^*Jk_{D'}=i_{D'}^*Jk_{D'}=0`$ because $`i_{D'}=i_D`$ and $`D'`$ is a splitting. Hence $`k_{D'}=k_Da`$ with $`a=l_D^*Jk_{D'}`$. Since $`|n_0|+2|p|=|n|=|n_0|+2|q|`$, we have $`|p|=|q|`$. Since $`l_{D'}^*Jk_{D'}=I_q`$, the matrix $`k_{D'}`$ has rank $`|q|`$, so $`a`$ has rank $`|q|`$ and is invertible.

Consequently $`\tilde k_{D'}=X^{-1}(k_Da)_{\mathbb A}=\tilde k_D\,a_{\mathbb A}`$, and $`\tilde\iota_{D'}=X^{-1}(i_{D'})_{\mathbb A}X_0=\tilde\iota_D`$; write $`\tilde k=\tilde k_D`$ and $`\tilde\iota=\tilde\iota_D`$.

**Step 2 (claim): for $`f\in\mathcal S(V)`$ and $`y\in\mathbb A_E^{n_0}`$ the function $`F(b)=f(\tilde\iota y+\tilde kb)`$ on $`\mathbb A_E^p`$ is continuous and invariant under $`E^p`$.** Continuity holds because $`z\mapsto\varrho_V(z)f`$ is continuous (see the [Heisenberg representation](../definitions/grh_heis_rep.md)) and $`\theta^{\mathrm{raw}}_V`$ is continuous. Let $`\xi\in E^p`$ and put $`\gamma=\tilde k\,\iota(\xi)=X^{-1}\iota(k_D\xi)`$. By [quasi-periodicity under rational vectors](grh_apply_vec_at_point_add.md), $`f(\gamma+z)=\beta(\gamma,z)^{-1}f(z)`$ for $`z=\tilde\iota y+\tilde kb`$. Here $`\beta`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md), $`j`$ is the distinguished element of the Weil datum, and $`\psi_E`$ is the standard additive character. Thus
```math
\beta(\gamma,z)=\psi_E\Bigl(\iota(j/2)\,\bigl(y^*\tilde\iota^*J_{s,\mathbb A}\tilde k\,\iota(\xi)+b^*\tilde k^*J_{s,\mathbb A}\tilde k\,\iota(\xi)\bigr)\Bigr)=1,
```
because, by the [Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), $`\tilde k^*J_{s,\mathbb A}\tilde k=(k_D^*Jk_D)_{\mathbb A}=0`$ and $`\tilde\iota^*J_{s,\mathbb A}\tilde k=X_0^*(i_D^*Jk_D)_{\mathbb A}=0`$. Hence $`F(b+\iota(\xi))=F(b)`$. $`\square`$

**Step 3: change of variables.** For each finite index set $`I`$, write $`\mathbb A_E^I/E^I`$ for the quotient by the diagonal image of $`E^I`$. The [adelic fundamental domain](grh_exists_has_fund_domain_to_adele.md) for $`E`$ applies since $`E`$ is totally complex with the chosen embeddings. The finite product of its compact containing set surjects onto the quotient, so the quotient is compact. By Step 2, $`F`$ descends to a continuous function $`\bar F`$ on $`Q=\mathbb A_E^p/E^p`$, so $`F(r(u))=\bar F(u)`$ for every chosen representative $`r(u)`$ of $`u\in Q`$ and is integrable against the Haar probability measure $`\mu_Q`$. Thus the defining formula of the [zero term](../definitions/grh_splitting_zero_term.md) reads $`(Z_Df)(y)=\int_Q\bar F\,d\mu_Q`$, independently of the chosen representatives. Similarly, by Step 1,
```math
(Z_{D'}f)(y)=\int_{Q'}\bar F\bigl(\bar\alpha(q')\bigr)\,d\mu_{Q'}(q'),\qquad Q'=\mathbb A_E^q/E^q,
```
where $`\alpha\colon\mathbb A_E^q\to\mathbb A_E^p`$, $`b'\mapsto a_{\mathbb A}b'`$, and $`\bar\alpha`$ is the induced map. The map $`\alpha`$ is an isomorphism of topological groups with inverse $`b\mapsto(a^{-1})_{\mathbb A}b`$, and both $`\alpha`$ and its inverse carry rational vectors to rational vectors by [rational matrices preserve rational vectors](grh_map_mul_vec_mem_rat_vectors.md). So $`\alpha(E^q)=E^p`$, and $`\bar\alpha\colon Q'\to Q`$ is an isomorphism of compact groups. By uniqueness of Haar measure it carries the Haar probability measure $`\mu_{Q'}`$ to $`\mu_Q`$. Therefore $`(Z_{D'}f)(y)=(Z_Df)(y)`$ for every $`y\in\mathbb A_E^{n_0}`$. By [the evaluation determines the model vector](grh_data_ext.md), $`Z_{D'}f=Z_Df`$ for every $`f\in\mathcal S(V)`$, so $`Z_{D'}=Z_D`$.

## Formalization

```lean
lemma Space.Splitting.zeroTerm_congr (D' : V.Splitting _ q) (hk : D.kᴴ * V.J * D'.k = 0) (hi :
  D'.i = D.i) : D'.zeroTerm = D.zeroTerm :=
```
