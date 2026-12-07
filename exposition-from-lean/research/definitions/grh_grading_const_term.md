---
type: definition
title: "Constant term along maps of positive degree"
status: draft
depends_on: [grh_quot_mean, grh_hom_heis_op, grh_hom_at_point, grh_vec_to_mat, grh_map_degree, grh_weil_data, grh_to_adele_2, grh_space_2, grh_grading_2, grh_grade_of, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.constTerm"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "140-141"
  statement_hash: "8ee92f157f57"
  proof_hash: "f75325fd331e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A_E`$ for its adele ring and $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](grh_to_adele_2.md) using these choices. Let $`n,n'`$ be finite index sets, let $`\varepsilon\colon n\to\mathbb Z^\times`$ and $`\varepsilon'\colon n'\to\mathbb Z^\times`$ be sign vectors, and let $`V`$ and $`V'`$ be the corresponding hermitian [spaces](grh_space_2.md) with adelic frames $`x`$ and $`x'`$. Each frame carries the space's diagonally embedded Gram matrix to the diagonal sign matrix at the infinite places and to the identity at the finite places.

Take $`s\in\mathbb N`$, $`N\in E`$, a set $`X`$, and a [grading](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$. It gives a bijection $`X\sqcup\{0,\ldots,s-1\}\simeq n`$, requires that the Gram matrix of $`V`$ equal the graded Gram matrix under this bijection, requires $`N\ne0`$ and $`\bar N=N`$, and supplies a scalar $`c\in E`$ with $`c\ne0`$ and $`\bar c=c`$. The graded Gram matrix is the identity on $`X`$, has zero mixed blocks, and has string entries zero unless the two indices sum to $`s-1`$. For such a pair its entry is $`1`$ for distinct indices and $`-N`$ for coincident indices. Write $`\mathrm{gr}_Y(a)`$ for the [grade](grh_grade_of.md) of $`a\in n`$. It is $`0`$ on the image of $`X`$ and the integer $`s-1-2k`$ on the image of the string index $`k`$. Take $`d\colon n'\to\mathbb Z`$.

Set $`H=\mathrm{Hom}(V,V')`$, indexed by $`I=n'\times n`$, with Gram matrix $`J_{V'}\otimes(J_V^{-1})^{\mathsf T}`$, frame $`x'\otimes(x^{-1})^{\mathsf T}`$, and signs $`(b,a)\mapsto\varepsilon'(b)\varepsilon(a)`$. Take $`f\in\mathcal S(H)`$, the integrable vacuum model for the adelic Heisenberg datum of $`H`$, and $`w\in\mathrm{Mat}_{n'\times n}(\mathbb A_E)`$. Write $`\varrho_H`$ for the Heisenberg operators on this model and $`\theta^{\mathrm{raw}}_H`$ for the [raw theta functional](grh_raw_theta.md) of $`H`$. Thus the function on $`\mathbb A_E^I`$ associated to a model vector $`h`$ takes $`u`$ to $`\theta^{\mathrm{raw}}_H(\varrho_H(u)h)`$.

For a matrix $`M\in\mathrm{Mat}_{n'\times n}(\mathbb A_E)`$, put $`C(M)=\mathrm{vec}((x')^{-1}Mx)`$, where $`\mathrm{vec}`$ reads the entries with row index first. For $`z\in \mathbb A_E^I`$, let $`P_+(z)`$ be the matrix whose $`(b,a)`$ entry is $`z(b,a)`$ if $`\deg_{Y,d}(b,a)=d(b)-\mathrm{gr}_Y(a)>0`$ and $`0`$ otherwise, where $`\deg_{Y,d}`$ is the [degree of an index pair](grh_map_degree.md). Let $`Q=\mathbb A_E^I/\iota(E^I)`$ be the compact additive quotient by the coordinatewise diagonal image. For $`q\in Q`$ let $`\tilde q\in \mathbb A_E^I`$ be a fixed representative of $`q`$, and let $`\mu_Q`$ be Haar probability measure on $`Q`$. We write $`C_{Y,d}(f;w)`$ for the constant term along maps of positive degree, the complex number

```math
C_{Y,d}(f;w)
=\int_Q \theta^{\mathrm{raw}}_H\!\left(\varrho_H\!\left(C(P_+(\tilde q))\right)\bigl(\varrho_H(C(w))f\bigr)\right)\,d\mu_Q(q).
```

The integral is a Bochner integral, with value zero in the nonintegrable case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L140-L141)

```lean
/-- The constant term at w of a datum f on Hom(V,V') along the maps of positive degree, for the
grades of Y and weights d on V'. -/
def constTerm w := quotMean (_root_.ratVectors ..) (homHeisOp w f <| V.homAtPoint V' <| vecToMat <|
  {r | 0 < Y.mapDegree d r}.indicator ·)
```
