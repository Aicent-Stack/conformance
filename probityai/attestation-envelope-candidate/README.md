# attestation-envelope-candidate — our issue #585: registration candidate for the predicate for the AE-128 attestation envelope

Issue filed by us ([probityai/agent-evidence-vectors#585](https://github.com/probityai/agent-evidence-vectors/issues/585)),
2026-11-13T14:50:24Z, **open** (see [`ISSUE-RECORDS.md`](ISSUE-RECORDS.md) for the verbatim archive).

What it proposes: a registration candidate for the second normative object the draft fixes — the
fixed 128-octet attestation envelope of draft-li-rttp-iqa-addressing-02 Section 7.2 (sha256
`02491c5a59d1e7471be04e8e0d4933dfc22ce19f9b054ead0aa449d6b4485044`), evidence-shaped in the same way
as the `predicate/v1/refusal-reason-priority` entry already registered via #492: layout and closed
verdict set stay normative in the draft, this repository would carry the corpus and the rails, no
vendoring required. The opening question asks whether the object fits the registry's scope; a
one-line no is stated to be a complete answer.

Material offered if the scope fits: byte-exact reproduction of the Section 7.2.1 vector
`AE128-VECTOR-1`; fail-closed negatives (length, magic, version, algorithm, standing outside the
closed set, non-zero reserved/extension); lease freshness as a two-instant record (the same
receiver-clock shape the refusal corpus exercises through `observation_as_of_ms`); canonical-rule
checks (zeroed attestation coverage input; rejection of standing-swapped or organ-swapped variants).

Sources in the issue: the sealed family report at <https://iqa.org/conformance/aicent-ae128-fail-closed/>
and the same vectors as a candidate in the LFDT lab ([PR #221](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/221), open at archive time).
HMAC key material stays with the verifier; corpus records would carry frame bytes and verification
outcomes, not keys. Naming is the venue's call; `attestation-envelope` is offered as a suggestion.

Same-day edit (2026-11-13T14:57:44Z): a Cross-references section was appended to the issue body —
the verbatim archive of the issue at [`ISSUE-RECORDS.md`](ISSUE-RECORDS.md) plus the sealed family report. The archive below
[`ISSUE-RECORDS.md`](ISSUE-RECORDS.md) was refreshed to the post-edit generation; the first-generation
sha256 is recorded in its header.

## Outcome (2026-12-01): the chain from this issue to a registry entry

Gilda (@astrogilda) answered the scope question on 2026-11-25T05:08:14Z — the object fits, a
corpus and its readers here with nothing vendored, the refusal-reason-priority entry (#544) as
the template — and we confirmed the same day (2026-11-25T07:32:12Z) that the entry should name
the current revision, -03 (sha256 `73470850daae844c51f281d6acf6d74419bb1b8c762270f1c411469c78cbc52c`),
with the layout, the closed standing set and the refusal vocabulary unchanged. The verbatim
thread lives in [`THREAD.md`](THREAD.md).

The venue then opened PR [#756](https://github.com/probityai/agent-evidence-vectors/pull/756)
(operator Gilda, @astrogilda) on 2026-11-25T11:56:08Z and merged it on 2026-12-01T11:43:32Z
(merge commit `9fb63a647436973bb563cde71e4c0c3d7aa8a6b8`, head `0e9aed4a70dc…`, no comments;
see [`PR-RECORDS.md`](PR-RECORDS.md)). The registry now carries `predicate/v1/attestation-envelope`
anchored to draft -03, records the revision 02→03 difference (flags are `MUST be 0x0000`, the
verification procedure rejects any other value), and verifies `AE128-VECTOR-1` recomputed under
-03. The issue itself stays open: the corpus is the venue's next step, tracked in #585.

Why this node matters to our line: the AE-128 envelope — the second normative object the draft
fixes, the one the refusal answers are answers over — is now a registered predicate in the
venue's registry under its own URI, with the current revision named and nothing vendored, exactly
as the issue proposed. No action was required from us; the venue made all venue-side changes
upstream.
