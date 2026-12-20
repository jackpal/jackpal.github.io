---
title: Solving Advent of Code 2026 with Coding Agents
description: Empirical measurements of four frontier LLMs, Python vs. Rust, deterministic harness design, library usage, and token costs across all 12 days of Advent of Code 2026.
date: 2026-12-12 12:00:00
tags: [advent_of_code, llms, python, rust, agents]
---

This post summarizes what I learned from running automated coding agents across all 12 days of [Advent of Code 2026](https://adventofcode.com/2026), along with supporting benchmarks from earlier [Advent of Code](https://adventofcode.com/) seasons.

Four models were raced in parallel across two languages (Python 3.15 and Nightly Rust), for eight model-language pairs per puzzle:

- Gemini 4 Hydrogen (Low)
- Gemini 4 Neon (Low)
- Claude Sonnet 5.5 (Medium)
- Claude Opus 5.5 (Low)

All eight arms solved all 12 days (24 stars total). Across the final 96-run matrix (12 days × 8 arms, 184 solved puzzle parts), there were zero model escalations and almost no incorrect submissions.

Three findings stood out:

1. **Fast models writing Python dominated time-to-solution—even on the hardest days.** Python won fastest wall-clock solve time on all 12 days (272 s total for Sonnet 5.5 and 310 s for Hydrogen across the entire contest), because saving 15–30 seconds of code generation easily outweighed saving a few hundred milliseconds of program execution time.
2. **Rust and deeper-thinking models traded generation speed for much faster programs.** Rust averaged 14 ms execution time vs. 405 ms in Python (up to 16.4× faster on compute-heavy days), while Gemini 4 Neon's extra reasoning produced Python solutions that ran more than 3× faster than Sonnet's or Hydrogen's Python.
3. **Eliminating the agent tool loop made solving both fast and cheap.** Replacing open-ended shell tool loops with a deterministic host-side harness (fetch once, single-turn code generation, host-side testing and submission) let every arm finish all 12 days cleanly for **$0.68–$1.87** in total API token cost.

![Time-to-solution vs. mean execution time across all 8 arms](/assets/posts/2026-12-12-aoc2026-solve-vs-runtime.svg?v=2)

<!--more-->

## Minimizing Load on the Advent of Code Servers

Before describing the system, it is worth stating how it interacted with [adventofcode.com](https://adventofcode.com/). Automated traffic can easily abuse a volunteer-run contest if not carefully bounded, so the harness enforced strict server-load safeguards:

- **Single shared HTTP client and fetch-once caching:** Even with eight arms racing concurrently, the harness fetched each puzzle description and input file at most once and cached both to local disk. No pre-unlock polling was performed; the runner waited for the scheduled midnight EST unlock before issuing a single fetch.
- **No blind submissions:** Every candidate program had to pass all examples from the puzzle description locally, pass output-format checks (single line, no `?` OCR placeholders, no floating-point decimals), and respect any prior `TOO_LOW` / `TOO_HIGH` bounds recorded by sibling arms before a network submission was allowed.
- **Single-winner submission gating:** In sprint mode, the first arm to pass local checks submitted its answer to Advent of Code. Once accepted, all slower arms verified their answers locally against the cached accepted answer without making additional HTTP requests. On high-risk parts (such as Part 2 puzzles lacking an example or inputs with duplicate left-hand-side keys), the gate held until two independent arms agreed or triggered a local disagreement check without contacting the server.
- **Rate-limit compliance:** Any rate-limit response from the server was honored using the server's requested wait interval.

## The Structure of Advent of Code Problems

As Eric Wastl notes on the [Advent of Code About page](https://adventofcode.com/about), "every problem has a solution that completes in at most 15 seconds on ten-year-old hardware." In practice, every puzzle admits an algorithm that runs in a few seconds or less in plain Python on an ordinary computer.

Because of this constraint, Advent of Code is primarily a problem of algorithm selection rather than software engineering. Once you identify the right model for the problem—dynamic programming, shortest path, constraint propagation, modular arithmetic, or graph contraction—writing the implementation is usually straightforward and under a hundred lines of code.

The 2026 contest showed that current frontier LLMs can reliably choose the right algorithm for every puzzle in the contest and then implement it cleanly with very few mistakes.

## Which Days Were Hardest for the LLMs?

The 12 puzzles in 2026 divided clearly into two difficulty bands. Days 1–6 and Day 8 were solved quickly across all arms (median wall-clock time 10–27 seconds), Day 11 sat in the middle (41 seconds), and four days stood out as substantially harder:

- **Day 7 (Lava Flows):** An overdetermined linear-constraint puzzle whose 791-line input contained 195 duplicated left-hand-side identifiers and a Part 2 description with no worked example. During the live run, the harness's 25-line input preview (first 20 and last 5 lines) hid both the repeated keys and the Part 2 target lines inside the 766 omitted middle lines, causing models to assume unique keys and make wrong guesses. Afterward, I added two generic input-summary heuristics to the preview builder—reporting duplicate keys whenever a truncated input uses `key: val` / `key = val` / `key -> val` lines, and grepping omitted lines for identifiers highlighted in Part 2 `<code>` tags—to restore context a full-file reader would see immediately. Re-running Day 7 with that generic preview allowed all eight arms to solve it cleanly in 24–67 seconds.
- **Day 9 (Peaceful Parlor):** Reconstructing a single closed loop on a 140 × 140 grid using constraint propagation and subtour elimination (median 57.5 s).
- **Day 10 (Icy Expanse):** Bipartite matching in Part 1 followed by synchronized broadcast A* search in Part 2 (median 49.4 s).
- **Day 12 (Unfathomable Workshop):** Hierarchical 4-port contraction on recursively expanded fractal grids. This was the hardest puzzle of the year for the LLMs, with the highest median solve time (79.9 s), highest output token count (114K tokens across 8 arms), and the largest variance across arms (41.5 s to 307.6 s).

![Advent of Code 2026 solve time and output tokens by day](/assets/posts/2026-12-12-aoc2026-difficulty-by-day.svg?v=2)

## Models and Languages: Solve Time vs. Execution Speed

Across the 12-day season, two consistent trade-offs appeared:

1. **Simpler models wrote code much faster; deeper-thinking models wrote code that ran faster.**
   - `claude-sonnet-5-5-medium` (Python) had the lowest cumulative 12-day solve time (272.0 s, median 16.4 s per day) and was fastest on 7 of 12 days in the clean matrix.
   - `gemini-4-hydrogen-low` (Python) was close behind at 310.4 s total and won 16 of 23 live first-to-solve parts, including Day 9 (28.0 s) and Day 12 (41.5 s).
   - `gemini-4-neon-low` spent roughly 65–70% of its output tokens on internal reasoning, making it the slowest to finish (634.8–652.5 s total, ~42 s median). However, its Python solutions averaged **57.3 ms** execution time—more than 3× faster than Sonnet or Hydrogen Python and 20× faster than Opus Python.
2. **Rust was slower to write, but ran much faster.**
   - Python won fastest wall-clock solve time on **12 of 12 days**.
   - On execution time, Rust and Python were nearly tied on easy I/O-bound days (Days 1–6: 10–18 ms, 1.1×–1.3× difference). On compute-heavy days, Rust pulled far ahead: **6.0×** faster on Day 9, **10.4×** on Day 12, and **16.4×** on Day 10 (27.2 ms vs. 447.0 ms). Overall mean execution time was **14.0 ms** in Rust vs. **405.2 ms** in Python (**28.9×**).

| Model | Lang | 12-Day Wall | Median / Day | Mean Exec | Mean Compile | Attempts (23 parts) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Claude Sonnet 5.5 (Med) | Python | **272.0 s** | 16.4 s | 179.4 ms | 0.0 ms | 23 |
| Gemini 4 Hydrogen (Low) | Python | 310.4 s | 22.4 s | 191.9 ms | 0.0 ms | 24 |
| Claude Opus 5.5 (Low) | Python | 319.5 s | 19.0 s | 1,192.4 ms | 0.0 ms | 23 |
| Claude Opus 5.5 (Low) | Rust | 372.2 s | 23.9 s | 17.4 ms | 128.6 ms | 23 |
| Gemini 4 Hydrogen (Low) | Rust | 389.7 s | 27.4 s | **12.3 ms** | 148.6 ms | 23 |
| Claude Sonnet 5.5 (Med) | Rust | 596.2 s | 20.0 s | 13.9 ms | 149.0 ms | 25 |
| Gemini 4 Neon (Low) | Rust | 634.8 s | 41.7 s | 12.6 ms | 135.0 ms | 23 |
| Gemini 4 Neon (Low) | Python | 652.5 s | 43.1 s | **57.3 ms** | 0.0 ms | 23 |

![Rust vs. Python median execution time by day](/assets/posts/2026-12-12-aoc2026-rust-vs-python-exec.svg?v=2)

Taken together, the dominant strategy for **time-to-solution** was clear: **use fast, low-overhead models writing in Python, even on the hardest days.** A 400 ms Python program that finishes generation 20 seconds earlier beats a 20 ms Rust program by 19.6 seconds. Rust and deeper-thinking models are still useful as consensus verifiers or as insurance against an occasional brute-force Python timeout, but they do not win the race.

## Historic Five-Language Benchmark

Before the 2026 contest began, I also ran a matched five-language benchmark on 37 historic puzzles (all 25 days of 2015 and all 12 days of 2025, 185 matched runs using `gemini-4-neon-low`) comparing **Python**, **JavaScript (Bun)**, **Go**, **C++**, and **Rust**.

| Language | Median Wall | Mean Wall | #1 Wins (of 37) | Mean Compile | Mean Exec |
| --- | ---: | ---: | ---: | ---: | ---: |
| Python | **66.1 s** | **67.2 s** | **16 (43.2%)** | 0.00 s | 226.5 ms |
| JavaScript (Bun) | 68.3 s | 71.7 s | 9 (24.3%) | 0.00 s | 50.9 ms |
| Go | 69.6 s | 73.0 s | 8 (21.6%) | 0.40 s | 23.2 ms |
| C++ | 76.1 s | 79.4 s | 1 (2.7%) | 1.36 s | 29.9 ms |
| Rust | 78.4 s | 79.3 s | 3 (8.1%) | 0.43 s | **20.4 ms** |

Three results stood out:

- **Python dominated the dynamic languages** (66.1 s median vs. 68.3 s for JavaScript/Bun, winning 43.2% of days) and first-order stochastically dominated Go, C++, and Rust across all quantiles.
- **Rust dominated the ahead-of-time compiled languages on execution speed** (20.4 ms mean vs. 23.2 ms for Go and 29.9 ms for C++), though Go was faster to generate among compiled languages.
- **Compilation time was not the main bottleneck.** Cargo compilation added only 0.43 s per day on average. Over 90% of Python's ~12-second lead over Rust occurred inside the LLM's generation and self-test loop: Python solutions required fewer tokens, less boilerplate, and fewer type or borrow-checker fixes.

## Libraries Used in the Solutions

I pre-installed a full scientific stack for Python (`numpy`, `scipy`, `networkx`, `z3`, `sympy`) and eight common crates for Rust (`rustc_hash`, `itertools`, `regex`, `num`, `petgraph`, `rayon`, `pathfinding`, `good_lp`), and listed them in the prompt.

In practice, the LLMs rarely needed third-party libraries because implementing the algorithms directly using standard libraries was straightforward. Across 2026, 20 of 23 Python solutions used only the standard library, and `rustc_hash` was the only external crate imported in Rust.

### Python Library Usage

| Library / Symbol | Kind | 2026 (23 files) | All Years 2015–2026 (536 files) | Notable Usage |
| --- | --- | ---: | ---: | --- |
| `collections.deque` | stdlib | 6 | 56 | BFS / shortest-path queues |
| `re` | stdlib | 2 | 89 | Input parsing |
| `collections.defaultdict` | stdlib | 2 | 44 | Adjacency lists & sparse grids |
| `math` | stdlib | 5 | 31 | `gcd`, `lcm`, `prod`, `isqrt` |
| `collections.Counter` | stdlib | 2 | 25 | Frequency counting (9× on Days 1–5) |
| `itertools` | stdlib | 0 | 24 | Combinations & permutations |
| `heapq` | stdlib | 2 | 20 | Dijkstra & A* priority queues |
| `functools.cache` / `lru_cache` | stdlib | 0 | 12 | Top-down memoization / DP |
| `numpy` | third-party | 2 | 32 | 2026 Day 7 Part 2, Day 10 Part 1 |
| `scipy` | third-party | 1 | 3 | 2026 Day 10 Part 1 (`linear_sum_assignment`) |
| `z3` | third-party | 1 | 1 | 2026 Day 9 Part 2 (140 × 140 loop solver) |
| `sympy` / `networkx` | third-party | 0 | 0 | Pre-installed, never needed |

### Rust External Crate Usage

| Crate | 2026 (23 files) | All Years 2015–2026 (536 files) | Notable Usage |
| --- | ---: | ---: | --- |
| `rustc_hash` (`FxHashMap` / `FxHashSet`) | 7 | 137 | Fast non-cryptographic hashing |
| `rayon` | 0 | 7 | Parallel search on heavy historic days |
| `itertools` | 0 | 4 | Iterator combinators |
| `regex` | 0 | 4 | Input parsing |
| `num` | 0 | 3 | Arbitrary-precision / rational math |
| `petgraph` / `pathfinding` / `good_lp` | 0 | 0 | Pre-installed, never needed |

Historically, Python's `collections.Counter` is particularly useful on early-day puzzles (appearing 25 times overall, including 9 times in Days 1–5). Advent of Code 2026 Day 1 Part 1 was a textbook example—the entire working solution is three lines of logic:

```python
from collections import Counter
import math
import sys


def solve(text: str) -> str:
    ids = [int(line) for line in text.splitlines() if line.strip()]
    top3 = [item for item, _ in Counter(ids).most_common(3)]
    return str(math.prod(top3))
```

## The Deterministic Harness and Prompt

Early experiments with general-purpose agent loops showed that letting an LLM drive the shell directly wasted tens of seconds per puzzle on routine tool calls: reading files, writing files, running `pytest` or `cargo test`, re-reading stdout, and invoking a submit command.

To eliminate that overhead, I built a deterministic host-side harness ("Turbo mode"):

1. **Pre-warmed session:** About 8 seconds before unlock, the harness spawned a persistent `stream-json` CLI session for each arm and pre-warmed Cargo dependencies.
2. **Single-turn no-tools code generation:** At unlock, the harness fetched the puzzle HTML and input once, converted the HTML to plain text, attached a compact input preview (full input if ≤ 2,500 chars, or head/tail plus structural diagnostics such as duplicate-key warnings), and sent a single prompt instructing the model **not** to call any tools.
3. **Host-side extraction, test gating, and execution:** The harness extracted the fenced code block from the model's reply, wrote it to an isolated file, compiled it (for Rust, with `RUST_MIN_STACK=64MB` so recursive `cargo test` runs do not overflow macOS's 2 MB worker-thread stack), ran the embedded example tests (`--test` or `cargo test`), ran the program on the real input with a 15-second Attempt-1 timeout (8 seconds on Rust dev before falling back to `--release`), validated output format, and submitted via the consensus/sprint gate.
4. **Warm Part 2 continuation and targeted escalation:** Once Part 1 was accepted, Part 2 was sent into the same warm conversation so Part 1's context was served from the prompt cache. Only if an arm failed on the real input after passing examples—or timed out thinking—did the harness switch that arm into a tool-enabled recovery session where it could inspect `input.txt` directly.

Here is the core Python prompt contract used for Part 1:

```text
Solve Advent of Code 2026 Day 1 Part 1 in Python 3.15 as fast and accurately as possible.

Requirements:
- IMPORTANT: Do NOT call any tools (read_file, write_file, edit_file, run_command, etc.).
  The harness saves, compiles (if needed), runs example tests (if enabled), executes on
  full stdin, and submits automatically.
- Output ONLY a single fenced ```python ... ``` code block with zero prose before or after.
- Define `def solve(text: str) -> str:` and `def run_tests() -> None:` (`assert solve(...) == ...`
  covering EVERY example input & expected output; decode any ASCII-art letters directly so
  `solve` returns the exact final string).
- End with:
  import sys
  if __name__ == "__main__":
      if "--test" in sys.argv:
          run_tests()
      else:
          print(solve(sys.stdin.read()), flush=True)
- Pre-installed libraries available: numpy, scipy, networkx, z3 (z3-solver), sympy, plus
  Python 3.15 stdlib. Keep complexity fast (<10s).
```

Keeping the happy path completely deterministic—and reserving full agentic tool use strictly for genuine edge cases—cut typical solve times from 60–80 seconds down to 5–30 seconds and avoided unnecessary API round-trips.

## Token Usage and Dollar Cost

Every run logged uncached input tokens, output tokens (including thinking tokens), and cache-read tokens. Using published 2026 API rack rates—Gemini 4 Hydrogen ($1.50 / $7.50 / $0.075 per 1M input / output / cache read), Claude Sonnet 5.5 ($2.00 / $10.00 / $0.10), Gemini 4 Neon ($3.00 / $15.00 / $0.15), and Claude Opus 5.5 ($4.00 / $20.00 / $0.20)—the cost of running the entire 12-day contest was surprisingly small:

| Model | Lang | Input | Output | Thinking* | Cache Read | API Rack $ (96 runs) | All-111 Runs $ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Sonnet 5.5 (Med) | Python | 157,631 | 33,500 | — | 300,869 | **$0.68** | $1.15 |
| Gemini 4 Hydrogen (Low) | Python | 226,076 | 56,026 | 33,357 | 268,928 | **$0.78** | $0.84 |
| Gemini 4 Hydrogen (Low) | Rust | 199,614 | 70,632 | 37,007 | 192,415 | **$0.84** | $2.58 |
| Claude Sonnet 5.5 (Med) | Rust | 209,807 | 77,192 | — | 609,212 | **$1.25** | $2.33 |
| Claude Opus 5.5 (Low) | Python | 151,320 | 29,494 | — | 282,126 | **$1.25** | $2.51 |
| Claude Opus 5.5 (Low) | Rust | 159,201 | 38,617 | — | 282,555 | **$1.47** | $2.58 |
| Gemini 4 Neon (Low) | Rust | 181,923 | 83,039 | 54,380 | 122,704 | **$1.81** | $2.18 |
| Gemini 4 Neon (Low) | Python | 189,583 | 85,048 | 59,704 | 137,461 | **$1.87** | $2.22 |
| **Total (All 8 Arms)** | — | **1,475,155** | **473,548** | **184,448** | **2,196,270** | **$9.95** | **$16.38** |

*\*`thinking_tokens` are reported separately on Gemini and are already included inside `output_tokens` (not double-counted). Anthropic includes reasoning tokens in `output_tokens`.*

![Full-season API cost breakdown across all 8 arms](/assets/posts/2026-12-12-aoc2026-token-cost.svg?v=2)

A few practical cost observations:

- **All eight arms combined cost $9.95 at full API rack rates** for the clean 96-run matrix (and **$16.38** across all 111 database runs including live Day 7 and Day 12 retries and escalations). A single arm for the entire 12-day contest cost between **$0.68** and **$1.87**.
- **Prompt caching mattered:** Keeping Part 1 and Part 2 in the same warm session produced 2.20M cache-read tokens (59.8% of all input tokens processed), saving **$5.27** (34.6%) compared to uncached input ($15.22 → $9.95).
- **Subscription vs. API:** Compared to a $200/month coding subscription (Google AI Ultra or Claude Max), the entire eight-arm 2026 contest consumed less than **5% of a single month's fee** at full API rack rates. Under an existing heavily-used $200/month subscription—where effective per-token rates are roughly 10–33% of API rack prices—the amortized cost of all eight arms across the full contest is roughly **$1.00–$3.30** (about **$0.07–$0.23** per single arm). Conversely, if paying solely to run Advent of Code, pay-as-you-go API billing is roughly 20× cheaper than a $200/month plan.

## Summary

For Advent of Code 2026, current LLMs consistently identified the right algorithm and wrote working implementations on the first try. The main engineering leverage was no longer getting the model to solve the puzzle—it was removing tool-call latency from the happy path, surfacing structural input hazards before code generation, keeping server load minimal, and letting fast models write concise Python while reserving Rust and deeper reasoning for verification and runtime speed.
