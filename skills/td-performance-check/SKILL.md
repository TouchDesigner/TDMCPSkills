---
name: td-performance-check
description: TouchDesigner performance — selective cooking, GPU vs CPU, operator-driven animation, avoiding per-frame Python. Use when cooking cost matters or profiling a network.
---

# Performance

Optimization patterns for TouchDesigner. Core principle: let TD do the work — operators cook in C++, Python is the bottleneck.

## Optimized vs Unoptimized Expressions

TD recognizes common Python patterns and runs them in C++ instead:
- **Optimized**: `op('lfo1')['chan1']`, basic math, `abs()`, `math.sin()`
- **Unoptimized**: complex logic, conditionals, custom functions, extension calls

An optimized reference is essentially free. Unoptimized = full Python interpreter every frame per parameter.

## Operators Over Python

Use CHOPs for per-frame value changes, not Python scripts:
- `lfoCHOP` — oscillation
- `speedCHOP` — incremental values (accumulates input)
- `timerCHOP` — timed sequences, state machine
- `countCHOP` — event-driven counting
- `lookupCHOP` — range mapping via lookup table

Wire CHOP outputs to parameters via expressions: `op('null_lfo')['chan1']`

## Selective Cooking

When Python must react to values, filter the signal first:

lfoCHOP → limitCHOP (quantize) → nullCHOP (cooktype=selective) → chopexecuteDAT

The null only passes data when values change. Python fires on transitions, not every frame.

## Expressions Over Exports

Prefer expressions over exports — same performance, but parameters stay editable and visible in UI.

## Time Without Overflow

**Never `absTime.seconds` for installations** — floats lose precision, eventually overflow.

**Solution**: cyclical operators. lfoCHOP with sin+cos channels driving noise T/W parameters:
- 2 channels: `sin`, `cos` (phase expr: `me.chanIndex * 0.25`)
- Very low frequency (0.001–0.01 Hz)
- Drives `tz`/`tw` (or `t4d` for POPs) on noise operators
- Rotation in 4D noise space — never accumulates, never overflows

## Python Per-Frame Guidelines

- **Avoid**: driving parameters (use expressions), copying data between ops (wire them), animation (use CHOPs), conditional logic on signals (use limit/logic CHOPs)
- **OK**: extension event callbacks, one-off setup, scriptCHOP with minimal static logic, temporary debugging
- **expressionCHOP** — runs Python per sample per frame, can be heavy on high-sample-count CHOPs. Consider compiled alternatives (mathCHOP, functionCHOP, etc.) when possible

## Profiling

Use `get_cook_performance` to identify bottlenecks:
- Sorts operators by cook time (highest first). `top_n` limits results (default 20)
- Reports `cookTime`, `cpuCookTime`, `gpuCookTime`
- `sort` options: `cook` (default), `cpu`, `gpu`, `memory`, `cooks`
- `include_memory=true` for `cpuMemory`, `gpuMemory`, `totalCooks`

Use `inspect_values` to check runtime state. TOPs: `sample_grid=8` for stats + grid (prefer over `view_operator`).

On macOS (verified 2025.33550):
- **Low Power Mode caps TD at 60 FPS** — check it before blaming the network for a 60 FPS ceiling
- **TD is capped at the display's refresh rate** — in the editor, and in Perform Mode whenever the window shows new content, with the Window COMP's V-Sync Mode Enabled or Disabled (about 120 FPS on a 120 Hz display). An unchanging Perform window runs faster. Compare cook times, not FPS, above that rate. [Question](https://forum.derivative.ca/t/refresh-rate-cap-source/1032135)
- **Measure memory with `footprint -p <pid>`** — it doesn't pause TD. `vmmap` suspends the process while it runs, dropping TD to about 1 FPS and skewing any speed test running at the same time

## Cooking Rules

Operators cook when:
- In a visible output chain (connected to displayed/rendered output)
- Visible in an open network editor pane
- Explicitly force-cooked: `op.cook(force=True)`

`viewer=True` is a UI hint, not a cook guarantee. Ops inside unopened COMPs won't cook.

## Skipping Cooks

Checked on 2025.33550 with a Blob Track TOP and a Render TOP:
- **Render TOP re-renders on every frame it's pulled** — even if nothing changed, even with Render off
- **Hold an image** — Cache TOP after it, `cachesize=1`; `active` off stops it pulling its input
- **Lock isn't a per-frame switch** — turning on `lock` costs an extra cook. Use `bypass` or a Cache TOP
- **Skip frames where the input didn't change** — Composite TOP (`operand=difference`) of the input and the previous frame → Analyze TOP (`op=maximum`) → in `onFrameStart`, read it with `numpyArray(delayed=True)` and set the heavy TOP's `bypass` when the value is 0
- **The delayed read is one frame late** — it returns the previous frame's result, so feed the heavy TOP the previous frame (Cache TOP, `cachesize=2`, `outputindex=-1`) to track the frame the decision was about. Delay anything paired with its output, such as a depth image, the same way
- **Cooking a stateful TOP (Blob Track) from Python** — `cook(force=True)` in `onFrameStart`, then read its results right away. A later read in the same frame cooks it again, stepping its state twice, if any of its inputs re-cooks after that first cook: a live source does. Cache TOP inputs don't (a Cache TOP keeps the first image it reads in a frame)
- **Keep `bypass` on skipped frames** even when Python drives the cook — anything else that pulls the TOP (an open viewer, a user's Info DAT) makes an un-bypassed TOP process the repeated image
- **Watching a TOP's cooks** — point the Info CHOP at a Null TOP after it, not at the TOP: it builds every info channel before `iscope`. A Blob Track TOP has five per blob: 0.73 ms a frame for `total_cooks` alone with ~2,800 blobs, against 0.007 ms through a Null
- **Reading a TOP in Python without stalling** — `sample()` and `numpyArray()` wait for the GPU to finish the TOP; `numpyArray(delayed=True)` doesn't. It returns `None` on its first call
