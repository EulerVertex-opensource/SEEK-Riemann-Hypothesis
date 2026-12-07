---
type: lemma
title: "Galois stability of the Kisin lattice over $A_{\\inf}$"
status: draft
source:
  kind: note
depends_on: [grh_frob_group_smul_smul, grh_smul_mem_ainf_lattice, grh_phi_mul_comm, grh_conj_form_mem_forms, grh_tau_dvd_of_theta_frob_end, grh_period_ring_actions]
uses_definitions: [grh_kisin_ainf, grh_frob_group_inr, grh_kummer_chart_coeffs, grh_jump_lattice, grh_ainf_lattice, grh_jump_lattice_forms, grh_jump_lattice_conj_form, lib_fontaine_theta, lib_ainf_cyclotomic_elements]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_mem_kisinAinf"
  module: "Lib.PadicHodge.WachGamma.GaloisOnFrames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/GaloisOnFrames.lean"
  lines: "31-35"
  statement_hash: "2bd8c88c949f"
  proof_hash: "505d32b4a4f9"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with distinguished subgroup $`\Gamma'\le\Gamma`$, [coefficient data](../definitions/grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](../definitions/grh_jump_lattice.md) $`L`$ over $`O`$. Write $`T`$ for the underlying lattice, with representation $`\rho`$, and put $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$. The action of the Frobenius group $`\varphi^{\mathbb Z}\times\Gamma`$ on $`M`$ is given on pure tensors by $`(\varphi^r,h)\cdot(w\otimes y)=\varphi^r(j(h)\cdot w)\otimes\rho(h)y`$. Write $`gx`$ for $`(\varphi^0,g)\cdot x`$ and $`\varphi^r x`$ for $`(\varphi^r,1)\cdot x`$.

Let $`A_{\inf}=W(\mathcal O_C^\flat)`$, let $`P=A_{\inf}\otimes_{\mathbb Z_p}T`$ be the $`A_{\inf}`$-span [↗](../definitions/grh_ainf_lattice.md) in $`M`$ of the elements $`1\otimes y`$ for $`y\in T`$, and put $`\tau=[\varepsilon^{1/p}]-1`$. Let $`\mathcal F_L`$, the set of [de Rham forms](../definitions/grh_jump_lattice_forms.md) on $`L`$, consist of the $`A_{\inf}`$-linear maps $`\mu\colon M\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho(h)y)=j(h)\cdot\mu(1\otimes y)`$ for every $`y\in T`$ and every $`h\in\Gamma'`$. The [Kisin submodule](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}`$ consists of those $`x\in M`$ satisfying both

```math
\exists m\in\mathbb N,\quad \tau^m x\in P,
\qquad
\forall n\in\mathbb N\;\forall\mu\in\mathcal F_L,\quad \mu(\varphi^{n+1}x)\in B_{\mathrm{dR}}^+,
```

where $`B_{\mathrm{dR}}^+`$ is viewed in its fraction field $`B_{\mathrm{dR}}`$ and $`\mathbb N`$ includes zero.

For every $`x\in M`$ and every $`g\in\Gamma`$ such that $`ghg^{-1}\in\Gamma'`$ for every $`h\in\Gamma'`$, membership $`x\in \mathfrak M_{\inf}`$ implies $`gx\in \mathfrak M_{\inf}`$.

## Proof

Assume $`x\in \mathfrak M_{\inf}`$. Choose $`m\in\mathbb N`$ with $`\tau^m x\in P`$. The action preserves $`P`$ by [stability](grh_smul_mem_ainf_lattice.md) of the $`A_{\inf}`$-lattice under Frobenius and Galois action, and it is semilinear over $`A_{\inf}`$ by [semilinearity of the Frobenius–Galois action](grh_frob_group_smul_smul.md). Thus

```math
g(\tau^m x)=(j(g)\cdot\tau)^m(gx)\in P.
```

Let $`\sigma\in G_p`$ be arbitrary. On $`A_{\inf}=W(\mathcal O_C^\flat)`$, the $`G_p`$-action of [Frobenius, Galois actions, and scalar structures on the period rings, part 7](grh_period_ring_actions.md) and the Witt-vector Frobenius $`\varphi`$ come from the commuting $`\mathbb N\times G_p`$-action on $`\mathcal O_C^\flat`$ (as $`G_p`$ acts by ring automorphisms and hence commutes with $`y\mapsto y^p`$), so $`\varphi^{r+1}(\sigma\cdot\tau)=\sigma\cdot\varphi^{r+1}(\tau)`$ for every $`r\in\mathbb N`$. By definition of the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`\tau=[\varepsilon^{1/p}]-1`$ with $`(\varepsilon^{1/p})^p=\varepsilon`$ and $`\varepsilon^\sharp=1`$. Since $`\varphi`$ is a ring endomorphism of $`A_{\inf}`$ with $`\varphi([y])=[y^p]=[y]^p`$ on Teichmüller lifts, we have $`\varphi(\tau)=[\varepsilon]-1`$ and hence $`\varphi^{r+1}(\tau)=[\varepsilon]^{p^r}-1`$ for every $`r\in\mathbb N`$. Because [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$ is a $`G_p`$-equivariant ring homomorphism satisfying $`\theta([y])=y^\sharp`$, it follows that for every $`r\in\mathbb N`$,

```math
\theta\bigl(\varphi^{r+1}(\sigma\cdot\tau)\bigr)
=\theta\bigl(\sigma\cdot\varphi^{r+1}(\tau)\bigr)
=\sigma\cdot\theta\bigl([\varepsilon]^{p^r}-1\bigr)
=\sigma\cdot\bigl((\varepsilon^\sharp)^{p^r}-1\bigr)
=\sigma\cdot(1^{p^r}-1)
=0.
```

By [divisibility](grh_tau_dvd_of_theta_frob_end.md) by $`\tau`$ from vanishing under Fontaine's map at all positive Frobenius iterates, $`\tau\mid \sigma\cdot\tau`$ in $`A_{\inf}`$. In particular, $`\tau\mid j(g)\cdot\tau`$. Taking $`\sigma=j(g)^{-1}`$ and applying the ring automorphism $`j(g)`$ to $`\tau\mid j(g)^{-1}\cdot\tau`$ gives $`j(g)\cdot\tau\mid\tau`$. Mutual divisibility in the integral domain $`A_{\inf}`$ makes the elements associates, so $`\tau=v(j(g)\cdot\tau)`$ for some unit $`v\in A_{\inf}^{\times}`$. Hence $`\tau^m=v^m(j(g)\cdot\tau)^m`$, and multiplying $`(j(g)\cdot\tau)^m(gx)\in P`$ by $`v^m`$ gives $`\tau^m(gx)\in P`$, since $`P`$ is an $`A_{\inf}`$-submodule. This supplies a witness for the saturation condition on $`gx`$.

Fix $`n\in\mathbb N`$ and $`\mu\in\mathcal F_L`$. The [conjugate form](../definitions/grh_jump_lattice_conj_form.md) $`\mu^g`$ is the $`A_{\inf}`$-linear map given by

```math
\mu^g(v)=j(g)^{-1}\cdot\mu(gv).
```

To see why it lies in $`\mathcal F_L`$, take $`y\in T`$ and $`h\in\Gamma'`$. Put $`h'=ghg^{-1}\in\Gamma'`$. Using $`\rho(g)\rho(h)=\rho(h')\rho(g)`$, equivariance of $`\mu`$ on $`1\otimes T`$ gives

```math
\begin{aligned}
\mu^g(1\otimes\rho(h)y)
&=j(g)^{-1}\cdot\mu(1\otimes\rho(h')\rho(g)y)\\
&=(j(g)^{-1}j(h'))\cdot\mu(1\otimes\rho(g)y)\\
&=j(h)\cdot\mu^g(1\otimes y).
\end{aligned}
```

This is the equivariance of [conjugation on the unit tensors](grh_conj_form_mem_forms.md). Applying the de Rham condition on $`x`$ to $`\mu^g`$ gives $`\mu^g(\varphi^{n+1}x)\in B_{\mathrm{dR}}^+`$. The subgroup action commutes with $`\varphi^{n+1}`$ by [centrality of the Frobenius generator](grh_phi_mul_comm.md), so

```math
j(g)\cdot\mu^g(\varphi^{n+1}x)
=\mu(g\varphi^{n+1}x)
=\mu(\varphi^{n+1}(gx)).
```

Since the $`G_p`$-action on $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ is induced on fractions from the $`G_p`$-action on $`B_{\mathrm{dR}}^+`$ by [Frobenius, Galois actions, and scalar structures on the period rings, parts 9 and 15](grh_period_ring_actions.md), it preserves the subring $`B_{\mathrm{dR}}^+=\mathrm{Fil}^0B_{\mathrm{dR}}=B_{\mathrm{dR}}^+\cdot 1`$, so the left side lies in $`B_{\mathrm{dR}}^+`$. Since $`n`$ and $`\mu`$ were arbitrary, $`gx`$ satisfies the de Rham condition as well. The two conditions give $`gx\in \mathfrak M_{\inf}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/GaloisOnFrames.lean#L31-L35)

```lean
/-- If g in Γ satisfies gΓ'g⁻¹ ⊂ Γ', then g maps the module `Lift.KummerChart.JumpLattice.kisinAinf`
of L into itself. -/
lemma smul_mem_kisinAinf : x ∈ kisinAinf → FrobGroup.inr g • x ∈ L.kisinAinf :=
  .imp (fun ⟨_, ⟨n, rfl⟩, s⟩ ↦ mem_saturateBy_of_smul (by simp [associated_smul_tau.pow_pow.dvd])
  ⟨n, rfl⟩ (le_saturateBy (frobGroup_smul_smul .. ▸ smul_mem_ainfLattice _ s))) fun h n _ e ↦ by
  simpa [smul_smul, ((FrobGroup.phi_mul_comm _).pow_left _).eq] using
    smul_mem_hodgeFil (toGp g) (h n _ (conjForm_mem_forms hg e))
```
