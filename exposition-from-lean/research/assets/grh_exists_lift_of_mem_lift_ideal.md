---
type: lemma
title: "Uniform lifting on a letter component from membership in the lift ideal"
status: draft
source:
  kind: note
depends_on: [grh_tau_pow_smul_mem_ainf_lattice_of_chi, grh_mem_with_exponents_of_le, grh_mem_letter_part_iff_letter_proj, grh_coord_retract_mem_with_exponents, grh_exists_coord_retract, grh_span_kisin_loc, grh_coord_retract_sum]
uses_definitions: [grh_lift_ideal, grh_triv_lattice, grh_ext_lattice, grh_proj_triv, grh_coord_retract, grh_with_exponents, grh_std_exponent, grh_kisin_loc, grh_ainf_lattice, grh_letter_proj, grh_kisin_loc_ainf, grh_jump_lattice_forms, grh_kisin_ainf, grh_frob_e, grh_value_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.exists_lift_of_mem_liftIdeal"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "120-127"
  statement_hash: "1bbf97837cd5"
  proof_hash: "26fa1e6d6975"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$, a coefficient datum $`O`$ for $`k`$, and a pairing side $`S`$ over $`O`$. Write $`S_k\subseteq A_{\inf}`$ for the chart ring and $`f`$ for the residue degree of $`k`$. Let $`L_0=L^{\mathrm{triv}}_S`$ be the [trivial-action jump lattice](../definitions/grh_triv_lattice.md) on the lattice $`C`$ of $`S`$, with trivial $`\Gamma`$-action and jump set $`\{0\}`$ at each letter, and let $`L_1=L^{\mathrm{ext}}_S`$ be the [extension jump lattice](../definitions/grh_ext_lattice.md) determined by the cocycle map of $`S`$. Write $`\pi`$ for the [projection](../definitions/grh_proj_triv.md) $`\pi_S\colon L_1\to L_0`$ extended to the ambient modules $`W(C^\flat)\otimes_{\mathbb Z_p}L_j`$, where $`C^\flat`$ is the fraction field of the tilt of the integers of $`\mathbb C_p`$.

For a jump lattice $`L`$, put $`X^{(l)}_i(L)=X^{c_l}_i(L)`$, the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) for the [standard exponent](../definitions/grh_std_exponent.md) $`c_l(a,u)=-u\,\mathbf 1_{a\ge l}`$: the exponent at index $`a\in\mathbb N`$ for a jump $`u\in\mathbb Z`$ is $`0`$ if $`a< l`$ and $`-u`$ if $`a\ge l`$. Put $`M_{l,i}(L)=\mathfrak M^{\mathrm{loc}}(L)\cap X^{(l)}_i(L)`$, an $`S_k`$-submodule, where $`\mathfrak M^{\mathrm{loc}}(L)`$ is the [localized Kisin module](../definitions/grh_kisin_loc.md). Let $`A_0=A_{\inf}\otimes_{\mathbb Z_p}C`$ be the $`A_{\inf}`$-span [↗](../definitions/grh_ainf_lattice.md) of the elements $`1\otimes c`$ for $`c\in C`$, and let $`\mathrm{pr}_i`$ be the [letter projection](../definitions/grh_letter_proj.md) on the ambient module of $`L_0`$. For $`r,l\in\mathbb N`$ and a letter $`i\in\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field with $`p^f`$ elements in the tilt, the [lifting ideal](../definitions/grh_lift_ideal.md) is

```math
I_{r,l}(i)=(r)+\{s\in A_{\inf}:s\cdot \mathrm{pr}_i(A_0)\subseteq\pi(X^{(l)}_i(L_1))\}.
```

If $`h\in S_k`$ has image in $`I_{r,l}(i)`$, then

```math
\exists t\in S_k\ \forall y\in M_{l,i}(L_0)\ \exists x\in M_{l,i}(L_1),\qquad \pi(x)=(h-rt)\cdot y.
```

Here $`rt`$ is the natural-number multiple of $`t`$ and the scalar $`h-rt`$ acts through the inclusion of the chart ring in $`A_{\inf}`$.

## Proof

Let $`J=\{s\in A_{\inf}:s\cdot \mathrm{pr}_i(A_0)\subseteq\pi(X^{(l)}_i(L_1))\}`$. By membership in the sum $`(r)+J`$, there are $`b\in A_{\inf}`$ and $`s\in J`$ with $`h=rb+s`$ in $`A_{\inf}`$. Let $`\lambda_0\colon A_{\inf}\to S_k`$ be the $`S_k`$-linear coordinate map of the chart and choose $`t=\lambda_0(b)`$. Since $`\lambda_0`$ is the identity on the chart ring, applying it to the decomposition gives $`\lambda_0(s)=h-rt`$.

Fix $`y\in M_{l,i}(L_0)`$. At every letter of $`L_0`$ the only allowed jump is $`0`$, and for that jump the standard exponents at levels $`l`$ and $`0`$ are both zero at every index $`a`$. Thus [monotonicity of exponent-lattice membership](grh_mem_with_exponents_of_le.md) gives $`y\in X^{(0)}_i(L_0)`$ from $`y\in X^{(l)}_i(L_0)`$. The trivial action on $`L_0`$ is the zeroth power of the cyclotomic character. Therefore [the integral lattice bound for a cyclotomic power](grh_tau_pow_smul_mem_ainf_lattice_of_chi.md) at power $`0`$ gives $`\tau^0\cdot y=y\in A_0`$. Membership in $`X^{(l)}_i(L_0)`$ also puts $`y`$ in the letter-$`i`$ submodule, so [the description of the letter part as the fixed submodule of the letter projection](grh_mem_letter_part_iff_letter_proj.md) gives $`\mathrm{pr}_i(y)=y`$. Hence $`y\in \mathrm{pr}_i(A_0)`$, and $`s\in J`$ gives an element $`w\in X^{(l)}_i(L_1)`$ with $`\pi(w)=s\cdot y`$.

For $`j=0,1`$, let $`r_{L_j}`$ be the [coordinate retraction](../definitions/grh_coord_retract.md) from $`\mathfrak M_{\inf}^{\mathrm{loc}}(L_j)`$ to $`\mathfrak M^{\mathrm{loc}}(L_j)`$, where $`\mathfrak M_{\inf}^{\mathrm{loc}}(L_j)`$ is the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md). By the definition of $`X^{(l)}_i`$, $`w`$ belongs to $`\mathfrak M_{\inf}^{\mathrm{loc}}(L_1)`$ and $`y`$ belongs to $`\mathfrak M_{\inf}^{\mathrm{loc}}(L_0)`$. The latter is an $`A_{\inf}`$-submodule, so $`s\cdot y`$ belongs to it as well. Set $`x=r_{L_1}(w)`$. Its codomain gives $`x\in\mathfrak M^{\mathrm{loc}}(L_1)`$, and [the compatibility of the coordinate retraction with the letter and exponent conditions](grh_coord_retract_mem_with_exponents.md) gives $`x\in X^{(l)}_i(L_1)`$. Thus $`x\in M_{l,i}(L_1)`$.

We now show that $`\pi(x)=r_{L_0}(s\cdot y)`$. By definition, $`\pi=1\otimes\pi_S`$ is $`W(C^\flat)`$-linear (hence additive, $`A_{\inf}`$-linear, and $`S_k`$-linear) and sends each pure tensor $`a\otimes v`$ to $`a\otimes\pi_S(v)`$. In particular, $`\pi`$ maps the $`A_{\inf}`$-span [↗](../definitions/grh_ainf_lattice.md) $`A_1=\mathrm{span}_{A_{\inf}}\{1\otimes v:v\in L_1\}`$ into $`A_0`$. Since the Frobenius $`\varphi`$ acts on $`W(C^\flat)\otimes_{\mathbb Z_p}L_j`$ via Witt-vector Frobenius on the first factor and the identity on $`L_j`$, we have $`\pi(\varphi\cdot(a\otimes v))=\varphi(a)\otimes\pi_S(v)=\varphi\cdot\pi(a\otimes v)`$ on pure tensors; by additivity, $`\pi`$ commutes with $`\varphi`$ and hence with $`\varphi^{n+1}`$ for every $`n\in\mathbb N`$. Moreover, for every [de Rham form](../definitions/grh_jump_lattice_forms.md) $`\mu\in\mathcal F_{L_0}`$, the composite $`\mu\circ\pi`$ is $`A_{\inf}`$-linear and satisfies, for all $`v\in L_1`$ and $`g`$ in the chart subgroup $`\Gamma'`$,

```math
(\mu\circ\pi)(1\otimes g\cdot v)=\mu(1\otimes\pi_S(g\cdot v))=\mu(1\otimes g\cdot\pi_S(v))=g\cdot\mu(1\otimes\pi_S(v))=g\cdot(\mu\circ\pi)(1\otimes v),
```

using the $`\Gamma`$-equivariance of $`\pi_S`$ and the $`\Gamma'`$-equivariance of $`\mu`$ on $`1\otimes C`$ (writing $`g\cdot-`$ for the $`\Gamma`$-action on $`L_1`$ and $`L_0`$, and for the $`G_p`$-action on $`B_{\mathrm{dR}}`$ via $`\Gamma\to G_p`$). Thus $`\mu\circ\pi\in\mathcal F_{L_1}`$.

It follows that $`\pi`$ preserves the [Kisin module](../definitions/grh_kisin_ainf.md) over $`A_{\inf}`$, its [saturation](../definitions/grh_kisin_loc_ainf.md), and the [localized Kisin module](../definitions/grh_kisin_loc.md). Indeed, if $`z\in\mathfrak M_{\inf}(L_1)`$, then $`\tau^m\cdot z\in A_1`$ for some $`m\in\mathbb N`$ gives $`\tau^m\cdot\pi(z)=\pi(\tau^m\cdot z)\in A_0`$ by $`A_{\inf}`$-linearity, while for every $`n\in\mathbb N`$ and $`\mu\in\mathcal F_{L_0}`$ we have $`\mu(\varphi^{n+1}\cdot\pi(z))=(\mu\circ\pi)(\varphi^{n+1}\cdot z)\in B_{\mathrm{dR}}^+`$ since $`\mu\circ\pi\in\mathcal F_{L_1}`$; hence $`\pi(z)\in\mathfrak M_{\inf}(L_0)`$. Next, if $`u\in\mathfrak M_{\inf}^{\mathrm{loc}}(L_1)`$, then some finite product $`E'=\prod_{m=1}^d\varphi^{a_m}(E)`$ of images in $`A_{\inf}`$ of the [Frobenius iterates](../definitions/grh_frob_e.md) of $`E`$ (allowing the empty product $`1`$) satisfies $`E'\cdot u\in\mathfrak M_{\inf}(L_1)`$, so $`E'\cdot\pi(u)=\pi(E'\cdot u)\in\mathfrak M_{\inf}(L_0)`$, giving $`\pi(u)\in\mathfrak M_{\inf}^{\mathrm{loc}}(L_0)`$. Finally, if $`u\in\mathfrak M^{\mathrm{loc}}(L_1)`$, then $`\pi(u)\in\mathfrak M_{\inf}^{\mathrm{loc}}(L_0)`$ and for every $`\mu\in\mathcal F_{L_0}`$ we have $`\mu(\pi(u))=(\mu\circ\pi)(u)\in\mathcal K_0`$ because $`\mu\circ\pi\in\mathcal F_{L_1}`$ and both lattices use the same chart [de Rham value field](../definitions/grh_value_field.md) $`\mathcal K_0`$; hence $`\pi(u)\in\mathfrak M^{\mathrm{loc}}(L_0)`$.

Since $`w\in\mathfrak M_{\inf}^{\mathrm{loc}}(L_1)`$, [the spanning of the saturated Kisin module by the localized Kisin module](grh_span_kisin_loc.md) yields a finite index set $`I`$ and elements $`a_m\in A_{\inf}`$, $`u_m\in\mathfrak M^{\mathrm{loc}}(L_1)`$ for $`m\in I`$ such that $`w=\sum_{m\in I}a_m\cdot u_m`$. Applying [the coordinate retraction on finite sums of localized Kisin module elements](grh_coord_retract_sum.md) to $`w`$ on $`L_1`$ gives $`x=r_{L_1}(w)=\sum_{m\in I}\lambda_0(a_m)\cdot u_m`$. By $`A_{\inf}`$-linearity of $`\pi`$, we have $`s\cdot y=\pi(w)=\sum_{m\in I}a_m\cdot\pi(u_m)`$, where each $`\pi(u_m)`$ lies in $`\mathfrak M^{\mathrm{loc}}(L_0)`$ by the preceding paragraph and $`s\cdot y\in\mathfrak M_{\inf}^{\mathrm{loc}}(L_0)`$. Applying [the coordinate retraction on finite sums of localized Kisin module elements](grh_coord_retract_sum.md) on $`L_0`$, together with the $`S_k`$-linearity of $`\pi`$, gives

```math
\pi(x)=\pi\!\left(\sum_{m\in I}\lambda_0(a_m)\cdot u_m\right)=\sum_{m\in I}\lambda_0(a_m)\cdot\pi(u_m)=r_{L_0}(s\cdot y).
```

Since $`y\in\mathfrak M^{\mathrm{loc}}(L_0)`$, the defining property of the retraction in [the existence of the coordinate retraction](grh_exists_coord_retract.md) gives

```math
\pi(x)=r_{L_0}(s\cdot y)=\lambda_0(s)\cdot y=(h-rt)\cdot y.
```

The choice of $`t`$ was made before fixing $`y`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L120-L127)

```lean
/-- If f in S lies in the ideal `Lift.KummerChart.PairingSide.liftIdeal` (modulus r, level l, letter
i), there is t in S such that (f − rt)y lifts to φ^{l*}N of the extension at i for every y in
φ^{l*}N(C) at i. -/
lemma exists_lift_of_mem_liftIdeal (H : ↑f ∈ S.liftIdeal r l i) : ∃ t, ∀ y ∈
  S.trivLattice.locLetterPart l i, ∃ x ∈ S.extLattice.locLetterPart l i, S.projTriv.wittMap x =
  (f - r • t).1 • y := (mem_span_singleton_sup.1 H).imp' k.coord₀ fun t ⟨s, H, e⟩ y ⟨m, hy⟩ ↦
  (H ⟨y, ⟨_, tau_pow_smul_mem_ainfLattice_of_chi 0 (mem_withExponents_of_le
  hy), by simp [mem_letterPart_iff_letterProj.1 hy.1.2]⟩, rfl⟩).rec fun x ⟨hx, q⟩ ↦ ⟨_,
  ⟨Submodule.coe_mem _, coordRetract_mem_withExponents ⟨_, hx.1.1⟩ hx⟩, by
  simp [↓S.projTriv.map_coordRetract ⟨x, _⟩ ⟨_, smul_mem _ s m.1⟩ q, coordRetract, eq_sub_of_add_eq'
    e, k.coord₀_coe, exists_coordRetract.choose_spec _ _ m, ↓← map_nsmul, mul_comm]; rfl⟩
```
