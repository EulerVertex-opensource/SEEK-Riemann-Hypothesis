---
type: lemma
title: "Avoiding two prescribed labels while preserving coefficients off irreducible characteristic polynomials"
status: draft
source:
  kind: note
depends_on: [grh_label_char_mul_det, grh_is_cuspidal_green_tau, grh_exists_charpoly_eq_pow, lib_roots_irreducible_polynomial_finite_field, lib_witt_vectors_finite_field, lib_teichmuller_multiplicative]
uses_definitions: [grh_is_primitive_label, grh_char_name, grh_faithful_char, grh_label_char, grh_green_tau, grh_label_idem, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "exists_labelIdem_eq_off_irreducible"
  module: "New.Trace.BadShare"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/BadShare.lean"
  lines: "64-86"
  statement_hash: "4c12f269b653"
  proof_hash: "83d963558de3"
---

## Statement

Let $`k`$ be a finite field of cardinality $`q`$, let $`n`$ be a finite indexing set, and let $`a\in\mathbb N`$. Suppose
```math
r:=|n|=3^{a+1},\qquad 9\mid(q-1).
```
For every polynomial $`c\in k[X]`$ and every pair of subsets $`S,T\subseteq k[X]`$, each containing at most one element, there exists $`P\in k[X]`$ such that:

- If $`c`$ is a [primitive label](../definitions/grh_is_primitive_label.md) of degree $`r`$, then $`P`$ is a primitive label of degree $`r`$ and $`P\notin S\cup T`$.
- For every $`g\in\mathrm{GL}(n,k)`$ whose characteristic polynomial is not irreducible over $`k`$,

  $`\displaystyle [e_c]_g=[e_P]_g.`$

  Here a label of degree $`r`$ is a monic, squarefree polynomial of degree $`r`$ with nonzero constant coefficient. Such a label is primitive if it is irreducible and has a root $`\xi\in\overline{k}`$ of multiplicative order $`q^r-1`$.

The element $`e_A`$ is the label idempotent of $`A`$. More explicitly, let $`\Xi_A`$ be the [label character](../definitions/grh_label_char.md) of $`A`$, formed with the [chosen faithful multiplicative character](../definitions/grh_faithful_char.md) $`\omega_k`$ and evaluated on $`\mathrm{GL}(n,k)`$; this is the function used in that definition. Its coefficients are
```math
[e_A]_g=
\begin{cases}
\displaystyle\frac{\Xi_A(1)}{|\mathrm{GL}(n,k)|}\,\overline{\Xi_A(g)},&A\text{ is a label of degree }r,\\
0,&\text{otherwise}.
\end{cases}
```
Since $`q\ge2`$ and $`r\ge3`$, the natural-number subtractions $`q-1`$ and $`q^r-1`$ here agree with ordinary subtraction by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

If $`c`$ is not a primitive label of degree $`r`$, take $`P=c`$. The conditional assertion is vacuous, and all required coefficient equalities are identities.

Now suppose $`c`$ is primitive. Choose a root $`\xi\in\overline{k}`$ of order $`q^r-1`$. In particular, $`\xi\ne0`$. Let
```math
U=\{u\in k^\times:u^3=1\},\qquad c_u=c^{(u)}.
```
The polynomial $`c_u`$ is obtained by multiplying every root of $`c`$ by $`u`$. The group $`k^\times`$ is cyclic of order $`q-1`$, so $`|U|=\gcd(3,q-1)=3`$. Put $`N=q^r-1`$. Since $`c`$ is irreducible of degree $`r`$, its root $`\xi`$ lies in $`\mathbb F_{q^r}`$ by the [finite-field splitting theorem](../library/lidl_finite_fields/assets/lib_roots_irreducible_polynomial_finite_field.md). Its order is $`N`$, so it generates $`\mathbb F_{q^r}^{\times}`$. The three cube roots of unity in this group are the powers of $`\xi^{N/3}`$, so $`u=\xi^{tN/3}`$ for some $`t\in\{0,1,2\}`$. Since $`9\mid q-1\mid N`$, every prime divisor of $`N`$ still divides $`N/3`$. Thus $`1+tN/3`$ is coprime to $`N`$, and $`u\xi=\xi^{1+tN/3}`$ has order $`N`$. The polynomial $`c_u(X)=u^r c(u^{-1}X)`$ is monic of degree $`r`$, has constant coefficient $`u^r c(0)\ne0`$, and vanishes at $`u\xi`$. The substitution $`X\mapsto u^{-1}X`$ is invertible and $`u^r`$ is a unit, so $`c_u`$ retains both irreducibility and squarefreeness. Hence $`c_u`$ is a primitive label of degree $`r`$.

We claim that $`u\mapsto c_u`$ is injective on $`U`$. Suppose $`c_u=c_v`$. Both $`u\xi`$ and $`v\xi`$ are roots of this irreducible polynomial. By the [Frobenius orbit description for roots of an irreducible polynomial](../library/lidl_finite_fields/assets/lib_roots_irreducible_polynomial_finite_field.md), there is an integer $`i`$ with $`0\le i< r`$ such that
```math
(u\xi)^{q^i}=v\xi.
```
Cubing and using $`u^3=v^3=1`$ gives
```math
(\xi^3)^{q^i}=\xi^3=(\xi^3)^{q^0}.
```
The order of $`\xi^3`$ is $`N/3`$, so this equality implies $`N/3\mid q^i-1`$. Since $`q>1`$ and $`9\mid q-1`$, we have $`q\ge10`$. If $`0< i< r`$, then $`0< q^i-1\le q^{r-1}-1<(q^r-1)/3=N/3`$, which rules out that divisibility. Hence $`i=0`$. Thus $`u\xi=v\xi`$, and cancellation yields $`u=v`$.

Consequently the three polynomials $`c_u`$ are distinct. Since $`S\cup T`$ contains at most two elements, choose $`u\in U`$ with $`c_u\notin S\cup T`$, and set $`P=c_u`$. This establishes the required primitive-label and avoidance assertions.

Let $`p=\mathrm{char} k`$. Since $`\overline{k}`$ is perfect, its [ring](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md) of $`p`$-typical Witt vectors is a domain of characteristic zero. The [Teichmüller representative](../library/serre_local_fields/assets/lib_teichmuller_multiplicative.md) $`x\mapsto[x]`$ is multiplicative, preserves zero and one, and has first coordinate $`x`$. Each $`x\in\overline{k}`$ belongs to a finite extension of $`k`$ of some cardinality $`Q`$, so $`x^Q=x`$ gives $`[x]^Q=[x]`$. Thus $`[x]`$ belongs to the integral closure $`A`$ of $`\mathbb Z`$ in the Witt ring. The fraction field of $`A`$ is algebraic over $`\mathbb Q`$, so the inclusion $`\mathbb Q\hookrightarrow\mathbb C`$ extends to an embedding of that field into $`\mathbb C`$. Composing $`x\mapsto[x]`$ with this embedding gives an injective multiplicative character on $`\overline{k}`$, since the first coordinate recovers $`x`$. This witness makes the chosen character $`\omega_k`$ injective by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The multiplicative isomorphism $`\mathrm{name}_{\omega_k}`$ [naming multiplicative characters by units](../definitions/grh_char_name.md) therefore supplies a multiplicative character $`\chi:k\to\mathbb C`$ with $`\mathrm{name}_{\omega_k}(\chi)=u`$. Because this equivalence preserves multiplication and $`u^3=1`$, we have $`\chi^3=1`$ as multiplicative characters. In particular,
```math
\chi(t^3)=1\qquad(t\in k^\times).
```
The restriction to nonzero $`t`$ matters: the identity multiplicative character takes value $`1`$ on units.

By [the determinant twists of label characters](grh_label_char_mul_det.md), for every $`g\in\mathrm{GL}(n,k)`$,
```math
\Xi_P(g)=\Xi_c(g)\chi(\det g).
```
At the identity this gives $`\Xi_P(1)=\Xi_c(1)`$. It remains to prove $`\Xi_P(g)=\Xi_c(g)`$ whenever the characteristic polynomial of $`g`$ is not irreducible.

Fix such a $`g`$. If $`\Xi_c(g)=0`$, the twisting identity immediately gives $`\Xi_P(g)=0`$. Otherwise, since $`c`$ is monic and irreducible, its normalized factor multiset consists of $`c`$ alone, so the definition of the label character reduces it to [Green's class function](../definitions/grh_green_tau.md) $`\tau_c`$. The [cuspidality of Green's class function](grh_is_cuspidal_green_tau.md) and the [description of characteristic polynomials on the support of cuspidal Hall functions](grh_exists_charpoly_eq_pow.md) then give an irreducible polynomial $`H\in k[X]`$ and an integer $`j\ge0`$ such that
```math
\mathrm{charpoly}(g)=H^j.
```
Taking degrees gives $`r=j\deg H`$. In particular $`j>0`$ and $`j\mid3^{a+1}`$. Hence $`j=3^b`$ for some $`0\le b\le a+1`$. If $`b=0`$, then $`j=1`$ and the characteristic polynomial equals the irreducible polynomial $`H`$, contrary to the choice of $`g`$. Thus $`b\ge1`$, and $`3\mid j`$.

Write $`d=\deg H`$ and $`j=3m`$. Expressing the determinant through the constant coefficient of the characteristic polynomial, and using the constant coefficient of $`H^j`$, we obtain
```math
\det g=(-1)^r H(0)^j
       =\bigl((-1)^dH(0)\bigr)^j
       =\left(\bigl((-1)^dH(0)\bigr)^m\right)^3.
```
Here the middle equality uses $`r=dj`$. Since $`g`$ is invertible, its determinant is nonzero, so the displayed cube is a cube of a nonzero element of $`k`$. Therefore $`\chi(\det g)=1`$, and the twisting identity gives $`\Xi_P(g)=\Xi_c(g)`$.

Both $`c`$ and $`P`$ are labels of degree $`r`$. Their functions agree at the identity and at every $`g`$ under consideration. Substituting these equalities into the defining coefficient formula for $`e_A`$ proves $`[e_c]_g=[e_P]_g`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/BadShare.lean#L64-L86)

```lean
lemma exists_labelIdem_eq_off_irreducible {k n a} [Field k] [Finite k] [Fintype n] (hr :
  Fintype.card n = 3 ^ (a + 1)) (hq : 9 ∣ .card k - 1) c {S T : Set k[X]} (hS : S.Subsingleton)
  (hT : T.Subsingleton) : ∃ P, (IsPrimitiveLabel (Fintype.card n) c →
  IsPrimitiveLabel (Fintype.card n) P ∧ P ∉ S ∪ T) ∧ ∀ g, ¬Irreducible g.1.charpoly →
  (labelIdem n c).coeff g = (labelIdem n P).coeff g := by_cases (fun ⟨hc, hi, ξ, hξ,
  h⟩ ↦ have ⟨χ, m, hx⟩ := (reindex_equiv (charName (faithfulChar k))).2.1.1 (by_contra fun _ ↦
    (@Nat.card_le_card_of_injective (rootsOfUnity 3 k) _ _ (c.scaleRoots ·.1 ∈ S) fun x y _ ↦ by
    choose l hl e using exists_pow_card_pow_eq_of_root (hi.map (scaleRootsEquiv _))
      (scaleRoots_aeval_eq_zero hξ) ((by grind
      [Set.Subsingleton] : c.scaleRoots x.1 = c.scaleRoots y.1) ▸ scaleRoots_aeval_eq_zero hξ)
    cases frobenius_conj_pow_injOn 1 hq (hr ▸ h) prime_three (by simpa [scaleRootsEquiv, hc.2,
      hr] using hl) Fin.pos'
      (by simpa [mul_pow, ← map_pow, (mem_rootsOfUnity' ..).1] using (e ▸ pow_right_comm _ 3 _ :))
    aesop (add simp [IsLabel, aeval_def])).not_gt (by
    erw [IsCyclic.card_powMonoidHom_ker, Nat.card_units, gcd_eq_right (by lia)]; simp) :
    ∃ x ∈ rootsOfUnity 3 k, c.scaleRoots x ∉ _)
  ⟨_, (⟨·.scaleRoots _ congr($m) hq, hx⟩), fun g _ ↦ .symm (by_contra fun z ↦ by
  simp_all [MulEquiv.map_eq_one_iff, ← map_pow, ← labelChar_mul_det hc, mul_right_eq_self₀,
    labelIdem, IsLabel.scaleRoots, hc.1]
  choose P j i p using isCuspidal_greenTau.exists_charpoly_eq_pow z.1.2
  obtain ⟨⟨_ | _⟩⟩ := (dvd_prime_pow prime_three).1 ⟨_, by simpa [hr] using congr(natDegree $p)⟩,
    g.det_ne_zero <;> simp_all [Matrix.det_eq_sign_charpoly_coeff, pow_add, pow_mul',
    coeff_zero_eq_eval_zero, ← χ.pow_apply', MulChar.one_apply])⟩) (⟨c, ·.elim, by simp⟩)
```
