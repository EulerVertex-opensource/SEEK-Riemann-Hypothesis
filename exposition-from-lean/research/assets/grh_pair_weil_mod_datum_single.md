---
type: lemma
title: "Action of integral finite unitary elements on a single residue-class datum"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_mod_datum_kf]
uses_definitions: [grh_pair_weil, grh_mod_datum, grh_pair_char, grh_weil_data, grh_is_vacuum_model, grh_real_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_modDatum_single"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "377-381"
  statement_hash: "13344bdbe413"
  proof_hash: "5603db86b5d1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be Hermitian spaces with adelic frames for $`(E,n,s)`$ and $`(E,n',s')`$. In these frames the Gram matrices are $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at the infinite places and the respective identity matrices at the finite places.

Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that no finite prime and its conjugate both divide $`\mathfrak m`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on the diagonal norm-one elements of $`E`$. Take $`x,y\in M=\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)`$ and let $`v`$ belong to the archimedean [vacuum model](../definitions/grh_is_vacuum_model.md) for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ on $`\mathbb C^{V_E^\infty\times(n'\times n)}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, with sign $`\varepsilon=s'(i)s(j)`$ at $`(w,(i,j))`$. Write $`v\otimes\Psi\otimes\varphi^\circ`$ for the [modulus datum](../definitions/grh_mod_datum.md) in $`\mathcal S(\mathrm{Hom}(S,T))`$ formed from $`v`$ at infinity, the residue function $`\Psi:M\to\mathbb C`$ at the places dividing $`\mathfrak m`$, and the vacuum elsewhere. For $`z\in M`$, let $`\mathbf 1_z`$ be the complex-valued indicator of $`\{z\}`$.

Take $`k\in K_0(E,n)`$ and $`k'\in K_0(E,n')`$, where $`K_0`$ is the stabilizer of the standard integral lattice in the finite adelic unitary group. Let $`\bar k=\mathrm{red}_{\mathfrak m}(k)`$ and $`\bar k'=\mathrm{red}_{\mathfrak m}(k')`$ be their invertible matrix reductions modulo $`\mathfrak m`$. Suppose $`x=(\bar k')^{-1}y\bar k`$, and set $`g=((1,k),(1,k'))`$, with identity archimedean components. Then
```math
\omega_{a,b}(g)\,\bigl(v\otimes\mathbf 1_x\otimes\varphi^\circ\bigr)
=\chi_{a,b}(g)\,\bigl(v\otimes\mathbf 1_y\otimes\varphi^\circ\bigr),
```
where $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) for $`S`$ and $`T`$. Here $`\chi_{a,b}(g)=a(\det(1,k'))\,b(\det(1,k))^{-1}`$ is the [pair character](../definitions/grh_pair_char.md), with the two determinants taken in the respective adelic unitary groups.

## Proof

By the formula for the action of integral finite unitary elements on modulus data, $`\omega_{a,b}(g)`$ multiplies $`v\otimes\Psi\otimes\varphi^\circ`$ by $`\chi_{a,b}(g)`$ and replaces $`\Psi`$ by $`z\mapsto\Psi((\bar k')^{-1}z\bar k)`$. For $`\Psi=\mathbf 1_x`$ this function is $`\mathbf 1_y`$, because $`(\bar k')^{-1}z\bar k=x=(\bar k')^{-1}y\bar k`$ holds exactly when $`z=y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L377-L381)

```lean
/-- Let k, k' be integral finite points of the two unitary groups and x = k'⁻¹yk modulo 𝔪. Then
(k, k') sends the datum v ⊗ 1_x ⊗ vac to a(det k') b(det k)⁻¹ times the datum v ⊗ 1_y ⊗ vac. -/
lemma pairWeil_modDatum_single {a b x y v} k k' (h : x =
  (𝔪.reductionK₀ k')⁻¹.1 * y * (𝔪.reductionK₀ k).1 := by simp; rfl) :
  let g := ((1, k.1), 1, k'.1); pairWeil S T a b g (modDatum S T 𝔪 (Pi.single x 1) v) =
  pairChar a b g • modDatum S T 𝔪 (Pi.single y 1) v := by simp [pairWeil_modDatum_Kf, h, funext
  (Pi.single_apply _ _), Matrix.mul_left_inj_of_invertible, Matrix.mul_right_inj_of_invertible]
```
