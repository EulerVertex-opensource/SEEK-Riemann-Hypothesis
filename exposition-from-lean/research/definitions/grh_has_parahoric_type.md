---
type: definition
title: "Parahoric type at a split finite place"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasParahoricType"
  module: "Lib.GaloisRep.LocalGlobal.ParahoricTypeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/ParahoricTypeLabel.lean"
  lines: "17-20"
  statement_hash: "d4b16bec3fab"
  proof_hash: "af4eeadc03ad"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ and $`\rho`$ be finite index sets, and let $`M`$ be an arbitrary type. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its ring of integers, and $`k_w`$ for its residue field. Let $`G_f=G_f(E,n)`$ be the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^\dagger g=I`$, where $`\dagger`$ is conjugate transpose.

Fix $`s\in\mathbb N`$, a function $`f:G_f\to(M\to\mathbb C)`$, an injection $`e:\rho\hookrightarrow n`$, and a block-label function $`b:n\to\{0,\ldots,s\}`$. Take complex-valued multiplicative characters $`\psi`$ and $`\chi_l`$ for $`0\le l< s`$ on $`k_w^\times`$, viewed as functions on $`k_w`$ by assigning the value zero at zero. Also fix a function $`F:\mathrm{GL}_{\rho}(k_w)\to (G_f\to(M\to\mathbb C))`$.

We say that $`f`$ has parahoric type $`(e,b,\psi,\chi,F)`$ at $`w`$ if the following two conditions hold.

1. For every $`i\in n`$, one has $`b(i)=0`$ if and only if $`i\in\mathrm{im}(e)`$.
2. For every $`u\in\mathrm{GL}_n(\mathcal O_w)`$ whose entrywise reduction $`\bar u=\mathrm{red}_w(u)`$ is block upper triangular for $`b`$, and every $`x\in\mathrm{GL}_{\rho}(k_w)`$, the following implication holds. If the submatrix $`(\bar u_{e(a),e(c)})_{a,c\in\rho}`$ equals the underlying matrix of $`x`$, then for every $`g\in G_f`$ and $`m\in M`$,

```math
f\bigl(g\,\iota_w(u)\bigr)(m)
=\left(\prod_{l=0}^{s-1}\chi_l\bigl(\det(\bar u_{l+1,l+1})\bigr)\right)\psi(\det x)\,F(x)(g)(m).
```

Here $`\mathrm{GL}_n(\mathcal O_w)`$ is viewed inside $`\mathrm{GL}_n(E_w)`$, and $`\iota_w`$ is the homomorphism into $`G_f`$ at the split place $`w`$, with component $`u`$ at $`w`$ and identity components away from $`w`$ and $`\bar w`$. The left-hand side is right translation. Block upper triangularity means $`\bar u_{ij}=0`$ when $`b(i)>b(j)`$. The symbol $`\bar u_{jj}`$ denotes the invertible diagonal block of $`\bar u`$ on the index set $`\{i\in n:b(i)=j\}`$. The determinants are evaluated as elements of $`k_w`$. An empty diagonal block has determinant $`1`$, and the product is $`1`$ when $`s=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/ParahoricTypeLabel.lean#L17-L20)

```lean
/-- Parahoric type: block 0 of b is the image of e; each k in GL_n(O_w), block triangular mod w
with block 0 equal to x, sends f to ∏χ_l(det k_{l+1})·ψ(det x)·F(x), k_j its block j mod w. -/
def HasParahoricType f hw (e : ρ ↪ n) b (ψ : MulChar (ResField w) ℂ) (χ : Fin s →
  MulChar (ResField w) ℂ) (F : GL ρ (ResField w) → _) := (∀ i, b i = 0 ↔ i ∈ range e) ∧ ∀ k x h,
  submatrix (reduceGL k) e e = x.1 → rightRegular ℂ _ (M → ℂ)
  (atSplit hw k.1) f = (∏ l, χ l (blockHom b l.succ ⟨reduceGL k, h⟩).det.1) • ψ x.det • F x
```
