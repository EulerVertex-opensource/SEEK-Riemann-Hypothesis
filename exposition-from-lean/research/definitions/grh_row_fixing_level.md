---
type: definition
title: "Row-fixing level of a matrix modulo the square of the chosen modulus"
status: draft
depends_on: [grh_cm_type_2, grh_level_places, grh_level_modulus, grh_level_of_subgroup]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "rowFixingLevel"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "212-214"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a [CM type](grh_cm_type_2.md), $`r,m`$ finite index sets, $`c`$ an index set and $`S`$ a [level-places datum](grh_level_places.md) of $`E`$. Let $`M`$ and $`Q`$ be the products of the primes at the chosen and at the twist places of $`S`$, so that the [level modulus](grh_level_modulus.md) $`\mathfrak m_S(2)=\mathfrak m_S(2,\mathrm{true})`$ has ideal $`M^2Q`$ and $`\mathfrak m_S(2,\mathrm{false})`$ has ideal $`M^2`$. Put $`R_1=\mathcal O_E/M^2Q`$, $`R_0=\mathcal O_E/M^2`$, and let $`\pi:R_1\to R_0`$ be the quotient map, applied entrywise to matrices.

Let $`w\in\mathrm{Mat}_{c\times m}(R_0)`$ and let $`e:r\hookrightarrow m`$ be an injection. The row stabilizer of $`(w,e)`$ is the subgroup
```math
H(w,e)=\bigl\{A\in\mathrm{GL}_m(R_1):\ A_{xy}=\delta_{xy}\text{ for all }x\in m\text{ and }y\in m\setminus e(r),\ \text{and}\ w\,\pi(A)=w\bigr\},
```
that is, the columns of $`A`$ outside the image of $`e`$ are those of the identity and $`w\,\pi(A)=w`$. The row-fixing level of $`(S,w,e)`$ is the [level cut out](grh_level_of_subgroup.md) by $`H(w,e)`$ for the modulus $`\mathfrak m_S(2)`$:
```math
K(S,w,e)=K_{\mathfrak m_S(2)}\bigl(H(w,e)\bigr)=\{k\in K_0(m):\ \rho_{\mathfrak m_S(2)}(k)\in H(w,e)\},
```
a subgroup of $`G_f(m)=\{g\in\mathrm{GL}_m(\mathbb A_{E,f}):g^*g=1\}`$, where $`K_0(m)=G_f(m)\cap\mathrm{GL}_m(\widehat{\mathcal O}_E)`$ and $`\rho_{\mathfrak m_S(2)}`$ is entrywise reduction modulo $`M^2Q`$.

## Formalization

```lean
noncomputable def rowStabilizer : Subgroup (GL N R) := .copy (s := {A | FixesColsOff e A.1 ∧
  w * A.1.map φ = w}) (MulAction.stabilizer .. ⊓ ((MulAction.stabilizer _ w.row).comap
  Units.opEquiv.symm.toMonoidHom).unop.comap (GeneralLinearGroup.map φ)) rfl

noncomputable abbrev rowFixingLevel {E r m} [Field E] [CMType E] [Fintype r] [Fintype m] {c} (S :
  LevelPlaces E) (w : Matrix c m _) (e : r ↪ m) :=
  (S.levelModulus 2).levelOfSubgroup (rowStabilizer reduceToR₀ w e)
```
