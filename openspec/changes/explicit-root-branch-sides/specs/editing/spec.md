## MODIFIED Requirements

### Requirement: Add child node
The system SHALL provide an `Add Child` command (shortcut `Tab`) that appends a new child as the last child of the selected node, unfolds the selected node if it was folded, selects the new child, and enters in-place text editing on it with empty text. When the selected node is the root, the new child SHALL be created with side `Right`.

#### Scenario: Add child to selected node
- **WHEN** node `A` with children `[B]` is selected and the user presses Tab
- **THEN** `A`'s children become `[B, New]`, `New` is selected and in edit mode with an empty text field, and the map layout updates to show it

#### Scenario: Add child to folded node
- **WHEN** folded node `A` is selected and the user presses Tab
- **THEN** `A` is unfolded, a new last child is added, selected, and opened for editing with all previous children visible

#### Scenario: Cancel creation with Escape
- **WHEN** a new child is being edited for the first time and the user presses Esc
- **THEN** the new node is removed, the previous node is selected, and no undo step is left behind

#### Scenario: Tab on root adds a right branch
- **WHEN** the root is selected and the user presses Tab
- **THEN** a new last root child with side `Right` is created, selected, and opened for editing

### Requirement: Add sibling nodes
The system SHALL provide `Add Sibling After` (`Enter`) and `Add Sibling Before` (`Shift+Enter`) commands. On a non-root selected node, they SHALL insert a new node immediately after or before the selected node under the same parent, unfold the parent if folded, select the new node, and enter edit mode with empty text. When the selected node is a root child, the new sibling SHALL be created with the side the selected node is currently shown on. On the root node, `Enter` SHALL add a new root child with side `Right` and `Shift+Enter` SHALL add a new root child with side `Left`; the new node is appended as the last root child, selected, and opened for editing.

#### Scenario: Add sibling after
- **WHEN** the second child `B` of `[A, B, C]` is selected and the user presses Enter
- **THEN** the children become `[A, B, New, C]` and `New` is selected and in edit mode

#### Scenario: Add sibling before
- **WHEN** the first child `A` of `[A, B]` is selected and the user presses Shift+Enter
- **THEN** the children become `[New, A, B]` and `New` is selected and in edit mode

#### Scenario: Enter on root adds a right branch
- **WHEN** the root node is selected and the user presses Enter
- **THEN** a new last root child with side `Right` is created, selected, and opened for editing

#### Scenario: Shift+Enter on root adds a left branch
- **WHEN** the root node is selected and the user presses Shift+Enter
- **THEN** a new last root child with side `Left` is created, selected, and opened for editing

#### Scenario: Sibling stays on the shown side of a root branch
- **WHEN** a root child that is currently shown on the left is selected and the user presses Enter or Shift+Enter
- **THEN** the new sibling is created with side `Left` next to the selected node

## ADDED Requirements

### Requirement: Add root branch on a side
The system SHALL provide `Add Branch Left` and `Add Branch Right` commands. They SHALL add a new root child with side `Left` or `Right` as the last root child, select it, and enter edit mode with empty text.

#### Scenario: Context menu on the root
- **WHEN** the user right-clicks the root and chooses `Add Branch Left`
- **THEN** a new root child with side `Left` is created below the existing left branches, selected, and opened for editing

### Requirement: Side-aware moving of root branches
`Move Up` and `Move Down` on a root child SHALL move the node among the root children shown on the same side. When the node is the topmost (or bottommost) node on its side, the command SHALL move it to the top (or bottom) of the other side and record that side explicitly. Each move SHALL be a single undoable change.

#### Scenario: Move within a side
- **WHEN** root children `A` and `B` both have side `Right` and `B` is selected and the user invokes Move Up
- **THEN** `B` is shown above `A` on the right

#### Scenario: Move past the edge wraps to the other side
- **WHEN** `A` is the topmost right branch, the left side has branches `L1`, `L2`, and the user invokes Move Up on `A`
- **THEN** `A` has side `Left` and is shown above `L1`

#### Scenario: Undo restores side and position
- **WHEN** a root branch was moved to the other side and the user invokes Undo
- **THEN** the branch is back on its previous side at its previous position

### Requirement: Start editing by typing
The system SHALL start editing the selected node when the user types a printable character without Command or Control, and the typed characters SHALL replace the node's previous text. Space, Backspace, and Delete SHALL keep their existing commands.

#### Scenario: Typing replaces the label
- **WHEN** node `A` labelled `Old` is selected, no edit is active, and the user types `New`
- **THEN** the in-place editor is open on `A` and contains `New`

#### Scenario: Modified keys do not start editing
- **WHEN** a node is selected and the user presses a key with Command or Control held
- **THEN** no edit is started by the key
