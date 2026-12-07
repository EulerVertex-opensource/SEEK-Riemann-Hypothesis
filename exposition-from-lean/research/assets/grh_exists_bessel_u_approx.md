---
type: lemma
title: "Strong approximation for the Bessel unipotent subgroup modulo a conjugated principal level"
status: draft
source:
  kind: note
depends_on: [grh_principal_level_eq_unitary_level, grh_bessel_u_dense, grh_map_split_gram_rat_middle, grh_to_lat_basis_mem_bessel_u, grh_gram_bessel_lattice_basis]
uses_definitions: [grh_rat_to_fin, grh_to_lat_basis, grh_cm_type_2, grh_shape_2, grh_lat_middle, grh_split_gram, grh_rat_middle, grh_adelic_to_fin, grh_g_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_besselU_approx"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "125-131"
  statement_hash: "795e6b2bbe0a"
  proof_hash: "3e8040c436b1"
---

## Statement

Let $`E`$ be a [CM number field equipped with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a filling datum $`S`$ for $`E`$ and $`\mathfrak s`$. Write $`A_f=\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its everywhere integral subring, $`N`$ for the prime of $`S`$, and $`g=g_0g_1`$ for the product of the level primes of $`S`$.

Use the index set $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Let $`J_{\mathrm{rat}}=J_{\mathrm{diag}(1_\kappa,-N)}`$ over $`E`$, and let $`J_{\mathrm{lat}}=J_{T}`$ over $`A_f`$ for $`T=T^{\mathrm{lat}}_{S,A_f}`$, the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md). In both cases the [split Gram matrix](../definitions/grh_split_gram.md) pairs the two outer blocks by identity matrices and has the indicated middle Gram matrix. The lattice middle matrix has diagonal entries $`1`$ on $`\kappa\setminus\{k_0\}`$, $`0`$ at $`k_0`$, and $`-N`$ at $`z`$. Its only nonzero off-diagonal entries are $`-1`$ in the two positions pairing $`k_0`$ and $`z`$.

Write $`G_S(E)=U(J_{\mathrm{rat}})(E)`$ and $`G^{\mathrm{lat}}_f=U(J_{\mathrm{lat}})(A_f)`$, where $`U(J)`$ consists of the invertible matrices $`a`$ satisfying $`a^*Ja=J`$ and $`a^*`$ is the conjugate transpose. Write $`\mathsf U(E)`$ and $`\mathsf U_f`$ for their respective Bessel unipotent subgroups. Each consists of the matrices $`a`$ whose entries agree with those of the identity whenever the row level is at least the column level. The levels on the first, middle, and last blocks are respectively $`i`$, $`\varrho`$, and $`2\varrho-i`$, with $`i\in\{0,\ldots,\varrho-1\}`$ on each outer block.

Let $`u\mapsto u_f`$ be the [map](../definitions/grh_rat_to_fin.md) $`G_S(E)\to G^{\mathrm{lat}}_f`$ taking the diagonal finite adelic image and expressing it in the lattice basis. Let $`K(g)`$ be the principal congruence subgroup of $`S`$. By [the identification of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md), this is the subgroup of $`G^{\mathrm{lat}}_f`$ consisting of the matrices $`k`$ with $`k,k^{-1}`$ integral and with every entry of $`k-1`$ in $`g\widehat{\mathcal O}_E`$.

For every $`x\in \mathsf U_f`$ and every $`y\in G^{\mathrm{lat}}_f`$, there exists $`u\in \mathsf U(E)`$ such that
```math
y^{-1}\bigl(x^{-1}u_f\bigr)y\in K(g).
```

## Proof

Let $`G_{\mathrm{std}}=U(J_{\mathrm{rat},A_f})(A_f)`$, where $`J_{\mathrm{rat},A_f}`$ is obtained from $`J_{\mathrm{rat}}`$ by applying the diagonal map $`E\to A_f`$ to each entry. By [the preservation of the split Gram matrix under entrywise ring maps](grh_map_split_gram_rat_middle.md), this is the split Gram matrix attached to the [standard middle Gram matrix](../definitions/grh_rat_middle.md) $`T_{S,A_f}`$. The diagonal map commutes with the involutions, so applying it entrywise induces a homomorphism $`j:G_S(E)\to G_{\mathrm{std}}`$. Write $`\mathsf U_{\mathrm{std}}`$ for the Bessel unipotent subgroup of $`G_{\mathrm{std}}`$. The rational middle matrix is Hermitian and invertible. Thus [strong approximation for the Bessel unipotent subgroup](grh_bessel_u_dense.md), applied to this middle matrix and the split Gram identity just described, gives
```math
\mathsf U_{\mathrm{std}}\subseteq\overline{j(\mathsf U(E))}
```
with closure taken in $`G_{\mathrm{std}}`$.

Let $`c:G_{\mathrm{std}}\to G^{\mathrm{lat}}_f`$ be the [change from the standard basis to the lattice basis](../definitions/grh_to_lat_basis.md). [The Gram identity in the Bessel lattice basis](grh_gram_bessel_lattice_basis.md) identifies the two forms by the lattice basis matrix $`B^{\mathrm{lat}}`$, with $`(B^{\mathrm{lat}})^*J_{\mathrm{rat},A_f}B^{\mathrm{lat}}=J_{\mathrm{lat}}`$. The definition of $`c`$ as the inverse of the conjugation isomorphism gives $`c(v)=(B^{\mathrm{lat}})^{-1}vB^{\mathrm{lat}}`$. In particular $`c`$ is continuous, since multiplication by fixed matrices is continuous in the adelic general linear group and the unitary groups have the subspace topology. The definitions of the diagonal map into the adelic group, the [finite-part map](../definitions/grh_adelic_to_fin.md), and the [rational-to-finite map](../definitions/grh_rat_to_fin.md) give $`u_f=c(j(u))`$: projecting the diagonal adelic image to its finite part applies $`E\to A_f`$ entrywise, and the remaining map is the change of basis.

The subgroup $`K(g)`$ is open in $`G^{\mathrm{lat}}_f`$. Indeed, the openness of the everywhere integral finite adeles gives openness of $`\widehat{\mathcal O}_E`$ in $`A_f`$, and the openness of the general linear group over an open subring gives openness of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(A_f)`$. Its pullback to $`G^{\mathrm{lat}}_f`$ is therefore open. By [the identification of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md) and the definition of the congruence subgroup $`\Gamma_J(g)`$, the other membership condition on $`k`$ is that $`g^{-1}(k-1)`$ have all entries in $`\widehat{\mathcal O}_E`$. Here $`g`$ is a unit in $`A_f`$, being the [level element viewed as a finite idele](../definitions/grh_g_idele.md). The matrix map $`k\mapsto g^{-1}(k-1)`$ is continuous, and the set of matrices with entries in $`\widehat{\mathcal O}_E`$ is open because $`I_{\mathrm{Bessel}}`$ is finite. Intersecting the two open pullbacks proves the claim.

Now fix $`x\in \mathsf U_f`$ and $`y\in G^{\mathrm{lat}}_f`$. Put $`x_0=c^{-1}(x)`$. [The Bessel unipotent membership under change to the lattice basis](grh_to_lat_basis_mem_bessel_u.md) gives $`x_0\in \mathsf U_{\mathrm{std}}`$, so $`x_0\in\overline{j(\mathsf U(E))}`$. Consider the map $`F:G_{\mathrm{std}}\to G^{\mathrm{lat}}_f`$ given by $`F(v)=y^{-1}(x^{-1}c(v))y`$. It is continuous by continuity of $`c`$ and of left and right translations. Since $`F(x_0)=1\in K(g)`$, the inverse image $`F^{-1}(K(g))`$ is an open neighborhood of $`x_0`$. By the open-neighborhood characterization of closure, it meets $`j(\mathsf U(E))`$. Choose $`u\in \mathsf U(E)`$ with $`j(u)`$ in that intersection. Substituting $`c(j(u))=u_f`$ into $`F(j(u))\in K(g)`$ gives the required inclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L125-L131)

```lean
/-- Strong approximation for 𝖴: for x ∈ 𝖴(𝔸_f) and any y in the finite adelic unitary group,
some rational u ∈ 𝖴 has y⁻¹ x⁻¹ u y ∈ K(g). -/
lemma Filling.exists_besselU_approx {x} (hx : x ∈ besselU) y : ∃ u ∈ besselU,
  y⁻¹ * (x⁻¹ * S.ratToFin u) * y ∈
  S.principalLevel := by simpa using! Set.exists_mem_image.1 ((closure_inter_open_nonempty_iff
  ((S.principalLevel_eq_unitaryLevel ▸ (isOpen_intGL isOpen_Ô).preimage_val.and
  isOpen_Ô.matrix.preimage_of_continuous : S.principalLevel.IsOpen).preimage_of_continuous (f :=
  (y⁻¹ * x⁻¹ * S.toLatBasis · * y)) (.subtype_mk (by fun_prop) _))).1 ⟨_, besselU_dense
  (map_splitGram_ratMiddle ..) (toLatBasis_mem_besselU.1 (S.toLatBasis.1.4 x ▸ hx)), by simp⟩)
```
