---
type: lemma
title: "Weak Stickelberger theorem for Gauss sums over a prime field"
status: draft
source:
  kind: note
depends_on: [lib_stickelberger_gauss_sum_valuation, grh_smul_gauss_sum]
uses_definitions: [grh_ord_rat, grh_discrete_units]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "stickelberger"
  module: "Lib.Cyclotomic.Stickelberger.GaussSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Stickelberger/GaussSums.lean"
  lines: "70-88"
  statement_hash: "9846c640682b"
  proof_hash: "f391d8892ae9"
---

## Statement

Let $`r,p\in\mathbb N`$ with $`r\ne 0`$ and $`p`$ prime. Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, with ring of integers $`\mathcal O_\Omega`$. Let $`B`$ be a valuation subring of $`\Omega`$ whose associated multiplicative valuation $`\lvert\cdot\rvert_B`$ satisfies $`\lvert p\rvert_B<1`$. Write $`\mathrm{ord}_B\colon\Omega^\times\to\mathbb Q`$ for the [rational additive order](../definitions/grh_ord_rat.md) at $`B`$ normalized over $`\mathbb Q`$, which under this hypothesis satisfies $`\mathrm{ord}_B(p)=1`$.

Let $`\psi`$ be an additive character of $`\mathbb Z/p\mathbb Z`$ with values in $`\mathcal O_\Omega`$, and let $`\chi`$ be an additive character of $`\mathbb Z/r\mathbb Z`$ with values in the group of multiplicative characters of $`\mathbb Z/p\mathbb Z`$ over $`\mathcal O_\Omega`$. The character group law is pointwise multiplication on the units, and multiplicative characters are extended by zero at zero. Let $`g\colon\mathbb Z/r\mathbb Z\to\Omega^\times`$, where the target group may be written [additively](../definitions/grh_discrete_units.md). Assume that for every $`t\in\mathbb Z/r\mathbb Z`$, the underlying field element of $`g(t)`$ equals the image in $`\Omega`$ of the Gauss sum
```math
G(\chi(t),\psi)=\sum_{x\in\mathbb Z/p\mathbb Z}\chi(t)(x)\psi(x).
```
Assume that $`\psi`$ and $`\chi`$ are primitive additive characters and that $`\gcd(p,r)=1`$. Then there exists an injective additive homomorphism $`S\colon\mathbb Z/r\mathbb Z\to\mathbb Q/\mathbb Z`$ such that for every $`t\in\mathbb Z/r\mathbb Z`$, the unique rational representative of $`S(t)`$ in $`[0,1)`$ equals $`\mathrm{ord}_B(g(t))`$.

## Proof

We apply [Stickelberger's valuation of Gauss sums](../library/washington_cyclotomic_fields/assets/lib_stickelberger_gauss_sum_valuation.md) after translating the data.

**The order at $`B`$.** Every valuation ring of $`\Omega`$ contains $`\mathbb Z`$ and is integrally closed, so $`\mathcal O_\Omega\subseteq B`$. For a number field $`F\subseteq\Omega`$, $`B\cap F`$ is a valuation ring of $`F`$ containing $`\mathcal O_F`$ whose maximal ideal contains $`p`$; hence $`B\cap F=\mathcal O_{F,\mathfrak q}`$ for the prime $`\mathfrak q=\mathfrak m_B\cap\mathcal O_F`$ above $`p`$, and $`\lvert y\rvert_B=c_F^{\,v_{\mathfrak q}(y)}`$ for $`y\in F^\times`$, with $`0< c_F<1`$. In particular $`\lvert p\rvert_B=c_F^{\,e(\mathfrak q/p)}`$, so for $`y\in F^\times`$

```math
\lvert y\rvert_B^{\,n}=\lvert p\rvert_B^{\,a}\iff n\,v_{\mathfrak q}(y)=a\,e(\mathfrak q/p)\qquad(n\in\mathbb N,\ a\in\mathbb Z).
```

The uniformisers for $`B`$ in $`\mathbb Q^\times`$ are the elements of $`p\,\mathbb Z_{(p)}^\times`$, all of absolute value $`\lvert p\rvert_B`$. Hence the map $`f(y)=v_{\mathfrak q}(y)/e(\mathfrak q/p)`$, for $`y\in F^\times`$ and any number field $`F`$ containing $`y`$, is a well-defined homomorphism $`\Omega^\times\to\mathbb Q`$ satisfying the defining condition of the [rational order](../definitions/grh_ord_rat.md) over $`\mathbb Q`$. The condition determines the value at each $`y`$, since $`\lvert y\rvert_B^{\,e}=\lvert p\rvert_B^{\,v_{\mathfrak q}(y)}`$ with $`e=e(\mathfrak q/p)\ge1`$. Therefore $`\mathrm{ord}_B=f`$, and for a number field $`F`$,

```math
\mathrm{ord}_B(y)=\frac{v_{\mathfrak q}(y)}{e(\mathfrak q/p)}\qquad(y\in F^\times).
```

**The characters.** An additive character $`\phi`$ of $`\mathbb Z/m`$ is primitive when $`x\mapsto\phi(ax)`$ is nontrivial for every $`a\ne0`$, that is when $`\phi(a)\ne1`$ for $`a\ne0`$, i.e. when $`\phi`$ is injective. Thus $`\zeta_p=\psi(1)`$ is a primitive $`p`$-th root of unity, $`\psi(x)=\zeta_p^{\,x}`$, and $`t\mapsto\chi(t)`$ is an injective homomorphism. Each $`\chi(t)`$ takes values in $`\mu_{p-1}`$ on $`(\mathbb Z/p)^\times`$ and vanishes at $`0`$. Let $`L=\mathbb Q(\zeta_{p-1},\zeta_p)\subseteq\Omega`$ and $`\mathfrak P=\mathfrak m_B\cap\mathcal O_L`$, a prime of $`L`$ above $`p`$, and let $`\omega`$ be the Teichmüller character at $`\mathfrak P`$. By the cited theorem, $`e(\mathfrak P/p)=p-1`$ and the residue field is $`\mathbb F_p`$, so $`\omega`$ is injective and generates the cyclic group of characters $`\mathbb F_p^\times\to\mu_{p-1}`$, of order $`p-1`$. Hence there is a unique $`\alpha(t)\in\mathbb Z/(p-1)`$ with $`\chi(t)=\omega^{-\alpha(t)}`$, and $`t\mapsto\alpha(t)`$ is an injective homomorphism $`\mathbb Z/r\to\mathbb Z/(p-1)`$.

**The homomorphism $`S`$.** Let $`S(t)`$ be the class of $`\alpha(t)/(p-1)`$ in $`\mathbb Q/\mathbb Z`$. The map $`\mathbb Z/(p-1)\to\mathbb Q/\mathbb Z`$, $`\alpha\mapsto\alpha/(p-1)`$, is an injective homomorphism, so $`S`$ is an injective homomorphism. Let $`a(t)\in\{0,\dots,p-2\}`$ represent $`\alpha(t)`$. The representative of $`S(t)`$ in $`[0,1)`$ is $`a(t)/(p-1)`$. Since $`\chi(t)(0)=0`$,

```math
g(t)=\sum_{x\in\mathbb Z/p}\chi(t)(x)\psi(x)=\sum_{x\in\mathbb F_p^\times}\omega^{-a(t)}(x)\,\zeta_p^{\,x}\in L^\times,
```

and the cited theorem applied to this Gauss sum of $`\omega^{-a(t)}`$ gives $`v_{\mathfrak P}(g(t))=a(t)`$. By the formula for the order with $`F=L`$ and $`e(\mathfrak P/p)=p-1`$, $`\mathrm{ord}_B(g(t))=a(t)/(p-1)`$, the representative of $`S(t)`$ in $`[0,1)`$. The coprimality of $`p`$ and $`r`$ is not needed beyond this: the injection $`\alpha`$ already forces $`r\mid p-1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Stickelberger/GaussSums.lean#L70-L88)

```lean
/-- Weak form of Stickelberger's theorem: for the Gauss sums g(t) of χ^t over 𝔽_p (χ of order r
prime to p, ψ non-trivial) and B above p with ord p = 1, 0 ≤ ord g(t) < 1, and t ↦ ord g(t)
is an injective homomorphism ℤ/r → ℚ/ℤ.

Known result: Stickelberger's factorisation of Gauss sums; Davenport–Hasse product relation. -/
lemma stickelberger (hg : ∀ t, (g t).toMul.1 = gaussSum (χ t) ψ) (hψ : ψ.IsPrimitive)
    (w : χ.IsPrimitive) (cp : p.Coprime r) : ∃ S :
    _ →+ QZ, (⇑S).Injective ∧ ∀ t, (S t).fracRep = ordRat ℚ B (g t) := by
  obtain ⟨⟨v, hv, _⟩, K, H⟩ := exists_isPlaceOver_prime hB, smul_gaussSum g hg
  let S := AddMonoidHom.mk' (QZ.mk <| ordRat ℚ B <| g ·) fun a b ↦ eq_iff_sub_mem.2 (by
    simpa [← map_add, ← map_sub, ← range_castAddHom, eq_comm] using
      hv.ordRat_int_of_inertia_fixed fun σ :
      Gal(Ω/ℚ) ↦ (by simp [H, cycCharMod_of_mem_inertiaGroup ·, cp.valuation_eq_one hB]; abel))
  have lt u {χ : MulChar (ZMod p) (𝓞 Ω)} {ψ} e h := ((hv.ordRat_nonneg_iff u).2 (Eq.subst (.symm e)
    (algebraMap_ringOfIntegers_mem B (gaussSum χ ψ)))).lt_of_ne' (hv.ordRat_eq_zero_iff.1.mt
    (e ▸ (mem_centrePrime.1 (by
    simpa [gaussSum, residue_eq_one_of_pow_prime_eq_one hB, -ne]
      using congr($(gaussSum_one_right h) ∈ centrePrime ..))).ne))
  have L t : (S t).fracRep = _ := (toIcoMod_eq_self _).2 (by_cases (by simp_all
    [hv.ordRat_eq_zero_iff.2, gaussSum_one_left (by simpa using @hψ 1)]) fun h ↦
    ⟨(lt _ (hg t) h).le, by simpa [*] using lt (.ofNeZero p out - g t) (by
    simpa [field, ← hg] using congr($((gaussSum_mul_gaussSum_eq_card h hψ).symm).val)) (by simpa)⟩)
  use S, .of_ker S fun t e ↦ by
    simpa [w.zmod_char_eq_one_iff, ← L, e, QZ.mk.map_zero ▸ QZ.fracRep_mk 0] using lt _ (hg t)
```
