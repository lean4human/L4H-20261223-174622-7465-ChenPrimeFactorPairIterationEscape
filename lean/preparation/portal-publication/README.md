# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can an orbit of the prime and factor pair iteration tend to infinity?

## Original statement

    For a positive integer $k$, define $F_k$ on integers $x\ge2$. If $x$ is prime, put $F_k(x)=kx+1$. If $x$ is composite, put
    $$F_k(x)=\min\{u+v:u,v\in\mathbb Z_{>0},\ uv=x\}.$$
    The same multiplier is used at every step. Write $F_k^t$ for iteration and $F_k^0(x)=x$.
    
    Do there exist a positive integer $k$ and an integer $n\ge2$ such that $F_k^t(n)$ tends to positive infinity as $t$ tends to infinity? More explicitly, the same $k$ and $n$ must satisfy
    $$\forall B\in\mathbb Z_{\ge0}\ \exists T\in\mathbb Z_{\ge0}\ \forall t\in\mathbb Z_{\ge0},\quad t\ge T\implies F_k^t(n)>B.$$

## Source or original work

    Chen Honghao proposed the second conjecture in A399797. The positive integer convention for the multiplier follows the Open Math Agents statement by thatoneguy006. Ciphore separated the two questions. YizhiJiao settled multiplier one and showed that an unbounded orbit suffices for divergence. Finding such an orbit remains open there.

## Definitions and assumptions

    The multiplier is a fixed positive integer. The start is an integer at least two. Factor pairs are positive and may have equal entries. Time starts at zero.
