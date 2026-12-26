# Ticket 006: Pin the DSL manifest to a revision it conforms to

- **ID**: ticket-006
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-26

## Goal and scope

`dsl-manifest.json` names schema revision `b7d0595c`, which does not know the
field `llm.decisionProtocol` that the manifest carries. Name `c9b44856` instead,
the current revision, which requires the field.

## Acceptance criteria

- [x] AC-01: The manifest has no errors against the schema revision it names.
- [x] AC-02: `dsl_check.py validate` from that revision passes.
- [x] AC-03: `python3 standard/conformance.py --all` passes.
