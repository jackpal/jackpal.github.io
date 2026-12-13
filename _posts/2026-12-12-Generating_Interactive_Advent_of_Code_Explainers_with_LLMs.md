---
title: Generating Interactive Advent of Code Explainers with LLMs
description: A post-solve pipeline that uses an LLM to generate standalone interactive HTML explainers for Advent of Code 2026 puzzles, with a published example for Day 12.
date: 2026-12-12 12:30:00
tags: [advent_of_code, llms, visualization, agents, svg]
---

As part of the [Advent of Code 2026 agent benchmark](/2026/12/12/Advent_of_Code_2026_with_Coding_Agents.html), I added a post-solve step that uses an LLM (`gemini-4-hydrogen-medium`) to generate a standalone interactive HTML explainer for each day of [Advent of Code 2026](https://adventofcode.com/2026).

Each explainer summarizes the puzzle, explains the algorithm, provides an interactive step-through diagram of the worked example, analyzes the structure of the real input file, and compares benchmark results across all eight model-language arms.

As an example, here is the generated explainer for **Day 12: Unfathomable Workshop**, the hardest puzzle of the 2026 contest:

**[Open the Interactive Day 12 Explainer: Unfathomable Workshop →](/assets/posts/2026-12-12-aoc2026-day12-explainer.html)**

![Preview of the Day 12 room-gadget port graph from the interactive explainer](/assets/posts/2026-12-12-aoc2026-day12-preview.svg)

<!--more-->

## Pipeline Design

Generating a complete HTML document with inline `<svg>` charts in a single LLM output has two common failure modes: the model approximates statistics instead of measuring the actual input file, and SVG coordinates drift across long outputs.

To avoid both issues, the pipeline asks the model to write a Python generator script rather than raw HTML:

1. **Input staging:** After all eight arms finish a day, the harness copies the puzzle HTML (`part1.html`, `part2.html`), `input.txt`, the solved Python and Rust files, and a deduplicated `benchmarks.json` file into a staging directory.
2. **Programmatic generation:** The model reads those files and writes a self-contained Python script (`build_explainer.py`) that parses `input.txt` and `benchmarks.json`, computes exact counts and scaling metrics, generates three inline `<svg>` figures programmatically, and writes a single HTML5 file with embedded CSS and vanilla JavaScript.
3. **Validation and SVG layout audit:** The harness runs the script and verifies that the output is at least 4,000 bytes, contains a complete `<html>...</html>` document and at least one inline `<svg>`, and includes no external `<script>` or `<link>` URLs. It then runs a static SVG layout auditor that estimates rendered text bounding boxes from each element's font family, size, weight, and `text-anchor` to detect `viewBox` clipping, text-on-text overlaps, and text colliding with plotted data lines. If any defects remain, the pipeline triggers an automated repair pass with the exact list of failing labels and coordinates.

Computing the statistics and SVG geometry in Python eliminates arithmetic and data-transcription errors, while the static SVG layout audit catches bounding-box collisions automatically.

## Prompt Structure

The explainer prompt specifies the workflow, required figures, and layout constraints:

```text
Create a clean, Edward Tufte-inspired interactive HTML explainer for
Advent of Code 2026 Day N.

Workflow (programmatic — avoid hand-typing large raw HTML/SVG strings):
1. Read part1.html (and part2.html if present), the solved code, input.txt,
   and benchmarks.json.
2. Write a self-contained Python generator script that:
   - Reads input.txt and benchmarks.json directly in Python to compute exact
     statistics (counts, distributions, min/max, part-to-part scaling).
   - Generates 3 inline <svg> figures programmatically:
     - Figure 1: Worked Example Visual Trace.
     - Figure 2: Real Input Anatomy (computed from input.txt).
     - Figure 3: Cross-Model & Cross-Language Benchmark Comparison (all arms,
       showing wall-clock, exec ms, and compile ms).
   - Renders a single-file HTML5 document with inline CSS and vanilla JS and
     zero external CDN links.
3. Run the script and verify the output (>= 4000 bytes, contains <svg and
   </html>, zero external script/link tags).
4. Run the SVG layout audit gate to check every inline <svg> for viewBox
   clipping, text-on-text overlaps, and text-on-data-line collisions. Fix any
   reported issues in the generator script and re-run until the audit reports
   zero issues.

Design Requirements:
- Serif body, monospace code, ~60ch prose column with margin sidenotes,
  muted palette, and hairline rules.
- Vanilla-JS Prev, Next, Play, Reset stepper on the worked example.
```

## Example: Day 12 (Unfathomable Workshop)

[Day 12: Unfathomable Workshop](/assets/posts/2026-12-12-aoc2026-day12-explainer.html) asks for the shortest path across a recursively expanded grid of rooms. After 8 expansions, the real input has side length 19<sup>10</sup> ≈ 6.13 × 10<sup>12</sup> cells, ruling out explicit grid search. Because each room connects to neighboring rooms only through four doorway ports (`Top`, `Bottom`, `Left`, `Right`), every room type reduces to a 4×4 port-distance matrix, and bottom-up dynamic programming solves all 9 levels in about 21 ms in Rust.

The generated explainer includes:

- **Figure 1 (Interactive stepper):** A 5×5 room-gadget port graph with `Prev`, `Next`, `Play`, and `Reset` controls tracing the 40-step shortest path across internal corridors and doorways, comparing 100 port-nodes against 625 raw grid cells.
- **Figure 2 (Real input anatomy):** A histogram of the 72 reachable mundane port-pair distances computed from `input.txt`, paired with a log-scale plot of grid side length and shortest-path length across levels `L1` through `L9` (`9.08 × 10¹⁴` steps).
- **Figure 3 (Benchmarks):** Wall-clock solve times and compile/execution times for all eight arms, followed by code excerpts.

## Automated SVG Layout Auditing

Generating SVGs from Python removes numerical errors, but Python scripts do not measure rendered font widths through a browser layout engine. Without a layout check, long labels occasionally clip at the edge of an SVG `viewBox`, overlap adjacent labels, or cross plotted data lines.

Running the static SVG layout auditor across all 12 generated 2026 explainers caught 37 layout issues across 10 days—including clipped left/right `viewBox` margins, overlapping legend and axis labels, and curve annotations intersecting plotted polylines. All 37 issues were resolved by adjusting `viewBox` dimensions and label offsets, bringing every 2026 explainer (including the published Day 12 explainer above) to zero reported layout defects. The auditor also supports rendering PNG thumbnails via `qlmanage` on macOS for optional visual inspection.
