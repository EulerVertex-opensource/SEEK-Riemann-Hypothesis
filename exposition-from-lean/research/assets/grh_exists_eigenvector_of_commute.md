---
type: lemma
title: "A common eigenvector with a joint generalized eigenspace outside a prescribed subspace"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eigenvector_of_commute"
  module: "Lib.General.LinearAlgebra.CommonEigenvectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/CommonEigenvectors.lean"
  lines: "97-104"
  statement_hash: "fb9bbd34300f"
  proof_hash: "d874a04c2f9d"
---

## Statement

Let $`k`$ be an algebraically closed field, $`W`$ a vector space over $`k`$, and $`\iota`$ an index type, possibly empty. Let $`\varphi_m\colon W\to W`$ be a $`k`$-linear endomorphism for each $`m\in\iota`$. Let $`S\subseteq W`$ be a finite-dimensional subspace invariant under every $`\varphi_m`$, and suppose that $`\varphi_m(\varphi_n(x))=\varphi_n(\varphi_m(x))`$ for all $`m,n\in\iota`$ and $`x\in S`$. For every proper subspace $`U\subsetneq S`$, there exists a function $`\chi\colon\iota\to k`$ such that

```math
\bigcap_{m\in\iota} E_\infty(\varphi_m|_S,\chi(m))\not\subseteq U
```

and there exists $`x\in S\setminus\{0\}`$ such that $`\varphi_m(x)=\chi(m)x`$ for every $`m\in\iota`$. Here $`E_\infty(T,a)=\bigcup_{r\ge 1}\ker((T-aI)^r)`$ is the maximal generalized eigenspace, and an empty intersection is taken to be $`S`$.

## Proof

Write $`T_m=\varphi_m|_S\in\mathrm{End}_k(S)`$ for each $`m\in\iota`$. Since $`U\subsetneq S`$, we have $`S\ne\{0\}`$ and $`\dim_k S\ge 1`$. Consider finite direct-sum decompositions $`S=\bigoplus_{j=1}^r B_j`$ into nonzero subspaces $`B_j\subseteq S`$ that are invariant under every $`T_m`$ (starting from the trivial decomposition $`S=B_1`$ with $`r=1`$). Because each summand is nonzero, $`r\le\dim_k S`$, so we may choose such a decomposition with $`r`$ maximal.

We claim that for each $`j\in\{1,\ldots,r\}`$ and each $`m\in\iota`$, the restriction $`T_m|_{B_j}`$ has a single eigenvalue $`\chi_j(m)\in k`$, and $`(T_m|_{B_j}-\chi_j(m)I)^{\dim_k B_j}=0`$. Indeed, since $`B_j\ne\{0\}`$ is finite-dimensional and $`k`$ is algebraically closed, the characteristic polynomial of $`T_m|_{B_j}`$ splits completely over $`k`$ as $`\prod_{\lambda\in\Lambda}(X-\lambda)^{d_\lambda}`$ with $`\Lambda\subseteq k`$ nonempty and each $`d_\lambda\ge 1`$. Since the factors $`(X-\lambda)^{d_\lambda}`$ are pairwise coprime and their product annihilates $`T_m|_{B_j}`$ by the Cayley–Hamilton theorem, primary decomposition gives $`B_j=\bigoplus_{\lambda\in\Lambda}\ker\bigl((T_m|_{B_j}-\lambda I)^{d_\lambda}\bigr)`$. Each summand is nonzero because every $`\lambda\in\Lambda`$ is a root of the characteristic polynomial and hence an eigenvalue of $`T_m|_{B_j}`$. For every $`n\in\iota`$, the endomorphism $`T_n`$ commutes with $`T_m`$ on $`S`$, hence commutes with $`(T_m-\lambda I)^{d_\lambda}`$ and preserves each summand $`\ker\bigl((T_m|_{B_j}-\lambda I)^{d_\lambda}\bigr)`$. By maximality of $`r`$, we must have $`|\Lambda|=1`$. Letting $`\chi_j(m)`$ be the unique element of $`\Lambda`$, we have $`d_{\chi_j(m)}=\dim_k B_j`$ and $`(T_m|_{B_j}-\chi_j(m)I)^{\dim_k B_j}=0`$, whence $`B_j\subseteq E_\infty(T_m,\chi_j(m))`$.

Thus $`B_j\subseteq\bigcap_{m\in\iota} E_\infty(T_m,\chi_j(m))`$ for every $`j`$ (where an empty intersection is $`S`$). Since $`S=\bigoplus_{j=1}^r B_j`$ and $`U\subsetneq S`$, there is an index $`j`$ such that $`B_j\not\subseteq U`$. Setting $`\chi=\chi_j\colon\iota\to k`$, we obtain $`\bigcap_{m\in\iota} E_\infty(T_m,\chi(m))\not\subseteq U`$.

Finally, since $`B_j`$ is nonzero and finite-dimensional, among all nonzero subspaces of $`B_j`$ that are invariant under every $`T_m`$ ($`m\in\iota`$), choose a subspace $`M\subseteq B_j`$ of minimal dimension. For each $`m\in\iota`$, the operator $`T_m|_M-\chi(m)I`$ is nilpotent on $`M\ne\{0\}`$, so its kernel $`M_m=\{v\in M:T_m(v)=\chi(m)v\}`$ is a nonzero subspace of $`M`$. Because every $`T_n`$ commutes with $`T_m`$ on $`S`$, the subspace $`M_m`$ is invariant under every $`T_n`$ ($`n\in\iota`$). By minimality of $`\dim_k M`$, we have $`M_m=M`$ for every $`m\in\iota`$. Choosing any nonzero vector $`x\in M\subseteq B_j\subseteq S`$ yields $`\varphi_m(x)=T_m(x)=\chi(m)x`$ for every $`m\in\iota`$ (vacuously when $`\iota`$ is empty).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/CommonEigenvectors.lean#L97-L104)

```lean
/-- For commuting endomorphisms φ_m of a finite-dimensional space over an algebraically closed
field and a proper subspace U, there are scalars χ_m whose joint generalised eigenspace is
not contained in U and which are the eigenvalues of a common nonzero eigenvector. -/
lemma exists_eigenvector_of_commute (hS : ∀ m, ∀ x ∈ S, φ m x ∈ S)
    (c : ∀ m n, ∀ x ∈ S, φ m (φ n x) = φ n (φ m x)) {U} (hU : U ≠ ⊤) : ∃ χ : ι → k, ¬⨅ m,
    End.maxGenEigenspace (restrict _ (hS m)) (χ m) ≤ U ∧ ∃ x ∈ S, x ≠ 0 ∧ ∀ m, φ m x = χ m • x := by
  let := @LieRing.ofAssociativeRing; let L := lieSpan k _ (.range (restrict _ <| hS ·))
  have : IsLieAbelian L := by aesop
  cases' by simpa [*, genWeightSpace] using congr($(iSup_genWeightSpace_eq_top' k L S) ≤ U) with χ H
  exact ⟨_, H ∘ .trans (iInf_mono' (⟨⟨_, subset_lieSpan ⟨·, rfl⟩⟩, le_rfl⟩)),
    (exists_forall_lie_eq_smul _ _ _ χ).imp' (↑) fun _ ⟨h, e⟩ ↦ by simp [← S.coe_smul, ← e, h]⟩
```
