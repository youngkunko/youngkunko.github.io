---
permalink: /patrascu-open-problems/
title: "Mihai Pătrașcu's Open Problems"
excerpt: "The five open problems from Mikkel Thorup's obituary of Mihai Pătrașcu, with context and current status."
author_profile: true
---

*Last updated: December 2026. This page is kept for educational purposes. Corrections and pointers to new results are very welcome.*

Who was Mihai Pătrașcu?
------

[Mihai Pătrașcu](https://people.csail.mit.edu/mip/) (1982–2012) was a computer scientist from Romania who did his PhD at MIT with Erik Demaine and then joined AT&T Labs. In a career of barely a decade he changed how we understand the limits of **data structures**: how fast a computer can answer questions about data it has stored, and how much memory it needs to do so. He proved some of the strongest known *lower bounds* (proofs that no clever algorithm can do better), designed surprisingly efficient data structures, and connected the field to communication complexity and to conjectures such as 3SUM-hardness. He died of a brain tumor on June 5, 2012, at the age of 29.

Shortly after, his close collaborator Mikkel Thorup wrote an obituary that ends with five open problems that the two of them discussed in Mihai's last weeks:

> Mikkel Thorup. *Mihai Pătrașcu: Obituary and Open Problems.* [SIGACT News 44(1), 2013](https://dl.acm.org/doi/10.1145/2447712.2447737); also in the [Bulletin of the EATCS](http://bulletin.eatcs.org/index.php/beatcs/article/view/22).

Thorup lists the problems in the order he considered most significant. Below, each problem is restated in plain terms (please read the original for the precise wording), followed by what has happened since.

**A few terms.** A *dictionary* stores a set of keys and answers "is $$x$$ in the set?". A *dynamic* data structure supports updates (insertions, deletions) as well as queries. Lower bounds are usually proved in the *cell-probe model*, where we count only how many memory cells a data structure reads or writes, and computation is free. This makes the lower bounds very robust: they hold for any algorithm on a real computer. $$\lg$$ denotes $$\log_2$$, and $$\tilde{\Omega}$$ hides $$\lg\lg n$$ factors.

**AI contributions.** Each post-2013 result below carries a tag saying what its own paper discloses about AI use: <span class="ai-tag ai-none">AI: none stated</span>, <span class="ai-tag ai-assisted">AI: AI-assisted</span>, <span class="ai-tag ai-generated">AI: AI-generated</span>. Results before 2022 predate AI research assistants and are tagged as none. A tag of none stated means the paper (checked December 2026) has no AI statement. It does not mean the authors confirmed that no AI was used.

**Status at a glance**

<table class="status-table">
<thead><tr><th>#</th><th>Problem</th><th>Status (Dec 2026)</th></tr></thead>
<tbody>
<tr class="st-resolved"><td><a href="#problem-1">1</a></td><td><a href="#problem-1">Deterministic dictionaries</a></td><td><span class="st-badge">✓ Resolved*</span> Answered negatively (Dec 2026 preprint)</td></tr>
<tr class="st-early"><td><a href="#problem-2">2</a></td><td><a href="#problem-2">The multiphase problem</a></td><td><span class="st-badge">↗ Early progress</span> Open; polylogarithmic bounds only</td></tr>
<tr class="st-open"><td><a href="#problem-3">3</a></td><td><a href="#problem-3">Set intersection</a></td><td><span class="st-badge">○ Open</span> No proof or refutation of the conjecture known</td></tr>
<tr class="st-close"><td><a href="#problem-4">4</a></td><td><a href="#problem-4">Dynamic 2D range counting</a></td><td><span class="st-badge">↗ Substantial progress</span> Open; first super-logarithmic Boolean bound known</td></tr>
<tr class="st-resolved"><td><a href="#problem-5">5</a></td><td><a href="#problem-5">Succinct dictionaries</a></td><td><span class="st-badge">✓ Largely resolved</span> The Succincter bound has been beaten</td></tr>
</tbody>
</table>

<span class="ai-note">Green: resolved. Light green: substantial progress. Amber: early progress. Grey: open. *Pending peer review.</span>

---

Problem 1: Deterministic dictionaries {#problem-1}
------

**The question.** Is there a *deterministic* dictionary that uses linear space and supports both lookups and updates in worst-case constant time? Thorup expected the answer to be no, but noted that proving it seemed hard.

**Why it matters.** With randomization (hashing), linear space and constant expected time per operation have been possible since the 1950s [Dumey 1956]. Static deterministic dictionaries with constant lookup time also exist [Fredman, Komlós, Szemerédi 1984]. But for the *dynamic* deterministic case, the best known trade-offs were far from constant: constant lookup time with $$O(n^\varepsilon)$$ update time [Hagerup, Miltersen, Pagh 2001], or $$O\big(\sqrt{\lg n/\lg\lg n}\big)$$ time for both [Andersson, Thorup 2007]. The question asks whether randomness is truly necessary for one of the most basic tasks in computing.

**Status.** A December 2026 preprint, [*Constant-Time Dynamic Dictionaries Need Randomness*](https://arxiv.org/abs/2612.15100) by Sorrachai Yingchareonthawornchai and Goran Zuzic, explicitly takes up this problem and answers it negatively for keys from a universe of size $$N^2$$: no deterministic structure using $$O(N)$$ words supports insertions and lookups in constant time, even amortized. They prove a trade-off in the cell-probe model (constant-time lookups force polynomial-time insertions), and report that the main results are formally verified in Lean. The paper also identifies key lengths where constant time *is* possible. *This is a very recent preprint and has not yet been peer-reviewed.* <span class="ai-tag ai-generated">AI: AI-generated</span> <span class="ai-note">The paper's AI disclosure says its proofs and Lean formalization were generated by an automated proof-search system under light human steering, with humans verifying, simplifying and rewriting.</span>

---

Problem 2: The multiphase problem {#problem-2}
------

**The question.** Prove a *polynomial* lower bound, $$n^{\Omega(1)}$$, for some natural dynamic data structure problem. All proven lower bounds for dynamic problems are polylogarithmic. Pătrașcu proposed a line of attack through his *multiphase problem* [Pătrașcu, STOC 2010]:

1. Receive $$k$$ sets $$S_1, \dots, S_k \subseteq [n]$$, with time $$O(nk\cdot\tau)$$ to preprocess them.
2. Receive another set $$T \subseteq [n]$$, with time $$O(n\cdot\tau)$$ to process it.
3. Receive an index $$i$$ and answer whether $$S_i \cap T = \emptyset$$, in time $$O(\tau)$$.

The *multiphase conjecture* says that for some constants $$\gamma > 1$$ and $$\delta > 0$$, when $$k = \Theta(n^\gamma)$$ we must have $$\tau = \Omega(n^\delta)$$. Pătrașcu showed that this would give polynomial lower bounds for many dynamic problems, such as dynamic reachability in directed graphs and dynamic shortest paths. He also proposed a three-party number-on-forehead communication game as a route to the conjecture.

**Why it matters.** It would be the first polynomial lower bound for a dynamic problem, a barrier that has stood since the 1980s.

**Status.** Open. Partial progress includes:

- Brody and Larsen proved polynomial lower bounds for *non-adaptive* data structures ([*Adapt or Die*](https://arxiv.org/abs/1208.2846), Theory of Computing 2015). <span class="ai-tag ai-none">AI: none (pre-2022)</span>
- Ko and Weinstein proved a $$\tilde{\Omega}(\sqrt{n})$$ lower bound for data structures with general adaptive updates and queries of bounded ("layered") adaptivity ([*An Adaptive Step Toward the Multiphase Conjecture*](https://arxiv.org/abs/1910.13543), FOCS 2020). <span class="ai-tag ai-none">AI: none (pre-2022)</span>
- In the polylogarithmic regime, recent papers prove $$\Omega\big((\lg n/\lg\lg n)^2\big)$$ lower bounds for multiphase problems with Boolean answers. These match the strongest known dynamic lower bounds but are still far from polynomial.
  - Inner product over $$\mathbb{F}_2$$: Ko, [*An Ω((log n/log log n)²) Cell-Probe Lower Bound for Dynamic Boolean Data Structures*](https://arxiv.org/abs/2603.25914), FOCS 2026. <span class="ai-tag ai-none">AI: none stated</span>
  - Insert-only disjointness, which via Pătrașcu's reductions gives bounds for directed reachability under edge insertions: Ko, [arXiv:2610.10904](https://arxiv.org/abs/2610.10904) (2026). <span class="ai-tag ai-assisted">AI: AI-assisted</span> <span class="ai-note">Per the paper's AI-methodology section, Claude Opus 5.5 assisted with the proof of the main corruption bound (Theorem 4.1), ChatGPT (GPT-6.0 Astra) helped find the applications beyond Pătrașcu's original ones, and AI tools assisted with write-ups and checks.</span>
  - An *amortized* version of the bound for insert-only disjointness, with consequences for incremental reachability, incremental subgraph connectivity and dynamic triangle detection: Ko, [arXiv:2611.11508](https://arxiv.org/abs/2611.11508) (2026). <span class="ai-tag ai-generated">AI: fully AI-generated</span> <span class="ai-note">Per the paper, ChatGPT (6.0 Astra) developed the results and proofs, and the bounded-error proofs were checked by independent AI audits. The author takes responsibility for the results and the exposition.</span>

---

Problem 3: Set intersection {#problem-3}
------

**The question.** Preprocess $$n$$ sets $$S_1,\dots,S_n \subseteq [u]$$, each of size about $$s$$ and with each element appearing in about $$ns/u$$ sets. A query asks whether $$S_i$$ and $$S_j$$ intersect. There are two obvious solutions: store the answer to every positive query (for random sets of polylogarithmic size there are about $$n^2/u$$ of them, up to polylog factors), or store just the sets and intersect them at query time. The popular belief is that there is **no smooth trade-off** between these two extremes. Thorup states this as:

> **Conjecture 1** (paraphrased). For large enough constants $$a, b$$, consider such instances with set size $$s = \lg^a n$$. Any data structure with constant query time, space $$O\big(n^2/(u \lg^b n)\big)$$, and no false negatives must, on some instance, answer "yes" wrongly on a constant fraction of all $$\binom{n}{2}$$ queries.

**Why it matters.** Pătrașcu, Roditty and Thorup used this conjecture to show hardness for *distance oracles* in sparse graphs (compact structures that answer approximate distance queries) [FOCS 2012]. Set intersection and set disjointness have since become a standard source of conditional space–time lower bounds.

**Status.** Open, as far as I know. Related conjectures about the hardness of set disjointness have been used in a broad line of work on conditional space–time trade-offs, for example [Goldstein, Kopelowitz, Lewenstein, Porat, WADS 2017](https://arxiv.org/abs/1706.05847). <span class="ai-tag ai-none">AI: none (pre-2022)</span> *I am not aware of a proof or refutation of Conjecture 1 itself; please let me know if there is one.*

---

Problem 4: Dynamic 2D range counting {#problem-4}
------

**The question.** Maintain a set of points in the plane under insertions, and answer: how many points lie in a given axis-parallel rectangle? Or, in the decision version, is that number odd or even? Pătrașcu proved that static structures with near-linear space need $$\Omega(\lg n/\lg\lg n)$$ query time [STOC 2007]. He believed the dynamic problem needs $$\tilde{\Omega}(\lg^2 n)$$ time per operation. Even for the parity version, this would have been the **first super-logarithmic lower bound for a dynamic decision problem**.

**Why it matters.** Larsen proved $$\tilde{\Omega}(\lg^2 n)$$ for range counting when points carry $$O(\lg n)$$-bit weights [STOC 2012], the strongest dynamic lower bound known. His technique relies on large answers, which carry more information than a single bit. Boolean (yes/no) problems seemed stuck at $$\Omega(\lg n)$$.

**Status.** Open in its full form; partial progress.

- Larsen, Weinstein and Yu broke the logarithmic barrier for Boolean problems: $$\tilde{\Omega}(\lg^{1.5} n)$$ for dynamic range counting over $$\mathbb{F}_2$$ (that is, parity), and for 2D rectangle stabbing and other problems ([*Crossing the Logarithmic Barrier*](https://arxiv.org/abs/1703.03575), STOC 2018). This settles the "first super-logarithmic Boolean lower bound" part of the problem. <span class="ai-tag ai-none">AI: none (pre-2022)</span>
- Recent papers reach $$\Omega\big((\lg n/\lg\lg n)^2\big)$$ for other Boolean dynamic problems (see Problem 2, including their AI tags). *As far as I know, the conjectured $$\tilde{\Omega}(\lg^2 n)$$ bound for 2D range parity itself is still open.*

---

Problem 5: Succinct dictionaries {#problem-5}
------

**The question.** Store a set of $$n$$ keys from a universe $$[u]$$ in space close to the information-theoretic minimum $$H = \lg\binom{u}{n}$$, and answer membership queries quickly. Pătrașcu's *Succincter* (FOCS 2008) achieves space $$H + O\big(H/\lg^t H\big)$$ with query time $$O(t)$$ for many problems. For some of them, matching lower bounds were later shown with Viola [SODA 2010], but not for dictionaries. Can dictionaries do better? The hope came from the "trits" problem (storing base-3 digits), where Dodis, Pătrașcu and Thorup achieved $$H + O(1)$$ bits with constant query time [STOC 2010].

**Status.** Largely answered: yes, dictionaries can do much better.

- Yu gave a static dictionary using $$H + \mathrm{poly}\lg n$$ bits (plus a tiny term) with *expected* constant query time ([*Nearly Optimal Static Las Vegas Succinct Dictionary*](https://arxiv.org/abs/1911.01348), STOC 2020). <span class="ai-tag ai-none">AI: none (pre-2022)</span>
- Hu, Liang, Yu, Zhang and Zhou achieved $$H + n^{\varepsilon}$$ bits with *worst-case* constant query time ([*Optimal Static Dictionary with Worst-Case Constant Query Time*](https://arxiv.org/abs/2412.10655), 2024). <span class="ai-tag ai-none">AI: none stated</span>

Both rely on a small lookup table that depends only on $$u$$ and $$n$$ (and on random bits for hashing). For related problems where Succincter-type trade-offs are optimal, see, for example, Liang and Zhou, [*Optimal Static Fully Indexable Dictionaries*](https://arxiv.org/abs/2504.19350) (ICALP 2025). <span class="ai-tag ai-none">AI: none stated</span>

---

Further reading
------

- [Mihai Pătrașcu's homepage](https://people.csail.mit.edu/mip/) (kept by MIT), with his papers.
- His blog, *WebDiarios de Motocicleta*, an opinionated and funny window into research.
- Remembrances on [Computational Complexity](https://blog.computationalcomplexity.org/2012/06/mihai-patrascu-1982-2012.html), [Gödel's Lost Letter](https://rjlipton.com/2012/06/08/mihai-patrascu-1982-2012/), [Windows on Theory](https://windowsontheory.org/2012/06/14/the-art-of-reductions/), and [Shtetl-Optimized](https://scottaaronson.blog/?p=1059).

*Disclosure: several of the recent results on Problem 2 are my own work. Their AI tags follow the AI-methodology sections of the papers.*

<style>
.ai-tag { display: inline-block; font-size: 0.75em; line-height: 1.4; padding: 0.05em 0.5em; margin-left: 0.25em; border-radius: 0.6em; border: 1px solid; vertical-align: 0.1em; }
.ai-note { font-size: 0.85em; color: #666; }
.ai-none { color: #555; border-color: #bbb; background: #f5f5f5; }
.ai-assisted { color: #7a4d00; border-color: #e0b35c; background: #fff6e0; }
.ai-generated { color: #8a1c1c; border-color: #e08a8a; background: #fdecec; }
.status-table tr.st-resolved td { background: #eaf6ec; }
.status-table tr.st-close td { background: #f3f8e3; }
.status-table tr.st-early td { background: #fff3e0; }
.status-table tr.st-open td { background: #f5f5f5; }
.st-badge { display: inline-block; font-weight: 600; font-size: 0.85em; padding: 0.05em 0.5em; border-radius: 0.6em; border: 1px solid; margin-right: 0.3em; white-space: nowrap; }
.st-resolved .st-badge { color: #1e6b2e; border-color: #8cc79a; background: #fff; }
.st-close .st-badge { color: #4d6a0f; border-color: #b5cf6e; background: #fff; }
.st-early .st-badge { color: #8a4a00; border-color: #e7a95a; background: #fff; }
.st-open .st-badge { color: #555; border-color: #bbb; background: #fff; }
</style>
