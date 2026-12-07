---
type: lemma
title: "Injective endomorphisms preserve the finite-place valuations of the relative different generator"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_spec, grh_is_primitive_root_zeta_int]
uses_definitions: [grh_parameters_e, grh_rel_different_gen, grh_zeta_int, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.valuation_map_relDifferentGen"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "192-196"
  statement_hash: "332a7b871e91"
  proof_hash: "bc572f385f53"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 0\rfloor`$ is read as $`0`$. Set $`K=\mathbb Q(i\sqrt d)`$ and let $`E=E(P,s)`$ be the $`N_1`$-th cyclotomic field over $`K`$. Write $`R=\mathcal O_E`$, let $`\zeta\in R`$ be the [chosen primitive](../definitions/grh_zeta_int.md) $`N_1`$-th root of unity, and put $`\delta=\delta_{E/K}=\Phi_{N_1}'(\zeta)`$, the [relative different generator](../definitions/grh_rel_different_gen.md), with $`\Phi_{N_1}`$ viewed as a polynomial over $`R`$.

For every injective ring endomorphism $`f\colon R\to R`$ and every finite place $`w`$ of $`E`$, the multiplicative $`w`$-adic valuation on $`E`$ satisfies

```math
v_w\bigl(f(\delta)\bigr)=v_w(\delta),
```

where both arguments are viewed in $`E`$ via the canonical inclusion $`R\hookrightarrow E`$.

## Proof

Since [the chosen cyclotomic root remains primitive in the ring of integers](grh_is_primitive_root_zeta_int.md), $`\zeta`$ has multiplicative order $`N_1`$. For each positive integer $`m`$, we have $`f(\zeta)^m=f(\zeta^m)`$, and injectivity together with $`f(1)=1`$ gives $`f(\zeta)^m=1`$ if and only if $`\zeta^m=1`$. Thus $`f(\zeta)`$ is also primitive of order $`N_1`$.

The polynomial $`\Phi_{N_1}`$ over $`R`$ is the image of the integral cyclotomic polynomial under the canonical coefficient map $`\mathbb Z\to R`$. Since $`f`$ fixes the image of $`\mathbb Z`$, it fixes the coefficients of $`\Phi_{N_1}`$. Formal differentiation commutes with coefficient maps. Applying $`f`$ to a polynomial evaluation maps the coefficients by $`f`$ and evaluates at the image of the argument. Consequently,

```math
f(\delta)=\Phi_{N_1}'\bigl(f(\zeta)\bigr).
```

Apply [the fact that the cyclotomic derivative generates the relative different](grh_rel_different_spec.md) first to $`\zeta`$ and then to $`f(\zeta)`$. Its principal-ideal identity gives

```math
(\delta)=\mathfrak D_{E/K}=(f(\delta))
```

in $`R`$. Thus there are $`a,b\in R`$ with $`f(\delta)=a\delta`$ and $`\delta=b f(\delta)`$. A finite place is a nonzero prime ideal of $`R`$, and its multiplicative valuation on $`E`$ takes values at most $`1`$ on $`R`$. Indeed, it assigns a nonzero element of $`R`$ a value given by the nonnegative exponent of that prime in the element's principal ideal, using a uniformizer value less than $`1`$, and assigns $`0`$ to zero. Hence multiplicativity gives

```math
v_w(f(\delta))=v_w(a)v_w(\delta)\le v_w(\delta),
\qquad
v_w(\delta)=v_w(b)v_w(f(\delta))\le v_w(f(\delta)).
```

The two inequalities prove the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L192-L196)

```lean
/-- For every injective ring endomorphism φ of 𝓞_E and every finite place w of E, the elements
φ(P'(ζ)) and P'(ζ) have the same w-adic valuation, where P'(ζ) = `Parameters.relDifferentGen`
generates the different of E/K. -/
lemma Parameters.valuation_map_relDifferentGen (f : _ →+* 𝓞 (P.E s)) (h : (⇑f).Injective) (w :
  FinPlace (P.E s)) : w.valuation _ (f (P.relDifferentGen s)).val =
  w.valuation _ (P.relDifferentGen s).val := by simp [↓valuation_of_algebraMap, intValuation_def,
  ← span_singleton_eq_bot, ← eval_map_apply, ← derivative_map, relDifferent_spec,
  isPrimitiveRoot_zetaInt.map_of_injective h, isPrimitiveRoot_zetaInt]
```
