---
type: lemma
title: "Testing Hodge filtration membership using a Hodge basis"
status: draft
source:
  kind: note
depends_on: [grh_exists_functional_extend, grh_apply_eq_of_mem_frac_span, grh_equivariant_iff_basis_values, grh_ainf_lattice_eq_span_basis, grh_letter_proj_mk_mem_ainf_lattice, grh_in_class_is_pot_crys, grh_is_pot_crys_exists_hodge_basis]
uses_definitions: [grh_frac_span, grh_forms_of_type, grh_functional, lib_bdr, grh_hodge_fil, grh_t_unit_2, grh_basis_values, grh_letter_proj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_hodgeFil_of_hodge_basis"
  module: "New.Lift.HodgeExpansion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/HodgeExpansion.lean"
  lines: "102-118"
  statement_hash: "ecdc59f096fd"
  proof_hash: "29a8d0a0b813"
---

## Statement

Let $`p`$ be prime and let $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ be a group homomorphism with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with subgroup $`\Gamma'`$ and degree parameter $`f`$, a coefficient object $`O`$ for the chart, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying module of $`L`$ and $`\rho`$ for its representation. Set $`A_{\inf}=W(\mathcal O_C^\flat)`$, where $`\mathcal O_C^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$, and let $`C^\flat`$ be its fraction field. Put $`X=W(C^\flat)\otimes_{\mathbb Z_p}T`$ and $`\mathcal F=\mathrm{Hom}_{A_{\inf}}(X,B_{\mathrm{dR}})`$, the [de Rham-valued functionals](../definitions/grh_functional.md), with $`B_{\mathrm{dR}}`$ acting on $`\mathcal F`$ by multiplication on values. For $`r\in\mathbb Z`$ write $`\mathrm{Fil}^rB_{\mathrm{dR}}=t^rB_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$ for the [de Rham filtration](../definitions/grh_hodge_fil.md), with integer powers of [Fontaine’s period](../definitions/grh_t_unit_2.md) $`t`$ taken in $`B_{\mathrm{dR}}^\times`$.

Fix $`x\in X`$, a chart letter $`i\in\mathbb F_{p^{f}}^\times`$, an integer $`n`$, and $`\mu\in\mathcal F`$. Assume that $`x`$ belongs to the [saturation](../definitions/grh_frac_span.md) $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ of $`A_{\inf}\otimes_{\mathbb Z_p}T=\mathrm{span}_{A_{\inf}}\{1\otimes v:v\in T\}`$ by the non-zero-divisors of $`A_{\inf}`$. Thus some non-zero-divisor $`a\in A_{\inf}`$ satisfies $`ax\in\mathrm{span}_{A_{\inf}}\{1\otimes v:v\in T\}`$.

Assume that for every $`\kappa\in\mathbb Z`$, every $`\nu\in\mathcal F`$ satisfying both

```math
\begin{aligned}
\nu(1\otimes\rho(g)v)&=j(g)\cdot\nu(1\otimes v) &&(v\in T,\ g\in\Gamma'),\\
\nu\bigl(\mathrm{pr}_i(1\otimes v)\bigr)&\in \mathrm{Fil}^{-\kappa}B_{\mathrm{dR}} &&(v\in T),
\end{aligned}
```

and every $`B_{\mathrm{dR}}`$-linear map $`D\colon\mathcal F\to B_{\mathrm{dR}}`$ satisfying the following two conditions, one has $`D(\mu)\nu(x)\in \mathrm{Fil}^nB_{\mathrm{dR}}`$:

1. For every $`\lambda\in\mathcal F`$ and every $`r\in\mathbb Z`$, if $`\lambda(1\otimes v)\in \mathrm{Fil}^rB_{\mathrm{dR}}`$ for all $`v\in T`$, then $`D(\lambda)\in \mathrm{Fil}^{r+\kappa}B_{\mathrm{dR}}`$.
2. For every $`\lambda,\lambda'\in\mathcal F`$ and every $`g\in\Gamma'`$, if $`\lambda'(1\otimes\rho(g)v)=j(g)\cdot\lambda(1\otimes v)`$ for all $`v\in T`$, then $`D(\lambda')=j(g)\cdot D(\lambda)`$.

Here $`\mathrm{pr}_i`$ is the [letter projection](../definitions/grh_letter_proj.md), the endomorphism $`q^{-1}\sum_{a=0}^{q-1}([i]^{-1}\zeta)^a`$ of $`X`$, where $`q=|\mathbb F_{p^{f}}^\times|`$, $`q^{-1}`$ is taken in $`\mathbb Z_p`$, the Teichmüller lift $`[i]`$ acts as a scalar on the Witt vector factor, and the coefficient root $`\zeta`$ acts on $`T`$.

Then $`\mu(x)\in \mathrm{Fil}^nB_{\mathrm{dR}}`$.

## Proof

The module $`T`$ is finite free over $`O`$, and $`O`$ is finite free over $`\mathbb Z_p`$. The compatible scalar actions therefore make $`T`$ finite free over $`\mathbb Z_p`$. Choose a basis $`(e_l)_{l\in I}`$ of $`T`$ over $`\mathbb Z_p`$, indexed by a set $`I`$ with $`\mathrm{rank}_{\mathbb Z_p}T`$ elements, and write $`\mathrm{ev}_{1\otimes e}(\lambda)=(\lambda(1\otimes e_l))_{l\in I}`$ as a row vector, the [values](../definitions/grh_basis_values.md) of $`\lambda`$ on the basis. Write $`R_g`$ for the matrix of $`\rho(g)`$ in this basis, viewed over $`B_{\mathrm{dR}}`$.

Since $`j\colon\Gamma\to G_p`$ has open image, $`O`$ is a commutative $`\mathbb Z_p`$-algebra, and the jump lattice $`L`$ supplies a finite free $`O`$-module $`T`$ with compatible $`\mathbb Z_p`$-module structure, an $`O`$-linear $`\Gamma`$-representation $`\rho`$, and the class condition with respect to the principal filter on $`\Gamma'`$, the everywhere-false predicate, and the jump-bound sets of $`L`$, [potential crystallinity of a lattice in the prescribed class](grh_in_class_is_pot_crys.md) shows that $`\rho`$ is potentially crystalline. Since $`I`$ is finite and $`(e_l)_{l\in I}`$ is a $`\mathbb Z_p`$-basis of $`T`$, all hypotheses of [Hodge basis of a potentially crystalline lattice](grh_is_pot_crys_exists_hodge_basis.md) over $`B_{\mathrm{dR}}`$ are met. Property 4 of that theorem gives integers $`\kappa_m`$ for $`m\in I`$ and an invertible matrix $`P`$ over $`B_{\mathrm{dR}}^+`$ such that, writing $`P`$ also for its scalar extension to $`B_{\mathrm{dR}}`$,

```math
A=P\mathrm{diag}(t^{\kappa_m}),\qquad R_g\,j(g)(A)=A\quad(g\in\Gamma).
```

The action on matrices is entrywise. The matrix $`A`$ is invertible over $`B_{\mathrm{dR}}`$, since $`P`$ and each diagonal entry are invertible there. The two entry formulas used below are

```math
A_{lm}=P_{lm}t^{\kappa_m},\qquad (A^{-1})_{ml}=t^{-\kappa_m}(P^{-1})_{ml}.
```

For each $`m\in I`$, first define a $`\mathbb Z_p`$-linear map $`T\to B_{\mathrm{dR}}`$ by sending $`e_l`$ to $`(A^{-1})_{ml}`$. By [the extension of a lattice functional to the Witt-vector tensor product](grh_exists_functional_extend.md) it extends along $`v\mapsto 1\otimes v`$ to a functional $`\nu_m\in\mathcal F`$. Thus $`\mathrm{ev}_{1\otimes e}(\nu_m)`$ is row $`m`$ of $`A^{-1}`$, and $`\mathrm{ev}_{1\otimes e}(\nu_m)A`$ is the $`m`$-th standard row. For each $`g\in\Gamma'`$, this standard row is fixed by the entrywise action of $`j(g)`$, which fixes $`0`$ and $`1`$. The reverse implication of [the description of equivariance by basis values](grh_equivariant_iff_basis_values.md), using $`R_gj(g)(A)=A`$ and the invertibility of $`A`$, gives

```math
\nu_m(1\otimes\rho(g)v)=j(g)\cdot\nu_m(1\otimes v)\qquad(v\in T).
```

Each value $`\nu_m(1\otimes e_l)`$ lies in $`\mathrm{Fil}^{-\kappa_m}B_{\mathrm{dR}}`$ by the entry formula for $`A^{-1}`$ and the fact that $`P^{-1}`$ is defined over $`B_{\mathrm{dR}}^+`$. The filtration step is a $`B_{\mathrm{dR}}^+`$-submodule and hence an $`A_{\inf}`$-submodule by restriction of scalars. It follows from $`A_{\inf}`$-linearity and [the spanning](grh_ainf_lattice_eq_span_basis.md) of the $`A_{\inf}`$-lattice by the basis tensors that $`\nu_m`$ sends the entire $`A_{\inf}`$-lattice into $`\mathrm{Fil}^{-\kappa_m}B_{\mathrm{dR}}`$. Since [letter projections of pure tensors lie in the integral lattice](grh_letter_proj_mk_mem_ainf_lattice.md), the projection of every $`1\otimes v`$ lies in this lattice. This verifies the second condition for $`\nu_m`$ to have type $`\kappa_m`$ at $`i`$, that is, $`\nu_m\in\mathcal F_L(i,\kappa_m)`$ (the [forms of type](../definitions/grh_forms_of_type.md) $`(i,\kappa_m)`$).

Define $`D_m(\lambda)=(\mathrm{ev}_{1\otimes e}(\lambda)A)_m`$. Evaluation on the basis tensors, right multiplication by $`A`$, and taking the $`m`$-th coordinate are all $`B_{\mathrm{dR}}`$-linear. If $`\lambda(1\otimes v)\in \mathrm{Fil}^rB_{\mathrm{dR}}`$ for all $`v\in T`$, then $`\mathrm{ev}_{1\otimes e}(\lambda)_l\in \mathrm{Fil}^rB_{\mathrm{dR}}`$ for every $`l`$. Also $`A_{lm}\in \mathrm{Fil}^{\kappa_m}B_{\mathrm{dR}}`$. By multiplicativity of the de Rham filtration, each summand $`\mathrm{ev}_{1\otimes e}(\lambda)_l A_{lm}`$ lies in $`\mathrm{Fil}^{r+\kappa_m}B_{\mathrm{dR}}`$. The same holds for their sum $`D_m(\lambda)`$. If $`\lambda,\lambda'`$ satisfy the equivariance premise for some $`g\in\Gamma'`$, the forward implication of the description of equivariance by basis values gives $`\mathrm{ev}_{1\otimes e}(\lambda')A=j(g)\cdot(\mathrm{ev}_{1\otimes e}(\lambda)A)`$. Taking coordinate $`m`$ proves the second condition on $`D_m`$. The hypothesis thus gives $`D_m(\mu)\nu_m(x)\in \mathrm{Fil}^nB_{\mathrm{dR}}`$ for each $`m`$.

Set $`\eta=\sum_{m\in I}D_m(\mu)\nu_m`$. The row $`\mathrm{ev}_{1\otimes e}(\eta)`$ is the sum of the rows of $`A^{-1}`$ weighted by the coordinates of $`\mathrm{ev}_{1\otimes e}(\mu)A`$, so $`\mathrm{ev}_{1\otimes e}(\eta)=(\mathrm{ev}_{1\otimes e}(\mu)A)A^{-1}=\mathrm{ev}_{1\otimes e}(\mu)`$. Since $`x`$ belongs to the saturation, [basis values determine a functional on the saturated lattice](grh_apply_eq_of_mem_frac_span.md), which gives $`\eta(x)=\mu(x)`$. Therefore

```math
\mu(x)=\sum_{m\in I}D_m(\mu)\nu_m(x)\in \mathrm{Fil}^nB_{\mathrm{dR}},
```

by closure of $`\mathrm{Fil}^nB_{\mathrm{dR}}`$ under finite sums. This also covers rank zero, where the sum is zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/HodgeExpansion.lean#L102-L118)

```lean
/-- For x in Frac(A_inf) ⊗ L: μ(x) ∈ tⁿB_dR^+ provided D(μ)ν(x) ∈ tⁿB_dR^+ for all κ, all ν of type
κ at i, and all Γ'-equivariant B_dR-linear maps D on functionals with D(μ') ∈ t^{m+κ}B_dR^+ whenever
μ'(1 ⊗ L) ⊂ t^mB_dR^+. -/
lemma mem_hodgeFil_of_hodge_basis (hx : x ∈ fracSpan) (H : ∀ κ, ∀ ν ∈ L.formsOfType i κ, ∀ D :
  L.Functional →ₗ[BdR] _, (∀ μ n, (∀ t, μ (.mk 1 t) ∈ hodgeFil n) → D μ ∈ hodgeFil (n + κ)) →
  (∀ μ μ' (g : k.Γ'), (∀ t, μ' (.mk 1 (L.ρ g t))
  = toGp g • μ (.mk 1 t)) → D μ' = toGp g • D μ) → D μ * ν x ∈ hodgeFil n) : μ x ∈ hodgeFil n := by
  obtain ⟨κ, -, -, -, -, P, G⟩ := L.inClass.isPotCrys.exists_hodge_basis (finBasis ..)
  let A := P.map (algebraMap ..).mapMatrix.1 *
    (MulEquiv.piUnits.symm (tUnit ^ κ ·)).map (diagonalRingHom ..).1
  choose ν e using (exists_functional_extend <| (finBasis ..).constr ℕ <| A.2 ·)
  have hν m : basisValues (ν m) = A.2 m := funext (by simp [basisValues, e])
  simpa [apply_eq_of_mem_fracSpan μ (∑ m, (basisValues μ ᵥ* A) m • ν m) (by simp [hν,
    ← vecMul_eq_sum]) hx] using sum_mem fun m _ ↦ H (κ m) _ ⟨forall_comm.1 fun g ↦
    (equivariant_iff_basisValues A.isUnit (G g)).2 (by simp [funext_iff, hν,
    ← mul_apply_eq_vecMul]), fun t ↦ mem_span.1 (ainfLattice_eq_span_basis.le
    (letterProj_mk_mem_ainfLattice t)) (comap _ ((hodgeFil ..).restrictScalars
    _)) (by simp [e, A, mem_hodgeFil, mul_comm])⟩ (.proj m ∘ₗ vecMulLinear A ∘ₗ
    basisValues) (fun _ _ h ↦ sum_mem fun l _ ↦ mul_mem_hodgeFil (h _) (mem_hodgeFil.2 ⟨P.1 l m, by
    simp [A]⟩)) fun _ _ g h ↦ congrFun ((equivariant_iff_basisValues A.isUnit (G g)).1 h) m
```
