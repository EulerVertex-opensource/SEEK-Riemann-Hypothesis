---
type: lemma
title: "Divisibility by $z\\tau E$ of Galois Differences on a Kummer Chart"
status: draft
source:
  kind: note
depends_on: [lib_ker_theta_generated_by_xi, lib_mu_ideal_intersection, lib_ainf_p_teichmuller_adic_complete]
uses_definitions: [grh_z_tau, grh_kummer_chart, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.zTau_mul_E_dvd_smul_sub"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "177-183"
  statement_hash: "fb9ca4b502ef"
  proof_hash: "bcc30bea8fa6"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) over $`\Gamma`$ with subgroup $`\Gamma'\le\Gamma`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$, and let $`S\subseteq A_{\inf}`$ be the image of the chart map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, where $`W(\mathbb F_{p^f})`$ is the chart's coefficient ring. Write $`z=\alpha(X)`$ and $`E=\alpha(X^eA(X)+p)`$, where $`e\in\mathbb N`$ and $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$ are the chart's exponent and unit series. Set $`\tau=[\varepsilon^{1/p}]-1`$, with brackets denoting the Teichmüller lift of the chosen tilt element, so that $`z\tau`$ is the [Kummer chart element](../definitions/grh_z_tau.md) $`\tau z`$. Then for every $`g`$ in the [Galois submonoid](../definitions/grh_gal_monoid.md) $`\{(\varphi^0,\gamma):\gamma\in\Gamma'\}\subseteq\varphi^{\mathbb Z}\times\Gamma`$ of $`k`$ and every $`s\in S`$, one has

```math
z\tau E\mid g\cdot s-s\qquad\text{in }A_{\inf}.
```

Here $`(\varphi^0,\gamma)`$ acts on $`A_{\inf}`$ through $`j(\gamma)`$.

## Proof

Write $`g=(\varphi^0,\gamma)`$ and $`\sigma=j(\gamma)`$; the chart condition says that $`\sigma`$ fixes the image of $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. Let $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$. Because $`(\varepsilon^{1/p})^\sharp`$ is a primitive $`p`$th root of unity, the geometric sum gives $`\theta(\xi)=\sum_{i=0}^{p-1}((\varepsilon^{1/p})^\sharp)^i=0`$ (and indeed $`\xi`$ [generates](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) $`\ker\theta`$). Since $`E=\alpha(X^eA(X)+p)=z^e\alpha(A(X))+p`$ is associated to $`\xi`$ in $`A_{\inf}`$, we have $`\theta(E)=0`$, so $`\theta(z)^e\theta(\alpha(A(X)))=-p`$ in $`\mathcal O_C`$. Because $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$ is a unit, $`\theta(\alpha(A(X)))`$ is a unit in $`\mathcal O_C`$, whereas $`p`$ is not a unit in $`\mathcal O_C`$; hence $`e=0`$ is impossible, so $`e\ge 1`$. Thus $`z\mid E-p`$ in $`A_{\inf}`$ and $`\theta(z)\mid p`$ in $`\mathcal O_C`$, which gives $`\theta(z)\ne0`$ since $`p\ne0`$ in $`\mathcal O_C`$. Now $`z=[\varpi^\flat]`$, and $`G_p`$-equivariance of $`\theta`$ together with $`\sigma(\theta(z))=\theta(z)`$ gives $`(\sigma(\varpi^\flat))^\sharp=\theta(\sigma(z))=\sigma(\theta(z))=\theta(z)=(\varpi^\flat)^\sharp\ne0`$. Because $`\mathcal O_C`$ is a $`p`$-adically complete valuation ring, equality of the nonzero untilts implies that for every $`n\ge0`$ the $`p^n`$-th roots $`((\sigma(\varpi^\flat))^{1/p^n})^\sharp`$ and $`((\varpi^\flat)^{1/p^n})^\sharp`$ in $`\mathcal O_C`$ have the same $`p^n`$-th power and hence the same $`p`$-adic valuation; their quotients in $`\mathcal O_C`$ form a compatible $`p`$-power root sequence defining $`v\in\mathcal O^\flat`$ with $`\sigma(\varpi^\flat)=\varpi^\flat v`$, and cancelling $`(\varpi^\flat)^\sharp\ne0`$ from $`(\varpi^\flat)^\sharp v^\sharp=(\sigma(\varpi^\flat))^\sharp=(\varpi^\flat)^\sharp`$ yields $`v^\sharp=1`$. Then $`\theta(\varphi^n([v]-1))=(v^\sharp)^{p^n}-1=0`$ for all $`n\ge0`$, so $`\mu=[\varepsilon]-1`$ divides $`[v]-1`$ by the [Frobenius-kernel intersection criterion](../library/bhatt_integral_padic_hodge/assets/lib_mu_ideal_intersection.md) applied to $`x=[v]-1`$, and $`\sigma(z)-z=z([v]-1)`$ is divisible by $`z\mu`$, which is associated to $`z\tau E`$ because $`\mu=\tau\xi`$ and $`E`$ is associated to $`\xi`$. Put $`d=z\tau E`$ and choose $`q\in A_{\inf}`$ with $`\sigma(z)-z=dq`$. Starting with $`s_0=s`$, split off the constant coefficient of a series representing $`s_i`$ to write $`s_i=a_i+zs_{i+1}`$ with $`s_{i+1}\in S`$. Since $`\sigma`$ fixes $`a_i`$, the difference $`\Delta_i=\sigma(s_i)-s_i`$ satisfies $`\Delta_i=dq\,\sigma(s_{i+1})+z\Delta_{i+1}`$. Iteration gives

```math
\Delta_0=d\sum_{i=0}^{N-1}z^i q\,\sigma(s_{i+1})+z^N\Delta_N.
```

For $`J=(p,z)`$, the partial sums are Cauchy since the $`i`$th term lies in $`J^i`$, and the remainder lies in $`J^N`$. Here $`z=[\varpi^\flat]`$ with $`\varpi^\flat\ne0`$ by its nonzero untilt, and $`\varpi^\flat`$ is a nonunit since the chart requires $`z`$ to be a nonunit and the Teichmüller lift is multiplicative. Thus $`A_{\inf}`$ is $`J`$-adically [complete and separated](../library/fontaine_corps_periodes_padiques/assets/lib_ainf_p_teichmuller_adic_complete.md). The partial sums converge to some $`b\in A_{\inf}`$, and passing to the limit gives $`\sigma(s)-s=db`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L177-L183)

```lean
/-- For a Kummer chart, g in its group Γ' and s ∈ S, the element zτE divides gs − s in A_inf. -/
lemma zTau_mul_E_dvd_smul_sub (s : k.S) : zTau * k.E ∣ g • s - s := let ⟨_, g, rfl⟩ := g
  by obtain ⟨⟨h, hg⟩, _⟩ := fixes g, k.theta_z_ne_zero
     grw [zTau, mul_rotate, mul_assoc,
       k.associated_E_mul_tau_mu.dvd]; apply k.dvd_smul_sub_of_fixesLambda _ h
     erw [← theta_smul, k.z_eq_teichmuller, smul_teichmuller] at *
     cases untilt_dvd_iff.1 (by simpa using hg.symm.dvd)
     simp_all [mu_dvd_of_theta_frobEnd, mul_dvd_mul, ← mul_sub_one]
```
