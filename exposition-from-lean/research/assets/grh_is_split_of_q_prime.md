---
type: lemma
title: "A finite place of prime absolute norm is split"
status: draft
source:
  kind: note
depends_on: [grh_exists_i_c0]
uses_definitions: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isSplit_of_q_prime"
  module: "Lib.General.Algebra.InertResidue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/InertResidue.lean"
  lines: "31-32"
  statement_hash: "2f81b36ee6ea"
  proof_hash: "8d70594ed97f"
---

## Statement

Let $`E`$ be a CM number field containing a primitive root of unity of order $`5040`$. Let $`w`$ be a finite place of $`E`$, viewed as a nonzero prime ideal of its ring of integers $`\mathcal O_E`$, and let $`q_w=\#(\mathcal O_E/w)`$ be its absolute norm. If $`q_w`$ is prime in $`\mathbb N`$, then $`w`$ is split over the maximal real subfield of $`E`$, in the sense that its complex conjugate $`\overline w`$ differs from $`w`$.

## Proof

Suppose for contradiction that $`\overline w = w`$. Since $`w`$ is a nonzero prime ideal of the ring of integers $`\mathcal O_E`$ of the number field $`E`$, it is maximal, so the quotient $`k = \mathcal O_E/w`$ is a finite field of cardinality $`q_w`$. Because $`\overline w = w`$, CM conjugation $`x \mapsto \overline x`$ on $`\mathcal O_E`$ preserves $`w`$ and descends to a ring endomorphism $`\sigma : k \to k`$ with $`\sigma(x + w) = \overline x + w`$. Since conjugation on $`\mathcal O_E`$ is an involution, $`\sigma(\sigma(z)) = z`$ for every $`z \in k`$, so $`\sigma`$ is a ring involution (in particular, a field automorphism) of $`k`$.

Since $`E`$ is a CM number field containing a primitive $`5040`$-th root of unity (so $`E`$ is [stably unramified](../definitions/grh_stably_unram.md)), the [existence of elements of square](grh_exists_i_c0.md) $`-1`$ and of conjugate trace $`1`$ and norm $`2`$ supplies $`i,\omega \in \mathcal O_E`$ with

```math
i^2 = -1,\qquad \overline i = -i,\qquad \omega + \overline\omega = 1,\qquad \omega\overline\omega = 2.
```

Let $`\tilde i, \tilde\omega \in k`$ be the images of $`i,\omega`$ modulo $`w`$. Because the quotient map intertwines conjugation with $`\sigma`$, we have $`\tilde i^2 = -1`$, $`\sigma(\tilde i) = -\tilde i`$, $`\tilde\omega + \sigma(\tilde\omega) = 1`$, and $`\tilde\omega\sigma(\tilde\omega) = 2`$. We claim that $`\sigma(\tilde i) \ne \tilde i`$. Otherwise $`-\tilde i = \tilde i`$, so $`2\tilde i = 0`$ in $`k`$; since $`\tilde i^2 = -1 \ne 0`$ implies $`\tilde i \ne 0`$, this forces $`2 = 0`$ in the field $`k`$. Then $`\tilde\omega\sigma(\tilde\omega) = 2 = 0`$, so either $`\tilde\omega = 0`$ or $`\sigma(\tilde\omega) = 0`$. Since $`\sigma`$ is a field automorphism, both vanish, giving $`1 = \tilde\omega + \sigma(\tilde\omega) = 0`$ in $`k`$, a contradiction. Thus $`\sigma(\tilde i) \ne \tilde i`$; in particular $`2\tilde i = \tilde i - \sigma(\tilde i) \ne 0`$, so $`2 \ne 0`$ in $`k`$.

Let $`k^\sigma = \{x \in k \mid \sigma(x) = x\}`$ be the fixed subset of $`\sigma`$, and set $`r = \# k^\sigma`$. Because $`\sigma`$ is a field automorphism, $`k^\sigma`$ is a finite subfield of $`k`$ of odd characteristic (since $`2 \ne 0`$), so $`r`$ is odd. Define $`\Phi : k^\sigma \times k^\sigma \to k`$ and $`\Psi : k \to k^\sigma \times k^\sigma`$ by

```math
\Phi(x,y) = \frac{x - \tilde i y}{2},\qquad \Psi(z) = \bigl(z + \sigma(z),\,\tilde i z + \sigma(\tilde i z)\bigr).
```

Both components of $`\Psi(z)`$ are fixed by $`\sigma`$ since $`\sigma^2 = \mathrm{id}_k`$. For $`(x,y) \in k^\sigma \times k^\sigma`$ and $`z = \Phi(x,y)`$, using $`\sigma(x) = x`$, $`\sigma(y) = y`$, $`\sigma(\tilde i) = -\tilde i`$, $`\sigma(2) = 2`$, and $`\tilde i^2 = -1`$, we obtain $`\sigma(z) = (x + \tilde i y)/2`$, $`\tilde i z = (\tilde i x + y)/2`$, and $`\sigma(\tilde i z) = (-\tilde i x + y)/2`$, so $`\Psi(\Phi(x,y)) = (x,y)`$. Conversely, for $`z \in k`$, writing $`x = z + \sigma(z)`$ and $`y = \tilde i z + \sigma(\tilde i z) = \tilde i(z - \sigma(z))`$ gives

```math
\Phi(\Psi(z)) = \frac{(z + \sigma(z)) - \tilde i^2(z - \sigma(z))}{2} = \frac{(z + \sigma(z)) + (z - \sigma(z))}{2} = z.
```

Thus $`\Phi`$ and $`\Psi`$ are mutually inverse bijections, whence $`q_w = \# k = (\# k^\sigma)^2 = r^2`$.

Moreover, $`-1`$ is not a square in $`k^\sigma`$: if $`x \in k^\sigma`$ satisfied $`x^2 = -1 = \tilde i^2`$, then $`(x - \tilde i)(x + \tilde i) = 0`$ in the field $`k`$, so $`x = \tilde i`$ or $`x = -\tilde i`$; in either case $`\sigma(x) = -x`$, whereas $`x \in k^\sigma`$ gives $`\sigma(x) = x`$, so $`2x = 0`$, contradicting $`2 \ne 0`$ and $`x^2 = -1 \ne 0`$. If $`r \equiv 1 \pmod 4`$, then $`r \ge 5`$ and $`4 \mid r - 1`$; letting $`g`$ generate the cyclic multiplicative group $`(k^\sigma)^\times`$ of order $`r - 1`$, the element $`u = g^{(r-1)/4} \in k^\sigma`$ satisfies $`(u^2)^2 = g^{r-1} = 1`$ with $`u^2 = g^{(r-1)/2} \ne 1`$, whence $`u^2 = -1`$, contradicting that $`-1`$ is not a square in $`k^\sigma`$. Since $`r`$ is odd, we conclude that $`r \equiv 3 \pmod 4`$.

Then $`r \ge 3`$ is a divisor of $`q_w = r^2`$ with $`1 < r < q_w`$, contradicting the primality of $`q_w`$. Hence $`\overline w \ne w`$, that is, $`w`$ is split.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/InertResidue.lean#L31-L32)

```lean
lemma isSplit_of_q_prime (h : w.q.Prime) :
  w.IsSplit := by grind [exists_sq_eq_q_of_inert, h.pow_eq_iff]
```
