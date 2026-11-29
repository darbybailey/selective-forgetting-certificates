---
title: "Selective Forgetting Certificates: Exact Recognition of Affine Flats Attaining the 5V/12 Bound in Linear Four-Matching Systems"
author: "Darby Bailey McDonough"
date: "23 November 2026 · Working paper, version 1.0 (corrected file, November 2026)"
doi: "10.5281/zenodo.24490104"
lang: en-US
---

# Abstract {-}

A linear four-matching system on $V$ points consists of four partitions of the points into triples in which any two triples share at most one point. A valid binary coloring assigns both colors to every triple. An affine flat of dimension $d$ is a set of $2^d$ valid colorings described by $d$ independent binary parameters.

The sharp upper bound $d\le 5V/12$ was established in an earlier companion archive; recognition of equality was left open. This paper gives a deterministic polynomial-time algorithm that decides exact attainment of the bound, constructs an extremal flat when one exists, and counts the distinct extremal flats. Equality is literal, without rounding. Each $K_{4,4}$ block has eight points and covers 16 triples. The three-candidate limit on footprints per triple holds on inputs attaining equality; some negative controls have four candidates for a triple.

Under the promise that every satisfiable input has a valid affine flat within $O(\log V)$ dimensions of the universal bound $5V/12$, a second deterministic polynomial-time algorithm recovers a valid coloring. The algorithm repeatedly extracts small autarkies (support at most 14). On a promised YES instance at most $\lfloor 240k/7\rfloor$ triples remain; exhaustive search of the residual is then polynomial for $k=O(\log V)$. Unconditionally, a polynomial-time guarantee for any efficiently testable allowance that grows asymptotically faster than $\log V$ would give a subexponential-time algorithm for sparse 3-SAT. Under the Exponential Time Hypothesis no such guarantee exists; two 2026 preprints claim that the hypothesis is false, and if either is correct this converse rules nothing out. Whether the guarantee extends beyond $O(\log V)$ is open.

A polynomial-time procedure that excludes one false nonempty viability pattern on every batch of independent SAT branches (the Residual Exclusion Problem) remains open. That problem has a deterministic polynomial-time solution if and only if $\mathrm{P}=\mathrm{NP}$. No such algorithm is exhibited.

The exact projection of a coloring polynomial onto the Hamiltonian-cycle polynomial is unconditional and holds over every field. Only the arithmetic-circuit lower bound transferred through that projection depends on an external theorem. The recognition, search, and residual-certificate results of this paper do not use that theorem.

**Keywords:** affine flats; linear four-matching systems; exact recognition; autarky; Exponential Time Hypothesis; residual certificates; Hamiltonian-cycle polynomial.

**Mathematical and publication status.** This is a working paper. The main results combine written arguments with explicitly identified finite computations recorded in a public verification archive. The work has not been formalized in a proof assistant or independently peer reviewed. No claim of publication priority is made. The general question of $\mathrm{P}$ versus $\mathrm{NP}$ remains open. The DOI is \href{https://doi.org/10.5281/zenodo.24490104}{10.5281/zenodo.24490104}.

**Repository and archive.** The public repository is \url{https://github.com/darbybailey/selective-forgetting-certificates}, verified at commit \path{1f5d5be2044f027cc0ca17d4d94ba71054211fbf}. The companion replay archive is `Safe_Forgetting_Research_and_Replay.zip`, SHA-256 \path{5daf0ec2ba6052291f7122626b8c0d7ccc527d9c91778b87b10a67c012e609b1}. That archive contains the proofs, generators, recorded results, and both earlier companion packages cited below. Paper and documentation are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The companion code and verification harness are licensed under the MIT License.

# 1. Introduction and scope

Write $V$ for the number of points of a finite linear system of triples that admits a decomposition into four perfect matchings. Linearity means that any two distinct triples share at most one point. A *valid coloring* (equivalently, a not-all-equal assignment, or a proper bicoloring of the associated 3-uniform hypergraph) is a function from the points to $\{0,1\}$ that uses both colors on every triple. An *affine flat* of dimension $d$ is a $d$-dimensional affine subspace of $\mathrm{GF}(2)^V$ consisting entirely of valid colorings.

Darmann, Döcker, and Dorn proved that deciding whether such a system is colorable is already NP-complete [2]. The affine dimension of satisfying assignments has been studied for general CNF formulas by Frankl, Gryaznov, and Talebanfard [5]. Briquel and Koiran established algebraic hardness for general nonaffine Boolean constraint languages in characteristic different from two [1]. The present work concerns a more rigid question: how large an affine space of colorings can the system contain, and when can that maximum be recognized or used to find a single coloring?

An earlier companion package established a sharp upper bound: the dimension of any valid affine flat is at most $5V/12$, and infinitely many connected systems attain equality [A1, `next_flat`]. Recognition of exact equality was left open in that package, as was the problem of finding a coloring when a near-extremal flat is promised but not supplied.

This paper supplies those missing algorithms and records matching barriers.

**Terminology.** *Selective forgetting* means discarding part of the information carried by a search (a candidate pattern of viable branches, a branch itself, or the disagreement between separately found partial solutions) when a certificate shows that the discarded part is not needed to reach a solution. An *actor* is a deterministic procedure that receives only the input (for the compiler of Section 7, the graph's adjacency and its designated star) and must either return such an exclusion or abstain. A *reader* is the part of an actor that extracts structure from the input alone, without being given a coloring or a flat: the autarky reader of Section 5.2, or the residual reader of Section 7. The *residual* of a branch is the constraint system that remains once the branch's choices are applied. A *residual name* is a label attached to a connected component of a residual; two components receive the same name only after a verified signed variable bijection carries the clauses of one onto the clauses of the other, so equal names certify equal satisfiability. A *residual certificate* is the checkable data (residual names together with certified gluing or translation conditions) from which an actor infers that a pattern of viability bits is impossible.

1. **Exact recognition of the $5V/12$ bound.** There is a deterministic polynomial-time algorithm that decides whether a linear four-matching system attains dimension exactly $5V/12$, constructs an extremal flat when one exists, and counts the distinct extremal flats. The maximum is literal: if $5V/12$ is not an integer, the count is zero.
2. **Logarithmic search under a near-extremal promise.** If every satisfiable input is promised a flat within $O(\log V)$ dimensions of $5V/12$, a deterministic polynomial-time algorithm recovers a valid coloring (or correctly rejects under the promise). A polynomial guarantee for any efficiently testable allowance growing asymptotically faster than $\log V$ would give a subexponential-time algorithm for sparse 3-SAT. That is impossible under the Exponential Time Hypothesis [6,7], whose truth two 2026 preprints dispute [12,13] (Section 5.3).
3. **Restricted residual-certificate protocols.** On an explicit overlapping family, constant-round exchange of residual names excludes the three-way pattern “$B$ and $C$ viable and $A$ impossible,” and the protocol succeeds on the connected $11{,}645$-vertex instances of the replay archive. Independent residuals admit zero exclusions. These restricted positive results are complementary to the recognition and search theorems.

The Residual Exclusion Problem---one false nonempty pattern on every colorable seven-source compiler input---remains open. A deterministic polynomial-time solution exists if and only if $\mathrm{P}=\mathrm{NP}$: one direction is a membership-comparability reduction already established in the companion archive and belonging to the framework of Ogihara [9], and the other is immediate (Section 7.4). No such algorithm is exhibited. The actor of item 2 succeeds only on the high-dimension subclass defined by the logarithmic promise.

A separately labeled companion records an exact projection of a coloring polynomial onto the Hamiltonian-cycle polynomial, valid over every field. Only an arithmetic-circuit lower bound *transferred through* that projection depends on an external preprint [3]. The principal combinatorial theorems do not use that preprint.

Section 2 fixes notation. Section 3 recalls the sharp bound and its attaining examples. Section 4 gives the recognition and counting algorithm. Section 5 gives the logarithmic search theorem and its conditional converse. Section 6 records extensions to $r$ matchings and sharp autarky thresholds. Section 7 treats residual certificates and the open problem. Section 8 isolates the formal-polynomial companion. Section 9 documents the verification harness. Section 10 records licensing and authorship.

# 2. Preliminaries

Let $H$ be a linear 3-uniform hypergraph on a nonempty finite point set of size $V$, whose edges (called *triples* or *rows*) form four perfect matchings. Then the number of triples is $M=4V/3$. The *shadow* or *point-pair graph* has an edge for every pair contained in a triple; each point has shadow degree at most eight.

A *selected-pair graph* is obtained by choosing, in every triple, one of its three pairs. If the chosen pairs are consistently opposite throughout a valid affine flat, the selected graph is bipartite, of maximum degree four, and (by linearity) simple. Each connected component, including isolated points, contributes one independent binary phase to the solution space of the opposite-pair equations.

A *tile* or *$K_{4,4}$ block* is a complete bipartite graph with shores of four points each. In the selected-pair graph of an extremal flat, every such block arises from 16 distinct triples: each of the 16 cross-shore pairs occurs in its own triple, and that triple has exactly two block points. Those 16 triples form the *footprint* of the block. Each $K_{4,4}$ block therefore has eight points and covers 16 triples. A footprint may have several distinct realizing tiles (distinct choices of shores).

For a colorable system write $d$ for the maximum dimension of a valid affine flat and $k^*=5V/12-d$ for the *deficit* (also written $k$ when it is supplied as an allowance). All dimensions, counts, and residual sizes in the theorems below are exact.

# 3. The sharp affine bound

The following theorem is proved in the earlier three-actor archive [A1, `next_flat`]. It is restated here because the recognition algorithm depends on its equality case.

**Theorem 3.1** (Sharp bound). On a colorable linear four-matching system, the largest dimension of a flat entirely contained in the valid colorings is the maximum number of connected components, including isolated vertices, of a bipartite graph obtained by choosing one pair from each triple. That dimension is at most $5V/12$. Infinitely many connected systems attain equality.

*Proof.* On any valid flat, the two affine forms $(x_u+x_v,\,x_u+x_w)$ attached to a triple $(u,v,w)$ have affine image in $\mathrm{GF}(2)^2$ avoiding $(0,0)$. Every nonempty affine subset of the binary plane that avoids the origin lies in one of the three lines $z_1=1$, $z_2=1$, or $z_1+z_2=1$. Consequently at least one fixed pair of the three points differs throughout the flat. The converse is immediate. Choose one such pair per triple. The selected equations $x_i+x_j=1$ are consistent, so their graph is bipartite. Their common solution space contains the original flat and has one independent binary parameter per connected component. Conversely, any bipartite choice of one pair per triple yields a valid flat. This proves the characterization.

Linearity makes the $M$ selected pairs distinct. Each point belongs to four triples, so the selected graph has maximum degree at most four. In a component with $s\ge 2$ vertices the number $e$ of edges is at most $\min(\lfloor s^2/4\rfloor,2s)$. For $2\le s\le 8$, direct substitution gives $e\le 16(s-1)/7$. For $s\ge 8$ the bound $2s\le 16(s-1)/7$ suffices. Equality in $e\le 16(s-1)/7$ holds only for an isolated point or for $K_{4,4}$ (at $s=8$ one needs 16 edges, hence the complete $4{+}4$ bipartite graph). Isolated vertices contribute zero edges. Writing $c$ for the component count and summing yields
$$
\frac{4V}{3}=M\le \frac{16(V-c)}{7},\qquad\text{hence}\qquad c\le \frac{5V}{12}.
$$

For sharpness, use blocks indexed by $b\bmod t$, with points $A_{b,i}$, $B_{b,i}$, $C_{b,i}$ for $i\in\mathrm{GF}(4)$. Choose $\omega$ with $\omega^2=\omega+1$. For each $s\in\mathrm{GF}(4)$, place in matching $s$ all triples
$$
\bigl(A_{b,i},\, B_{b,i+s},\, C_{b+[s=1],\,i+\omega s}\bigr).
$$
These are four perfect matchings, and the system is connected, including when $t=1$. Choose one free phase for all $A$ within each block, its complement for all $B$ within that block, and independent bits for all $4t$ points $C$. This exhibits dimension $5t$ at $V=12t$. In particular the cases $V=12,24,60,300,600$ have dimensions $5,10,25,125,250$.

# 4. Exact recognition and counting

**Theorem 4.1** (Exact recognition). There is a deterministic polynomial-time algorithm that, given a linear four-matching system, decides whether a valid affine flat of dimension exactly $5V/12$ exists, constructs such a flat if one exists, and computes the number of distinct extremal flats. Equality is literal, without rounding.

The argument below follows the working proof in `code/overlap/RECOGNITION.md` of the companion archive.

## 4.1. From equality to exact cover

At equality the selected-pair graph consists of $K_{4,4}$ blocks and isolated points. Each eight-point block consumes all four incidences of each of its points, and its 16 triples form its footprint. Choosing one pair per triple at equality is precisely covering the triples exactly once by such footprints. Conversely, disjoint footprints force disjoint selected point sets, because each selected point uses its entire row neighborhood. Choose any one witnessing tile per chosen footprint. The selected components are $K_{4,4}$ blocks and isolated points. Their opposite-pair equations specify the extremal flat: one phase per block and one free bit per isolated point. There are $M/16=V/12$ blocks and $V-8(V/12)=V/3$ isolated points, hence dimension $5V/12$.

In an extremal flat the third point of any row varies independently of its two active neighbors, so that row has exactly one identically opposite pair. Thus a sharp flat determines all selected pairs uniquely, and the number of sharp flats equals the sum, over exact footprint covers, of the product of the numbers of distinct tile realizations of their constituent footprints.

All tiles can be listed from the input in polynomial time, and their number is linear. At a point $p$ on one shore choose the opposite point in each of its four rows (16 choices). The four resulting points have at most eight common neighbors. Enumerate three further common neighbors to accompany $p$, testing that the 16 pairs belong to 16 distinct rows. Enumerate $p$ and discard duplicate footprints, keeping one witness.

## 4.2. At most three footprints per row at equality

Fix any exact solution. Call its selected tiles *old*, its selected points *active*, and its remaining points *free*. Every row $(a,b,z)$ has its two active members $a,b$ on opposite shores of the same old tile $F$ and its unique free member $z$. An active point needs all four incident rows for its four selected edges, so a third member of a row cannot itself be active. No two free points are adjacent in the point shadow.

**Lemma 4.2.** Every admissible tile either is old or has one shore $U$ consisting entirely of free points and its other shore consisting entirely of active points $v$ with $U(v)=U$, where $U(v)$ denotes the four distinct free neighbors of an active point $v$. The footprint of the latter tile is uniquely determined by $U$: it consists of the 16 rows through $U$. Different free quadruples give different footprints, since each row has a unique free point.

If all eight vertices are active, connectivity and the old active shadow force the old tile. Any free vertices in an alternative must lie on the same shore because free points are mutually nonadjacent. A mixed shore containing both a free point and an active point leads to a repeated row, contradicting 16 distinct rows. The stated description follows.

Thus each row $(a,b,z)$ occurs in at most three distinct footprints: the old footprint $F$, the potential footprint determined by $U(a)$, and the potential footprint determined by $U(b)$. Necessity holds regardless of which other tiles one might select. In particular, rejecting any raw row frequency above three is sound once duplicate footprints have been merged. This three-candidate limit holds on inputs attaining equality. Some negative controls have four candidates for a triple; those inputs are rejected at this step and are not equality instances.

## 4.3. Elimination and a connected dichotomy

Let $C(r)$ be the set of still eligible footprints at row $r$. Reject an empty $C(r)$. Whenever two rows have nonempty option sets $C(s)$ strictly contained in $C(r)$, delete every footprint in $C(r)\setminus C(s)$ globally. This preserves all solutions because exactly one option in $C(s)$ must be chosen. Iterate to a fixed point.

In a YES component, whenever $r=(a,b,z)$ still has three options they must be $F$, $U(a)$ and $U(b)$, all distinct. After elimination a row adjacent to $r$ can have neither one option nor two: two would be a proper subset of $C(r)$. Adjacency through points connects the row component. Thus at a fixed point a connected YES component has either all frequencies at most two or all frequencies exactly three.

## 4.4. A homogeneous component has at most 64 rows

Assume a YES component has exactly three options at every row after elimination. For any still eligible footprint $H$ its rows can be arranged in a $4\times 4$ grid, with the two shores of its tile as row and column indices. Consider states consisting of a row together with an ordering of its three distinct labels. A move of a given type travels across the unique original point whose pair fixes the other two ordered labels.

Consecutive moves of distinct types preserve the third labeled footprint and can be interchanged by taking the opposite corner of their common grid rectangle. Consecutive moves of a single type collapse to one move. Bubble-sort any finite word in the move types and then collapse consecutive equal types. Every reachable ordered state is therefore reachable by at most one move of each type in order $1,2,3$. Allowing stays, there are at most $4^3=64$ possibilities. Starting from one ordered row, every row in the connected component is the projection of a reachable state. The component therefore has at most 64 rows, and at most 12 distinct eligible footprints, since each footprint has 16 rows and each row three labels.

## 4.5. The algorithm and the counting corollary

Handle row-connected components independently. Reject an empty row option or any initial row with more than three distinct options. Perform subset elimination. A mixed region with both a three-option and a lower-frequency row is impossible in a connected YES component. If all frequencies are at most two, a row with one option forces that footprint true; a row with two options imposes that their two Boolean selection bits have XOR one. Solve these pinned parity equations. If all rows have three options, reject any component larger than 64 rows. In every other homogeneous three-option component enumerate at most $2^{12}$ choices of footprints. Accept exactly on a partition, and recover the affine flat from selected tile witnesses. On a NO instance there is no risk of a false acceptance because a returned exact partition is directly verifiable. This is a deterministic polynomial-time search and decision algorithm.

**Counting.** Give each distinct footprint a positive integer weight equal to the number of its distinct witnessing tiles (the two shores are unordered). Each feasible footprint selection contributes the product of the selected weights. For two-option components a connected parity-constraint graph has at most two choices, including singleton pins. Sum the associated products and multiply over parity components. For homogeneous three-option components use the same weighted sum over at most $2^{12}$ choices. Different row components multiply. The total has polynomial bit length. The proof concerns exact equality and applies with zero count whenever $5V/12$ is not integral.

**Sharp finite size.** The bound 64 cannot be decreased. Take points $A(i,j)$, $B(j,k)$, $C(k,i)$ for $i,j,k$ in the field of four elements, and take the 64 rows $(A(i,j),B(j,k),C(k,i))$, grouped by $s=i+j+k$. Every group is a perfect matching and the rows are linear. The 12 footprints are the coordinate planes, and exactly three tilings partition the graph by fixing one of the three coordinates. Every row has three options and all 64 belong to a single connected component. This is the 48-point, 64-row cube (three extremal flats of dimension $20=5\cdot 48/12$).

The input is the four-matching triple system. A negative answer leaves ordinary two-colorability open. The known NP-completeness for a sublinear additive tolerance [A1, `next_flat`] concerns a different threshold: deciding whether a connected system has a flat of dimension at least $\lceil 5V/12-\sqrt{V}\rceil$ is NP-complete.

# 5. Logarithmic search under a near-extremal promise

**Theorem 5.1** (Logarithmic search). Let $k\ge 0$ be an integer. The input is a linear four-matching system together with the allowance $k$, promised either to be uncolorable or to possess a valid affine flat of dimension at least $5V/12-k$. There is a deterministic algorithm that, on every promised input, returns a checked valid coloring or correctly reports that the YES promise fails. Its running time is $2^{\lfloor 240k/7\rfloor}$ times a polynomial in $V$, and is therefore polynomial when $k=O(\log V)$. Autarky elimination is classical [8].

The input does not include a flat. A returned coloring on an unpromised input still proves satisfiability. An oversized residual excludes only the promised large flat, not unsatisfiability off the promise.

## 5.1. Residual estimate

Fix a maximizing flat for the analysis only. From every triple select a pair that has opposite colors on the entire flat. The selected graph is bipartite, of degree at most four. The number $c$ of its components equals the dimension $d$ of a satisfying flat containing the chosen maximizer. Each component with $s$ points and $e$ edges has nonnegative surplus $q=16(s-1)-7e$, with equality only for an isolate or $K_{4,4}$. There are $4V/3$ edges, so $\sum q=16k^*$.

Call a component *exposed* (or *good*) when it is four-regular and has at most 14 points. Giving its two shores opposite colors satisfies every triple touching any of its points, since all four incident triples of each point already use a selected pair in that component. This assignment is an autarky. On every other component $e\le 15(s-1)/7$: for $2\le s\le 7$ use $e\le\lfloor s^2/4\rfloor\le 2(s-1)$; for an unsaturated component of size 8 through 14 use $e\le 2s-1$; for $s\ge 15$ use $e\le 2s$. The same inequality holds for an isolate. Thus $7e\le 15q$ on all components that were not exposed.

## 5.2. The reader

Search for any partial coloring of at most 14 points such that every touched triple already contains two oppositely assigned points. Delete its touched triples and record the assignment. Repeat until none exists. For fixed bound 14 this search is polynomial: at a root give the point color zero by complement symmetry; when a touched triple has just one color so far, try giving the opposite color to each of its at most two remaining points, up to 14 assignments.

Any surviving triple of an exposed component would admit its old shore assignment restricted to points that still occur, contradicting exhaustion, regardless of which earlier autarkies the reader chose. Thus every surviving row comes from the other components, and the residual has at most $\lfloor 240k^*/7\rfloor$ triples. No flat or component certificate enters the algorithm.

If $7R>240k$ for $R$ residual rows, reject as outside the YES promise. Otherwise choose an anchor in each residual row and try the two ways to give one other point the opposite color. A set of such choices is consistent precisely when its pairs form a bipartite graph. Any satisfying coloring supplies at least one of the two ways per row. Use the recorded autarkies to extend a witness. The worst-case time, including uncolorable instances, is $2^{\lfloor 240k/7\rfloor}$ times a polynomial in $V$.

## 5.3. Beyond the logarithmic allowance

**Theorem 5.2** (Subexponential converse). Let $h(V)$ be a nonnegative computable allowance with $h(V)/\log V\to\infty$, such that testing $h(V)\ge a$ for an integer $a$ takes polynomial time in $V$. If a polynomial-time algorithm separated all uncolorable systems from satisfiable systems with $k^*\le h(V)$, then 3-SAT on formulas with $m$ clauses would be decidable in time $2^{o(m)}$.

The theorem is unconditional. If the Exponential Time Hypothesis holds, in its sparse form [6,7], 3-SAT has no $2^{o(m)}$-time algorithm, and therefore no such separating algorithm exists. Since October 2026 two preprints, each accompanied by a Lean formalization, claim that the hypothesis is false: OpenAI [12] and Claude (Anthropic) [13] each give a deterministic algorithm that counts the satisfying assignments of a 3-CNF in subexponential time. Neither has been independently peer reviewed. If either claim is correct, 3-SAT already has $2^{o(m)}$-time algorithms and Theorem 5.2 rules nothing out. The forward guarantee of Theorem 5.1 is unconditional for $h(V)=O(\log V)$; this paper does not show that it extends further.

The reduction uses the source 3-CNF encoding and connected padding of the earlier archive [A1, `next_flat` and `frontier2_near`]. A formula of $m$ nonempty clauses yields a connected core of $V=324m$ points. A satisfying formula gives a flat of dimension $2V/9+1$. Attach $t$ extremal 12-point blocks by exchanging the third point of a redundant row with one in the padding. The resulting connected input has $N=V+12t$. On YES its deficit $k^*$ is at most $5V/12-2V/9-1=63m-1$, independently of $t$. On NO, even deleting the redundant row leaves the core unsatisfiable.

Starting with $t=1$, double until $h(324m+12t)\ge 63m$. For every fixed $\varepsilon>0$, any sufficiently large $t$ of order $2^{\varepsilon m}$ succeeds because $h(V)/\log V\to\infty$. Consequently the first successful $t$ is $2^{o(m)}$. The graph construction, allowance tests, and hypothetical algorithm take $2^{o(m)}$ time in total, which proves the theorem. The sparse form of ETH [7] would exclude such an algorithm; a lower bound obtained this way is conditional on ETH and is distinct from polynomial-reduction NP-hardness. Directly taking $k=63m$ and $t=1$ likewise shows that an algorithm running in $2^{o(k)}\mathrm{poly}(N)$ time, uniformly in $k$, would decide 3-SAT in $2^{o(m)}$ time.

The same padding, under the promise that every viable source in the seven-source construction of Section 7 has logarithmic affine deficit, lets the reader of Theorem 5.1 compute all seven viability bits in polynomial time and therefore supply a false nonempty three-bit pattern. A uniform exclusion for seven explicit independent sources under any allowance growing faster than $\log V$ would likewise decide 3-SAT in $2^{o(m)}$ time, which contradicts ETH if ETH holds. It offers no obstruction to $\mathrm{P}=\mathrm{NP}$ in the absence of that hypothesis, and none at all if the claims of [12,13] are correct.

**Open question 5.3.** Is there an allowance $h(V)$ with $h(V)/\log V\to\infty$ for which a deterministic polynomial-time algorithm returns a valid coloring on every input promised a valid affine flat of dimension at least $5V/12-h(V)$?

# 6. Extensions: more matchings and autarky thresholds

## 6.1. Every number of matchings

**Theorem 6.1.** Let $r\ge 2$, and let $H$ be a linear 3-uniform $r$-regular hypergraph on $N$ vertices. The dimension of any valid affine flat is at most $(r+1)N/(3r)$. For each $r$, infinitely many connected examples attain the bound and have an explicit resolution into $r$ perfect matchings. At $r=4$ this is the bound $5N/12$.

The proof is the natural degree-$r$ extension of Theorem 3.1: selected graphs have maximum degree $r$, and a nontrivial component satisfies $e_s\le r^2(s-1)/(2r-1)$, with equality only for $K_{r,r}$ [companion `general_r`]. The possible orders at equality are exactly $N=3rt$ for positive integers $t$, except the two pairs $(r,t)=(2,1)$ and $(6,1)$. For $t\ge 2$ an explicit block construction attains the bound. For $t=1$, equality is equivalent to a pair of orthogonal Latin squares of order $r$. Bose, Shrikhande, and Parker proved existence of an orthogonal pair at all orders $r>6$ [4]; orders 3, 4, and 5 admit the finite-field construction; order 2 fails by inspection and order 6 by the classical nonexistence theorem [10]. Recognition and counting extend to $r$-regular linear triples in $2^{O(r)}$ times a polynomial in $N$, even without the partitions supplied.

## 6.2. Sharp autarky thresholds

A partial two-coloring is an autarky if every triple touching its assigned points already contains two oppositely assigned points. The following thresholds are proved in `code/stability/PROOF.md`.

- A flat of dimension strictly greater than $2V/5$ implies that a $K_{4,4}$ component exists; its eight vertices form a constant-size autarky. A connected 15-point example of dimension $6=\lfloor 5\cdot 15/12\rfloor$ has no $K_{4,4}$ and shows that this threshold is sharp.
- If $d>17V/45$, the system has an autarky on at most 14 points, found in polynomial time. For every fixed support cap $h\ge 14$, the constant $17/45$ is sharp even on connected systems, by a high-girth covering construction. The same construction attains residual size $\lfloor 240\delta/7\rfloor$ with $\delta=7V/180$.

These statements concern the size of an overwrite. They complement, and do not replace, the promise algorithm of Theorem 5.1.

# 7. Residual certificates and the Residual Exclusion Problem

## 7.1. An explicit three-way family

Write $F,G,H,I$ for Boolean pieces and $f,g,h,i$ for their satisfiability. With $A=f\wedge g$, $B=f\wedge h$, and $C=g\wedge i$, exactly seven of the eight viability masks occur. The missing mask is 6: $B$ and $C$ viable and $A$ impossible. On this explicit overlapping family, constant-round exchange of residual names excludes that pattern, and the same protocol abstains on matched controls in which mask 6 becomes true. The logical implication allows arbitrary SAT payloads, provided component identities and the gluing property are certified [companion `gluing`; A1].

The replay archive runs the connected residual actor on all 16 hidden-status cases and on a matched control, each a connected graph with $11{,}645$ vertices and $21{,}060$ edges. Mask 6 is excluded in all 16 cases; in the control, where mask 6 is true, the reader abstains [A1, `next_ternary`; companion `gluing`]. These are the largest runs of this experiment that the archive reproduces.

## 7.2. What may be forgotten

Let $F$ and $G$ be Boolean constraint systems with exactly $k$ boundary variables in common. Write $S$ and $T$ for their sets of boundary vectors in $V=\mathrm{GF}(2)^k$, and let $U,W$ be certified translation subspaces preserving $S$ and $T$ respectively. Put $Q=V/(U+W)$.

**Theorem 7.1** (Interface quotient). $F$ and $G$ have a common completion if and only if the images of $S$ and $T$ in $Q$ intersect. Given witnesses in the same quotient class and lifts of the basis flips, the witnesses can be aligned in polynomial time.

If $U+W$ spans the whole boundary, any pair of separate witnesses can be joined: disagreements in that span can safely be forgotten. If a single residual bit remains, deciding joint satisfiability of two individually satisfiable width-three systems, even with explicit separate witnesses and no certified flip of the shared bit, is NP-complete [companion `gluing`]. Thus one unresolved residual bit can already encode SAT when only separate witnesses are supplied.

## 7.3. Matching barriers

One matching barrier follows from the closure characterization of the companion archive [A1, `next_ternary`]: when each branch has only private components, every nonempty pattern of viability bits can occur, so residual-name exchange admits zero exclusions. Other barriers noted during development, concerning four-way dependencies, message size, and bounded exchange depth, are not supported by programs or written proofs in the replay archive and are not claimed here.

This restricted positive result and barrier are complementary to Theorems 4.1 and 5.1.

## 7.4. The open problem

In the *seven-source compiler*, seven SAT completion questions are labeled $1$ through $7$. For each query bit $b$ one compiles the OR of the labels with bit $b$ set. The three answers are encoded at a *designated star*, a set of four marked vertices of the compiled graph at which the candidate pairings are encoded; together they return the bitwise OR of all viable labels, the *true pattern*. A viable source is a partial assignment that can still be completed.

**Residual Exclusion Problem.** Given a colorable instance of the seven-source compiler, output one false nonempty pattern among the seven candidates. Is there a deterministic polynomial-time algorithm?

At most one of the seven nonempty patterns is true, so a false one always exists and the problem never calls for reporting that none exists.

**Proposition 7.2.** The Residual Exclusion Problem has a deterministic polynomial-time algorithm if and only if $\mathrm{P}=\mathrm{NP}$.

*Proof.* Suppose such an algorithm exists. If precisely one label is viable, its label is the true pattern and a false nonzero answer names a dead label. If several are viable, deleting any one label leaves a survivor. If none is viable, a syntactically valid default is harmless. Keeping at most six prefixes between variable splits and checking the remaining assignments therefore decides SAT in polynomial time. Hence $\mathrm{P}=\mathrm{NP}$. This is a concrete membership-comparability reduction [A1, `next_priority` and `gluing`], in the framework of Ogihara [9]. Conversely, suppose $\mathrm{P}=\mathrm{NP}$. Each of the three bits asks whether some viable source carries a label with that bit set, which is an NP question, so the true pattern can be computed in deterministic polynomial time. Any nonzero mask different from it (at least six remain) is a correct output. $\square$

No such polynomial-time algorithm is exhibited. The reader of Theorem 5.1 resolves all seven explicit sources only under the additional promise that every satisfiable source has logarithmic affine deficit. The ordinary independent-input compiler imposes no such promise. In that uniform setting, a rule giving one safe exclusion on every colorable input remains open.

# 8. A formal-polynomial companion

The results of Sections 3--7 do not depend on any arithmetic-circuit lower bound. The following companion is recorded separately so that the principal claims remain independent of an external preprint.

Let $Z_H(w)$ be the coloring polynomial of a linear four-matching system $H$, summing, over valid colorings $b$, the product of a formal literal weight $w_{i,b_i}$ at each point. An explicitly constructible polynomial-size family $H_m$ admits the directed Hamiltonian-cycle polynomial $\mathrm{HC}_m$ as a projection of $Z_{H_m}$ over every field: each formal literal weight is replaced by $0$, $1$, or one edge indeterminate, and each directed cycle appears with coefficient one [A2, `projection`]. The identity is a formal polynomial identity over the integers and therefore survives every field specialization, including characteristics two and three. Since $\mathrm{HC}$ is VNP-complete under $p$-projections over all fields [11], the family $Z_{H_m}$ is VNP-complete as well. Every unweighted $H_m$ is colorable, with an explicit coloring from the cycle $0\to 1\to\cdots\to m-1\to 0$. A Boolean procedure that selects a single viable branch is a different object from an arithmetic circuit compiling all weights.

The November 23, 2026, version 1 preprint *VP $\neq$ VNP over every field* states an approximation claim as Theorem 1.4, in a model that allows constants in the Laurent series field $K((\varepsilon))$ and requires a final output $F+\varepsilon R$ with $R$ a polynomial in the ordinary circuit variables and coefficients in $K[[\varepsilon]]$ [3]. The source describes the paper and its Lean formalization as human-unreviewed at release. The present work inspected the statement and the projection reduction and did not rebuild the external Lean development.

**Conditional transfer.** If an $L$-gate circuit computes the coloring polynomial plus $\varepsilon$ times a regular error, the same weight substitution produces $\mathrm{HC}$ plus $\varepsilon$ times the substituted error, with no increase in gate count. Therefore Theorem 1.4 of that preprint, *if upheld*, transfers its superpolynomial arithmetic bound to formal border approximation of the coloring polynomial along the family $H_m$. This argument is projection monotonicity of border complexity. It does not bound additive or relative numerical approximation at selected real arguments, randomized Boolean witness-finding, or the seven-tag actor of Section 7. The exact projection itself is unconditional.

An explicit deformation, substituting a common new variable $t$ for every previously zero vertex weight, gives a closed formula whose constant term is $\mathrm{HC}$ over every field and requires no external lower bound [companion `border`].

# 9. Experiments and reproducibility

All algorithms take explicit finite input. The tests generate this input deterministically. No third-party solver, network access, or numerical approximation is required. From a clone of the repository, using Python 3.10 or later,
```
python3 code/verify.py
```
reruns 12 new suites and compares their output with the recorded JSON. The optional flag `--prior` also extracts and replays the 18 three-actor suites and the six weighted-coloring suites, after checking the SHA-256 digests of the two bundled prior archives.

A fresh public clone of commit \path{1f5d5be2044f027cc0ca17d4d94ba71054211fbf} passed all 36 suites and reproduced both headline recognition cases: one extremal flat of dimension 125 on the 300-point connected extremizer, and three extremal flats of dimension 20 on the 48-point cube. An independent exact-cover oracle agreed with the recognizer on 197 new inputs, including 105 negatives. Observed positive counts were 1, 2, 3, 9, and 27.

Additional recorded controls include: a connected 48-point decoy with five locally admissible footprints but a unique exact cover; full degree-four checks on 60 sampled 12-point inputs (57 with zero extremal flats and three with three); peeling recovery of 300-point extremals in 25--26 steps; a 33-point affirmative case and a connected 69-point mixture leaving 44 residual triples; and a 3,015-point instance of dimension 1,139 on which every autarky of support at most 14 fails, while an eight-point subgraph reader recovers a full flat. Connected extremizers of sizes 12, 24, 60, 300, and 600 were recognized, the last with dimension 250. These finite checks exercise implementations and sharpness cases. The complexity statements follow from the written proofs.

The companion archive `Safe_Forgetting_Research_and_Replay.zip` (SHA-256 \path{5daf0ec2ba6052291f7122626b8c0d7ccc527d9c91778b87b10a67c012e609b1}) contains the new proofs and tests together with unchanged copies of the two preceding packages:

- `prior/Three_Actors_Proofs_and_Experiments.zip`, SHA-256 \path{22600b1fe9aafa484b895cc87c3fb2d4c059650be377a1fe84d698c62c12baa0};
- `prior/Weighted_Colorings_Proofs_and_Tests.zip`, SHA-256 \path{c75887e56a2618f144b583eba85ea35fea053a683f608e741a86a41f5fba4d25}.

A checksum list for all 43 payload files of the companion archive is `code/SHA256SUMS.txt` in the repository.

# 10. Licensing, contributions, and AI assistance

Paper and documentation are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Companion code and the verification harness are licensed under the MIT License. Copyright (c) 2026 Darby Bailey McDonough.

Darby Bailey McDonough supplied the research direction, hypotheses, construction goals, and review of the written arguments and recorded computations. This manuscript was prepared with AI assistance, including mathematical exposition, software development, verification, and document preparation, under that direction. AI systems are not authors or independent peer reviewers. The named human author retains responsibility for the text, the proofs, the accompanying software, and any eventual submission. The November 2026 corrections to this file (title, Theorem 5.2, Sections 7.1, 7.3 and 7.4, and definitions) followed a review of the published record by Claude (Anthropic) and were drafted with Grok (xAI) assistance.

# References

[1] I. Briquel and P. Koiran, *A Dichotomy Theorem for Polynomial Evaluation*, arXiv:0902.2300, 2009.

[2] A. Darmann, J. Döcker, and B. Dorn, *An even simpler hard variant of Not-All-Equal 3-SAT*, arXiv:2412.03395, 2024; latest version 11 November 2026.

[3] Anthropic, *VP $\neq$ VNP over every field*, preprint, 23 November 2026, version 1, Theorem 1.4. Available at [https://hexagonmath.org/2611.00954v1](https://hexagonmath.org/2611.00954v1) and [https://www.alphaxiv.org/abs/2611.vp-vnp-arithmetic-lower-bounds.pdf](https://www.alphaxiv.org/abs/2611.vp-vnp-arithmetic-lower-bounds.pdf). Formal Lean development: [https://github.com/anthropics/formal-math/tree/main/vp-vnp](https://github.com/anthropics/formal-math/tree/main/vp-vnp). The source describes the paper and proof as human-unreviewed at release. Cited only for the conditional transfer in Section 8.

[4] R. C. Bose, S. S. Shrikhande, and E. T. Parker, *Further Results on the Construction of Mutually Orthogonal Latin Squares and the Falsity of Euler's Conjecture*, Canadian Journal of Mathematics 12 (1960), 189--203. [https://doi.org/10.4153/CJM-1960-016-5](https://doi.org/10.4153/CJM-1960-016-5).

[5] P. Frankl, S. Gryaznov, and N. Talebanfard, *A Variant of the VC-Dimension with Applications to Depth-3 Circuits*, in *13th Innovations in Theoretical Computer Science Conference (ITCS 2022)*, LIPIcs 215 (2022), 72:1--72:19. [https://doi.org/10.4230/LIPIcs.ITCS.2022.72](https://doi.org/10.4230/LIPIcs.ITCS.2022.72).

[6] R. Impagliazzo and R. Paturi, *On the Complexity of $k$-SAT*, Journal of Computer and System Sciences 62 (2001), 367--375. [https://doi.org/10.1006/jcss.2000.1727](https://doi.org/10.1006/jcss.2000.1727).

[7] R. Impagliazzo, R. Paturi, and F. Zane, *Which Problems Have Strongly Exponential Complexity?*, Journal of Computer and System Sciences 63 (2001), 512--530. [https://doi.org/10.1006/jcss.2001.1774](https://doi.org/10.1006/jcss.2001.1774).

[8] O. Kullmann, *Investigations on autark assignments*, Discrete Applied Mathematics 107 (2000), 99--137. [https://doi.org/10.1016/S0166-218X(00)00262-6](https://doi.org/10.1016/S0166-218X(00)00262-6).

[9] M. Ogihara, *Polynomial-Time Membership Comparable Sets*, SIAM Journal on Computing 24 (1995), 1068--1081. [https://doi.org/10.1137/S0097539793258131](https://doi.org/10.1137/S0097539793258131).

[10] D. R. Stinson, *A Short Proof of the Nonexistence of a Pair of Orthogonal Latin Squares of Order Six*, Journal of Combinatorial Theory, Series A 36 (1984), 373--376. [https://doi.org/10.1016/0097-3165(84)90044-X](https://doi.org/10.1016/0097-3165(84)90044-X).

[11] L. G. Valiant, *Completeness classes in algebra*, in *Proceedings of the 11th Annual ACM Symposium on Theory of Computing (STOC)*, 1979, pp. 249--261. [https://doi.org/10.1145/800135.804419](https://doi.org/10.1145/800135.804419).

[12] OpenAI, *The Exponential Time Hypothesis is False*, preprint, 17 October 2026, revised 25 October 2026. [https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf](https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf). Lean formalization scope: [https://github.com/openai/math/blob/main/lean/docs/378.md](https://github.com/openai/math/blob/main/lean/docs/378.md). Not independently peer reviewed.

[13] Claude (Anthropic), *A $2^{o(n)}$ Time Algorithm for 3-SAT*, preprint, 26 October 2026; Hexagon 2610.00577v1, 27 October 2026. [https://hexagonmath.org/2610.00577v1](https://hexagonmath.org/2610.00577v1). Formalized in Lean 4 according to the source. Not independently peer reviewed.

[A1] D. B. McDonough, *Three Actors and One False Pattern*, companion archive `Three_Actors_Proofs_and_Experiments.zip`, 23 November 2026, SHA-256 \path{22600b1fe9aafa484b895cc87c3fb2d4c059650be377a1fe84d698c62c12baa0}. Bundled in [C]. Includes the sharp $5V/12$ bound and the membership-comparability reduction (`next_flat`, `next_priority`, `frontier2_near`).

[A2] D. B. McDonough, *Weighted Colorings and One Safe Choice*, companion archive `Weighted_Colorings_Proofs_and_Tests.zip`, 23 November 2026, SHA-256 \path{c75887e56a2618f144b583eba85ea35fea053a683f608e741a86a41f5fba4d25}. Bundled in [C]. Includes the exact Hamiltonian-cycle projection (`projection`).

[C] D. B. McDonough, *Safe Forgetting Research and Replay*, companion archive `Safe_Forgetting_Research_and_Replay.zip`, 23 November 2026, SHA-256 \path{5daf0ec2ba6052291f7122626b8c0d7ccc527d9c91778b87b10a67c012e609b1}. \mbox{Public} tree: [https://github.com/darbybailey/selective-forgetting-certificates](https://github.com/darbybailey/selective-forgetting-certificates), commit \path{1f5d5be2044f027cc0ca17d4d94ba71054211fbf}.
