---
type: definition
title: "Product of chosen joint harmonic polynomials over the infinite places"
status: draft
depends_on: [grh_is_joint_harmonic, grh_fock_dual_pair_std, grh_is_match_2, grh_hc_param_has_gap, grh_is_matched_pair, grh_centred_param, grh_is_joint_highest, grh_is_harmonic, grh_lowest_k_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "jointHarmonic"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "52-54"
  statement_hash: "22809c040aa6"
  proof_hash: "326ec4011076"
uses_definitions: []
---

## Statement

Let $`E`$ be a number field with set of infinite places $`V_E^\infty`$, and let $`n,n'`$ be finite index sets. Take $`\gamma,\gamma'\colon V_E^\infty\to\mathbb Z`$, $`l\colon V_E^\infty\to(n\to\mathbb Z)`$, $`l'\colon V_E^\infty\to(n'\to\mathbb Z)`$, and sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. We write $`P^{\mathrm{harm}}_{l,l'}`$ (with $`\gamma,\gamma',s,t`$ fixed) for the joint harmonic polynomial, a complex multivariate polynomial with variables indexed by $`V_E^\infty\times(n'\times n)`$.

For each $`w\in V_E^\infty`$, let $`T_w=T^{\mathrm{std}}_{\gamma(w),-\gamma'(w)}`$ be the [standard Fock dual pair](grh_fock_dual_pair_std.md) for the sign vectors $`(t,s)`$. Its row indices are $`n'`$, its column indices are $`n`$, and its row and column signs are $`t`$ and $`s`$, respectively. It consists of the sign $`1`$, the integers $`\gamma(w)`$ and $`-\gamma'(w)+|n'|`$, and the identity bijection on $`n'\times n`$. Set $`a=l'(w)`$ and $`b=-l(w)`$, with negation taken pointwise. The condition that a local complex polynomial $`P`$ is [jointly harmonic](grh_is_joint_harmonic.md) for $`(T_w,a,b)`$ has two components.

- The parameters $`(a,b)`$ are [matched](grh_is_match_2.md) for $`T_w`$. This requires that $`a`$ [has gap](grh_hc_param_has_gap.md) $`500(|n'|+|n|)^3`$ and $`b`$ has gap $`500(|n|+|n'|)^3`$. For every row $`r`$, either some column $`c`$ is such that $`r`$ and $`c`$ are [matched](grh_is_matched_pair.md) for $`(T_w,a,b)`$, or $`|\xi_r|<|n'|-|n|`$, where $`\xi_r`$ is the [centred parameter](grh_centred_param.md) of $`a`$ at $`r`$ for $`T_w`$. For every column $`c`$, either some row $`r`$ is matched with $`c`$, or $`|\xi'_c|<|n|-|n'|`$, where $`\xi'_c`$ is the centred parameter of $`b`$ at $`c`$ for $`T_w^{\mathrm{swap}}`$.
- The polynomial $`P`$ is a [joint highest weight vector](grh_is_joint_highest.md): $`P\ne 0`$, $`P`$ is $`K`$-highest for $`b`$ under the swapped row action at weight $`\Lambda(b)`$, $`P`$ is [harmonic](grh_is_harmonic.md) for $`T_w`$, $`P`$ is $`K`$-highest for $`a`$ under the row action at weight $`\Lambda(a)`$, and $`P`$ is harmonic for $`T_w^{\mathrm{swap}}`$. For a parameter vector $`u`$ with sign function $`\varepsilon`$, the [lowest](grh_lowest_k_type.md) $`K`$-type $`\Lambda(u)`$ has entry $`\Lambda_i=(\lambda+\rho)_i-2\rho_{r_\varepsilon}(i)`$ at index $`i`$, where $`(\lambda+\rho)_i`$ is the rounded shift of $`u`$, $`2\rho_{r_\varepsilon}(i)`$ is the signed count for $`u`$, and $`r_\varepsilon(j,k)`$ is the relation $`\varepsilon(j)=\varepsilon(k)`$.

Let $`P_w`$ be a chosen local polynomial that is jointly harmonic for $`(T_w,l'(w),-l(w))`$ whenever such a polynomial exists, and an arbitrary local polynomial otherwise. Let $`\iota_w(r,c)=(w,(r,c))`$, and write $`\iota_{w,*}P`$ for the polynomial obtained from a local polynomial $`P`$ by replacing each local variable indexed by $`(r,c)`$ with the global variable indexed by $`\iota_w(r,c)=(w,(r,c))`$, leaving the complex coefficients unchanged. Then

```math
P^{\mathrm{harm}}_{l,l'}
=\prod_{w\in V_E^\infty}\iota_{w,*}(P_w).
```

The product is finite, with the empty product equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L52-L54)

```lean
/-- The product over the infinite places w of chosen joint harmonic polynomials (`IsJointHarmonic`;
arbitrary where none exists) for signs t, s and parameters l'_w, −l_w, each in the variables of
w. -/
def jointHarmonic {E n n' : Type} [Field E] [NumberField E] [Fintype n] [Fintype n']
    (γ γ' : InfinitePlace E → ℤ) (l : _ → n → ℤ) (l' : _ → n' → ℤ) s t := ∏ w,
  (epsilon (IsJointHarmonic (.std t s (γ w) (-γ' w)) (l' w) (-l w))).rename (w, ·)
```
