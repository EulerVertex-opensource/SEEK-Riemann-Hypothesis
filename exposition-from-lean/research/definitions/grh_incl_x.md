---
type: definition
title: "Inclusion of the definite factor of a graded unitary space"
status: draft
source:
  kind: note
  location: "Appendix A, item A.282 of the paper"
depends_on: [grh_cm_type_2, grh_space_2, grh_grading_2]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Grading.inclX"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "60-61"
---

## Statement

The homomorphism associated with a grading acts on its definite summand and fixes every string vector, then expresses this action in the coordinates of the ambient unitary group.

Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md). Thus $`E`$ is a CM number field together with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$ in the set $`V_E^\infty`$ of infinite places of $`E`$, and we write $`\overline{\,\cdot\,}`$ for its CM conjugation. Write

```math
\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}
```

for the adele ring of $`E`$, endowed with the involution acting by complex conjugation on each infinite coordinate $`\mathbb C`$ and by the involution induced from CM conjugation on the finite adeles $`\mathbb A_{E,f}`$. Let $`\iota_{\mathbb A_E/E}\colon E\to\mathbb A_E`$ be the diagonal embedding, given by $`a\mapsto\bigl((\Phi_w(a))_{w\in V_E^\infty},\,a\bigr)`$, where the second component is the canonical map into $`\mathbb A_{E,f}`$; for any matrix $`M`$ over $`E`$, write $`M_{\mathbb A}`$ for the matrix over $`\mathbb A_E`$ obtained by applying this ring homomorphism entrywise. For any finite index set $`T`$, commutative ring $`R`$ with involution, and matrix $`H\in M_T(R)`$, let $`A^*`$ denote the conjugate transpose of $`A\in M_T(R)`$ and define the unitary group

```math
U_R(H)=\{A\in\mathrm{GL}_T(R):A^*HA=H\}.
```

For a finite set $`T`$ and a sign function $`\sigma\colon T\to\mathbb Z^\times=\{\pm 1\}`$, define the standard adelic form $`J_{\sigma,\mathbb A_E}\in M_T(\mathbb A_E)`$ to be the diagonal matrix whose $`(i,i)`$-entry is $`\bigl((\sigma(i))_{w\in V_E^\infty},\,1_{\mathbb A_{E,f}}\bigr)`$ for each $`i\in T`$—that is, $`\mathrm{diag}(\sigma)\in M_T(\mathbb C)`$ at every infinite place $`w\in V_E^\infty`$ and the identity matrix $`I_T`$ at the finite adeles. In particular, for the constant sign function $`1_T\colon T\to\mathbb Z^\times`$ taking the value $`1`$ on all of $`T`$, every diagonal entry is $`\bigl((1)_{w\in V_E^\infty},\,1_{\mathbb A_{E,f}}\bigr)=1_{\mathbb A_E}`$, so $`J_{1_T,\mathbb A_E}=I_T`$. Define the adelic unitary group

```math
G(E,\sigma)=\left(\prod_{w\in V_E^\infty}U_{\mathbb C}(\mathrm{diag}(\sigma))\right)\times U_{\mathbb A_{E,f}}(I_T),
```

with componentwise multiplication. Let

```math
T_\sigma\colon G(E,\sigma)\xrightarrow{\;\sim\;} U_{\mathbb A_E}(J_{\sigma,\mathbb A_E})
```

be the product-to-adelic unitary isomorphism: it sends $`g=\bigl((g_w)_{w\in V_E^\infty},\,g_f\bigr)\in G(E,\sigma)`$ to the invertible matrix in $`\mathrm{GL}_T(\mathbb A_E)`$ assembled entrywise with $`(i,j)`$-entry $`\bigl(((g_w)_{ij})_{w\in V_E^\infty},\,(g_f)_{ij}\bigr)`$ (which lies in $`U_{\mathbb A_E}(J_{\sigma,\mathbb A_E})`$ because the unitary condition holds at each infinite place and at the finite adeles), and its inverse $`T_\sigma^{-1}`$ sends $`A\in U_{\mathbb A_E}(J_{\sigma,\mathbb A_E})`$ to $`\bigl((A_w)_{w\in V_E^\infty},\,A_f\bigr)`$, obtained by applying the infinite coordinate projections $`\mathbb A_E\to\mathbb C`$ and the finite projection $`\mathbb A_E\to\mathbb A_{E,f}`$ entrywise.

Now let $`X`$ and $`\iota`$ be finite sets, let $`s\in\mathbb N`$, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and let $`N\in E`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) over $`E`$ with index set $`\iota`$ and sign vector $`\varepsilon`$, consisting of a matrix $`J=J_V\in M_\iota(E)`$ and an invertible matrix $`x=x_V\in\mathrm{GL}_\iota(\mathbb A_E)`$ satisfying

```math
x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A_E}.
```

Associated to $`V`$ is the change-to-rational-coordinates isomorphism

```math
\Phi_V\colon G(E,\varepsilon)\xrightarrow{\;\sim\;} U_{\mathbb A_E}(J_{\mathbb A}),\qquad \Phi_V(h)=x\,T_\varepsilon(h)\,x^{-1},
```

whose inverse is $`\Phi_V^{-1}(A)=T_\varepsilon^{-1}(x^{-1}Ax)`$ for $`A\in U_{\mathbb A_E}(J_{\mathbb A})`$ (indeed, $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A_E}`$ yields $`(x^{-1}Ax)^*J_{\varepsilon,\mathbb A_E}(x^{-1}Ax)=x^*A^*(x^*)^{-1}(x^*J_{\mathbb A}x)x^{-1}Ax=x^*A^*J_{\mathbb A}Ax=x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A_E}`$, so $`x^{-1}Ax\in U_{\mathbb A_E}(J_{\varepsilon,\mathbb A_E})`$).

Let $`Y=(e,c)`$ be a [grading by an identity block and a string](grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. Thus $`e=e_Y\colon X\sqcup\{0,\ldots,s-1\}\xrightarrow{\sim}\iota`$ is a bijection, the scalars $`N,c\in E`$ satisfy $`N\ne0`$, $`\overline N=N`$, $`c\ne0`$, and $`\overline c=c`$, and $`J`$ satisfies the Gram identity

```math
J=e_*\!\begin{pmatrix}I_X&0\\0&B_N\end{pmatrix},\qquad
(B_N)_{ab}=\begin{cases}
-N,&a=b^{\mathrm{rev}}\text{ and }a=b,\\
1,&a=b^{\mathrm{rev}}\text{ and }a\ne b,\\
0,&a\ne b^{\mathrm{rev}},
\end{cases}
```

for $`a,b\in\{0,\ldots,s-1\}`$, where $`b^{\mathrm{rev}}=s-1-b`$. For $`s=0`$, the string index set $`\{0,\ldots,s-1\}`$ is empty and the block $`B_N`$ is the empty $`0\times 0`$ matrix. Here, for any matrix $`M`$ indexed by $`X\sqcup\{0,\ldots,s-1\}`$, the relabelled matrix $`e_*M`$ indexed by $`\iota`$ has entries $`(e_*M)_{ij}=M_{e^{-1}(i),e^{-1}(j)}`$ for $`i,j\in\iota`$. Applying the diagonal ring homomorphism $`\iota_{\mathbb A_E/E}\colon E\to\mathbb A_E`$ entrywise to the Gram identity gives

```math
J_{\mathbb A}=e_*\!\begin{pmatrix}I_X&0\\0&(B_N)_{\mathbb A}\end{pmatrix},
```

since the ring homomorphism sends $`0\mapsto 0`$ and $`1\mapsto 1`$ and commutes with relabelling and block formation.

Write $`I_s`$ for the identity matrix indexed by $`\{0,\ldots,s-1\}`$ over $`\mathbb A_E`$ (empty when $`s=0`$), which satisfies $`I_s^*(B_N)_{\mathbb A}I_s=(B_N)_{\mathbb A}`$ and hence is the identity element of $`U_{\mathbb A_E}((B_N)_{\mathbb A})`$. The inclusion of the definite factor associated with $`Y`$ is the monoid homomorphism

```math
i_Y^{\mathrm{ad}}\colon G(E,1_X)\longrightarrow G(E,\varepsilon),\qquad
i_Y^{\mathrm{ad}}(g)=\Phi_V^{-1}\!\left(e_*\!\begin{pmatrix}T_{1_X}(g)&0\\0&I_s\end{pmatrix}\right)=T_\varepsilon^{-1}\!\left(x^{-1}\,e_*\!\begin{pmatrix}T_{1_X}(g)&0\\0&I_s\end{pmatrix}x\right).
```

Explicitly, $`i_Y^{\mathrm{ad}}`$ is the composition of four monoid homomorphisms:

1. $`g\mapsto(T_{1_X}(g),I_s)\colon G(E,1_X)\to U_{\mathbb A_E}(I_X)\times U_{\mathbb A_E}((B_N)_{\mathbb A})`$, pairing $`T_{1_X}`$ (using $`J_{1_X,\mathbb A_E}=I_X`$) with the trivial homomorphism into $`U_{\mathbb A_E}((B_N)_{\mathbb A})`$;
2. the block-diagonal homomorphism $`U_{\mathbb A_E}(I_X)\times U_{\mathbb A_E}((B_N)_{\mathbb A})\to U_{\mathbb A_E}\!\begin{pmatrix}I_X&0\\0&(B_N)_{\mathbb A}\end{pmatrix}`$ sending $`(A,B)`$ to $`\begin{pmatrix}A&0\\0&B\end{pmatrix}`$, which is well defined and multiplicative because $`\begin{pmatrix}A&0\\0&B\end{pmatrix}`$ has inverse $`\begin{pmatrix}A^{-1}&0\\0&B^{-1}\end{pmatrix}`$, block-diagonal multiplication is componentwise, and

   $`\displaystyle \begin{pmatrix}A&0\\0&B\end{pmatrix}^*\!\begin{pmatrix}I_X&0\\0&(B_N)_{\mathbb A}\end{pmatrix}\!\begin{pmatrix}A&0\\0&B\end{pmatrix} =\begin{pmatrix}A^*I_XA&0\\0&B^*(B_N)_{\mathbb A}B\end{pmatrix} =\begin{pmatrix}I_X&0\\0&(B_N)_{\mathbb A}\end{pmatrix};`$
3. the reindexing isomorphism $`e_*\colon U_{\mathbb A_E}\!\begin{pmatrix}I_X&0\\0&(B_N)_{\mathbb A}\end{pmatrix}\xrightarrow{\sim} U_{\mathbb A_E}(J_{\mathbb A})`$, applicable since $`J_{\mathbb A}=e_*\!\begin{pmatrix}I_X&0\\0&(B_N)_{\mathbb A}\end{pmatrix}`$;
4. the inverse change-to-rational-coordinates isomorphism $`\Phi_V^{-1}\colon U_{\mathbb A_E}(J_{\mathbb A})\xrightarrow{\sim} G(E,\varepsilon)`$.

Here unitary elements inside matrix expressions denote their underlying invertible matrices. Since each factor in the composition is a monoid homomorphism (and the last two are multiplicative isomorphisms), $`i_Y^{\mathrm{ad}}`$ is well defined and preserves identity and multiplication. The chosen scalar $`c`$ is part of the grading data but does not enter this map.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L60-L61)

```lean
def inclX := ((U.reindex Y.indexEquiv (by erw [Y.2, ← submatrix_map]; aesop)).trans
  V.toRatCoords.symm).toMonoidHom.comp ((U.sum rfl).comp (G.toUnitary (s := 1).toMonoidHom.prod 1))
```
