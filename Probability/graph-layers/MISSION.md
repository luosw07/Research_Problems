# Connectivity in two graph layers

Take two copies of a finite connected simple undirected graph $G$ with at least two vertices, called layers 0 and 1. Fix any subset $T$ of the base vertices. For each $x\in T$ add a permanently open edge joining its two copies. There are no other edges between layers.

Open each edge within either layer independently with probability $1/2$. Write $x_a$ for the copy of $x$ in layer $a$ and $u\leftrightarrow v$ for connection by an open path.

## Question

Is it true for all allowed choices and all distinct base vertices $x,y$ that

$$
\Pr(x_0\leftrightarrow y_0)\ \ge\ \Pr(x_0\leftrightarrow y_1)\,?
$$

Prove the statement or give a rigorous counterexample.

Give a self-contained argument. State any results you invoke precisely. Separate proved claims from unresolved steps and computational observations.
