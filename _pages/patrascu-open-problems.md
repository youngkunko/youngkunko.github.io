---
permalink: /patrascu-open-problems/
title: "Mihai Pătrașcu's Open Problems"
excerpt: "The five open problems from Mikkel Thorup's obituary of Mihai Pătrașcu, with context and current status."
author_profile: true
---

*Last updated: December 2026. This page is kept for educational and public engagement purposes. Corrections and pointers to new results are very welcome.*

Who was Mihai Pătrașcu?
------

[Mihai Pătrașcu](https://people.csail.mit.edu/mip/) (1982–2012) was a Romanian-American computer scientist who did his PhD at MIT with Erik Demaine and then joined AT&T Labs. In a career of barely a decade he changed how we understand the **limits of data structures**: how fast a computer can answer questions about data it has stored, and how much memory it needs to do so. He died of a brain tumor on June 5, 2012, at the age of 29.

Shortly after, his close collaborator Mikkel Thorup wrote an obituary that ends with five open problems that the two of them discussed in Mihai's last weeks:

> Mikkel Thorup. *Mihai Pătrașcu: Obituary and Open Problems.* [SIGACT News 44(1), 2013](https://dl.acm.org/doi/10.1145/2447712.2447737); also in the [Bulletin of the EATCS](http://bulletin.eatcs.org/index.php/beatcs/article/view/22).

Thorup lists the problems in the order he considered most significant. Below, each problem is restated in plain terms (please read the original for the precise wording), followed by what has happened since.

**A few terms.** A *dictionary* stores a set of keys and answers "is $$x$$ in the set?". A *dynamic* data structure supports updates (insertions, deletions) as well as queries. Lower bounds are usually proved in the *cell-probe model*, where we count only how many memory cells a data structure reads or writes, and computation is free. This makes the lower bounds very robust: they hold for any algorithm on a real computer. $$\lg$$ denotes $$\log_2$$, and $$\tilde{\Omega}$$ hides $$\lg\lg n$$ factors.

**AI contributions.** Each recent result below is tagged with one of four levels, based on what its own paper discloses: <span class="ai-tag ai-none">No AI</span> <span class="ai-tag ai-minor">Minor AI assistance</span> <span class="ai-tag ai-heavy">Heavy AI assistance</span> <span class="ai-tag ai-full">Full AI generation</span>. Results from before 2022 predate AI research assistants and carry no tag. A paper with no AI statement (checked December 2026) is tagged No AI.

**Status at a glance**

<table class="status-table">
<thead><tr><th>#</th><th>Problem</th><th>Status (Dec 2026)</th></tr></thead>
<tbody>
<tr class="st-resolved"><td><a href="#problem-1">1</a></td><td><a href="#problem-1">Deterministic dictionaries</a></td><td><span class="st-badge">✓ Resolved*</span> <a href="https://arxiv.org/abs/2612.15100">Yingchareonthawornchai–Zuzic 2026</a></td></tr>
<tr class="st-early"><td><a href="#problem-2">2</a></td><td><a href="#problem-2">The multiphase problem</a></td><td><span class="st-badge">↗ Early progress</span> <a href="https://arxiv.org/abs/1910.13543">Ko–Weinstein 2020</a></td></tr>
<tr class="st-open"><td><a href="#problem-3">3</a></td><td><a href="#problem-3">Set intersection</a></td><td><span class="st-badge">○ Open</span></td></tr>
<tr class="st-close"><td><a href="#problem-4">4</a></td><td><a href="#problem-4">Dynamic 2D range counting</a></td><td><span class="st-badge">↗ Some progress</span> <a href="https://arxiv.org/abs/1703.03575">Larsen–Weinstein–Yu 2018</a></td></tr>
<tr class="st-resolved"><td><a href="#problem-5">5</a></td><td><a href="#problem-5">Succinct dictionaries</a></td><td><span class="st-badge">✓ Resolved</span> <a href="https://arxiv.org/abs/1911.01348">Yu 2020</a>, <a href="https://arxiv.org/abs/2412.10655">Hu et al. 2025</a></td></tr>
</tbody>
</table>

<span class="ai-note">Green: resolved. Yellow: some progress. Amber: early progress. Grey: open. *Pending peer review.</span>


Problem 1: Deterministic dictionaries
------
{: #problem-1 .problem-h .st-resolved}

**The question.** Is there a *deterministic* dictionary that uses linear space and supports both lookups and updates in worst-case constant time? Thorup expected the answer to be no, but noted that proving it seemed hard.

**Why it matters.** With randomization (hashing), linear space and constant expected time per operation have been possible since the 1950s [Dumey 1956]. Static deterministic dictionaries with constant lookup time also exist [Fredman, Komlós, Szemerédi 1984]. But for the *dynamic* deterministic case, the best known trade-offs were far from constant: constant lookup time with $$O(n^\varepsilon)$$ update time [Hagerup, Miltersen, Pagh 2001], or $$O\big(\sqrt{\lg n/\lg\lg n}\big)$$ time for both [Andersson, Thorup 2007]. The question asks whether randomness is truly necessary for one of the most basic tasks in computing.

**Status.** <span class="st-resolved"><span class="st-badge">✓ Resolved\*</span></span> A December 2026 preprint, [*Constant-Time Dynamic Dictionaries Need Randomness*](https://arxiv.org/abs/2612.15100) by Sorrachai Yingchareonthawornchai and Goran Zuzic, explicitly takes up this problem and answers it negatively for keys from a universe of size $$N^2$$: no deterministic structure using $$O(N)$$ words supports insertions and lookups in constant time, even amortized. They prove a trade-off in the cell-probe model (constant-time lookups force polynomial-time insertions), and report that the main results are formally verified in Lean. The paper also identifies key lengths where constant time *is* possible. *This is a very recent preprint and has not yet been peer-reviewed.* <span class="ai-tag ai-full">Full AI generation</span> <span class="ai-note">Proofs and Lean code generated by an automated proof-search system.</span>


Problem 2: The multiphase problem
------
{: #problem-2 .problem-h .st-early}

**The question.** Prove a *polynomial* lower bound, $$n^{\Omega(1)}$$, for some natural dynamic data structure problem. All proven lower bounds for dynamic problems are polylogarithmic. Pătrașcu proposed a line of attack through his *multiphase problem* [Pătrașcu, STOC 2010]:

1. Receive $$k$$ sets $$S_1, \dots, S_k \subseteq [n]$$, with time $$O(nk\cdot\tau)$$ to preprocess them.
2. Receive another set $$T \subseteq [n]$$, with time $$O(n\cdot\tau)$$ to process it.
3. Receive an index $$i$$ and answer whether $$S_i \cap T = \emptyset$$, in time $$O(\tau)$$.

The *multiphase conjecture* says that for some constants $$\gamma > 1$$ and $$\delta > 0$$, when $$k = \Theta(n^\gamma)$$ we must have $$\tau = \Omega(n^\delta)$$. Pătrașcu showed that this would give polynomial lower bounds for many dynamic problems, such as dynamic reachability in directed graphs and dynamic shortest paths. He also proposed a three-party number-on-forehead communication game as a route to the conjecture.

**Why it matters.** It would be the first polynomial lower bound for a dynamic problem, a barrier that has stood since the 1980s.

**Status.** <span class="st-early"><span class="st-badge">↗ Early progress</span></span> Open. Partial progress includes:

- Brody and Larsen proved polynomial lower bounds for *non-adaptive* data structures ([*Adapt or Die*](https://arxiv.org/abs/1208.2846), Theory of Computing 2015).
- Ko and Weinstein proved a $$\tilde{\Omega}(\sqrt{n})$$ lower bound for data structures with general adaptive updates and queries of bounded ("layered") adaptivity ([*An Adaptive Step Toward the Multiphase Conjecture*](https://arxiv.org/abs/1910.13543), FOCS 2020).
- In the polylogarithmic regime, recent papers prove $$\Omega\big((\lg n/\lg\lg n)^2\big)$$ lower bounds for multiphase problems with Boolean answers. These match the strongest known dynamic lower bounds but are still far from polynomial.
  - Inner product over $$\mathbb{F}_2$$: Ko, [*An Ω((log n/log log n)²) Cell-Probe Lower Bound for Dynamic Boolean Data Structures*](https://arxiv.org/abs/2603.25914), FOCS 2026. <span class="ai-tag ai-none">No AI</span>
  - Insert-only disjointness, which via Pătrașcu's reductions gives bounds for directed reachability under edge insertions: Ko, [*Unconditional Boolean Dynamic Lower Bounds from Disjointness*](https://arxiv.org/abs/2610.10904), arXiv 2026. <span class="ai-tag ai-minor">Minor AI assistance</span> <span class="ai-note">Claude helped with one technical lemma; ChatGPT helped find further applications.</span>
  - An *amortized* version of the bound for insert-only disjointness, with consequences for incremental reachability, incremental subgraph connectivity and dynamic triangle detection: Ko, [*Amortized Cell-Probe Lower Bounds for Dynamic Boolean Problems*](https://arxiv.org/abs/2611.11508), arXiv 2026. <span class="ai-tag ai-full">Full AI generation</span> <span class="ai-note">Results and proofs developed by ChatGPT; checked by AI audits.</span>


Problem 3: Set intersection
------
{: #problem-3 .problem-h .st-open}

**The question.** Preprocess $$n$$ sets $$S_1,\dots,S_n \subseteq [u]$$, each of size about $$s$$ and with each element appearing in about $$ns/u$$ sets. A query asks whether $$S_i$$ and $$S_j$$ intersect. There are two obvious solutions: store the answer to every positive query (for random sets of polylogarithmic size there are about $$n^2/u$$ of them, up to polylog factors), or store just the sets and intersect them at query time. The popular belief is that there is **no smooth trade-off** between these two extremes. Thorup states this as:

> **Conjecture 1** (paraphrased). For large enough constants $$a, b$$, consider such instances with set size $$s = \lg^a n$$. Any data structure with constant query time, space $$O\big(n^2/(u \lg^b n)\big)$$, and no false negatives must, on some instance, answer "yes" wrongly on a constant fraction of all $$\binom{n}{2}$$ queries.

**Why it matters.** Pătrașcu, Roditty and Thorup used this conjecture to show hardness for *distance oracles* in sparse graphs (compact structures that answer approximate distance queries) [FOCS 2012]. Set intersection and set disjointness have since become a standard source of conditional space–time lower bounds. Proving Conjecture 1 unconditionally would also break the so-called *logarithmic barrier* for static data structures: the highest static cell-probe lower bound known for an explicit problem is $$t = \Omega\big(\lg(m/n)/\lg(Sw/n)\big)$$, where $$m$$ is the number of possible queries, $$n$$ the input size in bits, and $$S$$ cells of $$w$$ bits the space [[Larsen, FOCS 2012](https://cs.au.dk/~larsen/papers/poly_eval.pdf); see also [Dvir, Golovnev, Weinstein, STOC 2019](https://arxiv.org/abs/1811.02725)]. With polynomially many queries this is at most $$O(\lg n)$$, hence the name.

**Status.** <span class="st-open"><span class="st-badge">○ Open</span></span> Open, as far as I know. Related conjectures about the hardness of set disjointness have been used in a broad line of work on conditional space–time trade-offs, for example [Goldstein, Kopelowitz, Lewenstein, Porat, WADS 2017](https://arxiv.org/abs/1706.05847). *I am not aware of a proof or refutation of Conjecture 1 itself; please let me know if there is one.*


Problem 4: Dynamic 2D range counting
------
{: #problem-4 .problem-h .st-close}

**The question.** Maintain a set of points in the plane under insertions, and answer: how many points lie in a given axis-parallel rectangle? Or, in the decision version, is that number odd or even? Pătrașcu proved that static structures with near-linear space need $$\Omega(\lg n/\lg\lg n)$$ query time [STOC 2007]. He believed the dynamic problem needs $$\tilde{\Omega}(\lg^2 n)$$ time per operation. Even for the parity version, this would have been the **first super-logarithmic lower bound for a dynamic decision problem**.

**Why it matters.** Larsen proved $$\tilde{\Omega}(\lg^2 n)$$ for range counting when points carry $$O(\lg n)$$-bit weights [STOC 2012], the strongest dynamic lower bound known. His technique relies on large answers, which carry more information than a single bit. Boolean (yes/no) problems seemed stuck at $$\Omega(\lg n)$$.

**Status.** <span class="st-close"><span class="st-badge">↗ Some progress</span></span> Open in its full form; some progress.

- Larsen, Weinstein and Yu broke the logarithmic barrier for Boolean problems: $$\tilde{\Omega}(\lg^{1.5} n)$$ for dynamic range counting over $$\mathbb{F}_2$$ (that is, parity), and for 2D rectangle stabbing and other problems ([*Crossing the Logarithmic Barrier*](https://arxiv.org/abs/1703.03575), STOC 2018; invited to the SICOMP special issue, SIAM J. Comput. 49(5), 2020). This settles the "first super-logarithmic Boolean lower bound" part of the problem.
- Recent papers reach $$\Omega\big((\lg n/\lg\lg n)^2\big)$$ for other Boolean dynamic problems (see Problem 2, including their AI tags). *As far as I know, the conjectured $$\tilde{\Omega}(\lg^2 n)$$ bound for 2D range parity itself is still open.*


Problem 5: Succinct dictionaries
------
{: #problem-5 .problem-h .st-resolved}

**The question.** Store a set of $$n$$ keys from a universe $$[u]$$ in space close to the information-theoretic minimum $$H = \lg\binom{u}{n}$$, and answer membership queries quickly. Pătrașcu's *Succincter* (FOCS 2008) achieves space $$H + O\big(H/\lg^t H\big)$$ with query time $$O(t)$$ for many problems. For some of them, matching lower bounds were later shown with Viola [SODA 2010], but not for dictionaries. Can dictionaries do better? The hope came from the "trits" problem (storing base-3 digits), where Dodis, Pătrașcu and Thorup achieved $$H + O(1)$$ bits with constant query time [STOC 2010].

**Status.** <span class="st-resolved"><span class="st-badge">✓ Resolved</span></span> Resolved: yes, dictionaries can do much better.

- Yu gave a static dictionary using $$H + \mathrm{poly}\lg n$$ bits (plus a tiny term) with *expected* constant query time ([*Nearly Optimal Static Las Vegas Succinct Dictionary*](https://arxiv.org/abs/1911.01348), STOC 2020; invited to the SICOMP special issue, SIAM J. Comput. 51(3), 2022).
- Hu, Liang, Yu, Zhang and Zhou achieved $$H + n^{\varepsilon}$$ bits with *worst-case* constant query time ([*Optimal Static Dictionary with Worst-Case Constant Query Time*](https://arxiv.org/abs/2412.10655), STOC 2025). <span class="ai-tag ai-none">No AI</span>

Both rely on a small lookup table that depends only on $$u$$ and $$n$$ (and on random bits for hashing).


Further reading
------

- [Mihai Pătrașcu's homepage](https://people.csail.mit.edu/mip/) (kept by MIT), with his papers.
- His blog, [*WebDiarios de Motocicleta*](https://infoweekly.blogspot.com/), an opinionated and funny window into research.
- Remembrances on [Computational Complexity](https://blog.computationalcomplexity.org/2012/06/mihai-patrascu-1982-2012.html), [Gödel's Lost Letter](https://rjlipton.com/2012/06/08/mihai-patrascu-1982-2012/), [Windows on Theory](https://windowsontheory.org/2012/06/14/the-art-of-reductions/), and [Shtetl-Optimized](https://scottaaronson.blog/?p=1059).

*Disclosure: several of the recent results on Problem 2 are my own work. Their AI tags follow the AI-methodology sections of the papers.*

<style>
@import url('https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,600;8..60,700&display=swap');
.ai-tag { display: inline-block; font-size: 0.75em; line-height: 1.4; padding: 0.05em 0.5em; margin-left: 0.25em; border-radius: 0.6em; border: 1px solid; vertical-align: 0.1em; }
.ai-note { font-size: 0.85em; color: #666; }
.ai-none { color: #555; border-color: #bbb; background: #f5f5f5; }
.ai-minor { color: #1f4e79; border-color: #8fb4d9; background: #eef5fc; }
.ai-heavy { color: #7a4d00; border-color: #e0b35c; background: #fff6e0; }
.ai-full { color: #8a1c1c; border-color: #e08a8a; background: #fdecec; }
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
</style>
