---
type: definition
title: "Existence of a row with universal normalized trace compatibility"
status: draft
depends_on: [grh_is_row_2, grh_rank_diff, grh_aux_pair_2, grh_aux_pair_lifts, grh_attached, grh_normalised_rep, grh_data_tame_char, grh_padic_iso, grh_form_v, grh_aux_pair_a, grh_has_weight_to_algebraic, grh_inv_avatar, grh_aut_char, grh_avatar, grh_chi_one_inv, grh_cyc_char, grh_data_2, grh_fin_place, grh_has_hecke_poly_at, grh_parameters_2, grh_the_prime, grh_cyc_inv]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HasRow"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "108-110"
  statement_hash: "83483dc8e1c5"
  proof_hash: "e8b7eaff236b"
uses_definitions: []
---

## Statement

We say that $`R`$ is a compatible row for $`(O,z)`$ if $`R`$ satisfies the row conditions for some collection of integer jumps and every attached representation of an eigenform lifting $`z`$, on any auxiliary pair with the prescribed tame character twist, satisfies the following trace identity.

Fix a prime $`\ell`$, data $`D`$ for parameters $`P`$, the [chosen field isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$, finite index sets $`r,n`$, and an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`(E,r,n)`$, where $`E`$ is the CM field of $`D`$. Put $`K=\overline{\mathbb Q}_\ell`$, let $`G=G_E`$ be the absolute Galois group of $`E`$, and let $`d=|n|-|r|`$. Here $`|r|<|n|`$ is part of the auxiliary-pair data, so the natural-number subtraction defining $`d`$ agrees with ordinary subtraction. Let $`R\in\mathrm{Hom}(G_E,\mathrm{GL}_r(\overline{\mathbb Q}_\ell))`$ be an $`\ell`$-adic Galois representation and let $`z`$ assign to each finite place of $`E`$ a sequence of complex numbers. Write $`\mathcal M(\mathbb Z)`$ for the set of finite multisets of integers, $`\Sigma_f`$ for the set of finite places of $`E`$, and $`\mu_V`$ for the character $`\mu`$ of an auxiliary pair $`V`$. Then the definition is
```math
\begin{aligned}
R\text{ is a compatible row for }(O,z)\quad\Longleftrightarrow\quad
&\bigl(\exists\,\tau:(E\hookrightarrow\mathbb C)\to\mathcal M(\mathbb Z),\;
 R\text{ satisfies the row conditions for }(D,d,\tau)\bigr)\\
&\land\;\forall\,\vartheta,\;
 \forall\,V,\;
 \forall\,y\in\mathcal F_V,\\
&\qquad\forall\,H:\Sigma_f\to\mathbb C[X],\;
 \forall\,S:G\to\mathrm{GL}_{n}(K)\text{ a group homomorphism},\\
&\qquad \mu_V=\mu_O\,\vartheta_{\mathrm{aut}}
 \;\Longrightarrow\;\mathrm{Lifts}_V(y,z)
 \;\Longrightarrow\;y\text{ is an eigenform for }H\\
&\qquad\Longrightarrow\;\mathrm{Attached}_{\ell,\iota_\ell}(H,S)
 \;\Longrightarrow\;\forall g\in G,\\
&\qquad\qquad
 \mathrm{tr}\bigl(S^{\mathrm{norm}}_V(g)\bigr)
 =\psi_{\vartheta,\iota_\ell}(g)\mathrm{tr}(R(g))
   +\sum_{e=0}^{d-1}\chi_{\ell,K}^{-1}(g)^e.
\end{aligned}
```
Here $`\vartheta`$ ranges over the [tame characters](grh_data_tame_char.md) of $`D`$, with underlying automorphic character $`\vartheta_{\mathrm{aut}}`$; $`V`$ ranges over the auxiliary pairs for $`(E,r,n)`$; and $`\mathcal F_V`$ is the [space of algebraic forms on the definite target](grh_form_v.md) of $`V`$. Embeddings are unital ring homomorphisms. The predicates are the [row conditions](grh_is_row_2.md), taken with representation index set $`r`$, the [spherical Hecke condition](grh_aux_pair_lifts.md) $`\mathrm{Lifts}`$, the eigenform condition, and the [attachment](grh_attached.md) $`\mathrm{Attached}_{\ell,\iota_\ell}`$. The eigenform condition for $`y`$ requires its underlying form $`f_y`$ to be nonzero. It also requires a finite set $`B\subseteq\Sigma_f`$ such that every place $`w\in\Sigma_f\setminus B`$ of prime absolute norm is split ($`\overline w\ne w`$) and $`f_y`$ [has Hecke polynomial](grh_has_hecke_poly_at.md) $`H(w)`$ at $`w`$. The existentially quantified $`\tau`$ belongs only to the first conjunct. The sum is over the natural numbers $`0\le e< \Delta_V=d`$, where $`\Delta_V`$ is the [rank difference](grh_rank_diff.md) of $`V`$. Traces are those of the underlying matrices. The [normalized representation](grh_normalised_rep.md) is the scalar twist
```math
S^{\mathrm{norm}}_V(g)=\chi_{V,\ell}^{-1}(g)\,S(g),
\qquad
\chi_{V,\ell}^{-1}
=\text{the }\ell\text{-adic avatar of }\bigl(a_V^{-1}\bigr)^{\mathrm{alg}}_{-|r|,0},
```
where $`a_V`$ is the [source character](grh_aux_pair_a.md) of $`V`$ and $`(a_V^{-1})^{\mathrm{alg}}_{-|r|,0}`$ is the [algebraic Hecke character](grh_has_weight_to_algebraic.md) attached to its inverse weight datum. The scalar $`\psi_{\vartheta,\iota_\ell}(g)`$ is the [avatar of the inverse weight-zero character](grh_inv_avatar.md), viewed in $`K`$; $`\chi_{\ell,K}^{-1}`$ is the inverse cyclotomic character with values likewise viewed in $`K`$. In the attachment condition, the comparison map is the identity on $`G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L108-L110)

```lean
def HasRow := (∃ τ, IsRow (n := r) D O.rankDiff τ R) ∧ ∀ {ϑ : D.TameChar} {V : AuxPair _ r n} {y H
  S}, V.μ = O.μ * ϑ.toAutChar → V.Lifts y z → IsEigenform y H → Attached H S → ∀ g, (normalisedRep V
  S g).1.trace = ϑ.invAvatar g * (R g).1.trace + ∑ e ∈ .range V.rankDiff, cycInv ℓ _ _ g ^ e
```
