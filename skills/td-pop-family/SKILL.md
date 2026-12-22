---
name: td-pop-family
description: POP networks — particles, geometryCOMP lifecycle, feedback, forces, instancing. Use when building GPU point operations.
---

# POP Networks

GPU-accelerated point operations. POPs replace SOPs for 3D geometry with massively parallel GPU compute. See `reference.md` for operator decision tree and attribute reference.

## Core Concepts

- **Points with attributes**: P (position), N (normal), Color, Tex, custom
- **GPU-resident**: all data stays on GPU, downloading to CPU causes stalls
- **Memory model**: unmodified input attributes pass by reference (zero-copy)
- **Points alone don't render** — need Point Primitives (set Connectivity on generators)
- **Rendering**: POPs in geometryCOMPs, rendered by renderTOP. MATs read POP attributes
- **Data sourcing**: POPs can exist in any COMP (baseCOMP, etc.) for data extraction without rendering
- **GPU→CPU cost**: `poptoCHOP` and `poptoDAT` copy data from GPU to CPU — can be heavy for large point counts

## geometryCOMP Setup

1. Create geometryCOMP
2. **Delete auto-created torus** immediately
3. Build POP chain inside, end with nullPOP
4. Set `display=true render=true` on output nullPOP
5. Material: place MAT inside geometryCOMP, reference as `./mat_name`. See `td-mat-family` skill
6. For instancing: see `td-geometry-instancing` skill

## Feedback Simulation

feedbackPOP has 1 input (reset/initial geometry). Loop back from output null is automatic.
- **Lifecycle**: `initializepulse` (reset) → `startpulse` (begin playback) → `play` (pause/resume)
- **particlePOP same lifecycle** — also requires `initializepulse` then `startpulse` to reset and run
- **Reinit after attribute changes**: `pulse_parameter` with `initializepulse` then `startpulse`
- **Conservative initial forces**: start low (gravity ~0.1-0.2, damping ~0.98)
- **forceradialPOP planar force** — creates soft repulsion, not hard bounces. Use mathmixPOP for floor collision (see reference.md)

## GLSL POP

- `glslPOP` — default choice, one attribute class, supports multi-pass
- `glsladvancedPOP` — only when needed: multi-class read/write, index buffer (`I[]`), extra outputs. See `td-glsl-shaders/glsladvancedPOP.md` for buffer allocation, output count control, and pitfalls
- Set `computedat` to textDAT name, list output attributes in `outputattrs`
- **Custom attributes** — use the `attr` sequence: `attr0name=color`, `attr0type=color`. GLSL buffer is auto-declared as `Color` (capital C, matching POP attribute name). Write as `Color[idx] = vec4(...)`. Do NOT manually declare an SSBO — it compiles but writes to an unmapped buffer
- **Attribute must exist before writing** — `outputattrs` only grants write access to attributes that already exist on the points. To write a new attribute: either create it with the `attr` sequence on the glslPOP itself, or place an `attributePOP` upstream to initialize it. Then list it in `outputattrs` explicitly
- **writeonly caveat** — with default `outputaccess=writeonly`, attributes listed in `outputattrs` that aren't written in the shader may get zeroed
- `TDPerlinNoise()` NOT available — write custom noise or use sampler input
- Multi-pass: `Passes=N, prevPassOutput=ON` for iterative solvers
- **`vec` not `const` for uniforms** — `const` sequence recompiles shader on every value change. Use `vec` for runtime parameters (see `td-glsl-shaders` skill)
- **Prefer built-in POPs over trivial glslPOP** — operations like texture lookup + math (abs, multiply, add) can use `lookuptexturePOP → mathmixPOP` chain instead of custom GLSL

## Common Patterns

- **Basic point cloud**: `gridPOP → noisePOP → nullPOP`
- **Particle sim**: `sourcePOP → feedbackPOP → [forces] → nullPOP`
- **Built-in particles**: `pointgeneratorPOP → particlePOP → [forces/bounce] → nullPOP`
- **Spatial interaction**: `neighborPOP` adds `Nebr`/`NumNebrs` for flocking/collision
- **SOP conversion**: `soptoPOP → attributePOP → nullPOP`
- **Copy/instance**: `copyPOP` (simple) or `glslcopyPOP` (custom per-copy transform, see below)

## GLSL Copy POP

`glslcopyPOP` copies source geometry N times with a custom GLSL transform per copy. See `reference.md` for full shader API.
- **Inputs**: input 0 = source geometry, input 1 = template points (optional, determines copy count)
- **Shader in docked DAT only** — write to `<name>_ptCompute`, never a separate textDAT (TDCopyIndex breaks). Delete unused `_vertCompute` and `_primCompute` docked DATs if not writing vert/prim shaders
- **Key functions**: `TDCopyIndex()`, `TDTemplate_P()`, `TDTemplate_AttribName()`, `TDIn_P()`

## Attributes

- See `reference.md` for full attribute list (reserved, common, particlePOP-specific)
- **Component access**: `P.x`, `P.y`, `P.z` (preferred) or `P(0)`, `P(1)`, `P(2)`. Use `.x/.y/.z` for readability
- **User-defined**: lowercase first letter to avoid conflicts with Derivative attrs
- **Debug values**: `inspect_values(path)` returns `pointAttributes[name].values` — sampled point values per attribute. `max_points=100` default (cap 10000), even-spaced stride when over cap. `attributes=["P","Cd"]` to filter. Type strings: `float3`, `int`, `float` (TD doesn't expose color/dir semantics — infer from name)

## Pitfalls

- **Locked nullPOP breaks POP cook loops** — cachePOPs keep cooking even when `active=false`, creating dependency loops in iterative POP pipelines. Place a `nullPOP` after the cachePOP and lock it (`op.lock = True`). The locked null holds stable geometry and breaks the cook chain. See `td-glsl-shaders/glsladvancedPOP.md` for the full cache feedback pattern
- **Default torus not deleted** — renders instead of your chain
- **No display/render flags on output null** — nothing renders
- **feedbackPOP not reinitialized after attribute changes** — stale attribute schema
- **Avoid SOPs inside geometryCOMPs** — use POP equivalents (spherePOP not sphereSOP)
- **copyPOP too heavy** — N vertices × M particles. Use instancing instead for many copies
- **GPU download stalls** — use `delayed=True` in Python for POP data access
- **lookuptexturePOP defaults wrong** — `lookupindexattr0/1` default to `P(0)`/`P(1)` (world position), NOT `Tex(0)`/`Tex(1)`. Explicitly set to Tex coords when sampling by UV
- **normalPOP tangents for PBR** — set `tang=alwayscompute` when using pbrMAT. Without tangents, PBR lighting fails
- **Point vs vertex attributes for materials** — glslPOP writes point attributes. pbrMAT/phongMAT read Tex as vertex attributes. Use `attributeconvertPOP` (`convertop=pointtovert`, `inputattrs=Tex`) to convert before the output null. Also disable spherePOP's built-in vertex Tex (`texture=none`) to avoid conflicts
- **mathmixPOP/mathcombinePOP sequences start empty** — `vec`/`comb` sequence pars don't exist until you add blocks: `n.par.comb.sequence.numBlocks = 2`. Must do this before setting `comb0oper` etc. Also `combNscopea/b/result` stay disabled until that block's `combNoper` is set — set opers first, scopes in a second pass
- **forceradialPOP Global Force multiplier defaults to 0** — `globforce*` values do nothing until `globforcemult` is set (e.g. gravity: `globforcey=-6`, `globforcemult=1`). Same trap with `windspeed*`/`windspeedmult`
- **rectanglePOP size is `sizeu`/`sizev`**, NOT `sizex/y/z/w` despite get_help showing those as components. Setting `sizex` silently does nothing. Same U/V naming on other 2D primitives with UV semantics — always verify live pars with `get_parameters(include_defaults=true)` before trusting get_help's `components` list
- **POP render color attr = `Color` (float4), NOT `Cd`** — SOP→POP trap. `attributePOP` value params are `attr0value0..3`. `constantMAT applypointcolor=1` renders point AND primitive `Color`
- **Filled POP geometry invisible from one side** — set MAT `cullface=neither`; default backface-culls primitives whose winding faces away
- **proximityPOP `remunusedpoints` needs two inputs** (2025.33550, [thread](https://forum.derivative.ca/t/proximity-pop-remove-unused-points-is-not-functional-with-one-input/1032696)) — with one it's disabled (`par.enable` False): Python sets it with no error, and every point still passes through. With one input, follow with a `primitivePOP`, `unusedpointsop=remove`: keeps exactly the connected points, in order, with the lines and attributes
- **proximityPOP outputs some lines twice** (2025.33550, [report](https://forum.derivative.ca/t/proximity-pop-some-lines-are-output-twice-with-two-inputs/1032894)) — same start and end point, from spatial-hash collisions; they gather near the world axes. With one input `duplines=delete` removes them (default `avoid` doesn't); with input 2 no `duplines` setting does. Fix: glsladvancedPOP (`numthreadsmode=inputprim`) flags a line equal to an earlier line from the same start point (a repeat stays in that run), then deletePOP on the flag
- **deletePOP on input with primitives keeps only points a primitive uses** (2025.33550, [docs request](https://forum.derivative.ca/t/delete-pop-please-document-what-happens-to-points-on-input-with-primitives/1032993)) — even with nothing selected, points no primitive uses are dropped, and so is a point whose primitives were all deleted. With `entity=point`, `invert=delete` removes every primitive that touches a selected point; `invert=keep` keeps every primitive that touches one, with all its points, so unselected points come through. To select points exactly, remove primitives first (`convertPOP` `convert=deleteprims`, or `topointprims` for one point prim per point; point groups survive both)
- **delaunayPOP leaves points out of every triangle at many counts** (2025.33550, [report](https://forum.derivative.ca/t/delaunay-pop-some-points-are-not-used-in-triangulation/1032927)) — e.g. 1,009 of 8,192; 1,000, 4,096 and 50,000 complete. Triangulates in XY only. Set `autopasses=0` (`splitpasses=30`, `flippasses=10`): automatic passes stalled TD for minutes on 300 points, and gave only point prims at 5,000 with `flatten=1`
- **Index pattern with an empty result selects everything** (2025.33550, [report](https://forum.derivative.ca/t/pop-pattern-matching-issue/1033059)) — in groupPOP and deletePOP Pattern blocks, `[100000]` on 10 points, `^[*]` or `[5] & [6]` select every point or prim: the group gets all of them, `invert=keep` keeps all, `invert=delete` deletes none. An Attribute block that matches nothing selects nothing: use one when a selection can be empty
- **A copied locked POP is empty** (2025.33550, [report](https://forum.derivative.ca/t/copying-a-locked-pop-loses-its-data/1033391)) — `COMP.copy()` of a locked POP, or of a COMP holding one, gives a copy that is locked with 0 points, no prims and no attributes. Refill it: unlock, cook, lock. Locked TOPs, CHOPs and SOPs keep their data
- **`dimension` can be wrong after a deletePOP** (2025.33550, [report](https://forum.derivative.ca/t/delete-pop-dimension-keeps-the-old-point-count/1033392)) — a 4 x 5 grid less 8 points reports `[20]`, not `[12]`; so does 1D input deleted by group or bounds. Use `numPoints()`; in GLSL, `TDInputNumPoints()`
- **deletePOP Thin block needs `thinenabled`** — off by default, and `thininvert` is on by default. For "delete this range": `thinenabled=1`, `thinoutrange=1`, `thininvert=0`
- **A long neighborPOP search closes TouchDesigner** (macOS, 2025.33550, [report](https://forum.derivative.ca/t/neighbor-pop-a-long-search-is-cancelled-by-macos-and-touchdesigner-closes/1033357)) — one search is one GPU job, and macOS cancels it if it holds the GPU too long: "Vulkan Device Error", and unsaved work is lost. With `maxneighbors=128` and every point in reach (M2 Max), 3,000 points took 0.3 s, 16,133 took 1.9 s, and 22,586 closed TD. Keep `maxdistance` short, limit the points in reach before searching, and save before trying larger sizes
