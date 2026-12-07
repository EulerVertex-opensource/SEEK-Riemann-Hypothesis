---
type: lemma
title: "An Eichler transformation with prescribed entries in the first isotropic rows"
status: draft
source:
  kind: note
depends_on: [grh_exists_mem_class_unip, grh_is_unimodular_lat_middle, grh_class_coord_conj_split_gram, grh_map_split_gram_rat_middle]
uses_definitions: [grh_is_free_entry, grh_filling_class_basis, grh_class_unip, grh_e_star, grh_filling_g, grh_rat_gram, grh_class_coord, grh_lat_middle, grh_fin_adele_mat, grh_is_herm_unit]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_eichler_classUnip"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "252-263"
  statement_hash: "3987ac4bb634"
  proof_hash: "f2246a0b0c8c"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be filling data over $`E`$ of shape $`\mathfrak s`$. Write $`F=\{b\in\mathbb N:b<\varrho\}`$ and $`I=F\sqcup(\kappa\sqcup\{z\})\sqcup F`$, with indices $`e_b`$ and $`e_b^*`$ in the first and last blocks, respectively. Let $`A=\mathbb A_{E,f}`$ be the finite adele ring, $`\widehat{\mathcal O}_E`$ its subring of adeles integral at every finite place, and $`\iota:E\to A`$ the diagonal embedding, also applied entrywise to rows and matrices.

Fix $`c\in \mathcal C_S`$, a double coset in $`\Gamma\backslash G_f/K_c`$, where $`G_f`$ is the finite adelic unitary group of the identity form on the $`\kappa`$-indexed space, $`\Gamma`$ is the image of its rational unitary group, and $`K_c`$ is the column level of $`S`$. Let $`B_c`$ be the [class basis matrix](../definitions/grh_filling_class_basis.md), the finite adelic lattice basis matrix multiplied on the left by the image of the chosen representative of $`c`$, acting on the $`\kappa`$-block and fixing the other basis vectors. Set $`g=g_0g_1`$, the [product of the level primes](../definitions/grh_filling_g.md). Write $`\mathsf U_c(g)`$ for the [class unipotent group](../definitions/grh_class_unip.md), the subgroup of rational Bessel unipotents whose finite adelic images in lattice coordinates lie in $`h_cK(g)h_c^{-1}`$, where $`h_c`$ is the representative's image in lattice coordinates and $`K(g)`$ is the principal congruence subgroup.

Fix $`a\in F`$ and a row $`l\in E^I`$. Assume that $`l_j=0`$ outside the middle block and the indices $`e_d,e_d^*`$ with $`a< d`$. Assume also that every entry of $`\iota(l)B_c`$ lies in $`\widehat{\mathcal O}_E`$. For every $`s\in\mathcal O_E`$ with $`\overline{s}=-s`$, there exists $`\gamma\in \mathsf U_c(g)`$ such that for all $`b\in F`$ and $`j\in I`$ with $`j\ne e_a^*`$ or $`l=0`$, the rational matrix of $`\gamma`$ satisfies

```math
\gamma_{e_b,j}=\delta_{e_b,j}+g\,\delta_{b,a}\bigl(l_j+\delta_{j,e_a^*}s\bigr).
```

Here $`\delta`$ is the Kronecker delta, and $`g`$ and $`s`$ are viewed in $`E`$.

## Proof

Let $`J=J_S`$ be the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis and write $`\dagger`$ for conjugate transpose. The first and last blocks of $`J`$ pair by identity matrices, and its middle block is $`\mathrm{diag}(1_\kappa,-N)`$, with $`N`$ the prime of $`S`$. The middle block is a Hermitian unit, and so is $`J`$. Set $`u=(lJ^{-1})^\dagger`$, a column over $`E`$, so that $`u^\dagger J=l`$.

For every $`d\le a`$ in $`F`$, the $`e_d`$-column of $`J`$ is the coordinate column at $`e_d^*`$. Thus $`l_{e_d}=\overline{u_{e_d^*}}`$. The support hypothesis gives $`l_{e_d}=0`$, hence $`u_{e_d^*}=0`$. These are precisely the vanishing conditions on $`u`$ in [the construction of a Bessel unipotent at principal level](grh_exists_mem_class_unip.md) when its column index set is a singleton and its map to $`F`$ takes the value $`a`$.

Let $`C=B_c^{-1}`$ be the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$ and let $`L`$ be the split Gram matrix of the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,A}`$. By [the pullback of the lattice Gram matrix by the class coordinate matrix](grh_class_coord_conj_split_gram.md) and [the preservation of the split Gram matrix by entrywise ring maps](grh_map_split_gram_rat_middle.md), we have $`C^\dagger LC=\iota(J)`$. The embedding commutes with conjugate transpose by the compatibility of the entrywise embedding with conjugate transpose. Therefore

```math
\iota(l)B_c=\iota(u)^\dagger C^\dagger LCB_c=(C\iota(u))^\dagger L.
```

By [the unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md) and the unimodularity of the split Gram matrix with a unimodular middle block, $`L`$ is Hermitian and unimodular over $`\widehat{\mathcal O}_E`$. Taking conjugate transposes and multiplying by $`L^{-1}`$ gives

```math
C\iota(u)=L^{-1}\bigl(\iota(l)B_c\bigr)^\dagger.
```

The first factor on the right is entrywise integral since $`L`$ is unimodular. The second is entrywise integral by the hypothesis on $`l`$ and stability of $`\widehat{\mathcal O}_E`$ under conjugation. Since each entry of a matrix product is a finite sum of products, the closure of integral matrices under products gives the required integrality of $`C\iota(u)`$.

Fix $`s`$ as in the statement and let $`x`$ be the coordinate column at $`e_a`$. Apply the construction of a Bessel unipotent at principal level with a singleton column index set, its sole index mapped to $`a`$ by a map $`p`$, the column $`u`$, the scalar matrix $`[s]`$, and the inclusion matrix $`x`$. The vanishing and integrality conditions on $`u`$ were established above. The matrix $`[s]`$ is skew-Hermitian over $`E`$ by the compatibility of conjugation with the inclusion of the ring of integers, and its adelic image is integral by the integrality of the diagonal finite adele of an algebraic integer. By definition, the [inclusion matrix](../definitions/grh_incl_matrix.md) of the composition of $`p`$ with the first-block inclusion $`b\mapsto e_b`$ is exactly $`x`$. The lemma yields $`\gamma\in \mathsf U_c(g)`$ and $`\tau\in E`$ with matrix

```math
\gamma=1+g\bigl(xl-(u+x(\tau lu-s))x^\dagger J\bigr),
```

where $`lu`$ is the scalar row-column product. The row $`x^\dagger J`$ has its sole nonzero entry, a $`1`$, at $`e_a^*`$. For $`j\ne e_a^*`$, the term ending in $`x^\dagger J`$ vanishes in column $`j`$, while $`(xl)_{e_b,j}=\delta_{b,a}l_j`$. This gives the required entry for every such $`j`$. If $`j=e_a^*`$ and $`l=0`$, the construction gives $`u=0`$, so the formula reduces to $`\gamma=1+gs\,xx^\dagger J`$. Its $`(e_b,e_a^*)`$ entry is $`\delta_{e_b,e_a^*}+g\delta_{b,a}s`$, which is the prescribed value when $`l=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L252-L263)

```lean
lemma exists_eichler_classUnip c a {l} (h : ∀ j, ¬IsFreeEntry (a, j) → l j = 0) (k :
  algebraMap .. ∘ l ᵥ* (classBasis c).1 ∈ intVectors (Ô E) _) (s : skewAdjoint (𝓞 E)) : ∃ γ :
  S.classUnip c, ∀ b j, j ≠ eStar a ∨ l = 0 → γ.1.1 (.inl
  b) j = ite (.inl b = j) 1 0 + S.g * ite (b = a) (l j + ite (j = eStar a) s.1.val 0) 0 := by
  obtain ⟨u, rfl⟩ := S.ratGram.vecMul_surjective_iff_isUnit.2 IsHermUnit.isUnit l
  have ⟨_, h, _, _, e⟩ := exists_mem_classUnip c ![a] (of ![u])ᴴ !![s.1] (by aesop)
    (Matrix.ext (by simp [← coe_star_ringOfIntegers]))
    (S.isUnimodular_latMiddle.splitGram.isUnit_det_and_isIntMatrix_inv.rec fun _
    i ↦ by simpa [← classCoord_conj_splitGram c, *, -cons_mul] using
    (IsIntMatrix.mul (M := finAdeleMat (of ![u] * S.ratGram) * (classBasis c).1) (fun 0 ↦
    k) i).isInt_conjTranspose) (fun 0 0 ↦ coe_mem_Ô _) rfl
  use ⟨_, h⟩, by simp [e, splitGram, vecMul_eq_sum]; clear * -; aesop
```
