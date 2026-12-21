# glsladvancedPOP Reference

Multi-class read/write compute shader. Use for simultaneous point/vert/prim writes or index buffer (`I[]`) access.

## Buffer Allocation

SSBOs only exist when max allocation > 0:
- `oTDPoint_*[]` — needs `maxpointsmode`=custom, `maxpoints`>0
- `oTDPrim_*[]`, `oTDVert_*[]`, `I[]` — needs `maxtrianglesmode`=custom, `maxtriangles`>0
- **"Undeclared identifier" = check allocation is non-zero** (expressions may not evaluate if input isn't connected yet)

## Output Attributes

Both required for custom attributes — missing either one causes "undeclared identifier" or missing `TDIn` accessors downstream:
- **Create Attribs** — defines storage (class, name, type)
- **Output Attributes** (`ptoutputattrs`/`primoutputattrs`/`vertoutputattrs`) — enables SSBO for writing AND enables `TDIn` accessor generation on downstream operators
- **Rule**: always add custom attributes to BOTH Create Attribs AND the matching output attributes parameter. A prim Create Attrib needs `primoutputattrs`, a point Create Attrib needs `ptoutputattrs`

## Output Count Control

Output more points/triangles than input: `maxpointsmode`=custom + `topoinfo`=fromparams + `pointcountmode`=set. Same for triangles.

### Count known only on the GPU (atomic counter)

For output whose size the shader decides (e.g. triangles between near points). Checked on 2025.33550:
- **Counter**: Create Attrib `attr0class=point`, custom name (e.g. `TriCount`), `attr0type=uint`; list it in `ptoutputattrs`; `outputaccess=readwrite` (atomics need it); `initoutputattrs=1` resets it to 0 every cook
- **Budget**: `maxtrianglesmode=custom`, `maxtriangles` = the most the shader can write; `topoinfo=fromparams`, `trianglecountmode=set`, `initoutputprims=zero`. `custom` is what declares `I[]` (0 compiles); with `frominput` and no input triangles, a shader using `I[]` fails to compile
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
- **Vertex soup fallback** — if `I[]` unavailable: `convertPOP`(deleteprims) + `primitivePOP`(set, triangles, all)
