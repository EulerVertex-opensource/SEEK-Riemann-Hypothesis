---
type: definition
title: "Level, jet, and character data for a definite unitary lift"
status: draft
depends_on: [grh_cm_type_2, grh_level_places, grh_aut_char, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "91-98"
  statement_hash: "6d80dc591b65"
  proof_hash: "2e57d95bfe7f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](grh_cm_type_2.md), given by a choice of complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set and put $`N=\#n`$. Write $`V_E^\infty`$ and $`\Sigma_f`$ for the sets of infinite and finite places of $`E`$, and write $`k_w`$ for the residue field of the completion $`E_w`$ at a finite place $`w`$. A datum $`\mathcal X`$ of level, jet and character data for $`(E,n)`$ consists of the following data and conditions.

- Two finite index sets $`C`$ and $`T`$, with maps $`c:C\to \Sigma_f`$ and $`t:T\to \Sigma_f`$ for the chosen places and the twist places, respectively, forming a [level-places datum](grh_level_places.md) $`\mathsf P=(c,t)`$. It is required that the combined map $`p:C\sqcup T\to \Sigma_f`$ is injective and satisfies $`\overline{p(i)}\ne p(j)`$ for every $`i,j\in C\sqcup T`$, where the bar denotes CM conjugation on finite places. The set of level places is $`S=\mathrm{im}(p)`$.
- A jet degree $`d(\tau)\in\mathbb N`$ for every $`\tau\in V_E^\infty`$.
- A [continuous circle-valued character](grh_aut_char.md) $`\mu\in\widehat{[U(1)]}`$ of the norm-one adeles $`U(1)(\mathbb A_E)`$ of $`E`$, trivial on every norm-one adele in the diagonal image of $`E`$.
- A family $`\psi=(\psi_w)_{w\in \Sigma_f}`$, where $`\psi_w`$ is a complex-valued multiplicative character of $`k_w`$, viewed as a character of $`k_w^\times`$ extended by zero at zero. The identity character $`1`$ is the trivial character on $`k_w^\times`$ with this extension.
- It is required that $`\mu`$ and $`\psi`$ satisfy the [weight condition](grh_has_weight.md) at the integer weight $`e(\tau)=-\bigl(d(\tau)+\lfloor N/2\rfloor\bigr)`$: the set $`\{w\in \Sigma_f:\psi_w\ne 1\}`$ is finite, and for every norm-one adele $`u=((u_\tau)_\tau,u_f)`$ whose finite part $`u_f`$ is integral, one has

  $`\displaystyle \mu(u)=\left(\prod_{\tau\in V_E^\infty}u_\tau^{e(\tau)}\right)\left(\prod_{w\in \Sigma_f}^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right).`$

  Here $`\mathrm{red}_w`$ takes the component of the integral finite adele at $`w`$ and reduces it in $`k_w`$. The second product multiplies the factors different from $`1`$ when their index set is finite and has value $`1`$ when that set is infinite.
- It is required that $`1< N`$.
- It is required that $`\psi_w=1`$ for every finite place $`w\notin S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L91-L98)

```lean
/-- Data for a lift from U(1) to the definite U(n), |n| > 1: chosen places, jet degrees dg =
`jetDeg`, and
a character of weight −(dg + ⌊|n|/2⌋) unramified off these places. -/
structure LValueData (E n : Type) [Field E] [CMType E] [Fintype n] extends LevelPlaces E where
  jetDeg : _ → ℕ
  μ : AutChar E
  (ψ) hasWeight : μ.HasWeight (fun τ ↦ -(jetDeg τ + Fintype.card n / 2 : ℕ)) ψ
  one_lt_card : 1 < Fintype.card n
  unramified : ∀ w ∉ toLevelPlaces.places, ψ w = 1
```
