# CodeSignal GCA Practice: Where to Find Free Tests, What the 4 Modules Actually Cover, and How the 200–600 Score Works

CodeSignal runs a free official practice mode for the General Coding Assessment: sign up for a free developer account, and you get 2 coding questions with a 5-hour window, refreshed with a new set every 24 hours. The real GCA is 4 questions in 70 minutes, scored between 200 and 600. That's the whole baseline, and this guide covers everything else you need before test day: the official module breakdown (with what's explicitly excluded), how scoring really works, a question order strategy from candidates who've taken it multiple times, and a realistic one-week prep plan.

> **Quick take:** Start with the free official practice, then run at least two full timed simulations. If your bottleneck is recalling the right pattern fast (hashmaps, two pointers, sliding window), a structured course like AlgoMonster Pro at **$99/year** or **$189 lifetime** is the paid option most candidates actually need. 👉 [Check AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)

## What the GCA actually tests (from CodeSignal's official framework)

CodeSignal publishes a General Coding Skills Evaluation Framework that spells out what each of the four questions covers, how long it should take, and what it deliberately leaves out. Most prep articles guess at this. Here's the official breakdown:

| Module | Expected time | Expected code | What it tests | Explicitly excluded |
| --- | --- | --- | --- | --- |
| 1. Basic Coding | ~10 min | 5–10 lines | Numbers, basic strings and arrays, usually one loop | Pattern-spotting, any algorithm or optimization |
| 2. Data Manipulation | ~15 min | 10–20 lines | Splitting, comparing, reversing strings and arrays; 1–2 nested loops | Algorithms, optimization |
| 3. Implementation Efficiency | ~20 min | 25–40 lines | Multi-part requirements, 2D arrays, hash maps, staying inside time limits | Graphs, number theory, dynamic programming, advanced data structures |
| 4. Problem Solving | ~30 min | 25–35 lines | Greedy, divide and conquer, two pointers, hash maps or sets to speed up queries | Brain teasers; specialized algorithms like Dijkstra, Kruskal, FFT |

Two things jump out. First, the expected work adds up to roughly 75 minutes, squeezed into a 70-minute window. The GCA's difficulty comes from time pressure and careful implementation, not from obscure topics. Second, the exclusion list is narrow and specific: modules 1–3 don't require graphs or dynamic programming, and module 4 doesn't require named advanced algorithms. If your prep is focused on grinding hard DP problems, you're training the wrong thing.

## How to use the free official practice

The practice space exists to get you comfortable with the CodeSignal IDE and the question structure before a real assessment. Setup takes five minutes:

1. Go to `codesignal.com/developers` and click Sign Up. You can register with Facebook, Google, GitHub, or Twitter, or create a username and password.
2. Log in and open the **Pre-Screens** tab.
3. Select the **PRACTICE** tab to the right of REQUESTS.
4. Click **TAKE A PRACTICE TEST**.

Each practice run gives you 2 coding questions with a 5-hour limit, and you can pull a fresh set every 24 hours. You pick your language during setup or switch inside the IDE. Practice tests are scored too, so you get a read on where you stand before any company invitation is on the line.

One practical note: use the practice runs to test your language choice, not just your skills. Discovering mid-assessment that you don't remember your language's queue syntax is a preventable disaster.

## How the 200–600 score works

Here's the detail that trips up the most candidates. The GCA is scored on a 200–600 scale. That scale replaced the older 300–850 "Coding Score" in 2023, which means Reddit threads celebrating 844 or 849 describe a retired system. If you're reading old posts for calibration, mentally convert anything in the 800s before comparing yourself to it.

The current scoring rules, per CodeSignal's help documentation:

- **Base points** come from the hidden tests your code passes on each question.
- **Bonus points** go only to questions you solve completely, weighted toward the harder ones.
- **Partial credit is real.** Passing some hidden tests earns some points. A brute-force solution that passes half the tests is worth submitting before you touch any optimization.
- **You can submit as many times as you want**, and the highest-scoring submission for each question counts. An early, imperfect submission can only help you.
- **Speed factors in.** Finishing three questions in 20 minutes can score better than finishing all four as the clock runs out.
- **There is no universal passing score.** Each company sets its own cutoff.

Put partial credit and unlimited submissions together and the takeaway is clear: get something submitted for every question early, then optimize. CodeSignal never judges code neatness, so ugly-but-passing beats elegant-but-unfinished.

## A candidate-tested question order: 1 → 2 → 4 → 3

One widely shared Reddit strategy (from a candidate who'd taken 3 GCAs and 10+ practice assessments; note the post dates from the old scoring scale) recommends this order:

- **Q1 first, target 2 minutes.** If it takes longer, something's off with your setup.
- **Q2 next, but bail after 5 minutes.** It's usually a string or array problem that doesn't need an optimized solution, so a quick nested-loop answer is fine. If it's fighting you, move on; it's worth relatively little.
- **Q4 before Q3, always.** Q4 is the hardest and the most valuable. Common Q4 patterns reported by candidates: hashmap optimization, sliding window, two pointers, stack, heap, binary search. Write a brute-force submission immediately, then optimize it, usually by introducing a hashmap to avoid repeated work. (The same thread's claim that each question is worth "exponentially more" is contested, and CodeSignal's official description is softer: bonus points are weighted toward harder questions. Treat the ordering as candidate wisdom, not official math.)
- **Q3 last, with 30–40 minutes left.** These are typically large matrix-implementation problems that rarely need optimization; a straightforward full-matrix pass usually passes the hidden tests. If Q4 is fully solved and Q3 is eating your clock, ending early can score higher than limping through it. Never end early with Q4 unsolved.

## Where structured practice fits, and what AlgoMonster costs

Since the framework confirms the test is about pattern speed rather than exotic topics, prep that drills pattern recognition under time pressure maps directly onto modules 3 and 4. AlgoMonster (algo.monster) is built around exactly that: a small set of repeating patterns, a decision flowchart that maps a new problem to its pattern, around 48 reusable code templates, 300 curated problems, and Speedrun drills for fast recall checks. It also includes an AI teaching assistant and a Discord community.

Full plan lineup as of the most recent check of AlgoMonster's own pricing page (October 2026):

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Limited AI assistant usage, community support | $0 | — | [Start with the free tier](https://algo.monster?fpr=li69) |
| Pro – Yearly | Full Pro content: Core Patterns, Foundation course, templates, flowchart, 300 problems, Speedrun, Low-Level Design, AI interview practice, AI assistant, Discord, plus free updates | $99/yr (about $8.25/mo) | Annual | [Start Pro Yearly at $99](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | Same content as Pro, permanently | $189 one-time (discounted from a $378 list price) | One-time | [Get Lifetime access for $189](https://algo.monster/subscribe?fpr=li69) |

A few honest caveats before you pay:

- **There's no monthly plan.** Paid access means a year up front, at minimum.
- **Prices move.** Independent reviews quote very different numbers, and even AlgoMonster's own pages haven't always agreed ($119 vs $99 for annual). Treat whatever you see as that day's price and confirm it on the checkout page.
- **Refunds are murky.** The Terms and Conditions page had no refund or cancellation section when last checked, and users report that cancelling stops only the next billing period. Some people got refunds by emailing support@algo.monster; others got no reply. If you buy Pro Yearly, set a calendar reminder a week before renewal.
- **Who it's not for:** if you already know the core patterns cold and your real gap is recent company-specific questions, a pattern course adds little. And partner courses like Quant SWE Interview Prep are sold separately, not included.

## FAQ

**Can I Google things during the GCA?**
Yes, for syntax only. CodeSignal explicitly permits searching for syntax-related questions: "how to get a substring in Python," "how to get object keys in JavaScript," or pulling up C++ queue documentation are all fine. Searching for solution logic or implementation tutorials is not. Rules vary per assessment, so read the rules page before you start.

**Can I use AI during the GCA?**
Not on the standard GCA, and the ban includes AI syntax searches. AI use only appears in newer formats: employer-enabled Cosmo (launched May 2025) or the agentic assessment (April 2026), where you build with tools like Claude Code, Cursor, or Codex and explain your decisions to a human reviewer.

**How often can I retake the GCA?**
Two attempts within 30 days, three within 180 days, and each retake requires a new company invitation. Certified results can be shared with multiple companies, each of which decides how old a result it accepts. Space your applications accordingly instead of burning attempts on a cold start.

**Should I take the proctored version?**
Candidates consistently recommend it. If a company requires a proctored GCA and your earlier score was non-proctored, you can't reuse it. CodeSignal aggressively protects its question bank and detects pasted code, so there's no realistic shortcut either way.

**Which test did I actually get?**
Check before you prep. The standard GCA is 4 questions in 70 minutes. The Industry Coding Assessment is one project-style task in 4 levels, up to 90 minutes. And since April 2026, some candidates receive agentic assessments with a completely different skill profile. Preparing for the wrong format wastes your limited retake budget.

## The short version of your prep plan

Do the free official practice first (`codesignal.com/developers`, one set per day) until the IDE and question format feel routine. Run at least two full 70-minute simulations. Drill hashmaps, two pointers, sliding window, and greedy problems under a timer, since that's what module 4 rewards. If pattern recall is what's slowing you down, that's the gap AlgoMonster's pattern-and-flowchart approach is designed to close: 👉 [see AlgoMonster's current Pro plans](https://algo.monster/subscribe?fpr=li69). Before you pay, confirm the live price on the checkout page and, if you go annual, put that renewal reminder on your calendar.
