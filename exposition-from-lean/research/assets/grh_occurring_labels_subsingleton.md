---
type: lemma
title: "Uniqueness of the occurring primitive label at a chosen place"
status: draft
source:
  kind: note
depends_on: [grh_q_eq_g, grh_is_chosen_star_iff, grh_exists_hecke_split_eq_smul, grh_exists_ring_equiv_extend_2, grh_exists_is_tame_exponent, grh_dvd_card_res_field_sub_one, grh_nat_lt_of_has_log_bound, grh_is_eigenform_of_has_hecke_poly_at, grh_spherical_compat_std, grh_is_labelled_at, grh_has_parahoric_type_has_product_label, grh_gap_inst_weil_data_e, grh_phi_algebra_map, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_has_log_bound_index_types, lib_teichmuller_multiplicative, lib_roots_irreducible_polynomial_finite_field]
uses_definitions: [grh_level_form, grh_is_split_off_level, grh_is_spherical_with, grh_has_parahoric_type, grh_is_conj_apart, grh_data_chosen, grh_is_chosen, grh_principal_rep, grh_data_chi, grh_occurring_labels, lib_unitary_group_hermitian_adelic, grh_weyl_index, grh_faithful_char, grh_alg_form, grh_char_name, grh_is_primitive_label, grh_parameters_2, grh_data_2, grh_parameters_e, grh_row_index, grh_space_2, grh_principal_forms, grh_type_kernel, grh_param_w, grh_level_places, grh_place_at, grh_hecke_operator, grh_chosen_place, grh_parameters_m_omega, grh_basis_number, grh_has_hecke_poly_at, grh_has_product_label, grh_has_label_2, grh_attached, grh_place_over, grh_is_labelled_at_2, grh_poly_kills_at, grh_eigen_part, grh_to_cyclo_field, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.occurringLabels_subsingleton"
  module: "New.GaloisRep.LabelUniqueness"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/GaloisRep/LabelUniqueness.lean"
  lines: "23-59"
  statement_hash: "988f73ee6710"
  proof_hash: "714ad7bdc4f2"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) $`(N_0,d)`$, let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$ with natural numbers $`s,r`$, and put $`E=E(P,s)`$, the [associated CM field](../definitions/grh_parameters_e.md), and $`I=I_Y`$, the set of [row indices](../definitions/grh_row_index.md). Let $`\varepsilon\colon I\to\mathbb Z^\times`$ and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I,\varepsilon)`$, at which its Gram matrix is $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the identity at the finite places. Write $`\mathcal F_D(V)`$ for the [principal forms](../definitions/grh_principal_forms.md) on $`V`$, the forms of type $`e_{l_W,\varepsilon}`$ fixed by the principal level at the chosen places above $`g_0,g_1`$; here $`e_{l_W,\varepsilon}`$ is the [type kernel](../definitions/grh_type_kernel.md) for the [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$. Write $`\rho_{D,V}`$ for the [residue-group representation](../definitions/grh_principal_rep.md) on $`\mathcal F_D(V)`$ of the product of the groups $`\mathrm{GL}_I(k_w)`$ over the chosen indices $`x=(i,w)`$, where $`k_w`$ is the residue field at $`w`$. For $`u`$ in the factor indexed by $`x`$, let $`\mathrm{in}_x(u)`$ be the tuple with entry $`u`$ at $`x`$ and identities elsewhere.

Let $`n`$ be a finite index set and let $`v\colon I\hookrightarrow n`$ be an embedding. Take a [level-places datum](../definitions/grh_level_places.md) $`\mathsf P`$ on $`E`$, with [place map](../definitions/grh_place_at.md) $`a\mapsto w_a`$ indexed by $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$. Let $`J\leq\prod_a\mathrm{GL}_n(k_{w_a})`$, let $`\chi'\colon J\to\mathbb C^\times`$ be a character, and take $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`\nu\colon V_E^\infty\to\mathbb Z`$. Let $`L\colon\mathcal F_D(V)\to\mathcal A_{\kappa,\nu}`$ be complex linear, where $`\mathcal A_{\kappa,\nu}`$ is the space of [algebraic forms with a prescribed level character](../definitions/grh_level_form.md) for $`\mathsf P`$, $`J`$ and $`\chi'`$. Its target consists of weight $`(\kappa,\nu)`$ algebraic forms on the standard definite unitary space whose right action by the inverse image of $`J`$ in the standard lattice stabilizer is through $`\chi'`$ composed with reduction. Assume that $`n`$ is nonempty and $`L`$ is injective. Write $`f_y`$ for the underlying smooth form of $`L(y)`$ and $`R`$ for right translation on the ambient space of functions.

Take $`p\colon\Sigma_f\times\mathbb N\to\mathbb C`$ and $`F\colon\Sigma_f\to(\mathbb C\to\mathbb C)`$, where $`\Sigma_f`$ is the set of finite places of $`E`$. Let $`\mathcal F_D^{\mathrm{eig}}(V,p)`$ be the simultaneous Hecke eigenspace, the intersection of the $`p(w,j)`$-eigenspaces of the [Hecke operators](../definitions/grh_hecke_operator.md) $`T_{w,j}`$ on $`\mathcal F_D(V)`$ over all pairs $`(w,j)`$. Assume that for every $`y\in\mathcal F_D^{\mathrm{eig}}(V,p)`$ and every split finite place $`w`$ for which neither $`w`$ nor $`\bar w`$ is chosen by $`D`$, the form $`f_y`$ is fixed by the part of the standard lattice stabilizer supported on $`\{w,\bar w\}`$ and satisfies, for every $`z\in\mathbb C`$,

```math
\sum_{j=0}^{|n|}(-z)^j q_w^{\binom j2}T_{w,j}f_y=F(w)(z)f_y,
```

where $`q_w`$ is the absolute norm of $`w`$ and $`T_{w,j}`$ is here the split Hecke operator for $`R`$.

Take $`x=(i,w)\in\coprod_{i\in\{0,1\}}\mathcal P_i`$, where $`\mathcal P_i`$ is the set of [chosen places](../definitions/grh_chosen_place.md) dividing both $`g_i`$ and $`\overline{\pi_G}`$. Put $`w_x=w`$, the [underlying place](../definitions/grh_data_chosen.md) of $`x`$, and $`k=k_{w_x}`$. Let $`m\in\mathbb N`$, let $`b\colon n\to\{0,\ldots,m\}`$, and take a family $`\chi=(\chi_j)_{0\le j< m}`$ of multiplicative characters of $`k`$ and a multiplicative character $`\psi`$ of $`k`$, all with values in $`\mathbb C`$ and extended by zero at zero. Assume that every $`y\in\mathcal F_D(V)`$ has the following parahoric transformation law. Block $`0`$ of $`b`$ is exactly $`v(I)`$. If $`h\in\mathrm{GL}_n(\mathcal O_{E_{w_x}})`$ reduces to a block upper triangular matrix for $`b`$, write $`h_a`$ for the diagonal block of its reduction of index $`a`$, and write $`u\in\mathrm{GL}_I(k)`$ for $`h_0`$ in the coordinates given by $`v`$. Then, with $`\iota_{w_x}`$ the split-place embedding,

```math
R(\iota_{w_x}(h))f_y
=\left(\prod_{j=0}^{m-1}\chi_j(\det h_{j+1})\right)\psi(\det u)\,f_{\rho_{D,V}(\mathrm{in}_x(u))y}.
```

An empty block has determinant $`1`$ and an empty product is $`1`$. Assume that $`j\mapsto\chi_j`$ is injective. For $`M=M_\omega(s)`$, the [residue-character order parameter](../definitions/grh_parameters_m_omega.md), assume $`\psi^M=1`$ and $`\chi_j^M=1`$ for every $`0\le j< m`$, as character identities.

Then the set $`\mathrm{Lab}_x(V,p)`$ of [occurring labels](../definitions/grh_occurring_labels.md) has at most one element. This is the set of polynomials $`c\in k[X]`$ that are monic, squarefree and irreducible, have degree $`|I|`$ and nonzero constant term, have a root in $`\bar k`$ of multiplicative order $`|k|^{|I|}-1`$, and for which the label idempotent $`e_c`$ in the group algebra acts nontrivially on some $`y\in\mathcal F_D^{\mathrm{eig}}(V,p)`$ through the representation $`\rho_{D,V}\circ\mathrm{in}_x`$ extended linearly to the group algebra.

## Proof

Put $`d_0=|I|`$ and $`q=|k|`$. The [chosen numbering of the basis indices](../definitions/grh_basis_number.md) gives $`d_0=r`$, so the power-of-three condition on $`r`$ gives $`d_0\geq 3`$. For the strict comparison used below, write $`\xi_D`$ and $`\beta_D`$ for the logarithms of the [first scale](../definitions/grh_data_x_2.md) and the [weight scale](../definitions/grh_data_b.md) of $`D`$, respectively. The upper exponent of $`1`$ is $`0`$ by [the bound for one, part 3](grh_has_log_bound_rules.md). The lower exponent of $`r`$ is $`5\xi_D`$ by [the rank bound, part 5](grh_has_log_bound_scales.md), and [the row-count bound, part 6](grh_has_log_bound_index_types.md) gives the same exponent for $`d_0`$. Since $`22\le s\le32\xi_D`$ by admissibility, $`0<5\xi_D`$, and [strict comparison for natural numbers](grh_nat_lt_of_has_log_bound.md) gives $`1< d_0`$. By the [divisibility and size bound for residue fields at chosen places](grh_dvd_card_res_field_sub_one.md), $`M^2\mid q-1`$ and $`M+1< q`$. Also $`M>0`$ by the definition of $`M_\omega(s)`$.

Let $`T=\omega_k`$ be the [chosen faithful multiplicative character](../definitions/grh_faithful_char.md) on $`\bar k`$. To see why the choice is injective, put $`p_k=\mathrm{char} k`$. The [Teichmüller representatives](../library/serre_local_fields/assets/lib_teichmuller_multiplicative.md) in the $`p_k`$-typical Witt ring of $`\bar k`$ multiply and recover their arguments in the first coordinate. Each nonzero argument belongs to the multiplicative group of a finite subfield, so its representative is a root of unity and is integral over $`\mathbb Z`$. The subring of Witt vectors integral over $`\mathbb Z`$ is a characteristic-zero domain with fraction field algebraic over $`\mathbb Q`$, hence embeds in $`\mathbb C`$. Composing gives an injective multiplicative character on $`\bar k`$, so $`T`$ is injective by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Let $`a=\mathrm{name}_T(\psi)`$ and $`a_j=\mathrm{name}_T(\chi_j)`$ in $`k^\times`$ be the [names](../definitions/grh_char_name.md) of these characters. Since character names preserve power-one relations, $`a^M=a_j^M=1`$ for every $`j`$. For an occurring label $`c`$, set $`C_c=c^{(a)}`$, the monic polynomial obtained by multiplying the roots of $`c`$ by $`a`$, namely $`C_c(X)=a^{d_0}c(a^{-1}X)`$. Since $`c`$ is a primitive label of degree $`d_0`$, it is monic, squarefree, and irreducible of degree $`d_0`$ with $`c(0)\ne0`$, and has a root $`\xi\in\bar k`$ of exact multiplicative order $`H=q^{d_0}-1>0`$. Because $`a\in k^\times`$, the polynomial $`C_c`$ is again monic of degree $`d_0`$ with constant term $`a^{d_0}c(0)\ne0`$, and root scaling $`s_a\colon k[X]\to k[X]`$ is a multiplicative bijection with inverse $`s_{a^{-1}}`$, so it preserves divisibility and units and hence preserves squarefreeness and irreducibility. Moreover, $`C_c(a\xi)=a^{d_0}c(\xi)=0`$, so $`a\xi`$ is a root of $`C_c`$. Write $`m_a`$ for the multiplicative order of $`a`$ in $`\bar k^\times`$. Since $`a^M=1`$ and $`M>0`$, we have $`m_a\mid M`$, and since $`M^2\mid q-1`$ and $`q-1\mid q^{d_0}-1=H`$, we get $`m_a^2\mid H`$. In particular $`m_a\mid H`$, so $`(a\xi)^H=a^H\xi^H=1`$. For every prime $`p\mid H`$, if $`p\mid m_a`$ then $`p\cdot m_a\mid m_a^2\mid H`$, while if $`p\nmid m_a`$ then $`m_a\mid H`$ already implies $`m_a\mid H/p`$; in either case $`m_a\mid H/p`$, so $`a^{H/p}=1`$ and therefore $`(a\xi)^{H/p}=\xi^{H/p}\ne1`$ because $`\xi`$ has order $`H`$. Thus $`a\xi`$ has exact multiplicative order $`H`$, and $`C_c`$ is a primitive label of degree $`d_0`$. In particular $`C_c`$ is irreducible and has degree greater than one, so none of the $`a_j\in k`$ is a root.

At each split place $`w`$, apply the [common Hecke scalars for a prescribed spherical eigensystem at a split place](grh_exists_hecke_split_eq_smul.md) to $`F(w)`$ and the right regular representation. It gives scalars $`t_w(j)`$, for every $`j\in\mathbb N`$, that work simultaneously for all forms satisfying the spherical condition with $`F(w)`$. Define a single family $`Q\colon\Sigma_f\to\mathbb C[X]`$ at the split places by

```math
Q(w)=\sum_{j=0}^{|n|}(-1)^j q_w^{\binom j2}t_w(j)X^{|n|-j},
```

and put $`Q(w)=0`$ elsewhere. At every split place off the chosen level, the fixed-vector hypothesis and the scalar identities show that every $`f_y`$ with $`y\in\mathcal F_D^{\mathrm{eig}}(V,p)`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`Q(w)`$ at $`w`$.

For each occurring $`c`$, choose a witness $`y_c\in\mathcal F_D^{\mathrm{eig}}(V,p)`$ on which the label idempotent acts nontrivially. The map $`y\mapsto f_y`$ into the ambient function space is injective, since it is $`L`$ followed by the inclusions of the level space into smooth forms and of smooth forms into functions. Apply [parahoric type implies product label](grh_has_parahoric_type_has_product_label.md) with this map, the local action $`\rho_{D,V}\circ\mathrm{in}_x`$, and the witness $`y_c`$. The required parahoric identity and injectivity of the family $`\chi`$ are hypotheses, and the root exclusions for $`C_c`$ were proved above. This shows that $`f_{y_c}`$ [has a product label](../definitions/grh_has_product_label.md) at $`w_x`$ with main factor $`C_c`$, characters $`\chi_j`$, and multiplicities $`b_j=|\{u\in n:b(u)=j+1\}|`$. This implies $`f_{y_c}\ne0`$, because the [label](../definitions/grh_has_label_2.md) condition contained in it requires a weighted sum of translates of $`f_{y_c}`$ to be nonzero. Now, since [Hecke polynomials at split places off the level imply the eigenform property](grh_is_eigenform_of_has_hecke_poly_at.md), each $`f_{y_c}`$ is an eigenform for the same $`Q`$.

Suppose $`c`$ and $`c'`$ both occur. Work at the auxiliary prime $`2`$. Since the complex numbers and the algebraic closure of the $`2`$-adic field have the same cardinality, [extending compatible embeddings to an isomorphism](grh_exists_ring_equiv_extend_2.md) over $`\mathbb Q`$ fixes a coefficient isomorphism $`\iota_2\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_2`$. Use the [chosen embedding](../definitions/grh_to_cyclo_field.md) $`E\hookrightarrow\mathbb Q(\zeta_{N_1d})\subseteq\Omega`$, where $`N_1=N_1(P,s)`$ and $`\Omega=\overline{\mathbb Q}`$. The target forms use the CM type $`\Phi`$ whose embeddings [restrict to the inclusion](grh_phi_algebra_map.md) of the [imaginary quadratic field](../definitions/grh_parameters_k.md) $`K`$ in $`\mathbb C`$. Since $`P`$ is admissible and $`s\in\mathbb N`$, the [construction of Weil data on the parameter field](grh_gap_inst_weil_data_e.md) gives a datum for this very $`(E(P,s),\Phi)`$, with distinguished element $`-1/\sqrt{-d}`$ and finite idele $`\alpha(P,s)`$. Use this datum in both compatibility theorems. The existence part of the [spherical local–global compatibility for definite unitary groups](grh_spherical_compat_std.md) applied to $`f_{y_c}`$ at $`w_x`$ gives a representation $`r`$ [attached](../definitions/grh_attached.md) to the family $`Q`$. The place $`w_x`$ is chosen above $`g_i`$, so its conjugate is unchosen by [the conjugation criterion](grh_is_chosen_star_iff.md). Thus $`w_x\ne\bar w_x`$, as required for [local–global compatibility for a product label at a split place](grh_is_labelled_at.md), which applies to every representation attached to the eigenform's system. It therefore applies to this same $`r`$ with each of $`f_{y_c}`$ and $`f_{y_{c'}}`$, since both are eigenforms for $`Q`$.

Let $`A=A_{w_x}`$ be the [chosen valuation subring](../definitions/grh_place_over.md) of the fixed algebraic closure $`\Omega`$ over $`w_x`$. By the [existence of tame exponents](grh_exists_is_tame_exponent.md) there is an inertia element $`\sigma`$ at $`A`$ with tame exponent $`1`$ for $`T`$ and the parameter $`d_0!`$. The valuation of $`2`$ at $`A`$ is $`1`$. Indeed, $`2`$ has upper exponent $`2`$ by [the numeral bound, part 2](grh_has_log_bound_rules.md), and $`g_i`$ has lower exponent $`10\beta_D`$ by [the prime bound, part 14](grh_has_log_bound_scales.md). The scale inequalities give $`\beta_D\ge 10^{12}\xi_D`$ and $`\xi_D\ge22/32`$, so $`2<10\beta_D`$. Thus $`2< g_i`$ by [strict comparison for natural numbers](grh_nat_lt_of_has_log_bound.md). Since $`w_x`$ contains $`g_i`$, the description of natural-number casts in a prime ideal above a rational prime shows that it does not contain $`2`$, and the criterion for natural numbers of valuation one at a place lying over a finite place gives the valuation assertion.

For $`e\in\{c,c'\}`$ let $`B_e=C_e\prod_{j=0}^{m-1}(X-a_j)^{b_j}`$. Write $`\theta(u)=\iota_2(T(u))`$ for $`u\in\bar k`$. Both maps in this composite are injective, and $`\theta`$ is multiplicative and sends $`1`$ to $`1`$. The conclusion that $`B_e`$ is [tamely labelled](../definitions/grh_is_labelled_at_2.md) at tame exponent $`1`$ gives the polynomial

```math
H_e(X)=\prod_{u\in\mathrm{roots}_{\bar k}(B_e)}(X-\theta(u)),
```

where the product uses the roots in $`\bar k`$ with multiplicity. Since $`2`$ has valuation $`1`$ at $`A`$, the [annihilation](../definitions/grh_poly_kills_at.md) and determinant clauses give $`H_e(r(\sigma))=0`$ and $`\det r(\sigma)=\prod_{\lambda\in\mathrm{roots}(H_e)}\lambda`$.

If $`C_c\ne C_{c'}`$, these monic irreducible polynomials have no common root in $`\bar k`$. A common root would have a minimal polynomial over $`k`$ dividing both, forcing equality by irreducibility and monicity. Every root $`\lambda`$ of the characteristic polynomial of $`r(\sigma)`$ is a root of both $`H_c`$ and $`H_{c'}`$, since roots of the characteristic polynomial are roots of any annihilating polynomial. Thus $`\lambda=\theta(u)`$ for an element $`u`$ that occurs as a root of both $`B_c`$ and $`B_{c'}`$, by injectivity of $`\theta`$. The only possible common roots of those products are among the $`a_j`$. Hence every such $`\lambda`$ satisfies $`\lambda^M=1`$. The characteristic polynomial splits over $`\overline{\mathbb Q}_2`$, so the formula for the determinant as the product of its roots, counted with multiplicity, yields $`(\det r(\sigma))^M=1`$.

On the other hand, the determinant formula from $`H_c`$, together with multiplicativity of $`\theta`$, gives

```math
\det r(\sigma)
=\theta\!\left(\prod_{u\in\mathrm{roots}_{\bar k}(C_c)}u\right)\prod_{j=0}^{m-1}\theta(a_j)^{b_j}.
```

All factors in the second product have $`M`$-th power $`1`$. Taking $`M`$-th powers and using injectivity of $`\theta`$ gives $`(\prod_{u\in\mathrm{roots}_{\bar k}(C_c)}u)^M=1`$. The primitive root $`a\xi`$ of $`C_c`$ has order $`H=q^{d_0}-1`$. Since $`C_c`$ is irreducible of degree $`d_0`$ over the field of $`q`$ elements, its [roots form one Frobenius orbit](../library/lidl_finite_fields/assets/lib_roots_irreducible_polynomial_finite_field.md). Their product is $`(a\xi)^{1+q+\cdots+q^{d_0-1}}=(a\xi)^{H/(q-1)}`$, of exact order $`q-1`$. But $`0< M< q-1`$. This contradiction proves $`C_c=C_{c'}`$. Finally the multiplicative equivalence of polynomial root scaling $`s_a`$ makes root scaling by $`a`$ bijective, with inverse scaling by $`a^{-1}`$, and thus $`c=c'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/GaloisRep/LabelUniqueness.lean#L23-L59)

```lean
/-- Let L inject level g forms on V into definite algebraic forms, make the p-part spherical with
fixed eigenvalues at split places off g, and intertwine the parabolic action at x up to ψ∘det and
distinct χ_l∘det, of orders dividing Mω. Then `Data.occurringLabels` V p x has at most one element.

This is one step toward showing that good forms on different unitary groups have equal traces. -/
lemma Data.occurringLabels_subsingleton {v : _ ↪ n} {S J χ' κ ν} {L : _ →ₗ[ℂ] LevelPlaces.LevelForm
  S J χ' κ ν} [Nonempty n] (hL : (⇑L).Injective) {p} {F : _ → _} (hF : ∀ y ∈ D.eigenPart V p, ∀ w
  (h : D.IsSplitOffLevel w), IsSphericalWith (rightRegular ..) h.1 (F w) (L y).toSmoothForm.1) x {m
  b} χ ψ (hk : ∀ y, HasParahoricType (s := m) (L y).toSmoothForm.1 (D.isConjApart_chosen.2 x x) v b
  ψ χ fun g ↦ (L (D.principalRep V (Pi.mulSingle x g) y)).1.1) (hχ : χ.Injective) (hψ : ψ ^ P.Mω D.s
  = 1) (hM : ∀ l, χ l ^ P.Mω D.s = 1) : (D.occurringLabels V p x).Subsingleton := fun _ J _ J' ↦ by
  choose! t e using fun w (h : _ ≠ w) ↦ exists_heckeSplit_eq_smul (hw := h) (π :=
    rightRegular ℂ (Gf _ n) (WeylIndex n κ → ℂ)) (F w)
  let T := faithfulChar (ResField (D.chosen x))
  obtain ⟨_ : ThePrime 2, _ : PadicIso 2, s, G⟩ := {},
    ⟨(exists_ringEquiv_extend mk_complex_eq_mk_padicAlgCl (Rat.castHom _) (algebraMap ..)).choose⟩,
    (exists_isTameExponent T (D.chosen x).isPlaceOver_placeOver _).1
  have k {c} (J : c ∈ D.occurringLabels V p x) := J.2.elim fun y a ↦
    have z := J.1.scaleRoots _ (charName_pow_eq_one hψ) (D.dvd_card_resField_sub_one x).2.1
    have H := (hk y).hasProductLabel ((AlgForm ..).subtype.domRestrict _ ∘ₗ L) (fun _ _ h ↦
      hL congr(⟨⟨$h, _⟩, _⟩)) a.2 hχ fun _ ↦
      z.2.1.not_isRoot_of_natDegree_ne_one (z.1.2.2.1 ▸ D.nat_lt_of_hasLogBound.ne')
    have E := D.isEigenform_of_hasHeckePolyAt (H.2.2.2.2 <| by simp [·]) (hF y a.1 · · |> fun b ↦
      ⟨b.1, _, rfl, e _ _ _ b⟩)
    (⟨z, (sphericalCompat_std x.2 (L y).toSmoothForm.2 E).1, fun {r} h ↦
      (Attached.isLabelledAt (r := r) (L y).toSmoothForm.2 E h H G.1).2.2 G⟩ : _ ∧ _ ∧ _)
  obtain ⟨⟨i, ⟨r, h⟩, B⟩, ⟨i', -, B'⟩, l⟩ := k J, k J', G.1.valuation_natCast_eq_one_iff.2
    (Nat.not_dvd_of_pos_of_lt two_pos D.nat_lt_of_hasLogBound ∘ (FinPlace.natCast_mem_iff_dvd _
    x.2.2.2).1)
  have e j := by simpa using congr(ιℓ (T (algebraMap _ _ (charName T $(hM j)).1)))
  refine (scaleRootsEquiv (charName T ψ)).injective (by_contra fun hN ↦
    i.isPrimitiveRoot_prod_roots.1.pow_ne_one_of_pos_of_lt NeZero.out (D.dvd_card_resField_sub_one
    x).2.2.le_pred (IsFaithfulMulChar.injective (ιℓ.injective ?_)))
  simpa [← det_eq_prod_roots_charpoly, Multiset.nsmul_singleton, roots_multiset_prod, roots_mul, e,
    Polynomial.map_prod, map_multiset_prod, Multiset.map_bind, prod_eq_zero_iff, roots_prod, aroots,
    X_ne_C, List.prod_ofFn, i.2.1.ne_zero, ← prod_pow, ← pow_mul, pow_mul', mul_pow, T, (B h).2 l]
    using (MonoidHom.mker (powMonoidHom (P.Mω D.s))).multiset_prod_mem _ fun _ ↦ by
    clear * - hN i i' e
    simp_all [eval_multiset_prod, prod_eq_zero_iff, ← eq_iff_aeval_eq_zero, IsPrimitiveLabel,
      IsLabel, scaleRootsEquiv]
    grind [IsFaithfulMulChar] ∘ imp_and.2 ⟨isRoot_of_isRoot_charpoly ((B h).1.1 l),
    isRoot_of_isRoot_charpoly ((B' h).1.1 l)⟩ ∘ isRoot_of_mem_roots
```
