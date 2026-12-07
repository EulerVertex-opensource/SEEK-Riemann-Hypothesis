---
type: lemma
title: "Theta correspondence for Harish–Chandra parameters with all signs positive"
status: draft
source:
  kind: note
depends_on: [grh_has_gap, grh_exists_decr_position_eq, grh_diagram_weight_apply]
uses_definitions: [grh_is_hc_param_2, grh_is_lift_weight, grh_params_correspond, grh_pair_sign, grh_hc_parameter, grh_centred_param, grh_is_match_2, grh_fock_dual_pair_std, grh_fock_dual_pair_swap, grh_is_matched_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam.paramsCorrespond_iff"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "39-51"
  statement_hash: "21132c90ab1d"
  proof_hash: "7e61d7d21a10"
---

## Statement

Let $`E`$ be a number field, let $`n,n'`$ be finite index sets of cardinalities $`N,M`$, respectively, and write $`W`$ for the set of infinite places of $`E`$. Let $`\kappa\colon W\to(\mathbb N\to\mathbb N)`$, $`l\colon W\to(n\to\mathbb Z)`$, $`l'\colon W\to(n'\to\mathbb Z)`$, and $`e_a,e_b,e_c\colon W\to\mathbb Z`$. For a rank $`K`$, put
```math
H_{K,e}(w,p)=2\left(e(w)+\sum_{p< h< K}\kappa(w,h)\right)+K-1-2p,
```
the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`K`$, where $`p,h`$ are natural numbers and the arithmetic outside the sum is in $`\mathbb Z`$. For a vector family indexed by a finite set of cardinality $`K`$, the condition that it is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$ means that at every $`w`$ the vector is injective and each coordinate equals $`H_{K,e}(w,p)`$ for some $`p< K`$.

Assume that $`l`$ is twice the Harish–Chandra parameter of $`(\kappa,e_c)`$ and that $`(\kappa,e_b,e_c)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`n'`$. The latter says that $`N< M`$ and, for every $`w\in W`$, $`\kappa(w,h)=0`$ for every natural number $`h`$ with $`N< h< M`$ and $`e_c(w)=e_b(w)+\kappa(w,N)`$. Then $`l`$ and $`l'`$ [correspond](../definitions/grh_params_correspond.md) for the weights $`e_a,e_b`$ and signs $`1,1`$ if and only if $`l'`$ is twice the Harish–Chandra parameter of $`(\kappa,e_a)`$. Here both sign vectors in the correspondence are constantly $`+1`$.

## Proof

Fix $`w\in W`$ and suppress it in the notation. Set $`d=M-N>0`$ and $`S_K(p)=\sum_{p< h< K}\kappa(w,h)`$. By [the coordinate formula for the diagram weight](grh_diagram_weight_apply.md) and the definition of the integer Harish–Chandra parameter, these are the sums that occur in $`H_{K,e}`$. For $`p< N`$, the indices in $`S_M(p)`$ beyond those in $`S_N(p)`$ consist of $`N`$ and the heights strictly between $`N`$ and $`M`$. The vanishing hypothesis therefore gives $`S_M(p)=S_N(p)+\kappa(w,N)`$. For $`N\le p< M`$, every term in $`S_M(p)`$ has height strictly between $`N`$ and $`M`$, so $`S_M(p)=0`$. Define $`X_p=H_{M,e_a}(w,p)-2e_a(w)+N`$ for $`p< M`$. Then
```math
X_p=M+N-1-2p+2S_M(p).
```
For $`p< N`$, the sum identity and the formula for $`e_c`$ give
```math
X_p=H_{N,e_c}(w,p)-2e_b(w)+M\ge d+1.
```
The inequality uses $`p\le N-1`$ and $`S_M(p)\ge 0`$. For $`N\le p< M`$, we have $`X_p=M+N-1-2p`$, so $`1-d\le X_p\le d-1`$.

Unfold the correspondence at $`w`$. Its [matching](../definitions/grh_is_match_2.md) condition uses rows $`r\in n'`$ with vector $`l'(w,\cdot)`$ and columns $`c\in n`$ with vector $`-l(w,\cdot)`$. The data of the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) have sign $`+1`$ and integer shifts $`e_a(w)`$ and $`-e_b(w)+M`$. Thus the [centred parameter](../definitions/grh_centred_param.md) of the pair and of its [swap](../definitions/grh_fock_dual_pair_swap.md) give the row and column values
```math
\xi_r=l'(w,r)-2e_a(w)+N,\qquad \xi'_c=-l(w,c)+2e_b(w)-M.
```
All sign factors in the definition of a [matched row and column](../definitions/grh_is_matched_pair.md) are $`+1`$, so a pair is matched exactly when $`\xi_r=-\xi'_c`$ and $`\xi_r>d`$. Besides the two gap conditions, matching requires each row to have a matched column or satisfy $`|\xi_r|< d`$, and each column to have a matched row or satisfy $`|\xi'_c|<-d`$. The latter inequality is impossible. In each gap condition, the requirement comparing entries of unequal sign is vacuous. The remaining requirements are injectivity and evenness of every entry plus the cardinality of its index set minus one.

Suppose first that the parameters correspond. The row gap condition makes $`l'(w,\cdot)`$ injective and makes $`l'(w,r)+M-1`$ even for every $`r`$. Fix a row $`r`$. If it has a matched column $`c`$, the hypothesis on $`l`$ gives $`p< N`$ with $`l(w,c)=H_{N,e_c}(w,p)`$. The matching equality and the sum identity give $`\xi_r=-\xi'_c=X_p`$, hence $`l'(w,r)=H_{M,e_a}(w,p)`$. If the row satisfies $`|\xi_r|< d`$, then $`\xi_r\equiv M+N-1\pmod 2`$. Thus $`p=(M+N-1-\xi_r)/2`$ is an integer, with exact division. The bounds $`1-d\le \xi_r\le d-1`$ give $`N\le p\le M-1`$, so $`p`$ is a valid natural-number index. Since $`S_M(p)=0`$, we have $`X_p=M+N-1-2p=\xi_r`$, which again gives $`l'(w,r)=H_{M,e_a}(w,p)`$. This proves the required Harish–Chandra parameter condition at every place.

Conversely, suppose $`l'`$ is twice the Harish–Chandra parameter of $`(\kappa,e_a)`$. [Every gap bound holds for all-positive Harish–Chandra parameters](grh_has_gap.md), which gives the row gap condition and the gap condition for $`l(w,\cdot)`$ at the required bound. Since the gap condition is preserved by negation, this gives the column gap condition for $`-l(w,\cdot)`$. For any row $`r`$, choose $`p< M`$ with $`l'(w,r)=H_{M,e_a}(w,p)`$, so $`\xi_r=X_p`$. If $`p< N`$, [the realization of each decreasing position in a Harish–Chandra parameter](grh_exists_decr_position_eq.md) applied to $`l`$ gives a column $`c`$ with $`l(w,c)=H_{N,e_c}(w,p)`$. Then $`\xi_r=-\xi'_c=X_p>d`$, giving a matched pair. If $`N\le p< M`$, the bounds on $`X_p`$ give $`|\xi_r|< d`$. Finally, for any column $`c`$, choose $`p< N`$ with $`l(w,c)=H_{N,e_c}(w,p)`$. Since $`p< M`$, the realization of decreasing positions applied to $`l'`$ gives a row $`r`$ with $`l'(w,r)=H_{M,e_a}(w,p)`$. Again $`\xi_r=-\xi'_c=X_p>d`$. These conditions give the matching at every $`w`$, hence the parameters correspond.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L39-L51)

```lean
/-- Theta correspondence of definite spaces of ranks n < n': if the diagrams κ fit and l is the
parameter of the weight (κ, ec), then l and l' match for a lift with weights ea, eb exactly when l'
is the parameter of (κ, ea). -/
lemma IsHCParam.paramsCorrespond_iff [NumberField E] [Fintype n] [Fintype n'] {κ : InfinitePlace E →
  _} {l : NumberField.InfinitePlace E → n → ℤ} {l' : NumberField.InfinitePlace E → n' → ℤ} {ea eb
  ec : NumberField.InfinitePlace E → ℤ} (h : IsHCParam κ ec l) (F : IsLiftWeight n n' κ eb ec) :
  ParamsCorrespond (n := n) (n' := n') ea eb l l' 1 1 ↔ IsHCParam κ ea l' := by
  have z w p := (Finset.sum_subset (f :=
    κ w) (Finset.Ioc_subset_Ioo_right (a := p) F.2.1) (by grind [IsLiftWeight])).symm
  use fun m w ↦ ⟨?_, fun r ↦ ((m w).3 r).elim (fun ⟨c, _⟩ ↦ ((h w).2 c).imp ?_) fun _ ↦ ⟨(ea w +
    (card n' - l' w r) / 2).toNat, ?_⟩⟩, fun h' w ↦ ⟨h'.hasGap .., (h.hasGap ..).neg, fun r ↦
    ((h' w).2 r).elim fun p _ ↦ (lt_or_ge p _).imp (h.exists_decrPosition_eq w · |>.imp ?_) ?_,
    fun c ↦ .inl (((h w).2 c).elim fun _ a ↦ (h'.exists_decrPosition_eq w (a.1.trans F.2.1)).imp
    ?_)⟩ <;> simp_all only [pairSign, hcParameter, IsMatchedPair, FockDualPair.centredParam,
    diagramWeight_apply, Pi.neg_apply, Pi.one_apply, Units.val_one, mul_one, IsLiftWeight] <;> grind
    [Finset.sum_Ioo_add_eq_sum_Ioc, Finset.Ioc_eq_empty, IsMatch, HasGap, ParamsCorrespond]
```
