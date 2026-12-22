# Custom Parameters from Python

Creating, copying and reacting to custom parameters and sequences. All verified 2025.33550.

## Sequence pitfalls

Several of these are bugs: [Report](https://forum.derivative.ca/t/custom-parameter-sequence-bugs/1030914)

- **No digits in sequence names** — with `Text1sequence` and `Text2sequence` on one COMP, adding a block to `Text1sequence` takes over `Text2sequence`'s block 0. Any N / N+1 pair collides. Use letters: `Textasequence`, `Textbsequence`
- **Copying a sequence's fields** — same base names as the source + setting the new `blockSize` renames the *source's* blocks. Instead:
  1. `page.appendSequence('Bseq')`
  2. `page.appendParGroup('Copy' + field, parGroup=g)` for each field, under a temporary name (`g` on the same COMP can crash: see Crashes)
  3. `comp.seq.Bseq.blockSize = n`
  4. Rename the new block's groups: `group.name = 'Field'`
- **`blockSize` takes whatever follows** — it absorbs the next N parameters on the page, related or not, and clamps to the number that exist. Add all the sequence's fields, set `blockSize` to exactly that count, then add other parameters
- **Don't insert inside a sequence** — a parameter whose `order` falls between the header and the first block dissolves the sequence (`blockSize` and `numBlocks` become 0); inside a lone block it splits the block. Recover by destroying the inserted parameter, not by setting `blockSize` again
- **Block names aren't unique or reused** — a custom sequence has no block-name parameter until the block has a `Blockname` field (`seq.blockName` is `None` before). New blocks get the highest number + 1 (`name0`, `name1`, …), so a destroyed block's name isn't reused. `insertBlock(0)` is the exception: it repeats the highest existing name. Set the name yourself after inserting at 0. [Report](https://forum.derivative.ca/t/custom-parameter-sequence-bugs/1030914)

## Page references

- **`sortCustomPages` breaks held Page objects** — each then points to whichever page now sits at its old position, so `append*()` and `destroy()` hit the wrong page with no error. Sort last, or look the page up again: `next(p for p in comp.customPages if p.name == 'X')`

## Copying parameters

- **`appendParGroup(name, parGroup=src)` is partial** — copies the first component's default only (XYZ, RGBA: the rest become 0), no expressions. Copy `default` and `expr` per par afterwards
- **Sequence headers** — can't be copied with `appendParGroup` (raises); use `appendSequence`
- **Menu sources are evaluated on the new owner** — `appendParGroup` copies `menuSource` and evaluates it at once, so `me.op('child')` errors on a COMP without that child. Blank the source's `menuSource` for the copy, then set it on the copy
- **The copied default is explicit** — matters for block menus (below)

## Menu sources

- **Block menu + explicit default → textport error per new block** — a sequence-block menu with a `menuSource` and a set `default` prints `tdError: Custom menu parameter expected` (textport only, not `scriptErrors()`) for each block added, by + or `numBlocks`. Clear it with `par.default = ''`; it then reads as the menu's first entry. [Report](https://forum.derivative.ca/t/sequence-block-default-textport-error/1031442)
- **Set a menu source after what it reads exists** — one that reads `me.seq.X` errors if set before `X` is appended
- **An unresolved menu source is slow** — each `eval()` takes ~7 µs instead of ~0.3 µs, and the menu keeps its old items (or shows `name1`, `name2`, …). It's a script error: the node shows an error marker and `comp.scriptErrors()` lists it, but `errors()` stays empty. Fixing the source doesn't clear it; call `comp.clearScriptErrors()`

## `me.curPar`

- **The parameter being evaluated** — works in `menuSource`, `enableExpr` and par expressions, e.g. `menuSource = "me.curPar.owner.op('geotext').par.alignx"`
- **Per-block `enableExpr`** — `me.curPar.sequenceBlock.par.Field` reads the same block's field; new blocks copy it and it stays right after `insertBlock()`. `me.par.Field` there warns `Error(s) in enable parm expressions` and leaves the par enabled

## Crashes

Both read freed memory, so they don't always crash at once. On macOS, `open -n --env MallocScribble=1 -a TouchDesigner` makes them crash every time.

- **`appendParGroup` from the same COMP** — crashes when the new parameter makes the COMP's custom parameter list grow (from 27 to 28, from 81 to 82). Stage it: copy into a temporary COMP, copy onward from there, destroy the temporary COMP. A source on another COMP is safe. [Report](https://forum.derivative.ca/t/appendpargroup-crash/1031409)
- **`fetch()` in an expression or `menuSource`, then appending ~30 parameters** — `destroy()` or `unstore()` on that COMP then crashes or freezes. Re-setting or clearing the expression doesn't help. Read `me.storage.get(key)` or `me.storage[key]` instead, or append every parameter before setting the expression. [Report](https://forum.derivative.ca/t/crash-from-custom-pars-on-comps/1031376)

## Layout limits

- **One pulse per row** — pulse groups have `maxSize` 1; toggles and menus go up to 4. For many actions: an Action menu + one Run pulse
- **No collapsible or hidden custom pars** — `collapser`, `collapsable`, `hidden` are read-only. Grey out with `enableExpr`, or split into pages
- **Insert at a position** — pass `order=` to `page.append*()`; it takes floats, so `order=other.order + 0.01` lands right after `other`. Not inside a sequence (see above)

## Reacting to block-count changes

- **Setting `numBlocks` fires no Parameter Execute callback** — not even for the sequence par. `insertBlock()`/`destroyBlock()` do, once per shifted par whose value changed
- **Detect it** — parameterDAT listing one field per block (e.g. `parameters='Seq*label'`) → datexecuteDAT `onTableChange`
