# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does the gap between consecutive diagonal Ramsey numbers have a quadratic lower bound?

## Original statement

    Do there exist a real constant $c>0$ and a positive integer $n_0$ such that the following inequality holds for every integer $n\ge n_0$?
    $$
    R(n+1)-R(n)\ge c n^2
    $$
    
    Burr, Erdős, Faudree and Schelp give a linear lower bound for the consecutive difference. With the indexing used here, the bound recorded in Problem 812 is $R(n+1)-R(n)\ge 4n-8$ for $n\ge 2$.
    
    Erdős Problems 812 records the lower bound $R(n+2)-R(n)\gg n^{2-o(1)}$ from the triangle Ramsey lower bound discussed in Problem 165. This comparison spans two increments. In particular, for each fixed $\varepsilon>0$ there is a positive constant depending on $\varepsilon$ such that the two-step difference is at least that constant times $n^{2-\varepsilon}$ for all sufficiently large $n$.

## Source or original work

    Paul Erdős. Problems and results in combinatorial analysis and combinatorial number theory. In Graph Theory, Combinatorics, and Applications, vol. 1, Wiley, 1991, pp. 397–406.
    Erdős Problems 812 attributes the second question to this chapter and gives the question in the formulation used here.

## Definitions and assumptions

    For each positive integer $k$, let $R(k)=R(k,k)$ be the least positive integer $m$ such that every red–blue colouring of the edges of the complete graph $K_m$ contains a monochromatic copy of $K_k$.
