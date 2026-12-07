# Slideworks for Claude

Build consulting-grade, editable PowerPoint decks in Claude from Slideworks' curated layout library.
The plugin adds the Slideworks connector (`https://mcp.slideworks.io/mcp`) and a skill that guides
Claude from storyline to finished deck.

Requires a Slideworks account. You sign in at app.slideworks.io the first time Claude uses it.
Get access at [slideworks.io](https://slideworks.io).

## Install

In Claude: Customize → Plugins → Slideworks.

In Claude Code:

```
/plugin marketplace add slideworks-io/slideworks-plugin
/plugin install slideworks@slideworks
```

## Plan and trial messages

Slideworks adds its own lines to the results of its render tools (`render_deck`, `render_slides`,
`render_slide`, `render_reference_slides`). On a free trial: the free slides left after each render
and, when they run out or are too few for a render, a link to subscribe to a paid Slideworks plan
(a member is asked to contact their organization's owner instead; a full-access customer is offered
their own seat at a discount). When a subscription has ended or does not cover a render: a link to
renew it or to the billing page. Claude shows these lines at the end of its reply. `edit_theme`
returns a link to the theme builder in the Slideworks dashboard. Results carry no affiliate links or
third-party promotion.

## Data

The slide content Claude writes is sent to Slideworks, which renders the deck. See the
[privacy policy](https://slideworks.io/privacy) and [terms](https://slideworks.io/terms).
Support: info@slideworks.io.
