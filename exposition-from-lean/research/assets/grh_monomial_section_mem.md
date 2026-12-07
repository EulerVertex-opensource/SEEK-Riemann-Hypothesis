---
type: lemma
title: "The theta monomial is a section of degree $a+2b+3c$"
status: draft
source:
  kind: note
depends_on: [grh_theta_mem, grh_phi_theta_cube_spec]
uses_definitions: [grh_monomial_section, grh_cm_lattice_sections, grh_monomial_deg, grh_translated_wp_deriv, grh_translated_wp, grh_cm_lattice, grh_multiplier, grh_cm_lattice_theta, grh_phi_theta_cube]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.monomialSection_mem"
  module: "Lib.CM.Sigma.PadicSeriesDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/PadicSeriesDefs.lean"
  lines: "36-39"
  statement_hash: "34210ae2ce63"
  proof_hash: "91cc61b02a79"
---

## Statement

For every $`d\in\mathbb N`$, every [CM lattice](../definitions/grh_cm_lattice.md) $`C`$ for $`d`$, and every $`(a,b,c)\in\mathbb N^3`$, put $`m=a+2b+3c`$. Let $`\Lambda_C`$, $`H_C`$, and $`\chi_C`$ be the period lattice, Hermitian form, and [multiplier](../definitions/grh_multiplier.md) of $`C`$. Write $`\sigma_C`$ for its sigma function, $`\theta_C`$ for its [normalized twisted translate](../definitions/grh_cm_lattice_theta.md) by the marked point $`t`$, and $`G_C`$ for the entire [sigma–theta expression](../definitions/grh_phi_theta_cube.md)

```math
G_C(z)=\sigma_C(z)\left[\sigma_C'(z)\theta_C(z)-\sigma_C(z)\left(\theta_C'(z)+\frac{a_1}{2}\theta_C(z)\right)\right],
```

where $`a_1`$ is the parameter of $`C`$. Then the [monomial section](../definitions/grh_monomial_section.md) $`F=M_{a,b,c}=\theta_C^a\sigma_C^{2b}G_C^c`$ belongs to the space $`\Theta_C(m)`$ of degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md). That is, $`F`$ is entire on $`\mathbb C`$ and satisfies

```math
F(z+\lambda)=\chi_C(\lambda)^m\exp\!\left(m\left[H_C(\lambda,z)+\frac{H_C(\lambda,\lambda)}2\right]\right)F(z)
```

for every $`\lambda\in\Lambda_C`$ and every $`z\in\mathbb C`$.

## Proof

Since $`\theta_C`$ is entire by [its degree-one transformation law](grh_theta_mem.md) and $`\sigma_C`$ is entire (as a theta function of $`C`$), their complex derivatives $`\sigma_C'`$ and $`\theta_C'`$ are also entire, so $`G_C`$ and hence $`F=\theta_C^a\sigma_C^{2b}G_C^c`$ are entire. Let $`\lambda\in\Lambda_C`$. For any $`z\in\mathbb C`$ outside $`-t+\Lambda_C`$ (meaning $`z+t\notin\Lambda_C`$), we also have $`(z+\lambda)+t=(z+t)+\lambda\notin\Lambda_C`$, so $`-t+\Lambda_C`$ is invariant under translation by $`\Lambda_C`$. At every point $`w\notin -t+\Lambda_C`$, [the sigma-square and theta-cube identities](grh_phi_theta_cube_spec.md) give

```math
\sigma_C(w)^2=\xi_C(w)\theta_C(w)^2,\qquad G_C(w)=\eta_C(w)\theta_C(w)^3.
```

Substituting these into $`F(w)=\theta_C(w)^a\sigma_C(w)^{2b}G_C(w)^c`$ yields

```math
F(w)=\theta_C(w)^a\bigl(\xi_C(w)\theta_C(w)^2\bigr)^b\bigl(\eta_C(w)\theta_C(w)^3\bigr)^c=\theta_C(w)^m\xi_C(w)^b\eta_C(w)^c
```

for $`w=z`$ and $`w=z+\lambda`$, since $`m=a+2b+3c`$. By the $`\Lambda_C`$-periodicity of $`\wp_C`$ and $`\wp_C'`$, we have $`\xi_C(z+\lambda)=\wp_C(z+t+\lambda)-\wp_C(t)=\xi_C(z)`$ and hence $`\eta_C(z+\lambda)=(\wp_C'(z+t+\lambda)-a_1\xi_C(z+\lambda))/2=\eta_C(z)`$. Combining this with the [degree-one transformation law](grh_theta_mem.md) for $`\theta_C`$, raising to the $`m`$-th power (using $`(\exp u)^m=\exp(mu)`$), and multiplying by $`\xi_C(z)^b\eta_C(z)^c`$ gives

```math
F(z+\lambda)=\chi_C(\lambda)^m\exp\!\left(m\left[H_C(\lambda,z)+\frac{H_C(\lambda,\lambda)}2\right]\right)F(z)
```

for every $`z\notin -t+\Lambda_C`$. Both sides of this identity are entire (hence continuous) in $`z`$, and since $`-t+\Lambda_C`$ is countable its complement $`\mathbb C\setminus(-t+\Lambda_C)`$ is dense in $`\mathbb C`$; therefore the identity holds for all $`z\in\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/PadicSeriesDefs.lean#L36-L39)

```lean
/-- For a CM datum C and x = (a, b, c) in ℕ³, the monomial θ^a·σ^{2b}·G^c, with G the entire
extension of φθ³, is a section of degree a + 2b + 3c. -/
lemma CMLattice.monomialSection_mem : C.monomialSection x ∈ C.sections (monomialDeg x) :=
  ⟨by fun_prop, Subtype.forall'.2 fun l ↦
  C.eq_of_eq_off_lattice C.t (by simp_all [↓monomialSection_eq, translatedWpDeriv, translatedWp,
  add_right_comm _ l.1, C.θ_mem.2, ← exp_nsmul, add_mem_cancel_right, mul_pow]; grind)⟩
```
