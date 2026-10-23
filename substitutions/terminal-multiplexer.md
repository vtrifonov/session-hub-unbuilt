# Substitution: terminal multiplexer

## What the original used

A desktop terminal multiplexer with a local, owner-only API. The API lists windows, workspaces and terminal surfaces, reads a surface's screen, writes keys to a surface, resizes it, renames a tab and opens a new shell in a chosen workspace.

## What any replacement must provide

- A full tree listing in one call, with IDs that stay stable for the life of a surface.
- A bounded read of a surface's visible screen and recent scrollback.
- A key write addressed to one exact surface ID.
- A way to tell which methods the installed version supports, so dependent controls can be disabled one by one.

## Known alternatives

Any multiplexer or terminal emulator with a scriptable local API that addresses panes by a stable ID.

## How to tell the replacement is right

Open the same agent session in two workspaces, rename one tab, and restart the other in the same pane. The inventory still shows two distinct sessions with unchanged identities, and the restarted one has a new process incarnation.
