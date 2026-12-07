---
type: lemma
title: "Existence of an exponent of prescribed unit type and a sorted Iwahori eigenvector"
status: draft
source:
  kind: note
depends_on: [grh_exists_iwahori_hecke_hom_injective, grh_exists_is_exponent, grh_exists_eigenvector_of_functional, grh_exists_iwasawa_bruhat, grh_gap_apply_monomial_translate, grh_gap_exists_sorted]
uses_definitions: [lib_pro_p_iwahori_gln, grh_is_exponent, grh_torus_char_2, grh_is_iwahori_eigen, grh_iwahori_hecke_hom, grh_compact_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_sorted_of_type"
  module: "Lib.LocalGL.Iwahori.SortedExponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/SortedExponents.lean"
  lines: "108-144"
  statement_hash: "0e1e87973198"
  proof_hash: "f2d7873674f0"
---

## Statement

Let $`F`$ be a field with a multiplicative valuation $`v`$ taking values in the ordered multiplicative copy of $`\mathbb Z`$ with zero adjoined. Write $`\exp(k)`$ for the value corresponding to $`k\in\mathbb Z`$. Assume that the valuation ring $`\mathcal O=\{a\in F:v(a)\le 1\}`$ is compact, and fix $`\varpi\in F^\times`$ with $`v(\varpi)=\exp(-1)`$.

Let $`N\in\mathbb N`$, put $`J=\{0,\ldots,N-1\}`$ with its usual order, and let $`\rho`$ be a smooth complex representation of $`G=\mathrm{GL}_J(F)`$ on $`V`$. Put $`T=(F^\times)^J`$. For $`t\in T`$, write $`\mathrm{diag}(t)`$ for its diagonal matrix and $`m_i(\varepsilon)`$ for the tuple with $`\varepsilon`$ in coordinate $`i`$ and $`1`$ elsewhere. For a permutation $`\sigma`$ of $`J`$, let the permutation matrix $`P_\sigma`$ send the $`i`$th standard basis vector to the $`\sigma(i)`$th. Let $`I(1)\subseteq\mathrm{GL}_J(\mathcal O)`$ be the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) of matrices whose reduction modulo the maximal ideal is upper triangular with diagonal entries $`1`$. Write $`A=e_{I(1)}`$ for the [mean operator](../definitions/grh_compact_mean.md) over $`I(1)`$, which sends $`z`$ to the normalized average of $`(a,b)\mapsto\rho(a^{-1}b)z`$ over $`I(1)\times I(1)`$, and let $`T^+`$ be the dominant torus,

```math
T^+=\{t\in T:\ i\le j\Longrightarrow v(t_i)\le v(t_j)\}.
```

Fix $`x`$ in the space $`V^{I(1)}`$ of $`I(1)`$-fixed vectors and a function $`\tau:T\to\mathbb C`$. Assume that $`\rho(\mathrm{diag}(t))x=\tau(t)x`$ for every $`t\in T`$ with $`\mathrm{diag}(t)\in\mathrm{GL}_J(\mathcal O)`$. Assume also that for every permutation $`\pi`$ of $`J`$, if $`\tau(m_i(\varepsilon))=\tau(m_{\pi(i)}(\varepsilon))`$ for every $`i\in J`$ and every $`\varepsilon\in F^\times`$ with $`v(\varepsilon)=1`$, then there exists $`c\in\mathbb C`$ such that $`\rho(P_\pi)x=cx`$. Suppose that $`B:V\times V\to\mathbb C`$ is a $`\rho`$-invariant inner product: it is conjugate-linear in its first argument and linear in its second, that $`B(z,z)`$ is positive real for every $`z\ne 0`$, and that $`B(\rho(g)z,\rho(g)w)=B(z,w)`$ for all $`g\in G`$ and $`z,w\in V`$. Put $`V_x=\mathrm{span}_{\mathbb C}\{\rho(g)x:g\in G\}`$ and assume that $`V_x\cap V^{I(1)}`$ is finite-dimensional and $`x\ne 0`$.

For a family of multiplicative characters $`\theta_i:F^\times\to\mathbb C^\times`$, write $`\chi_\theta`$ for the [associated character of the torus](../definitions/grh_torus_char_2.md),

```math
\chi_\theta(t)=\prod_{i\in J}\theta_i(t_i)|t_i|_F^{N-1-i},\qquad |a|_F=q^{\log v(a)}\quad(a\in F^\times),
```

where $`q`$ is the residue field cardinality and $`\log`$ is inverse to $`\exp`$ on nonzero values. The product for $`N=0`$ is $`1`$. Then there exists such a family $`\theta`$ with the following properties:

- There exists a complex-linear functional $`\ell:V\to\mathbb C`$ with $`\ell(x)\ne 0`$ that is an [exponent](../definitions/grh_is_exponent.md) for $`\chi_\theta`$, that is, $`\ell(\rho(\mathrm{diag}(t))Az)=\chi_\theta(t)\ell(z)`$ for every $`t\in T^+`$ and every $`z\in V`$.
- For every $`i\in J`$ and every $`\varepsilon\in F^\times`$ with $`v(\varepsilon)=1`$, one has $`\theta_i(\varepsilon)=\tau(m_i(\varepsilon))`$ as complex numbers.
- There exists a permutation $`\sigma`$ of $`J`$ such that $`i\le j`$ implies $`|\theta_{\sigma(i)}(\varpi)|\ge |\theta_{\sigma(j)}(\varpi)|`$, where these are complex absolute values. For this $`\sigma`$ there exists an [Iwahori eigenvector](../definitions/grh_is_iwahori_eigen.md) $`y\in V_x\cap V^{I(1)}`$ with $`y\ne 0`$ such that $`A\rho(\mathrm{diag}(t))y=\chi_{\theta\circ\sigma}(t)y`$ for every $`t\in T^+`$, where $`(\theta\circ\sigma)_i=\theta_{\sigma(i)}`$.

## Proof

Let $`W=V_x\cap V^{I(1)}`$ and, for $`t\in T^+`$, let $`U_t`$ be $`A\rho(\mathrm{diag}(t))`$ restricted to $`V^{I(1)}`$. Since the compact mean takes values in the fixed vectors and fixes every invariant vector, $`A`$ takes values in $`V^{I(1)}`$ and acts there as the identity. Since compact averaging of a translate preserves the cyclic span, for every $`g\in G`$ and $`z\in V_x`$, the vector $`A\rho(g)z`$ belongs to $`V_x`$, so it belongs to $`W`$. In particular, all $`U_t`$ preserve $`W`$. The map $`t\mapsto U_t`$ is the [Hecke monoid homomorphism](../definitions/grh_iwahori_hecke_hom.md), so these operators commute. By the existence of [an injective strictly dominant Hecke operator](grh_exists_iwahori_hecke_hom_injective.md) on pro-$`p`$ Iwahori invariants, choose $`s\in T^+`$ such that $`i\mapsto v(s_i)`$ is strictly increasing and $`U_s`$ is injective on $`V^{I(1)}`$.

Inside $`W`$, let $`S`$ be the intersection of the eigenspaces of $`U_{m_i(\varepsilon)}`$ for the eigenvalues $`\tau(m_i(\varepsilon))`$, over all $`i`$ and all $`\varepsilon`$ with $`v(\varepsilon)=1`$. Each $`m_i(\varepsilon)`$ is dominant because all its coordinate valuations are $`1`$, and its diagonal matrix belongs to $`\mathrm{GL}_I(\mathcal O)`$. Since $`x`$ belongs to $`W`$ and $`Ax=x`$, the diagonal action hypothesis puts $`x`$ in every one of these eigenspaces. Thus $`S`$ is nonzero. It is finite-dimensional as a subspace of $`W`$ and stable under every $`U_t`$ by commutativity. Apply the existence of a common eigenvector and eigencharacter for a commutative monoid representation to obtain $`0\ne y_0\in S`$ with $`U_t y_0=\lambda(t)y_0`$ for all $`t\in T^+`$. Because $`y_0\ne 0`$ and $`U`$ is a monoid homomorphism, $`\lambda(1)=1`$ and $`\lambda(tt')=\lambda(t)\lambda(t')`$ on $`T^+`$. Injectivity of $`U_s`$ gives $`\lambda(s)\ne 0`$.

By the eventual dominance of $`s^kt`$, for each $`t\in T`$ the tuple $`s^k t`$ belongs to $`T^+`$ for all sufficiently large $`k\in\mathbb N`$. Define $`\xi(t)=\lambda(s^k t)/\lambda(s)^k`$ using any $`k`$ for which $`s^k t\in T^+`$. If $`k'`$ is another such choice, multiplicativity on $`T^+`$ gives $`\lambda(s^{k'} )\lambda(s^k t)=\lambda(s^k)\lambda(s^{k'}t)`$, so the quotient is independent of the choice. If $`k`$ works for $`t`$ and $`k'`$ works for $`t'`$, then $`k+k'`$ works for $`tt'`$, and the quotient formula gives $`\xi(tt')=\xi(t)\xi(t')`$. Taking $`k=0`$ for $`t\in T^+`$ shows that $`\xi`$ extends $`\lambda`$. Also $`\xi(t)\xi(t^{-1})=\xi(1)=1`$, so $`\xi`$ takes values in $`\mathbb C^\times`$.

Since $`\theta\mapsto\chi_\theta`$ is a bijection, there is a family $`\theta`$ with $`\xi=\chi_\theta`$. For $`v(\varepsilon)=1`$, evaluating $`\chi_\theta`$ at $`m_i(\varepsilon)`$ and using $`|\varepsilon|_F=1`$ give $`\xi(m_i(\varepsilon))=\theta_i(\varepsilon)`$. Since $`y_0`$ is a nonzero vector in $`S`$, comparing the two eigenvalue formulas for $`U_{m_i(\varepsilon)}y_0`$ gives $`\theta_i(\varepsilon)=\tau(m_i(\varepsilon))`$. The vector $`y_0`$ is a nonzero $`I(1)`$-fixed vector in $`V_x`$ with Hecke eigencharacter $`\xi`$. Hence the construction of [an exponent functional from an Iwahori Hecke eigenvector](grh_exists_is_exponent.md), using the given unitary form and the finite-dimensionality of $`W`$, gives $`w\in V_x`$ such that $`B(w,w)\ne 0`$ and $`\ell=B(w,\cdot)`$ is an exponent functional for $`\xi`$. Thus $`\ell(\rho(\mathrm{diag}(t))Az)=\xi(t)\ell(z)`$ for every $`t\in T^+`$ and $`z\in V`$.

Suppose $`\ell(x)=0`$. For any permutation $`\pi`$ of $`J`$, write $`b_\pi=\ell(\rho(P_\pi)x)`$. For $`v(\varepsilon)=1`$, set $`a=m_{\pi(i)}(\varepsilon)`$. Commuting a diagonal matrix past a permutation matrix gives $`\mathrm{diag}(a)P_\pi=P_\pi \mathrm{diag}(m_i(\varepsilon))`$. Applying $`\ell`$ to the two actions on $`x`$, and using on the left the exponent identity for diagonal matrices with unit entries and on the right the diagonal action hypothesis, yields

```math
\xi(a)b_\pi=\ell(\rho(\mathrm{diag}(a)P_\pi)x)=\tau(m_i(\varepsilon))b_\pi.
```

Here $`\xi(a)=\tau(m_{\pi(i)}(\varepsilon))`$ by the unit-type identity already proved. If $`b_\pi\ne 0`$, cancellation gives precisely the equalities of unit-type values required by the permutation hypothesis. That hypothesis gives $`\rho(P_\pi)x=cx`$, so $`b_\pi=c\ell(x)=0`$, a contradiction. Consequently $`b_\pi=0`$ for every $`\pi`$.

Fix $`g\in G`$. By the [Iwasawa–Bruhat decomposition with a pro-Iwahori factor](grh_exists_iwasawa_bruhat.md), write $`g=u \mathrm{diag}(t)P_\pi k`$ with $`u`$ upper unitriangular, $`t\in T`$, and $`k\in I(1)`$. Put $`u_n=\mathrm{diag}(s^n)u \mathrm{diag}(s^n)^{-1}`$. This matrix is upper unitriangular, and its $`(i,j)`$ entry for $`i< j`$ is $`(s_i^n/s_j^n)u_{ij}`$. By the eventual valuation bound for the entries above the diagonal, all these entries have valuation at most $`1`$ for sufficiently large $`n`$. The membership criterion in $`I(1)`$ for upper unitriangular matrices then gives $`u_n\in I(1)`$. Also $`s^n t\in T^+`$ for sufficiently large $`n`$. For such $`n`$, use $`\mathrm{diag}(s^n)g=u_n \mathrm{diag}(s^n t)P_\pi k`$, the $`I(1)`$-invariance of $`x`$, and the invariance of the exponent identity under left multiplication by elements of $`I(1)`$ to obtain

```math
\ell(\rho(\mathrm{diag}(s^n))\rho(g)x)=\ell(\rho(\mathrm{diag}(s^n t)P_\pi)x)=\xi(s^n t)b_\pi=0.
```

The second equality uses [the exponent identity for monomial translates](grh_gap_apply_monomial_translate.md) with the identity block-level function and $`K=I(1)`$. The required subgroup inclusion is the reverse implication of the description of $`I(1)`$ via the identity-level parahoric. For every pair $`a,b\in J`$ with $`\pi(b)<\pi(a)`$, dominance gives $`v((s^n t)_{\pi(b)})\le v((s^n t)_{\pi(a)})`$, which supplies the first disjunct of the lemma's valuation condition.

Each $`z\in V_x`$ is a finite linear combination of translates of $`x`$. Taking a common bound on $`n`$ for those finitely many translates shows that $`\ell(\rho(\mathrm{diag}(s^n))z)=0`$ for all sufficiently large $`n`$. In particular this holds for $`z=Aw`$, which belongs to $`V_x`$ by the preservation of the cyclic span under compact averaging with $`g=1`$. But $`s^n`$ is dominant for every $`n`$, so the exponent identity gives

```math
\ell(\rho(\mathrm{diag}(s^n))Aw)=\xi(s^n)\ell(w)=\xi(s^n)B(w,w)\ne 0.
```

This contradiction proves $`\ell(x)\ne 0`$.

Apply [the sorting of exponents by the size](grh_gap_exists_sorted.md) of $`|\theta_i(\varpi)|`$ to $`\ell`$ and the given hypotheses on $`\varpi,x,\tau`$ and the permutations. It gives a permutation $`\sigma`$ with $`i\mapsto|\theta_{\sigma(i)}(\varpi)|`$ nonincreasing and an exponent functional $`L`$ for $`\xi_\sigma=\chi_{\theta\circ\sigma}`$ such that $`L(\rho(P_{\sigma^{-1}})x)\ne 0`$. The exponent identity at $`t=1`$ gives $`L(Az)=L(z)`$ for all $`z\in V`$. Since $`A\rho(P_{\sigma^{-1}})x\in W`$, the restriction of $`L`$ to $`W`$ is nonzero. Moreover, for every $`z\in V^{I(1)}`$ and $`t\in T^+`$, the same averaging identity and $`Az=z`$ give

```math
L(U_t z)=L(\rho(\mathrm{diag}(t))z)=L(\rho(\mathrm{diag}(t))Az)=\xi_\sigma(t)L(z).
```

The operators $`U_t`$ preserve the finite-dimensional subspace $`W`$ and commute there. Apply the existence of [a common eigenvector with eigenvalues prescribed by a linear functional](grh_exists_eigenvector_of_functional.md) on $`V^{I(1)}`$ with subspace $`W`$ and functional $`L|_{V^{I(1)}}`$. It yields $`0\ne y\in W`$ with $`U_t y=\xi_\sigma(t)y`$ for every $`t\in T^+`$. This is the required Iwahori eigenvector for the same permutation $`\sigma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/SortedExponents.lean#L108-L144)

```lean
/-- Let ρ be unitary, x ≠ 0 and τ as in `IsExponent.exists_sorted`, V_x the span of the
translates of x, with finite-dimensional I₁-fixed part. Some exponent (θ, l) has l(x) ≠ 0
and θ_i = τ_i on units, and V_x holds an eigenvector for θ∘σ with |θ_{σ(i)}(ϖ)|
non-increasing. -/
lemma exists_sorted_of_type (h0 : x ≠ 0) : ∃ θ, (∃ l, IsExponent ρ (torusChar θ) l ∧ l x ≠ 0) ∧
  (∀ i ε, v ε.1 = 1 → θ i ε = τ (mulSingle i ε)) ∧ ∃ σ : Perm _, Antitone ((‖θ · ϖ |>.1‖) ∘ σ) ∧
  ∃ y ∈ cyclicSpan ρ.ρ x, IsIwahoriEigen ρ (torusChar (θ ∘ σ)) y := by
  have ⟨s, ht, I⟩ := exists_iwahoriHeckeHom_injective ρ hϖ
  have R t : (cyclicSpan _ x).submoduleOf _ ∈ (iwahoriHeckeHom ρ t).invtSubmodule := fun _ ↦
    compactMean_mem_cyclicSpan _
  have ⟨χ, y, ⟨Y, Q⟩, z, e⟩ := exists_eigencharacter (S := _ ⊓ ⨅ (i) (ε : Fˣ) (h : v ε.1 = 1),
    (iwahoriHeckeHom ρ ⟨mulSingle i ε, by simp [dominantTorus, apply_ite, h]⟩).eigenspace
    (τ (mulSingle i ε))) _ (fun t y h ↦
    ⟨R t h.1, by simp [← End.mul_apply, ← map_mul, mul_comm]; aesop⟩) (h0 congr($(@· ⟨x, hx⟩
    ⟨self_mem_cyclicSpan, by aesop (add simp [iwahoriHeckeHom, apply_ite])⟩)))
  have ⟨θ, c⟩ : ∃ θ, ∀ t, χ t = torusChar θ t :=
    ⟨torusChar.2 (AwayMap.lift ⟨s, _⟩ (dominantTorus.subtype.toLocalizationMap (Group.isUnit ·.1.1)
    (eventually_pow_mul_mem_dominantTorus ht · |>.exists.rec fun k ↦ (⟨⟨⟨_, ·⟩, _, k, rfl⟩,
    by ac_rfl⟩)) (by simp)) (by simpa [*] using I.ne z)).toHomUnits, fun t ↦ by simp; erw [lift_eq]⟩
  simp +contextual [smul_left_inj, *] at Q e
  have ⟨w, Y, z, hl⟩ := IsIwahoriEigen.exists_isExponent hB ⟨by simpa, y.2, (congr($(e · ·)))⟩ Y
  refine ⟨θ, ⟨_, hl, ?o⟩, Q, (hl.exists_sorted hϖ hx hτ hP ?o).imp fun σ ⟨⟨l, L, h⟩, H⟩ ↦ ⟨H,
    (exists_eigenvector_of_functional' _ R (by simp [← End.mul_apply, ← map_mul, mul_comm])
    (l.domRestrict _) (h <| L.apply_compactMean ▸ @· ⟨_, compactMean_mem_levelSpace _⟩
    (compactMean_mem_cyclicSpan _ self_mem_cyclicSpan)) fun m z ↦ L.apply_compactMean ▸
    compactMean_eq_self _ z.2 ▸ L m.2 _).rec fun y ⟨Y, z, G⟩ ↦
    ⟨y, Y, by simpa, y.2, (congr($(G ⟨·, ·⟩)))⟩⟩⟩
  refine fun o ↦ (coe_eq.1 (span_le (p := ((RingHom.ker
    (coeRingHom (R := ℂ) (.atTop : Filter ℕ))).restrictScalars
    _).comap (.pi fun n ↦ B w ∘ₗ ρ (diagGL (s ^ n)))).2 (Set.range_subset_iff.2 fun g ↦ coe_eq.2 ?_)
    (compactMean_mem_cyclicSpan (K :=
    proIwahori) 1 Y))).exists.rec (by simp [hl (pow_mem ht.monotone _), z])
  have ⟨u, _, ⟨t, σ, k⟩, _⟩ := exists_iwasawa_bruhat g
  filter_upwards [eventually_v_mul_pow_le_one ht u,
    eventually_pow_mul_mem_dominantTorus ht t] with n a d
  simpa [by simpa using hx ⟨_, k⟩, (by_contra fun h ↦ (hP σ fun i ε _ ↦ by simpa [*,
    hl.apply_diagGL_unit, apply_ite] using (congr(B w (ρ $(diagGL_mul_permGL (mulSingle (σ i) ε) σ)
    x)).symm)).rec (by aesop) : B w (ρ (permGL σ) x) = 0)] using (hl.apply_proIwahori (MulAut.conj
    (diagGL (s ^ n)) u) (by simp_all [mem_proIwahori_iff_of_unitriangular,
    diagGL, field]) _).trans (hl.apply_monomial_translate hϖ hx mem_proIwahori_iff_blockParahoric.2
    σ fun _ _ h ↦ .inl (d h.le))
```
