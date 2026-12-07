---
type: lemma
title: "Lattice stabilizer criterion for the finite adelic unitary embedding"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_lat_middle, grh_forall_incl_h_fin_sub_one_iff, grh_is_int_matrix_middle_base_change_mul, grh_is_int_matrix_scale_at_sub_one, grh_mem_kf]
uses_definitions: [grh_incl_h_fin, grh_congruence_gl, grh_shape_2, grh_filling_2, grh_split_gram, grh_lat_middle, grh_middle_base_change, grh_lat_stabilizer]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.inclHFin_mem_latStabilizer"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "57-65"
  statement_hash: "ed00655a2698"
  proof_hash: "72d3b77208e1"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ of shape $`\mathfrak s`$ over $`E`$, with level $`N`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles, $`R=\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place, and $`p=\bar\pi\in A^\times`$ for the conjugate generator of the split prime of $`S`$, identified with its underlying adele when it occurs in a matrix or in $`pR`$.

Let $`J=J_{T^{\mathrm{lat}}_{S,A}}`$ be the lattice-basis Gram matrix of $`S`$, the [split Gram matrix](../definitions/grh_split_gram.md) whose middle block is the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,A}`$, indexed by $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Its outer blocks give the $`\varrho`$ hyperbolic pairs. Its middle block has diagonal entries $`1`$ at $`i\in\kappa\setminus\{k_0\}`$, entry $`-N`$ at $`(z,z)`$, entries $`-1`$ at $`(k_0,z)`$ and $`(z,k_0)`$, and zeros elsewhere. Let $`K^{\mathrm{lat}}=U(J)\cap\mathrm{GL}_B(R)`$ be the lattice stabilizer, and let $`\iota_S`$ be the [finite adelic inclusion of the unitary group](../definitions/grh_incl_h_fin.md) of $`X_0`$ in the lattice basis, the homomorphism that acts on the standard summand $`X_0`$, fixes the hyperbolic basis vectors and $`z`$, and expresses the resulting operator in the lattice basis of $`S`$. For every $`k\in U(I_\kappa)=\{g\in\mathrm{GL}_\kappa(A):g^\dagger g=I_\kappa\}`$, where $`\dagger`$ denotes conjugate transpose, one has
```math
\iota_S(k)\in K^{\mathrm{lat}}
\quad\Longleftrightarrow\quad
k\in\mathrm{GL}_\kappa(R)\ \text{and}\ \forall j\in\kappa,\ (k-I_\kappa)_{k_0j}\in pR.
```
Here $`\mathrm{GL}`$ over $`R`$ means that both the matrix and its inverse have entries in $`R`$. The submodule $`pR=\{pr:r\in R\}`$ is the $`R`$-span of $`p`$ in $`A`$. The congruence is imposed on the single row indexed by $`k_0`$.

## Proof

Call a matrix integral if all its entries lie in $`R`$. Set $`Q=\iota_S(k)`$, and write $`\bar a`$ for the CM involution on $`A`$. Since the [middle lattice Gram matrix is unimodular](grh_is_unimodular_lat_middle.md), so is the split Gram matrix $`J`$, and hence $`J`$ and $`J^{-1}`$ are integral. Since $`Q^\dagger JQ=J`$, we have $`Q^{-1}=J^{-1}Q^\dagger J`$. The involution preserves $`R`$, so integrality of $`Q`$ implies integrality of $`Q^\dagger`$ and hence of $`Q^{-1}`$. Thus $`Q\in K^{\mathrm{lat}}`$ exactly when $`Q-I_B`$ is integral, because adding or subtracting $`I_B`$ preserves integrality.

Let $`\mathrm{diag}_{k_0}(a)`$ be the diagonal matrix indexed by $`\kappa`$ with entry $`a`$ at $`k_0`$ and entry $`1`$ at every other index. Let $`C=B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$ be the [middle base-change matrix](../definitions/grh_middle_base_change.md), with top block $`\mathrm{diag}_{k_0}(\bar p)`$ and bottom row $`(-p^{-1}\delta_{k_0j})_{j\in\kappa}`$. Put $`L=(k-I_\kappa)\mathrm{diag}_{k_0}(\overline{p^{-1}})`$. Applying the [entrywise criterion for the finite adelic lattice embedding](grh_forall_incl_h_fin_sub_one_iff.md) to the predicate of membership in $`R`$, which contains $`0`$, gives that $`Q-I_B`$ is integral exactly when $`CL`$ is integral. The two blocks of this product are
```math
CL=\begin{pmatrix} \mathrm{diag}_{k_0}(\bar p)L \\ -p^{-1}L_{k_0,\bullet}\end{pmatrix}.
```

Suppose $`Q\in K^{\mathrm{lat}}`$. The top block of $`CL`$ gives integrality of every row of $`L`$ indexed by $`i\ne k_0`$. The bottom row gives $`L_{k_0j}\in pR`$ for every $`j`$. Since $`p\in R`$ by the defining requirements of the filling datum, this row is also integral. The involution preserves $`R`$, so $`\mathrm{diag}_{k_0}(\bar p)`$ is integral. As $`\mathrm{diag}_{k_0}(\bar p)`$ is inverse to $`\mathrm{diag}_{k_0}(\overline{p^{-1}})`$, we have $`k-I_\kappa=L\mathrm{diag}_{k_0}(\bar p)`$. This product is integral, and each entry of its $`k_0`$-row is an entry of $`L_{k_0,\bullet}`$ multiplied by a diagonal entry of $`\mathrm{diag}_{k_0}(\bar p)`$ in $`R`$. Hence that row lies in $`pR`$. Adding $`I_\kappa`$ shows that $`k`$ is integral, and $`k^{-1}=k^\dagger`$ is integral as well. This proves the required congruence-group membership.

Conversely, suppose $`k\in\mathrm{GL}_\kappa(R)`$ and $`(k-I_\kappa)_{k_0j}\in pR`$ for every $`j\in\kappa`$. This says exactly that $`k\in\Gamma_e(pR)`$, the [row congruence subgroup](../definitions/grh_congruence_gl.md) for the span of $`p`$ and the row map $`e`$ from a singleton to $`k_0`$. For every finite place $`w`$, the defining requirements of the filling datum give either $`v_w(p_w)=1`$, or $`q_w=N`$ and $`v_{\bar w}(p_{\bar w})=1`$, where $`\bar w`$ is the conjugate place. In the second case we only need the valuation equality. These are the valuation hypotheses of [integrality of a unitary matrix difference after row and column scaling](grh_is_int_matrix_scale_at_sub_one.md), which therefore gives integrality of $`\mathrm{diag}_{k_0}(p^{-1})L`$. Its $`k_0`$-row is $`p^{-1}L_{k_0,\bullet}`$, so the bottom row of $`CL`$ is integral. Multiplying $`\mathrm{diag}_{k_0}(p^{-1})L`$ by the integral matrix $`\mathrm{diag}_{k_0}(p)`$ shows that $`L`$ is integral. Since $`\mathrm{diag}_{k_0}(\bar p)`$ is integral, the top block of $`CL`$ is integral too. The equivalence above now gives integrality of $`Q-I_B`$ and hence $`Q\in K^{\mathrm{lat}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L57-L65)

```lean
lemma inclHFin_mem_latStabilizer : S.inclHFin k ∈ S.latStabilizer ↔ ↑k ∈ congruenceGL
  (Ô E ∙ ↑S.piBar) fun () ↦ 𝔰.k₀ := .trans ⟨(·.isIntMatrix.sub .one), by simp_all [latStabilizer,
  ← unitaryLevel_one, S.isUnimodular_latMiddle.splitGram.mem_unitaryLevel, -IsIntMatrix]⟩
  ((S.forall_inclHFin_sub_one_iff _ (by simp)).trans ⟨fun h ↦
  (S.isIntMatrix_middleBaseChange_mul.2.1 (by
    simpa +contextual [Matrix.mul_assoc, ← star_mul, -Matrix.diagonal, -IsIntMatrix] using
      IsIntMatrix.mul h (N := scaleAt (star S.piBar.1) 𝔰.k₀) (by simp [piBar_mem, star_mem_Ô]))).imp
  (mem_Kf.2 <| by simpa using ·.add .one) (by simp),
  S.isIntMatrix_middleBaseChange_mul.1 ∘ isIntMatrix_scaleAt_sub_one _ _ (by grind [N_split])⟩)
```
