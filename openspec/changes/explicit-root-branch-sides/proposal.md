# Proposal: Explicit Root-Branch Sides

## Why

Today every node added under the root has no explicit side. The layout balances root children by
height, so pressing Enter on the root alternates between left and right and the user has no way to
choose. Moving a root branch also ignores sides: Move Up/Down swaps by child index, so next to a
branch on the other side the node does not move on screen. And renaming a selected node needs F2
or a double-click first, although every other mind-map tool starts editing as soon as you type.

## What Changes

1. **Enter picks a side.** On the root, Enter adds a branch on the right and Shift+Enter adds one
   on the left. On a root branch, Enter/Shift+Enter add the new sibling on the same side as the
   selected node.
2. **Context menu on the root** offers `Add Branch Left` and `Add Branch Right`.
3. **Move Up/Down are side-aware for root branches.** A root branch moves among the branches on
   its own side; moving past the top (or bottom) moves it to the top (or bottom) of the other
   side.
4. **Typing edits.** Typing a printable character with a selected node starts editing and replaces
   the label with the typed text.
5. **Adding never redistributes.** Existing root branches stay on their side when a node is
   added, moved, folded or resized. Root children without an explicit side (`Inherit`, only
   possible in files made by other tools) are always shown on the right instead of being balanced
   by height.

## Impact

- Affected code: `crates/mindmap-layout/src/lib.rs` (root-side resolution),
  `crates/mindmap-editor/src/lib.rs` (creation, move commands),
  `crates/mindmap-app/src/app/{actions,menus,shortcuts}.rs` (actions, context menu, typing),
  `crates/mindmap-app/src/app/dialogs.rs` and `README.md` (shortcut lists).
- Affected specs: `editing`, `layout` (delta specs in `specs/`; the base change
  `build-mind-map-core-in-rust` is not archived yet, so its requirement text is what gets
  modified).
- No file-format change: sides are already stored as `POSITION`.
- Documents saved by this change will contain more explicit `POSITION` values on root branches.
  FreeMind/Freeplane read these as-is. A map written by another tool whose root branches carry no
  `POSITION` changes look: those branches all appear on the right instead of being split.

## Decisions Taken While Drafting (not yet confirmed)

- Every new root child gets an explicit side, including `Tab` on the root, which adds on the
  right (the layout's existing tie-breaking side).
- A root child without an explicit side is shown on the right. Height balancing of such children
  is removed.
- New root branches are appended to the bottom of the chosen side.
- Typing replaces the label instead of appending to it.
- "Move it over root" is read as: Move Up/Down continue across the root on to the other side.
