---
type: lemma
title: "Fourier summation identity for the next datum under the square law"
status: draft
source:
  kind: note
depends_on: [grh_matrix_gauss_sum, grh_gap_sum_eq_next_datum]
uses_definitions: [grh_square_law, grh_swap_first_two_2, grh_next_datum, grh_is_partner, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SquareLaw.sum_fourier_eq_nextDatum"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "202-220"
  statement_hash: "af9d42188caf"
  proof_hash: "c4cd750c53fd"
---

## Statement

Let $`R`$ be a finite commutative ring, let $`N,T`$ be finite index sets, and write $`q=|R|`$, $`n=|N|`$, $`t=|T|`$, $`M=N\sqcup T`$, and $`K=N\sqcup(M\sqcup T)`$. Either index set may be empty. Write $`\mathrm{Mat}_{A,B}(R)`$ for matrices with rows indexed by $`A`$ and columns indexed by $`B`$. Let $`\psi:R\to\mathbb C`$ be a primitive additive character, and let $`\chi:R\to\mathbb C`$ be a multiplicative character of $`R`$. Assume that for every nonzero $`a\in R`$ there exists $`r\in R`$ such that $`\chi(1+ra)\notin\{0,1\}`$.

For finite index sets $`A,B`$ and a function $`f:\mathrm{Mat}_{A,B}(R)\to\mathbb C`$, define its Fourier transform on $`\mathrm{Mat}_{B,A}(R)`$ by

```math
(\mathcal F_\psi f)(z)=\sum_{v\in\mathrm{Mat}_{A,B}(R)}f(v)\,\psi(\mathrm{tr}(zv)).
```

For $`p:\mathrm{Mat}_{M,N}(R)\to\mathbb C`$, its [normalized extension](../definitions/grh_next_datum.md) $`\mathrm{ext}(p)`$ is a function on $`\mathrm{Mat}_{M\sqcup T,M}(R)`$. With row blocks $`M,T`$ and column blocks $`N,T`$, it is given by

```math
\mathrm{ext}(p)\!\left(\begin{bmatrix}u&H\\J&D\end{bmatrix}\right)=
\begin{cases}
p(-u)/q^{(n+t)t},&J=0\text{ and }D=I_T,\\
0,&\text{otherwise}.
\end{cases}
```

Let $`E_N=\begin{bmatrix}I_N\\0\end{bmatrix}\in\mathrm{Mat}_{M,N}(R)`$ and $`E_M=\begin{bmatrix}I_M\\0\end{bmatrix}\in\mathrm{Mat}_{M\sqcup T,M}(R)`$ be the inclusion matrices for the first summands. Let $`\sigma:M\sqcup(N\sqcup T)\to K`$ be the [exchange of the first two summands](../definitions/grh_swap_first_two_2.md), the bijection exchanging the first two summands and preserving the last. For $`c\in\mathbb C`$, $`L:\mathrm{Mat}_{M,K}(R)\to\mathbb C`$, and $`L':\mathrm{Mat}_{K,M}(R)\to\mathbb C`$, the condition that $`(L,L')`$ [satisfies the square law](../definitions/grh_square_law.md) with constant $`c`$ for $`(\chi,\sigma)`$ requires $`L(gX)=\chi(\det g)L(X)`$ and $`L'(Yg)=\chi(\det g)L'(Y)`$ for every $`g\in\mathrm{GL}_M(R)`$ and all $`X,Y`$ in the respective domains. It also requires

```math
\sum_{Y\in\mathrm{Mat}_{K,M}(R)}\Psi(Y)L'(Y)
=c\sum_{X\in\mathrm{Mat}_{M,K}(R)}\Phi(X)L(X)
```

for every pair of functions $`\Phi,\Psi`$ on the respective domains of $`L,L'`$ that are [partners](../definitions/grh_is_partner.md) for the full subring of $`R`$, the bijection $`\sigma`$, and the character $`\chi`$.

There exists $`\gamma\in\mathbb C`$ with $`|\gamma|^2q^{t(t+2n)}=1`$ such that for every $`c,L,L'`$ of the indicated types and every $`p:\mathrm{Mat}_{M,N}(R)\to\mathbb C`$, the square law for $`(L,L')`$ with constant $`c`$ for $`(\chi,\sigma)`$ implies

```math
\sum_{y\in\mathrm{Mat}_{N,M}(R)}(\mathcal F_\psi\overline p)(y)\,L'\!\left(\begin{bmatrix}y\\E_M\end{bmatrix}\right)
=\gamma c\sum_{x\in\mathrm{Mat}_{M,M\sqcup T}(R)}(\mathcal F_\psi\overline{\mathrm{ext}(p)})(x)\,L\!\left(\begin{bmatrix}E_N&x\end{bmatrix}\right),
```

where the overline denotes pointwise complex conjugation.

## Proof

Write $`F=\mathcal F_\psi`$ and let $`G=(F(D\mapsto\chi(\det D)))(I_T)`$, where $`D`$ ranges over $`\mathrm{Mat}_{T,T}(R)`$. The determinant character satisfies the covariance hypothesis of the [Fourier transform and Gauss sum identity for determinant-equivariant matrix functions](grh_matrix_gauss_sum.md) because $`\chi(\det(gD))=\chi(\det g)\chi(\det D)`$ for every $`g\in\mathrm{GL}_T(R)`$. Its value at $`I_T`$ is $`1`$. The second identity of that result, applied to the determinant character itself, therefore gives

```math
|G|^2=\overline G G=|\mathrm{Mat}_{T,T}(R)|=q^{t^2}.
```

Set $`\gamma=\overline G/q^{(n+t)t}`$. Since $`R`$ contains zero, $`q\ge 1`$, so this denominator is nonzero. The identity $`t^2+t(t+2n)=2(n+t)t`$ gives $`|\gamma|^2q^{t(t+2n)}=1`$.

Fix $`c,L,L',p`$ with the stated square-law hypothesis and put $`f=F\overline p`$. [Apply the square law](grh_gap_sum_eq_next_datum.md) to $`f`$ and its normalized extension, with the indices $`(a,b,n)`$ specialized to $`(M,T,N)`$.The factors on the two sides are $`|\mathrm{GL}_M(R)|`$ and $`|\mathrm{GL}_{N\sqcup T}(R)|`$. They are equal by the definition of $`M`$, and the identity matrix shows that their common value is positive, so they cancel. In this application, $`\mathrm{ext}`$ acts on $`f`$ on $`\mathrm{Mat}_{N,M}(R)`$, so its denominator is $`|\mathrm{Mat}_{N,T}(R)|=q^{nt}`$. With row blocks $`N,T`$ and column blocks $`M,T`$, its value on a matrix with upper blocks $`A,B`$ is $`f(-A)/q^{nt}`$ if the lower blocks are $`0,I_T`$, and zero elsewhere. Define, for $`A\in\mathrm{Mat}_{N,M}(R)`$, $`B\in\mathrm{Mat}_{N,T}(R)`$, and $`D\in\mathrm{Mat}_{T,T}(R)`$,

```math
S_{A,B}(D)=L\!\left(\begin{bmatrix}E_N&\begin{bmatrix}A&B\\0&D\end{bmatrix}\end{bmatrix}\right).
```

The resulting identity is

```math
\sum_{y\in\mathrm{Mat}_{N,M}(R)}f(y)L'\!\left(\begin{bmatrix}y\\E_M\end{bmatrix}\right)
=\frac{c}{q^{nt}}\sum_{A,B}f(-A)S_{A,B}(I_T),
```

where the sum ranges over all $`A,B`$ of the indicated types. The inclusion in the stack has row index $`M\sqcup T`$ and column index $`M`$, so the stacked matrix has row index $`K`$ and column index $`M`$.

For $`g\in\mathrm{GL}_T(R)`$, the matrix of the block-diagonal element $`\mathrm{diag}(I_N,g)`$ is the block-diagonal matrix with blocks $`I_N`$ and $`g`$, with determinant $`\det g`$ by the block triangular determinant formula. Left multiplication by this matrix fixes $`E_N`$ and sends the block matrix in the definition of $`S_{A,B}(D)`$ to the one with $`D`$ replaced by $`gD`$. The left covariance required by the square law thus gives $`S_{A,B}(gD)=\chi(\det g)S_{A,B}(D)`$. Apply the second identity of the Gauss sum result to $`S_{A,B}`$ and expand its Fourier transform at $`I_T`$. This gives

```math
S_{A,B}(I_T)=\frac{\overline G}{q^{t^2}}\sum_{D\in\mathrm{Mat}_{T,T}(R)}S_{A,B}(D)\,\psi(\mathrm{tr}D).
```

Take $`x=\begin{bmatrix}A&B\\C&D\end{bmatrix}`$ with $`C\in\mathrm{Mat}_{T,M}(R)`$. The definition of $`\mathrm{ext}(p)`$ restricts the Fourier sum to input matrices $`v=\begin{bmatrix}u&H\\0&I_T\end{bmatrix}`$, with $`u\in\mathrm{Mat}_{M,N}(R)`$ and $`H\in\mathrm{Mat}_{M,T}(R)`$. The diagonal blocks of $`xv`$ are $`Au`$ and $`CH+D`$. Additivity of the trace, the identity $`\psi(r+s)=\psi(r)\psi(s)`$, and the fact that conjugation fixes the denominator of $`\mathrm{ext}(p)`$ give

```math
(F\overline{\mathrm{ext}(p)})(x)=\frac{\psi(\mathrm{tr}D)}{q^{(n+t)t}}
\left(\sum_u\overline{p(-u)}\,\psi(\mathrm{tr}(Au))\right)
\left(\sum_H\psi(\mathrm{tr}(CH))\right).
```

In the first sum, reindexing by the bijection $`u\mapsto-u`$ gives $`f(-A)`$ because $`A(-u)=(-A)u`$. In the second sum, the primitive additive character sum for the trace pairing gives zero for $`C\ne0`$ and $`|\mathrm{Mat}_{M,T}(R)|=q^{(n+t)t}`$ for $`C=0`$. Consequently,

```math
(F\overline{\mathrm{ext}(p)})(x)=
\begin{cases}
f(-A)\,\psi(\mathrm{tr}D),&C=0,\\
0,&C\ne0.
\end{cases}
```

Substituting the formula for $`S_{A,B}(I_T)`$ into the square-law identity now gives

```math
\sum_{y\in\mathrm{Mat}_{N,M}(R)}f(y)L'\!\left(\begin{bmatrix}y\\E_M\end{bmatrix}\right)
=\frac{c\overline G}{q^{nt+t^2}}\sum_{A,B,D}f(-A)\,\psi(\mathrm{tr}D)\,S_{A,B}(D).
```

The triples $`(A,B,D)`$ parametrize exactly the matrices $`x`$ with $`C=0`$. By the Fourier coefficient formula, the last sum therefore equals $`\sum_x(F\overline{\mathrm{ext}(p)})(x)L([E_N\;x])`$ over all $`x\in\mathrm{Mat}_{M,M\sqcup T}(R)`$. Since $`nt+t^2=(n+t)t`$, the prefactor is $`\gamma c`$. The construction of $`\gamma`$ used only the fixed ring, index sets, and characters, so it works for every $`c,L,L',p`$ as quantified. All cardinality formulas and cancellations apply to empty index sets as well, since a matrix space with an empty row or column index set has exactly one element and each general linear group contains its identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L202-L220)

```lean
/-- For ψ, χ primitive, some γ with |γ|²|R|^{t(t+2n)} = 1 (n = #N, t = #T) has Σ_y 𝓕(p̄)(y)L′(y;
1₀) = γc·Σ_x 𝓕(conj p⁺)(x)L(1₀, x) for all p and c, L, L′ satisfying `SquareLaw`; 1₀ is
the standard inclusion, p⁺ = `nextDatum` p. -/
lemma SquareLaw.sum_fourier_eq_nextDatum {R} [CommRing R] [Fintype R] N T [Fintype N] [Fintype T]
  {χ ψ} (hψ : AddChar.IsPrimitive ψ) (hχ : IsPrimitiveMulChar χ) : ∃ γ, ‖γ‖ ^ 2 * card R ^ (card T *
  (card T + card N * 2)) = 1 ∧ ∀ {c L L'} p, SquareLaw χ (@swapFirstTwo (N ⊕ T) T N) c L L' → ∑ y,
  matrixFourier ψ (star p) y * L' (fromRows y (inclMatrix R .inl)) = γ * c * ∑ x, matrixFourier ψ
  (star (nextDatum p)) x * L (fromCols (inclMatrix R .inl) x) := ⟨star _ / card (Matrix (T ⊕ N) T
  R), by simpa [card_congr of.symm, field] using
  congr(‖$((matrix_gauss_sum (a := T) hψ hχ _ (by simp)).2)‖), @fun c L _ p h ↦ by
  rcases h.sum_eq_nextDatum (matrixFourier ψ (star p)), fun x y ↦
    (matrix_gauss_sum hψ hχ (L ∘ fromCols (inclMatrix R .inl) ∘ fromBlocks x
    y 0) fun g d ↦ by convert! h.left_mul (blockGL (1, g)) _ <;> simp [inclMatrix_inl]).2.symm
  conv_rhs =>
    enter [2, 2, x]
    rw [← x.fromBlocks_toBlocks, matrixFourier, sum_eq_sum_fromRows]
    simp [apply_ite, sum_eq_sum_fromCols, ← mul_assoc, ψ.map_add_eq_mul, ← sum_mul, ← mul_sum]
    erw [sum_addChar_trace_mul hψ, mul_right_comm, ← neg_bijective.sum_comp]
  simp_all [matrixFourier, mul_left_comm c, sum_eq_sum_fromRows (a := _ ⊕ _),
    sum_eq_sum_fromCols (N := _ ⊕ _), div_eq_inv_mul,
   ← mul_sum, ← eq_div_iff, card_congr of.symm, mul_comm (∑ _, starRingEnd _ (p _) * _)]
  simp [sum_mul]⟩
```
