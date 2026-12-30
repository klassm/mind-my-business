# Design: Explicit Root-Branch Sides

## Current Behaviour

- `Editor::add_sibling_after/before` call `add_child` when the root is selected, which creates the
  node with `Side::Inherit`. `mindmap-layout::resolve_root_child_sides` balances `Inherit` root
  children by height (ties go right), which produces the left/right alternation. Because the
  balance depends on subtree heights, the same mechanism can also flip existing `Inherit` children
  to the other side whenever a node is added, moved, folded or resized.
- For a non-root selection the new sibling copies `node.side`, including `Inherit`.
- `Editor::set_branch_side` exists (undoable, root children only) but nothing in the app calls it.
- `Editor::swap_with_sibling` swaps by child index across all root children, regardless of side.
  The layout stacks each side separately in child order, so a swap with a different-side sibling
  changes nothing on screen.
- `handle_shortcuts` returns without acting on `Event::Text`; editing starts only via F2 or
  double-click (`start_edit_with_cursor`).

## Change

### Layout (`crates/mindmap-layout`)

- `resolve_root_child_sides` resolves `Side::Inherit` to `Side::Right` instead of balancing by
  height. The height bookkeeping in that function is removed. This is the one place that decides
  where a side-less root child is shown, so no edit can move an existing branch across.

### Editor (`crates/mindmap-editor`)

- Add `Editor::add_root_branch(&mut self, side: Side, now_ms: i64) -> Option<NodeId>`: appends a
  root child with the explicit side. Implemented through the existing `begin_creation`.
- `add_child` uses `add_root_branch(Side::Right)` when the root is selected, so `Tab` on the root
  no longer creates `Inherit` children. `add_child` on any other node is unchanged.
- `Editor::add_sibling_after` / `add_sibling_before` keep their signatures. On the root they call
  `add_root_branch` (after = right, before = left). For a root branch as selected node, the new
  sibling gets the side that node is shown on (`Side::or_right`: explicit side, otherwise right).
  No layout is needed because the editor uses the same rule as the layout.
- Add `Editor::move_root_branch(&mut self, up: bool) -> bool`, called from `move_selected_up/down`
  when a root child is selected. `can_move_up/down` return true for any root child that is not
  mid-edit:
  1. Let `same` be the root children shown on the node's side, in child order.
  2. If the node has a neighbour in the move direction within `same`, swap with it
     (`Document::swap_children`) and record the shown side explicitly on the node.
  3. Otherwise it is at the edge: detach it, re-attach at child index 0 (moving up) or as the last
     child (moving down), which is the top/bottom of the other side's stack, and set its side to
     the other side.
  All steps happen in one undoable transaction.
- Non-root-children keep the existing index-based swap.

### App (`crates/mindmap-app`)

- No new `Action` variants: the root context menu shows `Add Branch Right` (`Enter`) and
  `Add Branch Left` (`Shift+Enter`), which queue the existing sibling actions; on the root these
  add a branch on that side. The Edit menu is unchanged.
- `Action::AddSiblingAfter` on the root calls `add_root_branch(Side::Right)`;
  `Action::AddSiblingBefore` on the root calls `add_root_branch(Side::Left)`. Otherwise the action
  passes `self.layout.resolved_side(selection).unwrap_or(Side::Right)` to the sibling command.
- `handle_shortcuts`: when no key produced an action, collect `Event::Text` from this frame that
  is not whitespace-only and arrives with no Command/Ctrl held. On any such text, call
  `start_edit_with_cursor(Some(CursorPlacement::End))` (new placement: caret after the last
  character) and overwrite `edit_buffer` and the editor text with the typed text, so the first
  character is not lost before the text editor gets focus.

## Risks / Trade-offs

- A file from another tool with side-less root branches is no longer split left/right; all of
  those branches show on the right until the user moves them. Set side on a branch (right-click)
  is not part of this change.
- IME composition that starts without a prior `Event::Text` (CJK input on a selected node) still
  needs F2 or double-click. Left as a known limit.
- Space, Backspace and Delete keep their fold/delete commands; they do not start editing.
- A single root branch flips sides on Move Up/Down. This is the keyboard way to flip a side; an
  explicit "Move to other side" command is not added.

## Testing

- Layout tests in `crates/mindmap-layout/src/lib.rs`: `Inherit` root children resolve right; adding
  or folding a node never changes the resolved side of another root child. The existing
  side-balancing test is replaced.
- Editor unit tests in `crates/mindmap-editor/src/tests.rs`: Enter/Shift+Enter side on root,
  sibling inherits the passed side, move within a side, move wraps to the other side with correct
  index and side, each step undoable, `Inherit` node gets pinned when moved.
- UI tests in `crates/mindmap-app/tests/ui_smoke.rs`: root context menu offers both branch items
  and they create on the expected side; typing `A` on a selected node opens the editor containing
  `A`; Enter on a right-side root branch keeps the new node on the right.
