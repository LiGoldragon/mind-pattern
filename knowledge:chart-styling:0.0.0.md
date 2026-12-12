---
description: A chart is written for a page, and given colour or styling.
dependencies: []
---

A chart's look is set in one place, the builder's chart style configuration: `book-chart-style.json` beside `book-build`, or the file given to `book-build` and `book-check` by `--chart-style FILE`. `book-build` adds its classes to every flowchart, graph, state, class, block and entity chart. A chart writer names a configured class where the chart takes one, and writes no colour or style of its own.

For `xychart`, write the labels and data; leave colour, contrast and label fit to the builder. It supplies a high-contrast palette for light and dark, draws thick lines, and fits the labels to the plot without overlap or clipping, including the labels to the left of horizontal bars.

A label is never cut, truncated, ellipsized or abbreviated. Wrap it or reflow the chart: make it taller, lay the bars horizontally, or give the axis more room. The drawn lettering never goes below the reading minimum in the chart style configuration, 14 CSS px by default.

The configured classes are `signal`, `op` and `warn`. Give one kind of thing one class on every chart of the page. `book-check` does not refuse a class name that is not configured, and such a node draws unstyled, so name only these.

A node takes its class by `:::`, or by a `class` line; an edge is given an id and takes its class by a `class` line; a subgraph, and a node written with `@{ }`, take theirs by a `class` line alone.

```mermaid
flowchart TB
  U@{ shape: circle, label: "Living" }
  subgraph S["Flow"]
    P@{ shape: stadium, label: "Process" }
    OK{"Valid?"}:::op
    D@{ shape: cyl, label: "Store" }
    X["Refuse"]:::warn
  end
  U --> P --> OK
  OK e1@-- yes --> D
  OK e2@-- no --> X
  class U signal
  class P,D op
  class e2 warn
```

In a block chart, `class A signal`; in a class diagram, `class Animal:::signal`.

`book-check` refuses a chart that styles itself: `classDef`, `style`, `linkStyle`, `look`, `theme`, `themeCSS`, colour in `themeVariables`, `%%{init}%%`, `layout: elk`, icons, `fa:` labels and `click ... call`, even when they match the configuration. Font settings stay open to the chart.

Shape follows kind: `@{ shape: cyl }` for a store, `stadium` for a process, `circle` for an actor, `diamond` for a decision. Draw top to bottom, narrow, with short labels in quotes.

`book-check` parses every chart with the page's Mermaid, 11.16.1, as written and with the configuration added, and refuses one that does not parse. It also checks the chart as drawn at the configured phone and desktop widths in both themes. It joins wrapped lines to compare the drawn label with its whole source text, and refuses changed, missing or clipped labels or lettering below the reading minimum. It checks contrast and line weight on `xychart`.
