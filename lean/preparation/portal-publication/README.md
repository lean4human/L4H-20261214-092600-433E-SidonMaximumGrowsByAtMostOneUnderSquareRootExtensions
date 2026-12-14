# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does the maximum Sidon set size eventually rise by at most one under square-root extensions? (Erdős Problem 155)

## Original statement

    Is it true that for every sufficiently small fixed real $\varepsilon>0$ there is a threshold $N_0$ such that every integer $N>N_0$ satisfies
    $$
    F\bigl(N+\lfloor\varepsilon\sqrt{N}\rfloor\bigr)\le F(N)+1?
    $$

## Source or original work

    Paul Erdős, Some of my forgotten problems in number theory, Hardy–Ramanujan Journal 15 (1992), 34–50. Section 2, printed page 38, equation (10) and its lead-in.

## Definitions and assumptions

    For $N\in\mathbb N$, let $F(N)$ be the maximum cardinality of a Sidon subset of $\{1,\ldots,N\}$. A set is Sidon if the sums $a+b$ with $a\le b$ and both summands in the set are pairwise distinct, including the sums $a+a$. The threshold $N_0$ is a natural number and may depend on $\varepsilon$. The notation $\lfloor x\rfloor$ denotes the greatest integer at most $x$.
