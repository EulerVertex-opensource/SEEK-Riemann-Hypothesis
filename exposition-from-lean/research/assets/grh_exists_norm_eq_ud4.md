---
type: lemma
title: "Norms of conjugation-invariant integral finite adelic units"
status: draft
source:
  kind: note
depends_on: [lib_unramified_norm_units_surjective, lib_cyclotomic_cm_extension_unramified, grh_of_skew]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_norm_eq_Ô"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "91-94"
  statement_hash: "eef282c7846b"
  proof_hash: "daa71fae49b2"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity, and write $`\mathbb A_{E,f}`$ for its ring of finite adeles. For each finite place $`w`$, let $`E_w`$ be the completion and $`v_w`$ its multiplicative valuation. Let $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ be the subring of adeles integral at every finite place. Write $`\overline{a}`$ for the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation on $`E`$. If $`u=(u_w)_w\in\mathbb A_{E,f}`$ satisfies $`\overline u=u`$ and $`v_w(u_w)=1`$ for every finite place $`w`$, then there exists $`x\in\widehat{\mathcal O}_E^\times`$ such that
```math
\overline{x}\,x=u
```
in $`\mathbb A_{E,f}`$, with $`x`$ viewed as a finite adele.

## Proof

Let $`F`$ be the maximal real subfield of $`E`$. First, $`E/F`$ is unramified at every finite prime. If $`\zeta\in E`$ is a primitive $`5040`$th root of unity, then $`\zeta+\zeta^{-1}\in F`$ and $`E=F(\zeta)`$, since $`[E:F]=2`$ and $`\zeta`$ is not real. Thus $`E/F`$ is the base change of $`\mathbb Q(\zeta)/\mathbb Q(\zeta)^+`$, which is unramified at all finite primes by [the cyclotomic CM extension at a level that is not a prime power](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_cm_extension_unramified.md), because $`4\mid5040`$ and $`5040`$ is not a prime power. Unramifiedness is preserved under base change.

Hence every finite place $`v`$ of $`F`$ is either inert or split in $`E`$. If $`v`$ is inert, there is one place $`w=\overline w`$ above it, $`E_w/F_v`$ is an unramified quadratic extension, and the involution acts on the component at $`w`$ by the nontrivial automorphism of $`E_w/F_v`$. If $`v`$ splits, there are two places $`w\ne\overline w`$ above it, $`E_w=E_{\overline w}=F_v`$, and the involution swaps the two components: $`(\overline a)_w=a_{\overline w}`$ and $`(\overline a)_{\overline w}=a_w`$. In both cases the involution of $`\mathbb A_{E,f}`$ is computed place by place over $`F`$.

We construct $`x`$ one place of $`F`$ at a time; this is where [the surjectivity of the norm on units](../library/serre_local_fields/assets/lib_unramified_norm_units_surjective.md) enters. That result is local, and the statement assembles it over all finite places and expresses it through the involution of $`\mathbb A_{E,f}`$.

If $`v`$ is inert, $`\overline u=u`$ gives $`u_w\in F_v`$, and $`v_w(u_w)=1`$ makes it a unit of $`F_v`$. By the cited result there is a unit $`x_w`$ of $`E_w`$ with $`\overline{x_w}\,x_w=\mathrm{N}_{E_w/F_v}(x_w)=u_w`$. If $`v`$ splits, put $`x_w=u_w`$ and $`x_{\overline w}=1`$. Both are units, and $`(\overline xx)_w=x_{\overline w}x_w=u_w`$, while $`(\overline xx)_{\overline w}=x_wx_{\overline w}=u_w=u_{\overline w}`$, the last equality because $`\overline u=u`$.

The family $`x=(x_w)_w`$ has a unit component at every finite place. So $`x`$ and $`x^{-1}`$ lie in $`\widehat{\mathcal O}_E`$, that is, $`x\in\widehat{\mathcal O}_E^\times`$, and $`\overline x\,x=u`$ holds at every place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L91-L94)

```lean
/-- For stably unramified CM E, every conjugation-invariant finite adele u that is a local unit
at every finite place is the norm x̄ x of a unit x of Ô. -/
lemma exists_norm_eq_Ô {u} (hu : star u = u) (h : ∀ w, Valued.v (u w) = 1) : ∃ x : (Ô E)ˣ,
  star x.1.1 * x = u := by simpa [Finset.range, Subtype.ext_iff] using! ((IsTameAtLevel.of_skew
  (by bound) exists_isUnit_sub_star_Ohat.choose_spec (starRingEnd _).map_one).exists_norm
  (.inr isProfiniteRing_intAdeles) (isUnit_Ô (x := ⟨u, by grind [mem_Ô]⟩).2 h) (Subtype.ext hu))
```
