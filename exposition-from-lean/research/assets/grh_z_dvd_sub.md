---
type: lemma
title: "The chart coordinate divides the Galois difference of a bicommutant element"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_extend_to_b_plus, lib_tilt_cp_valuation_ring_alg_closed, lib_continuity_galois_action_tilt]
uses_definitions: [grh_the_prime, grh_lift_chart, grh_chart_z, grh_bicommutant, grh_fixes_lambda, grh_chart_s, grh_coord0, grh_one_index, grh_extend_to_b_plus, grh_amax_image, lib_amax_bmax, lib_ainf, lib_tilt_oc, lib_fontaine_theta, lib_ainf_cyclotomic_elements]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.z_dvd_sub"
  module: "Lib.PadicHodge.WachKisin.ChartScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/ChartScalars.lean"
  lines: "219-226"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`c`$ be a [chart](../definitions/grh_lift_chart.md), with positive integer $`f`$ and [chart coordinate](../definitions/grh_chart_z.md) $`z\in A_{\inf}`$. Put $`B^+=A_{\max}[1/p]`$ with its $`G_p`$-action, and write $`\iota\colon A_{\inf}\to B^+`$ for the structure map. Let $`S_B\subseteq B^+`$ be the [bicommutant](../definitions/grh_bicommutant.md) of $`c`$.

Let $`g\in G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ [fix the image](../definitions/grh_fixes_lambda.md) of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise, and let $`y\in S_B`$. Then

```math
\iota(z)\ \big|\ g\cdot y-y\qquad\text{in }B^+ .
```

## Proof

**Step 0 (notation and standing facts).** Write $`\Lambda=W(\mathbb F_{p^f})`$ and $`\iota_\Lambda\colon\Lambda\to A_{\inf}`$ for its structure map. Write $`\alpha\colon\Lambda[[X]]\to A_{\inf}`$ for the chart map, $`S=\alpha(\Lambda[[X]])`$ for its [image](../definitions/grh_chart_s.md), and $`U=\alpha(A(X))`$, a unit of $`A_{\inf}`$ because $`A(X)`$ is a unit and $`\alpha`$ is a ring homomorphism. By axioms 7 and 8 of a [chart](../definitions/grh_lift_chart.md), $`z=\alpha(X)=[\varpi^\flat]`$, and there is $`v\in A_{\inf}^\times`$ with $`Ev=\xi`$, where

```math
E=\alpha(X^eA(X)+p)=z^eU+p\in S
```

and $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ is the [element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) of $`A_{\inf}`$. Write $`j\colon A_{\inf}\to A_{\max}`$ and $`\iota_{\max}\colon A_{\max}\to B^+`$ for the structure maps, so $`\iota=\iota_{\max}\circ j`$, write $`I=\iota_{\max}(A_{\max})`$ for the [image](../definitions/grh_amax_image.md) of $`A_{\max}`$, and $`x_0=\xi/p\in A_{\max}`$, the class of the variable, so that $`px_0=j(\xi)`$. We use the following facts, which are part of the structures in which the statement is formulated.

- (F1) By the [definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$ and $`B^+`$, $`A_{\max}`$ is $`p`$-torsion-free and $`p`$-adically complete and separated, and its elements are the convergent sums $`\sum_{n\ge0}j(a_n)x_0^n`$ with $`a_n\in A_{\inf}`$ and $`a_n\to0`$ $`p`$-adically. $`\theta(\xi)=0`$, because $`\xi`$ generates $`\ker\theta`$ for [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$. In $`B^+=A_{\max}[1/p]`$ the element $`p`$ is a unit, and every $`y\in B^+`$ has $`p^ky\in I`$ for some $`k\in\mathbb N`$.
- (F2) $`G_p`$ acts on $`A_{\inf}`$, $`A_{\max}`$ and $`B^+`$ by ring automorphisms, compatibly with $`j`$ and $`\iota_{\max}`$; in particular $`g\cdot\iota(a)=\iota(g\cdot a)`$ for $`a\in A_{\inf}`$, and $`g`$ fixes every integer, in particular $`p`$ and $`p^{-1}`$. The action on $`A_{\inf}=W(\mathcal O^\flat)`$ is obtained by functoriality of Witt vectors from the coordinatewise action on the [tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md) $`\mathcal O^\flat`$ (see [the definition](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`A_{\inf}`$). Since Teichmüller lifts are functorial and multiplicative, $`g\cdot[x]=[g\cdot x]`$ and $`[xy]=[x][y]`$ for $`x,y\in\mathcal O^\flat`$.

The $`S`$-module structure on $`B^+`$ is multiplication through $`\iota`$; for $`s\in S`$ we write $`sx`$ for $`\iota(s)x`$.

**Claim 1 ($`z`$ divides $`g\cdot z`$ in $`A_{\inf}`$).** For every $`g\in G_p`$ there is $`t\in\mathcal O^\flat`$ with $`g\cdot z=z\,[t]`$.

*Proof.* Write $`\sigma`$ for the action of $`g`$ on $`\mathcal O^\flat`$. If $`\varpi^\flat=0`$, then $`\sigma(\varpi^\flat)=0`$ and $`t=0`$ works. Otherwise, let $`v_p`$ denote the $`p`$-adic valuation on $`\mathbb C_p`$ normalized by $`v_p(p)=1`$. By [the valuation-ring theorem for the tilt](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md), $`v^\flat(x)=v_p(x^\sharp)`$ is a valuation on $`\mathcal O^\flat`$ and $`\mathcal O^\flat`$ is the valuation ring of $`v^\flat`$ in $`\mathrm{Frac}\mathcal O^\flat`$. By [the Galois action on the tilt](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_tilt.md), part 1, $`\sigma`$ preserves $`v^\flat`$, so $`v^\flat(\sigma(\varpi^\flat))=v^\flat(\varpi^\flat)<\infty`$. Put $`t=\sigma(\varpi^\flat)/\varpi^\flat\in\mathrm{Frac}\mathcal O^\flat`$. Then $`v^\flat(t)=0\ge0`$, so $`t\in\mathcal O^\flat`$ and $`\sigma(\varpi^\flat)=\varpi^\flat t`$. By (F2), $`g\cdot z=g\cdot[\varpi^\flat]=[\sigma(\varpi^\flat)]=[\varpi^\flat][t]=z\,[t]`$. $`\square`$

**Claim 2 (a decomposition in $`A_{\max}`$).** We have $`e\ge1`$, and for every $`b\in A_{\max}`$ there are $`a\in A_{\inf}`$ and $`w\in A_{\max}`$ with $`pb=j(a)+j(z)w`$.

*Proof.* Suppose $`e=0`$. Then $`E=U+p=U(1+pU^{-1})`$. In the $`p`$-adically complete ring $`A_{\inf}`$, $`1+pc`$ is a unit for every $`c`$, with inverse $`\sum_{n\ge0}(-pc)^n`$. So $`E`$ and hence $`\xi=Ev`$ would be units of $`A_{\inf}`$, and $`\theta(\xi)`$ would be a unit of $`\mathcal O_C`$. This contradicts $`\theta(\xi)=0`$ in (F1), as $`\mathcal O_C\ne0`$. Hence $`e\ge1`$.

Put $`h=z^{e-1}Uv\in A_{\inf}`$, so that $`\xi=Ev=pv+zh`$. Put $`y_1=x_0-j(v)\in A_{\max}`$. Then $`py_1=j(\xi)-j(pv)=j(z)j(h)`$. For $`n\ge0`$ the binomial theorem gives $`x_0^n=(j(v)+y_1)^n=j(v)^n+y_1Q_n`$ with $`Q_n=\sum_{k=1}^n\binom nkj(v)^{n-k}y_1^{k-1}\in A_{\max}`$. Hence

```math
p\,x_0^n=j(pv^n)+j(z)\,j(h)\,Q_n .
```

Now let $`b=\sum_nj(a_n)x_0^n`$ with $`a_n\to0`$ as in (F1). The series $`a=\sum_na_npv^n`$ converges in $`A_{\inf}`$ and $`w=j(h)\sum_nj(a_n)Q_n`$ converges in $`A_{\max}`$, because $`a_n\to0`$ and both rings are $`p`$-adically complete. Multiplying the partial sums of $`b`$ by $`p`$ and using the display, $`p\sum_{n< N}j(a_n)x_0^n=j\bigl(\sum_{n< N}a_npv^n\bigr)+j(z)j(h)\sum_{n< N}j(a_n)Q_n`$ for every $`N`$. As $`N\to\infty`$, the left side tends to $`pb`$. Since $`j`$ maps $`p^kA_{\inf}`$ into $`p^kA_{\max}`$, the first term on the right tends to $`j(a)`$, and the second tends to $`j(z)w`$. Limits in $`A_{\max}`$ are unique because $`A_{\max}`$ is $`p`$-adically separated. So $`pb=j(a)+j(z)w`$. $`\square`$

**Claim 3 (the extended coordinate).** Let $`\lambda_0\colon A_{\inf}\to S`$ be the [distinguished coordinate](../definitions/grh_coord0.md), at the [chosen index](../definitions/grh_one_index.md). It is $`S`$-linear, and $`\lambda_0(s)=s`$ for $`s\in S`$. Let $`\widehat\lambda\colon B^+\to B^+`$ be the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`\lambda_0`$ followed by the inclusion $`S\subseteq A_{\inf}`$; it exists by [the existence of such extensions](grh_gap_exists_extend_to_b_plus.md). So $`\widehat\lambda`$ is $`S`$-linear, $`\widehat\lambda(\iota(a))=\iota(\lambda_0(a))`$ for $`a\in A_{\inf}`$, and $`\widehat\lambda(I)\subseteq I`$. Then $`\widehat\lambda(y)=y`$ for every $`y\in S_B`$.

*Proof.* $`\widehat\lambda`$ is an $`S`$-linear endomorphism of $`B^+`$ mapping $`I`$ into $`I`$. By the definition of the [bicommutant](../definitions/grh_bicommutant.md), $`\widehat\lambda(yx)=y\,\widehat\lambda(x)`$ for every $`x\in B^+`$. With $`x=1`$, and $`1=\iota(1)`$ with $`1\in S`$, this gives $`\widehat\lambda(y)=y\,\iota(\lambda_0(1))=y\,\iota(1)=y`$. $`\square`$

**Claim 4 (approximation of $`S_B`$ modulo $`z`$).** For every $`y\in S_B`$ there are $`m\in\mathbb N`$, $`w\in\Lambda`$ and $`x\in B^+`$ with

```math
p^my=\iota(\iota_\Lambda(w))+\iota(z)\,x .
```

*Proof.* By (F1) choose $`k`$ and $`b\in A_{\max}`$ with $`p^ky=\iota_{\max}(b)`$. Claim 2 gives $`a\in A_{\inf}`$ and $`w_1\in A_{\max}`$ with $`pb=j(a)+j(z)w_1`$. Applying $`\iota_{\max}`$,

```math
p^{k+1}y=\iota(a)+\iota(z)\,\iota_{\max}(w_1).
```

Apply $`\widehat\lambda`$. It is additive, so by Claim 3 the left side becomes $`p^{k+1}\widehat\lambda(y)=p^{k+1}y`$. On the right, $`\widehat\lambda(\iota(a))=\iota(\lambda_0(a))`$, and since $`z\in S`$, $`S`$-linearity gives $`\widehat\lambda(\iota(z)\iota_{\max}(w_1))=\iota(z)\,\widehat\lambda(\iota_{\max}(w_1))`$. Hence

```math
p^{k+1}y=\iota(\lambda_0(a))+\iota(z)\,\widehat\lambda(\iota_{\max}(w_1)).
```

Since $`\lambda_0(a)\in S`$, write $`\lambda_0(a)=\alpha(F)`$ with $`F\in\Lambda[[X]]`$, and $`F=F(0)+XF_1`$ with $`F(0)\in\Lambda`$ the constant term and $`F_1\in\Lambda[[X]]`$. As $`\alpha`$ is a $`\Lambda`$-algebra homomorphism, it sends the constant series $`F(0)`$ to $`\iota_\Lambda(F(0))`$, so $`\lambda_0(a)=\iota_\Lambda(F(0))+z\,\alpha(F_1)`$. Therefore $`m=k+1`$, $`w=F(0)`$ and $`x=\iota(\alpha(F_1))+\widehat\lambda(\iota_{\max}(w_1))`$ work. $`\square`$

**Step 5 (conclusion).** Let $`g`$ fix $`\iota_\Lambda(\Lambda)`$ pointwise and let $`y\in S_B`$. Take $`m,w,x`$ from Claim 4 and $`t`$ from Claim 1. By (F2), $`g`$ acts on $`B^+`$ as a ring automorphism fixing $`p`$, and $`g\cdot\iota(a)=\iota(g\cdot a)`$. The hypothesis on $`g`$ gives $`g\cdot\iota(\iota_\Lambda(w))=\iota(\iota_\Lambda(w))`$, and Claim 1 gives $`g\cdot\iota(z)=\iota(z)\,\iota([t])`$. Applying $`g`$ to the identity of Claim 4,

```math
p^m\,g\cdot y=\iota(\iota_\Lambda(w))+\iota(z)\,\iota([t])\,(g\cdot x).
```

Subtracting the identity of Claim 4,

```math
p^m(g\cdot y-y)=\iota(z)\bigl(\iota([t])\,(g\cdot x)-x\bigr).
```

Since $`p`$ is a unit of $`B^+`$ by (F1), $`g\cdot y-y=\iota(z)\cdot p^{-m}\bigl(\iota([t])(g\cdot x)-x\bigr)`$, so $`\iota(z)`$ divides $`g\cdot y-y`$ in $`B^+`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/ChartScalars.lean#L219-L226)

```lean
/-- If g in G_p fixes the image of Λ in A_inf pointwise and y lies in S_B, then z divides gy − y
in B^+. -/
lemma z_dvd_sub {g} (h : FixesLambda c.f g) (hy : y ∈ c.bicommutant) :
  ainfToBPlus c.z ∣ g • y - y := by
  obtain ⟨⟨_, _, _, _, f⟩, _, e⟩ := (c.eventually_exists_pow_mul_eq_add_z_mul
    hy).exists, show c.z.1 ∣ g • c.z by erw [z_eq_teichmuller, smul_teichmuller]; simp [map_dvd,
    untilt_dvd_iff.1, OC.dvd_iff_norm_le, untilt_frobGal_smul]
  simpa [← mul_sub, h, e] using congr(ainfToBPlus c.z ∣ g • $f - $f)
```

Here `c : Lift.Chart` and `y : BPlus` are section variables.
