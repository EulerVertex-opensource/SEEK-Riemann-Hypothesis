---
type: lemma
title: "Action of the positive-definite unitary factor on Fock letters"
status: draft
source:
  kind: note
depends_on: [grh_real_pair_weil_poly_vector]
uses_definitions: [grh_g_inf_2, grh_real_pair_weil, grh_fock_letters, grh_row_subst, grh_cm_type_2, grh_poly_vector, grh_pair_fock, grh_neg_count, grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "realPairWeil_fockLetters"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "97-101"
  statement_hash: "7b7a5c23f813"
  proof_hash: "df39b4ff1d7c"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding for each infinite place, and let $`r`$ and $`n`$ be finite sets. Write $`\Phi=V^{\infty}(E)`$. For every sign function $`s:r\to\mathbb Z^\times=\{1,-1\}`$, every function $`o:r\to\mathbb N`$, every $`\gamma':\Phi\to\mathbb Z`$, every $`y\in G_\infty(E,1)=\prod_{\tau\in\Phi}U(n)`$ (with $`U(n)`$ the unitary group of the identity form on $`\mathbb C^n`$), every $`c\in\mathbb Z^\times`$, and every polynomial

```math
F\in\mathbb C[T_{\tau,i,k}:\tau\in\Phi,\ i\in n,\ k\in\mathbb N],
```

the following identity holds. Put $`q=\#\{a\in r:s(a)=-1\}`$ and let $`Y_\tau`$ denote the underlying complex matrix of $`y(\tau)`$. Define the polynomial substitution $`L_{s,o,c}`$ by

```math
T_{\tau,i,k}\longmapsto
\sum_{\substack{a\in r\\s(a)=c,\ o(a)=k}}X_{\tau,i,a},
```

and define $`R_Z`$ by

```math
T_{\tau,i,k}\longmapsto\sum_{j\in n}Z_\tau(i,j)T_{\tau,j,k},
\qquad
Z_\tau=\begin{cases}Y_\tau^{\mathsf T},&c=1,\\Y_\tau^{-1},&c=-1. \end{cases}
```

Writing $`v(P)`$ for the polynomial vector associated with $`P`$ in the complex Fock space $`\mathcal F_{s,1}`$ attached to the infinite places of $`E`$, we have

```math
{\omega^{\infty,\mathrm{pair}}}_{\gamma\equiv q,\,\gamma'}(1,y)\,v\bigl(L_{s,o,c}(F)\bigr)
=
v\bigl(L_{s,o,c}(R_ZF)\bigr).
```

Here the inverse is the matrix underlying the group inverse of $`y(\tau)`$, and the transpose is the ordinary transpose. No injectivity or ordering condition on $`o`$ is imposed.

## Proof

Let $`s'\colon n\to\{1,-1\}`$ be the constant function $`1`$ and let $`\gamma\colon\Phi\to\mathbb Z`$ be the constant function $`q`$. The diagonal sign matrices are $`D_s=\mathrm{diag}(s)`$ and $`D_{s'}=I_n`$. Take $`x=1`$ in $`G_\infty(E,s)`$, so its matrix at each place is $`I_r`$, which preserves $`D_s`$. The matrices $`Y_\tau`$ belong to $`U(D_{s'})=U(n)`$. The required commutation identities are

```math
I_rD_s=D_sI_r,\qquad Y_\tau D_{s'}=D_{s'}Y_\tau.
```

Set $`K=\Phi\times(n\times r)`$ and write

```math
\mathcal P_T=\mathbb C[T_{\tau,i,k}:\tau\in\Phi,\ i\in n,\ k\in\mathbb N],
\qquad
\mathcal P_X=\mathbb C[X_{\tau,i,a}:(\tau,(i,a))\in K].
```

The Fock letters substitution ([Definition A.125](../definitions/grh_fock_letters.md)) gives the $`\mathbb C`$-algebra homomorphism $`L_{s,o,c}\colon\mathcal P_T\to\mathcal P_X`$ with the generator values in the statement. Row substitution ([Definition A.33](../definitions/grh_row_subst.md)) for the family $`Z=(Z_\tau)_{\tau\in\Phi}`$ gives the $`\mathbb C`$-algebra endomorphism $`R_Z`$ of $`\mathcal P_T`$. In particular, $`P=L_{s,o,c}(F)`$ belongs to $`\mathcal P_X`$.

In $`\mathcal F_{s,1}`$ the sign at coordinate $`(\tau,i,a)`$ is $`s'(i)s(a)=s(a)`$ by the definition of the [Fock space for the pair at all infinite places](../definitions/grh_pair_fock.md). By [Definition A.237](../definitions/grh_poly_vector.md), the vector $`v(P)`$ is the vector $`v_P`$ in the lemma [Archimedean Weil action of a block-diagonal unitary pair on polynomial vectors](grh_real_pair_weil_poly_vector.md), since both are given by $`z\mapsto P(\zeta(z))\exp(-\|z\|^2/2)`$, where $`\zeta`$ conjugates exactly the positive-sign coordinates. The action $`\omega^{\infty,\mathrm{pair}}_{\gamma,\gamma'}`$ in the statement is $`R_{\gamma,\gamma'}`$ of [Definition A.255](../definitions/grh_real_pair_weil.md), denoted by $`\omega^\infty_{\gamma,\gamma'}`$ in the action lemma.

Apply the action lemma with $`W=\Phi`$, $`I=r`$, $`I'=n`$, first factor $`x=1`$, and the second factor $`y`$ from the statement. At each place, the positive-sign principal minor of $`Y_\tau`$ ([Definition A.64](../definitions/grh_principal_minor.md)) is $`\det Y_\tau\ne0`$ and its exponent is $`q-\#\{a\in r:s(a)=-1\}=0`$. The negative-sign principal minor of $`Y_\tau`$ is the empty determinant and equals $`1`$. Both sign principal minors of $`I_r`$ equal $`1`$. Thus the scalar factor equals $`1`$.

The entries of $`I_r=I_r^{-1}`$ collapse the sum over the first group's index in the action formula. The resulting $`\mathbb C`$-algebra endomorphism $`A`$ of $`\mathcal P_X`$ has generator values

```math
A(X_{\tau,i,a})=
\begin{cases}
\displaystyle\sum_{j\in n}Y_\tau(j,i)X_{\tau,j,a},&s(a)=1,\\
\displaystyle\sum_{j\in n}Y_\tau^{-1}(i,j)X_{\tau,j,a},&s(a)=-1.
\end{cases}
```

Consequently the left side of the claimed identity equals $`v(A(L_{s,o,c}(F)))`$.

The maps $`A\circ L_{s,o,c}`$ and $`L_{s,o,c}\circ R_Z`$ are $`\mathbb C`$-algebra homomorphisms, so it suffices to compare them on a generator $`T_{\tau,i,k}`$. Put $`S_{c,k}=\{a\in r:s(a)=c,\ o(a)=k\}`$. For $`a\in S_{c,k}`$, the coefficient of $`X_{\tau,j,a}`$ in $`A(X_{\tau,i,a})`$ is $`Z_\tau(i,j)`$ by the definition of $`Z_\tau`$. Hence

```math
\begin{aligned}
A(L_{s,o,c}(T_{\tau,i,k}))
&=\sum_{a\in S_{c,k}}\sum_{j\in n}Z_\tau(i,j)X_{\tau,j,a}\\
&=\sum_{j\in n}Z_\tau(i,j)\sum_{a\in S_{c,k}}X_{\tau,j,a}\\
&=L_{s,o,c}(R_Z(T_{\tau,i,k})).
\end{aligned}
```

The finite sums may be interchanged, including when either index set is empty. Equality on the generators gives equality on every $`F`$. Applying $`v`$ and using the action formula proves the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L97-L101)

```lean
lemma realPairWeil_fockLetters (s : r → _) ord γ' (y : GInf E 1) c F :
    realPairWeil (n' := n) (s := s) (fun _ ↦ negCount s) γ' (1, y) (fockLetters s ord c F) =
  fockLetters s ord c (rowSubst (fun τ ↦ ite (c = 1) (y τ).1.1ᵀ (y τ)⁻¹.1.1) F) := by
  simp [realPairWeil_polyVector, fockLetters, rowSubst, MvPolynomial.bind₁_bind₁, smul_sum]
  congr!; convert sum_comm; aesop
```
