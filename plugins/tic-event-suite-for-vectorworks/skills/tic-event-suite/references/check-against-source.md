# Drawing from what the user gave: check, draw, recheck

## 1. Before drawing: the source list
Read every page and image in full. Write the source list in the chat, one line per fact:

| What | Source says | From |
|---|---|---|
| Floor level | RL 34.220 | Floor plan, page 4 |
| Roof pitch, main | 7 degrees, low west, high east | North elevation, page 6 |
| Roof edge, north | over the entry deck, to the deck edge | Floor plan dashed line, page 4 |

**Check the scale before measuring.** Find one size written on the page, measure it, and compare. A plan printed to fit, a screenshot or a PDF page at the wrong size will be out. Say what you checked it against.

Take it from every page, not the first one that answers. A roof is on the plan as a dashed line and on every elevation; a window is on the plan and on an elevation. Where two pages disagree, ask.

From a photo or sketch, say what can be read and what cannot. A photo gives shape and count, rarely size: ask for one known size, such as a door height or a tent width, and scale from it, and say so.

## 2. Before each new tool: the Vectorworks manual
`suite_jobs vw_help` with a few words finds Vectorworks' own help page; read it. Learn what each input means before using it: a roof's edge numbers, a wall's peaks, a section's look direction. If an answer surprises you, read the page again before trying again.

## 3. While drawing: check each part
After each part, check it two ways:
- **By number.** `organise check` measures position, top, bottom and height against the source figure, pass or fail. `edit_shapes settings` reads a wall's ends, height and peaks. `read_drawing` lists what is there.
- **By eye.** Make the view the source shows: Top/Plan for a plan, a section viewport looking at each face for an elevation. `look` at it and compare it with the source page: outline, roof line, openings, levels, overhangs, what is covered and what is open.

A part that fails is fixed now, not at the end.

## 4. Before saying it is done: the full recheck
Go down the source list again. For each line give the source figure, the drawing's figure and pass or fail. Show it to the user. Every fail is fixed and checked again. Nothing is called finished while a line is failed or not checked.

## Things that went wrong before, so check them every time
- A roof drawn to the outside of the walls, when the plan's dashed roof line ran out over a deck and 900 past each end.
- A sloping wall that drew as a sliver: look at every sloping wall in 3D.
- A section that drew only what the cut line crossed: look at every elevation and section after making it.
- A door setting the reply said was changed, which had gone back by the next read: read every change back.
- Positions read with a 3D view in front, 30 m out: read positions in Top/Plan.
- Copies of 3D objects that went up instead of along: check the copies' positions.
