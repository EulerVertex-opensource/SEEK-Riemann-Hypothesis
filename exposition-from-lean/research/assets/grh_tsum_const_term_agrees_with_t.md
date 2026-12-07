---
type: lemma
title: "Fourier averaging of constant terms on classes agreeing with the string map"
status: draft
source:
  kind: note
depends_on: [lib_adele_ring_self_dual, grh_has_sum_const_term, grh_hom_bicharacter_eq, grh_space_smul_apply, grh_const_term_eq_hom_bicharacter_mul, grh_form_adjoint_apply, grh_grade_of_string_reversal, grh_gap_is_dual_family_rat_matrices]
uses_definitions: [grh_grade_of, grh_nonneg_maps, grh_agrees_with_t, grh_grading_const_term, grh_quot_mean, grh_hom_heis_op, grh_std_add_char, grh_to_adele_2, grh_string_map, grh_is_dual_family_2, grh_weil_data, grh_space_2, grh_grading_2, grh_string_reversal, grh_space_hom, grh_hom_bicharacter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.tsum_constTerm_agreesWithT"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "208-224"
  statement_hash: "a893bd651448"
  proof_hash: "4fa8303349e2"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring, $`\jmath`$ for the distinguished imaginary element of the Weil datum, and $`\psi_E`$ for its [standard unitary additive character](../definitions/grh_std_add_char.md). In adelic expressions, view elements and matrices over $`E`$ via the diagonal embedding.

Let $`\iota,\iota',X,X'`$ be finite index sets, let $`s\in\mathbb N`$ and $`N\in E`$, and let $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$ be sign functions. Take [spaces](../definitions/grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$ and $`V'`$ with index set $`\iota'`$ and signs $`\varepsilon'`$. Such a space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ in which the Gram matrix is diagonal with the prescribed signs at every infinite place and is the identity at the finite places. Use $`J',x'`$ for the corresponding data of $`V'`$.

Take [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$. A grading of length $`\ell`$ identifies the basis indices with the disjoint union of its complementary indices and $`\{0,\ldots,\ell-1\}`$. Its Gram matrix has the identity on the complement, zero cross blocks, and a string block in which $`i`$ pairs only with $`\ell-1-i`$, with entry $`1`$ for distinct indices and $`-N`$ at the middle index. The grading includes $`N\ne 0`$, $`\overline N=N`$, and a scalar $`c\ne 0`$ fixed by conjugation. Write $`\mathrm{gr}_Y(a)`$ and $`\mathrm{gr}_{Y'}(b)`$ for the [grades](../definitions/grh_grade_of.md), which are zero on the respective complements and $`\ell-1-2i`$ on string index $`i`$, computed in $`\mathbb Z`$. Write $`\mathrm{rev}_{Y'}`$ for the [string reversal](../definitions/grh_string_reversal.md) that fixes the target complement and reverses the target string.

Let $`d:\iota'\to\mathbb Z`$ and $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$, the Weil representation space for the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(V,V')`$. Assume that for all $`b\in\iota'`$, $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ and $`d(b)\le\max(\mathrm{gr}_{Y'}(b),0)`$.

Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). Its only potentially nonzero entries join source and target string indices of the same position $`i`$, with coefficient $`(1\text{ if }s\text{ is odd}\iff 2i+1< s,\text{ else }c_Y)\,(-N\text{ if }2i+1=s,\text{ else }1)`$. For finite row and column sets $`K,K'`$, let $`\mathrm{Mat}_{K\times K'}(E)`$ be the subgroup of $`\mathrm{Mat}_{K\times K'}(\mathbb A_E)`$ consisting of entrywise images of matrices over $`E`$. Put $`Q=\mathrm{Mat}_{\iota'\times\iota}(E)/\mathcal M^{\ge0}_{Y,d}`$, where the [subgroup of nonnegative degree](../definitions/grh_nonneg_maps.md) $`\mathcal M^{\ge0}_{Y,d}`$ consists of the elements of $`\mathrm{Mat}_{\iota'\times\iota}(E)`$ with entry $`(b,a)`$ zero whenever $`d(b)<\mathrm{gr}_Y(a)`$. Write $`w_q`$ for a fixed representative of $`q\in Q`$, and set $`S=\{q\in Q:(w_q)_{ba}=\mathsf T_{ba}\text{ whenever }\mathrm{gr}_Y(a)>0\text{ and }\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)\}`$.

Write $`C_{Y,d}(f;w)`$ for the [constant term](../definitions/grh_grading_const_term.md) and $`\varrho_{V\to V'}(w)`$ for the [Heisenberg operator](../definitions/grh_hom_heis_op.md). Explicitly, $`C_{Y,d}(f;w)`$ is the quotient mean over the adelic vectors indexed by $`\iota'\times\iota`$ modulo the diagonally embedded rational vectors, of the function sending $`u`$ to $`(\varrho_{V\to V'}(w)f)(\mathrm{vec}((x')^{-1}P_d(u)x))`$. Here $`P_d(u)`$ is the matrix with entry $`u_{(b,a)}`$ when $`d(b)>\mathrm{gr}_Y(a)`$ and zero otherwise, and $`\mathrm{vec}`$ reads a matrix as a vector indexed by row and column pairs. Evaluation in $`\mathcal S(\mathrm{Hom}(V,V'))`$ uses the theta realization of the model. Each [quotient mean](../definitions/grh_quot_mean.md) $`\int_{B/B_0}F(\tilde q)\,dq`$ integrates $`F`$ at the chosen representatives $`\tilde q`$ of the quotient by $`B_0`$ against Haar probability measure. The integral is zero in the nonintegrable case. Put $`Q'=\mathrm{Mat}_{\iota\times\iota'}(\mathbb A_E)/\mathrm{Mat}_{\iota\times\iota'}(E)`$.

For $`v\in\mathrm{Mat}_{\iota\times\iota'}(\mathbb A_E)`$, define $`y(v)_{ab}=v_{ab}`$ if $`\max(0,\mathrm{gr}_{Y'}(b))<\mathrm{gr}_Y(a)`$ and $`y(v)_{ab}=0`$ otherwise. For such a reverse-direction matrix $`y`$, let $`y^{\#}=(J')^{-1}y^H J`$ be its form adjoint, where $`H`$ denotes conjugate transpose. Then

```math
\sum_{q\in S} C_{Y,d}(f;w_q)
=\int_{Q'}
\frac{(\varrho_{V\to V'}(y(\tilde v)^{\#})f)(0)}{\psi_E(\jmath\,\mathrm{tr}(y(\tilde v)\mathsf T))}\,dv.
```

The sum is the unordered complex sum. The denominator has modulus one.

## Proof

Put $`D=\{(b,a):\max(0,\mathrm{gr}_{Y'}(b))<\mathrm{gr}_Y(a)\}`$. This is exactly the set of entries tested in the definition of $`S`$. The bound on $`d`$ shows that $`d(b)<\mathrm{gr}_Y(a)`$ on $`D`$, so every element of $`\mathcal M^{\ge0}_{Y,d}`$ vanishes on $`D`$. In particular, the entry test defining $`S`$ is independent of the choice of representative.

For each $`q\in Q`$, choose a rational matrix $`r_q`$ whose diagonal image is $`w_q-\mathsf T`$. This is possible because $`w_q`$ is rational and $`\mathsf T`$ is defined by embedding a matrix over $`E`$ entrywise. Define the rational matrix $`\xi_q`$ by $`(\xi_q)_{ba}=\jmath(r_q)_{ba}`$ on $`D`$ and zero elsewhere. At any infinite place the image of $`\jmath`$ has positive imaginary part, so $`\jmath\ne0`$. By injectivity of the diagonal embedding, $`\xi_q=0`$ if and only if every entry of $`w_q-\mathsf T`$ on $`D`$ is zero, which is equivalent to $`q\in S`$.

The set $`Q`$ is countable, and [the summation of graded constant terms](grh_has_sum_const_term.md) gives a countable summable family $`q\mapsto C_{Y,d}(f;w_q)`$ with $`\sum_{q\in Q}|C_{Y,d}(f;w_q)|<\infty`$ by its norm bound. Since $`E`$ is a CM number field (hence totally complex) with chosen complex embeddings at the infinite places, $`\iota,\iota'`$ are finite index sets (possibly empty), and $`\psi_E`$ is the standard additive character, the trace characters $`\chi_\xi(v)=\psi_E(\mathrm{tr}(\xi v))`$ for rational matrices $`\xi\in\mathrm{Mat}_{\iota'\times\iota}(E)`$ and reverse-direction adelic matrices $`v\in\mathrm{Mat}_{\iota\times\iota'}(\mathbb A_E)`$ [form a dual family for the rational matrix lattice](grh_gap_is_dual_family_rat_matrices.md) $`\mathrm{Mat}_{\iota\times\iota'}(E)`$ (in the sense of a [dual family](../definitions/grh_is_dual_family_2.md), with vacuous entrywise checks when $`\iota`$ or $`\iota'`$ is empty). Moreover, $`Q'\cong(\mathbb A_E/E)^{\iota\times\iota'}`$ is compact because $`\mathbb A_E/E`$ is compact by [self-duality of the adele ring](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) (reducing to a singleton when $`\iota`$ or $`\iota'`$ is empty). Since each $`\chi_{\xi_q}`$ is continuous, $`\mathrm{Mat}_{\iota\times\iota'}(E)`$-periodic, and of modulus $`1`$, dominated convergence on the probability space $`Q'`$ interchanges the quotient mean with the sum over $`q\in Q`$; by translation invariance of the Haar probability measure on $`Q'`$, multiplicativity of $`\chi_{\xi_q}`$, and the dual-family nondegeneracy condition (together with $`\chi_0\equiv 1`$), the mean $`\int_{Q'}\chi_{\xi_q}(\tilde v)\,dv`$ equals $`1`$ if $`\xi_q=0`$ (i.e., $`q\in S`$) and $`0`$ otherwise. Expanding the trace entrywise gives $`\mathrm{tr}(\xi_q v)=\jmath\mathrm{tr}(y(v)(w_q-\mathsf T))`$, since both expressions sum the products over $`D`$. We obtain

```math
\sum_{q\in S} C_{Y,d}(f;w_q)=\int_{Q'}\sum_{q\in Q}\psi_E\bigl(\jmath\mathrm{tr}(y(\tilde v)(w_q-\mathsf T))\bigr)C_{Y,d}(f;w_q)\,dv.
```

Fix $`v`$, and write $`y=y(v)`$ and $`A=y^{\#}`$. Applying the upper bound on $`d`$ at $`\mathrm{rev}_{Y'}(b)`$ and using that [string reversal negates the grade](grh_grade_of_string_reversal.md) yields

```math
d(b)=-d(\mathrm{rev}_{Y'}(b))\ge-\max(0,-\mathrm{gr}_{Y'}(b))=\min(0,\mathrm{gr}_{Y'}(b)).
```

Write $`\mathrm{rev}_Y`$ for the source string reversal. By the [entrywise formula for the form adjoint in graded coordinates](grh_form_adjoint_apply.md), $`A_{ba}`$ is the conjugate of $`y_{\mathrm{rev}_Y(a),\mathrm{rev}_{Y'}(b)}`$ multiplied on either side by adelic Gram entries. If $`A_{ba}\ne0`$, the support condition for $`y`$ at that reversed pair gives $`\max(0,-\mathrm{gr}_{Y'}(b))<-\mathrm{gr}_Y(a)`$. Hence $`\mathrm{gr}_Y(a)<\min(0,\mathrm{gr}_{Y'}(b))\le d(b)`$. Since the weights are integers, $`A`$ has degree at least one for the weights $`(d,\mathrm{gr}_Y)`$.

Let $`\beta_{V,V'}`$ be the [Hom-space bicharacter](../definitions/grh_hom_bicharacter.md) for $`V,V'`$. For any adelic matrix $`w`$ in the forward direction, the Heisenberg multiplication law gives $`\varrho_{V\to V'}(w)\varrho_{V\to V'}(A)=\beta_{V,V'}(w,A)\varrho_{V\to V'}(w+A)`$. [Scalar multiplication under theta evaluation](grh_space_smul_apply.md) and multiplication by a constant in the quotient mean then give $`C_{Y,d}(\varrho_{V\to V'}(A)f;w)=\beta_{V,V'}(w,A)C_{Y,d}(f;w+A)`$. Apply [the Heisenberg transformation of the constant term under a positive-degree shift](grh_const_term_eq_hom_bicharacter_mul.md) with first matrix $`w+A`$ and second matrix $`w`$. Their difference is the degree-at-least-one matrix $`A`$, so $`C_{Y,d}(f;w)=\beta_{V,V'}(w+A,w)C_{Y,d}(f;w+A)`$. The bicharacter is multiplicative in each argument, has modulus one, and satisfies $`\beta_{V,V'}(w,w)=1`$. Expanding $`\beta_{V,V'}(w+A,w)`$ and $`\beta_{V,V'}(w+A,w+A)`$ therefore gives $`\beta_{V,V'}(w+A,w)=\beta_{V,V'}(A,w)=\beta_{V,V'}(w,A)^{-1}`$. Consequently

```math
C_{Y,d}(\varrho_{V\to V'}(A)f;w)=\beta_{V,V'}(w,A)^2 C_{Y,d}(f;w)=\psi_E\bigl(\jmath\mathrm{tr}(yw)\bigr)C_{Y,d}(f;w).
```

The last equality follows from the [trace formula for the Hom bicharacter](grh_hom_bicharacter_eq.md) and the fact that taking the form adjoint twice recovers the original matrix: the adjoint of $`A`$ is $`y`$, so $`\beta_{V,V'}(w,A)=\psi_E((\jmath/2)\mathrm{tr}(yw))`$. Squaring the character value adds its argument to itself.

By additivity of the character, the summand in the quotient mean is now $`C_{Y,d}(\varrho_{V\to V'}(A)f;w_q)/\psi_E(\jmath\mathrm{tr}(y\mathsf T))`$. The denominator is independent of $`q`$. Apply the summation of graded constant terms to the datum $`\varrho_{V\to V'}(A)f`$ and divide its sum by this nonzero scalar. The resulting sum is $`(\varrho_{V\to V'}(A)f)(0)/\psi_E(\jmath\mathrm{tr}(y\mathsf T))`$. This holds for every $`v`$, hence also at every chosen representative used in the quotient mean, and gives the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L208-L224)

```lean
lemma tsum_constTerm_agreesWithT (hS : d ≤ Y'.gradeOf ⊔ 0) : ∑' x : {x : _ ⧸ Y.nonnegMaps d
  | Y.AgreesWithT Y' x.out}, Y.constTerm d f x.1.out = quotMean (ratMatrices ..) fun v ↦ (fun y ↦
  homHeisOp (V'.formAdjoint V y) f 0 / stdAddChar E (toAdele j * (y * Y.stringMap Y').trace))
  (of fun a b ↦ ite (0 ⊔ Y'.gradeOf b < Y.gradeOf a) (v a b) 0) := by
  choose r o using
    (· - (⟨Y.stringMap Y', _, rfl⟩ : ratMatrices ..) |>.2); simp [← ext_iff, Pi.le_def] at o hS
  convert isDualFamily_ratMatrices.tsum_coeff_eq_quotMean (fun x ↦ of fun b a ↦
    j * ite (0 ⊔ Y'.gradeOf b < Y.gradeOf a) (r x.out b
    a) 0) ?_ (Y.hasSum_constTerm hd).1.summable; swap; simp [← ext_iff]; grind [map_eq_zero]
  apply ((Y.hasSum_constTerm hd).1.div_const _).tsum_eq.symm.trans; congr! 2
  rw [constTerm, ϱ_swap]; simp_rw [homBicharacter_eq, Space.smul_apply, quotMean_const_mul,
    ← constTerm.eq_1]
  rw [Y.constTerm_eq_homBicharacter_mul hd 0, sq, ← Circle.coe_mul, ← AddChar.map_add_eq_mul,
    ← add_mul, ← map_add, add_halves, formAdjoint_formAdjoint, mul_div_right_comm, ← Circle.coe_div,
    ← AddChar.map_sub_eq_div, ← mul_sub, ← trace_sub, ← Matrix.mul_sub,
    trace_mul_comm] <;> simp [constTerm, trace, mul_apply, apply_ite, Finset.mul_sum, HasDegreeGe,
    Y'.formAdjoint_apply Y, homBicharacter_eq, -Matrix.sub_mul] <;> grind [gradeOf_stringReversal]
```
