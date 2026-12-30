## ADDED Requirements

### Requirement: Root branches are not redistributed
The layout SHALL place every root child with an explicit side on that side. A root child without an explicit side SHALL be shown on the right. The layout SHALL NOT move a root child from one side to the other as a result of another node being added, removed, moved, folded, unfolded, or resized.

#### Scenario: Side-less root children
- **WHEN** the root has children `A` and `B`, both without an explicit side
- **THEN** `A` and `B` are both shown on the right, `A` above `B`

#### Scenario: Adding a node keeps existing sides
- **WHEN** the root has a left branch `L` and a tall right branch `R`, and a new right branch is added
- **THEN** `L` is still shown on the left

#### Scenario: Folding keeps existing sides
- **WHEN** a root branch with a large subtree is folded or unfolded
- **THEN** every other root child stays on the side it was shown on
