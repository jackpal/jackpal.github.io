---
title: Benchmarking Gemini Helium on Advent of Code 2026
description: Re-running all 12 days of Advent of Code 2026 with Gemini Helium (Low) in Python and Rust using the same deterministic harness, comparing solve time, execution speed, and token efficiency against Gemini 4 Hydrogen and the rest of the 2026 field.
date: 2026-12-18 14:30:00
tags: [advent_of_code, llms, python, rust, agents, benchmarks]
---

In my [earlier post on solving Advent of Code 2026 with coding agents](/2026/12/12/Advent_of_Code_2026_with_Coding_Agents.html), four models (Gemini 4 Hydrogen, Gemini 4 Neon, Claude Sonnet 5.5, and Claude Opus 5.5) raced across all 12 days of [Advent of Code 2026](https://adventofcode.com/2026) in both Python and Rust.

With the release of **Gemini Helium**, I replaced `gemini-4-hydrogen-low` with `gemini-helium-low` in the same deterministic harness and re-ran all 12 puzzles (23 solved parts per language) offline against the locally cached puzzle archive.

Three findings stood out:

1. **Helium set a new fastest time in both languages.** Cumulative 12-day wall-clock solve time dropped to **206.3 s** in Python (33.5% faster than Hydrogen and 24.2% faster than the previous overall leader, Claude Sonnet 5.5 Python at 272.0 s) and **257.4 s** in Rust (34.0% faster than Hydrogen Rust—and faster than every other model's *Python* arm).
2. **Helium wrote faster Python code while thinking less.** Mean Python execution time fell from **191.9 ms** (Hydrogen) to **88.6 ms** (2.17× faster), even as output tokens dropped by **31%** and thinking tokens dropped by **42%–48%**.
3. **Accuracy was 100% on the first attempt.** Across all 46 language-parts (23 Python + 23 Rust), Helium solved every part on attempt 1 with zero submission retries, zero escalations, and unanimous Python/Rust consensus on all 12 days.

![Gemini Helium vs. original 8 arms: 12-day solve time vs. mean execution time](/assets/posts/2026-12-18-helium-vs-field-scatter.svg)

<!--more-->

## 12-Day Standings Across All 10 Arms

Adding `gemini-helium-low` (Python and Rust) to the 8-arm matrix from the original benchmark shifts the speed/runtime frontier significantly to the left:

| Model | Lang | 12-Day Wall | Median / Day | Mean Exec | Mean Compile | Attempts (23 pts) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **Gemini Helium (Low)** | **Python** | **206.3 s** | **17.3 s** | **88.6 ms** | 0.0 ms | **23** |
| **Gemini Helium (Low)** | **Rust** | **257.4 s** | **18.1 s** | **20.7 ms** | 187.6 ms | **23** |
| Claude Sonnet 5.5 (Med) | Python | 272.0 s | 16.4 s | 179.4 ms | 0.0 ms | 23 |
| Gemini 4 Hydrogen (Low) | Python | 310.4 s | 22.4 s | 191.9 ms | 0.0 ms | 24 |
| Claude Opus 5.5 (Low) | Python | 319.5 s | 19.0 s | 1,192.4 ms | 0.0 ms | 23 |
| Claude Opus 5.5 (Low) | Rust | 372.2 s | 23.9 s | 17.4 ms | 128.6 ms | 23 |
| Gemini 4 Hydrogen (Low) | Rust | 389.7 s | 27.4 s | 12.3 ms | 148.6 ms | 23 |
| Claude Sonnet 5.5 (Med) | Rust | 596.2 s | 20.0 s | 13.9 ms | 149.0 ms | 25 |
| Gemini 4 Neon (Low) | Rust | 634.8 s | 41.7 s | 12.6 ms | 135.0 ms | 23 |
| Gemini 4 Neon (Low) | Python | 652.5 s | 43.1 s | 57.3 ms | 0.0 ms | 23 |

A notable detail in the table is that **Helium Python's mean execution time (88.6 ms)** is less than half of Hydrogen's (191.9 ms) and Sonnet's (179.4 ms), approaching the 57.3 ms runtime of the much slower, deeper-thinking Neon Python arm. In Rust, Helium averaged 20.7 ms (slightly above Hydrogen's 12.3 ms due to a 194 ms Day 9 Part 2 run, while every other Rust part ran in 5–74 ms).

## Day-by-Day Paired Comparison: Helium vs. Hydrogen

Comparing matched days against `gemini-4-hydrogen-low` shows that Helium's speedup is consistent across the season and largest on the hardest puzzles:

- **Python:** Helium was faster than Hydrogen on **11 of 12 days** (exact paired log-ratio permutation `p = 0.0020`). The only slower day was Day 9 (30.7 s vs. 28.0 s). On Day 7, Helium cut solve time from 66.9 s (2 attempts) to 20.0 s (1 attempt, 3.3× faster); on Day 11 from 41.0 s to 17.5 s (2.3×); and on Day 12 from 41.5 s to 21.1 s (2.0×).
- **Rust:** Helium was faster on **8 of 12 days** (`-34.0%` cumulative wall-clock time; paired log-ratio permutation `p = 0.0703`). On the easy early days (Days 1–5), Helium and Hydrogen were within a few seconds of each other; on the harder second half, Helium pulled far ahead: Day 9 (29.8 s vs. 54.5 s, 1.8×), Day 10 (28.6 s vs. 43.7 s, 1.5×), Day 11 (16.9 s vs. 71.4 s, 4.2×), and Day 12 (24.0 s vs. 58.7 s, 2.4×).

![Day-by-day paired solve time comparison: Gemini Helium vs. Gemini 4 Hydrogen](/assets/posts/2026-12-18-helium-vs-hydrogen-by-day.svg)

## Token Efficiency

Helium achieved these faster wall-clock times largely by generating fewer reasoning tokens without sacrificing solution quality:

| Model | Lang | Output Tokens | Thinking Tokens* | Cache Read | Wall Time |
| --- | --- | ---: | ---: | ---: | ---: |
| **Gemini Helium (Low)** | **Python** | **38,800** | **19,301** | 296,981 | **206.3 s** |
| Gemini 4 Hydrogen (Low) | Python | 56,026 | 33,357 | 268,928 | 310.4 s |
| **Gemini Helium (Low)** | **Rust** | **48,478** | **19,079** | 363,378 | **257.4 s** |
| Gemini 4 Hydrogen (Low) | Rust | 70,632 | 37,007 | 192,415 | 389.7 s |

*\*Gemini reports `thinking_tokens` as a subset of `output_tokens`.*

Across both languages, Helium used **31% fewer output tokens** and **42%–48% fewer thinking tokens** than Hydrogen. Notably, Helium's Rust arm spent almost the exact same number of thinking tokens as its Python arm (19,079 vs. 19,301), with the remaining ~9.7K output-token difference coming from Rust syntax and boilerplate.

## Code Quality and Reliability

Inspecting the 46 generated solutions shows where the runtime and reliability gains came from:

- **First-pass compile and test hygiene:** 45 of 46 language-parts compiled and passed all embedded example tests on the first turn. Across all 23 Rust programs, there was only one compiler error total—a missing `'a` lifetime annotation on a closure parameter in Day 7 Part 2—which Helium fixed in a single repair turn.
- **Runtime and algorithmic choices:** In Python, Helium achieved its 2.17× speedup over Hydrogen with similar median file length (48 vs. 47 non-blank lines) and 14% fewer non-thinking output tokens. On Day 9 Part 2 (the 140 × 140 loop solver), Helium solved the puzzle in 59.1 ms using pure-Python constraint propagation and backtracking rather than `z3`. In Rust, excluding Day 9 Part 2's 194.0 ms run, the remaining 22 parts averaged 12.8 ms—effectively tied with Hydrogen's 12.3 ms.
- **Library usage:** 21 of 23 Python parts used only the standard library (`numpy` on Day 4 Part 2 and Day 10 Part 1, `scipy` on Day 10 Part 1). In Rust, `rustc_hash` (`FxHashMap` / `FxHashSet`) was the only external crate imported (9 of 23 parts).

## Complete Per-Day Results (`gemini-helium-low`)

All 24 runs executed offline against the cached 2026 puzzle archive using the same single-turn zero-tool Turbo harness described in the [original post](/2026/12/12/Advent_of_Code_2026_with_Coding_Agents.html), with zero HTTP requests to `adventofcode.com`.

| Day | Python Wall | Rust Wall | Python Exec (P1 / P2) | Rust Exec (P1 / P2) | Parts Solved (Py / Rs) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 8.3 s | 18.2 s | 19.4 / 17.8 ms | 8.9 / 9.7 ms | 2 / 2 |
| 2 | 11.5 s | 13.4 s | 18.1 / 18.1 ms | 8.3 / 6.6 ms | 2 / 2 |
| 3 | 18.7 s | 18.0 s | 19.4 / 77.4 ms | 4.9 / 13.9 ms | 2 / 2 |
| 4 | 14.2 s | 16.3 s | 18.0 / 76.2 ms | 8.8 / 8.4 ms | 2 / 2 |
| 5 | 10.3 s | 16.1 s | 22.8 / 32.1 ms | 7.0 / 10.4 ms | 2 / 2 |
| 6 | 17.2 s | 21.0 s | 21.4 / 21.7 ms | 9.7 / 5.3 ms | 2 / 2 |
| 7 | 20.0 s | 38.2 s | 23.2 / 30.6 ms | 6.5 / 8.6 ms | 2 / 2 |
| 8 | 13.1 s | 16.8 s | 17.1 / 16.4 ms | 5.8 / 9.8 ms | 2 / 2 |
| 9 | 30.7 s | 29.8 s | 36.8 / 59.1 ms | 11.7 / 194.0 ms | 2 / 2 |
| 10 | 23.9 s | 28.6 s | 274.6 / 585.0 ms | 7.9 / 73.9 ms | 2 / 2 |
| 11 | 17.5 s | 16.9 s | 17.7 / 305.0 ms | 7.9 / 25.2 ms | 2 / 2 |
| 12 | 21.1 s | 24.0 s | 309.3 ms | 23.4 ms | 1 / 1 |
| **Total / Mean** | **206.3 s** | **257.4 s** | **88.6 ms** | **20.7 ms** | **23 / 23** |
