---
type: definition
title: "The rank-one auxiliary pair attached to L-value data"
status: draft
depends_on: [grh_aux_pair_2, grh_std_space_2, grh_l_value_data, grh_chosen_index_emb, grh_is_conj_apart, grh_std_form_2, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.auxPair"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "101-103"
  statement_hash: "78a255953a26"
  proof_hash: "1a76fd7104fe"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`\mathcal X`$ be a [level, jet, and character datum for a definite unitary lift](grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`N=|n|`$, so that $`N>1`$ is part of $`\mathcal X`$, and write $`d(\tau)=d_{\mathrm{jet},\mathcal X}(\tau)\in\mathbb N`$ for the jet degree of $`\mathcal X`$ at each infinite place $`\tau`$. We write $`O_{\mathcal X}`$ for the [auxiliary pair](grh_aux_pair_2.md) over $`E`$ with source index set $`\{*\}`$ and target index set $`n`$ given by the following data; below we abbreviate $`O=O_{\mathcal X}`$.

- The level places of $`O`$ are those of $`\mathcal X`$ in full, including the two finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ for the chosen and twist places, the two families of finite places, and the requirement that these places are [conjugate-apart](grh_is_conj_apart.md).
- The sign is $`+1`$ at $`*`$. The space $`W`$ is the [standard definite Hermitian line](grh_std_space_2.md) $`I_1`$, with Gram matrix $`J=(1)`$ over $`E`$ and adelic point $`x=(1)`$ in $`\mathrm{GL}_1(\mathbb A_E)`$. Its Gram identity $`x^{\mathrm H}J_{\mathbb A_E}x=J_{s,\mathbb A}`$, where $`J_{s,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md) for the sign $`s=+1`$, is the identity matrix at every place.
- The inclusion $`u_O\colon\{*\}\hookrightarrow n`$ sends $`*`$ to the basis index picked by the [chosen embedding of the one-point set](grh_chosen_index_emb.md) into $`n`$. This choice is available since $`N>1`$ implies that $`n`$ is nonempty. The numbering satisfies $`\mathrm{ord}_O(*)=0`$.
- For each infinite place $`\tau`$ and each height $`h\in\mathbb N`$, the positive and negative column counts are

  $`\displaystyle k^+_O(\tau,h)=\begin{cases}d(\tau),&h=1,\\0,&h\ne 1,\end{cases} \qquad k^-_O(\tau,h)=0.`$

- The character $`\mu`$ is the character $`\mu`$ of $`\mathcal X`$, a continuous circle-valued character of the norm-one adelic group $`U(1)(\mathbb A_E)`$ that is trivial on its rational points. The integer weight and the tame residue characters are

  $`\displaystyle \mathrm{wt}_O(\tau)=-\left(d(\tau)+\left\lfloor\frac{N}{2}\right\rfloor\right), \qquad \psi_w=\psi^{\mathcal X}_w`$

  for every infinite place $`\tau`$ and every finite place $`w`$, respectively, where $`\psi^{\mathcal X}_w`$ is the tame residue character of $`\mathcal X`$ at $`w`$. Here $`\psi_w`$ is a complex-valued multiplicative character of the residue field at $`w`$, and the weight formula takes the negative in $`\mathbb Z`$ after forming the natural-number sum. The required condition that $`\mu`$ has weight $`\mathrm{wt}_O`$ and tame part $`\psi`$, in the sense of [weight and tame residue characters](grh_has_weight.md), is the weight condition of $`\mathcal X`$. It asserts that $`\{w:\psi_w\ne 1\}`$ is finite and that for every norm-one adele $`u`$ with integral finite part,

  $`\displaystyle \mu(u)=\left(\prod_{\tau}u_\tau^{\mathrm{wt}_O(\tau)}\right)\left(\prod_{w:\,\psi_w\ne 1}\psi_w(\mathrm{red}_w u)\right),`$

  where the first product runs over all infinite places and $`\mathrm{red}_w u`$ is the reduction of the finite component at $`w`$.
- The requirement that $`\psi_w=1`$ off the level places is the condition of $`\mathcal X`$ that its character is unramified outside its level places: $`\psi_w=1`$ for every finite place outside the union of the chosen and twist places. The rank inequality is the condition $`1< N`$ of $`\mathcal X`$, giving $`|\{*\}|=1< N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L101-L103)

```lean
/-- The data `AuxPair` attached to X: W is the definite line I_1, and the weight has one row of
length dg τ at each τ. -/
noncomputable abbrev LValueData.auxPair (X : LValueData E n) := AuxPair.mk _ 1 (stdSpace ..)
    (@chosenIndexEmb n (Fintype.card_pos_iff.1 X.one_lt_card.le)) 0 (Pi.single 1 <|
  X.jetDeg ·) 0 _ _ _ X.hasWeight X.unramified X.one_lt_card
```
