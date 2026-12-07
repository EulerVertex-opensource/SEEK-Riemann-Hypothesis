---
type: lemma
title: "Frobenius values of the inverse normalizing character away from ℓ"
status: draft
source:
  kind: note
depends_on: [grh_exists_local_artin_eq, grh_avatar_local_artin, grh_char_unramified_at_to_algebraic]
uses_definitions: [lib_algebraic_hecke_character, grh_aux_pair_2, grh_data_e, grh_chi_one_inv, grh_aux_pair_a, grh_frob_value, grh_space_char, grh_has_weight_to_algebraic, grh_at_unif, grh_parameters_2, grh_data_2, grh_closure_place, grh_fin_place, grh_is_frob_2, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chiOneInv_spec"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "73-79"
  statement_hash: "3f8b2826abf0"
  proof_hash: "05d4907d6e63"
---

## Statement

Let $`\ell`$ be a prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`E`$ be the CM field of $`D`$, with its chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`r,n`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ on $`r`$ and $`n`$. Write $`R=\#r`$ for the rank of its space $`W`$ and $`R_-`$ for the number of indices in $`r`$ with sign $`-1`$. Let $`\upsilon`$ be the splitting character from the Weil data of $`E`$, let $`a_O=(\upsilon|_{U(1)(\mathbb A_E)})^{R_-}`$, and put $`\chi=\mathrm{bc}(a_O)\upsilon^{-R}`$, where $`\mathrm{bc}(a_O)(x)=a_O(x/\bar x)`$.

Let $`w`$ be a finite place of $`E`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$. Let $`A`$ be a valuation subring of $`\Omega`$ whose maximal ideal contracts to $`w`$ in $`\mathcal O_E`$, and assume $`\ell\notin w`$. Put $`q_w=\#(\mathcal O_E/w)`$. Let $`k\in\mathbb N`$ and $`s\in\mathrm{Gal}(\Omega/E)`$. Suppose $`s^{-1}`$ stabilizes $`A`$ and induces $`x\mapsto x^{q_w^k}`$ on its residue field. If $`\varpi_w`$ is the chosen uniformizer and $`I_w(x)`$ is the finite idele with component $`x`$ at $`w`$ and $`1`$ elsewhere, set $`\nu_w=\chi_f(I_w(\varpi_w))(\sqrt{q_w})^R`$, where $`\chi_f`$ is the finite part of $`\chi`$ and the square root is taken in $`\mathbb R`$ and viewed in $`\mathbb C`$. Then, as an equality in $`\overline{\mathbb Q}_\ell`$,

```math
\chi_{O,\ell}^{-1}(s)=\bigl(\iota_\ell(\nu_w^{-1})\bigr)^k.
```

Here $`\chi_{O,\ell}^{-1}`$ is the $`\ell`$-adic [normalizing character](../definitions/grh_chi_one_inv.md) of $`O`$: the $`\ell`$-adic avatar of the [algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md) $`(a_O^{-1})^{\mathrm{alg}}_{-R,0}`$ attached to $`a_O^{-1}`$ with integer parameters $`-R`$ and $`0`$. Its unit-valued output is viewed in the field.

## Proof

Write $`\Theta=(a_O^{-1})^{\mathrm{alg}}_{-R,0}`$ for the algebraic Hecke character defining $`\chi_{O,\ell}^{-1}`$, and normalize $`\mathrm{ord}_w`$ by $`\mathrm{ord}_w(\varpi_w)=1`$. In the construction of $`\Theta`$, the unitary Hecke character for the parameters $`-R,0`$ is $`\mathrm{bc}(a_O^{-1})(\upsilon^{-R})^{-1}=\chi^{-1}`$, since base change is multiplicative. The integer parameter passed to the [algebraic Hecke character obtained by twisting by the finite idele modulus](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md) is $`2\cdot 0-(-R)=R`$. The local evaluation formula for that twisted character, whose multiplicative valuation has logarithm $`-\mathrm{ord}_w`$, therefore gives, for every $`x\in E_w^\times`$,

```math
\Theta_f(I_w(x))=\chi_f(I_w(x))^{-1}(\sqrt{q_w})^{-R\mathrm{ord}_w(x)}.
```

In particular, $`\Theta_f(I_w(\varpi_w))=\nu_w^{-1}`$. These values are nonzero because the Hecke characters take values in units and $`q_w>0`$.

To see that $`\Theta_f`$ is unramified at $`w`$, take $`u\in\mathcal O_{E_w}^{\times}`$ and let $`t`$ be $`I_w(u)`$ with all infinite components set to $`1`$. Both $`t`$ and $`t/\bar t`$ have unit components at every finite place and infinite components equal to $`1`$. Indeed, conjugation carries the local unit group at $`w`$ to that at the conjugate place. The defining property of the splitting character on such ideles now gives $`\upsilon(t)=\upsilon(t/\bar t)=1`$. Since $`t/\bar t`$ is a norm-one idele, $`a_O(t/\bar t)=\upsilon(t/\bar t)^{R_-}=1`$. Thus $`\chi_f(I_w(u))=1`$, and the local evaluation formula gives $`\Theta_f(I_w(u))=1`$ as well. This says that $`\Theta_f`$ is unramified at $`w`$.

By [the realization of inverse Frobenius powers at a prescribed valuation](grh_exists_local_artin_eq.md), there is $`z\in E_w^\times`$ with $`\mathrm{ord}_w(z)=k`$ whose local Artin image is the class of $`s`$ in the topological abelianization of the decomposition group of $`A`$. This is the reciprocity convention of that lemma when the residue action is specified for $`s^{-1}`$. Since $`\ell\notin w`$, [the evaluation of an avatar on a local Artin class](grh_avatar_local_artin.md) evaluates the avatar at $`s`$ as $`\iota_\ell(\Theta_f(I_w(z)))`$. Since an unramified finite idele character is determined locally by its value on a uniformizer, the latter finite-idele character value before applying $`\iota_\ell`$ is $`\Theta_f(I_w(\varpi_w))^k`$. Substituting $`\Theta_f(I_w(\varpi_w))=\nu_w^{-1}`$ and using that $`\iota_\ell`$ preserves powers gives the required equality. The same calculation includes $`k=0`$, when $`z`$ is a local unit and both sides equal $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L73-L79)

```lean
/-- Let A lie over w ∤ ℓ and let s⁻¹ act on the residue field of A as the (Nw)^k-th power. Then
`chiOneInv` sends s to ι(ν_w)^{−k}, ν_w the scalar `AutChar.frobValue` for υ^{r₋} and the
rank of W. -/
lemma chiOneInv_spec {O : AuxPair D.E r n} {w : FinPlace _} {A : ClosurePlace} (a :
  IsPlaceOver A w) (l : ↑ℓ ∉ w.1) k {s} (h :
  IsFrob A (w.q ^ k) s⁻¹) : chiOneInv O s = ιℓ (O.a.frobValue r w)⁻¹ ^ k := by
  choose z _ e using a.exists_localArtin_eq h k
  simp [avatar_localArtin _ a _ e, ↓CharUnramifiedAt.apply_locIdele_eq_zpow _ z, *, frobValue,
    AutChar.spaceChar, HasWeight.toAlgebraic,
    HeckeChar.atUnif, ↓HasWeight.charUnramifiedAt_toAlgebraic]; ring
```
