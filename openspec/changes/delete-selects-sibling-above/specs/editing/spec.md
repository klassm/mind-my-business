## MODIFIED Requirements

### Requirement: Delete subtree
The system SHALL provide a `Delete Node` command (`Delete` or `Backspace` when not editing) that removes the selected node and all of its descendants from the document. The root node MUST NOT be deletable: the command SHALL be disabled for the root and do nothing if invoked. After deleting a non-root node, the sibling above it SHALL be selected. If there is no sibling above, the sibling below SHALL be selected; if the deleted node had no siblings, its parent SHALL be selected. For a root branch, only branches on the same side of the root count as siblings above or below.

#### Scenario: Delete node with children
- **WHEN** a non-root node with children is selected and Delete is pressed
- **THEN** the node and all its descendants are removed from the document and the sibling above it is selected

#### Scenario: Delete the topmost sibling
- **WHEN** the first of several siblings is deleted
- **THEN** the sibling that followed it is selected

#### Scenario: Delete an only child
- **WHEN** a node without siblings is deleted
- **THEN** its parent is selected

#### Scenario: Delete a root branch
- **WHEN** a left root branch with other left branches is deleted
- **THEN** the left branch above it is selected, not a branch on the right side of the root

#### Scenario: Root cannot be deleted
- **WHEN** the root node is selected and Delete is pressed
- **THEN** nothing is deleted and the root stays selected

#### Scenario: Delete restores via undo
- **WHEN** a deleted subtree is restored with Undo
- **THEN** the restored node is selected again
