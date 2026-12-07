---
type: definition
title: "Auxiliary pair attached to a tame character and an index"
status: draft
depends_on: [grh_aux_pair_2, grh_space_w, grh_data_t, grh_signs_w, grh_data_w, grh_data_level_places, grh_basis_number, grh_row_parameter, grh_lift_char, grh_lift_tame_part, grh_data_tame_char, grh_row_index, grh_chosen_place, grh_data_chosen, grh_is_conj_apart, grh_signed_space, grh_norm_neg_one_idele, grh_space_2, grh_std_form_2, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.auxPair"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "125-130"
  statement_hash: "a058f87d4d2f"
  proof_hash: "d6385fcdca8e"
uses_definitions: []
---

## Statement

Let $`P`$ be parameters, $`D`$ admissible data for $`P`$, $`\vartheta`$ a [weight-zero tame character](grh_data_tame_char.md) for $`D`$, and $`j\in\mathbb N`$. We write $`O=O_{\vartheta,j}`$ for the [auxiliary pair](grh_aux_pair_2.md) with the following level data, signed space, embedding, ordering, column counts, and character.

Write $`E`$ for the CM field of $`D`$, $`R=I_Y`$ for the [row index set](grh_row_index.md), $`r`$ for the row rank, $`t=5r`$ for the [natural number](grh_data_t.md) $`t`$ of $`D`$, and $`N=R\sqcup\{0,\ldots,t-1\}`$. Let $`\beta:R\to\{0,\ldots,r-1\}`$ be the [chosen numbering of the basis indices](grh_basis_number.md), the bijection given by an enumeration of $`R`$ using $`|R|=r`$. Write $`a\mathbin{\dot{-}} b=\max(a-b,0)`$ for natural-number subtraction and $`[z]_+=\max(z,0)\in\mathbb N`$ for $`z\in\mathbb Z`$.

The underlying level datum is the datum $`\mathsf P_\vartheta`$ of [level places attached](grh_data_level_places.md) to $`D`$ and $`\vartheta`$. Its chosen index set is $`\bigsqcup_i \mathcal P_i`$, the disjoint union of the sets of [chosen places above](grh_chosen_place.md) $`g_i`$, with the [projection](grh_data_chosen.md) $`(i,w)\mapsto w`$; its twist index set is the finite set of places belonging to the set $`Q`$ of $`\vartheta`$, with the inclusion into the finite places of $`E`$. It is required that the combined chosen and twist places are [conjugate-apart](grh_is_conj_apart.md): the family is injective and $`\overline{w_i}\ne w_{i'}`$ for all indices $`i,i'`$.

The [sign function](grh_signs_w.md) $`\varepsilon=\varepsilon_j:R\to\mathbb Z^\times`$, space $`W`$, and embedding $`\iota:R\hookrightarrow N`$ are
```math
\varepsilon(c)=\begin{cases}-1,&(k+j)\mathbin{\dot{-}}1\le \beta(c),\\1,&\text{otherwise},\end{cases}
\qquad W=W_j=I_{\varepsilon},
\qquad\iota(c)=c\in R\subseteq N,
```
where $`k`$ is the column rank of $`D`$, $`W_j`$ is the [signed diagonal space](grh_space_w.md) at stage $`j`$, and $`I_\varepsilon`$ is the [signed diagonal space](grh_signed_space.md) over $`E`$ with signs $`\varepsilon`$.
In particular, $`W`$ has Gram matrix $`J=\mathrm{diag}(\varepsilon(c))`$ and adelic frame
```math
x=\mathrm{diag}(u_c),\qquad
u_c=\begin{cases}1,&\varepsilon(c)=1,\\\varepsilon_{\mathbb A},&\varepsilon(c)\ne1,\end{cases}
```
where $`\varepsilon_{\mathbb A}`$ is the [chosen idele of norm](grh_norm_neg_one_idele.md) $`-1`$. These are the data of a [Hermitian space with a chosen adelic point](grh_space_2.md), including its identity $`x^{*}J_{\mathbb A_E}x=J_{\varepsilon,\mathbb A}`$, the [standard adelic sign form](grh_std_form_2.md).

The ordering function $`\mathrm{ord}:R\to\mathbb N`$ is
```math
\mathrm{ord}(c)=\begin{cases}\beta(c),&\varepsilon(c)=1,\\(r\mathbin{\dot{-}}1)\mathbin{\dot{-}} \beta(c),&\varepsilon(c)\ne1.\end{cases}
```
Put $`A_\tau(q)=l^{\mathrm{row}}_\tau(q)`$, the [row parameter](grh_row_parameter.md), for $`\tau\in V_E^\infty`$ and $`q\in\mathbb N`$, and let $`w_j(\tau)=w(j,\tau)`$ be the [weight](grh_data_w.md) at $`\tau`$. The two column-count functions $`k^+_O,k^-_O:V_E^\infty\times\mathbb N\to\mathbb N`$ are, for every $`\tau`$ and every $`h\in\mathbb N`$,
```math
k^+_O(\tau,h)=\left[A_\tau(h\mathbin{\dot{-}}1)-\max\left\{A_\tau(h),\left\lfloor\frac t2\right\rfloor-w_j(\tau)\right\}-1\right]_+,
```
```math
k^-_O(\tau,h)=\left[\min\left\{A_\tau((r\mathbin{\dot{-}} h)\mathbin{\dot{-}}1),-w_j(\tau)-\left\lfloor\frac t2\right\rfloor\right\}-A_\tau(r\mathbin{\dot{-}} h)-1\right]_+.
```
Here the row parameters and weights are those of $`D`$; the formulas apply also to $`h=0`$ and $`h>r`$, with the displayed truncated indices. All subtraction inside the square brackets is integer subtraction.

Finally, the automorphic character, weight function, and tame component are
```math
\mu=\mu_j=\mu^0_j\,\vartheta_{\mathrm{aut}}\in\widehat{[U(1)]},
\qquad\mathrm{weight}(\tau)=-w_j(\tau),
\qquad\psi=(\mu_{j,w})_w=\omega^{\,j}\,\psi_\vartheta,
```
where $`\mu_j`$ is the [lift](grh_lift_char.md) of $`\vartheta`$ to a norm-one adelic character, $`\mu^0_j`$ is the indexed norm-one adelic character of $`D`$, $`\vartheta_{\mathrm{aut}}`$ is the underlying automorphic character of $`\vartheta`$, $`(\mu_{j,w})_w`$ is the [lifted tame residue-character family](grh_lift_tame_part.md), $`\omega`$ is the family of residue characters of $`D`$, and $`\psi_\vartheta`$ is the tame part of $`\vartheta`$.
The tame-component product and power are pointwise, with $`j`$ viewed as an integer in the power. It is required that
```math
\mu\text{ has weight }\mathrm{weight}\text{ and tame part }\psi,\qquad
\forall v\in\Sigma_f(E),\quad v\notin \mathrm{places}(\mathsf P_\vartheta)\Longrightarrow\psi(v)=1,
\qquad |R|<|N|,
```
where "has weight" is in the sense of the [weight and tame residue characters of an automorphic character](grh_has_weight.md), $`\Sigma_f(E)`$ is the set of finite places of $`E`$, and $`\mathrm{places}(\mathsf P_\vartheta)`$ is the union of the images of the chosen-place and twist-place maps of $`\mathsf P_\vartheta`$. The weight condition is the known weight of the lift character $`\mu_j`$. The last inequality uses $`t>0`$, which follows since $`t`$ is odd. There is no restriction on the natural-number index $`j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L125-L130)

```lean
def auxPair := AuxPair.mk (D.levelPlaces ϑ) _ (D.spaceW j) (.inl (β := Fin D.t)) (fun c ↦
  ite (D.signsW j c = 1) (D.basisNumber c) (D.r - 1 - D.basisNumber c)) (fun τ h ↦
  (D.rowParameter τ (h - 1) - D.rowParameter τ h ⊔ (D.t / 2 - D.w j τ) - 1).toNat)
  (fun τ h ↦ (D.rowParameter τ (D.r - h - 1) ⊓ (-D.w j τ - D.t / 2) - D.rowParameter τ
  (D.r - h) - 1).toNat) (D.liftChar ϑ j) _ _ D.hasWeight_liftChar (by simp_all [liftTamePart,
  levelPlaces, ϑ.5, range_chosen]) (by simp [D.t_odd.pos])
```
