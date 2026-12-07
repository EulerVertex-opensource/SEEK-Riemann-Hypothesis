---
type: lemma
title: "Construction of a Bessel unipotent at principal level with a frame-fixing criterion"
status: draft
source:
  kind: note
depends_on: [grh_class_coord_eq_from_blocks, grh_mem_bessel_u, grh_principal_level_eq_unitary_level, grh_is_unimodular_lat_middle, grh_g_idele_mem, grh_coe_term_position, grh_class_coord_conj_split_gram, grh_exists_i_c0]
uses_definitions: [grh_bessel_index, grh_e_star, grh_class_coord, grh_class_unip, grh_rat_gram, grh_bessel_frame, grh_class_unip0, grh_filling_g, grh_stably_unram, grh_u_of, grh_term_position, grh_fi_level, grh_g_idele, grh_split_gram, grh_lat_middle, grh_rat_to_fin, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_mem_classUnip"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "227-250"
  statement_hash: "f4d99c3b4d59"
  proof_hash: "6d2d4e0ca13d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is finite, and $`k_0\in\kappa`$. Fix filling data $`S`$ for $`E`$ and $`\mathfrak s`$ and a class $`c\in \mathcal C_S`$. Write $`I_\rho=\{0,\ldots,\rho-1\}`$ and $`B=I_\rho\sqcup(\kappa\sqcup\{z\})\sqcup I_\rho`$, with standard basis vectors $`e_a`$ and $`e_a^\ast`$ in the first and last blocks, respectively. Let $`J=J_S`$ be the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis, which pairs the two outer blocks by identity matrices and has middle block $`\mathrm{diag}(I_\kappa,-N)`$, with $`N`$ the prime of $`S`$. Let $`f_a`$ for $`a\in\{0,\ldots,\rho\}`$ be the indices of the frame $`(e_0,\ldots,e_{\rho-1},z)`$. Write $`C=B_c^{-1}`$ for the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$, let $`g=g_0g_1`$ be the [product of the level primes](../definitions/grh_filling_g.md), and denote entrywise passage to the finite adeles by a tilde. The notation $`M^\dagger`$ means conjugate transpose for the CM involution, and $`\widehat{\mathcal O}_E`$ denotes the ring of integral finite adeles.

Let $`m`$ be a finite index set and let $`p:m\to I_\rho`$. Take $`u,x\in\mathrm{Mat}_{B\times m}(E)`$ and $`s\in\mathrm{Mat}_{m\times m}(E)`$. Assume that $`u_{e_a^\ast,b}=0`$ for every $`a\in I_\rho`$ and $`b,b'\in m`$ with $`a\le p(b')`$, that $`s^\dagger=-s`$, that $`C\widetilde u`$ and $`\widetilde s`$ have entries in $`\widehat{\mathcal O}_E`$, and that the $`b`$th column of $`x`$ is $`e_{p(b)}`$ for every $`b\in m`$.

Then there is a $`\gamma\in \mathsf U_c(g)`$ such that, if $`(u^\dagger J)_{b,f_a}=0`$ for every $`b\in m`$ and every $`a\in\{0,\ldots,\rho\}`$, then $`\gamma\in \mathsf U^0_c(g)`$. For this same $`\gamma`$ there exists $`\tau\in E`$ such that its underlying matrix is

```math
I+g\bigl[x(u^\dagger J)-(u+x(\tau(u^\dagger Ju)-s))(x^\dagger J)\bigr],
```

where $`g`$ is viewed in $`E`$. Here the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_c(g)`$ consists of the elements in the rational Bessel unipotent subgroup whose finite adelic images in the lattice basis, after conjugation by $`h_c^{-1}`$, lie in the principal congruence subgroup $`K(g)`$; here $`h_c`$ is the image of the chosen representative of $`c`$. Its [frame-fixing subgroup](../definitions/grh_class_unip0.md) $`\mathsf U^0_c(g)`$ consists of the elements that fix every frame vector.

## Proof

By [the existence of elements of conjugate trace](grh_exists_i_c0.md) $`1`$ and norm $`2`$ in a stably unramified CM field, choose $`\omega\in E`$ with $`\omega+\bar\omega=1`$ and $`\omega\bar\omega=2`$. Then $`\omega^2-\omega+2=0`$, so $`\omega`$ is an algebraic integer. Set $`\tau=g\omega`$. Thus $`\tau+\bar\tau=g`$ and the diagonal finite adele of $`\tau`$ is integral by the integrality of the diagonal finite adele of an algebraic integer.

The row of $`x^\dagger J`$ indexed by $`b`$ is the coordinate row that selects $`e_{p(b)}^\ast`$. In particular, $`x^\dagger Ju=0`$ by the assumed vanishing, taking $`b'=b`$ when testing that row against any column of $`u`$. Also $`x^\dagger Jx=0`$, and $`x^\dagger J`$ annihilates every frame vector. Since $`J`$ is Hermitian, $`u^\dagger Jx=0`$ as well. The identity blocks in [the block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md) show that $`C`$ fixes every first-block basis vector, so $`C\widetilde x=\widetilde x`$ is integral.

Put $`Q=u^\dagger Ju`$, $`L=\tau Q-s`$, $`P=xu^\dagger J`$, $`R=xLx^\dagger J`$, and $`A=P-ux^\dagger J-R`$. The relations $`Q^\dagger=Q`$ and $`s^\dagger=-s`$ give $`L+L^\dagger=gQ`$. Write $`D^\#=J^{-1}D^\dagger J`$ for the $`J`$-adjoint of a square matrix. Then $`P^\#=ux^\dagger J`$, $`R^\#=xL^\dagger x^\dagger J`$, and

```math
A+A^\#=-g xQx^\dagger J,\qquad A^\#A=xQx^\dagger J.
```

For the second identity, expand $`(P^\#-P-R^\#)(P-P^\#-R)`$. Every product other than $`PP^\#`$ contains one of the zero factors $`x^\dagger Jx`$, $`x^\dagger Ju`$, or $`u^\dagger Jx`$. The surviving product is $`PP^\#=xQx^\dagger J`$. Since $`g`$ is fixed by conjugation, the matrix $`M=I+gA`$ satisfies

```math
M^\#M=I+g(A+A^\#)+g^2 A^\# A=I.
```

Thus $`M^\dagger JM=J`$. The invertibility of $`J`$ gives the [element](../definitions/grh_u_of.md) of $`U(J)=G_S(E)`$ with matrix $`M`$, which we call $`\gamma`$.

To check the [entrywise criterion for membership in the Bessel unipotent subgroup](grh_mem_bessel_u.md), assign [levels](../definitions/grh_fi_level.md) $`a`$, $`\rho`$, and $`2\rho-a`$ to the first-block index $`a`$, the middle indices, and the last-block index $`a`$, respectively. In the term $`xu^\dagger J`$, a contribution from column $`b`$ of $`x`$ has row $`e_{p(b)}`$. The columns at levels at most $`p(b)`$ are precisely the first-block columns $`e_a`$ with $`a\le p(b)`$. Their coefficients for this contribution are $`\overline{u_{e_a^\ast,b}}`$, which vanish. In $`ux^\dagger J`$, a contribution from column $`b`$ of $`u`$ has column index $`e_{p(b)}^\ast`$. The rows at levels at least $`2\rho-p(b)`$ are precisely the last-block rows $`e_a^\ast`$ with $`a\le p(b)`$, where the coefficients again vanish. The term $`xLx^\dagger J`$ is supported in first-block rows and last-block columns, so every such row level is strictly smaller than its column level. It follows that $`M`$ agrees with the identity at every entry whose row level is at least its column level.

For the principal level, let $`J_{\mathrm{lat}}=J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T=T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$, the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md), and write $`g_f`$ for the underlying finite adele of the [finite idele](../definitions/grh_g_idele.md) $`g`$. [The pullback of the lattice Gram matrix by the class coordinate matrix](grh_class_coord_conj_split_gram.md) gives $`\widetilde J=C^\dagger J_{\mathrm{lat}}C`$. By [the formula for the finite adelic matrix of a term position](grh_coe_term_position.md), the matrix $`M_c`$ of the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c,\gamma)`$ is $`C\widetilde M C^{-1}`$. Set $`X=C\widetilde x`$ and $`V=C\widetilde u`$. Substituting the coordinate identity into the expression for $`M_c`$ gives

```math
g_f^{-1}(M_c-I)=\bigl[X V^\dagger-(V+X(\widetilde\tau V^\dagger J_{\mathrm{lat}}V-\widetilde s))X^\dagger\bigr]J_{\mathrm{lat}}.
```

Indeed, $`\widetilde u^\dagger\widetilde J C^{-1}=V^\dagger J_{\mathrm{lat}}`$, the same identity for $`x`$ gives $`X^\dagger J_{\mathrm{lat}}`$, and $`\widetilde Q=V^\dagger J_{\mathrm{lat}}V`$. Both $`X`$ and $`V`$ are integral, and their conjugate transposes are integral because $`\widehat{\mathcal O}_E`$ is stable under conjugation. The split lattice Gram matrix is unimodular over $`\widehat{\mathcal O}_E`$ by [the unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md) and the unimodularity of a split Gram matrix with unimodular middle block, so it too has integral entries. Together with the integrality of $`\widetilde\tau`$ and $`\widetilde s`$, this proves that the displayed quotient is entrywise integral. Write $`O=\widehat{\mathcal O}_E`$ and $`D=g_f^{-1}(M_c-I)`$. Since $`D`$ is integral and $`g_f`$ [lies](grh_g_idele_mem.md) in $`O`$, $`M_c=I+g_fD`$ has entries in $`O`$. The term position preserves $`J_{\mathrm{lat}}`$, so $`M_c^{-1}=J_{\mathrm{lat}}^{-1}M_c^\dagger J_{\mathrm{lat}}`$. Unimodularity gives integral entries for both $`J_{\mathrm{lat}}^{-1}`$ and $`J_{\mathrm{lat}}`$, and conjugation preserves $`O`$, so $`M_c^\dagger`$ and hence $`M_c^{-1}`$ are integral. Thus $`M_c\in\mathrm{GL}_B(O)`$. Together with the integrality of $`D`$, this gives $`M_c\in K(g)`$ by [the equality of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md). Since $`\mathrm{pos}_S(c,c,\gamma)=h_c^{-1}\gamma_fh_c`$, with $`\gamma_f`$ the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`\gamma`$, this and the Bessel unipotent condition give $`\gamma\in \mathsf U_c(g)`$.

Finally, if $`u^\dagger J`$ vanishes on the frame, then both $`u^\dagger J`$ and $`x^\dagger J`$ annihilate every frame vector. The formula for $`A`$ then shows that $`M`$ fixes each of those vectors, giving $`\gamma\in \mathsf U^0_c(g)`$. The chosen $`\tau=g\omega`$ supplies the required matrix formula for this same $`\gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L227-L250)

```lean
/-- Let x have columns e_{p(b)}, let u have columns in h_cΛ₀ orthogonal to all e_a with a ≤ max
p, and s be integral skew-hermitian. Then 1 + g(x u*J − (u + x(τ u*Ju − s)) x*J) lies in
𝖴_c(g) for some τ ∈ E, and fixes the frame if u is orthogonal to it. -/
lemma exists_mem_classUnip c {m} [Fintype m] (p : m → _) (u : Matrix 𝔰.BesselIndex m E) s {x}
    (h₀ : ∀ a b b', a ≤ p b' → u (eStar a) b = 0) (h : sᴴ = -s) (hu :
  IsIntMatrix (Ô E) (S.classCoord c * finAdeleMat u)) (hs : IsIntMatrix (Ô E) (finAdeleMat s)) (e :
  inclMatrix E (.inl <| p · : _ → 𝔰.BesselIndex) = x) : ∃ γ ∈ S.classUnip c, ((∀ b a,
  (uᴴ * S.ratGram) b (𝔰.besselFrame a) = 0) → γ ∈ S.classUnip₀ c) ∧ ∃ τ : E, γ.1.1 = 1 + (S.g :
  E) • (x * (uᴴ * S.ratGram) - (u + x * (τ • (uᴴ * S.ratGram * u) - s)) * (xᴴ * S.ratGram)) := by
  have ⟨_, τ, _, _, hτ, _⟩ := ‹StablyUnram E›.exists_i_c₀
  have ⟨y, X, w⟩ : (xᴴ * S.ratGram * u, xᴴ * S.ratGram * x) = 0 ∧ IsIntMatrix (Ô E) (S.classCoord
    c * finAdeleMat x) ∧ ∀ b a, (xᴴ * S.ratGram) b (𝔰.besselFrame a) = 0 := by simp [← e, ← ext_iff,
    splitGram, forall_fin_succ', IsIntMatrix, ↓classCoord_eq_fromBlocks, ite_mem]; tauto
  refine ⟨U.of IsHermUnit.isUnit _ ?_, ?k, fun n ↦
    ⟨?k, ?k.1, fun _ ↦ forall_mem_range.2 (by simp [*])⟩, S.g * τ, rfl⟩
  simp [h, ← coe_star_ringOfIntegers, eq_sub_of_add_eq' hτ, by
    simpa using fun v ↦ congr(([v, uᴴ], $y.1 * v, $y.2 * v, $y.1ᴴ * v))]
  module
  refine ⟨mem_besselU.2 ?_, S.principalLevel_eq_unitaryLevel.ge
    (S.isUnimodular_latMiddle.splitGram.mem_unitaryLevel (x := termPosition ..) S.gIdele_mem ?_)⟩
  simp [↓U.val_of_coe, ← e, splitGram, FI.level]
  grind [Finset.sum_eq_zero, star_zero]
  convert ((X.mul hu.isInt_conjTranspose).sub ((hu.add (X.mul (((hu.isInt_conjTranspose.mul
    (S.isUnimodular_latMiddle.splitGram.isIntMatrix.mul hu)).smul (coe_mem_Ô (S.g * τ :))).sub
    hs))).mul X.isInt_conjTranspose)).mul S.isUnimodular_latMiddle.splitGram.isIntMatrix
  simp [↓inv_smul_eq_iff, coe_termPosition, Matrix.map_add, Matrix.map_sub, gIdele, Units.smul_def,
    ← classCoord_conj_splitGram c]
```
