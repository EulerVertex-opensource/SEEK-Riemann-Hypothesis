---
type: lemma
title: "Action of integral finite adelic unitary elements on modulus data"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_integrated_fin, grh_pair_weil_name_of_mem, grh_pair_weil_eq_smul_of_proj_on_eq, grh_lift_integral_fn_mul, grh_proj_on_vac_elem, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_pair_weil, grh_mod_datum, grh_kf_map, grh_weil_data, grh_space_2, grh_modulus_lift_fn, grh_name, grh_integrated, grh_vac_elem, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_modDatum_Kf"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "67-72"
  statement_hash: "172a0b52995d"
  proof_hash: "64c5828adefa"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ for $`(E,n,s)`$ and $`(E,n',s')`$. In these frames the Gram matrices are $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at every infinite place and the identity at the finite places. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the norm-one elements coming from $`E`$. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate, and put $`R=\mathcal O_E/\mathfrak m`$.

Take $`k\in K_0(E,n)`$ and $`k'\in K_0(E,n')`$, where $`K_0(E,i)`$ consists of the matrices in $`\mathrm{GL}_i(\widehat{\mathcal O}_E)`$ that are unitary for the identity form over the finite adeles. Write $`\mathrm{red}_{\mathfrak m}(k),\mathrm{red}_{\mathfrak m}(k')`$ for their images under the reduction modulo $`\mathfrak m`$ in the corresponding general linear groups over $`R`$. Write $`\det_f(k)=\det(1,k)`$ and $`\det_f(k')=\det(1,k')`$ for the norm-one adelic determinants obtained by adjoining the archimedean identities.

For every function $`\Psi:\mathrm{Mat}_{n'\times n}(R)\to\mathbb C`$ and every $`v`$ in the real Heisenberg vacuum model of $`\mathrm{Hom}(S,T)`$, the following identity holds in the adelic vacuum model $`\mathcal S(\mathrm{Hom}(S,T))`$:

```math
\omega_{a,b}\bigl((1,k),(1,k')\bigr)\,(v\otimes\Psi\otimes\varphi^\circ)
= a(\det_f(k'))\,b(\det_f(k))^{-1}\,\bigl(v\otimes\Psi^*\otimes\varphi^\circ\bigr),\qquad \Psi^*(X)=\Psi\bigl(\mathrm{red}_{\mathfrak m}(k')^{-1}X\mathrm{red}_{\mathfrak m}(k)\bigr).
```

Here $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), $`v\otimes\Psi\otimes\varphi^\circ`$ is the [modulus datum](../definitions/grh_mod_datum.md) for $`S`$, $`T`$ and $`\mathfrak m`$, and the character values in the scalar are viewed in $`\mathbb C`$. The real model for $`v`$ is on $`\mathbb C^\Lambda`$, where $`\Lambda=V_E^\infty\times(n'\times n)`$ and $`V_E^\infty`$ is the set of infinite places of $`E`$. Set $`D=\mathrm{diag}(s'(i)s(j))_{(w,(i,j))\in\Lambda}`$ and $`\beta(x,y)=\exp((y^*Dx-x^*Dy)/2)`$. With $`\mu`$ equal to Lebesgue measure divided by $`\pi^{|\Lambda|}`$, the model consists of the $`\mu`$-integrable functions $`v`$ satisfying

```math
v(x)=\int_{\mathbb C^\Lambda}v(y)\,\beta(y,x)\,\exp(-\|x-y\|^2/2)\,d\mu(y)\qquad\text{for every }x\in\mathbb C^\Lambda.
```

## Proof

Put $`H=\mathrm{Hom}(S,T)`$ and let $`A=\mathrm{places}(\mathfrak m)`$ be the finite places dividing $`\mathfrak m`$. Let $`e_A`$ be the finite adele with component $`1`$ on $`A`$ and $`0`$ elsewhere, and let $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to R`$ also denote the reduction map. For a function $`\Phi`$ on residue matrices, denote by $`L_\Phi`$ its lift to finite adelic matrices. By the definition of the [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$, after identifying a matrix with the vector of its entries on $`n'\times n`$, this lift is

```math
L_\Phi(X)=
\begin{cases}
\Phi\bigl(\mathrm{red}_{\mathfrak m}(e_A X)\bigr), & e_A X\text{ has all entries in }\widehat{\mathcal O}_E,\\
0, & \text{otherwise},
\end{cases}
```

where reduction is entrywise. Write $`\mathcal N_A(L)`$ for the [naming map](../definitions/grh_name.md) applied to $`L`$ in these coordinates, $`I_H(v)`$ for the complex-linear [integrated Heisenberg operator](../definitions/grh_integrated.md) at $`v`$, and $`\varphi^\circ_H`$ for the adelic [vacuum vector](../definitions/grh_vac_elem.md) of $`H`$. The definition of the modulus datum gives $`v\otimes\Phi\otimes\varphi^\circ=I_H(v)\mathcal N_A(L_\Phi)\varphi^\circ_H`$.

Write $`\Omega=\omega_{a,b}((1,k),(1,k'))`$ and $`c=a(\det_f(k'))b(\det_f(k))^{-1}`$. Since [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md), $`\Omega I_H(v)=I_H(v)\Omega`$. The modulus condition ensures that $`A`$ is disjoint from its conjugate (no prime ideal divides both $`\mathfrak m`$ and its complex conjugate). Since $`n'\times n`$ is finite and $`\mathfrak m`$ is a nonzero ideal of $`\mathcal O_E`$ coprime to its conjugate with prime-divisor set $`A`$, viewing $`\Psi`$ on $`R^{n'\times n}`$ and applying part 6 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) shows that its lift $`L_\Psi`$ is Schwartz–Bruhat above $`A`$. Since both finite elements belong to their respective integral subgroups, the [equivariance of the name operator under integral finite components](grh_pair_weil_name_of_mem.md) therefore gives

```math
\Omega \mathcal N_A(L_\Psi)\varphi^\circ_H = \mathcal N_A\bigl(X\mapsto L_\Psi(k'^{-1}Xk)\bigr)\,\Omega \varphi^\circ_H.
```

To evaluate $`\Omega\varphi^\circ_H`$, apply the [scalar action of the pair Weil representation on vectors fixed by the finite-place projection](grh_pair_weil_eq_smul_of_proj_on_eq.md) with the set of all finite places. Its projection fixes $`\varphi^\circ_H`$, since [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md). The support conditions hold for both $`k`$ and $`k'`$ because there are no places outside that set, and the integral membership conditions hold by hypothesis. This yields $`\Omega\varphi^\circ_H=c\varphi^\circ_H`$.

It remains to identify the transformed lifted function. For any finite adelic matrix $`X`$, the scalar $`e_A`$ commutes with the matrix factors, so $`e_A(k'^{-1}Xk)=k'^{-1}(e_AX)k`$. Both $`k`$ and $`k'`$ and their inverses have integral entries. Thus $`e_A(k'^{-1}Xk)`$ is integral exactly when $`e_AX`$ is integral. One implication follows by multiplication by $`k'^{-1}`$ and $`k`$, and the reverse follows by multiplication by $`k'`$ and $`k^{-1}`$. In the integral case, the ring homomorphism $`\mathrm{red}_{\mathfrak m}`$ carries matrix products to matrix products, and the reduction on $`K_0`$ is the entrywise reduction homomorphism on the integral groups. Consequently

```math
\mathrm{red}_{\mathfrak m}\bigl(e_A(k'^{-1}Xk)\bigr)=\mathrm{red}_{\mathfrak m}(k')^{-1}\,\mathrm{red}_{\mathfrak m}(e_AX)\,\mathrm{red}_{\mathfrak m}(k).
```

This gives $`L_\Psi(k'^{-1}Xk)=L_{\Psi^*}(X)`$ in the integral case, and both values are zero otherwise. This is the [equivariance of the integral matrix lift under left and right multiplication](grh_lift_integral_fn_mul.md) applied to $`e_AX`$ with integral factors $`k'^{-1}`$ and $`k`$.

Substituting this equality of functions into the name-operator identity and using complex linearity gives

```math
\Omega I_H(v)\mathcal N_A(L_\Psi)\varphi^\circ_H
=I_H(v)\mathcal N_A(L_{\Psi^*})(c \varphi^\circ_H)
=c\,I_H(v)\mathcal N_A(L_{\Psi^*})\varphi^\circ_H.
```

The last expression is $`c\,(v\otimes\Psi^*\otimes\varphi^\circ)`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L67-L72)

```lean
/-- For integral finite k in U(S) and k′ in U(T), ω_{a,b}(k, k′) sends the datum (Ψ mod 𝔪, v) to
a(det k′) b(det k)⁻¹ times the datum (x ↦ Ψ(k′⁻¹xk), v), with k, k′ reduced modulo 𝔪. -/
lemma pairWeil_modDatum_Kf k k' Ψ v : pairWeil S T a b ((1, k.1), 1, k'.1) (modDatum S T 𝔪 Ψ v) =
  (a.1 (detFin s' k'.1) * (b.1 (detFin s k.1))⁻¹).1 • modDatum S T 𝔪 (Ψ <|
  (𝔪.reductionK₀ k')⁻¹.1 * · * (𝔪.reductionK₀ k).1) v := by
  erw [pairWeil_integrated_fin, pairWeil_name_of_mem, pairWeil_eq_smul_of_projOn_eq ⊤] <;> simp
  congr with x; simpa using! liftIntegralFn_mul (M := idem 𝔪.places • _) _ _
    (Kf.map _ (.id _) k) (Kf.map _ (.id _) k'⁻¹)
```
