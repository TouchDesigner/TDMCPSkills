# glsladvancedPOP Reference

Multi-class read/write compute shader. Use for simultaneous point/vert/prim writes or index buffer (`I[]`) access.

## Buffer Allocation

When each output buffer is declared (2025.33550):
- `oTDPoint_*[]` — always, with `maxpointsmode` From Input or Custom, even at 0 points
- `oTDPrim_*[]`, `oTDVert_*[]` — only when some primitives are allocated: input primitives (From Input) or a Custom Max of any type > 0 (triangles, lines, point prims...). No input primitives with From Input, or Custom 0 with nothing else, fails to compile
- `I[]` — only when a Max Primitives mode is Custom: `maxtrianglesmode` even at 0, or `maxlinestripsmode` with `maxlsvertsmode`. From Input fails to compile, even when the input has triangles
- **"Undeclared identifier" / "Compile failed" = check these modes and counts** (expressions may not evaluate if input isn't connected yet)

## Output Attributes

- **Create Attribs** — a new attribute (class, name, type) is writable as `oTDPoint_`/`oTDPrim_`/`oTDVert_` and readable downstream without being listed in the output attributes (2025.33550, Initialize Output Attributes on or off)
- **Output Attributes** (`ptoutputattrs`/`primoutputattrs`/`vertoutputattrs`) — needed to write an attribute the input already has (e.g. `P`): unlisted, the shader fails to compile
- Listing a created attribute too does no harm
- **Array attribute** — `attr0isarray=1`, `attr0arraysize=K`: write `oTDPoint_Name[point][slot]`, read downstream with `TDInPoint_Name(input, point, slot)`. `[point * K + slot]` fails to compile

## Output Count Control

Output more points/triangles than input: `maxpointsmode`=custom + `pointcountinfo`=fromparams + `topoinfo`=fromparams + `pointcountmode`=set. Same for triangles.

### Count known only on the GPU (atomic counter)

For output whose size the shader decides (e.g. triangles between near points). Checked on 2025.33550:
- **Counter**: Create Attrib `attr0class=point`, custom name (e.g. `TriCount`), `attr0type=uint`; list it in `ptoutputattrs`; `outputaccess=readwrite` (atomics need it); `initoutputattrs=1` resets it to 0 every cook
- **Budget**: `maxtrianglesmode=custom`, `maxtriangles` = the most the shader can write; `topoinfo=fromparams`, `trianglecountmode=set`, `initoutputprims=zero`. `custom` is what declares `I[]` (see Buffer Allocation)
- **Shader**: `uint slot = atomicAdd(oTDPoint_TriCount[0], 1u); if (slot < budget) { I[3*slot] = a; I[3*slot+1] = b; I[3*slot+2] = c; }`
- **Real count**: `topologyPOP` after it, `topoinfo=fromattrs`, `topoinfopop` = the GLSL Advanced POP, `topoinfoclass=point`, `trianglecountmode=set`, `trianglecountattr=TriCount`, other count modes `zero`. The count stays on the GPU: no download, no stall
- Past the budget the Topology POP caps at Max Triangles; with nothing written it outputs 0 primitives, no warnings
- Python can't read `I[]` directly: to check output, a `glslPOP` (`attrclass=vertex`) writes `TDInputPointIndex(0, TDIndex())` to a uint vertex attribute, read with `vertAttributes['Name'].vals()`

### Line strips

Checked on 2025.33550:
- `maxlinestripsmode`/`maxlsvertsmode` = custom, `topoinfo=fromparams`. End each strip in `I[]` with `cTDPrimRestartIndex` (`0xFFFFFFFFu`)
- `maxlsverts` counts the restarts: strips × (points + 1). Without them the last strip is cut short
- **`lsinfoupdate=auto`** — the default, Zero, renders the strips wrongly even when `I[]` is right
- **Never let a GPU-set strip count reach 0 with a lineMAT** ([report](https://forum.derivative.ca/t/line-mat-hangs-the-gpu-when-a-pops-line-strip-count-set-on-the-gpu-is-0/1033356)) — a topologyPOP that takes `linestripcountattr` = 0 still reports 1 primitive, and drawing it with a lineMAT hangs the GPU: TD freezes, and one such hang on macOS ended in a logout. When there is nothing to draw, write one valid strip with `LineWidth` 0 and a count of 1

### Hash table on the GPU

- `outputaccess=readwrite` and a `uint` point attribute; output points are the slots (`maxpoints` a power of two, `pointcountinfo=fromparams`, `numthreadsmode=inputpoint`)
- Claim: `old = atomicCompSwap(oTDPoint_Used[s], 0u, key)`; done if `old` is 0 or `key`, else try the next slot. Keys start at 1

## Multi-Pass

- `npasses`=N, `prevpassoutput`=true — pass N+1 reads pass N output
- `initoutputattrs`=true **reinitializes each pass** — data doesn't carry forward. Copy explicitly or use single-pass
- Large local arrays (>~128 vec3) can trigger internal TD bugs

## Cache Feedback Pattern

For iterative processing (cut→cache→cut again), use `cachePOP → nullPOP (locked)`:
- cachePOP captures the glsladvancedPOP output via selectPOP
- nullPOP after cachePOP is **locked** — holds stable geometry, breaks cook dependency loops
- **Unlock-cook-lock sequence**: `null.lock = False; null.cook(force=True); null.lock = True` to refresh from new cache data
- switchPOP selects between initial input (index 0) and locked null (index 1)
- **cpureadback=true on deletePOP** — when the pipeline includes a deletePOP before caching, enable `cpureadback`. New point/primitive allocations from glsladvancedPOP need CPU-side topology info for the next generation's buffer sizing

## Pitfalls

- **"Invalid POP for number of points attribute"** (2025.33550, [report](https://forum.derivative.ca/t/glsl-advanced-pop-point-count-set-without-an-attribute-fails-only-when-the-inputs-count-is-on-the-gpu/1033395)) — `pointcountmode=set` with no attribute chosen, and `pointcountinfo` at its default, `input`. While the input's count is on the CPU, `set` is ignored and Max Points is the count, so nothing fails until the count is on the GPU (e.g. a deletePOP removed points). Set `pointcountinfo=fromparams`, or `fromattrs` with a count attribute
- **Create Attribs name conflict** — if input data has an attribute with the same name as a Create Attribs entry, compilation fails (`AttPrimData1: nameless block contains a member that already has a name at global scope`). Use `attributePOP` with `deleteprim`/`deletepoint` to strip conflicting attrs before re-entry in feedback/cache loops
- **`centroid`** — GLSL 4.60 reserved keyword
- **Vertex soup fallback** — when not writing `I[]`: `convertPOP`(deleteprims) + `primitivePOP`(set, triangles, all). An undeclared `I[]` means `maxtrianglesmode` isn't Custom (see Buffer Allocation)
