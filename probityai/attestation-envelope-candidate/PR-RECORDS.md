<!--
Archived from https://github.com/probityai/agent-evidence-vectors/pull/756 on
2026-12-01. The text below the marker is the PR body verbatim, byte-exact as
retrieved, LF-normalized for storage; sha256 of the archived text (the verbatim
section as stored, below the marker): 3a507b2bd848808148b9476f58c27e4932ea93707e4e23699633ca60ed1ebf10.
Venue facts: opened 2026-11-25T11:56:08Z by astrogilda; merged 2026-12-01T11:43:32Z
(merge commit 9fb63a647436973bb563cde71e4c0c3d7aa8a6b8, head
0e9aed4a70dc1cce20d4a71d3865ec3197b8a783); no comments on the PR.
-->

PR #756 verbatim archive — sha256 of archived text: 3a507b2bd848808148b9476f58c27e4932ea93707e4e23699633ca60ed1ebf10
================================================================

Registers `predicate/v1/attestation-envelope` for the fixed 128-octet attestation envelope in Section 7.2 of `draft-li-rttp-iqa-addressing-03` (text sha256 `73470850daae844c51f281d6acf6d74419bb1b8c762270f1c411469c78cbc52c`), the revision Aicent-com confirmed in #585. The layout, the closed standing set and the verification procedure stay in the draft; nothing is vendored.

- `spec/predicates/REGISTRY.md`: the new entry, with the revision 02 to 03 difference recorded (flags are `MUST be 0x0000`, and the verification procedure rejects any other value).
- `docs/proposals/predicate-registry-rfc.md`: the slot row now names revision 03.
- The draft's `AE128-VECTOR-1` attestation field, recomputed from its parameters under revision 03, matches the printed `4bd14b6a...b84596a`.

The corpus is next: the emitter's fail-closed family plus a non-zero-flags negative, tracked in #585.

Refs #585
