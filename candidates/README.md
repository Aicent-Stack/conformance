# candidates — Aicent Stack vector families

This directory holds the seven vector families authored by Aicent Stack for the **RTTP & IQA** dual-pillar line. Each family is a self-contained directory with its candidate description, frozen vectors, checker, mutation battery and provenance record. Six families anchor to `draft-li-rttp-iqa-addressing-02` and are merged into the lab mainline; the seventh anchors to revision `-04` and is filed for maintainer review.

These are submitter-authored candidates. They add nothing to the lab's schema, failure classes or verifier behavior, and are not described as admitted to, accepted by, validated by or certified by any lab.

## Technical neutrality

Attribution in this repository is technically neutral. Running a checker, reporting a
defect, and maintaining artifacts are credited on the technical record by pinned digests
and offline replay, regardless of who performed them. What is not credited is the campaign
layer around a finding: coordinated mutual endorsement, attribution claims by association,
private vocabulary or ledger pushes, and reciprocity demands for personal credit. Run
records are judged on bytes alone.

## The seven families

| directory | scope | source anchor | lab record |
|---|---|---|---|
| [`aicent-pulse-header/`](aicent-pulse-header/) | 128-octet pulse header layout, extension block, TTL and timestamp semantics (§7.1, §7.1.1, §7.1.2) | `-02` | [PR #222](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/222) (merged) |
| [`aicent-ae128-fail-closed/`](aicent-ae128-fail-closed/) | AE-128 attestation envelope parse-time fail-closed rules and canonical HMAC (§7.2) | `-02` | [PR #221](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/221) (merged) |
| [`aicent-route-shard/`](aicent-route-shard/) | `ROUTE_SHARD` derivation, authority-only boundary and 8-hex display red line (§4.4, §9.1) | `-02` | [PR #223](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/223) (merged) |
| [`aicent-uri-grammar/`](aicent-uri-grammar/) | `rttp` URI ABNF, lowercase canonical form and exclusions (§4.1, §4.2) | `-02` | [PR #224](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/224) (merged) |
| [`aicent-grant-ref/`](aicent-grant-ref/) | refusal vocabulary, priority order, `grant_ref` and null observation (§8.1, §8.2) | `-02` | [PR #210](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/210) (merged) |
| [`aicent-lease-boundary/`](aicent-lease-boundary/) | lease boundary conventions, expiry, answer modes and refusal rules (§6.1) | `-02` | [PR #212](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/212) (merged) |
| [`aicent-scoped-seal-key/`](aicent-scoped-seal-key/) | scoped seal keys, Organ Authorization credential, sealed records (§8.2.1, §8.2.2, §6.5) | `-04` | [PR #303](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/303) (maintainer review) |

## Recorded run

[`family-runner/run-output.json`](../family-runner/run-output.json) records the author-produced Mode A run over all seven families: 169/169 cases agree and 108/108 mutants killed. Per-family counts are 25 cases / 21 mutants (`aicent-grant-ref`), 15 / 17 (`aicent-lease-boundary`), 21 / 15 (`aicent-ae128-fail-closed`), 24 / 19 (`aicent-pulse-header`), 26 / 12 (`aicent-uri-grammar`), 16 / 9 (`aicent-route-shard`), and 42 / 15 (`aicent-scoped-seal-key`). The repository CI re-runs the harness and gates on a byte-identical reproduction of that recorded output.

External readings and independent reproductions belong under [`replay/`](../replay/), [`lra-runner/`](../lra-runner/) or the corresponding lab record, not inside a family directory.
