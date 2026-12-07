---
type: lemma
title: "Existence of tame exponents and coprimality for the chosen tame generator"
status: draft
source:
  kind: note
depends_on: [lib_tame_inertia_structure]
uses_definitions: [grh_is_tame_exponent, grh_tame_generator, grh_g, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_isTameExponent"
  module: "Lib.GaloisRep.LocalGlobal.TameExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/TameExponent.lean"
  lines: "60-79"
  statement_hash: "6df20b17452e"
  proof_hash: "b870b6131b41"
---

## Statement

Let $`E`$ be a number field with a chosen embedding in the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`w`$ be a finite place of $`E`$, let $`k_w`$ be the residue field of the completion $`E_w`$, and put $`q_w=\#k_w`$. Let $`K`$ be an algebraically closed field equipped with a $`k_w`$-algebra structure, and let $`T:K\to\mathbb C`$ be an injective multiplicative character, with $`T(0)=0`$; thus $`T`$ is a faithful multiplicative character of the algebraically closed field $`K`$. Let $`A`$ be a valuation subring of $`\Omega`$ lying over $`w`$, meaning that $`v_A(x)<1`$ if and only if $`x\in w`$ for every $`x\in\mathcal O_E`$, where $`v_A`$ is the multiplicative valuation of $`A`$. Write $`I_A`$ for the inertia subgroup of $`\mathrm{Gal}(\Omega/E)`$ and $`\tau_A\in I_A`$ for the [chosen tame inertia generator](../definitions/grh_tame_generator.md).

For every $`f\in\mathbb N`$, set $`m=f!`$ and $`n=q_w^m-1`$. There exists $`s\in I_A`$ with [tame exponent](../definitions/grh_is_tame_exponent.md) $`1`$ at parameter $`m`$. Moreover, for every $`s\in\mathrm{Gal}(\Omega/E)`$ with $`s\in I_A`$, there exists $`a\in\mathbb N`$ such that $`s`$ has tame exponent $`a`$ at parameter $`m`$ and

```math
s=\tau_A\quad\Longrightarrow\quad \gcd(a,n)=1.
```

Under the standing hypotheses, having tame exponent $`a`$ at parameter $`m`$ means that $`m\ne0`$, $`s\in I_A`$, and there exist a unital ring homomorphism $`\phi:\mathcal O_\Omega\to K`$, an element $`\pi\in E`$, an element $`z\in\Omega`$, and an element $`t\in\mathcal O_\Omega`$ with the following properties. The centre $`\mathfrak m_A\cap\mathcal O_\Omega`$ of $`A`$ on $`\mathcal O_\Omega`$ is contained in $`\ker\phi`$, and $`\phi`$ on $`\mathcal O_E`$ agrees with reduction to $`k_w`$ followed by the structure map to $`K`$. The element $`\pi`$ is a uniformizer for the restriction of $`A`$ to $`E`$, in the sense that $`v_A(x)<1`$ if and only if $`v_A(x)\le v_A(\pi)`$ for every $`x\in E`$. With the indicated embeddings into $`\Omega`$, the remaining identities are

```math
z^n=\pi,\qquad t=\frac{s(z)}{z},\qquad T(\phi(t))=\exp\!\left(\frac{2\pi_{\mathbb C} i}{n}\right)^a.
```

Here $`\pi_{\mathbb C}`$ is the usual circle constant viewed in $`\mathbb C`$.

Here $`q_w^m-1`$ is natural-number subtraction. Since $`q_w\ge2`$ and $`m=f!\ge1`$ even when $`f=0`$, it is positive and equals the ordinary difference.

## Proof

The argument is the description of the tame characters $`\theta_n(s)=s(\varpi^{1/n})/\varpi^{1/n}`$ of inertia in the [structure of tame inertia](../library/neukirch_cohomology_number_fields/assets/lib_tame_inertia_structure.md), made explicit in the present normalization. Here $`\theta_n`$ is read through the faithful character $`T`$, at $`n=q_w^m-1`$ with $`m=f!`$, and $`\tau_A`$ is the [chosen tame generator](../definitions/grh_tame_generator.md).

Put $`m=f!\ge1`$ and $`n=q_w^m-1\ge1`$. In $`\mathcal O_E`$ we have $`q_w^m\in w`$, so $`n\equiv-1\pmod w`$ and $`n\notin w`$. Since $`A`$ lies over $`w`$, this gives $`v_A(n)=1`$. By the defining property of $`\tau_A`$ there are a uniformizer $`\varpi\in E^\times`$ (the element called $`\pi`$ in the statement) and $`y\in\Omega`$ with $`y^n=\varpi`$ and $`\zeta=\tau_A(y)/y`$ a primitive $`n`$-th root of unity; note $`\zeta\in\mathcal O_\Omega`$.

**Roots of unity.** Let $`\mu_n\subset\mathcal O_\Omega`$ be the $`n`$-th roots of unity. Since $`\prod_{1\ne\zeta'\in\mu_n}(1-\zeta')=n`$ is a unit of $`A`$ and every factor lies in $`A`$, each $`1-\zeta'`$ with $`\zeta'\ne1`$ is a unit of $`A`$, so it does not lie in $`\mathfrak m_A`$. Consequently every $`s\in I_A`$ fixes $`\mu_n`$ pointwise: $`s(\zeta')/\zeta'\in\mu_n`$, and $`1-s(\zeta')/\zeta'\in\mathfrak m_A`$ because $`s`$ acts trivially modulo $`\mathfrak m_A`$.

**The residue map.** The ideal $`\mathfrak P=\mathfrak m_A\cap\mathcal O_\Omega`$ is maximal in $`\mathcal O_\Omega`$, and $`\mathfrak P\cap\mathcal O_E=w`$ because $`A`$ lies over $`w`$. So $`\mathcal O_\Omega/\mathfrak P`$ is an algebraic extension of $`k_w`$. As $`K`$ is an algebraically closed field containing $`k_w`$, there is a $`k_w`$-embedding $`\mathcal O_\Omega/\mathfrak P\to K`$. Let $`\varphi\colon\mathcal O_\Omega\to K`$ be its composite with reduction. Then $`\mathfrak P\subseteq\ker\varphi`$, and $`\varphi`$ agrees on $`\mathcal O_E`$ with reduction to $`k_w`$ followed by the structure map. By the previous paragraph $`\varphi`$ is injective on $`\mu_n`$, so $`\varphi(\zeta)`$ has order $`n`$. Since $`T`$ is injective and multiplicative, $`T(\varphi(\zeta))`$ is a primitive $`n`$-th root of unity in $`\mathbb C`$. Hence $`T(\varphi(\zeta))^j=\exp(2\pi\mathrm i/n)`$ for some $`j\in\mathbb N`$ coprime to $`n`$. Put $`\xi=\zeta^j`$, again a generator of $`\mu_n`$, with $`T(\varphi(\xi))=\exp(2\pi\mathrm i/n)`$.

**Exponents of inertia elements.** Let $`s\in I_A`$. Then $`s(y)^n=s(\varpi)=\varpi=y^n`$, so $`s(y)/y\in\mu_n`$ and $`s(y)/y=\xi^a`$ for some $`a\in\mathbb N`$. With $`z=y`$, the uniformizer $`\varpi`$, $`t=\xi^a\in\mathcal O_\Omega`$ and the map $`\varphi`$ above, we get $`z^n=\varpi`$, $`t=s(z)/z`$ and

```math
T(\varphi(t))=T(\varphi(\xi))^a=\exp\!\Bigl(\frac{2\pi\mathrm i}{n}\Bigr)^a,
```

so $`s`$ has [tame exponent](../definitions/grh_is_tame_exponent.md) $`a`$ at parameter $`m`$ (recall $`m\ne0`$). If $`s=\tau_A`$, then $`\xi^a=\zeta`$ is a generator of $`\mu_n`$, which forces $`\gcd(a,n)=1`$.

**An element of exponent one.** Put $`s=\tau_A^j\in I_A`$. Since $`\tau_A`$ fixes $`\zeta\in\mu_n`$, induction gives $`\tau_A^i(y)=\zeta^iy`$ for all $`i`$, so $`s(y)/y=\zeta^j=\xi`$. The previous paragraph with $`a=1`$ shows that $`s`$ has tame exponent $`1`$ at parameter $`m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/TameExponent.lean#L60-L79)

```lean
/-- For A above w, T injective and Q = q_w^{f!}: every s in the inertia group of A has a tame
exponent a (`IsTameExponent`), which can be taken coprime to Q − 1 for the chosen tame
generator, and some s has exponent 1. -/
lemma exists_isTameExponent (hA : IsPlaceOver A w) f :
  (∃ s : inertiaGroup _ A, IsTameExponent w A T (f)! s.1 1) ∧ ∀ s ∈ inertiaGroup _ A, ∃ a,
  IsTameExponent w A T (f)! s a ∧ (s = hA.tameGenerator → a.Coprime (w.q ^ (f)! - 1)) := by
  obtain ⟨_, H : NeZero ((w.q ^ (f)! - 1 :) : ResField w)⟩ := hA.centrePrime_liesOver,
    ⟨by simp [← card_ResField, Fin.pos']⟩
  let := Quotient.field w.1
  let := Algebra.compHom K (lift w.1 (algebraMap _ (ResField w)) (by simp))
  let ρ := (lift : _ →ₐ[_ ⧸ w.1] K).1.comp (mk (centrePrime Ω A))
  obtain ⟨_, n, hv⟩ := H.of_faithfulSMul _ K, H.of_neZero_natCast,
    hA.valuation_natCast_eq_one_iff.2 (mt algebraMap_ResField_eq_zero.2 (mod_cast H.1))
  choose π z u hz g using hA.exists_tameGenerator.choose_spec _ hv
  choose j _ G k using ((isRoot_cyclotomic_iff.1 (map_cyclotomic _ ρ ▸ (isRoot_cyclotomic_iff.2
    g.toInteger_isPrimitiveRoot).map)).map_of_injective
    IsFaithfulMulChar.injective).isPrimitiveRoot_iff.1 (Complex.isPrimitiveRoot_exp _ n.1)
  apply g.pow_of_coprime at G
  have r s h {a} e : IsTameExponent w A T _ s a := ⟨hA, by simp, h, ρ, π, z, (g.toInteger ^ j) ^
     a, by grw [← comap_ker, ← ker_le_comap, mk_ker], (lift.2 <| mk _ ·), u, hz, e, by aesop⟩
  use ⟨_, r _ (hA.tameGenerator ^ j).2 (inertia_pow_smul_div hA.tameGenerator.2 hv hz _ ▸ pow_one
    _)⟩, ((G.eq_pow_of_pow_eq_one (by simp_all [div_pow, ← map_pow])).imp fun a ⟨_, e⟩ ↦ ⟨r · · e,
    (by rwa [← G.pow_iff_coprime n.pos, e, ·])⟩)
```
