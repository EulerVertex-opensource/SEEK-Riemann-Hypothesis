---
type: lemma
title: "Strong approximation for the Bessel unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_unipotent_below_eq_bessel_u, grh_unipotent_below_induction, grh_eq_one_of_mem_floor_group_inf, grh_exists_eq_heisenberg_elem_of_mem, lib_strong_approximation, grh_unipotent_below_le_bessel_u, grh_heisenberg_elem_mem_floor_unipotent, grh_split_gram_eq_ite_opposite_index]
uses_definitions: [grh_shape_form, grh_heisenberg_elem, grh_eichler_map, grh_trace_one_2, grh_split_gram, grh_floor_unipotent, grh_u_of, grh_af, grh_incl_matrix, grh_is_herm_unit]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselU_dense"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "94-110"
  statement_hash: "7bda9235c672"
  proof_hash: "6ffe6800f78f"
---

## Statement

Let $`E`$ be a CM number field, let $`A=\mathbb A_{E,f}`$ be its ring of finite adeles, and let $`\iota:E\to A`$ be the canonical map. Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and $`I_{\mathrm{Bessel}}=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$, with the two copies of $`\{0,\ldots,\rho-1\}`$ indexing $`e_{j+1}`$ and $`e^*_{j+1}`$, respectively. For an $`M\times M`$ matrix $`S`$, let $`J_S`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on $`I_{\mathrm{Bessel}}`$ with middle block $`S`$ and hyperbolic pairings $`(J_S)_{e_{i+1},e^*_{j+1}}=(J_S)_{e^*_{i+1},e_{j+1}}=\delta_{ij}`$. All other entries outside the middle block are zero.

Let $`U(J_S)`$ be the group of invertible matrices $`g`$ with $`g^*J_Sg=J_S`$, where $`*`$ denotes conjugate transpose on matrices. Let $`\mathsf U(S)`$ be its Bessel unipotent subgroup, consisting of the matrices that are block upper triangular with identity diagonal blocks for the levels $`j`$ on $`e_{j+1}`$, $`\rho`$ on $`M`$, and $`2\rho-j`$ on $`e^*_{j+1}`$, in increasing order of level.

Let $`T`$ be an invertible Hermitian $`M\times M`$ matrix over $`E`$, and let $`T'`$ be an $`M\times M`$ matrix over $`A`$. Suppose $`\iota(J_T)=J_{T'}`$, with $`\iota`$ applied entrywise. Write $`\iota_*:U(J_T)\to U(J_{T'})`$ for the homomorphism that applies $`\iota`$ to each entry. Then

```math
\mathsf U(T')\subseteq\overline{\iota_*(\mathsf U(T))},
```

where the closure is taken in $`U(J_{T'})`$ with its finite adelic topology.

## Proof

Put $`J=J_T`$ and $`J'=J_{T'}`$. The split Gram matrix $`J`$ is invertible and Hermitian since $`T`$ is. The map $`\iota`$ commutes with conjugation, so entrywise application of $`\iota`$ preserves the Hermitian identity. It also carries a matrix inverse to a matrix inverse. Thus $`J'`$ is invertible and Hermitian, and entrywise application of $`\iota`$ gives the homomorphism $`\iota_*`$. Let $`C`$ be the closure in $`U(J')`$ of $`\iota_*(\mathsf U(T))`$. The closure of a subgroup in a topological group is a subgroup, so $`C`$ contains the identity and is closed under multiplication.

For $`S=T`$ or $`T'`$, let $`\mathcal N_{< l}(S)`$ denote the block-unipotent subgroup below floor $`l`$. The floor of $`e_{j+1}`$ and $`e^*_{j+1}`$ is $`j`$, the floor of $`z`$ is $`\rho`$, and the floor of an index in $`\kappa`$ is $`\rho+1`$. The subgroup $`\mathcal N_{< l}(S)`$ uses the same unitriangular conditions as $`\mathsf U(S)`$ after assigning level $`\rho`$ to every index whose floor is at least $`l`$. Let $`H_l(S)`$ be the subgroup fixing all basis vectors of floor less than $`l`$. The [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) at $`l`$ is $`\mathcal N_l(S)=H_l(S)\cap \mathcal N_{< l+1}(S)`$. By [induction on the unipotent subgroups below each floor](grh_unipotent_below_induction.md), to prove $`\mathcal N_{< l}(T')\subseteq C`$ for every $`l`$ it suffices to show that $`1\in C`$ and that $`cy\in C`$ whenever $`c\in \mathcal N_l(T')`$ and $`y\in C`$ at the induction step. Since $`C`$ is a subgroup, it is enough to show $`\mathcal N_l(T')\subseteq C`$ for every $`l`$. If $`\rho\le l`$, [the trivial intersection of the floor subgroup and the block unitriangular subgroup](grh_eq_one_of_mem_floor_group_inf.md) applied to $`H_l(T')\cap \mathcal N_{< l+1}(T')`$ gives $`c=1`$ for every $`c\in \mathcal N_l(T')`$.

Now fix $`l<\rho`$, and let $`a\in\{0,\ldots,\rho-1\}`$ have value $`l`$. Let $`I_a`$ be the set of basis indices of floor at least $`l+1`$. For $`R=E`$ or $`A`$, write $`R^-=\{b\in R:\bar b=-b\}`$ and use the trace-one element $`\tau_E=1/2`$ or $`\tau_A=\iota(1/2)`$, respectively. For $`S`$ over $`R`$ with invertible Hermitian split Gram matrix $`J_S`$, denote by $`\nu_{S,a}:R^{I_a}\times R^-\to U(J_S)`$ the [Heisenberg element map at floor](../definitions/grh_heisenberg_elem.md) $`a`$. Given $`(w,b)`$, extend $`w`$ by zero to a column $`v`$ on $`I_{\mathrm{Bessel}}`$, put $`x=e_{l+1}`$, and set $`u=-v`$ and $`\sigma=\tau_R v^*J_Sv-b`$. By the definitions of the zero-extension matrix, the [Eichler matrix](../definitions/grh_eichler_map.md) $`\mathrm{Eich}_{J_S}(x,u,\sigma)`$, and the [construction of unitary elements from matrices](../definitions/grh_u_of.md), the matrix of $`\nu_{S,a}(w,b)`$ is

```math
1+x(u^*J_S)-(u+\sigma x)(x^*J_S).
```

For $`S=T'`$, every matrix entry of this formula is built from the coordinates of $`w`$ and $`b`$ by finite sums, products, subtraction, and conjugation. These operations are continuous on $`A`$, and $`A^-`$ carries the subspace topology. Thus the matrix-valued formula is continuous. By the closed embedding of the unitary group into the matrix space, the matrix realization of $`U(J')`$ is a closed embedding because $`J'`$ is invertible and $`A`$ is a Hausdorff topological ring with continuous conjugation. Consequently $`\nu_{T',a}`$ is continuous as a map into $`U(J')`$.

The set of parameters

```math
D=\bigl\{(\iota\circ q,\,\iota(r-\bar r)):q\in E^{I_a},\ r\in E\bigr\}
```

is dense in $`A^{I_a}\times A^-`$. Indeed, [the density of a number field in its finite adeles](../library/cassels_global_fields/assets/lib_strong_approximation.md) gives density of $`\iota(E)`$ in $`A`$, so every basic open set in the coordinate product meets the entrywise image of $`E^{I_a}`$. The map $`s:A\to A^-`$ given by $`s(t)=t-\bar t`$ is continuous and surjective. For $`b\in A^-`$, we have $`s(\tau_A b)=(\tau_A+\bar\tau_A)b=b`$. Every nonempty open set in $`A^-`$ therefore has a nonempty open preimage under $`s`$, which meets $`\iota(E)`$. Since $`s(\iota(r))=\iota(r-\bar r)`$, the second coordinates are dense as well. The two coordinates can be chosen independently, giving the claimed product density.

For each $`q\in E^{I_a}`$ and $`r\in E`$, applying $`\iota`$ to the displayed matrix formula gives

```math
\nu_{T',a}(\iota\circ q,\iota(r-\bar r))
=\iota_*\bigl(\nu_{T,a}(q,r-\bar r)\bigr).
```

In fact, $`\iota`$ preserves the zero extension, the standard basis column $`x`$, all finite matrix sums and products, and conjugation. It also sends $`\tau_E`$ to $`\tau_A`$ and $`J`$ to $`J'`$. Thus the matrices agree entrywise, which identifies the two elements of $`U(J')`$. By [the membership of the Heisenberg element in the floor unipotent subgroup](grh_heisenberg_elem_mem_floor_unipotent.md), the rational element on the right belongs to $`\mathcal N_l(T)\subseteq \mathcal N_{< l+1}(T)`$. By [the inclusion of the unipotent subgroup below a floor in the Bessel unipotent subgroup](grh_unipotent_below_le_bessel_u.md) it belongs to $`\mathsf U(T)`$. Hence $`\nu_{T',a}(D)\subseteq C`$. The inverse image of $`C`$ under $`\nu_{T',a}`$ is closed and contains the dense set $`D`$, so every adelic parameter maps into $`C`$. By [the description of floor unipotent elements as Heisenberg elements](grh_exists_eq_heisenberg_elem_of_mem.md), every element of $`\mathcal N_l(T')`$ has this form. This proves the required floor inclusion for $`l<\rho`$.

The induction now gives $`\mathcal N_{<\rho}(T')\subseteq C`$, and [the equality of the floor-defined and Bessel unipotent subgroups](grh_unipotent_below_eq_bessel_u.md) at $`\rho`$ identifies $`\mathcal N_{<\rho}(T')`$ with $`\mathsf U(T')`$. This also covers $`\rho=0`$, when the conclusion follows from the base case.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L94-L110)

```lean
/-- Strong approximation for the unipotent group 𝖴 of the form H^ϱ ⊥ T, with T invertible
hermitian over E: every open set of matrices containing a finite adelic point of 𝖴 contains
a rational point of 𝖴. -/
lemma besselU_dense {T : 𝔰.Form E} [IsHermUnit T] {T' : 𝔰.Form (𝔸f E)} (e : T.splitGram.map (↑) =
  T'.splitGram) : besselU ≤ (T.besselU.map (U.map _ (h :=
  e))).topologicalClosure := have : IsHermUnit T'.splitGram := e ▸ ⟨Matrix.IsHermitian.map
    IsHermUnit.conjTranspose_eq _ fun _ ↦ by simp, IsHermUnit.isUnit.map (RingHom.mapMatrix _)⟩
  (unipotentBelow_eq_besselU .refl).ge.trans (unipotentBelow_induction (C := fun _ x ↦
    x ∈ _) (by simp) (fun l x c _ i ↦ by
    obtain h | h := le_or_gt 𝔰.ϱ l; simpa [eq_one_of_mem_floorGroup_inf c (.inr h)]
    obtain ⟨p, rfl⟩ := exists_eq_heisenbergElem_of_mem (a := ⟨l, h⟩) c
    exact mul_mem (map_mem_closure ((U.isClosedEmbedding_mat IsHermUnit.isUnit).continuous_iff.2 (by
      simp [Function.comp_def, TraceOne.heisenbergElem, eichlerMap]; fun_prop))
      ((DenseRange.piMap fun _ ↦ denseRange_algebraMap_finAdele).prodMap ((show Function.Surjective
      skewPart from (⟨TraceOne.τ * ·.1, by simp [skewPart, ← add_mul]⟩)).denseRange.comp
      denseRange_algebraMap_finAdele (by fun_prop)) _) fun _ ⟨q, k⟩ ↦
      k ▸ ⟨_, unipotentBelow_le_besselU (heisenbergElem_mem_floorUnipotent _ (q.1, skewPart q.2)).2,
      by ext; simp [inclMatrix, U.map, TraceOne.heisenbergElem, eichlerMap, ← e, Matrix.vecMulVec,
      Matrix.vecMul, entrywise, apply_ite (algebraMap ..), apply_ite star,
      TraceOne.τ, -Fintype.sum_sum_type, -splitGram_eq_ite_oppositeIndex]⟩) i) _)
```
