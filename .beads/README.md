# Local Beads store

Use [the task-tracking guide](../docs/beads.md).

This directory contains the sole local task store for this repository.
All jj workspaces must select the primary store explicitly. Do not initialize
another task store in a sibling workspace.

The native database is ignored. A clone or code push does not restore it.
Use the documented native backup and new-empty-destination restore procedure.
Task readiness does not approve human acceptance, integration or deployment.
