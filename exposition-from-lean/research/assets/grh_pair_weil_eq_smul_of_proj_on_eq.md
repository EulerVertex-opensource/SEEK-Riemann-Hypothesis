---
type: lemma
title: "Scalar action of the pair Weil representation on vectors fixed by the finite-place projection"
status: draft
source:
  kind: note
depends_on: [grh_on_hom_fin, grh_omega_of_mem_kf, grh_on_hom_at_place_mem]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_proj_on, grh_supported_on, grh_pair_weil, grh_weil_data, grh_space_hom, grh_pair_char, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_eq_smul_of_projOn_eq"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "77-79"
  statement_hash: "90120cb9ef61"
  proof_hash: "7992d93b19cb"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and let $`s:n\to\mathbf Z^\times`$ and $`s':n'\to\mathbf Z^\times`$ be sign vectors. Let $`S`$ and $`T`$ be the corresponding Hermitian spaces with adelic frames, of signs $`s`$ and $`s'`$ respectively, and put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md). Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group of $`E`$, trivial on its rational points.

Write $`G_f(E,m)`$ for the unitary group of the identity form on finite adelic vectors indexed by $`m`$, and $`K_0(E,m)`$ for its [subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of matrices whose entries and inverse entries lie in the ring $`\widehat{\mathcal O}_E`$ of everywhere integral finite adeles. Take $`g\in G_f(E,n)`$, $`h\in G_f(E,n')`$, and $`f\in\mathcal S(V)`$, the adelic Weil model of $`V`$. For any set $`A`$ of finite places of $`E`$, write $`P^A_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md). Assume that $`P^A_Vf=f`$, that $`g\in K_0(E,n)`$ and is the identity at every finite place outside $`A\cup\overline A`$, and that $`h\in K_0(E,n')`$ and is the identity at every finite place outside $`A\cup\overline A`$, where $`\overline A`$ is the set of conjugates of places in $`A`$. Then

```math
\omega_{a,b}\bigl((1,g),(1,h)\bigr)f
=\bigl[a(\det_f h)\,b(\det_f g)^{-1}\bigr]\cdot f.
```

Here $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`S,T`$, and $`\det_f g`$ is the norm-one adelic determinant of the element $`(1,g)`$ of the adelic unitary group of signs $`s`$, with archimedean component equal to the identity. The notation for $`h`$ uses $`s'`$ in the same way. The bracketed circle value acts as a complex scalar.

## Proof

Set $`p=((1,g),(1,h))`$ and let $`k`$ be the finite component of $`\rho_{\mathrm{Hom}}(p)`$, the image under the action on the Hom space. The [Hom action of finite inputs](grh_on_hom_fin.md) gives $`\rho_{\mathrm{Hom}}(p)=(1,k)`$ in the adelic unitary group of $`V`$. By membership in the subgroup supported on a set of places, the two support hypotheses say that the finite components of the factors of $`p`$ belong to their respective [supported subgroups](../definitions/grh_supported_on.md) $`G_{f,A}`$. Since the Hom action preserves support on $`A\cup\overline A`$, it follows that $`k`$ lies in the subgroup $`G_{f,A}`$ of $`G_f(E,n'\times n)`$.

For each finite place $`w`$, let $`E_w`$ be the completion and $`\mathcal O_w`$ its ring of integers. Evaluation at $`w`$ is a ring homomorphism and carries a matrix and its inverse to a matrix and its inverse. Since $`g`$ and $`h`$ belong to their respective $`K_0`$ subgroups, their evaluations belong to $`\mathrm{GL}_n(\mathcal O_w)`$ and $`\mathrm{GL}_{n'}(\mathcal O_w)`$. These are the local integral subgroups $`K_w`$. Since [the Hom action](grh_on_hom_at_place_mem.md) at $`w`$ preserves these local integral subgroups, $`k_w\in\mathrm{GL}_{n'\times n}(\mathcal O_w)`$ for every $`w`$. Both $`k`$ and $`k^{-1}`$ consequently have entries integral at every finite place. By the definition of $`\widehat{\mathcal O}_E`$ as the intersection of the inverse images of the $`\mathcal O_w`$, both matrices have entries in $`\widehat{\mathcal O}_E`$. Their inverse identities hold over this subring because its inclusion into the finite adeles is injective. Thus $`k`$ belongs to $`K_0(E,n'\times n)`$.

The support of $`k`$, the equality $`P^A_Vf=f`$, and the membership of $`k`$ in $`K_0(E,n'\times n)`$ are exactly the hypotheses of [Weil invariance of projection-fixed vectors under supported lattice stabilizers](grh_omega_of_mem_kf.md) for $`V`$. Hence $`\omega_V(1,k)f=f`$. By definition, $`\omega_{a,b}(p)`$ is $`\chi_{a,b}(p)`$ times the operator $`\omega_V(\rho_{\mathrm{Hom}}(p))`$, where $`\chi_{a,b}`$ is the [determinant character](../definitions/grh_pair_char.md). Applying it to $`f`$ therefore gives $`\chi_{a,b}(p)\cdot f`$. By the definition of $`\chi_{a,b}`$, the scalar is the product of $`a`$ evaluated on the determinant of the second factor of $`p`$ and the inverse of $`b`$ evaluated on the determinant of the first factor. These determinants are $`\det_f h`$ and $`\det_f g`$ by definition. The inclusion of the circle in $`\mathbf C`$ preserves multiplication and inverses, giving the stated scalar.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L77-L79)

```lean
lemma pairWeil_eq_smul_of_projOn_eq A (hf : projOn _ A f = f) (hg : g ∈ Kf .. ⊓ supportedOn n A)
  (hh : h ∈ Kf .. ⊓ supportedOn _ A) : pairWeil S T a b (g, h) f = (a.1 (detFin s' h) *
  (b.1 (detFin s g))⁻¹).1 • f := by simp; rw [onHom_fin, ω_of_mem_Kf _ _ hf] <;> aesop
```
