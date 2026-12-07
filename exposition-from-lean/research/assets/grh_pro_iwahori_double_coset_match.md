---
type: lemma
title: "Twisted-norm matching of pro-Iwahori double cosets"
status: draft
source:
  kind: note
depends_on: [grh_exists_twisted_conj_diag]
uses_definitions: [lib_pro_p_iwahori_gln, grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "proIwahori_doubleCoset_match"
  module: "Lib.GaloisRep.BaseChange.ParahoricColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/ParahoricColumns.lean"
  lines: "47-95"
  statement_hash: "65ddb0d2fc55"
  proof_hash: "f517ea22f5e5"
---

## Statement

Let $`F`$ be a field with a multiplicative valuation $`v_F`$ valued in the ordered multiplicative copy of $`\mathbb Z`$ with a zero adjoined. Let $`\sigma:F\to F`$ be a unital ring endomorphism satisfying $`v_F(\sigma(b))=v_F(b)`$ for every $`b\in F`$. Let $`N,p\in\mathbb N`$, and let $`F'`$ be a field with a valuation $`v_{F'}`$ of the same kind. Assume that the valuation rings $`\mathcal O_{F'}`$ and $`\mathcal O_F`$ are compact in their valuation topologies, that $`\sigma^p=\mathrm{id}_F`$, that $`p>0`$, and that $`\sigma`$ is continuous. Let $`\iota:F'\to F`$ be a unital ring homomorphism. Assume every element of $`F`$ fixed by $`\sigma`$ belongs to $`\iota(F')`$, and assume that the pullback valuation $`v_F\circ\iota`$ is equivalent to $`v_{F'}`$, that is, $`v_F(\iota(a))\le v_F(\iota(b))`$ if and only if $`v_{F'}(a)\le v_{F'}(b)`$. Assume further that for every $`b\in F'`$ with $`v_F(\iota(b)-1)<1`$ there exists $`y\in F^\times`$ such that

```math
v_F(y-1)<1\qquad\text{and}\qquad \prod_{j=0}^{p-1}\sigma^j(y)=\iota(b).
```

Write $`J=\{i\in\mathbb N\mid i< N\}`$ with its usual order. For $`K=F,F'`$, write $`G_K=\mathrm{GL}_J(K)`$, and let $`I_K(1)\subseteq G_K`$ be the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) consisting of matrices in $`\mathrm{GL}_J(\mathcal O_K)`$ whose reduction modulo $`\{b\in K:v_K(b)<1\}`$ is upper triangular with diagonal entries $`1`$. For a family $`u:J\to K^\times`$, let $`D(u)`$ be its diagonal matrix and put $`C_K(u)=I_K(1)D(u)I_K(1)`$. Write $`\iota_*`$ and $`\sigma_*`$ for the induced entrywise maps on matrices, and use $`\sigma_*`$ also for the coefficientwise map on $`F[X]`$. Define

```math
\mathcal N_G(g)=g\,\sigma_*(g)\cdots\sigma_*^{p-1}(g),\qquad
\mathcal N_{\mathrm{pol}}(f)=\prod_{j=0}^{p-1}\sigma_*^j(f),
```

where the matrix factors are ordered by increasing exponent; these are the [twisted norms](../definitions/grh_twisted_norm.md) $`\mathrm{N}_{\sigma_*,p}`$ on $`G_F`$ and on $`F[X]`$. Let $`t:J\to F^\times`$ and $`s:J\to F'^\times`$ be such that $`i\mapsto v_F(t_i)`$ and $`i\mapsto v_{F'}(s_i)`$ are strictly increasing. Assume $`\iota_*(D(s))=\mathcal N_G(D(t))`$. Let $`P\in F[X]`$ be the characteristic polynomial of some matrix in $`\iota_*(C_{F'}(s))\cup\mathcal N_G(C_F(t))`$, with the maps here applied to sets by taking their images.

Then there exists $`z\in F[X]`$ with $`P\mid\mathcal N_{\mathrm{pol}}(z)-X`$ such that for every $`\gamma,a\in G_F`$ such that $`\gamma`$ has characteristic polynomial $`P`$ and the underlying matrix of $`a`$ equal to $`z(\gamma)`$, both of the following hold.

- For every $`x\in G_{F'}`$, if $`\iota_*(x)=\gamma`$ and $`\mathcal N_G(a)=\gamma`$, then $`x\in C_{F'}(s)`$ if and only if $`a\in C_F(t)`$.
- For every $`\delta\in C_F(t)`$ with $`\mathcal N_G(\delta)=\gamma`$, one has $`a^{-1}\delta\in I_F(1)`$.

## Proof

First, for $`K=F`$ or $`F'`$ and $`d:J\to K^\times`$, the condition $`D(d)\in I_K(1)`$ is equivalent to $`v_K(d_i-1)<1`$ for every $`i`$. The congruence condition gives the forward implication. Conversely, if $`v_K(d_i-1)<1`$, the valuation inequality applied to $`d_i=1+(d_i-1)`$ gives $`v_K(d_i)\le 1`$. If $`v_K(d_i)<1`$, applying the same inequality to $`1=d_i-(d_i-1)`$ would give $`v_K(1)<1`$. Thus $`v_K(d_i)=1`$, so both $`D(d)`$ and its inverse are integral, and $`D(d)`$ reduces to the identity. We will use pro-Iwahori membership under a valuation-compatible field map in both directions to transfer pro-Iwahori membership along $`\iota_*`$. Also, $`\sigma_*`$ preserves $`I_F(1)`$ by pro-Iwahori membership under a valuation-preserving endomorphism and the valuation-preservation hypothesis.

For $`d:J\to F^\times`$, with products of families understood pointwise, put

```math
\nu(d)=\mathcal N_G(D(td)),\qquad
\rho_d(i)=\prod_{j=0}^{p-1}\sigma^j(t_i d_i).
```

By the twisted norm of an invertible diagonal matrix, $`\nu(d)`$ is the diagonal matrix with entries $`\rho_d(i)`$. Since $`\sigma_*^p=\mathrm{id}`$, the intermediate factors cancel in the product of the iterates of $`k^{-1}g\sigma_*(k)`$, leaving

```math
\mathcal N_G(k^{-1}g\sigma_*(k))=k^{-1}\mathcal N_G(g)k.
```

This is the twisted norm under twisted conjugation. The map $`\sigma_*`$ is surjective since $`\sigma_*^{p-1}`$ is an inverse. For any $`g\in C_F(t)`$, apply [twisted diagonalization in a pro-Iwahori double coset](grh_exists_twisted_conj_diag.md) using strict monotonicity for $`t`$, compactness of $`\mathcal O_F`$, and the valuation-preservation, continuity, and surjectivity hypotheses just established or assumed. The result is $`k\in I_F(1)`$ and $`d:J\to F^\times`$ with $`D(d)\in I_F(1)`$ and

```math
k^{-1}g\sigma_*(k)=D(td),\qquad k^{-1}\mathcal N_G(g)k=\nu(d).
```

There is a corresponding description for $`x\in C_{F'}(s)`$. Apply [twisted diagonalization](grh_exists_twisted_conj_diag.md) over $`F'`$ to the identity endomorphism, which is continuous, preserves the valuation, and induces the identity on $`G_{F'}`$. This gives $`k'\in I_{F'}(1)`$ and $`e:J\to F'^\times`$ with $`D(e)\in I_{F'}(1)`$ and $`(k')^{-1}xk'=D(se)`$. Write $`k=\iota_*(k')\in I_F(1)`$. The matrix $`\iota_*(D(e))`$ belongs to $`I_F(1)`$, so $`v_F(\iota(e_i)-1)<1`$ for each $`i`$. By the principal-unit norm hypothesis, choose $`d_i\in F^\times`$ with $`v_F(d_i-1)<1`$ and $`\prod_{j=0}^{p-1}\sigma^j(d_i)=\iota(e_i)`$. Then $`D(d)\in I_F(1)`$ and $`\iota_*(D(e))=\mathcal N_G(D(d))`$. The iterates of diagonal matrices commute, so the matrix norm is multiplicative on diagonal matrices. The equation relating $`D(s)`$ and $`D(t)`$ therefore gives

```math
k^{-1}\iota_*(x)k=\iota_*(D(s))\iota_*(D(e))=\nu(d).
```

By the hypothesis on $`P`$, one of these two descriptions gives a family $`d_0`$ with $`D(d_0)\in I_F(1)`$ such that $`\nu(d_0)`$ has characteristic polynomial $`P`$. Here we use invariance of the characteristic polynomial under conjugation, which follows by conjugating $`XI-g`$ over $`F[X]`$ and taking determinants. Set $`\lambda_i=\rho_{d_0}(i)`$. For any $`d`$ with $`D(d)\in I_F(1)`$, valuation preservation under each iterate of $`\sigma`$ and $`v_F(d_i)=1`$ give

```math
v_F(\rho_d(i))=v_F(t_i)^p.
```

Consequently, if $`\rho_d(i)=\lambda_\ell`$, then $`v_F(t_i)^p=v_F(t_\ell)^p`$. Raising to the positive power $`p`$ is injective on the nonzero value group since it corresponds to multiplication by $`p`$ on $`\mathbb Z`$. Strict monotonicity for $`t`$ now gives $`i=\ell`$. Taking $`d=d_0`$ shows that the $`\lambda_i`$ are pairwise distinct. Since $`\nu(d_0)`$ is diagonal,

```math
P(X)=\prod_{i\in J}(X-\lambda_i).
```

Choose $`z\in F[X]`$ by interpolation so that $`z(\lambda_i)=t_i d_{0,i}`$ for every $`i`$. Explicitly one can take

```math
z(X)=\sum_{i\in J}t_i d_{0,i}\prod_{\substack{\ell\in J\\\ell\ne i}}\frac{X-\lambda_\ell}{\lambda_i-\lambda_\ell}.
```

The denominators are nonzero, and at $`\lambda_i`$ only the term with index $`i`$ survives. Each $`\lambda_i`$ is fixed by $`\sigma`$, since applying $`\sigma`$ to its defining scalar product cyclically permutes the factors using $`\sigma^p=\mathrm{id}_F`$. This is the fact that the iterated norm is fixed by the ring endomorphism. Evaluating $`\sigma_*^j(z)`$ at a point fixed by $`\sigma`$ gives the same result as applying $`\sigma^j`$ to the value of $`z`$ there. Therefore

```math
\mathcal N_{\mathrm{pol}}(z)(\lambda_i)
=\prod_{j=0}^{p-1}\sigma^j(z(\lambda_i))
=\prod_{j=0}^{p-1}\sigma^j(t_i d_{0,i})
=\lambda_i.
```

The factor theorem gives $`X-\lambda_i\mid\mathcal N_{\mathrm{pol}}(z)-X`$ for every $`i`$. The linear factors at distinct roots are pairwise coprime, so their product $`P`$ divides $`\mathcal N_{\mathrm{pol}}(z)-X`$.

Fix $`\gamma,a`$ as in the conclusion. Suppose $`k^{-1}\gamma k=\nu(d)`$ with $`D(d)\in I_F(1)`$. Each $`\rho_d(i)`$ is a root of the characteristic polynomial $`P`$ of $`\nu(d)`$, so the displayed factorization gives $`\rho_d(i)=\lambda_\ell`$ for some $`\ell\in J`$. The valuation argument forces $`\ell=i`$. Evaluating $`z`$ on the diagonal matrix $`\nu(d)`$ then gives $`D(td_0)`$. Polynomial evaluation commutes with conjugation since conjugation preserves matrix powers and fixes scalar matrices, as in polynomial evaluation preserves matrix intertwining. Thus

```math
a=kD(td_0)k^{-1}.
```

Now let $`x\in G_{F'}`$ satisfy $`\iota_*(x)=\gamma`$ and $`\mathcal N_G(a)=\gamma`$. If $`x\in C_{F'}(s)`$, the description over $`F'`$ gives $`k\in I_F(1)`$ and $`d`$ with $`k^{-1}\gamma k=\nu(d)`$ and $`D(d)\in I_F(1)`$. Hence $`a=kD(t)D(d_0)k^{-1}\in C_F(t)`$, since $`D(d_0)k^{-1}\in I_F(1)`$.

Conversely, suppose $`a\in C_F(t)`$. Apply the twisted diagonalization over $`F`$ to $`a`$. It gives $`k\in I_F(1)`$ and $`D(d)\in I_F(1)`$ with $`k^{-1}a\sigma_*(k)=D(td)`$ and $`k^{-1}\gamma k=\nu(d)`$. Substituting $`a=kD(td_0)k^{-1}`$ into the first equation gives

```math
\sigma_*(k)=kD(d/d_0),
```

where division of families is pointwise. Put $`r_i=k_{ii}`$. Because $`k\in I_F(1)`$, each $`r_i`$ has valuation $`1`$ and satisfies $`v_F(r_i-1)<1`$, so $`D(r)\in I_F(1)`$. The diagonal entries of the last matrix equation give $`\sigma(r_i)=r_i d_i/d_{0,i}`$. As a result, $`g=kD(r)^{-1}\in I_F(1)`$ satisfies

```math
\sigma_*(g)=kD(d/d_0)D\bigl(r(d/d_0)\bigr)^{-1}=g.
```

The field homomorphism $`\iota`$ is injective. By the fixed-point hypothesis and lifting fixed invertible matrices along an injective ring homomorphism, there is $`g'\in G_{F'}`$ with $`\iota_*(g')=g`$. Reflection of pro-Iwahori membership gives $`g'\in I_{F'}(1)`$. Since $`D(r)`$ commutes with $`\nu(d)`$, the identity $`\gamma=k\nu(d)k^{-1}`$ becomes $`\gamma=g\nu(d)g^{-1}`$. Set $`B=\mathcal N_G(D(d))`$. All factors in $`B`$ belong to $`I_F(1)`$ because $`D(d)\in I_F(1)`$ and $`\sigma_*`$ preserves $`I_F(1)`$. Multiplicativity on diagonal matrices gives $`\nu(d)=\iota_*(D(s))B`$. It follows that

```math
\iota_*\bigl(D(s)^{-1}(g')^{-1}x\bigr)
=\iota_*(D(s))^{-1}g^{-1}\gamma=B g^{-1}\in I_F(1).
```

Reflecting membership once more puts $`D(s)^{-1}(g')^{-1}x`$ in $`I_{F'}(1)`$. Thus $`x\in I_{F'}(1)D(s)I_{F'}(1)`$.

Finally, let $`\delta\in C_F(t)`$ satisfy $`\mathcal N_G(\delta)=\gamma`$. Twisted diagonalization gives $`k\in I_F(1)`$ and $`D(d)\in I_F(1)`$ with $`\delta=kD(td)\sigma_*(k)^{-1}`$ and $`k^{-1}\gamma k=\nu(d)`$. The identity for $`a`$ gives

```math
a^{-1}\delta=kD(d_0)^{-1}D(d)\sigma_*(k)^{-1}\in I_F(1),
```

as every factor lies in the subgroup. When $`N=0`$, the characteristic polynomial is the empty product $`1`$ and the interpolation sum is empty, giving $`z=0`$. The matrix identities then hold in the trivial general linear group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/ParahoricColumns.lean#L47-L95)

```lean
/-- If the norm Nm is onto on principal units, t strictly dominant, I, I' pro-unipotent Iwahori:
either no point of I'Nm(t)I' and no norm from ItI has characteristic polynomial P, or some z
with P ∣ Nm z − X matches the two double cosets by γ ↦ z(γ), uniquely modulo I. -/
lemma proIwahori_doubleCoset_match [CompactSpace 𝒪[F]]
    (hσ : σ ^ p = 1) (hp : 0 < p) (cont : Continuous σ) {ι :
  F' →+* F} (fix : ∀ x, σ x = x → x ∈ ι.range) (he : (v.comap ι).IsEquiv v) (hn : ∀ x,
  v (ι x - 1) < 1 → ∃ y : Fˣ, v (y.1 - 1) < 1 ∧ ∏ i ∈ range p, (σ ^ i) y = ι x)
    {t s : Fin N → _} (ht :
  StrictMono (v <| t · |>.1)) (ht' : StrictMono (v <| s · |>.1)) (hs : (diagGL s).map ι =
  twistedNorm (.map σ) p (diagGL t)) P (H : P ∈ (·.1.charpoly) '' (.map ι '' iwahoriDoubleCoset s ∪
  twistedNorm (.map σ) p '' iwahoriDoubleCoset t)) : ∃ z, P ∣ twistedNorm (.map σ) p z - X ∧
  ∀ γ a : GL (Fin N) F, γ.1.charpoly = P → a = aeval γ.1 z → (∀ x, x.map ι = γ →
  twistedNorm (.map σ) p a = γ → (x ∈ iwahoriDoubleCoset s ↔ a ∈ iwahoriDoubleCoset t)) ∧
  ∀ δ ∈ iwahoriDoubleCoset t, twistedNorm (.map σ) p δ = γ → a⁻¹ * δ ∈ proIwahori := by
  have fp k : (GeneralLinearGroup.map (n := Fin N) σ)^[p] k =
    k := congr(k.map $hσ).subst (p.rec .refl (by tauto) k)
  let ν d := twistedNorm (.map σ) p (diagGL (t * d))
  let ρ d i := ∏ l ∈ range p, (σ ^ l) ((t * d) i)
  have cν d : ν d = diagonal (ρ d) := twistedNorm_diagGL ..
  have A δ := exists_twisted_conj_diag (g := δ) ht σ hv cont (periodicPts_subset_range ⟨p, hp,
    fp ·⟩)
  have hT {x} (g : x ∈ iwahoriDoubleCoset s) : ∃ k ∈ proIwahori, ∃ d, diagGL d ∈ proIwahori ∧
    k⁻¹ * x.map ι * k = ν d := by
    choose k u d h H using exists_twisted_conj_diag ht' 1 (by simp) continuous_id surjective_id g
    rw [← map_mem_proIwahori_iff_of_isEquiv he] at *; choose y o e using (hn _ <| h.2.2 ·)
    exact ⟨_, u, y, by simpa [Units.ext_iff, ρ, *, -H] using congr(GeneralLinearGroup.map ι $H)⟩
  obtain ⟨d₀, h₀, ⟨⟩⟩ : ∃ d, diagGL d ∈ proIwahori ∧ (ν d).1.charpoly = P := by
    simp at H; grind [twistedNorm_conj, charpoly_units_conj', Units.val_mul, coe_units_inv]
  have inj {d} (h : diagGL d ∈ proIwahori) i l (e : ρ d i = ρ d₀ l) := ht.injective
    (by simpa [ρ, *, hp.ne', (by simpa using And.intro (v_diag_eq_one_of_mem_proIwahori h)
                                   (v_diag_eq_one_of_mem_proIwahori h₀))] using congr(v $e))
  choose z Z using (exists_eval_eq_iff (ρ _) ((t * d₀) ·)).2 (by tauto)
  use z, by simpa [*] using (Fintype.prod_dvd_of_coprime (pairwise_coprime_X_sub_C (inj h₀))
    (by simp [dvd_iff_isRoot, twistedNorm_map_eq_prod]; congr!; rw [← Z,
    ← eval_map_apply, σ.coe_pow, (isFixedPt_norm hσ).iterate])), fun γ a hγ H ↦ ?_
  have ac {d k} (o : diagGL d ∈ proIwahori) (h : k⁻¹ * γ * k = ν d) : k * diagGL (t * d₀) * k⁻¹ =
    a := by
    simpa [↓mul_inv_eq_iff_eq_mul, Units.ext_iff, ↓aeval_algHom_apply, aeval_pi_apply, *, fun i ↦
      Exists.elim (by simpa [prod_eq_zero_iff, -mul_assoc, cν, hγ] using
      congr(($h).1.charpoly.IsRoot (ρ d i))) fun l e ↦ (inj o i l e).symm ▸ e] using
      aeval_semiconj (x := diagonalAlgHom F (ρ d)) (by simp [← cν, ← h]) z
  use fun x r _ ↦ ⟨(mem_doubleCoset.2 <| hT · |>.imp fun k ⟨u, _⟩ ↦ ⟨u, _, mul_mem h₀
    (inv_mem u), by grind⟩), ?_⟩, ?_ <;> intros <;> choose k u d o h using A _ ‹_› <;>
    have e := (by grind [twistedNorm_conj] : k⁻¹ * γ * k = ν d) <;> cases ac o e
  refine mem_doubleCoset.2 (.imp (fun g G ↦ ⟨?_, _, ?_, eq_mul_of_inv_mul_eq rfl⟩)
    (exists_gl_map_eq_of_fixed ι.injective fix (g := k * diagGL (.mk0 _ <| v.pos_iff.1 <|
    v_diag_eq_one_of_mem_proIwahori u · ▸ one_pos)⁻¹) (GeneralLinearGroup.ext
    (by simp [-map_inv, by simpa [← map_inv] using (congr($(eq_inv_mul_of_mul_eq h) · ·))]))))
  repeat simp [*, ← map_mem_proIwahori_iff_of_isEquiv he, eq_mul_inv_of_mul_eq e,
    eq_mul_inv_of_mul_eq h, u.2.2,
    mul_mem_cancel_right, fun e k ↦ (GeneralLinearGroup.ext (by simp [*, ρ, mul_left_comm]) :
    diagGL e * (ν d * k) = (diagGL s).map ι * (diagGL e * (twistedNorm (.map σ) p (diagGL d) * k)))]
```
