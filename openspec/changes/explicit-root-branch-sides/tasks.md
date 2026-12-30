# Tasks: Explicit Root-Branch Sides

## 1. Layout and editor

- [x] 1.1 Resolve `Inherit` root children to `Right` in `resolve_root_child_sides`; replace the
      balancing layout test with a no-redistribution test.
- [x] 1.2 Add `add_root_branch(side, now)` and route root-level Enter/Shift+Enter and `Tab` to it.
- [x] 1.3 Pass the resolved side into `add_sibling_after/before` for root-level siblings.
- [x] 1.4 Implement side-aware Move Up/Down for root children, including the wrap to the other
      side, and update `can_move_up/down`.
- [x] 1.5 Add editor unit tests for 1.2–1.4 (including undo).

## 2. App

- [x] 2.1 Add `Action::AddBranchLeft/Right`; wire the root context menu and the Edit menu.
- [x] 2.2 Pass the resolved side from the layout when adding root-level siblings.
- [x] 2.3 Start editing on a typed printable character and seed the buffer with it.
- [x] 2.4 Update the Keyboard Shortcuts dialog and `README.md` (Enter/Shift+Enter on root,
      Tab on root adds right,
      typing to edit, Move Up/Down across the root).

## 3. Verification

- [x] 3.1 Add UI tests for the root context menu, typing to edit, and Enter on a root branch.
- [x] 3.2 Run `cargo test`, `cargo clippy`, `cargo fmt --check`.
