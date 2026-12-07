---
type: lemma
title: "Uniform covolume bounds control automorphic images of the Gram determinant"
status: draft
source:
  kind: note
depends_on: [grh_norm_det_sq_le_of_pos_semidef, grh_pos_semidef_pairing_matrix, grh_inner_at_eq_std_class_sum, grh_is_compact_kf, grh_is_open_level_of]
uses_definitions: [grh_covolume_sq, grh_pairing_matrix, grh_cm_type_2, grh_level_places, grh_place_at, grh_level_form, grh_level_of_2, grh_std_class_sum, grh_gram_form, grh_weyl_gram_over, grh_inner_at, grh_kf]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.norm_map_det_gram_le"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "219-223"
  statement_hash: "bcae17ce1735"
  proof_hash: "4f5f00b6ca92"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding for each infinite place, let $`n`$ and $`J`$ be finite types, and let $`S:\mathsf{LevPlaces}(E)`$ (a level-places datum on $`E`$ as in [Definition A.116](../definitions/grh_level_places.md)). Fix

```math
H\leq\prod_i\mathrm{GL}_n(k_{w^{S}(i)}),\qquad \chi:H\to\mathbb C
```

with $`k_v`$ denoting the residue field at the finite place $`v`$, $`\chi`$ a multiplicative monoid homomorphism, and parameters $`\kappa:V^{\infty}(E)\to\mathbb N\to\mathbb N`$ and $`\epsilon:V^{\infty}(E)\to\mathbb Z`$. Let $`y:J\to \mathcal A^{\mathrm{lev}}_S(H,\chi,\kappa,\epsilon)`$, $`V\in\mathbb R`$, and $`\sigma\in\mathrm{Aut}_{\mathrm{Ring}}(\mathbb C)`$.

For $`\tau\in\mathrm{Aut}_{\mathrm{Ring}}(\mathbb C)`$, define

```math
C_y(\tau)=\left|\det\left(\mathrm{class\,sum}_{K^{\mathrm{cong}}(S,H)}\left[g\mapsto\langle\cdot,\cdot\rangle_{G_{n,\kappa}}(\tau\circ y_i(g),\tau\circ y_j(g))\right]\right)_{i,j\in J}\right|.
```

Thus $`C_y(\tau)`$ is precisely $`\mathrm{covol}_\tau(y)`$, with the class sum and Gram pairing of the level-form construction. If

```math
\forall\tau\in\mathrm{Aut}_{\mathrm{Ring}}(\mathbb C),\qquad C_y(\tau)\leq e^V,
```

then, for the Gram matrix $`G=(\langle y_i,y_j\rangle_{\mathbb C})_{i,j\in J}`$,

```math
|\sigma(\det G)|\leq e^V.
```

The automorphisms are arbitrary ring automorphisms. No continuity or compatibility with complex conjugation is assumed.

## Proof

Write $`K=K^{\mathrm{cong}}(S,H)`$ and $`K_f=K_f(E,n)`$. Let $`G_f`$ be the finite adelic unitary group of the identity form ([Definition A.132](../definitions/grh_kf.md)), and let $`\Gamma`$ be the image of its rational points. The unitary group of the identity form is compact at each archimedean place. Borel's class-number theorem [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19] gives finiteness of $`\Gamma\backslash G_f/K_f`$. If $`n`$ is empty, this set has one element because the group is trivial. By [Lemma A.148](grh_is_open_level_of.md), $`K`$ is open in $`K_f`$. Compactness of $`K_f`$ follows from the result Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group. [↗](grh_is_compact_kf.md) The open cosets of $`K`$ cover $`K_f`$, so there are finitely many of them. Each double coset at level $`K_f`$ therefore splits into at most $`[K_f:K]`$ double cosets at level $`K`$. Thus the class sums at $`K`$ are finite sums. Write $`g_d`$ for their fixed representatives and $`w_d\in\mathbb Q_{\geq 0}`$ for their stabilizer weights.

Let $`c(z)=\overline z`$ and $`\sigma'=c\circ\sigma\circ c`$. On the doubled family indexed by $`J\sqcup J`$, use $`y`$ on each copy and assign $`\sigma'`$ to the first copy and $`\sigma`$ to the second. The pairing matrix, as in [Class-sum Gram pairing matrix of coordinatewise conjugated level forms](../definitions/grh_pairing_matrix.md), is

```math
M=\begin{pmatrix}P&A\\ B&Q\end{pmatrix},
\qquad P=\mathsf M_{\sigma'}(y),\qquad Q=\mathsf M_\sigma(y),
```

where $`\mathsf M_\tau(y)`$ denotes the pairing matrix with constant automorphism $`\tau`$. The lemma [Positive semidefiniteness of the pairing matrix of level forms](grh_pos_semidef_pairing_matrix.md) applies to arbitrary families of automorphisms and gives that $`M`$ is positive semidefinite.

For Weyl coordinate vectors $`u,v`$, set $`B_0(u,v)=\overline u^{\,\mathsf T}G_{n,\kappa}v`$. Since $`\overline{\sigma'(u_a)}=\sigma(\overline{u_a})`$ and $`\sigma`$ fixes the integer entries of $`G_{n,\kappa}`$, we have

```math
B_0(\sigma'\circ u,\sigma\circ v)=\sigma\bigl(B_0(u,v)\bigr).
```

The ordinary level-form inner product is the index-normalized twisted pairing at the identity automorphism. Applying the [Class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) at the identity gives

```math
G_{ij}=\sum_d w_d B_0(y_i(g_d),y_j(g_d)).
```

The rational weights are fixed by $`\sigma`$, so the mixed block satisfies

```math
\begin{aligned}
A_{ij}
&=\sum_d w_d B_0(\sigma'\circ y_i(g_d),\sigma\circ y_j(g_d))\\
&=\sigma(G_{ij}).
\end{aligned}
```

The determinant is a polynomial with integer coefficients in the entries, hence $`\det A=\sigma(\det G)`$.

Apply the [Determinantal Cauchy–Schwarz inequality for positive semidefinite block matrices](grh_norm_det_sq_le_of_pos_semidef.md). By the definition of $`C_y`$ (the squared covolume of [Definition A.169](../definitions/grh_covolume_sq.md)) and the hypothesis at $`\sigma'`$ and $`\sigma`$, this yields

```math
\begin{aligned}
|\sigma(\det G)|^2
&=|\det A|^2\\
&\leq |\det P|\,|\det Q|\\
&=C_y(\sigma')C_y(\sigma)\\
&\leq (e^V)^2.
\end{aligned}
```

Taking nonnegative square roots gives $`|\sigma(\det G)|\leq e^V`$. If $`J`$ is empty, all these determinants equal $`1`$ and the hypothesis gives the same conclusion directly.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L219-L223)

```lean
lemma norm_map_det_gram_le (h : ∀ σ, covolumeSq y σ ≤ exp V) : ‖σ (Matrix.gram ℂ y).det‖ ≤
  exp V := by simpa [σ.map_det, pairingMatrix, inner, toBlocks₁₂, Matrix.map] using
  le_of_sq_le_sq ((norm_det_sq_le_of_posSemidef ((fromBlocks_toBlocks
  (pairingMatrix (y ⊕ᵥ y) (cond ·.isLeft ((starRingAut.trans σ).trans starRingAut)
  σ))).substr posSemidef_pairingMatrix)).trans (by rw [sq]; gcongr <;> apply h)) V.exp_nonneg
```
