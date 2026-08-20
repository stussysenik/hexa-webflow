# visual-editing

## ADDED Requirements

### Requirement: Select an element in the live render
Clicking a rendered element SHALL resolve to the IR node that produced it and
display a highlight overlay without mutating the app's DOM.

#### Scenario: click resolves to IR path
- **WHEN** the user clicks a rendered element in a running app
- **THEN** the inspector focuses the corresponding IR node by path
- **AND** a highlight overlay marks the element's bounds

### Requirement: Gesture edits become immutable versions
An inspector edit (text, color token, spacing) SHALL be applied as a pure IR patch
that produces a new version in the edit graph; prior versions SHALL remain
byte-identical.

#### Scenario: touch edit creates a child version
- **WHEN** the user edits a selected node's text and commits
- **THEN** a new version with mode "touch" appears in the timeline as a child of head
- **AND** the parent version's stored document is unchanged

#### Scenario: patch purity across backends
- **WHEN** the same patch is applied on the C and JS backends
- **THEN** the resulting documents are byte-identical (golden test)
