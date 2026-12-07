---
type: lemma
title: "The link of a full-length Weyl product determines its stabilizer factor"
status: draft
source:
  kind: note
depends_on: [grh_mem_link, grh_coe_weyl_elem_mul]
uses_definitions: [grh_link_2, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.link_big_cell_eq_iff"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "96-100"
  statement_hash: "5a1931048049"
  proof_hash: "200748592533"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index type, and $`k_0\in\kappa`$. Let $`A`$ be a field with involution $`a\mapsto\bar a`$. Put $`M=A^{\kappa\sqcup\{z\}}`$ and write the full coordinate space as $`V=X\oplus M\oplus Y`$, where $`X`$ and $`Y`$ have bases $`(e_a)_{0\le a<\rho}`$ and $`(e_a^*)_{0\le a<\rho}`$, respectively. For any matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, let $`G=U(J_T)`$ be the group of invertible matrices $`g`$ satisfying $`g^{\mathrm H}Jg=J`$, where $`\mathrm H`$ denotes conjugate transpose and $`J=J_T`$ is the split Gram matrix

```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix}.
```

Let $`GT(\rho)`$ be the subgroup of $`G`$ fixing every $`e_a`$ and $`e_a^*`$. For $`p:\mathbb N\to A^\times`$, let $`w_{T,\rho}(p)`$ be the length-$`\rho`$ [Weyl element](../definitions/grh_weyl_elem.md) that acts identically on $`M`$ and sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$ for $`0\le a<\rho`$. For $`\gamma\in G`$, write $`\mathrm{link}_T(\gamma)\subseteq M\oplus M`$ for the [link](../definitions/grh_link_2.md), the submodule of pairs $`(\pi_M y,\pi_M\gamma^{-1}y)`$ with $`y\in V`$ satisfying $`x^{\mathrm H}Jy=(\gamma x)^{\mathrm H}Jy=0`$ for every $`x\in X`$, where $`\pi_M`$ is the middle coordinate projection.

For all $`\sigma,\tau\in G`$ and $`p,q:\mathbb N\to A^\times`$, if $`\sigma\in GT(\rho)`$ and $`\tau\in GT(\rho)`$, then

```math
\mathrm{link}_T(w_{T,\rho}(p)\sigma)=\mathrm{link}_T(w_{T,\rho}(q)\tau)\quad\Longleftrightarrow\quad\sigma=\tau.
```

## Proof

For $`\eta\in GT(\rho)`$, let $`B_\eta`$ be the middle-to-middle block of its matrix. For a function $`r:\mathbb N\to A^\times`$, let $`D_r`$ and $`E_r`$ be the diagonal matrices with entries $`r(a)`$ and $`\overline{r(a)}^{-1}`$, respectively, for $`0\le a<\rho`$. The [block matrix of the full-length Weyl element times a floor-subgroup element](grh_coe_weyl_elem_mul.md), written in the order $`X,M,Y`$, gives

```math
w_{T,\rho}(r)\eta=\begin{pmatrix}0&0&E_r\\0&B_\eta&0\\D_r&0&0\end{pmatrix}.
```

By the [block-coordinate criterion for membership in the link](grh_mem_link.md), a pair $`(u,v)\in M\oplus M`$ belongs to $`\mathrm{link}_T(w_{T,\rho}(r)\eta)`$ exactly when some $`x\in X`$ makes the $`M`$ and $`Y`$ coordinates of $`(w_{T,\rho}(r)\eta)(x,v,0)`$ equal to $`(u,0)`$. The displayed matrix sends $`(x,v,0)`$ to $`(0,B_\eta v,D_rx)`$. Thus membership forces $`u=B_\eta v`$. Conversely, if $`u=B_\eta v`$, then $`x=0`$ supplies the witness. It follows that

```math
\mathrm{link}_T(w_{T,\rho}(r)\eta)=\{(B_\eta v,v):v\in M\}.
```

If the two links are equal, then for every $`v\in M`$ the pair $`(B_\sigma v,v)`$ belongs to the link of $`w_{T,\rho}(q)\tau`$, so $`B_\sigma v=B_\tau v`$. Evaluating on each coordinate basis vector of $`M`$ identifies every column, giving $`B_\sigma=B_\tau`$. Apply the block identity with the same parameter $`p`$ to both $`\sigma`$ and $`\tau`$. Their middle blocks agree, and all other blocks in the identity depend only on $`p`$ and the shape, so the matrices of $`w_{T,\rho}(p)\sigma`$ and $`w_{T,\rho}(p)\tau`$ agree. Elements of $`G`$ are determined by their underlying matrices. Cancelling $`w_{T,\rho}(p)`$ in $`G`$ gives $`\sigma=\tau`$.

Conversely, if $`\sigma=\tau`$, then $`B_\sigma=B_\tau`$, and the link formula gives equality for the specified $`p`$ and $`q`$. When $`\rho=0`$, the outer coordinate spaces are zero and the same argument uses their unique zero vector as the witness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L96-L100)

```lean
/-- Over a field with involution, let σ, τ fix all e_a, e*_a,
and let w_p, w_q be Weyl elements of length ϱ. Then w_pσ and w_qτ have the same link if and
only if σ = τ. -/
lemma Filling.link_big_cell_eq_iff (hσ : σ ∈ GT 𝔰.ϱ) (hτ : τ ∈ GT 𝔰.ϱ) :
    link (weylElem 𝔰.ϱ p * σ) = link (weylElem 𝔰.ϱ q * τ) ↔ σ = τ := by
  rw [SetLike.ext_iff, forall_sum, forall_comm, ← mul_right_inj (weylElem 𝔰.ϱ p), Subtype.ext_iff]
  simp [*, ↓Units.ext_iff, mem_link, ↓coe_weylElem_mul, elim_eq_iff, ← elim_add_add,
    ← ext_iff_mulVec, (⟨_, mulVec_zero _⟩ : ∃ x, _ = _)]
```
