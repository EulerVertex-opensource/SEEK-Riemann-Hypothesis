---
type: definition
title: "The chosen glued lattice of a member choice"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_member_index, grh_splitting_v, grh_divided_splitting, grh_divided_lattice, grh_stack_over_gen_scalar, grh_congruence_group, grh_weil_scalar, grh_aux_pair, grh_aux_pair_a]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "glueLattice"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "53-54"
uses_definitions: []
---

## Statement

*Glued lattices.* Let $`V`$ be a [divided splitting](grh_divided_splitting.md) of an auxiliary pair $`O`$ for $`(E,r,n)`$ along $`z:r\hookrightarrow m`$, with bijection $`\varepsilon:N\sqcup m\to n`$, fixed embedding $`f_V`$, divided embedding $`d_V:a\hookrightarrow N`$ and generator residue $`\bar\varpi\in R_0=\mathcal O_E/M^2`$; let $`\Gamma_V`$ be its [congruence group](grh_congruence_group.md). For an injection $`v:x\hookrightarrow y`$ write $`\mathrm{Inc}(v)\in\mathrm{Mat}_{y\times x}(R_0)`$ for the matrix whose column $`i`$ is the standard basis vector at $`v(i)`$, and for a matrix $`X`$ and maps $`p,q`$ write $`X[p,q]`$ for the matrix $`(X_{p(\alpha),q(\beta)})`$. Let $`s\in\mathrm{Mat}_{a\times N}(R_0)`$ and let $`\widehat s`$ be its [stack over the generator scalar](grh_stack_over_gen_scalar.md). A [divided lattice](grh_divided_lattice.md) $`L`$ for $`O`$, with reduced inverse $`\widetilde G_L`$, is glued for $`s`$ (in $`V`$) if

1. for every $`X\in\mathrm{Mat}_{n\times r}(R_0)`$ and every $`c\in\mathbb C`$,

   $`\displaystyle c\cdot\mathbf 1\bigl[\widetilde G_LX=\bar\varpi\mathrm{Inc}(u_O)\bigr] =\sum_{Y\in\Gamma_V}c\cdot\mathbf 1\Bigl[(XY)[\varepsilon\circ\mathrm{inr},\mathrm{id}]=\mathrm{Inc}(z)\ \text{and}\ \widehat s\,(XY)[\varepsilon\circ\mathrm{inl},\mathrm{id}]=\widehat s\mathrm{Inc}(f_V)\Bigr];`$

2. there is $`K\in\mathrm{GL}_N(R_0)`$ with $`\bar\varpi\,\bigl(\widetilde G_L[\mathrm{id},\varepsilon\circ\mathrm{inl}]\,K\bigr)_{x,y}=0`$ for all $`x\in n`$ and all $`y\in N\setminus d_V(a)`$.

*Existence.* For every $`s`$ there is a glued lattice. Write $`R=\widehat{\mathcal O}_E`$, let $`\varpi=\varpi_O\in R`$ be the generator of $`M`$, and denote reduction modulo $`M^2`$ by a bar. By [surjectivity of reduction](../assets/grh_reduction_surjective.md) for the modulus $`M^2`$, lift $`s`$ entrywise to a matrix $`t`$ over $`R`$ and put $`S=\binom{t}{\varpi I_N}`$. The [valuation-pair property of the integral finite adeles](../assets/grh_is_valuation_pair_ohat.md) applies, in particular, to pairs of elements of $`R`$ itself. Apply [Hermite normal form](../assets/grh_gap_hermite.md) over $`R`$ to $`S`$, with the inclusion of $`N`$ into the second summand of $`a\sqcup N`$. It gives an invertible $`U`$ over $`R`$ and a square matrix $`D`$ such that
```math
S=U_{*,N}D,\qquad D=(U^{-1})_{N,*}S,\qquad U_{N,N}D=\varpi I_N.
```
The last identity is the bottom block of the first. The first two identities give $`\bar D H=0`$ if and only if $`\widehat s H=0`$ for every matrix $`H`$ of compatible size.

Use $`\varepsilon`$ to order the rows in three blocks $`(B,A,Z)`$ indexed by $`N`$, by $`z(r)`$ in the order of $`r`$, and by $`m\setminus z(r)`$. Write $`F=\mathrm{Inc}(f_V)`$ over $`R`$, and use its reduction over $`R_0`$. Define integral matrices $`C,G`$ by the formulas
```math
\begin{aligned}
G(B,A,Z)&=(D(B-FA),\,\varpi A,\,Z),\\
C(B,A,Z)&=(U_{N,N}B+FA,\,A,\,\varpi Z).
\end{aligned}
```
Then $`CG=\varpi I_n`$ by $`U_{N,N}D=\varpi I_N`$. At each chosen place $`w`$ take $`\gamma_w=C_w`$, with inverse $`\varpi_w^{-1}G_w`$. At its conjugate take $`\gamma_{\bar w}=(\overline{C_w}^{\,\mathsf T})^{-1}`$, where the overline here is field conjugation, and take the identity elsewhere. The chosen places divide the modulus $`M`$ and are [disjoint from their conjugates](../assets/grh_disjoint_places_star.md), so these assignments give a unitary point with the required support. At a chosen place $`\varpi_w\gamma_w^{-1}=G_w`$ is integral, and at a conjugate place $`\gamma_{\bar w}^{-1}`$ is integral. The [generator equals one off](../assets/grh_generator_spec.md) $`M`$, so this point gives a divided lattice $`L`$ with $`\widetilde G_L=\bar G`$.

For $`X=(B,A,Z)`$ over $`R_0`$, the relation $`u_O(i)=\varepsilon(\mathrm{inr}(z(i)))`$ makes the left indicator condition equivalent to
```math
\bar D(B-FA)=0,\qquad \bar\varpi(A-I_r)=0,\qquad Z=0.
```
At each chosen place the [valuation of the generator](../assets/grh_valued_generator.md) is that of a uniformizer, since its prime occurs once in $`M`$. Thus the middle equality says that $`A-I_r`$ has entries in $`M/M^2`$. This ideal has square zero, so $`A`$ is invertible and $`A^{-1}\equiv I_r\bmod M`$. On the right the selected rows force $`AY=I_r`$, hence $`Y=A^{-1}`$ is the unique possible term. Conversely, such a $`Y`$ belongs to $`\Gamma_V`$ precisely when $`A\equiv I_r\bmod M`$. For this $`Y`$ the remaining small rows require $`Z=0`$, and the big rows require $`\widehat s BY=\widehat s F`$, equivalently $`\widehat s(B-FA)=0`$. By the Hermite identities this is exactly the condition $`\bar D(B-FA)=0`$. Thus exactly one term contributes $`c`$ when the left condition holds, and all terms vanish otherwise. The sum is finite because $`M^2`$ is a nonzero ideal in the ring of integers and $`r`$ is finite.

For the column condition, the valuation-pair property descends to $`R_0`$ because every pair lifts to $`R`$ and its idempotent and divisibility relations reduce modulo $`M^2`$. Apply [Hermite normal form](../assets/grh_gap_hermite.md) to $`s^{\mathsf T}`$ over $`R_0`$ with the injection $`d_V:a\hookrightarrow N`$. If $`V_0`$ is its invertible row matrix, $`V_0^{-1}s^{\mathsf T}`$ has zero rows outside $`d_V(a)`$. Thus $`K=(V_0^{-1})^{\mathsf T}`$ clears those columns of $`sK`$. In $`\bar\varpi\widehat s K`$ the upper block is $`\bar\varpi sK`$ and the lower block is $`\bar\varpi^2 K=0`$. Reducing $`D=(U^{-1})_{N,*}S`$ therefore gives zero in the same columns of $`\bar\varpi\bar D K`$. The big-column block of $`\widetilde G_L`$ is $`\bar D`$ in the big rows and zero in the small rows, proving condition 2. If there are no chosen places, the construction gives the identity point and $`R_0`$ is the zero ring, so the same conditions hold.

*The chosen glued lattice.* Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md), $`j`$ in the [lift index set](grh_lift_index.md), $`\vartheta`$ a [twist](grh_data_twist.md) and $`i=(i_1,i_2)`$ a [member choice](grh_member_index.md) of $`D`$ at $`j`$. Let $`V_{\vartheta,j}`$ be the [divided splitting](grh_splitting_v.md) of $`D`$ at $`(\vartheta,j)`$. Fix, once and for all, a lattice $`L^\circ_{i}`$ glued for $`i_1`$ in the untwisted splitting $`V_{1,j}`$ (the choice depends only on $`j`$ and $`i_1`$). The chosen glued lattice $`L_{\vartheta,i}`$ is $`L^\circ_{i}`$ read as a divided lattice for the [auxiliary pair](grh_aux_pair.md) $`O_{\vartheta,j}`$, with the same point $`\gamma_{L_{\vartheta,i}}=\gamma_{L^\circ_i}`$; it is glued for $`i_1`$ in $`V_{\vartheta,j}`$. By the specification of $`O_{\vartheta,j}`$ at fixed $`j`$, the pairs $`O_{\vartheta,j}`$ and $`O_{1,j}`$ have the same chosen places (hence the same chosen modulus $`M`$, square $`M^2`$, generator $`\varpi`$, and residue ring $`R_0`$), the same coordinate set and embedding $`u_O`$, the same source index set $`R`$ (hence the same source rank $`|R|`$), and the same source sign function $`\varepsilon_j`$; likewise $`V_{\vartheta,j}`$ and $`V_{1,j}`$ have the same bijection, embeddings, generator residue, and congruence group, so $`L^\circ_i`$ has the same reduced inverse for $`O_{\vartheta,j}`$ and both gluing conditions transfer verbatim. Moreover, the [Weil scalar](grh_weil_scalar.md) of a divided lattice $`L`$ for an auxiliary pair $`O`$ with source index set $`R`$ is
```math
\beta_L=\frac{\chi_{a_O,|R|}(\delta_L)}{\bigl(\sqrt{|\delta_L|_{\mathbb A}}\bigr)^{|R|}},
```
where $`\delta_L=\det_{S_O}(\gamma_L)`$ is the determinant idele supported on the chosen places $`S_O`$ and $`a_O=\upsilon_{U(1)}^{\#\varepsilon_O^{-1}(-1)}`$ is the [auxiliary character](grh_aux_pair_a.md) determined by the negative entries of $`\varepsilon_O`$. Since $`L_{\vartheta,i}`$ and $`L^\circ_i`$ have the same point and the pairs $`O_{\vartheta,j}`$ and $`O_{1,j}`$ have the same chosen places, their determinant ideles agree: $`\delta_{L_{\vartheta,i}}=\delta_{L^\circ_i}`$. Since $`O_{\vartheta,j}`$ and $`O_{1,j}`$ also have the same source sign function $`\varepsilon_j`$ and source rank $`|R|`$, they have the same auxiliary character $`a_{O_{\vartheta,j}}=\upsilon_{U(1)}^{\#\varepsilon_j^{-1}(-1)}=a_{O_{1,j}}`$ and hence the same twisted base-change character $`\chi_{a_{O_{\vartheta,j}},|R|}=\chi_{a_{O_{1,j}},|R|}`$. Substituting into the formula gives the same numerator and the same denominator, so both the point of $`L_{\vartheta,i}`$ and its Weil scalar do not depend on $`\vartheta`$.

## Formalization

```lean
structure DividedSplitting.IsGlued where
  indicator_eq_sum (x : Matrix n r O.chosenModulusSq.ResRing) (c : ℂ) : ite (L.reducedInverse * x =
    V.genResidue • inclMatrix _ O.incl) c 0 = ∑ Y : V.congruenceGroup, ite
    ((x * Y.1.1).submatrix (V.ε ∘ inr) id = inclMatrix _ z ∧ V.stackOverGenScalar s *
    (x * Y.1.1).submatrix (V.ε ∘ inl) id = V.stackOverGenScalar s * inclMatrix _ V.fixedEmb) c 0
  exists_cols_eq_zero : ∃ K : GL N O.chosenModulusSq.ResRing, ∀ x, ∀ y ∉ univ.map V.dividedEmb,
    V.genResidue * (L.reducedInverse.submatrix id (V.ε ∘ inl) * K.1) x y = 0

def glueLattice (i : MemberIndex j) : {L // (splittingV j ϑ).IsGlued i.1 L} :=
  have H := (splittingV j 1).exists_isGlued _; ⟨{H.choose with}, {H.choose_spec with}⟩
```
