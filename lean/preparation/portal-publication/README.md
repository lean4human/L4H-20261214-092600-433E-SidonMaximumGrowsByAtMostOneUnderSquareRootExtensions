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

## Source attribution

Authors: Paul Erdős

Location: Some of my forgotten problems in number theory, section 2, printed page 38 (PDF page 6), equation (10) and its lead-in.

Paul Erdős proposed the explicitly rounded square-root extension in 1992. In 1994 Erdős, Sárközy and Sós restated it in the final sentence of Problem 4, and Erdős gave the strict square-root range in equation (5) of his Mathematica Pannonica paper.

Previous manuscript commit: `726f01ceede906abb594c802addcc1a6e113ca6f`

## 中文题名

区间延长平方根量级后，最大西东集的基数最终至多增加一吗？（埃尔德什第 155 题）

## 中文题面

对每个固定且充分小的正实数 $\varepsilon$，是否存在阈值 $N_0$，使每个满足 $N>N_0$ 的整数 $N$ 都有
$$
F\bigl(N+\lfloor\varepsilon\sqrt{N}\rfloor\bigr)\le F(N)+1?
$$

## 中文假设

对 $N\in\mathbb N$，令 $F(N)$ 为 $\{1,\ldots,N\}$ 的西东子集的最大基数。若一个集合中满足 $a\le b$ 的所有二元组给出的和 $a+b$ 两两不同，则称它为西东集，其中允许 $a=b$。阈值 $N_0$ 为自然数，可以依赖于 $\varepsilon$。$\lfloor x\rfloor$ 表示不超过 $x$ 的最大整数。

## 中文来源说明

保罗·埃尔德什，《我遗忘的一些数论问题》，Hardy–Ramanujan Journal 第 15 卷（1992 年），第 34–50 页。第 2 节印本第 38 页第（10）式及其引导句。
