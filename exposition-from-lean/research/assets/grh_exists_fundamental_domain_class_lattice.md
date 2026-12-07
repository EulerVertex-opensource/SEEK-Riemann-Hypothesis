---
type: lemma
title: "A measurable strict fundamental domain and its volume for the class lattice"
status: draft
source:
  kind: note
depends_on: [lib_ideal_lattice_covolume, grh_gen_index_eq_inv_fin_idele_abs]
uses_definitions: [grh_real_vectors, grh_gen_index_2, grh_volud4, grh_class_lattice, grh_frame_torsion_class, grh_mk_adelic_gl, grh_af]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_fundamental_domain_classLattice"
  module: "Lib.General.NumberTheory.FundamentalDomains"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/FundamentalDomains.lean"
  lines: "18-37"
  statement_hash: "f9c7137b4ee9"
  proof_hash: "eb9345426161"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, with chosen complex embedding $`\Phi_w`$ at each infinite place $`w`$. Let $`n`$ be a finite index set and put $`V=(\mathbb C^{V_E^\infty})^n`$, the space of [complex vectors indexed by infinite places](../definitions/grh_real_vectors.md). Let $`t=(t_{j,w})\in V`$ be a unit for coordinatewise multiplication, so that every $`t_{j,w}`$ is nonzero, and let $`m\in\mathrm{GL}_n(\mathbb A_{E,f})`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place and $`y_f`$ for the coordinatewise image of $`y\in E^n`$ in $`\mathbb A_{E,f}^n`$. Define

```math
\Lambda=\{(t_{j,w}\Phi_w(y_j))_{j,w}:y\in E^n,\ m y_f\in\widehat{\mathcal O}_E^n\},\qquad \mathrm{vol}_{\widehat{\mathcal O}}(E)=\frac{2^{r_2(E)}}{\sqrt{|\mathrm{disc}(E)|}},
```

where $`r_2(E)`$ is the number of complex places, so that $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ is the [constant attached](../definitions/grh_volud4.md) to $`E`$. There exists a measurable set $`F\subseteq V`$ with

```math
\mathrm{vol}_{\mathbb R}(F)=\frac{\displaystyle\prod_{w\mid\infty}\left|\prod_{j\in n}t_{j,w}\right|^2}{\mathrm{ind}_{\mathbb A_{E,f}}(\det m)\,\mathrm{vol}_{\widehat{\mathcal O}}(E)^{|n|}}
```

such that for every $`x\in V`$ there is exactly one $`\ell\in\Lambda`$ with $`\ell+x\in F`$. Here $`\mathrm{vol}_{\mathbb R}`$ is the real value of the product volume $`\mathrm{vol}`$ on $`V`$, with the convention that infinite measure is sent to zero. On a finite idele $`a`$, the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_{\mathbb A_{E,f}}(a)`$ is the reciprocal of its finite idele modulus. Empty products are $`1`$.

## Proof

Put $`L=\{y\in E^n:my_f\in\widehat{\mathcal O}_E^n\}`$, an $`\mathcal O_E`$-submodule of $`E^n`$, and let $`\iota\colon E^n\to V`$ be $`y\mapsto(\Phi_w(y_j))_{j,w}`$, so that $`\Lambda=t\cdot \iota(L)`$, with $`t`$ acting by coordinatewise multiplication. Since $`E`$ is CM, it is totally imaginary, every infinite place is complex, and $`V`$ has real dimension $`2r_2|n|=[E:\mathbb Q]\,|n|`$. Lebesgue measure on $`V`$ is the product of the Lebesgue measures on its complex coordinates.

**The lattice $`\iota(\mathcal O_E^n)`$.** By [the covolume of ideal lattices](../library/neukirch_algebraic_number_theory/assets/lib_ideal_lattice_covolume.md) with $`\mathfrak a=\mathcal O_E`$, $`r=0`$ and $`s=r_2`$, the image of $`\mathcal O_E`$ under $`y\mapsto(\Phi_w(y))_w`$ is a full lattice in $`\mathbb C^{V_E^\infty}`$ of Lebesgue covolume $`2^{-r_2}\sqrt{|\mathrm{disc}(E)|}=\mathrm{vol}_{\widehat{\mathcal O}}(E)^{-1}`$. The cited result keeps one of the two conjugate coordinates at each complex place; keeping $`\Phi_w`$ instead of its conjugate changes nothing, since complex conjugation preserves Lebesgue measure on $`\mathbb C`$. Taking the product over $`j\in n`$, $`\iota(\mathcal O_E^n)`$ is a full lattice in $`V`$ of covolume $`\mathrm{vol}_{\widehat{\mathcal O}}(E)^{-|n|}`$.

**The lattice $`\iota(L)`$.** For each finite place $`v`$, set $`L_v=m_v^{-1}\mathcal O_{E,v}^n\subseteq E_v^n`$, so that $`L=\{y\in E^n : y_v\in L_v\text{ for all finite }v\}`$, writing $`y_v\in E_v^n`$ for the component of $`y_f`$ at $`v`$. For all but finitely many finite places $`v`$, the component $`m_v`$ lies in $`\mathrm{GL}_n(\mathcal O_{E,v})`$ (so $`L_v=\mathcal O_{E,v}^n`$), and at the remaining ones the entries of $`m_v`$ and $`m_v^{-1}`$ have bounded denominators. Choosing a positive integer $`D`$ divisible by a sufficiently high power of the rational prime below each exceptional place, both $`D m_v`$ and $`D m_v^{-1}`$ have entries in $`\mathcal O_{E,v}`$ at every finite place $`v`$, and hence $`D\,\mathcal O_{E,v}^n\subseteq L_v\subseteq D^{-1}\mathcal O_{E,v}^n`$ for every $`v`$. Since $`\mathcal O_E=\{x\in E : x_v\in\mathcal O_{E,v}\text{ for all finite }v\}`$, intersecting with $`E^n`$ gives $`D\,\mathcal O_E^n\subseteq L\subseteq D^{-1}\mathcal O_E^n`$. Because $`\iota`$ is injective, $`\iota(L)`$ is a full lattice in $`V`$, commensurable with $`\iota(\mathcal O_E^n)`$, and covolumes are related by the generalised index $`\mathrm{covol}(\iota(L))=\mathrm{covol}(\iota(\mathcal O_E^n))\,[\mathcal O_E^n:L]`$, where $`[\mathcal O_E^n:L]=[\mathcal O_E^n:\mathcal O_E^n\cap L]/[L:\mathcal O_E^n\cap L]`$.

Multiplication by $`D`$ identifies $`D^{-1}\mathcal O_E^n/D\,\mathcal O_E^n`$ with $`(\mathcal O_E/D^2\mathcal O_E)^n`$ and, at each finite place $`v`$, identifies $`D^{-1}\mathcal O_{E,v}^n/D\,\mathcal O_{E,v}^n`$ with $`(\mathcal O_{E,v}/D^2\mathcal O_{E,v})^n`$. Factoring $`D^2\mathcal O_E=\prod_{v\mid D}\mathfrak p_v^{e_v}`$ in the Dedekind domain $`\mathcal O_E`$ (where $`\mathfrak p_v`$ is the prime ideal of $`v`$ and $`e_v`$ is the $`\mathfrak p_v`$-adic valuation of $`D^2`$), the Chinese remainder theorem gives $`\mathcal O_E/D^2\mathcal O_E\cong\prod_{v\mid D}\mathcal O_E/\mathfrak p_v^{e_v}\cong\prod_{v\mid D}\mathcal O_{E,v}/D^2\mathcal O_{E,v}`$. Taking $`n`$-th powers and dividing back by $`D`$, the diagonal embedding $`y\mapsto(y_v)_{v\mid D}`$ induces an isomorphism of finite groups

```math
D^{-1}\mathcal O_E^n/D\,\mathcal O_E^n\xrightarrow{\ \sim\ }\prod_{v\mid D} D^{-1}\mathcal O_{E,v}^n/D\,\mathcal O_{E,v}^n.
```

For every finite place $`v\nmid D`$, $`D`$ is a unit in $`\mathcal O_{E,v}`$, so $`D\,\mathcal O_{E,v}^n=\mathcal O_{E,v}^n=D^{-1}\mathcal O_{E,v}^n`$, which forces $`L_v=\mathcal O_{E,v}^n`$ and hence $`y_v\in L_v`$ automatically for all $`y\in D^{-1}\mathcal O_E^n`$. Thus an element $`y\in D^{-1}\mathcal O_E^n`$ lies in $`L`$ if and only if $`y_v\in L_v`$ for all $`v\mid D`$, a condition that depends only on the coset of $`y_v`$ modulo $`D\,\mathcal O_{E,v}^n`$ since $`D\,\mathcal O_{E,v}^n\subseteq L_v\subseteq D^{-1}\mathcal O_{E,v}^n`$. Therefore the isomorphism above identifies the subgroup $`L/D\,\mathcal O_E^n`$ with $`\prod_{v\mid D} L_v/D\,\mathcal O_{E,v}^n`$, and by the same argument (with $`m=1`$) identifies $`\mathcal O_E^n/D\,\mathcal O_E^n`$ with $`\prod_{v\mid D}\mathcal O_{E,v}^n/D\,\mathcal O_{E,v}^n`$. Cancelling the finite index $`[\mathcal O_E^n\cap L:D\,\mathcal O_E^n]`$ globally and $`[\mathcal O_{E,v}^n\cap L_v:D\,\mathcal O_{E,v}^n]`$ at each $`v\mid D`$, and taking the ratio of these two finite cardinalities, we obtain

```math
[\mathcal O_E^n:L]=\frac{|\mathcal O_E^n/D\,\mathcal O_E^n|}{|L/D\,\mathcal O_E^n|}=\prod_{v\mid D}\frac{|\mathcal O_{E,v}^n/D\,\mathcal O_{E,v}^n|}{|L_v/D\,\mathcal O_{E,v}^n|}=\prod_{v\mid D}[\mathcal O_{E,v}^n:L_v]=\prod_v[\mathcal O_{E,v}^n:m_v^{-1}\mathcal O_{E,v}^n],
```

where each factor with $`v\nmid D`$ equals $`1`$ since $`L_v=\mathcal O_{E,v}^n`$. For each finite place $`v`$, let $`\varpi_v`$ be a uniformizer of $`E_v`$ and let $`q_v`$ be the cardinality of its residue field. For $`g\in\mathrm{GL}_n(E_v)`$ one has $`[\mathcal O_{E,v}^n:g\mathcal O_{E,v}^n]=|\det g|_v^{-1}`$, with the normalized absolute value $`|\varpi_v|_v=q_v^{-1}`$ (reduce $`g`$ to diagonal form by elementary divisors). Applying this to $`g=m_v^{-1}`$ yields $`[\mathcal O_{E,v}^n:m_v^{-1}\mathcal O_{E,v}^n]=|\det m_v|_v`$, and hence

```math
[\mathcal O_E^n:L]=\prod_v|\det m_v|_v=|\det m|_{\mathbb A_{E,f}}=\mathrm{ind}_{\mathbb A_{E,f}}(\det m)^{-1},
```

by [the generalized index of a finite idele](grh_gen_index_eq_inv_fin_idele_abs.md) applied to the unit $`\det m\in\mathbb A_{E,f}^\times`$ (since the [generalised index](../definitions/grh_gen_index_2.md) on units is the reciprocal of the finite idele absolute value $`\prod_v|a_v|_v`$). So $`\iota(L)`$ has covolume $`\mathrm{vol}_{\widehat{\mathcal O}}(E)^{-|n|}\mathrm{ind}_{\mathbb A_{E,f}}(\det m)^{-1}`$.

**Scaling by $`t`$.** Multiplication by the unit $`t`$ is a real-linear automorphism of $`V`$. On the complex coordinate $`(j,w)`$ it is multiplication by $`t_{j,w}\ne0`$, whose real determinant is $`|t_{j,w}|^2`$. Its determinant is therefore $`\prod_{j,w}|t_{j,w}|^2=\prod_{w\mid\infty}\left|\prod_{j\in n}t_{j,w}\right|^2`$, and $`\Lambda=t\cdot \iota(L)`$ is a full lattice of covolume

```math
\mathrm{covol}(\Lambda)=\frac{\prod_{w\mid\infty}\left|\prod_{j\in n}t_{j,w}\right|^2}{\mathrm{ind}_{\mathbb A_{E,f}}(\det m)\,\mathrm{vol}_{\widehat{\mathcal O}}(E)^{|n|}}.
```

**The fundamental domain.** Let $`b_1,\dots,b_N`$ be a $`\mathbb Z`$-basis of $`\Lambda`$, which is also an $`\mathbb R`$-basis of $`V`$, and let $`F=\{\sum_ic_ib_i:c_i\in[0,1)\}`$ be the half-open fundamental parallelepiped. It is a Borel set. Writing $`x=\sum_ix_ib_i`$, the vector $`\ell=-\sum_i\lfloor x_i\rfloor b_i`$ is the unique element of $`\Lambda`$ with $`\ell+x\in F`$. The Lebesgue volume of $`F`$ is finite and equals $`\mathrm{covol}(\Lambda)`$, so $`\mathrm{vol}_{\mathbb R}(F)`$ is the displayed value.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/FundamentalDomains.lean#L18-L37)

```lean
/-- Let t ∈ (E ⊗ ℝ)ⁿ and the finite adelic matrix m be invertible. The group of vectors
(t_{j,v}Φ_v(x_j)), x ∈ Eⁿ with mx integral, has a measurable strict fundamental domain of
volume |(∏_j t_j, det m)|_𝔸 divided by the n-th power of `volÔ`. -/
lemma exists_fundamental_domain_classLattice (t : RealVectors E n) (ht :
  IsUnit t) (m : GL n (𝔸f E)) : ∃ F, MeasurableSet F ∧ volume.real F =
  (∏ w, ‖∏ j, t j w‖ ^ 2) / genIndex m.1.det / volÔ E ^ Fintype.card n ∧ ∀ x, ∃! l :
  classLattice m⁻¹ ⊥ (.smulLeft ht.unit), l.1 + x ∈ F := .imp (fun F (And.intro f u) ↦ ⟨f, by
  have T z : ∀ w, ∃! y, t * toRealVectors y + z ∈ F ∧ frameTorsionClass m⁻¹ y = w :=
    frameTorsionClass_surjective (g := m⁻¹).forall.2 (Equiv.addRight · |>.existsUnique_congr_right.1
    (by simpa [ExistsUnique, mul_add, ht.mul_right_inj, add_assoc, mem_classLattice,
    toRealVectors_injective.eq_iff, and_assoc, @imp.swap (_ ∈ F)] using u _))
  erw [genIndex_eq_inv_finIdeleAbs m.det]
  simpa [field, ideleAbs_det_mkAdelicGL] using!
    (by simpa [field, volume_pi_pi, Measure.volume_eq_prod,
    (volume_measurePreserving_arrowProdEquivProdArrow ..).measure_preimage_equiv] using
    (congr($((lintegral_encard_rat_points (mkAdelicGL (((diagGL (ht.apply · |>.unit)).map <|
    Pi.evalRingHom _ ·), m))⁻¹ ((arrowProdEquivProdArrow ..).measurable (f.prod (.univ_pi fun _ ↦
    isOpen_Ô.measurableSet)))).trans (lintegral_congr fun _ ↦ congrArg _ (Set.encard_eq_one.2 (by
    simpa [diagonal, Set.singleton_iff_unique_mem, mulVec_eq_sum, frameTorsionClass, mul_add,
      torsionClass_eq_iff, ← prod_mk_sum, -map_neg, arrowProdEquivProdArrow] using!
      T _ (torsionClass (-_)))))).toReal)) :), u⟩) ⟨_, fundamentalDomain_measurableSet _, by
    rw [← (Module.finBasis ..).ofZLatticeBasis_span ℝ (classLattice ..)]
    apply exist_unique_vadd_mem_fundamentalDomain⟩
```
