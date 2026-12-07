---
type: lemma
title: "Existence of a chart from a factorization of −p"
status: draft
source:
  kind: note
depends_on: [lib_ker_theta_generated_by_xi, lib_ainf_p_teichmuller_adic_complete, lib_ker_theta_generator_criterion]
uses_definitions: [lib_fontaine_theta, grh_lift_chart, lib_tilt_oc, lib_ainf, grh_eps_pow, grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.exists_chart_of_pow_mul_eq_neg"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "125-133"
  statement_hash: "242d51865299"
  proof_hash: "d62537a7f5c4"
---

## Statement

Let $`p`$ be prime and let $`f`$ be a positive integer. Write $`\mathcal O_C`$ for the ring of integers of $`\mathbb C_p`$, $`\mathcal O^\flat`$ for its tilt, and $`A_{\inf}=W(\mathcal O^\flat)`$ for the ring of $`p`$-typical Witt vectors of the tilt. Let $`\theta:A_{\inf}\to\mathcal O_C`$ be [Fontaine’s map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), and write $`u^\sharp`$ for the untilt of $`u\in\mathcal O^\flat`$. Set $`\mathbb F_{p^f}=\{u\in\mathcal O^\flat:u^{p^f}=u\}`$ and let $`W(\mathbb F_{p^f})`$ be its ring of $`p`$-typical Witt vectors, with the coefficient map to $`A_{\inf}`$ induced by the inclusion of $`\mathbb F_{p^f}`$.

Let $`x\in\mathcal O_C`$, $`e\in\mathbb N`$, and $`v\in\mathcal O_C^\times`$ satisfy $`x^e v=-p`$, with units identified with their underlying ring elements in formulas. Then there exists a $`W(\mathbb F_{p^f})`$-algebra homomorphism $`\alpha:W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$ such that $`\theta(\alpha(X))=x`$ and with the following property. For every $`A(X)\in(W(\mathbb F_{p^f})[[X]])^\times`$ satisfying $`\theta(\alpha(A(X)))=v`$, there exists a [chart](../definitions/grh_lift_chart.md) $`c=(f,\alpha,A(X),\varpi^\flat,e)`$, that is, with positive integer $`f`$, chart map $`\alpha`$, unit series $`A(X)`$ and exponent $`e`$, whose element $`\varpi^\flat`$ satisfies $`(\varpi^\flat)^\sharp=x`$. The equalities of the series maps and unit series use the identifications induced by the equality of the positive integers.

## Proof

Since $`\mathbb C_p`$ is algebraically closed and $`\mathcal O_C`$ is integrally closed in $`\mathbb C_p`$, every element $`y\in\mathcal O_C`$ has a $`p`$-th root in $`\mathcal O_C`$ (any root of $`Y^p-y`$ in $`\mathbb C_p`$ is integral over $`\mathcal O_C`$, hence lies in $`\mathcal O_C`$). Recursively setting $`y_0=x`$ and choosing $`y_{n+1}\in\mathcal O_C`$ with $`y_{n+1}^p=y_n`$ produces a sequence $`(y_n)_{n\ge 0}`$ in $`\mathcal O_C`$ with $`y_{n+1}^p=y_n`$. By the description of [the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md) $`\mathcal O^\flat`$, reducing modulo $`p`$ gives an element $`\varpi^\flat=(y_n\bmod p)_{n\ge 0}\in\mathcal O^\flat`$ whose untilt is $`(\varpi^\flat)^\sharp=\lim_{m\to\infty}y_m^{p^m}=x`$. Put $`z=[\varpi^\flat]\in A_{\inf}`$. By the defining property of [Fontaine’s map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), $`\theta(z)=(\varpi^\flat)^\sharp=x`$. In $`\mathcal O_C`$, the prime $`p`$ is nonzero and not a unit (as $`v_p(p)=1>0`$). From $`x^e v=-p`$ with $`v\in\mathcal O_C^\times`$, the product $`x^e=-p v^{-1}`$ is neither zero nor a unit; in particular $`e\ge 1`$, $`x\ne 0`$, and $`x`$ is a nonunit in $`\mathcal O_C`$. Since the untilt map is multiplicative with $`0^\sharp=0`$ and $`1^\sharp=1`$, it sends units of $`\mathcal O^\flat`$ to units of $`\mathcal O_C`$, so $`\varpi^\flat`$ is nonzero and not a unit in $`\mathcal O^\flat`$. Likewise, $`z`$ is a nonunit in $`A_{\inf}`$ because the ring homomorphism $`\theta`$ sends $`z`$ to the nonunit $`x`$.

Set $`\Lambda=W(\mathbb F_{p^f})`$, let $`\iota:\Lambda\to A_{\inf}`$ be the coefficient map induced by the inclusion $`\mathbb F_{p^f}\subseteq\mathcal O^\flat`$, and let $`J=(p,z)=(p,[\varpi^\flat])\subseteq A_{\inf}`$. Because $`\varpi^\flat\in\mathcal O^\flat`$ is nonzero and not a unit, [completeness](../library/fontaine_corps_periodes_padiques/assets/lib_ainf_p_teichmuller_adic_complete.md) of $`A_{\inf}`$ for the $`(p,[\varpi])`$-adic topology implies that $`A_{\inf}`$ is $`J`$-adically separated and complete: the canonical map $`A_{\inf}\to\varprojlim_{k\ge 1}A_{\inf}/J^k`$ is a ring isomorphism and $`\bigcap_{k\ge 1}J^k=\{0\}`$. For each $`k\ge 1`$, we have $`z^k\in J^k`$, so truncation modulo $`(X^k)`$ followed by polynomial evaluation at $`z`$ modulo $`J^k`$ gives a $`\Lambda`$-algebra homomorphism
```math
\alpha_k:\Lambda[[X]]\longrightarrow \Lambda[[X]]/(X^k)\cong\Lambda[X]/(X^k)\longrightarrow A_{\inf}/J^k,\qquad \sum_{i\ge 0}c_i X^i\longmapsto \sum_{i=0}^{k-1}\iota(c_i)z^i\bmod J^k.
```
Since $`\iota(c_k)z^k\in J^k`$, the maps $`(\alpha_k)_{k\ge 1}`$ are compatible with the transition projections $`A_{\inf}/J^{k+1}\to A_{\inf}/J^k`$ and thus define a ring homomorphism $`\Lambda[[X]]\to\varprojlim_{k\ge 1}A_{\inf}/J^k`$. Each $`\alpha_k`$ sends a constant series $`c\in\Lambda`$ to $`\iota(c)\bmod J^k`$, so composing with the inverse of the isomorphism $`A_{\inf}\xrightarrow{\sim}\varprojlim_{k\ge 1}A_{\inf}/J^k`$ yields a $`\Lambda`$-algebra homomorphism $`\alpha:\Lambda[[X]]\to A_{\inf}`$ whose reduction modulo $`J^k`$ is $`\alpha_k`$ for every $`k\ge 1`$. For the indeterminate $`X`$, we have $`\alpha_1(X)=0\equiv z\pmod J`$ (as $`z\in J`$) and $`\alpha_k(X)=z\bmod J^k`$ for all $`k\ge 2`$; hence $`\alpha(X)-z\in\bigcap_{k\ge 1}J^k=\{0\}`$, giving $`\alpha(X)=z`$. In particular, $`\theta(\alpha(X))=\theta(z)=x`$.

Fix any unit $`A(X)\in(W(\mathbb F_{p^f})[[X]])^\times`$ with $`\theta(\alpha(A(X)))=v`$. Write $`a=\alpha(A(X))`$ and set $`d=\alpha(X^e A(X)+p)=z^e a+p`$. Since $`\theta`$ is a ring homomorphism, $`\theta(d)=x^e v+p=0`$.

By the description of [Fontaine’s ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) $`A_{\inf}`$, every element of $`A_{\inf}`$ has a unique expansion $`\sum_{n\ge 0}p^n[x_n]`$ with $`x_n\in\mathcal O^\flat`$, and the zeroth Witt-coordinate map $`w_0:A_{\inf}\to\mathcal O^\flat`$ sending $`\sum_{n\ge 0}p^n[x_n]\mapsto x_0`$ is the canonical quotient ring homomorphism $`A_{\inf}\to A_{\inf}/pA_{\inf}=\mathcal O^\flat`$. It satisfies $`w_0([\varpi^\flat])=\varpi^\flat`$ and $`w_0(p)=0`$. Since $`A(X)`$ is a unit and $`\alpha`$ is a ring homomorphism, $`a=\alpha(A(X))`$ is a unit of $`A_{\inf}`$, so $`b=w_0(a)`$ is a unit of $`\mathcal O^\flat`$. Hence $`w_0(d)=(\varpi^\flat)^e b`$. Because the untilt map is multiplicative and sends units to units, $`(w_0(d))^\sharp=x^e b^\sharp`$ with $`b^\sharp\in\mathcal O_C^\times`$. The factorization $`x^e v=-p`$ gives
```math
(w_0(d))^\sharp=p\bigl(-v^{-1}b^\sharp\bigr),
```
where $`-v^{-1}b^\sharp\in\mathcal O_C^\times`$. In particular, $`(w_0(d))^\sharp`$ is associated to $`p`$ in $`\mathcal O_C`$, so the valuation $`v^\flat(u)=v_p(u^\sharp)`$ on $`\mathcal O^\flat`$ (normalized by $`v_p(p)=1`$) satisfies $`v^\flat(w_0(d))=v_p((w_0(d))^\sharp)=v_p(p)+v_p(-v^{-1}b^\sharp)=1`$.

Since $`d\in\ker\theta`$ and its image $`w_0(d)`$ in $`A_{\inf}/pA_{\inf}=\mathcal O^\flat`$ satisfies $`v^\flat(w_0(d))=1`$, the criterion for [generators of the kernel](../library/fontaine_corps_periodes_padiques/assets/lib_ker_theta_generator_criterion.md) of $`\theta`$ on $`A_{\inf}`$ shows that $`\ker\theta=d A_{\inf}`$. To identify the chart’s generator, take the [chosen character](../definitions/grh_eps_pow.md) $`s\mapsto\varepsilon^s`$ and put $`\zeta_{p^n}=(\varepsilon^{1/p^n})^\sharp`$ for $`n\ge 0`$. The character law and multiplicativity of the untilt give $`\zeta_{p^{n+1}}^p=\zeta_{p^n}`$. The order of $`\zeta_{p^n}`$ is $`p^n`$, the denominator of $`1/p^n`$ in lowest terms, so $`\zeta_1=1`$ and $`\zeta_p\ne1`$. By the character law, $`(\varepsilon^{1/p^n})^{p^n}=\varepsilon^1`$. Frobenius is bijective on the tilt, so this root is unique. In the inverse limit defining the tilt, the zeroth coordinate of the root is the $`n`$th coordinate of $`\varepsilon^1`$, and its untilt reduces modulo $`p`$ to that zeroth coordinate. Thus the reductions of the $`\zeta_{p^n}`$ represent $`\varepsilon^1`$. Applied to this system, the [cyclotomic generator theorem](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) gives $`\ker\theta=\xi A_{\inf}`$ with $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$, exactly the chart’s element since its [chosen root](../definitions/grh_eps_root.md) is the character value at $`1/p`$. In particular $`\xi\in\ker\theta=d A_{\inf}`$ yields $`d\mid\xi`$, and $`d\in\ker\theta=\xi A_{\inf}`$ yields $`\xi\mid d`$. Moreover, $`A_{\inf}`$ is an integral domain: it is $`p`$-torsion free and $`p`$-adically separated (as $`\bigcap_{k\ge 1}p^k A_{\inf}\subseteq\bigcap_{k\ge 1}J^k=\{0\}`$) with $`A_{\inf}/pA_{\inf}=\mathcal O^\flat`$, and the valuation ring $`\mathcal O^\flat`$ is an integral domain, so for any nonzero $`r,s\in A_{\inf}`$, factoring out the largest powers of $`p`$ dividing $`r`$ and $`s`$ leaves factors whose images modulo $`p`$ are nonzero, whence their product is nonzero modulo $`p`$ and remains nonzero after multiplying back by those powers of $`p`$. In an integral domain, elements that divide each other are associated, so $`d`$ and $`\xi`$ are associated in $`A_{\inf}`$.

The data $`(f,\alpha,A(X),\varpi^\flat,e)`$ now form a chart. The image of $`X`$ is the nonunit $`z=[\varpi^\flat]`$, and the image of $`X^e A(X)+p`$ is associated to $`\xi`$. The chart has the required fields, including $`(\varpi^\flat)^\sharp=x`$. The choice of $`\alpha`$ preceded the choice of $`A(X)`$, so the same map works for every unit series satisfying the stated condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L125-L133)

```lean
lemma exists_chart_of_pow_mul_eq_neg f {x : OC} {e} (v : OCˣ) (h : x ^ e * v = -p) : ∃ ev :
  (WittFq f)⟦X⟧ →ₐ[WittFq f] _, theta (ev X) = x ∧ ∀ A : _ˣ, theta (ev A.1) = v → ∃ c : Chart, c.f =
  f ∧ c.seriesMap ≍ ev ∧ c.varpiFlat.untilt = x ∧ c.e = e ∧ c.unitSeries ≍ A :=
  (untilt_surjective_of_isAIC x).rec fun (u : OFlat) _ ↦ by
  refine (exists_algHom_X_eq _ (h := isAdicComplete_span_singleton ?_) (by bound)).imp fun _ hu ↦
    ⟨?_, fun A _ ↦ ⟨⟨_, _, A, ?_, u, e, associated_of_dvd_dvd ((theta_eq_zero_iff_dvd_of_untilt_dvd
    ?h ?_).1 ?_) (theta_eq_zero_iff_xi_dvd.1 ?h), hu⟩, ?_⟩⟩ <;>
    simp (maxDischargeDepth := 4) [*, -constantCoeff_apply, p_dvd_iff.1, @out ¬IsUnit _,
    mt ((IsUnit.mul · v.isUnit) ∘ .pow e ∘ .map theta)]; use -v, by aesop
```
