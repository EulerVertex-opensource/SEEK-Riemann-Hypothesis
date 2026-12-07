---
type: lemma
title: "The base change of a rank-twisted chain character is unramified at every place dividing the level"
status: draft
source:
  kind: note
depends_on: [grh_char_unramified_at, grh_not_is_chosen_of_n_mem, grh_level_norm_mem_and_not_mem_of_mem_q, grh_omega_eq_one_of_not_is_chosen, grh_mu0_has_weight, grh_splitting_char_u1_weights]
uses_definitions: [lib_base_change_u1_gl1, grh_data_2, grh_data_n_2, grh_rank_twist, grh_chain_char, grh_lift_tame_part, grh_parameters_2, grh_data_e, grh_data_tame_char, grh_data_mu_0, grh_upsilon_u1, grh_data_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.charUnramifiedAt_rankTwist_of_N_mem"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "171-174"
  statement_hash: "e8e16735ed56"
  proof_hash: "4c911e5207ac"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$ and $`N`$ for the [chosen prime level](../definitions/grh_data_n_2.md). Let $`\vartheta`$ be a [weight-zero tame character](../definitions/grh_data_tame_char.md) for $`D`$, let $`j\in\mathbb N`$, and let $`n`$ be a finite index set. For any finite place $`w`$ of $`E`$, write $`\mathfrak p_w\subset\mathcal O_E`$ for its prime ideal. Suppose the image of $`N`$ in $`\mathcal O_E`$ belongs to $`\mathfrak p_w`$.

Let $`\mu_j^0`$ be the [indexed norm-one adelic character](../definitions/grh_data_mu_0.md), let $`\vartheta_U`$ be the norm-one adelic character underlying $`\vartheta`$, and let $`\upsilon_{U(1)}`$ be the [restriction of the splitting character](../definitions/grh_upsilon_u1.md) in the fixed Weil data for $`E`$ to the norm-one ideles. Set

```math
\nu=\mu_j^0\,\vartheta_U^{\,j}\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor},
```

the [rank twist](../definitions/grh_rank_twist.md) by $`n`$ of the [chain character](../definitions/grh_chain_char.md) $`\mu_j^0\vartheta^j`$. Then the finite-idele restriction of the Hecke character $`\mathrm{BC}(\nu)\colon x\mapsto\nu(x/\bar x)`$, the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) of $`\nu`$, is unramified at $`w`$. Explicitly, for every $`u\in\mathcal O_{E_w}^{\times}`$, this Hecke character takes the value $`1`$ on the idele with component $`u`$ at $`w`$ and component $`1`$ everywhere else, including at the infinite places.

## Proof

Let $`Q`$ be the finite set of places carried by $`\vartheta`$, and let $`\psi_v`$ be its residue-field character at a finite place $`v`$. By the definition of natural powers of a tame character, the tame character $`\vartheta^j`$ has the same set $`Q`$ and residue-field characters $`\psi_v^j`$. The chain character $`\mu_j^0\vartheta^j`$ is the lift of $`\vartheta^j`$ at index $`j`$. By the [weight formula](grh_mu0_has_weight.md) for $`\mu_j^0`$, valid for every natural $`j`$, this factor has weight $`-w_j(\tau)`$ at each infinite place $`\tau`$ and tame part $`\omega_v^j`$, where $`\omega_v`$ is the [residue character](../definitions/grh_data_omega.md) at $`v`$. Raising the weight-zero formula for $`\vartheta_U`$ to the $`j`$th power gives weight zero and tame part $`\psi_v^j`$ for $`\vartheta_U^j`$. Multiplying the two formulas gives the chain character weight $`-w_j(\tau)`$ and [lifted tame part](../definitions/grh_lift_tame_part.md) $`\eta_v=\omega_v^j\psi_v^j`$. This family is trivial outside the finite set $`S=Q\cup\{v:\omega_v^j\ne 1\}`$.

Let $`u`$ be a norm-one idele with integral finite part $`u_f`$. Its inverse finite part is $`\overline{u_f}`$, which is also integral, so each residue $`\mathrm{red}_v(u_f)`$ is nonzero. At every infinite place $`|u_\tau|=1`$. Thus the splitting-character rule on finite units gives $`\upsilon_{U(1)}(u)=\prod_{\tau\mid\infty}u_\tau`$, as in part 1 of the [splitting-character weight formulas](grh_splitting_char_u1_weights.md). Since $`n`$ is finite, put $`k=\lfloor |n|/2\rfloor`$. Applying part 5 to the chain character amounts to multiplying its value at $`u`$ by the $`k`$th power of this archimedean product. Hence
```math
\nu(u)=\left(\prod_{\tau\mid\infty}u_\tau^{\,k-w_j(\tau)}\right)\prod_{v\in S}\eta_v\bigl(\mathrm{red}_v(u_f)\bigr).
```
This gives the required weight $`k-w_j(\tau)`$ in $`\mathbb Z`$ and tame part $`\eta`$.

Since $`N\in\mathfrak p_w`$, [a finite place above the level prime and its conjugate are both unchosen](grh_not_is_chosen_of_n_mem.md): neither $`w`$ nor its conjugate $`\bar w`$ is chosen. Consequently $`\omega_w=\omega_{\bar w}=1`$ by [the triviality of the residue character at unchosen places](grh_omega_eq_one_of_not_is_chosen.md). Also, if $`w\in Q`$ or $`\bar w\in Q`$, then [the level-norm membership and exclusion at tame places](grh_level_norm_mem_and_not_mem_of_mem_q.md), applied at $`w`$, would give $`N\notin\mathfrak p_w`$, contrary to the hypothesis. Hence both places lie outside $`Q`$, and the conditions on the tame character $`\vartheta`$ give $`\psi_w=\psi_{\bar w}=1`$. Substituting in the tame-part formula gives $`\eta_w=\eta_{\bar w}=1`$.

[The unramifiedness of base change when both conjugate residue characters are trivial](grh_char_unramified_at.md) applies to a character with weight data and a tame part trivial at both $`w`$ and $`\bar w`$. For $`\nu`$ it yields precisely that the finite part of its base change is trivial on the embedded local units at $`w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L171-L174)

```lean
lemma Data.charUnramifiedAt_rankTwist_of_N_mem {P} (D : Data P) ϑ j n [Fintype n] w (h :
  ↑D.N ∈ w.1) : CharUnramifiedAt (rankTwist (D.chainChar ϑ j) n).baseChange.finPart w := by apply
  AutChar.HasWeight.charUnramifiedAt <;> simp [liftTamePart, not_isChosen_of_N_mem, ϑ.5,
  (D.levelNorm_mem_and_notMem_of_mem_Q ϑ ∘ .inl).mt, *, TameChar.pow]
```
