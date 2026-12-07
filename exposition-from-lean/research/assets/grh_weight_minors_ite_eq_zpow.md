---
type: lemma
title: "Weighted principal minors for a constant weight on a subset"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_add_ite, grh_principal_minor_of_forall, grh_principal_minor_of_forall_not]
uses_definitions: [grh_weight_minors, grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "weightMinors_ite_eq_zpow"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "64-65"
  statement_hash: "bc8ee860c2e2"
  proof_hash: "1f1e5e424c11"
---

## Statement

Let $`n`$ be a finite index type, let $`X\in\mathbb C^{n\times n}`$, let $`p`$ be a decidable predicate on $`n`$, and let $`c\in\mathbb Z`$. Assume $`\det X\ne 0`$ and $`0\le c`$. Write $`\Delta_p(X)`$ for the determinant of the principal submatrix on $`\{i\in n:p(i)\}`$, with the empty determinant equal to $`1`$. For a weight $`w\colon n\to\mathbb Z`$, write $`M_w(X)`$ for the product over $`t\in\mathbb Z`$ of the principal minor on $`\{i\in n:w(i)\ge t\}`$ divided by $`\det X`$ when $`t\le 0`$ and by $`1`$ when $`t>0`$. Set $`w_p(i)=c`$ when $`p(i)`$ holds and $`w_p(i)=0`$ otherwise. Then

```math
M_{w_p}(X)=\Delta_p(X)^c.
```

The exponent is an integer exponent, with $`z^0=1`$ also at $`z=0`$.

## Proof

Apply the [lemma on raising weights on an upper set](grh_weight_minors_add_ite.md) with the zero weight $`w_0(i)=0`$ for every $`i\in n`$. The determinant and exponent hypotheses are exactly $`\det X\ne 0`$ and $`0\le c`$. For any $`i,j\in n`$ with $`p(i)`$ and $`\neg p(j)`$, the required inequality $`w_0(j)\le w_0(i)`$ reduces to $`0\le 0`$. Hence the lemma gives

```math
M_{w_0+w_p}(X)=M_{w_0}(X)\,\Delta_p(X)^c.
```

Addition is pointwise, so $`w_0+w_p=w_p`$. For $`t\le 0`$, every index satisfies $`t\le w_0(i)=0`$, so the [principal minor on all indices](grh_principal_minor_of_forall.md) is $`\det X`$. The factor is therefore $`\det X/\det X=1`$ since $`\det X\ne 0`$. For $`t>0`$, no index satisfies $`t\le w_0(i)`$, so the [empty principal minor](grh_principal_minor_of_forall_not.md) is $`1`$ and the factor is $`1/1=1`$. Thus every factor is $`1`$, even when $`n`$ is empty, and $`M_{w_0}(X)=1`$. Substituting these identities gives the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L64-L65)

```lean
lemma weightMinors_ite_eq_zpow (hc : 0 ≤ c) : weightMinors (if p · then c else 0) x =
  principalMinor x p ^ c := by simpa [*] using weightMinors_add_ite (w := fun _ ↦ 0) hx hc
```
