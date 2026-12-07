---
type: lemma
title: "A bound for the sum of weights of complex embeddings indexed by places above ℓ"
status: draft
source:
  kind: note
depends_on: [grh_exists_induces_place]
uses_definitions: [grh_complex_emb_of, grh_place_over, grh_induces_place, grh_int_qp_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_complexEmbOf_le"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "102-106"
  statement_hash: "bb8509608bf2"
  proof_hash: "9840be91b1e1"
---

## Statement

Let $`\ell`$ be a prime and let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`E`$ be a CM number field with a specified embedding $`i:E\hookrightarrow\Omega`$, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Fix a ring isomorphism $`\iota_\ell:\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$ and write $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$. Let $`V_\ell(E)`$ be the set of finite places $`v`$ of $`E`$ whose corresponding prime ideal in $`\mathcal O_E`$ contains $`\ell`$. For each such $`v`$, let $`e_v:\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$ be the embedding given by the chosen local embedding $`\iota_{\ell,v}`$ at $`v`$, which belongs to the [chosen valuation subring](../definitions/grh_place_over.md) $`A_v`$ of $`\Omega`$ above $`v`$. Write $`\Sigma_E`$ for the set of unital ring homomorphisms $`E\to\mathbb C`$ and set

```math
S_v=\{\sigma\in\Sigma_E\mid \exists g\in G_\ell,\ \iota_\ell^{-1}\circ g^{-1}\circ e_v\circ i=\sigma\}.
```

Then for every function $`a:\Sigma_E\to\mathbb N`$,

```math
\sum_{v\in V_\ell(E)}\sum_{\sigma\in S_v}a(\sigma)\leq\sum_{\sigma\in\Sigma_E}a(\sigma).
```

## Proof

For $`v\in V_\ell(E)`$, let $`\mathfrak p_v`$ be the corresponding prime ideal of $`\mathcal O_E`$. We first verify that the chosen valuation subring $`A_v`$ lies over $`v`$ and recall the construction of the chosen local embedding $`\iota_{\ell,v}`$ belonging to $`A_v`$. Since $`E`$ is a number field, $`\mathcal O_E`$ is a Dedekind domain and the localization $`(\mathcal O_E)_{\mathfrak p_v}`$ is a valuation subring of $`E`$ with maximal ideal $`\mathfrak p_v(\mathcal O_E)_{\mathfrak p_v}`$. By Chevalley's extension theorem for valuation rings applied to the algebraic extension $`\Omega/E`$ (via $`i`$), there exists a valuation subring $`A\subseteq\Omega`$ dominating $`i((\mathcal O_E)_{\mathfrak p_v})`$, so that $`A\cap i(E)=i((\mathcal O_E)_{\mathfrak p_v})`$. For $`x\in\mathcal O_E`$ (viewed in $`E`$ when applying $`i`$), we have $`i(x)\in A`$, and $`i(x)\in A^\times`$ if and only if $`x\in(\mathcal O_E)_{\mathfrak p_v}^\times`$, that is, $`x\notin\mathfrak p_v`$; hence $`|i(x)|_A<1`$ if and only if $`x\in\mathfrak p_v`$. Thus a valuation subring of $`\Omega`$ lying over $`v`$ exists, so the choice operator defining $`A_v`$ produces a valuation subring $`A_v\subseteq\Omega`$ satisfying

```math
\forall x\in\mathcal O_E,\qquad |i(x)|_{A_v}<1\quad\Longleftrightarrow\quad x\in\mathfrak p_v,
```

where $`|\cdot|_{A_v}`$ is the multiplicative valuation associated to $`A_v`$, so that $`|y|_{A_v}<1`$ if and only if $`y`$ lies in the maximal ideal $`\mathfrak m_{A_v}=A_v\setminus A_v^\times`$.

Since $`v\in V_\ell(E)`$, we have $`\ell\in\mathfrak p_v`$, and therefore $`|\ell|_{A_v}=|i(\ell)|_{A_v}<1`$, i.e., $`\ell\in\mathfrak m_{A_v}`$. Because $`\mathbb Z\subseteq A_v`$ and $`\ell\in\mathfrak m_{A_v}`$, every integer coprime to $`\ell`$ is a unit in $`A_v`$ while $`\ell^{-1}\notin A_v`$, so $`A_v\cap\mathbb Q=\mathbb Z_{(\ell)}`$, the localization of $`\mathbb Z`$ at the prime ideal $`(\ell)`$. On the other hand, since $`\Omega`$ is an algebraic closure of $`\mathbb Q`$ and $`\overline{\mathbb Q}_\ell`$ is algebraically closed of characteristic $`0`$, there exists a field embedding $`e_0:\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$. Writing $`\mathcal O_{\overline{\mathbb Q}_\ell}=\{z\in\overline{\mathbb Q}_\ell\mid |z|_\ell\le 1\}`$ for the [valuation ring](../definitions/grh_int_qp_bar.md) of $`\overline{\mathbb Q}_\ell`$, the pullback $`B=e_0^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})`$ is a valuation subring of $`\Omega`$ with $`\ell\in\mathfrak m_B`$ (since $`|e_0(\ell)|_\ell=|\ell|_\ell=\ell^{-1}<1`$), so $`B\cap\mathbb Q=\mathbb Z_{(\ell)}`$ as well. Since $`\Omega/\mathbb Q`$ is an algebraic Galois extension and both $`A_v`$ and $`B`$ are valuation subrings of $`\Omega`$ extending $`\mathbb Z_{(\ell)}`$, the Galois group $`\mathrm{Gal}(\Omega/\mathbb Q)`$ acts transitively on the extensions of $`\mathbb Z_{(\ell)}`$ to $`\Omega`$ (transitivity holds in every finite Galois subextension of $`\Omega/\mathbb Q`$, and compactness of $`\mathrm{Gal}(\Omega/\mathbb Q)`$ in the Krull topology lifts this to $`\Omega`$). Hence there exists $`\tau\in\mathrm{Gal}(\Omega/\mathbb Q)`$ such that $`A_v=\tau^{-1}(B)=(e_0\circ\tau)^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})`$. Setting $`e=e_0\circ\tau:\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$, we have $`e^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})=A_v`$. Moreover, $`\mathrm{Gal}(\Omega/E)`$ with the Krull topology is a profinite Galois group of $`\Omega/E`$ (acting faithfully with fixed field $`E`$, compact, totally disconnected, with open point stabilizers), so [an open embedding of the decomposition group into the local Galois group](grh_exists_induces_place.md) supplies a compatible open embedding $`j:D_{A_v}\to G_\ell`$ of the decomposition group $`D_{A_v}=\{s\in\mathrm{Gal}(\Omega/E)\mid s(A_v)=A_v\}`$ such that $`(e,j)`$ [induces the place](../definitions/grh_induces_place.md) $`A_v`$. By definition, the chosen local embedding $`\iota_{\ell,v}`$ belonging to $`A_v`$ is a fixed choice of such a pair $`(e_v,j_v)`$ inducing $`A_v`$; in particular, its embedding component $`e_v:\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$ satisfies the pullback equality

```math
e_v^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})=A_v.
```

From this pullback equality we obtain, for every $`x\in\mathcal O_E`$ (viewed in $`E`$ when applying $`i`$),

```math
x\in\mathfrak p_v\quad\Longleftrightarrow\quad \|e_v(i(x))\|_{\mathbb C_\ell}<1,
```

where $`\mathbb C_\ell`$ is the completion of $`\overline{\mathbb Q}_\ell`$. Indeed, for any $`y\in\Omega`$, the equality $`e_v^{-1}(\mathcal O_{\overline{\mathbb Q}_\ell})=A_v`$ says that $`y\in A_v`$ if and only if $`e_v(y)\in\mathcal O_{\overline{\mathbb Q}_\ell}`$. Since $`e_v`$ is an injective field homomorphism, $`y`$ is a unit in $`A_v`$ (meaning $`y\ne 0`$ and $`y,y^{-1}\in A_v`$) if and only if $`e_v(y)`$ is a unit in $`\mathcal O_{\overline{\mathbb Q}_\ell}`$. Consequently, $`y\in\mathfrak m_{A_v}=A_v\setminus A_v^\times`$ if and only if $`e_v(y)\in\mathfrak m_{\mathcal O_{\overline{\mathbb Q}_\ell}}=\mathcal O_{\overline{\mathbb Q}_\ell}\setminus\mathcal O_{\overline{\mathbb Q}_\ell}^\times`$. Taking $`y=i(x)`$ and combining with the lying-over equivalence above gives $`x\in\mathfrak p_v`$ if and only if $`e_v(i(x))\in\mathfrak m_{\mathcal O_{\overline{\mathbb Q}_\ell}}`$. By definition of $`\mathcal O_{\overline{\mathbb Q}_\ell}`$, an element $`z\in\overline{\mathbb Q}_\ell`$ lies in $`\mathfrak m_{\mathcal O_{\overline{\mathbb Q}_\ell}}`$ precisely when $`|z|_\ell<1`$, and since the canonical inclusion $`\overline{\mathbb Q}_\ell\hookrightarrow\mathbb C_\ell`$ into the completion is isometric, this is equivalent to $`\|e_v(i(x))\|_{\mathbb C_\ell}<1`$.

Suppose $`\sigma\in S_v\cap S_w`$, with witnesses $`g,h\in G_\ell`$ for $`v,w`$, respectively. Evaluating the defining equalities at $`x\in\mathcal O_E`$ and applying $`\iota_\ell`$ gives

```math
g^{-1}(e_v(i(x)))=\iota_\ell(\sigma(x))=h^{-1}(e_w(i(x))).
```

By uniqueness of the extension of the $`\ell`$-adic absolute value from the complete field $`\mathbb Q_\ell`$ to its algebraic closure $`\overline{\mathbb Q}_\ell`$, every element of $`G_\ell`$ preserves the norm on $`\overline{\mathbb Q}_\ell`$; by compatibility of the Galois action with the inclusion into $`\mathbb C_\ell`$, its action on $`\mathbb C_\ell`$ extends its action on $`\overline{\mathbb Q}_\ell`$ and likewise preserves the norm. Thus the two sides have norms $`\|e_v(i(x))\|_{\mathbb C_\ell}`$ and $`\|e_w(i(x))\|_{\mathbb C_\ell}`$, respectively. The equivalence above now gives $`x\in\mathfrak p_v`$ if and only if $`x\in\mathfrak p_w`$. This holds for every $`x\in\mathcal O_E`$, so the ideals are equal. A finite place is determined by its prime ideal, hence $`v=w`$. This proves pairwise disjointness of the $`S_v`$.

The outer index set is finite by the finiteness of the finite places containing a nonzero natural number, since $`\ell\ne 0`$. The set $`\Sigma_E`$ is finite because each embedding fixes $`\mathbb Q`$ and is determined by its values on a finite $`\mathbb Q`$-basis of $`E`$, each of which has only finitely many possible images among the complex roots of its minimal polynomial. By pairwise disjointness, each embedding in $`\bigcup_{v\in V_\ell(E)}S_v`$ contributes exactly once to the double sum. All other embeddings contribute nonnegative weights to the sum over $`\Sigma_E`$, giving the inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L102-L106)

```lean
lemma sum_complexEmbOf_le (a : _ → ℕ) : ∑ v, ∑ σ with ∃ g, complexEmbOf
  ((localChart ℓ E v).e.comp (algebraMap E Ω)) g = σ, a σ ≤ ∑ σ, a σ := (sum_biUnion fun _ _ _ _ ↦
  (disjoint_filter.2 fun _ _ ⟨_, H⟩ ⟨_, K⟩ ↦ · (by ext; simpa [← ((localChart ℓ E
  _).inducesPlace.1.1 ▸ FinPlace.isPlaceOver_placeOver _) _, val_comap_lt_one, complexEmbOf,
  ← smul_coe_Cp] using congr(‖(ιℓ ($(H.trans K.symm) _) : ℂ_[ℓ])‖ < 1)))).ge.trans (by gcongr; simp)
```
