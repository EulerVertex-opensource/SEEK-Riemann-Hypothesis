---
type: lemma
title: "Locally constant right partners give Schwartz–Bruhat matching pairs"
status: draft
source:
  kind: note
depends_on: [grh_local_section_of_primitive, grh_exists_first_cols_eq_mul, grh_is_partner_right_mul, grh_gap_hermite, grh_std_col_datum_mem_schwartz_bruhat, grh_is_primitive_matrix_of_std_col_datum_ne_zero]
uses_definitions: [grh_semilocal_field, grh_is_partner, grh_matching_pairs, grh_is_valuation_pair, grh_local_section, grh_std_col_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPartner.mem_matchingPairs"
  module: "New.Exchange.PartnersMatch"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/PartnersMatch.lean"
  lines: "14-26"
  statement_hash: "e9b886010755"
  proof_hash: "2c732fa2b959"
---

## Statement

Let $`A,B,N`$ be finite index sets, and let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md). Thus $`F`$ is a commutative topological ring with a locally compact Polish topology and an additive Haar measure on its Borel sets. The structure specifies a compact open subring $`\mathcal O`$ of volume one and a topologically nilpotent unit $`\varpi\in F^\times`$ lying in $`\mathcal O`$, such that $`\mathcal O\subseteq F`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md). Fix a complex-valued multiplicative character $`\chi`$ on $`F`$, a bijection $`e:B\sqcup A\to N`$, and functions $`\Phi:\mathrm{Mat}_{A,N}(F)\to\mathbb C`$ and $`\Psi:\mathrm{Mat}_{N,B}(F)\to\mathbb C`$.

Assume $`\chi`$ is tame. The tameness data consist of a finite commutative ring $`R`$, a surjective ring homomorphism $`\pi:\mathcal O\to R`$ with kernel $`\varpi\mathcal O`$, and a multiplicative character $`\eta`$ on $`R`$. For each nonzero $`r\in R`$ there is a $`c\in R`$ such that $`\eta(1+cr)`$ is neither zero nor one. For each $`x\in\mathcal O`$, $`\eta(\pi(x))=\chi(x)^{-1}`$ if $`x\in\mathcal O^\times`$, and $`\eta(\pi(x))=0`$ otherwise.

For $`k\in\mathrm{GL}_N(F)`$, let $`X_k`$ be the rows of $`k^{-1}`$ indexed by the $`A`$ block of $`e`$, and let $`Y_k`$ be the columns of $`k`$ indexed by the $`B`$ block. Assume $`\Phi(x)=0`$ off the set of $`X_k`$ with $`k\in\mathrm{GL}_N(\mathcal O)`$, and $`\Psi(y)=0`$ off the set of $`Y_k`$ with $`k\in\mathrm{GL}_N(\mathcal O)`$. Assume also that for every $`k\in\mathrm{GL}_N(\mathcal O)`$,

```math
\Phi(X_k)=\chi(\det k)\Psi(Y_k).
```

Together, these three assumptions say that $`\Phi`$ and $`\Psi`$ are [partners](../definitions/grh_is_partner.md) for $`(\mathcal O,e,\chi)`$. If $`\Psi`$ is locally constant, then $`(\Phi,\Psi)\in\mathcal M_{\chi,e}`$, the [space of matching Schwartz–Bruhat pairs](../definitions/grh_matching_pairs.md). Explicitly, both functions are locally constant and compactly supported. The nonzero locus of $`\Phi`$ lies among matrices whose transposes have left inverses over $`F`$, and the nonzero locus of $`\Psi`$ lies among matrices having left inverses over $`F`$. In addition, for every $`k\in\mathrm{GL}_N(F)`$,

```math
\mathsf L_{\chi,X_k^{\mathsf T}}(z\mapsto\Phi(z^{\mathsf T}))
=\chi(\det k)\,\mathsf L_{\chi,Y_k}(\Psi).
```

Here $`\mathsf L_{\chi,Z}`$ is the [local section](../definitions/grh_local_section.md). For a matrix $`Z`$ over $`F`$ with column index set $`I`$, let $`f`$ be a complex-valued function on matrices over $`F`$ with the same row and column index sets as $`Z`$. The value $`\mathsf L_{\chi,Z}(f)`$ is obtained by applying the linear functional $`\ell`$ chosen with the common coset representatives for primitive matrix products for that matrix shape to the function $`v\mapsto\chi(\det v)f(Zv)`$ on $`\mathrm{GL}_I(F)`$.

## Proof

Call a matrix primitive if its entries and the entries of some left inverse lie in $`\mathcal O`$. Write $`K=\mathrm{GL}_N(\mathcal O)`$ and set $`\widetilde\Phi(z)=\Phi(z^{\mathsf T})`$. For either block $`I=B`$ or $`I=A`$, let $`\iota:I\hookrightarrow N`$ be its inclusion under $`e`$. The columns $`U_\iota`$ of any $`U\in K`$ are primitive, since the corresponding rows $`(U^{-1})^\iota`$ form an integral left inverse. Conversely, let $`y`$ be primitive and choose an integral $`L`$ with $`Ly=I_I`$. The inclusion $`\mathcal O\subseteq F`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md), so [Hermite normal form](grh_gap_hermite.md) for $`\iota`$ with zero weight gives $`U\in K`$ and a square $`D`$ such that $`y=U_\iota D`$ and $`D=(U^{-1})^\iota y`$. Thus $`D`$ is integral and $`(LU_\iota)D=I_I`$. Taking determinants shows that $`\det D`$ is a unit of $`\mathcal O`$, so the adjugate formula gives $`D\in\mathrm{GL}_I(\mathcal O)`$. By the [change of selected blocks](grh_exists_first_cols_eq_mul.md), applied to $`U`$ with $`I`$ first, $`D`$ on that block and the identity on the complementary block, there is a $`V\in K`$ with $`V_\iota=U_\iota D=y`$. For $`I=B`$ this gives exactly the matrices $`Y_i`$. For $`I=A`$, the $`A`$ columns of $`V`$ are $`X_i^{\mathsf T}`$ for $`i=(V^{-1})^{\mathsf T}`$. Inverse transpose is an involution of $`K`$, so the primitive $`N\times A`$ matrices are exactly the $`X_i^{\mathsf T}`$ with $`i\in K`$. Denote this latter set by $`P`$. The assumed vanishing conditions therefore put the nonzero loci of $`\Psi`$ and $`\widetilde\Phi`$ in their respective primitive loci.

To prove local constancy of $`\widetilde\Phi`$, let $`d=\chi^{-1}\mathbf 1_{\mathcal O^\times}`$ be the reciprocal of $`\chi`$ on integral units, so $`d(t)=\chi(t)^{-1}`$ for $`t\in\mathcal O^\times`$ and $`d(t)=0`$ elsewhere. On $`K`$ define $`H(i)=\Psi(Y_i)/d(\det i)`$. For $`i\in K`$, $`\det i`$ is a unit in $`\mathcal O`$, and $`\chi(\det i)`$ is nonzero because a multiplicative character maps units to units. Thus the denominator is nonzero, and the partner identity gives $`H(i)=\widetilde\Phi(X_i^{\mathsf T})`$. The first-column projection and determinant are continuous. On $`\mathcal O`$, $`d=\eta\circ\pi`$, so $`d`$ is constant on cosets of $`\varpi\mathcal O`$. This ideal is open in $`F`$ since multiplication by $`\varpi`$ is a homeomorphism and $`\mathcal O`$ is open. Hence $`d`$ is locally constant at every integral determinant, and local constancy of $`\Psi`$ gives local constancy of $`H`$.

For each $`s\in\mathbb C`$, the subset of $`K`$ where $`H\ne s`$ is closed in $`K`$. It is compact as a closed subset of $`K`$. Indeed, in matrix and inverse coordinates, $`K`$ identifies with the closed subset of $`\mathrm{Mat}_N(\mathcal O)^2`$ cut out by $`UV=VU=I_N`$, and the ambient finite product is compact. Its image $`C_s`$ under $`i\mapsto X_i^{\mathsf T}`$ is compact and hence closed in the Hausdorff matrix space. The image map is continuous since it takes the inverse in the general linear group and then selects and transposes matrix entries. Every point of $`P`$ has a preimage in $`K`$, and the value of $`H`$ on every preimage is the value of $`\widetilde\Phi`$ at that point. Therefore, for $`s\ne0`$, the fiber of $`\widetilde\Phi`$ at $`s`$ is $`P\setminus C_s`$. For $`s=0`$ the fiber is the complement of $`C_0`$ in the full matrix space, because $`\widetilde\Phi`$ vanishes outside $`P`$. The set $`P`$ is closed as the continuous image of $`K`$ in a Hausdorff space. To see that it is open, take $`z\in P`$ and choose an integral $`S`$ with $`Sz=I_A`$. The [standard column datum](../definitions/grh_std_col_datum.md) for $`S`$ takes value $`d(1)=1`$ at $`z`$. Since $`S`$ is integral and $`\chi`$ is tame, the datum is [locally constant](grh_std_col_datum_mem_schwartz_bruhat.md). Its nonzero locus is therefore an open neighborhood of $`z`$, and [primitivity from a nonzero standard column datum](grh_is_primitive_matrix_of_std_col_datum_ne_zero.md) puts this neighborhood inside $`P`$. Thus all the fibers are open and $`\widetilde\Phi`$ is locally constant. The nonzero loci of $`\widetilde\Phi`$ and $`\Psi`$ consist of primitive matrices. Their closures are compact because they lie in the respective compact spaces of integral matrices, and each primitive matrix has a left inverse over $`F`$. This gives both Schwartz–Bruhat memberships on the left-invertible loci. Transposition is a homeomorphism, so it gives the claimed membership for $`\Phi`$.

Fix an arbitrary $`k\in\mathrm{GL}_N(F)`$. Let $`k_A`$ be the $`A`$ columns of $`k`$. Since $`X_k k_A=I_A`$, the matrix $`k_A^{\mathsf T}`$ is a left inverse of $`X_k^{\mathsf T}`$. The first $`B`$-block rows of $`k^{-1}`$ give a left inverse for $`Y_k`$, since the selected rows of the inverse are a left inverse of the selected columns. Apply the [evaluation of the local section on functions supported on primitive matrices](grh_local_section_of_primitive.md) to the two matrices. It gives $`g\in\mathrm{GL}_A(F)`$ and $`u\in\mathrm{GL}_B(F)`$ such that $`X_k^{\mathsf T}g`$ and $`Y_ku`$ are primitive and

```math
\begin{aligned}
\mathsf L_{\chi,X_k^{\mathsf T}}(\widetilde\Phi)
  &=\chi(\det g)\,\Phi(g^{\mathsf T}X_k),\\
\mathsf L_{\chi,Y_k}(\Psi)
  &=\chi(\det u)\,\Psi(Y_ku).
\end{aligned}
```

Set $`j=k\,\mathrm{diag}(u,(g^{\mathsf T})^{-1})`$, where the diagonal blocks use the splitting $`e`$. Taking the first columns of $`j`$ and the last rows of $`j^{-1}`$ gives $`Y_j=Y_ku`$ and $`X_j=g^{\mathsf T}X_k`$. Multiplicativity of the determinant and invariance under transposition give $`\det j\,\det g=\det k\,\det u`$.

Since $`X_j^{\mathsf T}`$ is primitive, the transpose and first-column criteria used above give an $`i\in K`$ with $`X_i=X_j`$. Let $`C`$ be the $`B\times B`$ block of $`i^{-1}j`$ in the coordinates specified by $`e`$. From $`X_i=X_j`$ and $`X_jj`$ equal to the $`A`$-block row selector, the bottom block row of $`i^{-1}j`$ is $`(0,I_A)`$. Hence $`Y_j=Y_iC`$, and the block triangular determinant formula gives $`\det j=\det i\det C`$. Both $`Y_i`$ and $`Y_j`$ are primitive, so left multiplication by a primitive matrix preserves and reflects primitivity, applied to $`Y_iC`$, shows that $`C`$ is primitive. Since $`C`$ is square, a square matrix is primitive exactly when it is integral with unit determinant, which gives integral entries and determinant a unit of $`\mathcal O`$. The adjugate formula then gives an inverse over $`\mathcal O`$, so $`C\in\mathrm{GL}_B(\mathcal O)`$.

Apply the [right multiplication law for the second partner function](grh_is_partner_right_mul.md) to $`Y_i`$ and $`C`$ to obtain $`\Psi(Y_j)\chi(\det C)=\Psi(Y_i)`$. The partner identity at $`i`$ now yields

```math
\begin{aligned}
\Phi(X_j)
 &=\Phi(X_i)\\
 &=\chi(\det i)\Psi(Y_i)\\
 &=\chi(\det i)\chi(\det C)\Psi(Y_j)\\
 &=\chi(\det j)\Psi(Y_j).
\end{aligned}
```

Substituting this identity into the left local-section value gives $`\chi(\det g)\chi(\det j)\Psi(Y_j)`$. Since $`\det j\,\det g=\det k\,\det u`$ and $`Y_j=Y_ku`$, this is $`\chi(\det k)\chi(\det u)\Psi(Y_ku)`$, which equals $`\chi(\det k)\mathsf L_{\chi,Y_k}(\Psi)`$. The equality holds for every $`k`$, so the pair lies in the kernel defining $`\mathcal M_{\chi,e}`$. Together with the two Schwartz–Bruhat memberships, this proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/PartnersMatch.lean#L14-L26)

```lean
/-- For tame χ, partners Φ, Ψ (`IsPartner`) with Ψ locally constant form a pair in
`matchingPairs`. -/
lemma IsPartner.mem_matchingPairs {a b n} [Fintype a] [Fintype b] [Fintype n] {F} [SemilocalField F] {χ e Φ Ψ} (hχ : TameLocalChar χ)
    (h : @IsPartner F a b n _ _ O e χ Φ Ψ) (hΨ : IsLocallyConstant Ψ) : (Φ, Ψ) ∈ matchingPairs χ e := by
  refine' ⟨⟨.transpose_mem_schwartzBruhat (schwartzBruhat.of_support_primitive (fun s ↦ (Set.ext _).subst (((IsLocallyConstant.zero s).union
    (hχ.isClopen_primitive _ e).2).sdiff (((isCompact_intGL isCompact_O).diff ((hΨ.comp_continuous (f := firstCols e)
    (by fun_prop)).div (hχ.isLocallyConstant_invOnUnits.comp_continuous Units.continuous_val.matrix_det) s)).image_auto
    (Matrix.transpose ∘ invLastRows e)).isClosed)) ?l), schwartzBruhat.of_support_primitive hΨ ?r⟩, funext fun k ↦ match
    localSection_of_primitive _ _ (hasLeftInv_invLastRows_transpose ..), localSection_of_primitive _ _ ⟨_, invFirstRows_mul_firstCols ..⟩ with | ⟨g, a, A⟩, ⟨u, b, B⟩ => (
                                                                           congr($(A _ ?l) - _ * $(B _ ?r)).trans ((exists_firstCols_eq_mul e k ⊤ u _ (transposeGL g) ..).elim fun j p ↦
                                                                           (_ : ∃ i ∈ intGL n O, invLastRows e j = invLastRows e i).elim (b.mul_iff (x := invFirstRows e j * firstCols e ·) |>.elim _)))⟩
  repeat simp_all [← mul_assoc, ← map_mul, mem_intGL (O := ⊤)] <;> grind [invOnUnits,
    isPrimitiveMatrix_iff_isIntegralUnit_det, Matrix.transpose_submatrix, Matrix.transpose_mul,
    Matrix.transpose_transpose, right_mul, det_fromRows_invLastRows, χ.map_one,
    (exists_invLastRows_iff_transpose e).trans (valPair.exists_firstCols_iff _)]
```
