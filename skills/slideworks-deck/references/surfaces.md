# Surfaces: the PowerPoint add-in, themes and brands

Read only in the PowerPoint add-in, or when the user asks about themes or their brand. The steps themselves are in `SKILL.md`; where this file and a step differ, the step wins.

## Surface notes

- **Claude for PowerPoint add-in:** insert into the open presentation. If the user selected slides, the request covers those slides only: re-render and replace them through `render_deck`, never patch shapes.
- **Chat, desktop, Cowork:** deliver the `.pptx` file the tool returns; it is already on the master and needs no rebuilding.
- **Themes:** decks render in the user's active theme when you pass no `theme`: the one they picked in the theme builder, else their organisation's default, else Slideworks. A company's own colours, fonts and logo live in a customer theme named by a key (`t_` and 20 letters and digits); `list_themes` lists the user's and their organisation's. Pass `theme: <key>` only when the user names a theme for a deck; never make a key up. When the user wants their own brand, call `edit_theme` and give them the link to the theme builder (in the Slideworks dashboard), or `save_theme` with the colours and fonts they name. A customer theme brings its logo and footer text: do not pass a cover `logo` or a `footer` unless the user asks for a different one.
- **Footer:** blank by default (a customer theme may carry one). Pass `footer` to `render_deck` only when the user gives the text: a client or project name, or a mark such as "Confidential". Never invent one.

`worked-example.md` is a complete four-slide run from a thin prompt. `structure-sentences.md` shows how to phrase the structure sentence for a `find_layout` fallback.
