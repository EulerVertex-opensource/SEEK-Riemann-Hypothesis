---
type: lemma
title: "Cocycle splitting and indicator matching at a unitary congruence level"
status: draft
source:
  kind: note
depends_on: [grh_unitary_hilbert90_at_level, grh_exists_twisted_root]
uses_definitions: [grh_is_profinite_ring, grh_is_tame_at_level, grh_cocycles_split, grh_is_matching_pair, grh_u_cut_at, grh_twisted_norm, grh_u_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isMatchingPair_congruence_level"
  module: "Lib.GaloisRep.BaseChange.OrbitClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/OrbitClassSum.lean"
  lines: "58-109"
  statement_hash: "4fbf3f2d5013"
  proof_hash: "40b6a047b7e4"
---

## Statement

Let $`O`$ and $`R`$ be commutative rings, with $`R`$ an $`O`$-algebra, and let $`\iota\colon O\to R`$ be the structure map. Equip $`O`$ with an involution. Let $`\tau\colon O\to O`$ be a ring endomorphism, $`p\in\mathbb N`$, and $`m,c,u\in O`$. Assume that $`O`$ is [profinite](../definitions/grh_is_profinite_ring.md), meaning that every sequence $`(x_j)_{j\in\mathbb N}`$ in $`O`$ has a unique $`\ell\in O`$ such that, for every nonzero $`d\in\mathbb N`$, the image of $`d`$ in $`O`$ divides $`x_j-\ell`$ eventually along a fixed hyperfilter (free ultrafilter) on $`\mathbb N`$. Assume that $`\tau`$ is [tame of order](../definitions/grh_is_tame_at_level.md) $`p`$ at both levels $`0`$ and $`m`$, that $`\tau(c)=c`$, that $`c-\bar c`$ is a unit, that $`\bar m=m`$, and that $`\tau`$ commutes with the involution. Here tameness at level $`b\in O`$ means $`\tau(b)=b`$, there is $`x\in O`$ with $`b\mid(\sum_{i=0}^{p-1}\tau^i(x)-1)`$, $`\tau^p=\mathrm{id}`$, $`p>0`$, and, for every $`0< i< p`$ and every prime ideal $`\mathfrak p\subseteq O`$, the condition $`\tau^i(x)-x\in\mathfrak p`$ for all $`x\in O`$ implies $`b\in\mathfrak p`$.

Let $`n`$ be a finite index set. Equip $`R`$ with an involution compatible with the $`O`$-scalar action, and assume that $`O`$ is integrally closed in $`R`$, so that $`\iota`$ is injective and every element of $`R`$ integral over $`O`$ is in its image. Write $`U_R=\{g\in\mathrm{GL}_n(R):g^*g=I\}`$, where $`*`$ is conjugate transpose. Let $`\sigma\colon R\to R`$ be a ring endomorphism commuting with the involution, and write $`\sigma_U`$ for its entrywise action on $`U_R`$. Take $`v\in R`$, $`M\in O`$, subgroups $`L\le U_R`$ and $`D\le R^\times`$, a set $`A`$, and a map $`j\colon A\to U_R`$. Assume $`uM=m`$ and $`\sigma_U(k)\in L`$ for every $`k\in L`$. Suppose in addition that

- $`\iota(\tau(x))=\sigma(\iota(x))`$ for every $`x\in O`$.
- $`\iota(m)v=\iota(u)`$ and $`\iota(u)v=v`$.
- For every $`g\in U_R`$, membership $`g\in L`$ is equivalent to the existence of $`Y\in\mathrm{Mat}_n(O)`$ whose entrywise image is $`v(g-I)`$.
- For every $`y,z\in O`$ with $`(1+\iota(My))(1+\iota(Mz))=1`$, the unit with value $`1+\iota(My)`$ and inverse $`1+\iota(Mz)`$ belongs to $`D`$.

Put $`e=\iota(u)`$, let $`\varphi=\mathbf 1_L\colon U_R\to\mathbb C`$, and let $`f=\varphi\circ j`$. Write $`N(g)=\mathrm{N}_{\sigma_U,p}(g)=g\,\sigma_U(g)\cdots\sigma_U^{p-1}(g)`$ for the [twisted norm](../definitions/grh_twisted_norm.md), with factors in the indicated order, and let $`\chi`$ denote the characteristic polynomial. Then both of the following hold.

1. For every $`s\in L`$ with $`N(s)=1`$, there is $`t\in L`$ such that $`(1-e)t=(1-e)I`$ and $`e\,t^{-1}s\sigma_U(t)=eI`$ as matrix identities.
2. For every $`k\in L`$ and $`\delta\in U_R`$, one has $`\varphi(k^{-1}\delta\sigma_U(k))=\varphi(\delta)`$. Moreover, for every $`P\in\chi(j(\mathrm{supp} f)\cup N(\mathrm{supp}\varphi))`$ such that $`P^\sigma=P`$, there exists $`Z\in R[X]`$ satisfying all of the following conditions. Here support means the nonzero locus and $`P^\sigma`$ applies $`\sigma`$ to each coefficient.
   - $`(1-e)Z=(1-e)\cdot1`$.
   - For every $`\gamma\in U_R`$ with $`\chi(\gamma)=P`$, and every $`d\in\mathbb N`$ and $`d\times d`$ matrix $`B`$ over $`R`$ indexed by $`\{0,\ldots,d-1\}`$ with $`P(B)=0`$, the determinant $`\det Z(B)`$ is the value in $`R`$ of a unit in $`D`$. For every such $`\gamma`$, one also has

     $`\displaystyle (I+e(\gamma-I))\,N_{\mathrm{pol}}(Z)(\gamma)^*=N_{\mathrm{pol}}(Z)(\gamma),`$

     where $`N_{\mathrm{pol}}(Z)=Z Z^\sigma\cdots Z^{\sigma^{p-1}}`$ is the twisted norm of $`Z`$ for the coefficientwise action of $`\sigma`$, before evaluation.
   - For every $`\gamma,a\in U_R`$ with $`\chi(\gamma)=P`$ and $`a((eZ)(\gamma))^*=(eZ)(\gamma)`$, one has $`f(g)=\varphi(a)`$ for every $`g\in A`$ satisfying $`j(g)=\gamma`$ and $`N(a)=\gamma`$. For every $`\delta\in U_R`$ with $`N(\delta)=\gamma`$ and $`\varphi(\delta)\ne0`$, one has $`a^{-1}\delta\in L`$.

## Proof

Put $`\lambda=\iota(m)`$ and use $`\iota`$ also for entrywise matrix maps. Scalar compatibility gives $`\iota(\bar x)=\overline{\iota(x)}`$ by applying it to the scalar action on $`1_R`$. The identities $`\lambda v=e`$, $`ev=v`$, and $`\lambda=e\iota(M)`$ give $`e^2=e`$ and $`e\lambda=\lambda`$. Both $`\sigma`$ and the involution fix $`\lambda`$, by tameness at $`m`$, equivariance, and $`\bar m=m`$. For either of these maps $`\rho`$, the identities $`\rho(e)=\lambda\rho(v)`$ and $`\lambda\rho(e)=\lambda`$ give $`e\rho(e)=\rho(e)`$ and $`e\rho(e)=e`$. Thus $`\rho(e)=e`$, and $`\rho(v)=e\rho(v)=v\lambda\rho(v)=v`$. In particular $`e`$ and $`v`$ are self-adjoint and $`\sigma`$-fixed.

For $`g\in U_R`$, put $`C(g)=C_e(g)=I+e(g-I)`$. The identity $`e^2=e`$ shows that $`C`$ is multiplicative and sends $`I`$ to $`I`$. Self-adjointness of $`e`$ gives $`C(g)^*=C(g^*)`$, so $`C`$ maps $`U_R`$ into itself. This is the [cutoff endomorphism of the unitary group](../definitions/grh_u_cut_at.md) at $`e`$, and it commutes with $`\sigma_U`$. For $`g\in L`$, choose $`Y_g`$ with $`\iota(Y_g)=v(g-I)`$. Then

```math
\iota(I+mY_g)=I+\lambda v(g-I)=C(g).
```

Put $`H=I+mY_g\in\mathrm{Mat}_n(O)`$. Because $`\iota`$ is a ring homomorphism commuting with the involutions, entrywise application of $`\iota`$ preserves multiplication, the identity, and conjugate transpose. In particular, it preserves invertible matrices and the unitary relation $`X^*X=I`$, so it induces a group homomorphism $`E=\iota_*\colon U_O\to U_R`$. Since $`C(g)\in U_R`$ is invertible with $`C(g)^*C(g)=I`$, its inverse is $`C(g)^*`$, giving also $`C(g)C(g)^*=I`$. Hence $`\iota(H^*H)=C(g)^*C(g)=I=\iota(I)`$ and $`\iota(HH^*)=C(g)C(g)^*=I=\iota(I)`$. Entrywise injectivity of $`\iota`$ then yields $`H^*H=I`$ and $`HH^*=I`$ over $`O`$. Thus $`H`$ is invertible with inverse $`H^*`$ and [defines an element](../definitions/grh_u_of.md) of $`U_O`$ with underlying matrix $`I+mY_g`$ (for the invertible identity Gram matrix $`I`$). Because $`\iota(H)=C(g)`$ and elements of $`U_R`$ are determined by their underlying matrices, this element maps to $`C(g)`$ under $`E`$. Finally, $`E`$ is injective by entrywise injectivity of $`\iota`$, and it intertwines the entrywise actions of $`\tau`$ and $`\sigma`$ by $`\iota(\tau(x))=\sigma(\iota(x))`$.

Take $`s\in L`$ with $`N(s)=1`$ and write $`S=I+mY_s\in U_O`$. Since monoid homomorphisms intertwine twisted norms, $`E`$ sends the $`\tau`$-twisted norm of $`S`$ to $`N(C(s))=C(N(s))=1`$. Hence $`S`$ has twisted norm $`1`$. Applying [Hilbert 90 for the unitary group at level](grh_unitary_hilbert90_at_level.md) $`m`$ gives $`T\in U_O`$ and $`W\in\mathrm{Mat}_n(O)`$ with $`S\tau_U(T)=T`$ and $`T=I+mW`$, where $`\tau_U`$ acts entrywise. Put $`t=E(T)`$. Then $`v(t-I)=e\iota(W)=\iota(uW)`$, so $`t\in L`$. Also $`(1-e)(t-I)=0`$. The Hilbert 90 identity gives $`t^{-1}C(s)\sigma_U(t)=1`$. Multiplying the matrix identity by $`e`$ and using $`eC(s)=es`$ proves the required identity $`e\,t^{-1}s\sigma_U(t)=eI`$.

Since $`k`$ and $`\sigma_U(k)`$ lie in $`L`$ whenever $`k\in L`$, the subgroup axioms give $`k^{-1}\delta\sigma_U(k)\in L`$ if and only if $`\delta\in L`$. This proves the indicator invariance. The same stability and the ordered product defining $`N`$ give $`N(L)\subseteq L`$, by subgroup closure under the twisted norm.

Now fix a polynomial $`P`$ in the stated image with $`P^\sigma=P`$. There is $`g_0\in L`$ with $`\chi(g_0)=P`$. Indeed, an element of $`j(\mathrm{supp} f)`$ lies in $`L`$ by the definition of $`f`$, and an element of $`N(\mathrm{supp}\varphi)`$ lies in $`L`$ by $`N(L)\subseteq L`$. Put $`Y=Y_{g_0}`$ and $`Q=\chi(Y)\in O[X]`$. Characteristic polynomials commute with entrywise base change, so $`\iota(Q)=\chi(v(g_0-I))`$. If $`h=|n|`$, then for $`0\le i\le h`$ the coefficient of $`X^i`$ in this polynomial is $`v^{h-i}`$ times the coefficient of $`X^i`$ in $`P(X+1)`$. The shift follows from the characteristic determinant, and the scaling is the formula for characteristic polynomial coefficients under scalar multiplication. All higher coefficients vanish. Since $`v`$ and $`P`$ are $`\sigma`$-fixed, $`\iota(Q)`$ is $`\sigma`$-fixed. Equivariance and injectivity of $`\iota`$ give $`Q^\tau=Q`$.

For any $`g\in U_R`$, writing $`B_g=v(g-I)`$ gives $`I+\lambda B_g=C(g)`$. Using $`g^*=g^{-1}`$ and $`\bar v=v`$, we get

```math
B_g^* C(g)=v(g^{-1}-I)C(g)=v(g^{-1}-I)g=-B_g,
```

where the middle equality uses $`ve=v`$. At $`g_0`$ this identity descends through $`\iota`$ to $`Y^*(I+mY)=-Y`$, and $`I+mY`$ is a unit by the lift to $`U_O`$. Thus the existence of [a universal twisted root at the roots of a characteristic polynomial](grh_exists_twisted_root.md) applies with exponent $`k=1`$, using $`Q=\chi(Y)`$, $`Q^\tau=Q`$, and $`\tau(m)=m`$.

To transfer the polynomial identities from that theorem, define the ring homomorphism $`\Psi\colon O[X]\to R[X]`$ by $`\Psi(r)=\iota(r)\circ(v(X-1))`$, where $`\iota(r)`$ maps coefficients. It intertwines coefficientwise $`\tau`$ and $`\sigma`$ since $`v`$ is fixed. For each $`r\in O[X]`$, set $`Q_r=\chi(r(Y))`$. Since polynomial evaluation at a matrix commutes with a change of coefficients, $`\Psi(r)(g_0)=\iota(r(Y))`$. Applying the characteristic polynomial divisibility under polynomial evaluation at $`g_0`$ and $`\Psi(r)`$ and using characteristic-polynomial base change gives

```math
P\mid \iota(Q_r)\circ\Psi(r).
```

Consequently, if $`B`$ is a square matrix over $`R`$ with $`P(B)=0`$, then $`\iota(Q_r)(\Psi(r)(B))=0`$ by evaluating the divisibility relation at $`B`$. For $`r=X`$ this says that $`Q`$ vanishes at $`B_0=v(B-I)`$ under the $`O`$-algebra evaluation. This applies to any of the square matrix algebras in the statement, including the one indexed by $`n`$, with involution given by conjugate transpose.

Let $`y,z,z'\in O[X]`$ be the polynomials furnished by that [universal twisted root](grh_exists_twisted_root.md) and put $`Z=\Psi(1+mz)`$ and $`Z'=\Psi(1+mz')`$. For every $`B`$ as above, the inverse identity from that theorem, evaluated at $`B_0`$, gives $`Z'(B)Z(B)=I`$. Its norm identity, using tameness at $`m`$ and compatibility of $`\Psi`$ with twisted norms, gives

```math
N_{\mathrm{pol}}(Z)(B)=T_B,\qquad T_B=(1+my)(B_0),
```

where the right side uses $`O`$-algebra evaluation. The theorem's last implication for $`k=1`$ says that $`B_0^*(I+\lambda B_0)=-B_0`$ implies $`(I+\lambda B_0)T_B^*=T_B`$. For $`B=\gamma\in U_R`$ with $`\chi(\gamma)=P`$, Cayley–Hamilton gives $`P(\gamma)=0`$ and the identity for $`B_\gamma`$ above supplies the premise. This proves the required root-quotient identity for $`N_{\mathrm{pol}}(Z)`$. Also $`Z=1+\lambda\Psi(z)`$ and $`(1-e)\lambda=0`$, which gives $`(1-e)Z=(1-e)\cdot1`$.

For the determinant condition, let $`B`$ be indexed by $`\{0,\ldots,d-1\}`$ with $`P(B)=0`$. For each $`r\in O[X]`$, set $`S_r=\Psi(r)(B)`$. The annihilation $`\iota(Q_r)(S_r)=0`$ and the same divisibility under polynomial evaluation at $`S_r`$ and $`\iota(Q_r)`$ give

```math
\chi(S_r)\mid\chi(0)\circ\iota(Q_r)=\iota(Q_r)^d.
```

The coefficients of the monic factor $`\chi(S_r)`$ are therefore integral over $`O`$. To see the integrality directly, one can split the monic factor over a ring obtained by successively adjoining roots of monic polynomials to $`R`$. Each adjoining step is injective by division by a monic polynomial. The roots of the factor satisfy the image of the monic polynomial $`Q_r^d`$ over $`O`$, so their elementary symmetric polynomials are integral over $`O`$. The coefficients of the factor are those symmetric polynomials up to sign, and the resulting monic relations descend by injectivity. Integral closedness now puts every coefficient of $`\chi(S_r)`$ in $`\iota(O)`$.

Writing $`c_i=[X^i]\chi(S_r)`$, the characteristic determinant gives $`\det(I+\lambda S_r)=\sum_{j=0}^d(-\lambda)^j c_{d-j}`$. Its term for $`j=0`$ is $`1`$. Choose $`b_j\in O`$ with $`\iota(b_j)=c_{d-j}`$ for $`1\le j\le d`$. Then, for $`w_r=\sum_{j=1}^d(-1)^j m^{j-1}b_j`$,

```math
\det(I+\lambda S_r)=1+\iota(mw_r)=1+\iota(Mu w_r).
```

Apply this to $`r=z`$ and $`r=z'`$. The resulting determinants are $`\det Z(B)`$ and $`\det Z'(B)`$. Their product is $`1`$ by taking determinants in $`Z'(B)Z(B)=I`$. The assumption on $`D`$, applied to the ordered pair $`(u w_z,u w_{z'})`$, puts the unit with value $`\det Z(B)`$ in $`D`$. The determinant calculation includes $`d=0`$, when the sum for $`w_r`$ is empty.

Finally, suppose $`\gamma,a\in U_R`$ satisfy $`\chi(\gamma)=P`$ and $`a((eZ)(\gamma))^*=(eZ)(\gamma)`$. Put $`W=Z(\gamma)`$ and $`W'=Z'(\gamma)`$. Then $`e aW^*=eW`$ and $`W^*(W')^*=I`$, so $`e a=eW(W')^*`$. Multiplying by $`v`$, we obtain

```math
 v(a-I)=v\bigl(W(W')^*-I\bigr).
```

If $`\gamma\in L`$, choose $`Y_\gamma`$ with $`\iota(Y_\gamma)=v(\gamma-I)`$. Write $`U=\iota(z(Y_\gamma))`$ and $`U'=\iota(z'(Y_\gamma))`$. Then $`W=I+\lambda U`$ and $`W'=I+\lambda U'`$. Expanding first as $`W(W')^*-I=(W-I)+W((W')^*-I)`$ and using $`\bar\lambda=\lambda`$ gives

```math
 v(a-I)=e\bigl(U+W(U')^*\bigr)
 =\iota\bigl(u\,[z(Y_\gamma)+(I+m z(Y_\gamma))z'(Y_\gamma)^*]\bigr).
```

Thus $`\gamma\in L`$ implies $`a\in L`$ under the root relation. If $`j(g)=\gamma=N(a)`$, the reverse implication follows from $`N(L)\subseteq L`$. The two indicators therefore agree, giving $`f(g)=\varphi(a)`$. If $`N(\delta)=\gamma`$ and $`\varphi(\delta)\ne0`$, then $`\delta\in L`$ and hence $`\gamma\in L`$. The same root relation gives $`a\in L`$, and subgroup closure gives $`a^{-1}\delta\in L`$. These are the remaining matching conditions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/OrbitClassSum.lean#L58-L109)

```lean
/-- Unit pairs: O profinite, integrally closed in R; τ commutes with bar, is tame at 0 and at m
= m̄ = uM, fixes c with c − c̄ a unit; σ extends τ; in R, mv = u, uv = v. If L = {g unitary
: v(g − 1) has entries in O} is σ-stable and D contains every d with d, d⁻¹ ∈ 1 + MO, then
`CocyclesSplit` holds for L and (1_L∘j, 1_L) satisfies `IsMatchingPair`. -/
lemma isMatchingPair_congruence_level {O R n : Type} [CommRing O] [CommRing R] [Algebra O R]
  [StarRing O] {τ p m c} u (hO : IsProfiniteRing O) (he : IsTameAtLevel τ p 0) (hc : τ c = c) (uc :
  IsUnit (c - star c)) (sM : star m = m) (t : IsTameAtLevel τ p m) (hτ : ∀ x, τ (star x) = star (τ
  x)) [Fintype n] [StarRing R] (_ : StarModule O R) (ic : IsIntegrallyClosedIn O R) {σ} hσ {v M L D
  A j} (em : u * M = m) (hφ : ∀ k ∈ L, mapEnd (n := n) (σ := σ) hσ k ∈ L) : let ι := algebraMap O R
  (∀ x, ι (τ x) = σ (ι x)) → ι m * v = ι u → ι u * v = v → (∀ g, g ∈ L ↔ ∃ Y, map Y ι = v • (g.1.1 -
    1)) → (∀ y z h, .mkOfMulEqOne (1 + ι (M * y)) (1 + ι (M * z)) h ∈ D) → CocyclesSplit p (ι u) L
    (mapEnd hσ) ∧ IsMatchingPair (A := A) hσ p (ι u) D j L (indicator L 1 ∘ j) (indicator L 1) := by
  intro ι hιτ hv hv' hL hD
  obtain ⟨hι : ∀ x, ι _ = _, inj : (⇑ι).Injective, ic⟩ := algebraMap_star_comm, ic
  choose iu su sv using show ι u * ι u = ι u ∧ star (ι u) = ι u ∧ star v = v ∧
    ι u * ι m = ι m ∧ σ v = v ∧ σ (ι u) = ι u by grind [IsTameAtLevel, star_mul]
  choose Y hY using (hL · |>.1)
  choose S hS eS using fun s hs ↦ mem_range_map hι inj isUnit_one (by simp) (M := 1 + m • Y _ hs)
    (g := cutAt iu su s) (by simp [*]; module)
  use fun s hs hN ↦ ?_, by simp +contextual [mul_mem_cancel_left, mul_mem_cancel_right,
    hφ], fun | _, ⟨g, h, rfl⟩, _ => ?_
  · set e := map (n := n) ι hι _
    choose t W ht hW using unitary_hilbert90_at_level hO he hc uc hτ _ sM t (hS s hs)
      (map_injective inj congr($(show e _ = e 1 by rw [map_twistedNorm (σ := mapEnd hσ), eS,
      ← map_twistedNorm, hN] <;> simp [Units.ext_iff, *, e, U.map])))
    refine ⟨e t, (hL _).2 ⟨u • W, ?_⟩, ?_, by simpa [e, U.map, *, -hW, add_mul, mul_assoc, smul_sub]
      using (congr(ι u • (e (t⁻¹ * $ht)).1.1))⟩ <;> simp [e, U.map, *, mul_comm v]
  have hg : g ∈ L := by simp at h; clear * - hφ h; grind [twistedNorm_mem]
  let q := (compRingHom (v • (X - 1))).comp (mapRingHom ι)
  have F {B} [Ring B] [Algebra R B] (A : B) r := by simpa [q, ← hY g hg,
    ← map_aeval_matrix, charpoly_map] using aeval_dvd A (charpoly_dvd_charpoly_aeval_comp (Y :=
    g.1.1) (q r))
  choose y z z' H using exists_twisted_root hO he hc uc hτ sM t.1 rfl (ext fun i ↦ inj (by
    simp [*]; simp [← coeff_map, ← charpoly_map, *, charpoly_smul_coeff, Polynomial.map_add,
      by simpa using g.1.1.charpoly_sub_scalar 1])) .refl (map_injective inj (by simp [*,
    conjTranspose_map _ hι, Matrix.map_neg, ← inv_val_eq_conjTranspose, ← mul_assoc, smul_sub])) ⟨_,
    hS g hg⟩
  use q (1 + m • z), ⟨by simp [*, q, Polynomial.map_add], fun γ e ↦ ⟨fun _ A h ↦ ?_, ?_⟩⟩, fun γ
    a e d ↦ ?_ <;> choose _ c b using H (by simpa [ι, ← e, aeval_self_charpoly] using F γ.1.1 X)
  · choose w d using fun r ↦ ((mem_lifts _).1 ((reverse _).lifts_iff_coeff_lifts.2 fun i ↦ ic.1 (by
      simpa [reverse] using isIntegral_coeff_of_dvd _ _ ((charpoly_monic _).pow _) (charpoly_monic
      _) (by simpa using
        (zero_dvd_iff.1 (h ▸ F A (-r)) ▸ charpoly_dvd_charpoly_aeval_comp _ :)) _))).elim fun Q e
      ↦ ((Dvd.intro_left u (by simpa)).trans (Q.sub_dvd_eval_sub m 0)).imp fun y h ↦ by simpa [←
      eval_map_apply, e, eval_det, sub_eq_iff_eq_add', ι, ← smul_eq_mul_diagonal] using congr(ι $h)
    exact ⟨_, hD _ _ (mul_eq_one_symm (by simpa [-mul_add, d] using congr($(((H (by simpa
      [ι, h] using (F A X) :)).2.1 t).1).det))), by simp [q, ι, *]⟩
  · erw [← map_twistedNorm q.1 (τ := map τ) (by simp [q, *]; congr!; aesop)]
    convert b (by simp [← inv_val_eq_conjTranspose]; match_scalars <;> clear * - hv hv' sv <;>
      grind) <;> simp [← hv, q, mul_smul, -smul_smul, ι, c t]
  have k h := (hL a).2 ⟨(fun b ↦ u • (b z + b (1 + m • z) * (b z')ᴴ)) (aeval (Y γ h)), by
    simp [sM, conjTranspose_map _ hι, map_aeval_matrix, ι, smul_sub, ← hv, hY, add_assoc, mul_smul,
    -smul_smul, smul_comm
      v, by simpa [*, ι, -algebraMap_smul, mul_comm v, ← map_mul, q, mul_assoc, -mul_add, -map_add,
      ← conjTranspose_mul] using congr(v • $d * (aeval γ.1.1 (q (1 + m • z')))ᴴ)]⟩
  simp; clear * - hφ k; grind [twistedNorm_mem, mul_mem, inv_mem]
```
