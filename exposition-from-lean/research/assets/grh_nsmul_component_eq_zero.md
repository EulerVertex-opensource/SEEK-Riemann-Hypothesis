---
type: lemma
title: "Stickelberger annihilation of an odd twisted cocycle component"
status: draft
source:
  kind: note
depends_on: [grh_exists_frob_not_mem, grh_not_cyclo_gal_group_le_zero_subgroup, grh_exists_jacobi_family, grh_artin_law_component, grh_cyc_char_mod_surjective, grh_sum_floor_diff_dvd]
uses_definitions: [grh_component_2, grh_cm_conj, grh_is_stickelberger_bound, grh_ord_rat, grh_floor_diff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "nsmul_component_eq_zero"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "367-378"
  statement_hash: "b8b1f7900f79"
  proof_hash: "7fa262d1d0a0"
---

## Statement

Let $`O`$ be a commutative ring, and let $`N,\ell,e,X,\nu\in\mathbb N`$ with $`N\ne0`$ and $`\ell`$ prime. Assume that $`O`$ is a discrete valuation ring of characteristic zero, equipped with a $`\mathbb Z_\ell`$-algebra structure for which it is finite and free as a $`\mathbb Z_\ell`$-module, and that $`O/I`$ is finite for every nonzero ideal $`I`$ of $`O`$. Let $`\psi`$ be an $`O`$-valued Dirichlet character modulo $`N`$.

Assume that $`X`$ is a [Stickelberger bound](../definitions/grh_is_stickelberger_bound.md) for $`(N,e)`$. This means that for every prime $`p`$ there exists $`a\in\mathbb N`$ with $`a\equiv1\pmod N`$ and $`\gcd(p,a)=1`$ such that

```math
\max(a^e-1,0)\,\max(a^{e+1}-1,0)\mid X
```

in $`\mathbb N`$. It also means that for every $`b\in\mathbb N`$ with $`b\equiv1\pmod N`$, every characteristic-zero integral domain $`C`$ (in the base universe of sets), and every $`C`$-valued Dirichlet character $`\eta`$ modulo $`N`$ with $`\eta(-1)=-(-1)^e`$, there exists $`w\in C`$ such that for every positive integer $`m`$ with $`\gcd(m,b)=1`$,

```math
(b^{e+1}-1)X\equiv 2w\sum_{j=0}^{Nm-1}\left\lfloor\frac{bj}{Nm}\right\rfloor j^e\eta(j)\pmod{mC}.
```

Let $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ for the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and let $`\mathsf c`$ be the [fixed complex conjugation](../definitions/grh_cm_conj.md). Write $`\chi_\ell`$ for the $`\ell`$-adic cyclotomic character and $`\bar\chi_N`$ for the cyclotomic character modulo $`N`$. Let $`\psi\chi_\ell^e\colon G\to O^\times`$ be the product $`(\psi\chi_\ell^e)(g)=\chi_\ell(g)^e\psi(\bar\chi_N(g))`$, using the given algebra map on the first factor and the restriction of $`\psi`$ to units on the second. Assume $`(\psi\chi_\ell^e)(\mathsf c)=-1`$ and $`e\ne0`$.

Set $`R=O/\ell^\nu O`$. Let $`I_{\ne\ell}`$ be the union of the inertia groups in $`G`$ of the valuation subrings of $`\Omega`$ lying over finite places of $`\mathbb Q`$ other than $`\ell`$. For each valuation subring $`A`$ of $`\Omega`$, let $`\lvert\cdot\rvert_A`$ denote its multiplicative valuation and $`D_A`$ its decomposition group in $`G`$. Suppose $`z\colon G\to R`$ is locally constant, satisfies $`z(gh)=z(g)+(\psi\chi_\ell^e)(g)^{-1}z(h)`$ for all $`g,h\in G`$ with scalars acting through $`O\to R`$, and vanishes on

```math
\{\mathsf c\}\cup\left(\ker\bar\chi_N\cap\left(I_{\ne\ell}\cup\bigcup_{A:\,\lvert\ell\rvert_A<1}(D_A\cap\ker\chi_\ell)\right)\right).
```

Then $`(4X^2)z=0`$ as a function $`G\to R`$, where the natural number acts by pointwise repeated addition. The case $`\nu=0`$ gives the zero coefficient ring.

## Proof

For $`\nu=0`$ the conclusion is immediate. Put $`m=\ell^\nu`$, $`T=Nm`$, and let $`\rho\colon O\to R`$ be the quotient map. The first clause of the Stickelberger bound applied to $`\ell`$ gives $`a\equiv1\pmod N`$ with $`\gcd(\ell,a)=1`$. Thus $`a\ge1`$, and the truncated differences in that clause are ordinary differences. In particular, $`d=(a^e-1)(a^{e+1}-1)`$ divides $`X`$ in $`\mathbb N`$.

Suppose $`(4X^2)z\ne0`$ and set $`z_0=(2X^2)z`$. Scaling preserves local constancy, the cocycle identity, and the vanishing conditions, so $`z_0(\mathsf c)=0`$. Since $`(\psi\chi_\ell^e)(\mathsf c)=-1`$,

```math
((\psi\chi_\ell^e)(\mathsf c)^{-1}-1)z_0=-2z_0=-(4X^2)z\ne0.
```

Apply [noncontainment of cyclotomic Galois subgroups in the zero subgroup of a cocycle](grh_not_cyclo_gal_group_le_zero_subgroup.md) to $`z_0`$ with character $`(\psi\chi_\ell^e)^{-1}`$ and element $`\mathsf c`$. It shows that $`G_T=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_T))=\ker\bar\chi_T`$ is not contained in the open subgroup $`\ker z_0`$ on which $`z_0`$ vanishes. Taking this subgroup for both open subgroups in the [existence of an arithmetic Frobenius outside two open subgroups](grh_exists_frob_not_mem.md) gives a prime $`p\equiv1\pmod T`$, a valuation subring $`B`$ of $`\Omega`$ with $`\lvert p\rvert_B<1`$, and an arithmetic Frobenius $`\sigma`$ at $`B`$ for $`p`$ such that $`z_0(\sigma)\ne0`$.

Choose a Jacobi family $`J\colon\mathbb Q/\mathbb Z\to\Omega^\times`$ by the [existence of a Jacobi family with Stickelberger orders](grh_exists_jacobi_family.md) at $`B`$ with parameter $`a`$, writing its target group additively. Let $`i\colon\mathbb Z/T\mathbb Z\to\mathbb Q/\mathbb Z`$ send the class of $`j`$ to the class of $`j/T`$, and set $`y=J(i(1))`$. Every element of the image of $`i`$ is killed by $`T`$, so the Jacobi family identities at modulus $`T`$ apply. For $`g\in G_T`$, the Galois transformation formula with exponent $`1`$ gives $`g(y)=y`$. The valuation identity away from $`p`$ gives $`\lvert y\rvert_A=1`$ whenever $`\lvert p\rvert_A=1`$, where the valuation is evaluated on the multiplicative element represented by $`y`$.

By [surjectivity of the cyclotomic character over the rationals](grh_cyc_char_mod_surjective.md), choose a section $`s\colon(\mathbb Z/T\mathbb Z)^\times\to G`$ of $`\bar\chi_T`$. Apply [Artin reciprocity and the cyclotomic component annihilation identity](grh_artin_law_component.md) to $`z`$ with parameter $`a`$, prime $`p`$, place $`B`$, Frobenius $`\sigma`$, modulus factor $`m`$, element $`y`$, and section $`s`$. The required congruence is $`p\equiv1\pmod{Nm}`$, and $`mz(g)=0`$ for every $`g\in G`$ because $`R=O/mO`$. The element $`y`$ is fixed by $`G_T`$. For each $`A`$ with $`\lvert\ell\rvert_A=\lvert p\rvert_A=1`$, take the first alternative of the local hypothesis with witness $`0`$ in the additively written group $`\Omega^\times`$. This witness represents the multiplicative unit $`1`$ and is fixed by inertia. The element $`y-m\cdot0=y`$ has valuation $`1`$ at $`A`$ by the Jacobi family identity.

For each $`u\in(\mathbb Z/T\mathbb Z)^\times`$, let $`j_u\in\{0,\ldots,T-1\}`$ be the representative of its underlying residue class. The Galois transformation formula with exponent $`j_u`$ gives $`s(u)(y)=J(j_ui(1))=J(i(u))`$, where $`i(u)`$ uses the underlying residue class. The Artin law gives an integer $`k(u)`$ whose image in $`\mathbb Q`$ is the [normalized order](../definitions/grh_ord_rat.md) $`\mathrm{ord}_{\mathbb Q,B}(s(u)(y))`$, normalized over $`\mathbb Q`$. The Jacobi family computes that same order as the image of $`F_a(i(u))`$, where $`F_a(x)=\lfloor a\{x\}\rfloor-\lfloor a\{-x\}\rfloor`$ is the [difference of floors](../definitions/grh_floor_diff.md) and $`\{x\}`$ is the representative of $`x`$ in $`[0,1)`$. Injectivity of $`\mathbb Z\to\mathbb Q`$ gives $`k(u)=F_a(i(u))`$. Consequently, with

```math
S=\sum_{u\in(\mathbb Z/T\mathbb Z)^\times}F_a(i(u))\,j_u^e\psi(j_u)\in O,
```

the Artin identity is $`\rho(S)\,2(a^e-1)z(\sigma)=0`$ in $`R`$.

Apply the [divisibility of the floor-difference sum modulo a prime power](grh_sum_floor_diff_dvd.md) with exponent $`\nu`$, the given Stickelberger bound, the oddness condition, $`e\ne0`$, and the congruence and coprimality conditions on $`a`$. It gives $`b\in R`$ such that $`\rho((a^{e+1}-1)X)=\rho(S)b`$. Multiplying the Artin identity by $`b`$ yields

```math
2(a^e-1)(a^{e+1}-1)Xz(\sigma)=2dXz(\sigma)=0.
```

Since $`d\mid X`$, write $`X=dr`$ with $`r\in\mathbb N`$. Multiplying by $`r`$ gives $`(2X^2)z(\sigma)=0`$, which contradicts $`z_0(\sigma)\ne0`$. Hence $`(4X^2)z=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L367-L378)

```lean
/-- Stickelberger annihilator. Let O satisfy `PadicIntegerRing` O l, e ≥ 1, c a complex conjugation
with (cyc^eψ)(c) = −1, and let X satisfy `IsStickelbergerBound` N e X. Then 4X² kills every cocycle
in `component` (values in O/l^ν).

Known result: Stickelberger annihilation and Kolyvagin–Rubin bound for odd twisted components. -/
lemma nsmul_component_eq_zero {z} (hz : z ∈ component l e ψ ν) : (4 * X * X) • z = 0 := by
  by_contra
  obtain ⟨⟨a, t, r, b, rfl⟩, p, P, B, σ, D, F, h0 : _ ≠ _, -⟩ := h.1 l L.1,
    exists_frob_notMem (N * l ^ ν) ⟨_, not_cycloGalGroup_le_zeroSubgroup (nsmul_mem hz (2 * X * X))
    cmConj (by simp [hz.2.2]) (by simp [*, sub_smul]; grind) _⟩
  have hJ := ((exists_jacobi_family D a).choose_spec P (x := ofZMod (N * l ^ ν) ·) (by
    simp [↓natCast_self, ← map_nsmul]))
  obtain ⟨⟨⟩, ⟨⟩⟩ :=
    artin_law_component r t D F hz P (by simp) (by simpa using ((hJ 1).2.1 · 1)) (fun _ _ _ ↦
    .inl ⟨0, by simp [*]⟩) (surjInv_eq (cycCharMod_surjective _)), sum_floorDiff_dvd h hc he ν t r
  cases a <;> simp_all [(hJ 1).2.1 _ _ zmod_eq_natCast_val, surjInv_eq, ← map_nsmul,
    Algebra.smul_def, map_ofNat]; grind
```
