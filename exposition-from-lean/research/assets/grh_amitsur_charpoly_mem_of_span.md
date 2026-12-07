---
type: lemma
title: "Characteristic polynomial coefficients over the base ring from a spanning set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "amitsur_charpoly_mem_of_span"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "38-56"
  statement_hash: "302ee06fc1d2"
  proof_hash: "2e694cf61835"
---

## Statement

Let $`B`$ and $`A`$ be commutative rings, let $`A`$ be a $`B`$-algebra with structure map $`\iota:B\to A`$, and let $`\Lambda`$ be a $`B`$-algebra whose underlying ring may be noncommutative. Let $`n`$ be a finite index set and let $`\rho:\Lambda\to\mathrm{Mat}_{n\times n}(A)`$ be a $`B`$-algebra homomorphism. Suppose the set

```math
S=\{s\in\Lambda:\ \forall k\in\mathbb N,\ [Z^k]\mathrm{charpoly}(\rho(s))(Z)\in\mathrm{im}(\iota)\}
```

spans $`\Lambda`$ as a $`B`$-module. Then for every $`w\in\Lambda`$ and every $`k\in\mathbb N`$, the coefficient $`[Z^k]\mathrm{charpoly}(\rho(w))(Z)`$ belongs to $`\mathrm{im}(\iota)`$.

## Proof

Put $`d=|n|`$. For a matrix $`U`$ over $`A`$, write $`a_i=[Z^i]\det(ZI-U)`$. The determinant expansion is a sum of products of $`d`$ entries, each of degree at most one, so $`a_i=0`$ for $`i>d`$. In the Laurent polynomial ring over $`A`$, each row of $`I-TU`$ is $`T`$ times the corresponding row of $`T^{-1}I-U`$. By multilinearity of the determinant,

```math
\det(I-TU)=T^d\det(T^{-1}I-U)=\sum_{i=0}^d a_iT^{d-i}.
```

Both sides are polynomials, and their coefficients agree because the polynomial ring embeds into the Laurent polynomial ring by retaining the coefficients at nonnegative exponents. This identity also holds for $`d=0`$, with the empty determinant equal to $`1`$.

Fix $`w\in\Lambda`$ and $`k\in\mathbb N`$. If $`k>d`$, the coefficient is $`0=\iota(0)`$. Otherwise put $`e=d-k+1`$, let $`C=A[T]/(T^e)`$, and write $`t`$ for the class of $`T`$. Let $`R\subseteq C`$ be the image of $`B[T]\to C`$, with coefficients mapped by $`\iota`$ and $`T`$ mapped to $`t`$. Thus $`t\in R`$. Every element of $`C`$ has a unique representative supported in degrees $`0,\ldots,e-1`$: discarding terms of degree at least $`e`$ changes a polynomial by a multiple of $`T^e`$, and every multiple of $`T^e`$ has zero coefficients in the lower degrees. An element of $`C`$ belongs to $`R`$ exactly when all coefficients of this representative belong to $`\mathrm{im}(\iota)`$. Indeed, reduction of a polynomial from $`B[T]`$ gives such coefficients, and any finite list of such coefficients can be lifted individually to $`B`$ to give a polynomial preimage.

For $`s\in\Lambda`$, let $`U_s`$ be the image of $`\rho(s)`$ in the matrices over $`C`$ under entrywise application of $`A\to C`$. Let $`M`$ be the $`R`$-span of all $`U_s`$. It is closed under multiplication: $`U_sU_{s'}=U_{ss'}`$, and distributivity and centrality of scalars express the product of two finite $`R`$-linear combinations as an $`R`$-linear combination of these products. Also, the $`U_s`$ with $`s\in S`$ span $`M`$ over $`R`$. In fact, each element of $`\Lambda`$ is a finite $`B`$-linear combination of elements of $`S`$, and applying $`\rho`$ and the entrywise map sends that combination to one whose coefficients are constant elements of $`R`$. For every $`s\in S`$ and $`q\in R`$ the determinant identity gives

```math
\det(I-qU_s)=\sum_{i=0}^d \overline{[Z^i]\mathrm{charpoly}(\rho(s))(Z)}\,q^{d-i}\in R,
```

where the bar denotes the image of a coefficient under $`A\to C`$. The equality follows by applying this map on coefficients and evaluating at $`q`$, since the determinant is defined by sums and products of entries. Each barred coefficient is in $`R`$ by the definition of $`S`$.

Write $`D(\beta)=\det(I-t\beta)`$ for $`\beta\in M`$. By downward induction on $`j`$ from $`e`$ to $`0`$, we show that for every $`\beta,\gamma\in M`$,

```math
D(\beta)\in R\quad\Longrightarrow\quad D(\beta+t^j\gamma)\in R.
```

At $`j=e`$ this follows from $`t^e=0`$. Suppose it holds at $`j+1`$. First take $`\gamma=cU_s`$ with $`c\in R`$ and $`s\in S`$. Set $`\beta'=\beta+t^jcU_s-t^{j+1}\beta cU_s\in M`$. Direct multiplication gives

```math
I-t\beta'=(I-t\beta)(I-t^{j+1}cU_s).
```

The second factor has determinant in $`R`$ by the identity for $`s\in S`$, applied at $`q=t^{j+1}c\in R`$. If $`D(\beta)\in R`$, multiplicativity of the determinant gives $`D(\beta')\in R`$. Since $`\beta cU_s\in M`$, the induction hypothesis gives $`D(\beta'+t^{j+1}\beta cU_s)\in R`$. This is $`D(\beta+t^jcU_s)\in R`$. For arbitrary $`\gamma\in M`$, write it as a finite sum of terms $`cU_s`$ with $`s\in S`$ and apply the single-term implication successively, starting at $`\beta`$. All intermediate matrices belong to $`M`$, and the empty sum leaves $`\beta`$ unchanged. This proves the induction step.

Taking $`j=0`$, $`\beta=0`$, and $`\gamma=U_w`$ gives $`D(U_w)\in R`$ because $`D(0)=1`$. By the polynomial identity, $`D(U_w)`$ is the class of $`\det(I-T\rho(w))`$ in $`C`$. Its coefficient at degree $`d-k=e-1`$ is unchanged by reduction modulo $`T^e`$ and equals $`[Z^k]\mathrm{charpoly}(\rho(w))(Z)`$. Membership in $`R`$ puts this coefficient in $`\mathrm{im}(\iota)`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L38-L56)

```lean
/-- From Amitsur's formula: let ρ be a B-algebra map from Λ to square matrices over a commutative
B-algebra A. If Λ is spanned over B by elements s with char ρ(s) defined over the image of
B, then every ρ(w) has this property.

Known result: Amitsur's formula for the characteristic polynomial of a sum (integrality
consequence). -/
lemma amitsur_charpoly_mem_of_span (ρ : Λ →ₐ[B] Matrix n n A) (hρ :
  span B {s | ∀ k, (ρ s).charpoly.coeff k
  ∈ (algebraMap B A).range} = ⊤) w k : (ρ w).charpoly.coeff k ∈ (algebraMap B A).range := by
  let e := revAt (ρ w).charpoly.natDegree k + 1
  let R := (aeval (R := B) (root (@X A _ ^ e))).range
  let t : R := ⟨_, X, rfl⟩
  let f := ((ofAlgHom B (X ^ e)).mapMatrix.comp ρ).liftEquiv B R _ _
  have H s (c : R) : (1 - c • f (1 ⊗ₜ s)).det = (ρ s).charpoly.reverse.aeval c.1 := by simp [f,
    reverse_charpoly, charpolyRev, AlgHom.map_det, R.smul_def, map_sub, Matrix.map_smul', comp_def]
  cases (Nat.decreasingInduction (fun j _ Q γ ↦ closure_induction (x := γ) (by simp) (by simp_all
    [← add_assoc, -map_add]) (fun c x ⟨s, hs, e⟩ β h ↦ let ⟨_, b⟩ := (lifts_iff_coeff_lifts _).2 hs
    sub_add_cancel (β + _) _ ▸ Q (β * c • x) _ (by
    convert (det_mul ..).symm.subst (mul_mem h ((H s (t ^ j.succ * c)).substr
      (by simp [reverse, ← b, reflect_map, -MulMemClass.coe_mul])))
    simp [← e, mul_sub, sub_mul]; module)) ((hρ ▸ baseChange_span R _ :).le
    (by simp))) (by simp [R.smul_def, t, ← mk_X, ← map_pow]) e.zero_le : ∀ γ β,
    (1 - t • f β).det ∈ R → (1 - t • f (β + t ^ 0 • γ)).det ∈ R) (1 ⊗ₜ w) 0 (by simp)
  simp_all [aeval_eq_of_algebra, t, X_pow_dvd_iff, coeff_reverse]
  grind [revAt_invol]
```
