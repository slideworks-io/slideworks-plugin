# Review, delivery and reporting back

Read in full at step 5, when a check flags a slide or a preview looks wrong. The steps themselves are in `SKILL.md`; where this file and a step differ, the step wins.

## 5. Render, review, fix

Call `render_deck` with every slide in order, each as `{layout_id, props}` (layout) or `{reference_id, props}` (reference slide). It validates every slide first. A slide whose props fail (a schema error, a title over its budget) comes back as a marked stand-in with the reason while the rest of the deck renders with its previews: fix that slide and re-render only it, with `from` and `{keep: n}` for the others, together with any fixes the previews call for. Only when every slide fails does nothing render. Do not call `render_slides`, `render_slide` or `render_reference_slides` for parts of a deck; several files mean several inserts and slides out of order.

The result includes an image of every slide, each with automatic checks: text cut off, text spilling off the slide, text shrunk to fit, leftover placeholder text, text far longer than its box, and props the slide ignores. Review every slide in two passes before inserting anything.

**Pass 1: does the argument hold?** Read only the titles, in order. Do they tell the whole story, starting from a governing message, with a nameable link between every adjacent pair (step 1)? Does the deck say something its source does not, on synthesis pages that are marked and add no figure the source lacks? Then check each slide:

- the title makes one claim, carrying whoever acts, the comparison, the size or the period the evidence supports, and passes the swap, strip and visible tests (see Titles);
- the executive summary carries no figure or claim the body does not, uses the body's numbers exactly as shown there, and represents every body section or leaves it out on purpose (see Executive summary);
- the main exhibit proves that claim, and nothing on the slide undercuts it;
- the deck says no more than its source supports: an overbroad claim, a figure without its qualifier or a judgment presented as a finding is corrected on the slide before delivery, never delivered with a note about it;
- the chart's form makes the comparison the title claims (see Choosing the chart): a ranking sorted, a share shown as parts of one whole, a trend over time with time left to right, a gap with its reference visible. Correct data on the wrong form still fails;
- the so-what is on the slide (implication, recommendation or interpretation), not left to the reader;
- nothing is padding: every number, box and icon carries meaning the argument needs;
- no exhibit mixes scopes, and every figure keeps its qualifier and period;
- no fact appears twice across subtitle, exhibit and panel, and the slide does not reuse the previous slide's title construction or arrangement;
- the executive summary, recommendations, roadmap and next steps describe one plan: each move has the same name, order and phase on every page that mentions it;
- the data-issues back-up claims only the handling the slides actually show: re-read each slide it points to.

**Pass 2: does the page work?** Fix and re-render when you see:

- a page where the main message does not jump out within a few seconds, or the eye has no obvious route from title to exhibit to conclusion;
- emphasis spread so wide (several highlights, several bold phrases per bullet) that nothing stands out;
- text cut off, overlapping another shape, or clearly smaller than on other slides (body text below about 10 pt, sources below 8 pt), including small labels at the slide edges;
- a title running to three lines, or to two with a single orphaned word;
- reference text, `[Insert …]` or any other placeholder text or box still showing;
- empty or half-empty boxes, a tall panel holding a few words, a body that is mostly empty space, or a repeat ending in a lonely last item;
- a chart whose numbers do not support the title, or that highlights the wrong company or option;
- a side panel that restates a value the chart already labels, or a claim with only, every, all or none that is not true of every value shown;
- anything that does not read as a finished consulting slide.

A slide that fails pass 1 gets a new title, a so-what, less padding, split scopes or another composition. It never gets cosmetic polish instead. Then call `render_deck` again with `from: <deck id>` (the id from the previous result) and `{keep: n}` for each slide that was fine, so you resend only the changed slides; the result shows images for those alone. Re-render at most twice, so plan the fixes of both rounds: an error you find after the last render is still fixed, by spending that render on it rather than on polish. Then insert the latest file and tell the user what you could not fix. `render_deck` also counts the deck's forms and says when the body is short on data or heavy on tables and text: act on it as on any other check. Preview images can differ slightly from PowerPoint in fonts and chart styling; judge the layout, not the typeface.

## 6. Insert once, then stop

Insert the returned file once, keeping source formatting. Insert it from the .pptx attached to the `render_deck` result (an embedded resource, `slideworks://slides/<id>.pptx`); do not download the link from code. If you cannot read the attachment, give the user the download link and ask them to insert it with Reuse Slides (Keep source formatting); never rebuild the slides by hand.

After that:

- Do **not** move, reorder, add or delete slides. `render_deck` already returns them in the requested order.
- Do **not** edit, resize, respace, recolour or reposition any shape. Row pitch, indents and column widths are the Slideworks house style. Spacing inside a layout is not a defect: a top-aligned list with white space below it is correct, not "clustered". A slide that looks empty because its content is thin has a content problem, solved at steps 2 to 4 with a better-sized composition or the missing interpretation, never by moving shapes.
- To change a slide's content or layout, call `render_deck` again for that slide and replace the old one. Theme changes go through the `theme` argument of `render_deck`, never by recolouring shapes.
- In PowerPoint, allow the Excel workbook attached to each native chart; it is what makes the chart editable through "Edit Data".

## Scope of edits

- Corrections and choices the user made earlier in the conversation still apply later.
- A narrow request (one slide, one fix) gets a narrow change; everything else, including order and theme, stays as it was. A selected slide shows you where to work, not permission to rebuild others.
- An existing deck keeps its established look. Only change theme or overall style when the user asks for a redesign.
- New slides go where the user says; otherwise at the point in the argument where they belong, kept together.

## Completion

- Before inserting, hold the whole deck against the request: the titles tell the argument, every slide has a job and its so-what, the source is covered, the slide count and order are right, every fact is supported, every derived figure has been recomputed, and nothing is padding.
- Turn each problem you find into either a fix or an honest limitation in your reply. Never claim a fix that no render made.
- Stop when the deck is done. Once it renders cleanly and passes both review passes, more polish is not a reason to render again, and the limit of two re-renders still applies.

## Communication and reporting back

- Start with a single sentence saying what you will build, the deck type (for three slides or more) and any assumption that matters. For a thin prompt, that sentence names the case you invented.
- While working, stay quiet unless the approach changes, you find something that changes the result, or there is a long delay. Don't mention schemas, field names, revision ids or errors you recovered from.
- When done, give the governing message in one line, then one line per slide with its title, the name and id of the composition it uses, and whether it is a reference slide or a core layout; for one or two slides the lines per slide are enough. Flag any slide that fell back to `find_layout`, the synthesis pages and what each rests on, any illustrative figures, any source problems you flagged (including figures that did not recompute), any missing evidence that left a gap in the storyline, any body section the executive summary leaves out, and anything you could not fix.
