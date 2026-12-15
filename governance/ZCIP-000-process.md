# ZCIP-000: ZENDEX Cryptographic Improvement Proposal process

Status: Draft
Category: Process
Created: 2026-12-15

## Abstract

ZCIPs are the written record of proposed changes to ZENDEX's cryptographic architecture. Each proposal has a stable number, a status, and a fixed structure. Proposals start as drafts and move to Accepted, Implemented, Rejected, or Withdrawn.

## Lifecycle

1. **Draft.** Author opens a pull request adding `proposals/ZCIP-NNN-<slug>.md`.
2. **Review.** Technical contributors review specification, security, and compatibility sections.
3. **Accepted.** Merged with a review record.
4. **Implemented.** Linked to a release or commit in an official repository.
5. **Rejected or Withdrawn.** Kept in the repository with the reason.

## Template

```markdown
# ZCIP-NNN: Title

Status: Draft | Accepted | Implemented | Rejected | Withdrawn
Author:
Created: YYYY-MM-DD
Category: Architecture | Interface | Security | Process

## Abstract

## Motivation

## Specification

## Security considerations

## Compatibility

## Upgrade strategy

## References

## Implementation status
Proposed | In development | Implemented (link required)
```
