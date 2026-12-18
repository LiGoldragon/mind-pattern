---
description: A book's source and publication.
dependencies: [vision:presentation:0]
visibility: legacy-harness
---

The flow that orders a book gives the publisher, { Psyche book Haiku }, one Task naming the author's source. Speed first: his time is worth more than the usage. The publisher runs the steps below itself, or by one subagent, waits for nothing, and publishes as soon as the page builds and `book-check` passes. Nothing is published that `book-check` has not passed. A bare Markdown file of `~~` or `━━━` rows is not a source.

1. The author gives only its changes, in any form: new modules whole, and for an existing module only its replacements. It never rewrites a module whole or reshapes what it wrote.
2. The publisher makes the directory from those changes.

```sh
book-tools copy DIRECTORY MODULE... --title NAME.1 --creator MODEL [--kind Review]   # modules as on origin main, revision recorded
book-tools new DIRECTORY REPOSITORY MODULE      # an empty copy of a module that does not exist yet
book-tools remove DIRECTORY MODULE              # a module named as removed
book-tools replace COPY OLD NEW                 # one exact, unique replacement; OLD and NEW are files, - for standard input
```

3. It runs the check with notices off. A source `book-check` refuses is not published. PageBuilder makes the syntax-only correction described below; any other refusal is recorded as a blockage.

```sh
T=$(mktemp -d); printf 'Off\n' > $T/n.datom
BOOK_NOTICE_CONFIGURATION=$T/n.datom book-check /abs/DIRECTORY   # errors as JSON, exit 1 on any
```

4. It builds with `book-build DIRECTORY OUT.html` and publishes at once. The page's own title tag gives it its title, so the title is set in the source and not passed at publishing. It enters the page in the open-books record with its comment watch connected, and closes the Task with Done and the link.
5. The address goes to the living as soon as the page is up. It does not go to a design thread.

## A page assigned to PageBuilder

If a chart or syntax error can be fixed without changing what the page says or shows, PageBuilder fixes it in the authored source and carries the page on without waiting. It does not make a change to what the author said.

No design thread is told anything about publishing. A publishing matter goes to direction only when direction must act on it.

PageBuilder checks the rendered page and hands Book the exact checked file and its SHA-256. Book checks the hash and uploads those bytes without rebuilding or converting them.

## Charts are drawn live by the page

No model draws a chart: there is no illustrator, no figure file and no SVG. `book-build` puts every mermaid chart into the page as `<pre class="mermaid">`, its text escaped, and the artifact platform draws it in the reader's browser. A chart's look comes from the builder's chart style configuration, and `book-check` refuses a chart that styles itself (knowledge:chart-styling:0).

A chart fits the width a phone gives the page's content, so its whole shape is seen without scrolling sideways. It is scaled as a whole, keeping its proportions: its shape is not forced into another, and its labels need not be legible before the reader zooms. Pinch-to-zoom stays for the detail. A scrollbox or a cropped chart does not make it fit.

A redo of a page he has not commented on replaces the same edition. A page he has commented on stays as published, and its redo is a new book.

A fence that designs what ethos-zero does not know yet is marked `ethos sketch`: it is highlighted as Ethos and never checked.

The lander runs `book-tools land DIRECTORY`: it applies each copy to the module as it stands now on origin main, and a part that does not apply refuses the whole landing, naming the module.

A presentation that changes no module is Markdown with front matter `type: Plain`, rendered as authored by `book-build`. Its body begins with a `#` heading, which is the page's title; without it the page is named by its file. `book-check` must pass it before it is published.
