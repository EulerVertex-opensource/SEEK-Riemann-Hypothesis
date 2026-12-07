---
type: lemma
title: "Artin reciprocity and the cyclotomic component annihilation identity"
status: draft
source:
  kind: note
depends_on: [grh_exists_inertia_cyc_pow_dirichlet_eq, grh_sah, grh_sum_ord_smul_frob_eq_zero, grh_char_artin_map_principal_idele_eq_one, grh_ramification_in_tower, grh_artin_at_trivial_iff_decomp_group_le]
uses_definitions: [grh_ord_rat, grh_component_2, grh_cm_conj, grh_place_over, grh_closure_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "artin_law_component"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "233-271"
  statement_hash: "ceb1155ef72a"
  proof_hash: "05a2aa0655c7"
---

## Statement

Let $`N,m,\ell,e,q,\nu\in\mathbb N`$ with $`N,m>0`$ and $`\ell,q`$ prime. Let $`O`$ be a characteristic-zero discrete valuation ring equipped with a $`\mathbb Z_\ell`$-algebra structure, finite and free over $`\mathbb Z_\ell`$, and with finite quotients by nonzero ideals. Let $`\psi`$ be an $`O`$-valued Dirichlet character modulo $`N`$.

Write $`\Omega=\overline{\mathbb Q}`$ for the fixed algebraic closure and $`\Gamma=\mathrm{Gal}(\Omega/\mathbb Q)`$. For each positive integer $`j`$, let $`\bar\chi_j`$ be the cyclotomic character modulo $`j`$, defined by the action on the $`j`$-th roots of unity. Set $`G_N=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_N))=\ker\bar\chi_N`$, $`G=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_{Nm}))=\ker\bar\chi_{Nm}`$, and $`R=O/\ell^\nu O`$. Let $`\chi_\ell`$ denote the $`\ell`$-adic cyclotomic character and let $`\psi\chi_\ell^e`$ be the product of the cyclotomic character power and the Dirichlet character, $`(\psi\chi_\ell^e)(g)=\chi_\ell(g)^e\psi(\bar\chi_N(g))\in O^\times`$, using the algebra map to $`O`$ and the unit-valued evaluation of $`\psi`$ on units modulo $`N`$.

For a valuation subring $`A`$ of $`\Omega`$, write $`\lvert\cdot\rvert_A`$ for its multiplicative valuation. Write $`D_A\le\Gamma`$ for the decomposition group of $`A`$ (its stabilizer) and $`I_A\le D_A`$ for the inertia group, the subgroup of the stabilizer acting trivially on the residue field; the corresponding subgroups of $`G`$ are $`D_A\cap G`$ and $`I_A\cap G`$. This notation includes the trivial valuation. Let $`a\in\mathbb N`$ satisfy $`\gcd(\ell,a)=1`$ and $`a\equiv1\pmod N`$. Let $`B`$ be a valuation subring of $`\Omega`$ with $`\lvert q\rvert_B<1`$, and let $`\phi\in\Gamma`$ satisfy $`\phi\in D_B`$ and $`\lvert\phi(z)-z^q\rvert_B<1`$ for every $`z\in B`$.

Let $`x\colon\Gamma\to R`$ belong to the [component](../definitions/grh_component_2.md) $`Z^1_{\psi,e,\nu}`$ for $`(\ell,e,\psi,\nu)`$. This means that $`x`$ is locally constant for the profinite topology, that $`x(gh)=x(g)+(\psi\chi_\ell^e)(g)^{-1}x(h)`$ for all $`g,h\in\Gamma`$, and that $`x`$ vanishes on each of the following:

- The [fixed complex conjugation](../definitions/grh_cm_conj.md) $`\mathsf c`$.
- $`G_N\cap I_A`$ for every $`A`$ over a finite place of $`\mathbb Q`$ whose prime ideal does not contain $`\ell`$.
- $`G_N\cap D_A\cap\ker\chi_\ell`$ for every valuation subring $`A`$ with $`\lvert\ell\rvert_A<1`$.

Assume $`q\equiv1\pmod{Nm}`$ and $`m x(g)=0`$ for all $`g\in\Gamma`$, where multiplication by $`m`$ is repeated addition in $`R`$. Let $`y\in\Omega^\times`$ satisfy $`g(y)=y`$ for every $`g\in G`$. Assume that for every valuation subring $`A`$ of $`\Omega`$ with $`\lvert\ell\rvert_A=\lvert q\rvert_A=1`$, at least one of the following holds:

- There exists $`r\in\Omega^\times`$ such that $`\lvert y/r^m\rvert_A=1`$ and $`i(r)=r`$ for every $`i\in I_A\cap G`$.
- $`x(g)=0`$ for every $`g\in D_A`$.

Let $`U=(\mathbb Z/(Nm)\mathbb Z)^\times`$ and let $`s\colon U\to\Gamma`$ satisfy $`\bar\chi_{Nm}(s(u))=u`$ for every $`u\in U`$. Write $`\widetilde u`$ for the least nonnegative representative of the underlying residue class of $`u`$. Then there exists $`k\colon U\to\mathbb Z`$ such that, for every $`u\in U`$,

```math
\mathrm{ord}_{\mathbb Q,B}\bigl(s(u)(y)\bigr)=k(u)
```

as an equality in $`\mathbb Q`$, and such that

```math
\left(\sum_{u\in U} k(u)\,\widetilde u^{\,e}\,\psi(\widetilde u\bmod N)\right)\bigl(2(a^e-1)x(\phi)\bigr)=0
\qquad\text{in }R.
```

Here $`\mathrm{ord}_{\mathbb Q,B}`$ is the [rational order](../definitions/grh_ord_rat.md) $`\mathrm{ord}_B`$ normalized over the base field $`\mathbb Q`$, that is, at the rational $`q`$-adic place below $`B`$. Its normalization compares $`\lvert z\rvert_B^n`$ with $`\lvert q\rvert_B^j`$, with equality exactly when $`n\mathrm{ord}_{\mathbb Q,B}(z)=j`$. In the annihilation identity the integer coefficients and natural-number bases of powers are taken in $`O`$, and the scalars act through $`O\to R`$.

## Proof

Let $`K=\Omega^G=\mathbb Q(\zeta_{Nm})`$. The subgroup $`G`$ is normal because it is a kernel, and it is open because the kernel of $`\bar\chi_{Nm}`$ is open. Thus $`K`$ is a number field inside $`\Omega`$, and $`G`$ acts on $`\Omega/K`$ as a pro-Galois group. Since base-field units are precisely the invariant units, we can identify the given $`G`$-fixed $`y`$ with an element of $`K^\times`$.

Let $`v_q`$ be the finite place of $`\mathbb Q`$ associated to $`q`$. Its residue field has order $`q`$, and $`B`$ lies over it by $`\lvert q\rvert_B<1`$. The congruence $`q\equiv1\pmod{Nm}`$ gives $`D_B\subseteq G`$ by cyclotomic containment of the decomposition group at a prime congruent to one. In particular $`\phi\in G`$.

For each $`u\in U`$, put $`A_u=s(u)^{-1}\cdot B`$. It lies over $`v_q`$, since the Galois action preserves lying over a place of $`\mathbb Q`$. Choose a finite place $`w_u`$ of $`K`$ above $`v_q`$ with $`A_u`$ over $`w_u`$, using the finite place of the intermediate field below a valuation subring. At $`A_u`$ we again have $`\lvert q\rvert_{A_u}<1`$ and hence $`D_{A_u}\subseteq G`$. The decomposition-group clause of [ramification and the decomposition-group index in a tower](grh_ramification_in_tower.md) now gives both $`\#k(w_u)=q`$, where $`k(w_u)`$ denotes the residue field in this expression, and equality of the rational orders normalized over $`K`$ and over $`\mathbb Q`$ at $`A_u`$. Define $`k(u)=\mathrm{ord}_{w_u}(y)`$ using the integral order at the finite place $`w_u`$. Since the rational order on base-field units equals the normalized finite-place order, and since the rational order is invariant under the Galois action,

```math
k(u)=\mathrm{ord}_{K,A_u}(y)=\mathrm{ord}_{\mathbb Q,A_u}(y)=\mathrm{ord}_{\mathbb Q,B}\bigl(s(u)(y)\bigr).
```

The places $`w_u`$ are distinct. Indeed, if $`w_u=w_t`$, then Galois transitivity on valuation subrings above a finite place over $`K`$ gives $`h\in G`$ with $`h\cdot A_u=A_t`$. Thus $`s(t)hs(u)^{-1}`$ stabilizes $`B`$ and belongs to $`G`$. Its image under $`\bar\chi_{Nm}`$ is $`tu^{-1}`$, so $`u=t`$. The places $`w_u`$ also exhaust the finite places of $`K`$ above $`v_q`$. To see this, take such a place $`w`$ and a valuation subring $`A`$ above it, for example the [chosen valuation subring](../definitions/grh_place_over.md) $`A_w`$ over $`w`$. Then $`A`$ and $`B`$ both lie over $`v_q`$. Transitivity over $`\mathbb Q`$ gives $`\beta\in\Gamma`$ with $`A=\beta\cdot B`$. For $`u=\bar\chi_{Nm}(\beta)^{-1}`$ we have $`\beta s(u)\in G`$ and $`A=(\beta s(u))\cdot A_u`$. Consequently $`A`$ lies over $`w_u`$, and uniqueness of the finite place below a valuation subring gives $`w=w_u`$. Finally, by conjugation of Frobenius elements, the element $`F_u=s(u)^{-1}\phi s(u)`$ is a Frobenius at $`A_u`$ of exponent $`q=\#k(w_u)`$. It belongs to $`G`$ by normality.

We first record how $`\psi\chi_\ell^e`$ acts on $`m`$-torsion elements of $`R`$. Write $`m=\ell^t m_0`$ with $`t\in\mathbb N`$ and $`\ell\nmid m_0`$. Since $`\ell\nmid m_0`$, the integer $`m_0`$ is a unit in $`\mathbb Z_\ell`$, so $`m\mid\ell^t`$ in $`\mathbb Z_\ell`$ (and hence $`mO=\ell^tO`$). Suppose $`g\in\Gamma`$ and $`b\in\mathbb N`$ satisfy $`\bar\chi_{Nm}(g)=(b\bmod Nm)`$. Because $`N\mid Nm`$ and $`\ell^t\mid Nm`$, restricting the cyclotomic action gives $`\bar\chi_N(g)=(b\bmod N)`$ and $`\bar\chi_{\ell^t}(g)=(b\bmod\ell^t)`$. Thus $`\psi(\bar\chi_N(g))=\psi(b\bmod N)`$ in $`O`$, and $`\chi_\ell(g)\equiv b\pmod{\ell^t}`$ in $`\mathbb Z_\ell`$ (automatic when $`t=0`$). Since $`\chi_\ell(g)-b`$ divides $`\chi_\ell(g)^e-b^e`$, it follows that $`\ell^t`$—and hence $`m`$—divides $`\chi_\ell(g)^e-b^e`$ in $`\mathbb Z_\ell`$, and therefore in $`O`$ via the $`\mathbb Z_\ell`$-algebra map. Consequently, for any $`z\in R`$ with $`mz=0`$,

```math
(\psi\chi_\ell^e)(g)z-b^e\psi(b\bmod N)z=\psi(b\bmod N)\bigl(\chi_\ell(g)^e-b^e\bigr)z=0,
```

so $`(\psi\chi_\ell^e)(g)z=b^e\psi(b\bmod N)z`$. In particular, for any $`g\in G=\ker\bar\chi_{Nm}`$ (and hence also $`g^{-1}\in G`$), taking $`b=1`$ gives $`(\psi\chi_\ell^e)(g)z=z`$ and $`\alpha(g)z=(\psi\chi_\ell^e)(g^{-1})z=z`$ whenever $`mz=0`$, where $`\alpha=(\psi\chi_\ell^e)^{-1}`$.

Put $`d=2(a^e-1)\in O`$. Fix any additive homomorphism $`\lambda\colon R\to\mathbb Q/\mathbb Z`$. Define $`\theta\colon G\to\mathbb Q/\mathbb Z`$ by $`\theta(g)=\lambda(d x(g))`$. Since $`m`$ kills each $`x(h)`$, the kernel specialization just proved gives $`\alpha(g)x(h)=x(h)`$ for all $`g\in G`$ and $`h\in\Gamma`$. The cocycle identity therefore makes $`\theta`$ an additive character of $`G`$. It is continuous into the discrete group $`\mathbb Q/\mathbb Z`$ because $`x`$ is locally constant. Also $`m\theta=0`$ by additivity of $`\lambda`$.

We claim that $`\lvert\ell\rvert_A<1`$ implies $`\theta=0`$ on $`D_A\cap G`$. Take $`g\in D_A\cap G`$. The [prescribed values of the cyclotomic–Dirichlet character on inertia](grh_exists_inertia_cyc_pow_dirichlet_eq.md), applied using the two assumptions on $`a`$, give $`\delta\in I_A`$ with $`(\psi\chi_\ell^e)(\delta)=a^e`$ in $`O`$. Set $`\gamma=\delta^{-1}`$. The element $`c=(\gamma g)^{-1}(g\gamma)`$ belongs to $`I_A`$ because $`g`$ stabilizes $`A`$ and inertia is the kernel of the action of its stabilizer on the residue field. The characters $`\bar\chi_N`$ and $`\chi_\ell`$ have abelian targets, so both send this commutator to $`1`$. Since $`c\in D_A`$, the above-$`\ell`$ vanishing condition of the component gives $`x(c)=0`$. Apply [Sah's lemma](grh_sah.md) to the cocycle for $`\alpha`$. It gives

```math
(\alpha(\gamma)-1)x(g)=(\alpha(g)-1)x(\gamma)=0,
```

where the last equality again uses the trivial action on elements killed by $`m`$ and $`m x(\gamma)=0`$. Since $`\alpha(\gamma)=a^e`$, this proves $`d x(g)=0`$ and hence $`\theta(g)=0`$.

At every valuation subring $`A`$ over a finite place of $`\mathbb Q`$, the character $`\theta`$ also vanishes on $`I_A\cap G`$. The preceding argument applies when $`\lvert\ell\rvert_A<1`$. Otherwise $`\lvert\ell\rvert_A=1`$, since every valuation subring contains the rational integers. The rational prime ideal below $`A`$ then omits $`\ell`$ by natural numbers of valuation one at a place lying over a finite place. An element of $`I_A\cap G`$ belongs to $`I_A`$ and lies in $`G_N`$ because triviality of the cyclotomic character descends to divisors, since $`N\mid Nm`$. The away-from-$`\ell`$ vanishing condition gives $`x=0`$ there. Every $`A`$ above a finite place of $`K`$ lies over its restriction to $`\mathbb Q`$ because a valuation subring lies over the induced place on the base field, so this inertia vanishing applies in particular to all the local places used below.

For any complex conjugation $`c\in G`$, a complex conjugation squares to the identity, so $`c^2=1`$. The cocycle identity gives $`x(1)=0`$ and $`x(c^2)=x(c)+\alpha(c)x(c)=2x(c)`$, using again the trivial action of $`\alpha(c)`$ on the values of $`x`$. Hence $`\theta(c)=\lambda(d x(c))=0`$. [Artin reciprocity for principal finite ideles and characters trivial on complex conjugations](grh_char_artin_map_principal_idele_eq_one.md) thus gives trivial evaluation by $`\theta`$ on the global Artin image of the principal finite idele of $`y`$. Here and below evaluation means evaluation by the induced character on the topological abelianization.

To apply the [vanishing of a valuation-weighted sum of Frobenius character values](grh_sum_ord_smul_frob_eq_zero.md), take a finite place $`w`$ of $`K`$ outside the range of $`u\mapsto w_u`$ and take $`A=A_w`$. If $`\lvert\ell\rvert_A<1`$, then $`\theta`$ vanishes on $`D_A\cap G`$ by the claim. The implication from the decomposition-group kernel condition in [triviality of a character on the local Artin image](grh_artin_at_trivial_iff_decomp_group_le.md) makes the local Artin evaluation at $`w`$ trivial on every element of $`K_w^\times`$, including the component of the principal idele of $`y`$.

In the other case $`\lvert\ell\rvert_A=1`$. We also have $`\lvert q\rvert_A=1`$. Indeed $`\lvert q\rvert_A\le1`$, and strict inequality would put $`A`$ over $`v_q`$ by the description of the finite place of $`\mathbb Q`$ associated to $`q`$. Uniqueness of the rational place below $`A`$ would then put $`w`$ above $`v_q`$, contrary to the exhaustion of those places by the $`w_u`$. The hypothesis at $`A`$ now applies. If $`x`$ vanishes on $`D_A`$, then $`\theta`$ vanishes on $`D_A\cap G`$, giving the trivial local Artin evaluation as before. If the hypothesis supplies an $`r`$, the equality $`\lvert y/r^m\rvert_A=1`$ and invariance of $`r`$ under $`I_A\cap G`$ give the unit-ratio condition in the vanishing of the weighted Frobenius sum with exponent $`m`$. The inertia vanishing already proved gives the accompanying condition $`I_A\cap G\subseteq\ker\theta`$.

We have verified the principal-idele and local hypotheses of the vanishing of the weighted Frobenius sum. Its indexed places are distinct, each $`A_u`$ lies over $`w_u`$, each $`F_u`$ has the required Frobenius exponent, and $`\theta`$ kills $`I_{A_u}\cap G`$. With $`m\theta=0`$, it gives

```math
\sum_{u\in U} k(u)\,\theta(F_u)=0\qquad\text{in }\mathbb Q/\mathbb Z.
```

To evaluate each term, use the conjugation formula for a cocycle under a fixed-point condition with the element being conjugated equal to $`\phi`$ and the conjugating element equal to $`s(u)^{-1}`$. Its invariance hypothesis holds because $`\phi\in G`$ and $`m x(s(u))=0`$. Consequently $`x(F_u)=\alpha(s(u)^{-1})x(\phi)=(\psi\chi_\ell^e)(s(u))x(\phi)`$. Since $`\bar\chi_{Nm}(s(u))=u=(\widetilde u\bmod Nm)`$ and $`m x(\phi)=0`$, the $`m`$-torsion scalar-action identity proved above with $`b=\widetilde u`$ rewrites this as

```math
x(F_u)=\widetilde u^{\,e}\,\psi(\widetilde u\bmod N)\,x(\phi).
```

By commutativity of the scalar action and additivity of $`\lambda`$, the sum supplied by reciprocity is therefore

```math
\lambda\!\left(\left(\sum_{u\in U} k(u)\,\widetilde u^{\,e}\,\psi(\widetilde u\bmod N)\right)d x(\phi)\right)=0.
```

The integral factors $`k(u)`$ pass through $`\lambda`$ as integer multiples in the additive groups. Since $`\lambda`$ was arbitrary and homomorphisms to $`\mathbb Q/\mathbb Z`$ separate points, the asserted equality holds in $`R`$. The same function $`k`$ satisfies the order equalities proved above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L233-L271)

```lean
/-- Artin reciprocity over K = ℚ(ζ_{Nm}). Let x in `component` have mx = 0, φ be a Frobenius
at B above a prime q ≡ 1 mod Nm, a ≡ 1 mod N prime to l, y in K^×. Suppose at each place off
lq, x kills the decomposition group or y/r^m is a unit for some r fixed by inertia over K.
Then the ord_B(σ_u y) are integers and ∑_u ord_B(σ_u y)u^eψ(u) kills 2(a^e−1)x(φ), where σ_u
raises ζ_{Nm} to the power u ∈ (ℤ/Nm)^×. -/
lemma artin_law_component (hq' : q ≡ 1 [MOD N * m]) (hM : ∀ g, m • x g = 0) {y} (hy : ∀ g :
  cycloGalGroup (N * m), galUnitsRep g y = y) (H : ∀ A, A.valuation (l : Ω) = 1 → A.valuation
  q = 1 → (∃ r, A.valuation (y - m • r).toMul = 1 ∧ ∀ i ∈ inertiaGroup (cycloGalGroup (N * m)) A,
  galUnitsRep i r = r) ∨ ∀ g ∈ decompGroup _ A, x g = 0) {s : _ → _} (hs : ∀ u,
  cycCharMod Ω (N * m) (s u) = u) : ∃ k : _ → ℤ, (∀ u, ordRat ℚ B (galUnitsRep (s u) y) = k u) ∧
  (∑ u, k u * (u.1.val ^ e * ψ u.1.val)) • (2 * (a ^ e - 1) : O) • x φ = 0 := by
  set d : O := 2 * _; let G := cycloGalGroup (N * m)
  obtain ⟨⟨v, ⟨⟨⟩⟩, -, R⟩, D, ⟨Y, Z⟩, y, ⟨⟩⟩ := @exists_rat_place_of_prime q Fact.out,
    decompGroup_le_cycloGalGroup hB hq', hx.2, (ofBase_bijective G).2 ⟨y, hy⟩
  have b u := (R B hB).smul (s u)⁻¹
  choose w hw _ using (b · |>.exists_above (L := fixedFieldOf G))
  have T u := ((b u).ramification_in_tower G (hw u)).1 (decompGroup_le_cycloGalGroup
    (b u).valuation_q_lt_one hq')
  refine ⟨_, fun u ↦ by simpa [T, ← (b u).ordRat_smul (s u)]
    using! (hw u).ordRat_ofBase (Γ := G) y, eq_zero_of_forall_hom_eq_zero fun lam ↦ ?_⟩
  let χ : QZChar G := ⟨_, (hx.1.comp (lam <| d • ·)).continuous.comp continuous_subtype_val,
    (by simp [*, cycPowDirichlet_smul_eq_self ·.2])⟩
  have L (A : ClosurePlace) := (A.valuation_le_one l).eq_or_lt.imp_right fun h g (_ : g.1
      ∈ decompGroup _ A) ↦ show χ.1 g = 0 by
    obtain ⟨δ, ⟨⟩, _⟩ := exists_inertia_cycPowDirichlet_eq (ψ := ψ) ha h1 h e
    have := sah Y δ⁻¹ g (Z _ (.inr ⟨by simp [mul_comm], .inr ⟨A, by simp_all [mul_comm, mul_mem]⟩⟩))
    simp_all [χ, d, mul_smul, sub_smul, cycPowDirichlet_smul_eq_self g.2]
  have U {A v} h g hg := (L A).elim ((by simp [χ, ·]) ∘ Z g.1 ∘ (.inr ⟨cycCharMod_eq_one_of_dvd ⟨_,
    rfl⟩ g.2, .inl ⟨v, (IsPlaceOver.valuation_natCast_eq_one_iff h).1 ·, _, h, hg⟩⟩)) (· g hg.1)
  simpa [sum_smul, χ, (· ∘ ·), ↓cocycle_conj_eq_smul Y, cycPowDirichlet_smul_eq_self (D hφ.1),
    smul_comm d, *, ← zsmul_eq_mul, cycPowDirichlet_smul zmod_eq_natCast_val (hM _)] using
    sum_ord_smul_frob_eq_zero (by
    ext; simp [χ, ← map_nsmul, smul_comm, *]) (char_artinMap_principalIdele_eq_one χ y fun c h ↦ by
    simpa [χ, d, *, two_mul, add_smul,
      cycPowDirichlet_smul_eq_self c.2] using congr(lam ((_ : O) • x (c *
    $h.mul_self)))) (fun u t e ↦ (IsPlaceOver.exists_smul G (hw t) (e ▸ hw u)).rec fun _ a ↦ by
    erw [eq_inv_smul_iff, smul_smul, smul_smul] at a
    simpa [mem_ker.1, mul_inv_eq_one, *] using D a) (s := (⟨_, (normal_ker _).1 _ (D hφ.1) <| s⁻¹
    ·⟩)) (⟨hw ·, by simpa [T] using! hφ.conj _, U (b _)⟩) fun t k ↦ ((L _).elim (H _ ·
    (eq_of_le_of_not_lt (by simp) (R _ · |>.exists_smul Gal(Ω/ℚ) (R B hB) |>.rec fun _ e ↦ k ⟨_, (hw
    _).unique (by simpa [← e, smul_smul] using! t.isPlaceOver_placeOver.smul (⟨_,
    (eq_iff _).1 (hs _).symm⟩ : G))⟩)) |>.symm.imp_left (by aesop)) .inl).imp
    ((t.isPlaceOver_placeOver.artinAt_trivial_iff_decompGroup_le χ).2 · _) (⟨·,
    U t.isPlaceOver_placeOver.isPlaceOver_below⟩)
```
