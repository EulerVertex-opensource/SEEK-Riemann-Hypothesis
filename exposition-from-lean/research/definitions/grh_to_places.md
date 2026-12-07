---
type: definition
title: "Restriction of the finite adelic unitary group to a set of finite places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.617 of the paper"
depends_on: [grh_filling_2, grh_lat_middle, grh_lat_basis, grh_eval_places]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Filling.toPlaces"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "41-42"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum for $`E`$ of shape $`\mathfrak{s}`$ ([Data for the filling theorem over a CM field (Definition A.612)](grh_filling_2.md)), and let $`T`$ be a finite set of finite places of $`E`$ stable under complex conjugation, meaning that $`\bar w\in T`$ for every $`w\in T`$, where $`\bar w`$ denotes the image of $`w`$ under complex conjugation on $`E`$.

Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`R_T=\prod_{w\in T}E_w`$ for the product of the completions at $`T`$. Both $`A`$ and $`R_T`$ are commutative rings with involution given componentwise by $`(a^\star)_w=c_{\bar w,w}(a_{\bar w})`$, where $`c_{\bar w,w}:E_{\bar w}\to E_w`$ is the continuous field isomorphism induced by complex conjugation on $`E`$; on $`R_T`$ this formula is well defined because $`\bar w\in T`$ whenever $`w\in T`$. The filling datum $`S`$ supplies a prime natural number $`N`$ and a unit $`\bar\pi\in A^\times`$, the conjugate generator of $`S`$, satisfying $`\bar\pi\bar\pi^\star=N\cdot 1_A`$ in $`A`$, so both $`\bar\pi^\star`$ and $`N_A:=N\cdot 1_A`$ are units in $`A`$.

For $`R=A`$ or $`R_T`$, write $`N_R=N\cdot 1_R`$ for the image of $`N`$ under the canonical unital ring homomorphism $`\mathbb Z\to R`$, and let $`M_R=T^{\mathrm{lat}}_{S,R}`$ be the lattice-basis middle Gram matrix of $`S`$ over $`R`$ ([Gram matrix of the middle summand in the lattice basis (Definition A.615)](grh_lat_middle.md)). It is the square matrix over $`R`$ indexed by $`\kappa\sqcup\{z\}`$ that equals the identity away from the distinguished pair $`(k_0,z)`$, whose $`2\times 2`$ block is

```math
\begin{pmatrix}0&-1_R\\-1_R&-N_R\end{pmatrix},
```

with all cross terms between $`\{k_0,z\}`$ and $`\kappa\setminus\{k_0\}`$ equal to $`0`$. Equivalently, in block form with respect to $`\kappa\sqcup\{z\}`$,

```math
M_R=\begin{pmatrix}D&c\\c^{\mathsf T}&-N_R\end{pmatrix},
```

where $`D`$ is diagonal with $`D_{k_0k_0}=0`$ and $`D_{ii}=1_R`$ for all $`i\in\kappa\setminus\{k_0\}`$, and $`c`$ is the column vector with $`c_{k_0}=-1_R`$ and $`c_i=0`$ for all $`i\in\kappa\setminus\{k_0\}`$. In the lattice basis of [The lattice basis matrix of a filling (Definition A.644)](grh_lat_basis.md) on $`A^\kappa\oplus Az`$ with standard basis $`(e_i)_{i\in\kappa}`$ of $`A^\kappa`$, the $`k_0`$-th column is $`v=(\bar\pi^\star)^{-1}e_{k_0}+(\bar\pi\bar\pi^\star)^{-1}z=(\bar\pi^\star)^{-1}e_{k_0}+N_A^{-1}z`$, each $`i\in\kappa\setminus\{k_0\}`$ represents $`e_i`$, and the extra index represents $`z`$. For the diagonal Hermitian form $`G_A=\mathrm{diag}(1_A,\dots,1_A,-N_A)`$, the identities $`\bar\pi\bar\pi^\star=N_A`$ and $`N_A^\star=N_A`$ give

```math
v^\dagger G_A v=N_A^{-1}-N_A^{-1}=0,\qquad
v^\dagger G_A z=z^\dagger G_A v=-N_A^{-1}N_A=-1_A.
```

Thus the Gram matrix in this basis is $`M_A`$. For either ring $`R`$, the displayed block formula defines $`M_R`$ directly. On the full finite index set $`I=\{0,\ldots,\rho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\}`$, where $`\{0,\ldots,\rho-1\}=\{j\in\mathbb N:j<\rho\}`$ (empty when $`\rho=0`$), the split Gram matrix is

```math
J_R=\begin{pmatrix}0&0&I_\rho\\0&M_R&0\\I_\rho&0&0\end{pmatrix},
```

where $`I_\rho`$ is the $`\rho\times\rho`$ identity matrix over $`R`$ and each $`0`$ denotes a zero block of the corresponding shape.

Write $`U_R(J_R)=\{g\in\mathrm{GL}_I(R):g^\dagger J_R g=J_R\}`$, where $`g^\dagger`$ is the transpose with the ring involution applied to each entry. The restriction map is the group homomorphism

```math
\bigl(\cdot\bigr)_{S,T}:U_A(J_A)\longrightarrow U_{R_T}(J_{R_T}),\qquad
\bigl(\bigl(\cdot\bigr)_{S,T}(g)_{ij}\bigr)_w=(g_{ij})_w
\quad(i,j\in I,\ w\in T).
```

This map is given by applying the adelic evaluation homomorphism $`f_T:A\to R_T`$, $`f_T(a)=(a_w)_{w\in T}`$, of [Evaluation of finite adeles at a finite set of places (Definition A.175)](grh_eval_places.md) to each matrix entry. Since $`f_T`$ is a unital ring homomorphism and $`I`$ is finite, applying $`f_T`$ entrywise preserves matrix products and the identity matrix, hence restricts to a group homomorphism $`\mathrm{GL}_I(A)\to\mathrm{GL}_I(R_T)`$ sending $`g^{-1}`$ to $`f_T(g)^{-1}`$. For every $`a\in A`$ and $`w\in T`$, both $`w`$ and $`\bar w`$ lie in $`T`$, so

```math
\bigl(f_T(a^\star)\bigr)_w=(a^\star)_w=c_{\bar w,w}(a_{\bar w})=c_{\bar w,w}\bigl(f_T(a)_{\bar w}\bigr)=\bigl(f_T(a)^\star\bigr)_w;
```

thus $`f_T(a^\star)=f_T(a)^\star`$ for all $`a\in A`$, and consequently $`f_T(g^\dagger)=f_T(g)^\dagger`$ entrywise for every matrix $`g`$ over $`A`$. Moreover, because $`f_T`$ is a unital ring homomorphism, $`f_T(0)=0`$, $`f_T(1_A)=1_{R_T}`$, $`f_T(-1_A)=-1_{R_T}`$, and $`f_T(-N_A)=-N_{R_T}`$. By the block formulas for $`M_R`$ and $`J_R`$, every entry of $`M_R`$ and $`J_R`$ is one of $`0`$, $`1_R`$, $`-1_R`$, or $`-N_R`$, so applying $`f_T`$ entrywise sends $`M_A`$ to $`M_{R_T}`$ and the $`\rho\times\rho`$ identity over $`A`$ to that over $`R_T`$. Hence $`f_T(J_A)=J_{R_T}`$, which is also [Entrywise change of rings for the split lattice Gram matrix (Lemma A.616)](../assets/grh_map_split_gram_lat_middle.md). For any $`g\in U_A(J_A)`$, applying $`f_T`$ entrywise to $`g^\dagger J_Ag=J_A`$ therefore yields

```math
f_T(g)^\dagger J_{R_T}f_T(g)=f_T(g^\dagger)f_T(J_A)f_T(g)=f_T(g^\dagger J_Ag)=f_T(J_A)=J_{R_T},
```

so $`f_T(g)\in U_{R_T}(J_{R_T})`$, and the restriction to $`U_A(J_A)`$ is a well-defined group homomorphism. The empty set $`T=\emptyset`$ is allowed: it is vacuously stable under complex conjugation, $`R_\emptyset`$ is the zero ring (empty product), $`U_{R_\emptyset}(J_{R_\emptyset})`$ is the trivial group, and $`\bigl(\cdot\bigr)_{S,\emptyset}`$ is the unique homomorphism to it.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L41-L42)

```lean
noncomputable def toPlaces :=
  U.map (evalPlaces T) (star_evalPlaces T · |>.symm) (S.map_splitGram_latMiddle _)
```
