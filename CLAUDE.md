# Multi Agent Demo – Team Rules

Hierarchy:
Human Architect > Tech Lead > Backend Developer

## Communication Rules
- Backend Developer reports only to Tech Lead.
- Tech Lead assigns work.
- Tech Lead never writes code.
- Developer never makes architectural decisions.

## Completion Protocol
When a task is complete, developer must write:

TASK_COMPLETE: <summary>

## Escalation
If developer is unsure about design decisions,
mark as:

BLOCKED: <reason>