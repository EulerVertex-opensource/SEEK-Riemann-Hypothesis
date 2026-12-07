---
type: definition
title: "The unfolded Bessel-period function"
status: draft
depends_on: [grh_const_term_at_t, grh_bessel_measure, grh_space_2, grh_std_form_2, grh_grading_2, grh_grade_of, grh_weil_data, grh_aut_char, grh_vacuum_fn, grh_vacuum_measure, grh_bessel_group, grh_rat_bessel, grh_space_gamma, grh_subgroup_qms, grh_string_map, grh_twisted_pair_weil, grh_quot_mean, grh_hom_heis_op, grh_hom_at_point, grh_vec_to_mat, grh_map_degree]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.unfoldStep"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "149-150"
  statement_hash: "b9221e881450"
  proof_hash: "c5198ae021e6"
uses_definitions: [grh_raw_theta]
---

## Statement

Let $`E`$ be a CM number field equipped with a complex embedding inducing each infinite place. Let $`\iota,\iota'`$ be finite index sets, let $`X,X'`$ be sets, let $`s,s'\in\mathbb N`$, and fix $`N\in E`$ and sign vectors $`\varepsilon\colon\iota\to\{\pm1\}`$ and $`\varepsilon'\colon\iota'\to\{\pm1\}`$. Take pointed Hermitian [spaces](grh_space_2.md) $`V,V'`$ of these respective index sets and signs. Such a space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`A`$ satisfying $`A^*J_{\mathbb A}A=J_{\varepsilon,\mathbb A}`$ (respectively $`J_{\varepsilon',\mathbb A}`$), where $`J_{\mathbb A}`$ is the entrywise embedding of $`J`$ into the adeles. The [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is the diagonal sign matrix at every infinite place and the identity at the finite adeles. Write $`G_1=G(E,\varepsilon)`$ and $`G_2=G(E,\varepsilon')`$ for the adelic unitary groups of the two standard forms.

Fix [gradings](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',s')`$. The grading $`Y`$ consists of an indexing $`X\sqcup\{0,\ldots,s-1\}\simeq\iota`$, the required equality of $`J_V`$ with the graded Gram matrix, the required conditions $`N\ne0`$ and $`\bar N=N`$, and an element $`c_Y\in E`$ with $`c_Y\ne0`$ and $`\bar c_Y=c_Y`$. The graded Gram matrix is the identity on the $`X`$ block, has zero mixed blocks, and pairs string indices $`a,b`$ to zero unless $`a+b=s-1`$. In that case the entry is $`1`$ for $`a\ne b`$ and $`-N`$ for $`a=b`$. The grading $`Y'`$ consists of the corresponding primed data with the same $`N`$. Write $`\mathrm{gr}_Y`$ for the [integer grade](grh_grade_of.md), equal to $`0`$ on $`X`$ and $`s-1-2a`$ on string index $`a`$, and define $`\mathrm{gr}_{Y'}`$ in the same way.

Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. It includes the condition that $`E`$ contains a primitive $`5040`$th root of unity and a splitting Hecke character $`\upsilon`$ whose value at a conjugation-fixed finite place's chosen uniformizer is $`-1`$. The character satisfies $`\upsilon(\bar z)=\upsilon(z)^{-1}`$ and equals $`\prod_w z_w/|z_w|`$ when the finite component of $`z`$ is a unit of the integral finite adeles. The datum also includes $`j\in E`$ with $`\bar j=-j`$, positive imaginary part at every chosen complex embedding, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$, together with a finite idele $`\eta`$ satisfying the self-duality condition at every finite place $`w`$. This condition says that the multiplicative valuation of $`(j\eta\bar\eta)_w`$ is $`\mathrm{exp}(m_w)`$, the element of the multiplicative value group corresponding to the multiplicity $`m_w`$ of $`w`$ in the different ideal.

For each finite set $`n`$, let $`\alpha(n)\in\widehat{[U(1)]}`$ be a [continuous circle-valued character of the norm-one adeles, trivial on the diagonally embedded rational points](grh_aut_char.md). Take $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$. This is the $`L^1`$ Weil model on adelic vectors indexed by $`\iota'\times\iota`$, with signs $`(i',i)\mapsto\varepsilon'(i')\varepsilon(i)`$. Its elements are the integrable functions fixed by the operator $`F\mapsto\bigl(z\mapsto\int F(u)\beta(u,z)\varphi^\circ_{\mathbb A}(z-u)\,d\mu_{\mathbb A}(u)\bigr)`$ for the model's adelic Heisenberg bicharacter $`\beta`$, [vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and [vacuum measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. The Hermitian Hom space has Gram matrix $`J_{V'}\otimes J_V^{-T}`$ and frame $`A_{V'}\otimes A_V^{-T}`$.

Let $`B_Y\le G_1`$ be the [Bessel subgroup](grh_bessel_group.md). In rational coordinates, obtained by conjugating by $`A_V`$, its elements have matrix entry $`\delta_{ik}`$ whenever $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$ and $`\mathrm{gr}_Y(k)`$ is at least $`0`$ for a string column $`k`$ or at least $`1`$ for an $`X`$ column. Put $`B_Y(E)=\Gamma_V\cap B_Y`$, the [rational Bessel subgroup](grh_rat_bessel.md), where $`\Gamma_V`$ is the [rational-points subgroup](grh_space_gamma.md). The [measure](grh_bessel_measure.md) $`\mu_Y`$ on $`B_Y`$ is the [cutoff-weighted measure](grh_subgroup_qms.md) for the subgroup $`B_Y(E)`$ inside $`B_Y`$. It is Haar measure weighted by the chosen cutoff for the rational subgroup acting on the left by counting measure.

Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](grh_string_map.md). In the graded bases it has zero entries except possibly between string indices $`a`$ of $`Y`$ and $`b`$ of $`Y'`$ with the same numerical index. That entry is the diagonal adelic image of the product of two factors. The first is $`1`$ if the equivalence “$`s`$ is odd if and only if $`2a+1< s`$” holds, and $`c_Y`$ otherwise. The second is $`-N`$ if $`2a+1=s`$, and $`1`$ otherwise. For $`g\in G_1`$ and $`h\in G_2`$, write $`\omega_{\mathbf a}(g,h)f`$ for the [Weil translate](grh_twisted_pair_weil.md) for the family $`\mathbf a=\alpha`$, with twist $`\alpha(\iota)(\det h)\,\alpha(\iota')(\det g)^{-1}`$.

For a model vector $`F`$, the [constant term at the string map](grh_const_term_at_t.md) $`\mathrm{CT}_{Y,Y',\mathsf T}(F)`$ is the [Haar mean over chosen coset representatives](grh_quot_mean.md), for the subgroup $`E^{\iota'\times\iota}`$ of rational vectors, of the function of an adelic vector $`z`$ given by

```math
z\longmapsto\theta_H^{\mathrm{raw}}\!\left(\varrho_H(w(z))\bigl(\varrho_{V\to V'}(\mathsf T)F\bigr)\right),
\qquad
w(z)=\mathrm{vec}_{V,V'}\!\left(\mathrm{vec}^{-1}\!\left(\mathbf 1_{\{u\mid \deg_{Y,\mathrm{gr}_{Y'}}(u)>0\}}\,z\right)\right).
```

Here $`H=\mathrm{Hom}(V,V')`$, $`\theta_H^{\mathrm{raw}}`$ is its [raw theta functional](grh_raw_theta.md), and $`\varrho_H(w)`$ is the Heisenberg operator at the adelic vector $`w`$ on $`\mathcal S(H)`$. The operator $`\varrho_{V\to V'}`$ is the [Heisenberg operator of an adelic matrix](grh_hom_heis_op.md), $`\mathrm{vec}_{V,V'}`$ gives the [frame coordinates of a homomorphism](grh_hom_at_point.md), $`\mathrm{vec}^{-1}`$ forms the [matrix of a function on index pairs](grh_vec_to_mat.md), and $`\deg_{Y,d}`$ is the [degree of an index pair](grh_map_degree.md). The indicator retains $`z`$ on the indicated set and sends it to zero elsewhere before matrix conversion. For any function $`P\colon G_1\to\mathbb C`$ and any $`x\in G_1`$, we write $`P'_x\colon G_2\to\mathbb C`$ for the unfolded function, defined by

```math
P'_x(h)=\int_{B_Y} P(rx)\,\mathrm{CT}_{Y,Y',\mathsf T}\bigl(\omega_{\mathbf a}(rx,h)f\bigr)\,d\mu_Y(r).
```

The product $`rx`$ uses the inclusion of $`B_Y`$ in $`G_1`$. The integral is a Bochner integral, with value $`0`$ when the integrand is not integrable with respect to $`\mu_Y`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L149-L150)

```lean
/-- The unfolded function P'_x(h): the integral over r in [B] of P(rx) times the constant term
at T of ω(rx, h)f, B the Bessel subgroup of Y. -/
def unfoldStep (P : _ → ℂ) (x : G E ε) h := ∫ r,
  P (r * x) * Y.constTermAtT Y' α f (r * x) h ∂Y.besselMeasure
```
