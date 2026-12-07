---
type: lemma
title: "Kolyvagin–Rubin detecting points for an odd twisted component"
status: draft
source:
  kind: note
depends_on: [grh_exists_inertia_cyc_pow_dirichlet_eq, grh_finite_vanishing_cocycles, grh_not_cyclo_gal_group_le_zero_subgroup, grh_exists_frob_not_mem, grh_exists_kolyvagin_cocycles, grh_sum_floor_diff_dvd, lib_decomposition_group_onto_residue_automorphisms, grh_gap_reciprocity_mod_ell]
uses_definitions: [grh_vanishing_cocycles, grh_inertia_off, grh_cm_conj, grh_is_stickelberger_bound, grh_component_2, grh_floor_diff, grh_inertia_above, grh_inertia_group, grh_is_frob_2, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_detecting_points_component"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "387-452"
  statement_hash: "3f2a7cdefea9"
  proof_hash: "ad4030e2afbf"
---

## Statement

Let $`N,\ell,e,X,\nu\in\mathbb N`$, with $`N\ne0`$ and $`\ell`$ prime. Let $`O`$ be a characteristic-zero discrete valuation ring equipped with a $`\mathbb Z_\ell`$-algebra structure, finite and free over $`\mathbb Z_\ell`$, with $`O/I`$ finite for every nonzero ideal $`I`$. Let $`\psi`$ be a Dirichlet character modulo $`N`$ with values in $`O`$. Write $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ for the absolute Galois group of $`\mathbb Q`$ formed using the fixed algebraic closure $`\Omega`$, and let $`\mathsf c\in G`$ be the [fixed complex conjugation](../definitions/grh_cm_conj.md). For $`j\in\mathbb N`$, let $`\psi\chi_\ell^{j}:G\to O^\times`$ be the product of the $`j`$th power of the $`\ell`$-adic cyclotomic character, viewed in $`O^\times`$, and the character on $`G`$ obtained from $`\psi`$ through the action on the $`N`$th roots of unity.

Assume that $`X`$ is a [Stickelberger bound](../definitions/grh_is_stickelberger_bound.md) for $`(N,e)`$, $`(\psi\chi_\ell^e)(\mathsf c)=-1`$, $`e\ne0`$, $`X\ne0`$, and $`N+e+3<\ell`$. That $`X`$ is a Stickelberger bound for $`(N,e)`$ means that both of the following hold.

- For each prime $`p`$ there is a $`c\in\mathbb N`$ with $`c\equiv1\pmod N`$, $`\gcd(p,c)=1`$, and $`(c^e\mathbin{\dot-}1)(c^{e+1}\mathbin{\dot-}1)\mid X`$ in $`\mathbb N`$, where $`u\mathbin{\dot-}v=\max(u-v,0)`$.
- For every $`c\in\mathbb N`$ with $`c\equiv1\pmod N`$, every characteristic-zero integral domain $`R`$, and every Dirichlet character $`\eta`$ modulo $`N`$ with values in $`R`$ satisfying $`\eta(-1)=-(-1)^e`$, there is a $`w\in R`$ such that, for every positive integer $`d`$ coprime to $`c`$, the following congruence holds modulo $`dR`$, with the integers mapped into $`R`$.

  $`\displaystyle (c^{e+1}-1)X\equiv 2w\sum_{k=0}^{Nd-1}\left\lfloor\frac{ck}{Nd}\right\rfloor k^e\eta(k)\pmod{dR}.`$

For a positive integer $`f`$, let $`G_f=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_f))\le G`$ be the subgroup fixing all $`f`$th roots of unity. For a valuation subring $`A`$ of $`\Omega`$, write $`\lvert\cdot\rvert_A`$ for its multiplicative valuation and $`D_A`$ and $`I_A`$ for its decomposition and inertia groups in $`G`$. Let $`C=Z^1_{\psi,e,\nu}`$ be the [component](../definitions/grh_component_2.md) for $`(\ell,e,\psi,\nu)`$. Explicitly, $`C`$ consists of the locally constant functions $`x:G\to O/\ell^\nu O`$ satisfying $`x(gh)=x(g)+(\psi\chi_\ell^e)(g)^{-1}x(h)`$ for all $`g,h\in G`$ and vanishing on each of the following sets.

- The singleton $`\{\mathsf c\}`$.
- The intersection of $`G_N`$ with the union of the inertia groups $`I_A`$ over the places $`A`$ above rational primes other than $`\ell`$.
- The intersection of $`G_N`$ with the union, over the valuation subrings $`A`$ with $`\lvert\ell\rvert_A<1`$, of the elements of $`D_A`$ on which the $`\mathbb Z_\ell^\times`$-valued cyclotomic character is $`1`$.

Set $`m=v_\ell(X)+1`$, where $`v_\ell(X)`$ is the exponent of $`\ell`$ in the prime factorization of $`X`$. There exist elements $`\gamma(0),\ldots,\gamma(m-1)\in G`$ such that for every function $`x:G\to O/\ell^\nu O`$ belonging to $`C`$, vanishing at $`\gamma(i)`$ for every $`i\in\{0,\ldots,m-1\}`$ implies $`x=0`$ as a function. The statement allows $`\nu=0`$, in which case $`O/\ell^\nu O=O/O`$.

## Proof

Suppose that every tuple of $`m`$ elements of $`G`$ admits a nonzero $`x\in C`$ vanishing at all its entries. Choose a generator of $`(\mathbb Z/\ell\mathbb Z)^\times`$. By the Chinese remainder theorem, since $`N<\ell`$, choose a positive integer $`a`$ whose residue modulo $`\ell`$ is this generator and with $`a\equiv1\pmod N`$. We have $`\ell\nmid a`$ and $`0< e< e+1<\ell-1`$. Thus neither $`a^e-1`$ nor $`a^{e+1}-1`$ is divisible by $`\ell`$. Also $`\ell>2`$ and $`\varphi(N\ell)=\varphi(N)(\ell-1)`$ with $`0<\varphi(N)\le N<\ell`$. Consequently each of $`2`$, $`\varphi(N\ell)`$, $`a^e-1`$, and $`a^{e+1}-1`$ is a unit in $`\mathbb Z_\ell`$ and hence in $`O`$.

For each rational prime $`r`$, there is a valuation subring $`A`$ of $`\Omega`$ with $`\lvert r\rvert_A<1`$, obtained by pulling back the valuation ring of an algebraic closure of $`\mathbb Q_r`$ along an embedding of $`\Omega`$, as in the prime has valuation less than one in the pulled-back $`p`$-adic valuation ring. At such a place over $`\ell`$, the [prescribed values of the cyclotomic–Dirichlet character on inertia](grh_exists_inertia_cyc_pow_dirichlet_eq.md) give an inertia element $`\delta`$ with $`(\psi\chi_\ell^{e+1})(\delta)=a^{e+1}`$ in $`O`$. In particular, $`(\psi\chi_\ell^{e+1})(\delta)-1`$ acts invertibly on every $`O`$-module.

Put $`R_m=O/\ell^mO`$ and $`Z=\{z\in C:z\ne0,\ \ell z=0\}`$. For a finite set $`T`$ of rational primes, let $`I^{(T)}_{N,\ell}`$ be the set of [cyclotomic Galois elements in inertia away](../definitions/grh_inertia_off.md) from $`T`$, and put

```math
Y_T=Z^1\bigl(G,R_m(\psi\chi_\ell^{e+1})\bigr)^{I^{(T)}_{N,\ell}=0},\qquad Y=Y_\varnothing,
```

the [locally constant cocycles vanishing](../definitions/grh_vanishing_cocycles.md) on $`I^{(T)}_{N,\ell}`$. Thus $`Y_T`$ consists of the locally constant $`\psi\chi_\ell^{e+1}`$-cocycles into $`R_m`$ that vanish on any element of $`G_N\cap I_A`$ whenever $`\lvert\ell\rvert_A=1`$ and $`\lvert r\rvert_A\ge1`$ for every $`r\in T`$. Both $`Z`$ and $`Y`$ are finite. Indeed, the coefficient quotients $`O/\ell^\nu O`$ and $`R_m=O/\ell^m O`$ are finite since $`\ell^\nu`$ and $`\ell^m`$ are nonzero in the characteristic-zero domain $`O`$. Moreover, for any $`k,j\in\mathbb N`$, any $`g\in G_{N\ell^k}`$, and any element $`y`$ of an $`O`$-module with $`\ell^k y=0`$, both $`(\psi\chi_\ell^j)(g)`$ and $`(\psi\chi_\ell^j)(g)^{-1}`$ fix $`y`$: for $`k=0`$ we have $`y=0`$ (and $`O/\ell^0 O=0`$); for $`k\ge1`$, since $`g\in G_{N\ell^k}`$ fixes all $`N`$th roots of unity and all $`\ell^k`$th roots of unity, the Dirichlet factor at $`g`$ is $`\psi(1)=1`$ and $`\chi_\ell(g)\equiv1\pmod{\ell^k\mathbb Z_\ell}`$, so $`\ell^k\mid \chi_\ell(g)-1\mid \chi_\ell(g)^j-1`$ in $`O`$ and hence $`(\psi\chi_\ell^j)(g)y=y`$; applying the same argument to $`g^{-1}\in G_{N\ell^k}`$ gives $`(\psi\chi_\ell^j)(g)^{-1}y=(\psi\chi_\ell^j)(g^{-1})y=y`$. For $`C`$, every element of $`O/\ell^\nu O`$ is killed by $`\ell^\nu`$, so $`G_{N\ell^\nu}`$ acts trivially on $`O/\ell^\nu O`$ through $`(\psi\chi_\ell^e)^{-1}`$. The vanishing set contains $`G_N`$ intersected with all inertia away from $`\ell`$, as required by the [finiteness of cocycles with prescribed vanishing](grh_finite_vanishing_cocycles.md). This proves finiteness of $`C`$ and hence of $`Z`$. For $`Y`$, every element of $`R_m`$ is killed by $`\ell^m`$, so the same calculation with $`k=m`$ and $`j=e+1`$ gives trivial action of $`G_{N\ell^m}`$ on $`R_m`$ through $`\psi\chi_\ell^{e+1}`$, and a place above a rational prime different from $`\ell`$ has $`\lvert\ell\rvert_A=1`$, so the same finiteness lemma applies.

For any locally constant cocycle $`u`$ here, write $`\ker u=\{g\in G:u(g)=0\}`$, the open subgroup where $`u`$ vanishes. Each $`z\in Z`$ has $`z(\mathsf c)=0`$ and $`((\psi\chi_\ell^e)(\mathsf c)^{-1}-1)z=-2z\ne0`$. By [noncontainment of cyclotomic Galois subgroups in the zero subgroup of a cocycle](grh_not_cyclo_gal_group_le_zero_subgroup.md), $`G_f\nsubseteq\ker z`$ for every positive integer $`f`$. Fix $`b=aN\ell^m`$. For each pair $`(y,z)`$ with $`y\in Y`$, $`G_b\nsubseteq\ker y`$, and $`z\in Z`$, apply the [existence of an arithmetic Frobenius outside two open subgroups](grh_exists_frob_not_mem.md) at modulus $`b`$ to $`\ker y`$ and $`\ker z`$. Choose a prime $`q(y,z)\equiv1\pmod b`$, a place $`A`$ with $`\lvert q(y,z)\rvert_A<1`$, and an arithmetic Frobenius $`\sigma`$ there at which both $`y`$ and $`z`$ are nonzero. The set $`Q`$ of all the chosen primes is finite, by finiteness of the set of pairs. Retain the chosen place and Frobenius for each pair.

For a rational prime $`r`$, write $`P(r)`$ for $`r\equiv1\pmod{N\ell}`$, and write $`V(r,z)`$ for the condition that $`z`$ vanish on $`D_A`$ for every $`A`$ with $`\lvert r\rvert_A<1`$. If $`P(r)`$ holds and $`\lvert r\rvert_A<1`$, then cyclotomic containment of the decomposition group at a prime congruent to one gives $`D_A\subseteq G_{N\ell}\subseteq G_N`$. Since $`r`$ is coprime to $`\ell`$, we have $`\lvert\ell\rvert_A=1`$. In particular $`I_A`$ lies in the vanishing sets defining both $`C`$ and $`Y`$.

For every such $`r,A`$ there is an arithmetic Frobenius $`\sigma`$ at $`A`$ such that, for all $`z\in Z`$, $`z(\sigma)=0`$ implies $`V(r,z)`$. To see this, the finite place of $`\mathbb Q`$ associated to $`r`$ is the rational place of residue cardinality $`r`$ below every $`A`$ with $`\lvert r\rvert_A<1`$, and [there is a Frobenius](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md) at $`A`$. Every other place $`B`$ above $`r`$ is of the form $`\rho A`$, by Galois transitivity on valuation subrings above a finite place, and $`\rho\sigma\rho^{-1}`$ is a Frobenius there by conjugation of Frobenius elements. The character $`(\psi\chi_\ell^e)(\sigma)^{-1}`$ acts trivially on elements killed by $`\ell`$, by the scalar calculation above with $`k=1`$ and $`\sigma\in G_{N\ell}`$. Hence the conjugation formula for a cocycle under a fixed-point condition gives $`z(\rho\sigma\rho^{-1})=(\psi\chi_\ell^e)(\rho)^{-1}z(\sigma)=0`$ when $`z(\sigma)=0`$. The open subgroup $`\ker z`$ then contains $`I_B`$ and this Frobenius, so, since an open subgroup containing inertia and a Frobenius contains the decomposition group, $`D_B\subseteq\ker z`$. This proves the implication. For each $`r`$ satisfying $`P(r)`$, choose one such Frobenius $`\sigma_r`$ at a place above $`r`$.

For finite $`T`$ let $`J(T)`$ mean that every $`r\in T`$ satisfies $`P(r)`$ and that every $`y\in Y_T`$ with $`\ell y=0`$ belongs to $`Y`$. We claim that if $`J(T)`$ and $`|T|\le m`$, then there exists $`z\in Z`$ such that $`V(r,z)`$ holds for every $`r\in T`$, and for every $`q`$ satisfying $`P(q)`$ and $`\neg V(q,z)`$ one has $`q\notin T`$ and $`J(T\cup\{q\})`$.

To prove the claim, put all the $`\sigma_r`$ for $`r\in T`$ in an $`m`$-tuple, padding with the identity if needed. The supposition gives a nonzero $`x\in C`$ vanishing on the tuple. The quotient $`O/\ell^\nu O`$ is killed by $`\ell^\nu`$, so there is a least $`k\ge1`$ with $`\ell^k x=0`$. Then $`z=\ell^{k-1}x`$ belongs to $`Z`$ and vanishes at each $`\sigma_r`$, giving $`V(r,z)`$ for every $`r\in T`$. Now let $`P(q)`$ and $`\neg V(q,z)`$ hold. Then $`q\notin T`$. Take $`y\in Y_{T\cup\{q\}}`$ with $`\ell y=0`$. To prove $`y\in Y_T`$, take $`\tau\in I^{(T)}_{N,\ell}`$ and a witnessing place $`A`$. If $`\lvert q\rvert_A\ge1`$, this place also witnesses membership in $`I^{(T\cup\{q\})}_{N,\ell}`$, so $`y(\tau)=0`$. If $`\lvert q\rvert_A<1`$, take the Frobenius $`\sigma`$ just constructed at $`A`$. Since $`\neg V(q,z)`$, the implication proved above gives $`z(\sigma)\ne0`$, and $`2(a^e-1)z(\sigma)\ne0`$ because the scalar is a unit. Apply the [reciprocity law modulo](grh_gap_reciprocity_mod_ell.md) $`\ell`$ with $`x=z`$, $`\kappa=y`$, and exceptional set $`T\cup\{q\}`$. Its coefficient module $`R_m`$ is finite and its required unit $`\varphi(N\ell)`$ is a unit in $`O`$. For its auxiliary local condition, consider any $`B`$ with $`\lvert q\rvert_B=1`$. If $`B`$ is above none of the primes in $`T`$, then it is above none in $`T\cup\{q\}`$. If $`B`$ is above a prime $`r\in T`$, then $`V(r,z)`$ gives vanishing on $`D_B`$. The reciprocity law therefore gives $`y(\tau)=0`$ also in this case. Thus $`y\in Y_T`$, and $`J(T)`$ gives $`y\in Y`$. This proves the claim.

Since $`J(\varnothing)`$ holds, apply the claim to $`\varnothing`$ and denote its witness by $`z_0`$. Apply the existence of an arithmetic Frobenius outside an open subgroup to $`\ker z_0`$ at modulus $`N\ell^m\prod_{q\in Q}q`$. It gives a prime $`p\equiv1\pmod{N\ell^m\prod_{q\in Q}q}`$ and an arithmetic Frobenius at a place $`B`$ above $`p`$ where $`z_0`$ is nonzero. Thus $`\neg V(p,z_0)`$. Since $`m\ge1`$, we have $`P(p)`$, so the claim gives $`J(\{p\})`$.

Apply the [existence of Kolyvagin cocycles](grh_exists_kolyvagin_cocycles.md) with exponent of the quotient $`m`$, auxiliary integer $`a`$, element $`\delta`$, prime set $`Q`$, and place $`B`$ over $`p`$. The required congruences are the defining congruences of $`Q`$ and $`p`$. It gives a family $`\kappa_S:G\to R_m`$ such that for every $`S\subseteq Q`$, $`\kappa_S\in Y_{\{p\}\cup S}`$ and $`\kappa_S(\delta)=0`$. For every $`q\in Q\setminus S`$ and every arithmetic Frobenius $`\sigma`$ at a place $`A`$ above $`q`$, it gives a $`\tau\in I_A`$ satisfying $`\kappa_{S\cup\{q\}}(\tau)=\kappa_S(\sigma)`$. The same result gives an implication from vanishing of $`\kappa_\varnothing`$ on $`I_B`$ to annihilation of the Stickelberger sum used below.

By descending induction on $`i`$ from $`m`$ to $`0`$, we prove that $`\ell^i\kappa_S\in Y`$ whenever $`S\subseteq Q`$, $`|S|\le i`$, and $`J(\{p\}\cup S)`$. For $`i=m`$ the function is zero because $`\ell^mR_m=0`$. For the step from $`i+1`$ to $`i`$, take such an $`S`$ and put $`T=\{p\}\cup S`$. We have $`|T|\le i+1\le m`$, so let $`w\in Z`$ be the witness furnished by the claim for $`T`$. Set $`y'=\ell^{i+1}\kappa_S`$, which lies in $`Y`$ by induction. If $`y'\ne0`$, then $`y'(\delta)=0`$ and $`((\psi\chi_\ell^{e+1})(\delta)-1)y'\ne0`$, since the scalar is a unit. Thus noncontainment in the zero subgroup gives $`G_b\nsubseteq\ker y'`$. Use the prime $`q=q(y',w)\in Q`$ and the corresponding place $`A`$ and Frobenius $`\sigma`$ chosen above. We have $`P(q)`$ since $`N\ell\mid b`$, and $`\neg V(q,w)`$ since $`w(\sigma)\ne0`$. The claim gives $`q\notin T`$ and $`J(T\cup\{q\})`$. The induction hypothesis for $`S\cup\{q\}`$ now gives $`\ell^{i+1}\kappa_{S\cup\{q\}}\in Y`$. The local relation of the family gives $`\tau\in I_A`$ with $`\kappa_{S\cup\{q\}}(\tau)=\kappa_S(\sigma)`$. Because $`P(q)`$, $`I_A`$ is in the vanishing set defining $`Y`$. It follows that

```math
0=\ell^{i+1}\kappa_{S\cup\{q\}}(\tau)=y'(\sigma),
```

contrary to the Frobenius choice. Hence $`\ell^{i+1}\kappa_S=0`$. Since $`\ell^i\kappa_S\in Y_T`$ and is killed by $`\ell`$, $`J(T)`$ gives $`\ell^i\kappa_S\in Y`$, finishing the induction.

At $`i=0`$ and $`S=\varnothing`$, we get $`\kappa_\varnothing\in Y`$. Since $`P(p)`$, it vanishes on $`I_B`$. Put $`d=N\ell^m`$, and let $`\bar F\in R_m`$ be the image of the sum

```math
F=\sum_{u\in(\mathbb Z/d\mathbb Z)^\times}\Bigl(\big\lfloor a\{k_u/d\}\big\rfloor-\big\lfloor a\{-k_u/d\}\big\rfloor\Bigr)\,k_u^e\psi(k_u),
```

where $`k_u`$ is the representative of $`u`$ in $`\{0,\ldots,d-1\}`$, $`k_u/d`$ is taken as a class in $`\mathbb Q/\mathbb Z`$, and $`\{t\}`$ is the representative of $`t\in\mathbb Q/\mathbb Z`$ in $`[0,1)`$, so the bracketed factor is the [difference of floors](../definitions/grh_floor_diff.md). The annihilation implication of the existence of Kolyvagin cocycles gives $`(a^{e+1}-1)\bar F=0`$. The scalar is a unit, so $`\bar F=0`$. The [divisibility of the floor-difference sum modulo a prime power](grh_sum_floor_diff_dvd.md), applied with the given Stickelberger bound, oddness, $`e\ne0`$, exponent $`m`$, and $`a\equiv1\pmod N`$ coprime to $`\ell`$, says that $`\bar F`$ divides the image of $`(a^{e+1}-1)X`$ in $`R_m`$. Thus $`(a^{e+1}-1)X`$ has zero image, and by the same unit property, $`X\in\ell^mO`$.

Write $`X=\ell^{m-1}X_0`$, where $`X_0\in\mathbb N`$ is coprime to $`\ell`$. Cancelling the nonzero factor $`\ell^{m-1}`$ in the domain $`O`$ gives $`X_0\in\ell O`$. Bézout's identity for $`X_0`$ and $`\ell`$, mapped to $`O`$, now gives $`1\in\ell O`$. Hence multiplication by $`\ell`$ is invertible on $`O/\ell^\nu O`$. Since $`\ell z_0=0`$, this forces $`z_0=0`$, contradicting $`z_0\in Z`$. Therefore a detecting tuple exists.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L387-L452)

```lean
/-- Kolyvagin–Rubin bound. Under the hypotheses of `nsmul_component_eq_zero` (these already make O
local and each O/lⁿ finite), with X ≠ 0 and l > N + e + 3, there are v_l(X) + 1 Galois elements such
that a cocycle in `component` vanishing at all of them is zero.

Known result: Stickelberger annihilation and Kolyvagin–Rubin bound for odd twisted components. -/
lemma exists_detecting_points_component (hX : X ≠ 0) (hl : N + e + 3 < l) : ∃ γ :
    Fin (X.factorization l + 1) → _, ∀ x ∈ component l e ψ ν, (∀ i, x (γ i) = 0) → x = 0 := by
  obtain ⟨⟨b, ha⟩, o, _, _, op⟩ := exists_isPrimitiveRoot (ZMod l) (l - 1),
    N.coprime_of_lt_prime out
    (by lia) L.1, N.totient_le, pos (φ N),
    (@valuation_comap_intQpBar_lt_one · · (IsAlgClosed.lift (R := ℚ)).1)
  by_contra! C; obtain ⟨a, E, t⟩ := chineseRemainder o b.val 1
  cases by simpa [← natCast_eq_natCast_iff] using E
  set m := _ + 1; let Z := {x ∈ component l e ψ ν | x ≠ 0 ∧ l • x = 0}
  have R := ((isUnit_iff_coprime ..).1 (ha.isUnit (by omega))).symm
  obtain ⟨⟨γ, -, g⟩, M, _, ⟨⟨u₂, u₃⟩, u₄⟩, u⟩ := exists_inertia_cycPowDirichlet_eq (ψ :=
    ψ) R t (op l L) e.succ, mul_dvd_mul_left N (dvd_pow_self l (ne m)),
    (⟨by grind⟩ : NeZero a), by simpa [map_ofNat] using
    (IsUnit.of_map PadicInt.toZMod ((2 : ℕ) * φ (N * l) * (a ^ e - 1) * (a ^ e.succ - 1) : ℤ_[l])
    (by simp (disch := omega) [-cast_ofNat, natCast_eq_zero_iff, not_dvd_of_pos_of_lt,
    totient_mul o.symm, totient_prime L.1, ha.pow_ne_one_of_pos_of_lt])).map (algebraMap _ O)
  let Y (T := ∅) :=
    vanishingCocycles (cycPowDirichlet l e.succ ψ) (QuotSpan (l ^ m : O)) (inertiaOff N l T)
  cases (⟨Set.Finite.sep (finite_vanishingCocycles
    (cycPowDirichlet_smul_eq_self ·.2 (nsmul_quot_eq_zero ..) |>.2) (by grind)) _,
    finite_vanishingCocycles (cycPowDirichlet_smul_eq_self ·.2 (nsmul_quot_eq_zero ..) |>.1)
    fun _ ↦ by simp [inertiaOff, inertiaAbove]; grind
    [placesDividing, IsPlaceOver.valuation_natCast_eq_one_iff]⟩ : Finite Z ∧ Finite Y)
  have s (x : Z) :=
    not_cycloGalGroup_le_zeroSubgroup x.2.1 cmConj (by simp [x.2.1.2.2]) (by norm_num [*, x.2.2])
  choose q K G using fun w : {y : Y | ¬cycloGalGroup (a * (N * l ^ m)) ≤ zeroSubgroup y.2} × Z ↦
    exists_frob_notMem _ ⟨_, w.1.2⟩ ⟨_, s w.2 _⟩
  let v r (x : Z) := ∀ A, A (r : Ω) < 1 → ∀ g ∈ decompGroup _ A, x.1 g = 0
  let P (r : Primes) := r ≡ 1 [MOD N * l]
  have I {r A i} (k : P r) d (j : i ∈ inertiaGroup _ A) : _ ∧ _ ∧ _ := ⟨decompGroup_le_cycloGalGroup
    d k.of_mul_right j.1, k.of_mul_left.coprime_of_modEq_one.valuation_eq_one d, j⟩
  have W {r A} (k : P r) d : ∃ σ, IsFrob A r σ ∧ ∀ x, x.1 σ = 0 → v r x :=
    (exists_rat_place_of_prime r.2).rec fun _ ⟨⟨e, _⟩, _, w⟩ ↦ ((w A d).exists_isFrob _).imp fun σ
    f ↦ ⟨e ▸ f, fun ⟨x, X, _, h⟩ z B b ↦ have a := w B b; ((w A d).exists_smul _ a).rec fun ρ o ↦
      a.decompGroup_le (o ▸ f.conj ρ) (zeroSubgroup X).2 (X.2.2 · <| .inr <| I k b · |>.imp_right
      (.inl ⟨_, a.valuation_natCast_eq_one_iff.1 ·.1, _, a, ‹_›⟩)) ((cocycle_conj_eq_smul
    X.2.1 (cycPowDirichlet_smul_eq_self (decompGroup_le_cycloGalGroup d k f.1)
      (congrFun h _)).2).trans (by simpa))⟩
  choose! σ _ V using fun r k ↦ @W r _ k (op r ⟨r.2⟩)
  let J T := (∀ r ∈ T, P r) ∧ ∀ y ∈ Y T, l • y = 0 → y ∈ Y
  have ex T (j : J T) (h : #T ≤ m) : ∃ z, ∀ q, P q → ¬v q z → q ∉ T ∧ J (insert q T) := .imp (fun z
    (hz : ∀ r ∈ T, _) q k n ↦ ⟨(hz q).mt n, by grind, fun y Z o ↦ j.2 y (.imp_right (.imp_right
    fun u τ ⟨A, i, H⟩ ↦ _root_.by_cases (W k · |>.rec fun σ f ↦ reciprocity_mod_ell R t ‹_› f.1
    z.2.1 u₃ k z.2.2.2 Z (congrFun o) i.2.2 (by grind) (n ∘ f.2 _ ∘ by simp [*])) (u τ ⟨A, i, by
    simpa [·, -not_lt]⟩)) Z) o⟩) ((C (σ T.toList[·]!)).rec fun x ⟨X, e, n⟩ ↦
    (@exists_not_and_succ_of_not_zero_of_exists (l ^ · • x = 0) (by simpa) ⟨ν, by ext; simp⟩).rec
    fun k _ ↦ ⟨⟨_, nsmul_mem X _, by rwa [← mul_nsmul]⟩, fun r i ↦ V r (j.1 r i) _ (by simp [
    by simpa [i] using e ⟨_, (List.idxOf_lt_length_iff.2 (mem_toList.2 i)).trans_le (by simpa)⟩])⟩)
  obtain ⟨⟨z, hz⟩, Q, b⟩ := ex ∅ (by tauto) bot_le, (Set.finite_range q).exists_finset
  have := of_pos (Q.prod_pos fun q _ ↦ q.2.pos)
  obtain ⟨p, hp, B, τ, D, f, h0, -⟩ := exists_frob_notMem (N * l ^ m * Q.prod (↑)) ⟨_, s z _⟩
  choose κ E Z U F using exists_kolyvagin_cocycles (ψ := ψ) e a γ (b · |>.1 · |>.rec fun w e ↦
    e ▸ K w) hp D
  have j := (hz p (hp.of_dvd (M.mul_right _)) (h0 <| · B D _ f.1)).2
  have H := u.smul_eq_zero.1 (g ▸ E fun τ i ↦ by simpa using ((@decreasingInduction m
    (fun i _ ↦ ∀ S ⊆ Q, #S ≤ i → J (insert p S) → l ^ i • κ S ∈ Y) (fun i _ H S T c j ↦ (ex _ j
    (by grw [card_insert_le]; omega)).rec fun w h ↦ j.2 _ (nsmul_mem (Z S T) _) (by_contra fun o ↦
    (G ⟨⟨⟨_, H S T c.step j⟩, not_cycloGalGroup_le_zeroSubgroup _ γ (by simp [*]) (by simpa [*,
    pow_succ', mul_smul] using o) _⟩, w⟩).rec fun A ⟨σ, d, f, y, x⟩ ↦ (h _ ((K _).of_dvd (M.mul_left
    _)) (x <| · A d σ f.1)).rec fun n j ↦ (F S T _ (by simp [b]) (n ∘ mem_insert_of_mem) A σ f
    d).rec fun τ ⟨i, e⟩ ↦ y (congr(l ^ _ • $e).symm.trans ((H _ (by simp [*, insert_subset]) (by grw
    [card_insert_le, c]) (by rwa [insert_comm])).2.2 τ ⟨A, I (j.1 _ (by simp)) d i, nofun⟩))))
    (by simp [Pi.smul_def, ← Pi.zero_def]) 0 bot_le ∅ nofun le_rfl j).2.2 τ ⟨B, I (j.1 _ (by simp))
    D i, nofun⟩)) ▸ sum_floorDiff_dvd (X.ordProj_mul_ordCompl_eq_self l ▸ h) hc he _ t R
  simp [↓zero_dvd_iff, ↓eq_zero_iff_dvd, ↓u.dvd_mul_left, m, pow_add, ne, mul_dvd_mul_iff_left] at H
  simpa [↓← cast_smul_eq_nsmul O, (X.coprime_ordCompl L.1 hX).cast.isUnit_of_dvd H] using z.2.2
```
