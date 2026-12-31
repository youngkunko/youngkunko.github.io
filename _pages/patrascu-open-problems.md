---
permalink: /patrascu-open-problems/
title: "Mihai Pătrașcu's Open Problems"
excerpt: "The five open problems from Mikkel Thorup's obituary of Mihai Pătrașcu, with context and current status."
author_profile: true
---

**Status at a glance**

<table class="status-table">
<thead><tr><th>#</th><th>Problem</th><th>Status (Dec 2026)</th></tr></thead>
<tbody>
<tr class="st-resolved"><td><a href="#problem-1">1</a></td><td><a href="#problem-1">Deterministic dictionaries</a></td><td><span class="st-badge">✓ Resolved*</span> Constant time ruled out. Tight doubly logarithmic bound (preprints).</td></tr>
<tr class="st-early"><td><a href="#problem-2">2</a></td><td><a href="#problem-2">The multiphase problem</a></td><td><span class="st-badge">↗ Early progress</span> Open; polylogarithmic bounds only</td></tr>
<tr class="st-open"><td><a href="#problem-3">3</a></td><td><a href="#problem-3">Set intersection</a></td><td><span class="st-badge">○ Open</span> Only a strong form refuted (Dec 2026 preprint)</td></tr>
<tr class="st-resolved"><td><a href="#problem-4">4</a></td><td><a href="#problem-4">Dynamic 2D range counting</a></td><td><span class="st-badge">✓ Resolved*</span> Tight bound proved (Dec 2026 preprint)</td></tr>
<tr class="st-resolved"><td><a href="#problem-5">5</a></td><td><a href="#problem-5">Succinct dictionaries</a></td><td><span class="st-badge">✓ Resolved</span> The Succincter bound has been beaten</td></tr>
</tbody>
</table>

<span class="ai-note">Green: resolved. Amber: early progress. Grey: open. *Pending peer review.</span>

*Last updated: December 31, 2026. This page is kept for educational and public engagement purposes. Corrections and pointers to new results are very welcome.*

Who was Mihai Pătrașcu?
------

[Mihai Pătrașcu](https://people.csail.mit.edu/mip/) (1982–2012) was a Romanian-American computer scientist who did his PhD at MIT with Erik Demaine and then joined AT&T Labs. In a career of barely a decade he changed how we understand the **limits of data structures**: how fast a computer can answer questions about data it has stored, and how much memory it needs to do so. He died of brain cancer on June 5, 2012, at the age of 29.

Shortly after, his close collaborator Mikkel Thorup wrote an obituary that ends with five open problems that the two of them discussed in Mihai's last weeks:

> Mikkel Thorup. *Mihai Pătrașcu: Obituary and Open Problems.* [SIGACT News 44(1), 2013](https://dl.acm.org/doi/10.1145/2447712.2447737); also in the [Bulletin of the EATCS](http://bulletin.eatcs.org/index.php/beatcs/article/view/22).

Thorup lists the problems in the order he considered most significant. Below, each problem is restated in plain terms (please read the original for the precise wording), followed by what has happened since.

**A few terms.** A *dictionary* stores a set of keys and answers "is $$x$$ in the set?". A *dynamic* data structure supports updates (insertions, deletions) as well as queries. Lower bounds are usually proved in the *cell-probe model*, where we count only how many memory cells a data structure reads or writes, and computation is free. This makes the lower bounds very robust: they hold for any algorithm on a real computer. $$\lg$$ denotes $$\log_2$$, and $$\tilde{\Omega}$$ hides $$\lg\lg n$$ factors.

**AI contributions.** Where the disclosure permits, recent results are scored on [Bruno Loff's scale for STOC 2027 submissions](https://brunoloff.github.io/assets/stoc2027-report.html), based on what its own paper discloses: <span class="ai-tag ai-0">AI 0 · No AI</span> <span class="ai-tag ai-1">AI 1 · Limited assistance</span> <span class="ai-tag ai-2">AI 2 · Some lemma ideas</span> <span class="ai-tag ai-3">AI 3 · Main ideas</span> <span class="ai-tag ai-4">AI 4 · AI solution</span> <span class="ai-tag ai-5">AI 5 · AI-written paper</span>. Results from before 2022 predate AI research assistants and carry no score. A paper with no AI statement (checked December 2026) scores 0. A paper that reports AI use without saying how much gets <span class="ai-tag ai-x">AI use disclosed, extent not stated</span> instead of a score. Hover over a tag for details.



Problem 1: Deterministic dictionaries
------
{: #problem-1 .problem-h .st-resolved}

**The question.** Is there a *deterministic* dictionary that uses linear space and supports both lookups and updates in worst-case constant time? Thorup expected the answer to be no, but noted that proving it seemed hard.

**Why it matters.** With randomization (hashing), linear space and constant expected time per operation have been possible since the 1950s [Dumey 1956]. Static deterministic dictionaries with constant lookup time also exist [Fredman, Komlós, Szemerédi 1984]. But for the *dynamic* deterministic case, the best known bounds were not constant: constant lookup time with $$O(n^\varepsilon)$$ update time [Hagerup, Miltersen, Pagh 2001], or $$O\big(\sqrt{\lg n/\lg\lg n}\big)$$ time for both, improving to $$O\big((\lg\lg n)^2/\lg\lg\lg n\big)$$ when the keys come from a universe of size polynomial in $$n$$ [Andersson, Thorup 2007]. The question asks whether randomness is truly necessary for one of the most basic tasks in computing.

**Status.** <span class="st-resolved"><span class="st-badge">✓ Resolved\*</span></span> Yingchareonthawornchai and Zuzic ruled out constant time. For a universe of $$n^2$$ keys and $$\Theta(\lg n)$$-bit words, Hu et al. proved an amortized lower bound of $$\Omega(\lg\lg n)$$ in linear space. Liu's preprint removes the $$o(1)$$ from the exponent in Hu et al.'s upper bound. This gives a matching $$O(\lg\lg n)$$ worst-case bound for lookups, insertions and deletions.

| Paper | Result | Venue | Lean | AI |
|---|---|---|---|---|
| <span class="sol-badge">✓ Solution\*</span> Yingchareonthawornchai, Zuzic, [*Constant-Time Dynamic Dictionaries Need Randomness*](https://arxiv.org/abs/2612.15100) | $$\Omega(\lg\lg\lg n)$$ amortized time per operation | arXiv 2026 | Yes | <span class="ai-tag ai-4" title="Proofs and Lean code generated by an automated proof-search system.">AI 4</span> |
| Hu, J. Kuszmaul, W. Kuszmaul, Liang, [*Nearly Tight Bounds for Deterministic Dynamic Dictionaries*](https://arxiv.org/abs/2612.29784) | $$(\lg\lg n)^{1+o(1)}$$ worst-case upper bound and $$\Omega(\lg\lg n)$$ amortized lower bound | arXiv 2026 | No | <span class="ai-tag ai-4" title="Proofs and constructions developed using GPT with substantial guidance from the authors; the text is part human, part AI.">AI 4</span> |
| Liu, [*Optimal Time-Space Tradeoffs for Dynamic Dictionaries and the Limits of Randomization*](https://arxiv.org/abs/2612.49104) | $$O(\lg\lg n)$$ worst-case probes per operation with one extra bit per key at full capacity ([Theorem 1](https://arxiv.org/pdf/2612.49104#page=12)) | arXiv 2026 | None reported | <a class="ai-tag ai-x" href="https://arxiv.org/pdf/2612.49104v1#page=168" title="Liu reports using OpenAI Codex for constructions, lower bounds, proof development and checking, and drafting and editing. Nonstop Prover also assisted. “The author personally supervised the writing of the abstract and introduction.” See the full disclosure on p. 168.">AI use disclosed, extent not stated</a> |
{: .paper-table}


Problem 2: The multiphase problem
------
{: #problem-2 .problem-h .st-early}

**The question.** Prove a *polynomial* lower bound, $$n^{\Omega(1)}$$, for some natural dynamic data structure problem. All proven lower bounds for dynamic problems are polylogarithmic. Pătrașcu proposed a line of attack through his *multiphase problem* [Pătrașcu, STOC 2010]:

1. Receive $$k$$ sets $$S_1, \dots, S_k \subseteq [n]$$, with time $$O(nk\cdot\tau)$$ to preprocess them.
2. Receive another set $$T \subseteq [n]$$, with time $$O(n\cdot\tau)$$ to process it.
3. Receive an index $$i$$ and answer whether $$S_i \cap T = \emptyset$$, in time $$O(\tau)$$.

The *multiphase conjecture* says that for some constants $$\gamma > 1$$ and $$\delta > 0$$, when $$k = \Theta(n^\gamma)$$ we must have $$\tau = \Omega(n^\delta)$$. Pătrașcu showed that this would give polynomial lower bounds for many dynamic problems, such as dynamic reachability in directed graphs and dynamic shortest paths. He also proposed a three-party number-on-forehead communication game as a route to the conjecture.

**Why it matters.**

- **A decades-old barrier.** Unconditional lower bounds for dynamic problems in the cell-probe model have been stuck at polylogarithmic. The chronogram technique of Fredman and Saks [STOC 1989] gave $$\Omega(\lg n/\lg\lg n)$$. Pătrașcu and Demaine reached $$\Omega(\lg n)$$ [STOC 2004], and Larsen reached $$\tilde{\Omega}(\lg^2 n)$$ for a weighted problem [STOC 2012]. For Boolean problems, $$\Omega\big((\lg n/\lg\lg n)^2\big)$$ was reached only recently [[Ko, FOCS 2026](https://arxiv.org/abs/2603.25914)]. No explicit dynamic problem is known to need $$n^{\Omega(1)}$$ time per operation.
- **Unconditional hardness for natural problems.** Pătrașcu showed that the multiphase conjecture implies polynomial lower bounds for dynamic reachability, dynamic shortest paths, subgraph connectivity and other problems. Today such bounds are known only under unproven fine-grained hardness conjectures. Several of those were refuted in October 2026: the 3SUM and APSP hypotheses [[Alman, Vassilevska Williams](https://arxiv.org/abs/2610.06783)], and the Exponential Time Hypothesis and hence SETH [[OpenAI](https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf), [Anthropic](https://hexagonmath.org/2610.00577v1)], all in preprints with algorithms found by AI. The multiphase conjecture is still open, but it has lost the support it had from 3SUM.
- **A concrete route.** The problem reduces the question to a clean three-phase task, and to a number-on-forehead communication game. Proving the conjecture, for instance through a strong enough bound for the game, would give the first polynomial bound.

**Why it seems hard.** Going from polylogarithmic to polynomial bounds seems to need a completely new idea: current techniques stop at about $$\lg^2 n$$. Pătrașcu's original route is harder still. Ko and Weinstein [[FOCS 2020](https://arxiv.org/abs/1910.13543)] showed that his conjecture for the communication game, even for 3-round protocols, would give polynomially better lower bounds, $$n^{1+\Omega(1)}$$ wires, for constant-depth circuits with arbitrary gates computing linear operators. That is a decades-old open problem in circuit complexity. The multiphase conjecture itself is not known to have this consequence.

**Status.** <span class="st-early"><span class="st-badge">↗ Early progress</span></span> Open; polylogarithmic bounds only.

| Paper | Result | Venue | Lean | AI |
|---|---|---|---|---|
| Brody, Larsen, [*Adapt or Die*](https://arxiv.org/abs/1208.2846) | Polynomial bounds, for non-adaptive structures | Theory of Computing 2015 | <span class="na">–</span> | <span class="na">–</span> |
| Ko, Weinstein, [*An Adaptive Step Toward the Multiphase Conjecture*](https://arxiv.org/abs/1910.13543) | $$\tilde{\Omega}(\sqrt{n})$$ for layered adaptivity | FOCS 2020 | <span class="na">–</span> | <span class="na">–</span> |
| Ko, [*An Ω((log n/log log n)²) Cell-Probe Lower Bound for Dynamic Boolean Data Structures*](https://arxiv.org/abs/2603.25914) | $$\Omega\big((\lg n/\lg\lg n)^2\big)$$ with inner product instead of disjointness | FOCS 2026 | No | <span class="ai-tag ai-0">AI 0</span> |
| Ko, [*Unconditional Boolean Dynamic Lower Bounds from Disjointness*](https://arxiv.org/abs/2610.10904) | The same bound for disjointness, with zero error | arXiv 2026 | No | <span class="ai-tag ai-1" title="Claude worked out one lemma, a simple extension of a known result, as directed by the author; ChatGPT helped find further applications.">AI 1</span> |
| Ko, [*Amortized Cell-Probe Lower Bounds for Dynamic Boolean Problems*](https://arxiv.org/abs/2611.11508) | The same bound for disjointness, amortized | arXiv 2026 | No | <span class="ai-tag ai-4" title="Results and proofs developed by ChatGPT; checked by AI audits.">AI 4</span> |
{: .paper-table}


Problem 3: Set intersection
------
{: #problem-3 .problem-h .st-open}

**The question.** Preprocess $$n$$ sets $$S_1,\dots,S_n \subseteq [u]$$, each of size about $$s$$ and with each element appearing in about $$ns/u$$ sets. A query asks whether $$S_i$$ and $$S_j$$ intersect. There are two obvious solutions: store the answer to every positive query (for random sets of polylogarithmic size there are about $$n^2/u$$ of them, up to polylog factors), or store just the sets and intersect them at query time. The popular belief is that there is **no smooth trade-off** between these two extremes. Thorup states this as:

> **Conjecture** (paraphrased). For large enough constants $$a, b$$, consider such instances with set size $$s = \lg^a n$$. Any data structure with constant query time, space $$O\big(n^2/(u \lg^b n)\big)$$, and no false negatives must, on some instance, answer "yes" wrongly on a constant fraction of all $$\binom{n}{2}$$ queries.

**Why it matters.**

- **Distance oracles.** Pătrașcu, Roditty and Thorup used this conjecture to show hardness for *distance oracles* in sparse graphs, which are compact structures that answer approximate distance queries [FOCS 2012].
- **Conditional lower bounds.** Set intersection and set disjointness have since become a standard source of conditional space–time lower bounds.
- **The static logarithmic barrier.** Proving the conjecture unconditionally would break the so-called *logarithmic barrier* for static data structures. The highest static cell-probe lower bound known for an explicit problem is $$t = \Omega\big(\lg(m/n)/\lg(Sw/n)\big)$$, where $$m$$ is the number of possible queries, $$n$$ the input size in bits, and $$S$$ cells of $$w$$ bits the space [[Larsen, FOCS 2012](https://cs.au.dk/~larsen/papers/poly_eval.pdf); see also [Dvir, Golovnev, Weinstein, STOC 2019](https://arxiv.org/abs/1811.02725)]. With polynomially many queries this is at most $$O(\lg n)$$, hence the name.

**Why it seems hard.** Proving the conjecture means beating the logarithmic barrier above: once the space is polynomially larger than the input, the best known static bounds are only constant (for an exposition, see Dvir, Golovnev, Weinstein [[STOC 2019](https://arxiv.org/abs/1811.02725)] and the references therein). They and Viola [[Theory of Computing 2019](https://theoryofcomputing.org/articles/v015a018)] show that strong enough static bounds would imply circuit lower bounds or rigid matrices, but those theorems seem to need far stronger query-time bounds than this conjecture gives, giving some hope to the conjecture.

A December 2026 note by Claude ([Anthropic](https://github.com/anthropics/crypto-notes/tree/main/notes/000145-arbitrary-gates-superlinear-bound)), not yet peer-reviewed, beats the barrier in a *systematic succinct bit-probe* regime, where it is only a constant: with the input stored as is plus $$\varepsilon n$$ extra bits, sorting needs $$(\lg n)^c$$ bit probes for a tiny $$c > 0$$. This does not carry over to the conjecture, which allows superlinear space.

**The strong form is false.** Goldstein, Kopelowitz, Lewenstein and Porat [[WADS 2017](https://arxiv.org/abs/1706.05847)] conjectured a full trade-off: for sets of total size $$N$$, reporting an intersection of size $$p$$ in time $$O(T+p)$$ needs $$\tilde{\Omega}(N^2/T)$$ space. In December 2026, Smith [[arXiv](https://arxiv.org/abs/2612.48857)] refuted this *Strong SetIntersection Conjecture*, saving a polynomial factor in space for every $$T = N^\tau$$ with $$0 < \tau < 1$$. The query time relies on a matrix multiplication algorithm from another preprint [[Uznański](https://github.com/izulin/thinmatmul)], and neither paper is peer-reviewed yet. The conjecture above survives, because it is about constant query time on sets of polylogarithmic size.

**Status.** <span class="st-open"><span class="st-badge">○ Open</span></span> A strong form was refuted (preprint, not yet peer-reviewed). The conjecture above is still open.

| Paper | Result | Venue | Lean | AI |
|---|---|---|---|---|
| Goldstein, Kopelowitz, Lewenstein, Porat, [*Conditional Lower Bounds for Space/Time Tradeoffs*](https://arxiv.org/abs/1706.05847) | Related: conditional space–time lower bounds; states the strong form | WADS 2017 | <span class="na">–</span> | <span class="na">–</span> |
| Smith, [*Refuting the Strong SetIntersection Conjecture*](https://arxiv.org/abs/2612.48857) | Refutes the strong form: query time $$O(N^{14/99}+p)$$ with $$O(N^{183/99})$$ space | arXiv 2026 | Yes | <span class="ai-tag ai-x" title="“Generative AI contributed to the development of the ideas, arguments, formalization, and writing of this manuscript.” The paper credits Astra 6.3 and Gemini 4 Carbon.">AI use disclosed, extent not stated</span> |
| Claude (Anthropic), [*A Superlinear Lower Bound for Circuits with Arbitrary Gates*](https://github.com/anthropics/crypto-notes/tree/main/notes/000145-arbitrary-gates-superlinear-bound) | Related: beats the logarithmic barrier in a systematic succinct bit-probe regime, with $$(\lg n)^{c}$$ probes for sorting | GitHub 2026 | Yes | <span class="ai-tag ai-5" title="The note is credited to Claude; its main theorems are proved in Lean 4, according to the note.">AI 5</span> |
{: .paper-table}


Problem 4: Dynamic 2D range counting
------
{: #problem-4 .problem-h .st-resolved}

**The question.** Maintain a set of points in the plane under insertions, and answer: how many points lie in a given axis-parallel rectangle? Or, in the decision version, is that number odd or even? Pătrașcu proved that static structures with near-linear space need $$\Omega(\lg n/\lg\lg n)$$ query time [STOC 2007]. He believed the dynamic problem needs $$\tilde{\Omega}(\lg^2 n)$$ time per operation. Even for the parity version, this would have been the **first super-logarithmic lower bound for a dynamic decision problem**.

**Why it matters.** Larsen proved $$\tilde{\Omega}(\lg^2 n)$$ for range counting when points carry $$O(\lg n)$$-bit weights [STOC 2012], the strongest dynamic lower bound known. His technique relies on large answers, which carry more information than a single bit. Boolean (yes/no) problems seemed stuck at $$\Omega(\lg n)$$.

**Status.** <span class="st-resolved"><span class="st-badge">✓ Resolved\*</span></span> The conjectured bound holds and is tight, even for randomized data structures with bounded error (not yet peer-reviewed).

| Paper | Result | Venue | Lean | AI |
|---|---|---|---|---|
| Larsen, Weinstein, Yu, [*Crossing the Logarithmic Barrier for Dynamic Boolean Data Structure Lower Bounds*](https://arxiv.org/abs/1703.03575) | $$\tilde{\Omega}(\lg^{1.5} n)$$ | STOC 2018; SICOMP special issue 2020 | <span class="na">–</span> | <span class="na">–</span> |
| AI-generated in one shot, [*Lean code and note*](https://github.com/youngkunko/AI-Generated-Proofs/tree/main/range-parity-lean) | $$\tilde{\Omega}(\lg^{5/3} n)$$; the asymptotic form is read off from finite bounds on paper | GitHub 2026 | Yes (finite bounds) | <span class="ai-tag ai-5" title="Generated by AI in one shot and checked in Lean 4; no human has read the write-up.">AI 5</span> |
| Ko, [*A Tight Superlogarithmic Cell-Probe Bound for a Dynamic Boolean Problem*](https://arxiv.org/abs/2612.38361) | Tight $$\Theta\big((\lg n/\lg\lg n)^2\big)$$ for a different Boolean problem | arXiv 2026 | Yes | <span class="ai-tag ai-3" title="The author resolved two of the three main obstacles; AI models resolved the third and found applications and an amortized extension.">AI 3</span> |
| <span class="sol-badge">✓ Solution\*</span> Ko, [*A Tight Cell-Probe Lower Bound for Dynamic 2D Range Parity*](https://arxiv.org/abs/2612.39761) | Tight $$\Omega\big((\lg n/\lg\lg n)^2\big)$$, even with bounded error (that case is in the [Lean proof](https://github.com/youngkunko/dynamic-range-parity-lean)) | arXiv 2026 | Yes | <span class="ai-tag ai-4" title="Between levels 3 and 4: ChatGPT generated the proofs under sustained and substantive intellectual direction from the author.">AI 3–4</span> |
{: .paper-table}


Problem 5: Succinct dictionaries
------
{: #problem-5 .problem-h .st-resolved}

**The question.** Store a set of $$n$$ keys from a universe $$[u]$$ in space close to the information-theoretic minimum $$H = \lg\binom{u}{n}$$, and answer membership queries quickly. Pătrașcu's *Succincter* (FOCS 2008) achieves space $$H + O\big(H/\lg^t H\big)$$ with query time $$O(t)$$ for many problems. For some of them, matching lower bounds were later shown with Viola [SODA 2010], but not for dictionaries. Can dictionaries do better? The hope came from the "trits" problem (storing base-3 digits), where Dodis, Pătrașcu and Thorup achieved $$H + O(1)$$ bits with constant query time [STOC 2010].

**Status.** <span class="st-resolved"><span class="st-badge">✓ Resolved</span></span> The Succincter bound has been beaten.

| Paper | Result | Venue | Lean | AI |
|---|---|---|---|---|
| <span class="sol-badge">✓ Solution</span> Yu, [*Nearly Optimal Static Las Vegas Succinct Dictionary*](https://arxiv.org/abs/1911.01348) | About $$H + \lg^{O(1)} n$$ bits, expected constant query time | STOC 2020; SICOMP special issue 2022 | <span class="na">–</span> | <span class="na">–</span> |
| Hu, Liang, Yu, Zhang, Zhou, [*Optimal Static Dictionary with Worst-Case Constant Query Time*](https://arxiv.org/abs/2412.10655) | $$H + n^{\varepsilon}$$ bits, worst-case constant query time | STOC 2025 | No | <span class="ai-tag ai-0">AI 0</span> |
{: .paper-table}


Further reading
------

- [Mihai Pătrașcu's homepage](https://people.csail.mit.edu/mip/) (kept by MIT), with his papers.
- His blog, [*WebDiarios de Motocicleta*](https://infoweekly.blogspot.com/), an opinionated and funny window into research.
- Remembrances on [Computational Complexity](https://blog.computationalcomplexity.org/2012/06/mihai-patrascu-1982-2012.html), [Gödel's Lost Letter](https://rjlipton.com/2012/06/08/mihai-patrascu-1982-2012/), [Windows on Theory](https://windowsontheory.org/2012/06/14/the-art-of-reductions/), and [Shtetl-Optimized](https://scottaaronson.blog/?p=1059).

*Disclosure: several of the recent results on Problems 2 and 4 are my own work. Their AI tags follow the AI-methodology sections of the papers.*

<style>
@import url('https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,600;8..60,700&display=swap');
.ai-tag { display: inline-block; font-size: 0.75em; line-height: 1.4; padding: 0.05em 0.5em; margin-left: 0.25em; border-radius: 0.6em; border: 1px solid; vertical-align: 0.1em; }
.ai-note { font-size: 0.85em; color: #666; }
.ai-tag[title] { cursor: help; }
.ai-x { color: #333; border-color: #9aa3ab; background: #9aa3ab22; }
.ai-0 { color: #333; border-color: #b7c6bd; background: #b7c6bd22; }
.ai-1 { color: #333; border-color: #72b89a; background: #72b89a22; }
.ai-2 { color: #333; border-color: #3e9784; background: #3e978422; }
.ai-3 { color: #333; border-color: #427eac; background: #427eac22; }
.ai-4 { color: #333; border-color: #8776b4; background: #8776b422; }
.ai-5 { color: #333; border-color: #c17d9e; background: #c17d9e22; }
.status-table tr.st-resolved td { background: #f2faf3; }
.status-table tr.st-close td { background: #fffce8; }
.status-table tr.st-early td { background: #fff4e6; }
.status-table tr.st-open td { background: #fafafa; }
.st-badge { display: inline-block; font-weight: 600; font-size: 0.85em; padding: 0.05em 0.5em; border-radius: 0.6em; border: 1px solid; margin-right: 0.3em; white-space: nowrap; }
.st-resolved .st-badge { color: #1e6b2e; border-color: #8cc79a; background: #fff; }
.st-close .st-badge { color: #6b5a00; border-color: #e0c84a; background: #fff; }
.st-early .st-badge { color: #8a4300; border-color: #e39a4a; background: #fff; }
.st-open .st-badge { color: #555; border-color: #bbb; background: #fff; }
/* layout polish (this page only) */
.page__content h2 { border-bottom: none; margin-top: 2.2em; }
.page__content h2.problem-h { padding: 0.15em 0 0.15em 0.65em; border-left: 5px solid #bbb; }
.page__content h2.problem-h.st-resolved { border-left-color: #5bb26f; }
.page__content h2.problem-h.st-close { border-left-color: #e0c84a; }
.page__content h2.problem-h.st-early { border-left-color: #e39a4a; }
.page__content h2.problem-h.st-open { border-left-color: #aaa; }
.page__content p > strong:first-child { font-family: 'Source Serif 4', Georgia, 'Times New Roman', serif; font-weight: 700; font-size: 1.08em; color: #2b4f5c; letter-spacing: 0.01em; }
.page__content blockquote { font-style: normal; background: #f6f8fb; border-left: 4px solid #52adc8; border-radius: 0 6px 6px 0; padding: 0.8em 1.1em; margin: 1.2em 0; }
.page__content blockquote p { margin: 0; }
.page__content li { margin-bottom: 0.45em; }
.status-table { display: table; width: 100%; border-collapse: separate; border-spacing: 0; border: 1px solid #e3e3e3; border-radius: 8px; overflow: hidden; font-size: 0.85em; margin-bottom: 0.4em; }
.status-table th { background: #fafafa; border: none; border-bottom: 1px solid #e3e3e3; font-weight: 600; text-align: left; padding: 0.55em 0.8em; }
.status-table td { border: none; border-top: 1px solid #eee; padding: 0.55em 0.8em; vertical-align: middle; }
.status-table tr td:first-child { border-left: 5px solid transparent; width: 2.2em; text-align: center; font-weight: 600; }
.status-table tr.st-resolved td:first-child { border-left-color: #5bb26f; }
.status-table tr.st-close td:first-child { border-left-color: #e0c84a; }
.status-table tr.st-early td:first-child { border-left-color: #e39a4a; }
.status-table tr.st-open td:first-child { border-left-color: #aaa; }
.status-table a { text-decoration: none; }
.status-table a:hover { text-decoration: underline; }
.st-badge, .ai-tag { box-shadow: 0 1px 0 rgba(0,0,0,0.03); }
/* paper tables under each Status */
.paper-table { display: table; width: 100%; border-collapse: separate; border-spacing: 0; border: 1px solid #e3e3e3; border-radius: 8px; overflow: hidden; font-size: 0.8em; margin: 0.8em 0 0.4em; }
.paper-table th { background: #fafafa; border: none; border-bottom: 1px solid #e3e3e3; font-weight: 600; text-align: left; padding: 0.5em 0.7em; }
.paper-table td { border: none; border-top: 1px solid #eee; padding: 0.55em 0.7em; vertical-align: top; }
.paper-table tbody tr:first-child td { border-top: none; }
.paper-table td:nth-child(1) { width: 38%; }
.paper-table td:nth-child(5) { white-space: nowrap; }
.paper-table .ai-tag { font-size: 0.9em; margin-left: 0; }
.paper-table .ai-x { white-space: normal; width: 8.5em; }
.paper-table tr:has(.sol-badge) td { background: #f2faf3; }
.paper-table tr:has(.sol-badge) td:first-child { box-shadow: inset 4px 0 0 #5bb26f; }
.sol-badge { display: table; font-weight: 600; font-size: 0.9em; color: #1e6b2e; background: #fff; border: 1px solid #8cc79a; border-radius: 0.6em; padding: 0.05em 0.5em; margin-bottom: 0.3em; }
@media (max-width: 600px) {
  .paper-table, .paper-table tbody, .paper-table tr, .paper-table td { display: block; width: auto; }
  .paper-table { font-size: 0.85em; }
  .paper-table thead { display: none; }
  .paper-table tr { border-top: 1px solid #e3e3e3; }
  .paper-table tr:first-child { border-top: none; }
  .paper-table .ai-x { width: auto; }
  .paper-table td, .paper-table td:nth-child(1) { width: auto; border: none; padding: 0.2em 0.9em; }
  .paper-table tr { padding: 0.5em 0; }
  .paper-table td:first-child { padding-top: 0.2em; }
  .paper-table td:nth-child(n+3) { display: inline-block; padding-right: 0; color: #666; }
  .paper-table td:nth-child(4)::before { content: "Lean: "; }
  .paper-table td:nth-child(n+3):has(.na) { display: none; }
  .paper-table tr:has(.sol-badge) { background: #f2faf3; box-shadow: inset 4px 0 0 #5bb26f; }
  .paper-table tr:has(.sol-badge) td, .paper-table tr:has(.sol-badge) td:first-child { background: none; box-shadow: none; }
}
/* dark mode */
@media screen and (prefers-color-scheme: dark) {
  html:root .ai-note { color: #a0a8b0; }
  html:root .ai-tag { color: #d0d5da; }
  html:root .page__content p > strong:first-child { color: #9cc7d6; }
  html:root .page__content blockquote { background: #1f2429; }
  html:root .status-table, html:root .paper-table { border-color: #363d45; }
  html:root .status-table th, html:root .paper-table th { background: #1f2429; border-color: #363d45; }
  html:root .status-table td, html:root .paper-table td { border-top-color: #363d45; }
  html:root .status-table tr.st-resolved td, html:root .paper-table tr:has(.sol-badge) td { background: #1a2a20; }
  html:root .status-table tr.st-close td { background: #2b2816; }
  html:root .status-table tr.st-early td { background: #2f2418; }
  html:root .status-table tr.st-open td { background: #1f2429; }
  html:root .st-badge, html:root .sol-badge { background: #16191d; }
  html:root .st-resolved .st-badge, html:root .sol-badge { color: #8fd6a0; border-color: #3f7a4e; }
  html:root .st-close .st-badge { color: #e6d272; border-color: #7d6f2a; }
  html:root .st-early .st-badge { color: #f0b36c; border-color: #8a5d2c; }
  html:root .st-open .st-badge { color: #b8bfc6; border-color: #59626b; }
}
@media screen and (prefers-color-scheme: dark) and (max-width: 600px) {
  html:root .paper-table tr { border-top-color: #363d45; }
  html:root .paper-table td:nth-child(n+3) { color: #a0a8b0; }
  html:root .paper-table tr:has(.sol-badge) { background: #1a2a20; }
  html:root .paper-table tr:has(.sol-badge) td { background: none; }
}
</style>
