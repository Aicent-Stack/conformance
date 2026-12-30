# candidates — Aicent Stack vector families

This directory holds the seven vector families authored by Aicent Stack for the **RTTP & IQA** dual-pillar line. Each family is a self-contained directory with its candidate description, frozen vectors, checker, mutation battery and provenance record. Six families anchor to `draft-li-rttp-iqa-addressing-02` and are merged into the lab mainline; the seventh anchors to revision `-04` and is filed for maintainer review.

These are submitter-authored candidates. They add nothing to the lab's schema, failure classes or verifier behavior, and are not described as admitted to, accepted by, validated by or certified by any lab.

## Technical neutrality

All filings archived here follow one standard of technical neutrality, modeled on the
public review norms of the venues to which they are submitted:

1. **Bytes over identity.** Technical findings are presented as reproducible artifacts:
   pinned digests, frozen public inputs, offline replay commands, and exact references
   to published specification sections. Who wrote a checker, who ran a measurement, or
   which organization a contributor belongs to is recorded only on the technical record
   where attribution is due, never as a substitute for evidence.
2. **General solution, one reference implementation.** Drafts describe a general
   engineering approach and its applicability conditions, trust assumptions and limits.
   Any named implementation (`iqa-mcp`, `iqa-org`, `rttp`, or others) appears only as
   *one open-source reference implementation among possible implementations*, not as
   a required, exclusive, endorsed, adopted, certified or standardized solution.
3. **No status inflation.** `rttp://` and `iqa://` are *IANA Provisional CRI 27/28*;
   `draft-li-rttp-iqa-addressing-04` is an *Independent Submission, in review*
   (Informational) document in the I-D track, stated separately from the IANA status.
   Filings make no claim of standardization, adoption, certification or joint ownership,
   and add no extra status commentary to either line.
4. **Procedural, venue-owned review.** A filing is an invitation to review, decided by
   the upstream maintainers under their own issue, PR and CI process. Verbatim archives
   of public maintainer responses are pinned by URL and digest; draft text is never
   presented as an accepted upstream change.
5. **Attribution by layer, no campaign layer.** Credit follows the technical layer
   (runner, repository, operator, pinned digest, published record). No filing in this
   directory adopts third-party campaign vocabulary, private ledgers, mutual-endorsement
   formulas, reciprocity demands for personal credit, attribution-by-association, or
   any naming of individuals or groups in disputes unrelated to the technical record.
   Feedback stays inside the venue's procedural channel; coordinated endorsement or
   attribution campaigns are neither engaged nor reproduced here.
6. **Public material only.** Filings contain public specifications, public repository
   paths, public package artifacts and public URLs. No private keys, signing-host code,
   internal identifiers, private paths, internal ledgers or non-public correspondence
   are included.

These constraints apply to every future filing placed under `external-prs/`.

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
