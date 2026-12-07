---
type: lemma
title: "Conjugate self-duality on traces of a Galois representation attached to a Hecke eigenform"
status: draft
source:
  kind: note
depends_on: [grh_tendsto_charpoly_coeff, grh_most_frobenii_push, grh_tendsto_most_frobenii_at, grh_eventually_most_frobenii, grh_hecke_split_dual, grh_coeff_hecke_poly, grh_eventually_not_mem_star_not_mem, grh_dense_of_most_frobenii]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_the_prime, grh_padic_iso, grh_data_e, grh_attached, grh_is_conj_self_dual, grh_hecke_split, grh_hecke_gl, grh_most_frobenii, grh_most_frobenii_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isConjSelfDual_of_attached"
  module: "New.Selmer.HeckeStableSubspaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeStableSubspaces.lean"
  lines: "59-77"
  statement_hash: "cf24be80362d"
  proof_hash: "b1e5b37e4c10"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, with its fixed embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and write $`\Gamma=\mathrm{Gal}(\Omega/E)`$. Let $`j`$ be a natural-number prime and fix the ring isomorphism $`\iota_j\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_j`$. Let $`n`$ be a finite index set, possibly empty, and put $`N=|n|`$. Let $`M`$ be an arbitrary set. Write $`G_f(E,n)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of invertible matrices indexed by $`n`$ over the finite adeles of $`E`$ satisfying $`u^*u=I`$, where $`*`$ is conjugate transpose for the CM involution. Let $`f\colon G_f(E,n)\to(M\to\mathbb C)`$, let $`Q\colon\Sigma_f(E)\to\mathbb C[X]`$, and let $`r\colon\Gamma\to\mathrm{GL}_n(\overline{\mathbb Q}_j)`$ be a group homomorphism. Here $`\Sigma_f(E)`$, the set of finite places, consists of the nonzero prime ideals of $`\mathcal O_E`$.

Assume that $`f`$ is an eigenform for the Hecke polynomials $`Q`$. Thus $`f\ne0`$ and, outside a finite set of finite places $`w`$, whenever the residue-field cardinality $`q_w`$ is prime, the place is split ($`\bar w\ne w`$) and $`f`$ is fixed under right translation by the integral unitary subgroup supported at $`w`$ and $`\bar w`$. For each such place there is a sequence $`(t_{w,a})_{a\in\mathbb N}`$ of complex scalars satisfying $`T_{w,a}f=t_{w,a}f`$ for every $`a\in\mathbb N`$ and

```math
Q(w)=\sum_{a=0}^{N}(-1)^a q_w^{\binom a2}t_{w,a}X^{N-a}.
```

Here $`T_{w,a}=T^\pi_{w,a}`$ is the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`w`$ on the right regular representation $`\pi`$. It acts through the split-place embedding $`\iota_w`$ of $`\mathrm{GL}_n(E_w)`$ into $`G_f(E,n)`$, using the [local double-coset Hecke operator](../definitions/grh_hecke_gl.md) $`T_a`$ with $`\mathrm{GL}_n(\mathcal O_{E_w})`$ of volume one.

Assume $`\mathrm{Attached}_{j,\iota_j}(Q,r,\mathrm{id})`$, that is, $`r`$ is [attached](../definitions/grh_attached.md) to $`Q`$ via the identity map. This requires $`r`$ to be continuous and to have nondegenerate trace pairing on $`V=\mathrm{span}_{\overline{\mathbb Q}_j}\{r(h):h\in\Gamma\}`$ in the matrix algebra. That is, for every $`B\in V`$, if $`\mathrm{tr}(Br(h))=0`$ for every $`h\in\Gamma`$, then $`B=0`$. The comparison map is the identity on $`\Gamma`$, which is open. The remaining condition is that for every real $`\eta>0`$, eventually in the [filter of most Frobenius data](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ on data $`y=(w,A,s)`$, every $`x\in\Gamma`$ satisfying $`x=s`$ and every $`i\in\mathbb N`$ satisfy

```math
\left|[X^i]\det(XI-r(x))-\iota_j\bigl([X^i]Q(w)\bigr)\right|_j\le\eta.
```

A datum has $`q_w`$ prime, $`A`$ a valuation subring of $`\Omega`$ over $`w`$, and $`s`$ a geometric Frobenius at $`A`$. A set of data belongs to $`\mathcal F_E`$ if every nonempty open subset of $`\Gamma`$ contains a nonempty open subset $`U`$ such that, outside a finite set of places, every datum with $`s\in U`$ belongs to the set.

Then $`r`$ is continuous, has the trace nondegeneracy property above, and for every $`g\in\Gamma`$ one has

```math
\mathrm{tr}r(cgc)=\chi_j(g)^{-\max(N-1,0)}\mathrm{tr}r(g^{-1}),
```

where $`c`$ is the chosen complex conjugation on $`\Omega`$ and $`\chi_j`$ is the $`j`$-adic cyclotomic character viewed in $`\overline{\mathbb Q}_j^\times`$. That is, $`r`$ is [conjugate self-dual](../definitions/grh_is_conj_self_dual.md) with exponent $`\max(N-1,0)`$. In rank zero the exponent is zero and both traces vanish.

## Proof

Continuity and trace nondegeneracy are the first two conditions of attachment. If $`N=0`$, both traces are empty sums, so the trace identity holds. Suppose $`N=k+1`$ and fix $`g\in\Gamma`$. Write $`C(h)=chc`$ and $`\epsilon(h)=\chi_{j,\overline{\mathbb Q}_j}^{-1}(h)=\chi_j(h)^{-1}`$, the inverse cyclotomic character. The map $`C`$ is continuous, and conjugation by the chosen complex conjugation is an involution, so $`C`$ is a continuous involution and hence a homeomorphism.

Consider a prime-norm place $`w`$ away from $`j`$ at which the eigenform condition holds at both $`w`$ and $`\bar w`$. Write $`q=q_w=q_{\bar w}`$, since complex conjugation preserves the norm of a finite place. Take a uniformizer $`\varpi`$ of $`E_w`$ and set $`S_w=\pi(\iota_w(\varpi I))`$. By the characterization of spherical vectors at a split place and the zeroth Hecke operator fixing every spherical vector, $`T_{w,0}f=f`$. [The duality of spherical Hecke operators at conjugate split places](grh_hecke_split_dual.md), with complementary indices $`(0,N)`$ and $`(1,k)`$, gives

```math
S_w f=T_{w,N}f,\qquad S_wT_{\bar w,1}f=T_{w,k}f.
```

The local operation behind these identities is central translation of the conjugate double coset. The split embedding at $`\bar w`$ has component at $`w`$ given by the inverse conjugate transpose. The transported uniformizer differs from $`\varpi`$ by a unit. Thus multiplication by $`\varpi I`$ takes the transported representative with $`a`$ inverse-uniformizer entries to the double coset with $`N-a`$ uniformizer entries. The transport identifies the two local integral subgroups, and central translation bijects the cosets indexing the normalized sums. Applied to the spherical vector $`f`$, this gives the displayed relations. Since $`S_w`$ is complex-linear, substituting the eigenvalues and using $`f\ne0`$ gives $`t_{w,N}t_{\bar w,1}=t_{w,k}`$.

By [the coefficients of the Hecke polynomial](grh_coeff_hecke_poly.md), the coefficients $`[X^0]Q(w)`$, $`[X^k]Q(\bar w)`$, and $`[X^1]Q(w)`$ are respectively $`(-1)^Nq^{\binom N2}t_{w,N}`$, $`-t_{\bar w,1}`$, and $`(-1)^kq^{\binom k2}t_{w,k}`$. Since $`(-1)^{N+1}=(-1)^k`$ and $`\binom N2=\binom k2+k`$, we obtain

```math
[X^0]Q(w)\,[X^k]Q(\bar w)=q^k[X^1]Q(w).
```

The finite exceptional set for the eigenform condition, its conjugate, and the finite set of places above $`j`$ together contain every prime-norm place excluded from this calculation. Since [cofinite conditions on the place hold along the filter of most Frobenius elements](grh_eventually_most_frobenii.md), the identity therefore holds eventually on Frobenius data $`y=(w,A,s)`$. For these data, the value of the inverse cyclotomic character at geometric Frobenius gives $`\epsilon(s)=q_w`$ in $`\overline{\mathbb Q}_j`$. Since $`\iota_j`$ fixes integers, setting $`a_i(y)=\iota_j([X^i]Q(w))`$ and $`b_i(y)=\iota_j([X^i]Q(\bar w))`$ yields

```math
a_0(y)b_k(y)=a_1(y)\epsilon(s)^k.
```

This equality also holds eventually on the [filter of most Frobenius data tending](../definitions/grh_most_frobenii_at.md) to $`g`$ $`\mathcal F_{E,g}`$, the common refinement of $`\mathcal F_E`$ and the pullback of the neighborhood filter of $`g`$ by $`y\mapsto s`$.

To obtain the limit of $`b_k`$, put $`Q^c(w)=Q(\bar w)`$. We show that $`\mathrm{Attached}_{j,\iota_j}(Q^c,r,C)`$ holds, that is, $`r`$ is attached to $`Q^c`$ with comparison map $`C`$. Continuity and trace nondegeneracy are inherited from the original attachment, and $`C`$ is open. For the approximation condition, fix $`\eta>0`$ and let $`X_\eta`$ be the set of data satisfying the original attachment estimate at tolerance $`\eta`$ for every coefficient. This set belongs to $`\mathcal F_E`$. Apply [eventual membership under an open embedding of Galois groups](grh_most_frobenii_push.md) to the open embedding $`C`$ and the place map $`w\mapsto\bar w`$. It gives that eventually, for $`y=(w,A,s)`$, every datum whose place and Frobenius map to $`w`$ and $`s`$ belongs to $`X_\eta`$. For any $`x`$ satisfying $`C(x)=s`$, use the datum $`(\bar w,\bar A,x)`$, where $`\bar A`$ is the conjugate valuation subring. Its norm is $`q_w`$ by the invariance of the norm under conjugation, and since the conjugate of a valuation subring lies over the conjugate finite place, its valuation lies over $`\bar w`$. Conjugating the arithmetic Frobenius $`s^{-1}`$ at $`A`$ by $`c`$ gives the arithmetic Frobenius $`C(s^{-1})=x^{-1}`$ at the conjugate valuation, so $`x`$ is the required geometric Frobenius. Both conjugations are involutions, so this datum maps to $`w`$ and $`s`$ as required. The estimate on $`X_\eta`$ for this datum is precisely the comparison of the characteristic polynomial of $`r(x)`$ with the polynomial obtained by applying $`\iota_j`$ coefficientwise to $`Q^c(w)`$. This proves the attachment condition.

Write $`P_h(X)=\det(XI-r(h))`$. By [the coefficientwise convergence of attached polynomials along the Frobenius filter](grh_tendsto_charpoly_coeff.md) for the original attachment, $`a_0`$ and $`a_1`$ converge along $`\mathcal F_{E,g}`$ to $`[X^0]P_g`$ and $`[X^1]P_g`$, respectively. Apply the same result to the conjugated attachment at $`x=C(g)`$. Since $`C(x)=g`$, the function $`b_k`$ converges along the same filter to $`[X^k]P_{C(g)}`$. By continuity of $`\epsilon`$, continuity of the $`k`$-th power, and [the convergence of continuous functions along the Frobenius filter at a Galois element](grh_tendsto_most_frobenii_at.md), the function $`y\mapsto\epsilon(s)^k`$ converges there to $`\epsilon(g)^k`$. To see that $`\mathcal F_{E,g}`$ is nontrivial, take any $`X\in\mathcal F_E`$ and any neighborhood $`U`$ of $`g`$ in $`\Gamma`$, and consider the predicate $`p(s)`$ on $`\Gamma`$ asserting that $`s`$ is the Frobenius component of some datum in $`X`$. Since $`X\in\mathcal F_E`$, for every nonempty open $`V\subseteq\Gamma`$ there exist a nonempty open $`O\subseteq V`$ and a finite set of places $`S`$ such that every datum $`(w,A,s)`$ with $`w\notin S`$ and $`s\in O`$ lies in $`X`$, and hence satisfies $`p(s)`$. By [density of properties holding for most geometric Frobenius elements](grh_dense_of_most_frobenii.md), the set $`\{s\in\Gamma:p(s)\}`$ is dense in $`\Gamma`$ and therefore meets $`U`$, yielding a datum $`(w,A,s)\in X`$ with $`s\in U`$. Thus every basic set of $`\mathcal F_{E,g}`$ is nonempty, so the filter is nontrivial. The two products are eventually equal, and multiplication is continuous in the Hausdorff coefficient field, so uniqueness of limits gives

```math
[X^0]P_g\,[X^k]P_{C(g)}=[X^1]P_g\,\epsilon(g)^k.
```

The coefficient $`[X^k]P_{C(g)}`$ is one below the leading term and equals $`-\mathrm{tr}r(C(g))`$. Since $`r(g)`$ is invertible, $`P_g(0)=\det(-r(g))\ne0`$. Factoring $`-r(g)`$ out of $`XI-r(g)`$ gives

```math
P_g(X)=P_g(0)\det(I-Xr(g)^{-1}).
```

The linear coefficient of the determinant on the right is the sum of the diagonal entries of $`-r(g)^{-1}`$, obtained by choosing one linear entry and constant identity entries in every other row. Thus $`[X^1]P_g=-P_g(0)\mathrm{tr}r(g^{-1})`$. Substitution and cancellation of $`-P_g(0)`$ give $`\mathrm{tr}r(cgc)=\epsilon(g)^k\mathrm{tr}r(g^{-1})`$. Since $`g`$ was arbitrary, this proves the trace identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeStableSubspaces.lean#L59-L77)

```lean
/-- If f is an eigenform in rank n for the system Q and r is attached to Q, then r is conjugate
self-dual on traces: tr r(cgc) = cyc(g)^{1−n} tr r(g⁻¹) for all g, with c complex
conjugation and cyc the cyclotomic character. -/
lemma isConjSelfDual_of_attached [ThePrime j] [PadicIso j] {M} {f : Gf D.E n → M → ℂ} {Q} {r :
  GalRep j _ n} (he : IsEigenform f Q) (hr : Attached Q r) : IsConjSelfDual (Fintype.card n) r :=
  ⟨hr.1, hr.2.1, fun g ↦ by
  cases' e : Fintype.card n with k; simp_all [card_eq_zero_iff]
  have := tendsto_nhds_unique ((hr.tendsto_charpoly_coeff g 0).mul (have o :=
      (Homeomorph.mk ⟨_, _, conjGal_conjGal, conjGal_conjGal⟩).isOpenEmbedding; conjGal_conjGal g ▸
      Attached.tendsto_charpoly_coeff (P := (Q <| star ·)) ⟨hr.1, hr.2.1, o.isOpenMap, (hr.2.2.2
      · · |> mostFrobenii_push o star |>.mono fun y B x e ↦ B ⟨_, _, x, by simp [y.prime_q],
      y.isPlaceOver.conjPlace_star, by simpa [← e] using y.isFrob.conjPlace_conjGal⟩ (by simp) e _
      rfl)⟩ _ k)) (((hr.tendsto_charpoly_coeff g 1).mul (tendsto_mostFrobeniiAt
    (cycInv j _ _ · ^ k))).congr' (Filter.mem_inf_of_left (eventually_mostFrobenii (he.2.and
    (.and (eventually_notMem_star_notMem j ∅) (star_injective.tendsto_cofinite he.2))) fun y a ↦ by
    obtain ⟨⟨a, c, s, x⟩, _, d, u, z⟩ := a.1 y.prime_q, a.2.2 (by simp [y.prime_q])
    have := (heckeSplit_dual a · · c (v_uniformizer _))
    simp [smul_left_inj, smul_smul, he.1, heckeGL_zero ((mem_sphericalAt_iff _).1 d) ▸ this 0,
      cycInv_eq_of_isFrob y, Nat.choose, *] at *
    grind)))
  cases k.even_or_odd <;> simp_all [trace_eq_neg_charpoly_nextCoeff, nextCoeff,
    field, coeff_zero_eq_eval_zero, by simpa using (r g⁻¹).1.charpoly_inv]⟩
```
