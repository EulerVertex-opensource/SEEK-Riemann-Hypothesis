---
type: lemma
title: "An orthonormal kernel frame with controlled negative moments"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_n]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_orthonormal_ker_lintegral_le"
  module: "New.RealPlace.ComplexGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexGauge.lean"
  lines: "126-152"
---

## Statement

Let $`\mathfrak s`$ be a shape and $`n=\varrho+1`$ its [frame length](../definitions/grh_shape_n.md), let $`s\in\mathbb N`$ and $`L\in\mathbb R`$. Let $`m`$ and $`\iota`$ be finite index sets and $`C\in\mathrm{Mat}_{m\times\iota}(\mathbb C)`$, and assume

```math
|\iota|=s+1+3n,\qquad 4\le L,\qquad \mathrm{rank}C\le 3n,\qquad |\iota|\le L .
```

Then there are a subset $`D\subseteq\iota`$ and a matrix $`O\in\mathrm{Mat}_{\iota\times D}(\mathbb C)`$ with $`CO=0`$ and $`O^*O=1`$ such that for every $`j\in\mathbb N`$,

```math
\int_{\{u\in\mathbb C^\iota:\ |u_i|\le L^j\ \forall i\}}\Bigl(\frac{36}{|O^*u|^2}\Bigr)^{s}\,du\ \le\ \bigl(L^2\bigr)^{99n(j+1)},
```

where $`du`$ is Lebesgue measure on $`\mathbb C^\iota`$, $`|O^*u|^2=\sum_{d\in D}|(O^*u)_d|^2`$, the integrand takes values in $`[0,\infty]`$ with $`36/0=\infty`$, and the integral is the lower Lebesgue integral.

## Proof

**Choice of $`O`$.** The matrix $`H=C^*C`$ on $`\mathbb C^\iota`$ is Hermitian and positive semidefinite, with $`\mathrm{rank}H=\mathrm{rank}C\le3n`$. Let $`Q\in\mathrm{Mat}_{\iota\times\iota}(\mathbb C)`$ be unitary whose columns $`q_i`$ ($`i\in\iota`$) are eigenvectors of $`H`$, with eigenvalues $`\lambda_i`$. Exactly $`|\iota|-\mathrm{rank}H\ge|\iota|-3n=s+1`$ of the $`\lambda_i`$ vanish, so we may choose $`D\subseteq\{i:\lambda_i=0\}`$ with $`|D|=s+1`$. Let $`O`$ have columns $`q_d`$, $`d\in D`$. Then $`O^*O=1`$, and $`|Cq_d|^2=q_d^*Hq_d=0`$ gives $`CO=0`$.

**The integral.** Fix $`j`$, put $`R=L^{j+1}`$ and $`B=\{u:|u_i|\le L^j\ \forall i\}`$. Substitute $`w=Q^*u`$. This unitary map preserves Lebesgue measure, and $`(O^*u)_d=w_d`$ for $`d\in D`$. Every entry of $`Q`$ has modulus at most $`1`$, so for $`u\in B`$

```math
|w_i|\le\sum_k|u_k|\le|\iota|L^j\le R\qquad(i\in\iota).
```

Write $`w=(w_D,w')`$ with $`w'\in\mathbb C^{\iota\setminus D}`$. For $`u\in B`$ we get $`|w_D|^2\le|D|R^2\le LR^2`$ and $`|w'_i|\le R`$ for all $`i`$. Since $`|\iota\setminus D|=3n`$, Tonelli's theorem gives

```math
\int_B\Bigl(\frac{36}{|O^*u|^2}\Bigr)^s du\le(\pi R^2)^{3n}\int_{\{w_D\in\mathbb C^D:\ |w_D|^2\le LR^2\}}\Bigl(\frac{36}{|w_D|^2}\Bigr)^s dw_D .
```

On $`\mathbb C^D\cong\mathbb R^{2(s+1)}`$ the set $`\{|w_D|^2\le r\}`$ has volume $`\pi^{s+1}r^{s+1}/(s+1)!`$. So the image of Lebesgue measure under $`w_D\mapsto|w_D|^2`$ is $`\pi^{s+1}r^s\,dr/s!`$, and the last integral equals

```math
\int_0^{LR^2}\frac{36^s}{r^s}\cdot\frac{\pi^{s+1}r^s}{s!}\,dr=\frac{(36\pi)^s}{s!}\,\pi LR^2\le e^{36\pi}\pi LR^2\le 4\cdot3^{144}LR^2,
```

using $`3<\pi\le4`$ and $`e<3`$. Hence, with $`\pi\le4`$, $`4\le L`$ and $`3\le L`$,

```math
\int_B\Bigl(\frac{36}{|O^*u|^2}\Bigr)^s du\le4^{3n+1}\,3^{144}\,L\,R^{2+6n}\le L^{3n+146}\,L^{(2+6n)(j+1)}.
```

As $`n\ge1`$, $`j+1\ge1`$ and $`L\ge1`$, the exponent satisfies $`3n+146+(2+6n)(j+1)\le157\,n(j+1)\le198\,n(j+1)`$, and the right side is at most $`(L^2)^{99n(j+1)}`$.

## Formalization

```lean
lemma exists_orthonormal_ker_lintegral_le {m ι : Type} [Fintype m] [Fintype ι] (C : Matrix m ι ℂ)
  (_ : card ι = s + 1 + 3 * 𝔰.n) (h4 : 4 ≤ L) (_ : C.rank ≤ 3 * 𝔰.n) (c : card ι ≤ L) : ∃ (D :
  Finset ι) (O : Matrix ι D ℂ), C * O = 0 ∧ Oᴴ * O = 1 ∧ ∀ j, ∫⁻ u in {u | ∀ i, ‖u i‖ ≤ L ^ j},
  (.ofReal (‖star (Oᴴ *ᵥ u) ⬝ᵥ Oᴴ *ᵥ u‖ / 36))⁻¹ ^ s ≤ (.ofReal L ^ 2) ^ (99 * 𝔰.n * (j + 1)) :=
```
