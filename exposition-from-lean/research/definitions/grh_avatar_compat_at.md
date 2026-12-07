---
type: definition
title: "Local compatibility of an algebraic Hecke character’s ℓ-adic avatar"
status: draft
depends_on: [grh_avatar, grh_is_finite_type_at, grh_has_jumps_at, grh_local_artin, grh_poly_kills_at, grh_is_pot_crys, grh_is_killed_by]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AvatarCompatAt"
  module: "Lib.PadicHodge.Characters.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Characters/LocalCharacters.lean"
  lines: "44-47"
  statement_hash: "5d9987d72654"
  proof_hash: "6a53ece40e24"
uses_definitions: [grh_is_frob_2, grh_is_place_over_2]
---

## Statement

Let $`\ell`$ be prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`E`$ be a totally complex number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`w`$ be a finite place of $`E`$, write $`q_w`$ for the size of its residue field, and let $`\theta=(\chi,n)`$ be an algebraic Hecke character of $`E`$, with finite-idèle character $`\chi`$ and infinity type $`n`$. Write $`G=\mathrm{Gal}(\Omega/E)`$, and let $`r`$ be the one-dimensional representation obtained by composing the chosen $`\ell`$-adic [avatar](grh_avatar.md) of $`\theta`$ with the scalar map into $`\mathrm{GL}_1(\overline{\mathbb Q}_\ell)`$.

We say that the $`\ell`$-adic avatar of $`\theta`$ is compatible at $`w`$ if the following three conditions hold for every valuation subring $`A`$ of $`\Omega`$ lying over $`w`$. Here lying over $`w`$ means that for every $`a\in\mathcal O_E`$, the image of $`a`$ in $`\Omega`$ has $`A`$-valuation strictly less than $`1`$ exactly when $`a`$ belongs to the prime ideal $`w`$. Write $`D_A`$ and $`I_A`$ for the decomposition and inertia subgroups of $`G`$ at $`A`$, and write $`v_A`$ for the multiplicative valuation of $`A`$.

1. ($`r`$ [is of finite type](grh_is_finite_type_at.md) at $`A`$.) If $`v_A(\ell)=1`$, then $`r(t)=1`$ for all inertia elements $`t\in I_A`$ sufficiently near the identity in $`G`$. For every $`\ell`$-adic embedding $`L\in\mathrm{Emb}_\ell(A)`$ inducing $`A`$, the restriction $`r|_{D_A}`$, equipped with the local Galois map $`j_L`$ supplied by $`L`$, is [potentially crystalline](grh_is_pot_crys.md).

2. ($`r`$ [has Hodge–Tate jumps](grh_has_jumps_at.md) at $`A`$ given by the infinity type.) For every such $`L=(e_L,j_L)`$, with field embedding $`e_L\colon\Omega\to\overline{\mathbb Q}_\ell`$, for every $`\mathbb Z_\ell`$-algebra map $`\gamma\colon\overline{\mathbb Q}_\ell\to\mathbb C_\ell`$, and for every $`g\in\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$ such that $`\gamma(y)`$ equals the image of $`g(y)`$ in $`\mathbb C_\ell`$ for all $`y\in\overline{\mathbb Q}_\ell`$, the Hodge–Tate jump multiplicity of $`r|_{D_A}`$ at $`\gamma`$ equals, for each $`u\in\mathbb Z`$, the multiplicity of $`u`$ in the singleton multiset

   $`\displaystyle \left\{ -n\!\left(\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E\right)\right\}.`$

3. For every $`s\in G`$ and every $`m\in\mathbb N`$ with $`m\le 1`$, suppose that $`s^{-1}`$ is a $`q_w^m`$-Frobenius at $`A`$: $`s^{-1}\in D_A`$ and $`v_A(s^{-1}(a)-a^{q_w^m})<1`$ for every $`a\in\Omega`$ with $`v_A(a)\le 1`$. Thus $`s^{-1}`$ acts on the residue field by the $`q_w^m`$-power map, which is the identity for $`m=0`$. There exists $`x\in E_w^\times`$ with multiplicative valuation $`v_w(x)=\exp(-m)`$, the valuation being written multiplicatively, so $`\mathrm{ord}_w(x)=m`$. The chosen [local Artin map](grh_local_artin.md) $`\mathrm{Art}_{E_w,A}\colon E_w^\times\to D_A^{\mathrm{ab,top}}`$ sends $`x`$ to the class of $`s`$ in the topological abelianization of $`D_A`$. Finally, put

```math
P=X-\iota_\ell\bigl(\chi([x]_w)\bigr)\in\overline{\mathbb Q}_\ell[X],
```

where the second term is a constant polynomial and $`[x]_w`$ is the finite idele with component $`x`$ at $`w`$ and $`1`$ at every other finite place. Then $`P`$ [annihilates](grh_poly_kills_at.md) $`r`$ at $`(A,s)`$: if $`v_A(\ell)=1`$, then $`P(r(s))=0`$ by polynomial evaluation on the underlying matrix. For every $`L\in\mathrm{Emb}_\ell(A)`$ and every $`k\in\mathbb N`$ for which $`(j_L(s),k)`$ is a Weil pair, $`P`$ [kills](grh_is_killed_by.md) $`\beta_{s,k}`$ on $`r|_{D_A}`$. The Weil-pair condition means that the inverse of $`j_L(s)`$ acts on the residue field by the $`\ell^k`$-power map. Here killing requires potential crystallinity and the vanishing of $`P`$ evaluated at the associated linear Frobenius $`\beta_{s,k}`$ on $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}\overline{\mathbb Q}_\ell`$, with the polynomial coefficients acting through the representation factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Characters/LocalCharacters.lean#L44-L47)

```lean
/-- At each A over w the avatar of θ has finite type, jumps −n(ι⁻¹τ); each s of degree m ≤ 1 is
Art(x), ord x = m, with X − ιθ_w(x) killing s. -/
def AvatarCompatAt := ∀ ⦃A⦄, IsPlaceOver A w → let r := (scalar (Fin 1)).comp θ.avatar
  IsFiniteTypeAt r A ∧ HasJumpsAt r A ({-θ.1.2.toAdd ·}) ∧ ∀ s, ∀ m ≤ (1 : ℕ), ∀ h :
    IsFrob A (w.q ^ m) s⁻¹, ∃ x, Valued.v x.1 = .exp (-m) ∧ localArtin Gal(Ω/E) A w x =
    (⟨s, inv_mem h.1⟩ : decompGroup ..) ∧ PolyKillsAt r A s (X - C (ιℓ (θ.1.1 (locIdele w x))))
```
