---
type: lemma
title: "A universal twisted root at the roots of a characteristic polynomial"
status: draft
source:
  kind: note
depends_on: [grh_of_map, grh_of_skew, grh_gap_exists_norm, grh_gap_hilbert90_unit]
uses_definitions: [grh_is_tame_at_level, grh_twisted_norm, grh_u_of, grh_is_profinite_ring]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_twisted_root"
  module: "Lib.GaloisRep.Hilbert90.UnitaryHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/UnitaryHilbert90.lean"
  lines: "28-74"
  statement_hash: "6c7a915c3ac5"
  proof_hash: "be47abcef0fe"
---

## Statement

For a commutative ring $`R`$, a ring endomorphism $`\sigma`$, a natural number $`p`$, and $`a\in R`$, recall that $`\sigma`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`a`$ if $`\sigma(a)=a`$, $`p>0`$, $`\sigma^p=\mathrm{id}_R`$, and there exists $`e\in R`$ such that $`\sum_{i=0}^{p-1}\sigma^i(e)\equiv 1\pmod{aR}`$. In addition, for every natural number $`i`$ with $`0< i< p`$ and every prime ideal $`P\subset R`$, if $`\sigma^i(b)-b\in P`$ for every $`b\in R`$, then $`a\in P`$.

Let $`O`$ be a commutative ring with an involution $`*`$, and suppose $`O`$ is profinite in the following sense. Every sequence $`(b_j)_{j\in\mathbb N}`$ in $`O`$ has a unique $`L\in O`$ such that, for each nonzero $`M\in\mathbb N`$, $`b_j-L\in MO`$ for all $`j`$ eventually along the fixed hyperfilter (free ultrafilter) on $`\mathbb N`$; that is, $`O`$ is [profinite](../definitions/grh_is_profinite_ring.md). Let $`\tau:O\to O`$ be a ring endomorphism, let $`p\in\mathbb N`$, and assume $`\tau`$ is tame of order $`p`$ at level $`0`$. Suppose $`c,m\in O`$ satisfy $`\tau(c)=c`$, $`c-c^*\in O^\times`$, $`m^*=m`$, and $`\tau(m)=m`$. Assume that $`\tau(b^*)=\tau(b)^*`$ for every $`b\in O`$.

Let $`I`$ be a finite index set, $`Y\in\mathrm{Mat}_{I\times I}(O)`$, and let $`Q\in O[X]`$ be the characteristic polynomial of $`Y`$. Write $`P^\sigma`$ for the polynomial obtained by applying $`\sigma`$ to each coefficient of $`P`$, and suppose $`Q^\tau=Q`$. Let $`k\in\mathbb N`$ satisfy $`k\le 1`$. Assume $`1+mY`$ is a unit and that, with $`Y^\dagger`$ denoting conjugate transpose,
```math
Y^\dagger(1+mY)^k=(-1)^kY.
```
There exist $`y,z,z'\in O[X]`$ with the following property. For every possibly noncommutative $`O`$-algebra $`A`$ with an involution satisfying $`(a\cdot b)^*=a^*\cdot b^*`$ for $`a\in O`$ and $`b\in A`$, and every $`B\in A`$ with $`Q(B)=0`$, one has $`y^\tau(B)=y(B)`$. Polynomial evaluation uses the central image of $`O`$ in $`A`$.

Set $`T=(1+mX^{1-k}y)(B)`$. If $`\tau`$ is tame of order $`p`$ at level $`m`$, then
```math
\bigl((1+mz')(1+mz)\bigr)(B)=1,
\qquad
\left(\prod_{i=0}^{p-1}(1+mz)^{\tau^i}\right)(B)=T.
```
The product is taken in $`O[X]`$ in increasing order of $`i`$. Independently, if $`B^*(1+mB)^k=(-1)^kB`$, then
```math
T^{1-k}(1+mB)T^*=T^k.
```

## Proof

Put $`S=O[X]/(Q)`$, write $`\pi:O[X]\to S`$ for the quotient map, and set $`x=\pi(X)`$. For $`b\in O`$, write $`b_S`$ for the image of the constant polynomial $`b`$. Put $`u=1+m_Sx`$. Let $`n=|I|`$ and write $`Q(X)=\sum_{i=0}^n c_iX^i`$. Expanding the homogeneous determinant $`\det(U\mathbf{1}-VY)`$ gives $`\sum_{i=0}^n c_iU^iV^{n-i}`$, since setting $`V=1`$ gives $`Q(U)`$. At $`(U,V)=(1,-m)`$ this yields $`\delta:=\det(1+mY)=\sum_{i=0}^n c_i(-m)^{n-i}`$. In $`O[X]/(1+mX)`$ we have $`(-m)X=1`$, so $`(-m)^nX^i=(-m)^{n-i}`$ for $`0\le i\le n`$. Hence $`(-m)^nQ\equiv\delta\pmod{1+mX}`$. Since $`1+mY`$ is invertible, $`\delta`$ is a unit in $`O`$. With $`d=\delta^{-1}(-m)^n`$ we have $`1-dQ\in(1+mX)`$, so there is a polynomial $`w\in O[X]`$ such that
```math
dQ+w(1+mX)=1.
```
In particular, $`v=\pi(w)`$ is the inverse of $`u`$. Define $`q=X(-w)^k`$. In any $`O`$-algebra, if $`Q(B)=0`$, evaluating the Bézout identity gives $`(1+mB)w(B)=1`$. Hence for any $`C`$ satisfying $`C(1+mB)^k=(-1)^kB`$, right multiplication by $`w(B)^k`$ gives $`C=q(B)`$. Here $`k=0`$ gives $`C=B`$, and $`k=1`$ gives $`C=-Bw(B)`$.

Coefficientwise application of $`\tau`$ descends to an endomorphism $`\theta`$ of $`S`$ because $`Q^\tau=Q`$. Thus $`\theta(\pi(P))=\pi(P^\tau)`$ and $`\theta(x)=x`$. Write $`P^*`$ for coefficientwise application of the involution on $`O`$. To see that $`P\mapsto \pi(P^*\circ q)`$ also descends to $`S`$, first apply the Cayley–Hamilton theorem to obtain $`Q(Y)=0`$. The preceding evaluation argument with $`C=Y^\dagger`$ yields $`q(Y)=Y^\dagger`$. The characteristic polynomial is invariant under transpose and commutes with coefficient maps, so the characteristic polynomial of $`q(Y)`$ is $`Q^*`$. Writing $`q(Z)=\sum_{j=0}^d a_j Z^j\in O[Z]`$, in the matrix ring $`\mathrm{Mat}_{I\times I}(O[X])`$ (where $`X\mathbf{1}`$ commutes with $`Y`$) each difference $`X^j\mathbf{1}-Y^j`$ ($`j\ge 1`$) factors as $`(X\mathbf{1}-Y)\sum_{r=0}^{j-1}X^r Y^{j-1-r}`$, so taking the $`O`$-linear combination with coefficients $`a_j`$ yields a matrix $`H(X,Y)\in\mathrm{Mat}_{I\times I}(O[X])`$ such that $`q(X)\mathbf{1}-q(Y)=(X\mathbf{1}-Y)\,H(X,Y)`$. Taking determinants in $`O[X]`$ gives $`\det(q(X)\mathbf{1}-q(Y))=\det(X\mathbf{1}-Y)\,\det H(X,Y)=Q(X)\,\det H(X,Y)`$. Applying the $`O`$-algebra homomorphism $`O[Z]\to O[X]`$, $`Z\mapsto q(X)`$ (which commutes with determinants) to $`Q^*(Z)=\det(Z\mathbf{1}-q(Y))`$ identifies the left-hand side with $`Q^*(q(X))`$, whence $`Q\mid Q^*\circ q`$ in $`O[X]`$. Therefore the ring map $`P\mapsto\pi(P^*\circ q)`$ kills $`(Q)`$ and induces an endomorphism $`\rho`$ of $`S`$. It sends $`b_S`$ to $`(b^*)_S`$ and $`x`$ to $`\pi(q)`$.

Since $`\theta`$ fixes $`m_S`$ and $`x`$, it fixes $`u`$ and its inverse $`v`$. It follows that $`\theta`$ fixes $`\rho(x)=x(-v)^k`$. On the images of constants, $`\theta`$ and $`\rho`$ commute because $`\tau`$ commutes with the involution of $`O`$. The constants and $`x`$ generate $`S`$, so $`\theta\rho=\rho\theta`$. Also, $`\rho^2`$ fixes the constants. If $`k=0`$, then $`\rho(x)=x`$. If $`k=1`$, then $`\rho(x)=-xv`$, and self-adjointness of $`m`$ gives
```math
\rho(u)=1-m_Sxv=(u-m_Sx)v=v.
```
Consequently $`\rho(v)=u`$ and $`\rho^2(x)=-\rho(x)\rho(v)=xvu=x`$. Thus $`\rho^2=\mathrm{id}_S`$ in both cases.

Let $`F=\{s\in S:\theta(s)=s\}`$ and let $`r`$ be the restriction of $`\rho`$ to $`F`$. Commutation ensures that the restriction is well defined, and $`r^2=\mathrm{id}_F`$. The monicity of $`Q`$ gives the finite power basis of $`S`$ over $`O`$. In particular, the coefficient coordinates in this basis give an additive equivalence between $`S`$ and a finite product $`O^n`$ of copies of $`O`$. Such a finite product is profinite: each coordinate sequence has a unique hyperfilter limit in $`O`$, and for each nonzero $`M\in\mathbb N`$ divisibility by $`M`$ in $`O^n`$ holds coordinatewise, so taking the finite intersection of the coordinatewise eventual congruence sets in the hyperfilter yields a limit in $`O^n`$, while uniqueness follows coordinatewise. Since multiplication by $`M\in\mathbb N`$ is $`M`$-fold addition, the additive equivalence preserves divisibility by $`M`$, so transporting sequences and limits along it shows that $`S`$ is profinite. For every $`i\in\mathbb N`$, iteration gives $`\theta^i(\pi(P))=\pi(P^{\tau^i})`$. In particular $`\theta^p=\mathrm{id}_S`$, and $`b\mapsto b_S`$ intertwines $`\tau`$ and $`\theta`$. By [preservation of tameness under an intertwining homomorphism](grh_of_map.md), tameness of $`\tau`$ of order $`p`$ at any level $`a\in O`$ transfers to tameness of $`\theta`$ of order $`p`$ at level $`a_S`$. Applying this at level $`0`$ shows that $`\theta`$ is tame of order $`p`$ at level $`0_S=0`$, so $`p>0`$ and there exists $`e\in S`$ with $`\sum_{i=0}^{p-1}\theta^i(e)=1`$. Define $`\Phi\colon S\to S`$ by
```math
\Phi(s)=\sum_{i=0}^{p-1}\theta^i(es).
```
Since $`\theta^p=\mathrm{id}_S`$, applying $`\theta`$ sends $`\theta^{p-1}(es)`$ to $`es=\theta^0(es)`$ and shifts the remaining summands, so $`\theta(\Phi(s))=\Phi(s)`$ and therefore $`\Phi(s)\in F`$. Moreover, $`\Phi`$ is additive, and for every $`f\in F`$ and $`s\in S`$ we have $`\theta^i(f)=f`$ for all $`i`$, so $`\Phi(fs)=f\Phi(s)`$ and $`\Phi(f)=\bigl(\sum_{i=0}^{p-1}\theta^i(e)\bigr)f=f`$. Thus $`\Phi`$ is an $`F`$-linear retraction of $`S`$ onto $`F`$, and in particular $`\Phi(MS)\subseteq MF`$ for every $`M\in\mathbb N`$. Now let $`(s_j)_{j\in\mathbb N}`$ be any sequence in $`F`$. Viewed in the profinite ring $`S`$, it has a unique $`S`$-limit $`L\in S`$, meaning that for every nonzero $`M\in\mathbb N`$ we have $`s_j-L\in MS`$ eventually along the hyperfilter. Applying $`\Phi`$ gives $`s_j-\Phi(L)=\Phi(s_j-L)\in MF`$ eventually along the same hyperfilter, so $`\Phi(L)\in F`$ is an $`F`$-limit of $`(s_j)`$. Conversely, any $`F`$-limit $`L'\in F`$ of $`(s_j)`$ is also an $`S`$-limit because $`MF\subseteq MS`$, so uniqueness in $`S`$ gives $`L'=L`$ and hence $`L'=\Phi(L')=\Phi(L)`$. Therefore $`F`$ is profinite.

Both $`m_S`$ and $`x`$ belong to $`F`$. Define $`N_j=m_Sx^{1-j}`$ for $`j=0,1`$, so $`u=1+N_0`$. The inverse $`v`$ belongs to $`F`$ because $`\theta`$ fixes it, hence $`u`$ is a unit of $`F`$. The element $`c_S`$ belongs to $`F`$, and $`c_S-r(c_S)`$ is the image of the unit $`c-c^*`$. This image is a unit of $`S`$ fixed by $`\theta`$, so its inverse is also fixed and the image is a unit in $`F`$. Finally, $`r(N_k)=N_k`$. For $`k=0`$, $`\rho`$ fixes both $`m_S`$ and $`x`$. For $`k=1`$, $`N_1=m_S`$, which $`\rho`$ fixes. By [tameness from a unit skew difference](grh_of_skew.md), $`r`$ is tame of order $`2`$ at level $`N_k`$.

We construct a unit $`g\in F^\times`$ such that
```math
N_k\mid g-1\quad\text{in }F,
\qquad g^{1-k}u\,r(g)=g^k.
```
If $`k=0`$, then $`r(u)=u`$ and $`u-1=N_0`$. Apply [the existence of norms for a tame endomorphism](grh_gap_exists_norm.md) to $`r`$ at level $`N_0`$ with target $`u`$. It gives a unit $`h`$ such that $`h^{-1}-1`$ is divisible by $`N_0`$ and $`h\,r(h)=u`$. Taking $`g=h^{-1}`$ gives $`gu\,r(g)=1`$. If $`k=1`$, then $`u-1=N_1x`$ and $`u\,r(u)=uv=1`$. Apply [Hilbert's Theorem 90 for units under a tame endomorphism](grh_gap_hilbert90_unit.md) to $`r`$ at level $`N_1`$ with input $`u`$. It gives a unit $`g`$ with $`N_1\mid g-1`$ and $`u\,r(g)=g`$. These are the required conditions in each case.

Write $`g-1=N_ka`$ for some $`a\in F`$ and choose $`y\in O[X]`$ with $`\pi(y)=a`$. Since $`a\in F`$, we have $`\pi(y^\tau)=\pi(y)`$, and the expression for $`g-1`$ gives
```math
g=\pi(1+mX^{1-k}y).
```
If $`\tau`$ is tame of order $`p`$ at level $`m`$, then $`\theta`$ is tame of order $`p`$ at level $`m_S`$. The image of $`g`$ in $`S`$ is a unit fixed by $`\theta`$, and the displayed formula shows $`m_S\mid g-1`$ in $`S`$. Applying the same existence of norms in $`S`$ gives a unit $`b\in S^\times`$ such that $`m_S`$ divides both $`b-1`$ and $`b^{-1}-1`$, and
```math
\prod_{i=0}^{p-1}\theta^i(b)=g.
```
Lift the two quotients by $`m_S`$ to polynomials $`z,z'\in O[X]`$, respectively. Then $`\pi(1+mz)=b`$ and $`\pi(1+mz')=b^{-1}`$. If the level-$`m`$ tameness hypothesis fails, take $`z=z'=0`$. The polynomials $`y,z,z'`$ have now been chosen before any choice of $`A`$ or $`B`$.

For any $`A,B`$ as in the conclusion, evaluation at $`B`$ induces an $`O`$-algebra map $`f:S\to A`$ because polynomial evaluation is multiplicative and kills $`Q`$. Applying $`f`$ to $`\pi(y^\tau)=\pi(y)`$ yields $`y^\tau(B)=y(B)`$, and $`f(g)=T`$. Under the level-$`m`$ tameness hypothesis, applying $`f`$ to $`b^{-1}b=1`$ gives the asserted inverse identity. Since $`\theta^i(b)=\pi((1+mz)^{\tau^i})`$, applying $`f`$ to the norm identity gives the asserted product identity. The ascending product of these coefficientwise transforms is the polynomial [twisted norm](../definitions/grh_twisted_norm.md), by the product formula for the twisted norm of a polynomial.

Finally, suppose $`B^*(1+mB)^k=(-1)^kB`$. The evaluation argument gives $`q(B)=B^*`$. For every $`P\in O[X]`$, the quotient formula for $`\rho`$ and polynomial substitution give
```math
f(\rho(\pi(P)))=P^*(q(B))=P^*(B^*)=P(B)^*.
```
The last equality is the formula for the conjugate of a polynomial evaluated in an algebra. The involution reverses multiplication, but the coefficients act centrally and the powers of a single element commute. Since $`r`$ is the restriction of $`\rho`$, it follows that $`f(r(g))=T^*`$. Applying $`f`$ to $`g^{1-k}u\,r(g)=g^k`$ gives $`T^{1-k}(1+mB)T^*=T^k`$, with the factors in the stated order.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/UnitaryHilbert90.lean#L28-L74)

```lean
/-- Let O be profinite, τ^p = 1 commute with star, e have τ-trace 1, c be τ-fixed with c − c* a
unit, m be fixed by τ and star, 1 + mY invertible, Yᴴ(1 + mY)^k = (−1)^k Y (k = 0 or 1), and
Q = charpoly Y τ-fixed. There are polynomials y, z such that at each root B of Q: y^τ(B) =
y(B); T = 1 + mB^{1−k}y(B) satisfies (1 + mB)T*T^{1−k} = T^k if B obeys the relation of Y;
for tame τ, (1 + mz)(B) is invertible and T = ∏_{i<p} (1 + mz)^{τ^i}(B). -/
lemma exists_twisted_root (sM : star m = m) (t : τ m = m) {Q} (hQ : Y.charpoly = Q) (h : Q.map τ =
  Q) {k} (hk : k ≤ 1) (hr : Yᴴ * (1 + m • Y) ^ k = (-1) ^ k * Y) (hY : IsUnit (1 + m • Y)) :
  ∃ y z z', ∀ ⦃A : Type max u_1 u_2⦄ [Ring A] [StarRing A] [Algebra O A] [StarModule O A] ⦃B : A⦄,
  Q.aeval B = 0 → (y.map τ).aeval B = aeval B y ∧ let T := (1 + m • (X ^ (1 - k) * y)).aeval B
  (IsTameAtLevel τ p m → aeval B ((1 + m • z') * (1 + m • z)) = 1 ∧
    aeval B (twistedNorm (.map τ) p (1 + m • z)) = T)
    ∧ (star B * (1 + m • B) ^ k = (-1) ^ k * B → T ^ (1 - k) * (1 + m • B) * star T = T ^ k) := by
  choose a w hw using hQ ▸ isUnit_aeval_iff_isCoprime (z := 1 + m • X).1 (by simpa)
  have K {A} [Ring A] [Algebra O A] {B C : A} (h : Q.aeval B = 0) (e : C * (1 + m • B) ^ k =
      (-1) ^ k * B) : (X * (-w) ^ k).aeval B = C := have := congr(C * aeval B $hw)
    by clear * - hk h e this; cases hk <;> simp_all [← mul_assoc, mul_comm w]
  have L g s h : ∃ θ : _ →+* _, ∀ q, θ (mk Q q) = mk Q ((q.map g).comp s) :=
    ⟨quotientMap _ (s.compRingHom.comp (mapRingHom g)) (by simpa [mem_span_singleton]), by tauto⟩
  obtain ⟨⟨θ, h₁⟩, ρ, hρ⟩ := L τ X (by simp [*]), L _ _ (by simpa [hQ] using (Yᵀ.charpoly_map
    (starRingEnd O) ▸ K (hQ ▸ Y.aeval_self_charpoly) hr ▸ charpoly_dvd_charpoly_aeval_comp _ :))
  obtain ⟨θC, θX, hw⟩ := h₁ ∘' C, h₁ X, congr(mk Q $hw)
  simp [smul_eq_C_mul] at θC θX hw h₁
  obtain ⟨E, D⟩ : Commute θ ρ ∧ ρ ^ 2 = 1 := have := congr((ρ $hw, θ $hw))
    by clear * - hk h₁ hρ hw t sM hτ this
       cases hk <;> constructor <;> ext <;> simp_all [↓map_mul] <;> grind
  have hθ i : ∀ q, θ^[i] (mk Q q) = mk Q (q.map (τ ^ i)) := by
    induction i <;> simp [*, Polynomial.map_map, pow_succ, RingHom.mul_def, RingHom.one_def]
  let F := θ.eqLocus 1
  set r := ρ.restrict F F (congr($E ·).trans ∘ congrArg _) with R
  let N j : F := ⟨_, t ▸ θC m⟩ * ⟨_, θX⟩ ^ (1 - j)
  have T m (t : IsTameAtLevel τ p m) := t.of_map (of Q) (θC · |>.symm) (by ext <;> simp [*, t.2])
  have h := hO.of_addEquiv_pi (powerBasisAux' (hQ ▸ Y.charpoly_monic)).equivFun.toAddEquiv
  have t₁ := @IsTameAtLevel.of_skew F _ r (N k) ⟨_, hc ▸ θC c⟩ (RingHom.ext (congr(⟨$D ·, _⟩)))
    (.of_map F.subtype _ (by simp [*, IsUnit.map, ← map_sub])) (by interval_cases k <;> simp [N, *])
  have H := h.eqLocus (by simpa using T 0 he)
  have u := IsUnit.of_map F.subtype (1 + N 0) (.of_mul_eq_one_right _ (by simpa [N]))
  obtain ⟨g, ⟨⟨⟨y⟩, hy⟩, d⟩, e⟩ : ∃ g : Fˣ, N k ∣ g - 1 ∧ g ^ (1 - k) * (1 + N 0) * r g = g ^ k :=
    by
    interval_cases k
    · choose _ _ c e using t₁.exists_norm (.inr H) u (by simp [N, *]) (by simp)
      exact ⟨_, c, by simp [← e, ← map_mul]⟩
    simpa using t₁.hilbert90_unit (.inr H) u (by simp [N]) (by simp [N, *]; grind)
  have d : g = mk Q (1 + m • (X ^ (1 - k) * y)) := by simpa [N, smul_eq_C_mul] using! d
  choose! z b c b' c' e' using fun t ↦ by simpa [dvd_def, mk_surjective.exists, ← map_mul, C_mul',
    ← exists_and_right] using ((T m t).exists_norm (.inr h) (g.isUnit.map F.subtype) g.1.2
    (by simp [d, ← C_mul']))
  use y, b, b', fun A _ _ _ _ B hB ↦
    let f : AdjoinRoot Q →ₐ[O] A := Quotient.liftₐ _ (aeval B) (by simp [mem_span_singleton', *])
    have hf q : f (mk Q q) = q.aeval B := rfl
    ⟨congr(f $((h₁ y).symm.trans hy)), fun t ↦ by simp [← hf, ← d ▸ e', twistedNorm_map_eq_prod, *,
      c t ▸ c' t ▸
      z.inv_mul], fun _ ↦ by simpa [*, N, aeval_comp, ↓K hB ‹_›, ↓star_aeval] using congr(f $e)⟩
```
