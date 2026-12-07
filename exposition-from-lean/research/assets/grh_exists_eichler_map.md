---
type: lemma
title: "An adelic Eichler transformation lies in the unipotent subgroup of a grading"
status: draft
source:
  kind: note
depends_on: [grh_is_hermitian_j, grh_vec_mul_j_apply, grh_mem_unipotent]
uses_definitions: [grh_grade_of, grh_unipotent, grh_rat_coord_matrix, grh_eichler_map, grh_to_adele_2, grh_to_rat_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.exists_eichlerMap"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "91-97"
  statement_hash: "0cdbb1fbf51a"
  proof_hash: "5de65530732c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`A=\mathbb A_E`$ for its adele ring with the CM involution. Let $`\iota`$ and $`X`$ be finite index sets, $`s\in\mathbb N`$, $`\varepsilon\colon\iota\to\mathbb Z^\times=\{\pm1\}`$, and $`N\in E`$. Let $`V=(J_0,P)`$ be a space with signs $`\varepsilon`$. Thus $`J_0`$ is an $`\iota\times\iota`$ matrix over $`E`$, $`P\in\mathrm{GL}_{\iota}(A)`$, and $`P^*JP`$ is the standard form $`J_{\varepsilon,\mathbb A}`$ with matrix $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity matrix at the finite adeles, where $`J=J_{0,\mathbb A}`$ is the entrywise image of $`J_0`$ under the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\to A`$ and $`*`$ on matrices denotes conjugate transpose.

Fix a grading $`Y`$ of $`V`$ with parameters $`N,X,s`$. It consists of a bijection $`e\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$, the equality of $`J_0`$ with the graded Gram matrix in this indexing, the conditions $`N\ne0`$ and $`\bar N=N`$, and a scalar $`c\in E`$ with $`c\ne0`$ and $`\bar c=c`$. The graded Gram matrix is block diagonal with identity on $`X`$. In the string block its $`(i,j)`$ entry is zero unless $`i+j=s-1`$, and when $`i+j=s-1`$ it is $`-N`$ if $`i=j`$ and $`1`$ otherwise. Write $`w=\mathrm{gr}_Y`$ for the [integer grade](../definitions/grh_grade_of.md), which is $`0`$ on $`X`$ and $`s-1-2i`$ at string index $`i`$, computed in $`\mathbb Z`$.

Let $`x,y\in A^\iota`$ and $`k\in\mathbb Z`$. Assume that $`x_p=0`$ whenever $`w(p)\le\max(0,k)`$ and that $`y_q=0`$ whenever $`w(q)\ne-k`$. Put $`h(v,z)=v^*Jz`$ for column vectors and $`\sigma=\tfrac12h(y,y)`$, with $`\tfrac12\in E`$ embedded diagonally in $`A`$. Let $`G(E,\varepsilon)`$ be the product of the complex unitary groups of $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the unitary group of the identity over the finite adele ring. Write $`M_V(u)`$ for the [rational-coordinate matrix](../definitions/grh_rat_coord_matrix.md) of $`u\in G(E,\varepsilon)`$, obtained by conjugating its adelic matrix by $`P`$. Then there exists $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y\subseteq G(E,\varepsilon)`$ such that
```math
M_V(u)=I+x(y^*J)-(y+\sigma x)(x^*J).
```
Here $`N_Y`$ consists of the elements for which $`M_V(u)-I`$ strictly raises grades, meaning that its $`(b,a)`$ entry vanishes whenever $`w(b)\le w(a)`$. The matrix on the right is the [Eichler map](../definitions/grh_eichler_map.md) $`v\mapsto v+h(y,v)x-h(x,v)(y+\sigma x)`$.

## Proof

By [the Hermitian property of the matrix of a space](grh_is_hermitian_j.md), $`J_0`$ is Hermitian, and since the diagonal embedding commutes with CM conjugation, $`J^*=J`$. Consequently $`\overline{h(v,z)}=h(z,v)`$, by the conjugate symmetry of the form of a Hermitian matrix. Set $`m=\max(0,k)`$. Let $`r`$ be the permutation of $`\iota`$ that fixes the indices of $`X`$ and sends string index $`i`$ to $`s-1-i`$. Then $`w(r(a))=-w(a)`$ for each $`a`$, since the fixed $`X`$ indices have grade zero and reversing the string changes $`s-1-2i`$ to its negative. By the [formula for row-vector multiplication by the graded Gram matrix](grh_vec_mul_j_apply.md), for any column vector $`z`$,
```math
(z^*J)_a=\overline{z_{r(a)}}\,J_{r(a),a}.
```
Thus $`(x^*J)_a`$ can be nonzero only if $`w(a)<-m`$, and $`(y^*J)_a`$ can be nonzero only if $`w(a)=k`$. Every summand $`(x^*J)_a x_a`$ of $`h(x,x)`$ vanishes, since a nonzero product would require both $`w(a)<-m`$ and $`w(a)>m`$, with $`m\ge0`$. Every summand $`(y^*J)_a x_a`$ of $`h(y,x)`$ vanishes as well, since it would require both $`w(a)=k`$ and $`w(a)>m`$, with $`m\ge k`$.

The scalar $`h(y,y)`$ is fixed by the involution. The CM involution fixes $`2\in E`$ and its inverse, and since the diagonal embedding commutes with conjugation, the diagonal image $`\lambda`$ of $`2^{-1}\in E`$ is fixed. Since $`E`$ has characteristic zero and the diagonal embedding is a unital ring homomorphism, $`2\lambda=1`$ in $`A`$. It follows that $`\sigma+\bar\sigma=2\lambda h(y,y)=h(y,y)`$. The fact that the Eichler map belongs to the unitary group now applies over $`A`$ with the Hermitian matrix $`J`$, the two vanishing pairings, and this scalar identity. It gives an element of $`U(J)`$ with matrix $`M=I+x(y^*J)-(y+\sigma x)(x^*J)`$. Taking its inverse image under the group isomorphism $`g\mapsto PgP^{-1}`$ of [change to rational coordinates](../definitions/grh_to_rat_coords.md) gives $`u\in G(E,\varepsilon)`$ with $`M_V(u)=M`$.

It remains to check membership in $`N_Y`$. The $`(b,a)`$ entry of $`x(y^*J)`$ can be nonzero only when $`w(b)>m\ge k=w(a)`$. The corresponding entry of $`y(x^*J)`$ can be nonzero only when $`w(b)=-k\ge-m>w(a)`$. For $`\sigma x(x^*J)`$, a nonzero entry requires $`w(b)>m\ge-m>w(a)`$. Hence all three terms vanish at every $`(b,a)`$ with $`w(b)\le w(a)`$. Since grades are integers, this is exactly the vanishing condition $`w(b)< w(a)+1`$ saying that $`M-I`$ has degree at least $`1`$ for the weights $`(w,w)`$. Applying [the characterization of membership](grh_mem_unipotent.md) in $`N_Y`$ by degree in rational coordinates to $`M_V(u)-I=M-I`$ proves the required membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L91-L97)

```lean
/-- Let the adelic vector x lie in grades > max(0, k) and y in grade −k. Then the Eichler map of
x, y and ½h(y,y) is the matrix in rational coordinates of some u in the unipotent group
`Grading.unipotent`. -/
lemma exists_eichlerMap x y k (h : ∀ p, Y.gradeOf p ≤ 0 ⊔ k → x p = 0 := by grind) (h' : ∀ q,
  Y.gradeOf q ≠ -k → y q = 0 := by grind) : let J := V.J.map (↑); ∃ u ∈ Y.unipotent,
    V.ratCoordMatrix u = eichlerMap J x y
  (toAdele 2⁻¹ * star y ⬝ᵥ J *ᵥ y) := have H := V.isHermitian_J.map _ (star_toAdele · |>.symm)
  by refine ((reindex_equiv V.toRatCoords).2.1.1 (_root_.exists_unitary_eq_eichlerMap
    H ?_ ?_ ?_)).imp fun u f ↦ ⟨?_, f⟩ <;> simp [↓star_mul, ↓star_form H, *,
    dotProduct, ↓dotProduct_mulVec, Y.vecMul_J_apply, vecMulVec] <;> grind [star_zero]
```
