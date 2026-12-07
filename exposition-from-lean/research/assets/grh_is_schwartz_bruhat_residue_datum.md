---
type: lemma
title: "Schwartz–Bruhat property of residue data at finite places disjoint from their conjugates"
status: draft
source:
  kind: note
depends_on: [grh_reduction_surjective, grh_exists_modulus_places_eq, grh_lift_fn_eq_residue_datum, grh_lift_fn_single, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_is_schwartz_bruhat_2, grh_residue_datum, grh_modulus_lift_fn, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isSchwartzBruhat_residueDatum"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "140-142"
  statement_hash: "aecd6e93f87e"
  proof_hash: "7ed99ace2e48"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place. Let $`N,N'`$ and $`I`$ be finite index sets, and let $`w\colon I\to\Sigma_f`$ be a family of finite places. For a finite place $`v`$, write $`E_v`$ for the completion, $`\mathcal O_v`$ for its ring of integers, and $`k_v`$ for its residue field. Let

```math
f\colon\prod_{i\in I}\mathrm{Mat}_{N'\times N}(k_{w(i)})\longrightarrow\mathbb C
```

be an arbitrary function. Assume that $`\overline{w(i)}\ne w(j)`$ for all $`i,j\in I`$, where the bar denotes CM conjugation on finite places, and set $`S=w(I)`$.

For $`x\in X=(\mathbb A_{E,f})^{N'\times N}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$, define $`\Phi(x)`$ as follows. If the $`w(i)`$-component of every entry of $`x`$ belongs to $`\mathcal O_{w(i)}`$ for every $`i\in I`$, reduce the entries at each $`w(i)`$ and apply $`f`$ to the resulting $`I`$-indexed family of matrices. Otherwise, set $`\Phi(x)=0`$. Thus $`\Phi=f\circ\mathrm{red}_w`$ is the [residue datum](../definitions/grh_residue_datum.md) of $`(w,f)`$.

Let $`P_S`$ act on each entry by keeping its components at places in $`S`$ and setting all other components to zero. Then $`\Phi`$ is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$: $`\Phi(P_Sx)=\Phi(x)`$ for every $`x\in X`$, $`\Phi`$ is locally constant on $`X`$, and there is a compact set $`C\subseteq X`$ such that $`P_Sx\in C`$ for every $`x\in X`$ with $`\Phi(x)\ne0`$.

## Proof

Since $`I`$ is finite and $`\overline{w(i)}\ne w(j)`$ for all $`i,j\in I`$, by the [existence of a modulus with prescribed places](grh_exists_modulus_places_eq.md), there is a modulus $`\mathfrak m`$ with $`\mathrm{places}(\mathfrak m)=S`$. Because $`\mathrm{places}(\mathfrak m)=w(I)=S`$, the [identification of the modulus lift with the residue datum](grh_lift_fn_eq_residue_datum.md) shows that the residue datum $`\Phi`$ equals the inflation $`\mathrm{infl}_{\mathfrak m}(\Psi)`$ of the function $`\Psi\colon(\mathcal O_E/\mathfrak m)^{N'\times N}\to\mathbb C`$ obtained by reducing entrywise via $`\mathcal O_E/\mathfrak m\to k_{w(i)}`$ and applying $`f`$. Since $`E`$ has a CM type and $`N'\times N`$ is finite, [part 6 of completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) implies that $`\mathrm{infl}_{\mathfrak m}(\Psi)`$ is Schwartz–Bruhat above $`\mathrm{places}(\mathfrak m)=S`$, so $`\Phi`$ is Schwartz–Bruhat above $`S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L140-L142)

```lean
lemma isSchwartzBruhat_residueDatum (hw : ∀ i j, star (w i) ≠ w j) :
  IsSchwartzBruhat (Set.range w) (residueDatum w f) := (exists_modulus_places_eq hw).rec fun _ ⟨h,
  _⟩ ↦ h ▸ liftFn_eq_residueDatum h f ▸ isSchwartzBruhat_liftFn ..
```
