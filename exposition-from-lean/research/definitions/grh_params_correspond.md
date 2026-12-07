---
type: definition
title: "Correspondence of doubled Harish-Chandra parameters at every infinite place"
status: draft
depends_on: [grh_is_match_2, grh_fock_dual_pair_std]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ParamsCorrespond"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "47-47"
  statement_hash: "2fe92847d2d2"
  proof_hash: "5f40e38cae06"
uses_definitions: []
---

## Statement

Let $`E`$ be a field, write $`V_E^\infty`$ for its set of infinite places, and let $`N,N'`$ be finite index sets. Take $`\gamma,\gamma':V_E^\infty\to\mathbb Z`$, $`l:V_E^\infty\to(N\to\mathbb Z)`$, $`l':V_E^\infty\to(N'\to\mathbb Z)`$, and sign functions $`s:N\to\mathbb Z^\times`$ and $`t:N'\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{-1,1\}`$. We say that $`l`$ and $`l'`$ correspond (for $`s,t,\gamma,\gamma'`$) if, for every $`w\in V_E^\infty`$, the parameters $`(l'(w),-l(w))`$ are [matched](grh_is_match_2.md) for the [standard Fock dual pair](grh_fock_dual_pair_std.md) $`T_w=T^{\mathrm{std}}_{\gamma(w),-\gamma'(w)}`$ for the sign vectors $`(t,s)`$. The negation of $`l(w)`$ is pointwise.

Write $`a=|N'|`$ and $`b=|N|`$. The data $`T_w`$ have row index set $`N'`$ with signs $`t`$, column index set $`N`$ with signs $`s`$, oscillator sign $`+1`$, and integer weights $`\gamma(w)`$ and $`-\gamma'(w)+a`$. The variables are indexed by $`N'\times N`$ via the identity bijection. Thus the doubled centred parameters for the row and column vectors are respectively

```math
X_w(r)=l'(w)(r)-2\gamma(w)+b,\qquad
Y_w(c)=-l(w)(c)+2\gamma'(w)-a.
```

A row $`r\in N'`$ and column $`c\in N`$ are matched at $`w`$ exactly when

```math
X_w(r)=-Y_w(c)\qquad\text{and}\qquad |a-b|< t(r)s(c)X_w(r).
```

At each $`w`$, the four requirements of the matching condition are all of the following, with $`h=500(a+b)^3`$.

- The row vector $`l'(w)`$ is injective. For every $`r\in N'`$, $`l'(w)(r)+a-1`$ is even. For every $`r_1,r_2\in N'`$ with $`t(r_1)\ne t(r_2)`$, one has $`2h\le |l'(w)(r_1)-l'(w)(r_2)|`$.
- The column vector $`-l(w)`$ is injective. For every $`c\in N`$, $`-l(w)(c)+b-1`$ is even. For every $`c_1,c_2\in N`$ with $`s(c_1)\ne s(c_2)`$, one has $`2h\le |(-l(w)(c_1))-(-l(w)(c_2))|`$.
- For every row $`r\in N'`$, there exists a column $`c\in N`$ matched to it at $`w`$, or $`|X_w(r)|< a-b`$.
- For every column $`c\in N`$, there exists a row $`r\in N'`$ matched to it at $`w`$, or $`|Y_w(c)|< b-a`$.

The two gap bounds are real inequalities. The parity expressions, centred parameters, matching inequalities, and differences $`a-b`$ and $`b-a`$ in the last two conditions use integer arithmetic.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L47-L47)

```lean
/-- The parameters l (signs s) and l' (signs t) correspond: at each infinite place w, l'_w and
−l_w match for signs t, s and weights γ_w, −γ'_w (`IsMatch`). -/
def ParamsCorrespond s t := ∀ w, IsMatch (.std t s (γ w) (-γ' w)) (l' w) (-l w)
```
