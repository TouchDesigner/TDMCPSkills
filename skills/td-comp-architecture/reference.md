# Custom Parameters from Python

Creating, copying and reacting to custom parameters and sequences. All verified 2025.33550.

## Sequence pitfalls

Several of these are bugs: [Report](https://forum.derivative.ca/t/custom-parameter-sequence-bugs/1030914)

- **No digits in sequence names** — with `Text1sequence` and `Text2sequence` on one COMP, adding a block to `Text1sequence` takes over `Text2sequence`'s block 0. Any N / N+1 pair collides. Use letters: `Textasequence`, `Textbsequence`
- **Copying a sequence's fields** — same base names as the source + setting the new `blockSize` renames the *source's* blocks. Instead:
  1. `page.appendSequence('Bseq')`
  2. `page.appendParGroup('Copy' + field, parGroup=g)` for each field, under a temporary name
  3. `comp.seq.Bseq.blockSize = n`
  4. Rename the new block's groups: `group.name = 'Field'`
- **`blockSize` takes whatever follows** — it absorbs the next N parameters on the page, related or not, and clamps to the number that exist. Add all the sequence's fields, set `blockSize` to exactly that count, then add other parameters
- **Don't insert inside a sequence** — a parameter whose `order` falls between the header and the first block dissolves the sequence (`blockSize` and `numBlocks` become 0); inside a lone block it splits the block. Recover by destroying the inserted parameter, not by setting `blockSize` again

## Page references

- **`sortCustomPages` breaks held Page objects** — each then points to whichever page now sits at its old position, so `append*()` and `destroy()` hit the wrong page with no error. Sort last, or look the page up again: `next(p for p in comp.customPages if p.name == 'X')`

## Copying parameters

- **`appendParGroup(name, parGroup=src)` is partial** — copies the first component's default only (XYZ, RGBA: the rest become 0), no expressions. Copy `default` and `expr` per par afterwards
- **Sequence headers** — can't be copied with `appendParGroup` (raises); use `appendSequence`

## Layout limits

- **One pulse per row** — pulse groups have `maxSize` 1; toggles and menus go up to 4. For many actions: an Action menu + one Run pulse
- **No collapsible or hidden custom pars** — `collapser`, `collapsable`, `hidden` are read-only. Grey out with `enableExpr`, or split into pages
- **Insert at a position** — pass `order=` to `page.append*()`; it takes floats, so `order=other.order + 0.01` lands right after `other`. Not inside a sequence (see above)

## Reacting to block-count changes

- **Setting `numBlocks` fires no Parameter Execute callback** — not even for the sequence par. `insertBlock()`/`destroyBlock()` do, once per shifted par whose value changed
- **Detect it** — parameterDAT listing one field per block (e.g. `parameters='Seq*label'`) → datexecuteDAT `onTableChange`
