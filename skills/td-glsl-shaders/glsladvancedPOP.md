# glsladvancedPOP Reference

Multi-class read/write compute shader. Use for simultaneous point/vert/prim writes or index buffer (`I[]`) access.

## Buffer Allocation

When each output buffer is declared (2025.33550):
- `oTDPoint_*[]` — always, with `maxpointsmode` From Input or Custom, even at 0 points
- `oTDPrim_*[]`, `oTDVert_*[]` — only when some primitives are allocated: input primitives (From Input) or a Custom Max of any type > 0 (triangles, lines, point prims...). No input primitives with From Input, or Custom 0 with nothing else, fails to compile
- `I[]` — only when `maxtrianglesmode` is Custom, even at 0. From Input fails to compile, even when the input has triangles
- **"Undeclared identifier" / "Compile failed" = check these modes and counts** (expressions may not evaluate if input isn't connected yet)

## Output Attributes

- **Create Attribs** — a new attribute (class, name, type) is writable as `oTDPoint_`/`oTDPrim_`/`oTDVert_` and readable downstream without being listed in the output attributes (2025.33550, Initialize Output Attributes on or off)
- **Output Attributes** (`ptoutputattrs`/`primoutputattrs`/`vertoutputattrs`) — needed to write an attribute the input already has (e.g. `P`): unlisted, the shader fails to compile
- Listing a created attribute too does no harm

## Output Count Control

Output more points/triangles than input: `maxpointsmode`=custom + `topoinfo`=fromparams + `pointcountmode`=set. Same for triangles.

### Count known only on the GPU (atomic counter)

For output whose size the shader decides (e.g. triangles between near points). Checked on 2025.33550:
- **Counter**: Create Attrib `attr0class=point`, custom name (e.g. `TriCount`), `attr0type=uint`; list it in `ptoutputattrs`; `outputaccess=readwrite` (atomics need it); `initoutputattrs=1` resets it to 0 every cook
- **Budget**: `maxtrianglesmode=custom`, `maxtriangles` = the most the shader can write; `topoinfo=fromparams`, `trianglecountmode=set`, `initoutputprims=zero`. `custom` is what declares `I[]` (see Buffer Allocation)
- **Shader**: `uint slot = atomicAdd(oTDPoint_TriCount[0], 1u); if (slot < budget) { I[3*slot] = a; I[3*slot+1] = b; I[3*slot+2] = c; }`
- **Real count**: `topologyPOP` after it, `topoinfo=fromattrs`, `topoinfopop` = the GLSL Advanced POP, `topoinfoclass=point`, `trianglecountmode=set`, `trianglecountattr=TriCount`, other count modes `zero`. The count stays on the GPU: no download, no stall
- Past the budget the Topology POP caps at Max Triangles; with nothing written it outputs 0 primitives, no warnings
- Python can't read `I[]` directly: to check output, a `glslPOP` (`attrclass=vertex`) writes `TDInputPointIndex(0, TDIndex())` to a uint vertex attribute, read with `vertAttributes['Name'].vals()`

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

- **Create Attribs name conflict** — if input data has an attribute with the same name as a Create Attribs entry, compilation fails (`AttPrimData1: nameless block contains a member that already has a name at global scope`). Use `attributePOP` with `deleteprim`/`deletepoint` to strip conflicting attrs before re-entry in feedback/cache loops
- **`centroid`** — GLSL 4.60 reserved keyword
- **Vertex soup fallback** — when not writing `I[]`: `convertPOP`(deleteprims) + `primitivePOP`(set, triangles, all). An undeclared `I[]` means `maxtrianglesmode` isn't Custom (see Buffer Allocation)
