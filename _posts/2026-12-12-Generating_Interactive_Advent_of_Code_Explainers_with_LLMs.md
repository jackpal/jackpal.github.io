---
title: Generating Interactive Advent of Code Explainers with LLMs
description: How a post-solve LLM pipeline automatically generated standalone, Edward Tufte-inspired interactive HTML explainers for every day of Advent of Code 2026—including a published walkthrough of Day 12.
date: 2026-12-12 12:30:00
tags: [advent_of_code, llms, visualization, agents, svg]
---

In my [companion post on solving Advent of Code 2026 with coding agents](/2026/12/12/Advent_of_Code_2026_with_Coding_Agents.html), eight model-language arms raced to solve each daily puzzle in 10 to 80 seconds. That created an unexpected side effect: when an agent solves a puzzle in fifteen seconds at midnight, I have not even finished reading the problem statement yet.

To make the results genuinely educational to read the next morning, I added a post-solve pipeline that automatically invoked an LLM (`gemini-4-hydrogen-medium`) to generate a standalone, Edward Tufte-inspired interactive HTML explainer for each day of [Advent of Code 2026](https://adventofcode.com/2026).

The most interesting explainer from the contest is **Day 12: Unfathomable Workshop**—the hardest puzzle of the year, involving hierarchical 4-port graph contraction across recursively expanded fractal grids. You can open and step through the full standalone interactive explainer here:

**[Open the Interactive Day 12 Explainer: Unfathomable Workshop →](/assets/posts/2026-12-12-aoc2026-day12-explainer.html)**

![Preview of the Day 12 room-gadget port graph from the interactive explainer](/assets/posts/2026-12-12-aoc2026-day12-preview.svg)

<!--more-->

## Why Automated Explainers Were Useful

When coding agents solve puzzles autonomously, the raw artifacts left behind—a 60-line Python script, a 120-line Rust file, and a row in a SQLite benchmark table—do not explain *why* a particular algorithm was necessary or what made the real input harder than the small example in the problem description.

Running an automated explainer job right after all eight arms finished each day turned those raw artifacts into a readable technical note containing:

1. **Problem summary and naive pitfall:** Why a straightforward grid BFS or brute-force simulation fails on the real input.
2. **Part 1 → Part 2 complexity shift:** How the second half changes the asymptotic class of the problem.
3. **Interactive worked-example stepper:** A vanilla-JavaScript `Prev` / `Next` / `Play` / `Reset` diagram stepping through the small example from the puzzle description.
4. **Real input anatomy:** Quantitative charts (distributions, dimensions, scaling curves) computed directly from the actual `input.txt`.
5. **Cross-model and cross-language benchmarks:** Side-by-side solve times, compile times, and execution times across all eight arms, followed by concise code highlights.

## The Key Design Choice: Programmatic Meta-Generation

Early attempts at asking an LLM to emit a complete HTML explainer with inline `<svg>` diagrams in a single pass ran into predictable failure modes: the model approximated statistics from memory instead of measuring `input.txt`, hallucinated bar lengths, and drifted on SVG coordinates partway through a 40 KB document.

The fix was to change the workflow from **writing HTML directly** to **writing a Python generator script**:

1. **Stage exact inputs:** The harness copied the puzzle prose (`part1.html`, `part2.html`), `input.txt`, the solved Python and Rust source files, and a deduplicated `benchmarks.json` summary into an isolated working directory.
2. **Generate a Python builder script:** The LLM read those files and wrote a self-contained script (`build_explainer.py`) that parsed `input.txt` and `benchmarks.json` directly in Python, computed exact counts and scaling tables, generated all three inline `<svg>` figures programmatically, and wrote a single self-contained HTML5 file with embedded CSS and vanilla JavaScript.
3. **Execute and validate:** The harness ran the builder script and enforced a strict validation gate on the resulting HTML before publishing it:
   - File size at least 4,000 bytes
   - Complete `<html>...</html>` document
   - At least one inline `<svg>` visualization
   - Zero external `<script src="http...">` or `<link href="http...">` CDN dependencies (100% self-contained offline archival)

Having the LLM write code to compute the numbers and emit the SVG eliminated data-accuracy errors completely.

## The Explainer Prompt

Here is the core prompt contract given to `gemini-4-hydrogen-medium` after each day's solve:

```text
Create a clean, Edward Tufte-inspired interactive HTML explainer for
Advent of Code 2026 Day N.

Workflow (fast & programmatic — avoid hand-typing large raw HTML/SVG strings):
1. Read part1.html (and part2.html if present), the solved code, and inspect
   input.txt and benchmarks.json.
2. Write a self-contained Python generator script that:
   - Reads input.txt and benchmarks.json directly in Python to compute exact
     statistics (counts, distributions, min/max, part-to-part scaling).
   - Generates 3 crisp, high data-ink-ratio inline <svg> figures programmatically:
     - Figure 1: Worked Example Visual Trace (step-by-step state diagram).
     - Figure 2: Real Input Anatomy (quantitative distribution / histogram /
       scatter computed from input.txt).
     - Figure 3: Cross-Model & Cross-Language Benchmark Comparison (plotting
       every (language, model) arm with P1+P2 wall-clock breakdown, exec ms,
       and compile ms).
   - Renders the complete single-file HTML5 document with ALL CSS and vanilla JS
     embedded inline and ZERO external CDN links.
3. Run the script and verify the output exists (>= 4000 bytes, contains <svg
   and </html>, zero external script/link tags).

Design & Narrative Requirements:
- Authentic Tufte Typography & Layout: #fffff8 paper ground, #111111 ink,
  serif body (Palatino / Georgia), monospace code, ~60ch prose column with
  responsive right-margin sidenotes, muted palette, hairline rules.
- Interactive Step-Through Widget: Compact vanilla-JS Prev, Next, Play, Reset
  stepper on the worked example.
```

## Featured Example: Day 12 (Unfathomable Workshop)

Among the 12 explainers generated for 2026, [Day 12: Unfathomable Workshop](/assets/posts/2026-12-12-aoc2026-day12-explainer.html) is the strongest example of what this pattern can produce.

Day 12 asks for the shortest path across a recursively expanded workshop where each room can itself contain an entire nested workshop. After 8 recursive expansions, the real input expands to a grid 19<sup>10</sup> ≈ 6.13 × 10<sup>12</sup> cells on a side—making any explicit grid search impossible. The key algorithmic insight is **hierarchical 4-port contraction**: every room (at any recursion depth) interacts with its neighbors only through four doorway ports (`Top`, `Bottom`, `Left`, `Right`), so each room type collapses to a tiny 4×4 distance matrix. Bottom-up dynamic programming computes exact shortest paths across all 9 levels in about 21 ms in Rust.

In the generated Day 12 explainer, the LLM built:

- **An interactive 5×5 room-gadget port graph** with `Prev`, `Next`, `Play`, and `Reset` controls that trace the shortest path hop-by-hop across internal room corridors and doorways (`Total L→R = 40 steps`), visually contrasting 100 port-nodes against 625 raw grid cells.
- **A real-input anatomy panel** pairing a histogram of the 72 reachable mundane port-pair distances (computed directly from `input.txt`) with a log-scale plot showing grid side length and shortest-path distance scaling exponentially across levels `L1` through `L9` (`9.08 × 10¹⁴` steps).
- **An 8-arm benchmark chart** comparing wall-clock solve times and compile/execution times across all four models in both Python and Rust, alongside annotated code excerpts.

## What Still Required a Human Eye

While programmatic generation eliminated factual and mathematical mistakes, LLMs still struggle with **text-bounding-box geometry inside SVGs**. Because the Python generator script emits SVG `<text>` coordinates without rendering fonts through a browser layout engine, long annotations occasionally clip at the right edge of a `viewBox` or graze a nearby data line.

Before publishing the Day 12 explainer linked above, I made three small coordinate/margin adjustments to its embedded SVGs (`viewBox` width on Figures 1 and 3 and the `y` offset of one label on Figure 2). Everything else—the prose, margin sidenotes, statistical calculations, interactive JavaScript stepper, and code analysis—is directly as generated by `gemini-4-hydrogen-medium`.
