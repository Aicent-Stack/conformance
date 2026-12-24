# conformance

This is the central registry of sealed, byte-replayable conformance run records for the **RTTP & IQA** dual-pillar line. Every run against an external conformance suite — independently produced or author-produced — is recorded here as a self-contained, offline-replayable directory and indexed below. Human-readable report pages live at [iqa.org/conformance/](https://iqa.org/conformance/).

## Directory layout — one top-level folder per lab or project

| folder | lab / project | contents |
|---|---|---|
| [`lra-runner/`](lra-runner/) | **Aicent Stack** (RTTP & IQA, ours) — lease-revocation-axes family | our own runner over our own family (lab PRs #187 / #194) |
| [`candidates/`](candidates/) | **Aicent Stack** (RTTP & IQA, ours) — seven vector families | six -02-anchored families (five merged into the lab mainline: PRs #210 / #212 / #221 / #222 / #224; one filed as a candidate there: PR #223) plus one -04-anchored candidate `aicent-scoped-seal-key` (sec. 6.5, 8.2.1, 8.2.2), with its [18-block recorded-run report](https://iqa.org/conformance/aicent-scoped-seal-key/) and [card on the conformance index](https://iqa.org/conformance/) |
| [`interop/`](interop/) | **Aicent Stack** (RTTP & IQA, ours) | clarification records from the lab interop filings |
| [`aae-runner/`](aae-runner/) | **MoltyCel** (Lars Kersten Kroehl) — moltycel-aae-vectors | our independent run of their pipeline (lab PR #215) |
| [`icam-runner/`](icam-runner/) | **ICAM** (Nika Novak, danyka-icam) — icam-temporal-derivation | our independent runner over their candidate (lab PR #218) |
| [`replay/`](replay/) | **external records** (one subdirectory per replay) | our pipeline replays of merged lab records, driven by the generic harness [`replay/replay-runner/replay_runner.py`](replay/replay-runner/replay_runner.py) — first: [`replay/grant-ref-replay-sparysh/`](replay/grant-ref-replay-sparysh/) (Andrii Sparysh's reading of `aicent-grant-ref`, lab PR #234) |
| [`probityai/`](probityai/) | **Probity AI** (Gilda, @astrogilda) — agent-evidence-vectors | thread archive of the crosswalk, per-node: #453 / #469 / #483 / #492 / #494 / #544 / #585 |

**Paths are frozen.** External filings reference these directories directly — issue [#453](https://github.com/probityai/agent-evidence-vectors/issues/453) and the registry entry on [#492](https://github.com/probityai/agent-evidence-vectors/issues/492) cite `…/tree/main/candidates` verbatim, and the lab's merged records vendor these paths — so existing top-level directories will not be moved or renamed. A new lab or project joins under a single top-level folder of its own (the `probityai/` pattern); established paths stay as first published. Pipeline replays of external records live under [`replay/`](replay/) as of 2026-11-18: one subdirectory per replay (`<family>-replay-<operator>`), with the generic harness in `replay/replay-runner/`.

## What a run record is

Each record directory is self-contained and carries everything needed to re-run the measurement offline:

- **the runner** — the exact code that was run;
- **vendored frozen inputs** — the test vectors and oracle material, frozen before the run and pinned by digest;
- **a digest gate** — the runner refuses to execute if the frozen inputs do not match their recorded digests;
- **PROVENANCE** — what the inputs are, whose work they vendor, and how this run relates to its authors (author-produced or independently produced is always stated; the lab's charter asks for nothing less);
- **the run report** — the recorded output, sealed per the IQA release discipline.

## Records

| directory | family | revision | mode | recorded | lab record |
|---|---|---|---|---|---|
| [`lra-runner/`](lra-runner/) | lease-revocation-axes | 2 | author-produced (Mode B) | 2026-10-23 | [PR #187](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/187) (merged) |
| [`lra-runner/`](lra-runner/) | lease-revocation-axes | 3 | author-produced (Mode B) | 2026-10-26 | [PR #194](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/194) (merged) |
| [`aae-runner/`](aae-runner/) | moltycel-aae-vectors (AAE) | fixture v0 | independently produced | 2026-11-04 | [PR #215](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/215) (merged) |
| [`icam-runner/`](icam-runner/) | icam-temporal-derivation (ICAM) | candidate v0.3 | independent (non-author-produced) | 2026-11-08 | [PR #218](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/218) (merged 2026-11-08) |
| [`replay/grant-ref-replay-sparysh/`](replay/grant-ref-replay-sparysh/) | aicent-grant-ref (external reading 1) | revision 1 | pipeline replay of an author-produced Mode B reading | 2026-11-18 | [merged reading record](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/interop/sparysh-reading-aicent-grant-ref-20186f3) (PR #234) · [merged replay record](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/interop/rttp-iqa-grant-ref-replay-sparysh-20186f3) (PR #239) |
| [`interop/rttp-iqa-icam-temporal-derivation-3c36e95/`](interop/rttp-iqa-icam-temporal-derivation-3c36e95/) | icam-temporal-derivation (merged mainline rerun) | merged mainline | author-produced Mode B | 2026-11-09 | [merged lab record](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/interop/rttp-iqa-icam-temporal-derivation-3c36e95) (PR #225, merged) |

Classification follows the lab's definition (`CONTRIBUTING.md`): a record is *independent* when its producer authored neither the vectors, the claim inputs, nor the implementation that supplies the recomputation — here the operator wrote the runner, so both records are author-produced, while the runner itself (`lra_runner.py`) is written independently of the lab's corpus. Larry Lewis independently reproduced both revisions on 2026-10-29 (zero baseline failures, all 12 mutation failure sets matching); a replay of these records by an operator who authored none of the above may be recorded alongside as an independently produced record. The `aae-runner` record is independently produced: the family, its vectors, and its pipeline are the work of Lars Kersten Kroehl (MoltyCel), merged upstream as PR #190; our operator ran the candidate's own pipeline unmodified and recorded the output. The `icam-runner` record is a non-author run of a third-party candidate: the vectors, the claim inputs, and the candidate harness are the work of Nika Novak (ICAM), filed upstream as [PR #218](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/218) (merged upstream 2026-11-08); our operator wrote the runner from the published draft text (§§6.1 / 6.3 / 7.2) without reference to the candidate's oracle — the candidate's input and result vocabulary is adopted only as the interface contract — and recorded the candidate's own harness reproduction (24/24, 8/8 mutants, 120/120 metamorphic, run as-is) alongside the independent runner's agreement (24/24, with 6/6 mutants killed by an independent battery). The `grant-ref-replay-sparysh` record is a replay, not a second reading: our pipeline executes the merged lab record's own checker (written by Andrii Sparysh) against its recorded bytes and publishes the match; the lab's classification of that record is adopted verbatim — the run was blind to the candidate's expected results, its semantic verdicts are labeled author-produced Mode B because Andrii wrote the checker — and the merged lab entry is the source of record.

The specification under test is the combined Individual Submission Internet-Draft [`draft-li-rttp-iqa-addressing`](https://datatracker.ietf.org/doc/draft-li-rttp-iqa-addressing/) (anchored at revision -02, 2026-11-01, 40 pp.; revision -03, 2026-11-21, 44 pp.; revision -04, 2026-12-20, 54 pp., preserves the section numbering, closed sets, refusal priorities and wire encodings, so every section anchor remains valid); each record's own README names the sections it exercises. Revision -04 adds sec. 6.5, 8.2.1/8.2.2 and 11.3; the six earlier vector families remain anchored to the -02 text and are unchanged, while [`candidates/aicent-scoped-seal-key/`](candidates/aicent-scoped-seal-key/CANDIDATE.md) anchors the new -04 sections and is cross-linked with its [18-block recorded-run report](https://iqa.org/conformance/aicent-scoped-seal-key/) and the [seven-family card row](https://iqa.org/conformance/).

## Vector families

Seven vector families of our own authorship live under `candidates/`; each anchors every expectation to published sections of the specification under test and ships with its own mutation battery. Six are anchored to -02 (five merged into the lab's mainline; one, aicent-uri-grammar, [PR #223](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/223), is filed as a candidate there) and one, `aicent-scoped-seal-key`, is anchored to -04 sec. 5.1, 6.5, 8.1, 8.2.1 and 8.2.2. Every family has a recorded-run report page under [iqa.org/conformance/](https://iqa.org/conformance/), produced by the shared harness [`family_runner.py`](family-runner/family_runner.py) — author-produced, deterministic recorded output (no timestamps, no paths, byte-replayable); across the seven families: 151/151 cases agree, 106/106 mutants killed, exit 0.

- [`candidates/aicent-grant-ref/`](candidates/aicent-grant-ref/) — the response semantics of an attestation answer: which refusal value the closed vocabulary owes, when the observation member must be null, and which structure members every response carries. Merged upstream as [PR #210](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/210) (2026-11-03). Family page: [iqa.org/conformance/aicent-grant-ref/](https://iqa.org/conformance/aicent-grant-ref/).
- [`candidates/aicent-lease-boundary/`](candidates/aicent-lease-boundary/) — the lease of an attestation answer: which boundary convention an implementation may declare and apply at the lease instant, what an expired lease still owes, how the declared answer mode shapes the refusal when the organ cannot be reached, and which expiry a verifier checks. Merged upstream as [PR #212](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/212) (2026-11-03). Family page: [iqa.org/conformance/aicent-lease-boundary/](https://iqa.org/conformance/aicent-lease-boundary/).
- [`candidates/aicent-ae128-fail-closed/`](candidates/aicent-ae128-fail-closed/) — byte-level fail-closed discipline of the attestation envelope: the parse-time rejection rules applied before any cryptographic work, the canonical HMAC coverage rule, and the published test vector reproduced byte for byte. Merged upstream as [PR #221](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/221) (2026-11-14). Family page: [iqa.org/conformance/aicent-ae128-fail-closed/](https://iqa.org/conformance/aicent-ae128-fail-closed/).
- [`candidates/aicent-pulse-header/`](candidates/aicent-pulse-header/) — the pulse header, wire and behavior: the fixed 128-octet frame layout, the extension-block rules, and the time-and-order semantics (TTL forwarding, timestamp age against standing). Merged upstream as [PR #222](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/222) (2026-11-17). Family page: [iqa.org/conformance/aicent-pulse-header/](https://iqa.org/conformance/aicent-pulse-header/).
- [`candidates/aicent-uri-grammar/`](candidates/aicent-uri-grammar/) — the rttp URI grammar: the ABNF (three dot-separated segments, hash-intent versus name-intent, single-segment action) and the exclusions, with one -03 tightening (leading hyphen) now carried in the published revision, and one licensed ambiguous edge. Family page: [iqa.org/conformance/aicent-uri-grammar/](https://iqa.org/conformance/aicent-uri-grammar/).
- [`candidates/aicent-route-shard/`](candidates/aicent-route-shard/) — the ROUTE_SHARD derivation: SHA-256 over the ASCII of the canonical authority truncated to 16 octets, the authority-only and canonical-form boundaries, and the display-form red line. Merged upstream as [PR #224](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/224) (2026-11-17). Family page: [iqa.org/conformance/aicent-route-shard/](https://iqa.org/conformance/aicent-route-shard/).

## External evaluations

Other venues have evaluated the families against their own contracts. Those evaluations are recorded as
thread archives — verbatim issue text and responses, pinned by digest — not as run records: no runner
executed, so there is nothing to replay.

- [`probityai/`](probityai/) — the thread with [probityai/agent-evidence-vectors](https://github.com/probityai/agent-evidence-vectors): our five-record crosswalk filed as issue [#453](https://github.com/probityai/agent-evidence-vectors/issues/453) (closed completed), the venue's refusal-reason-priority corpus built from those records ([PR #483](https://github.com/probityai/agent-evidence-vectors/pull/483), merged, digest-confirmed by us), the predicate-registry RFC ([#492](https://github.com/probityai/agent-evidence-vectors/issues/492), our `predicate/v1/refusal-reason-priority` entry filed) and the suites roadmap ([#494](https://github.com/probityai/agent-evidence-vectors/issues/494), open). Per-node verbatim archives: [`probityai/453/`](probityai/453/) · [`probityai/469/`](probityai/469/) · [`probityai/483/`](probityai/483/) · [`probityai/492/`](probityai/492/) · [`probityai/494/`](probityai/494/) · [`probityai/544/`](probityai/544/) · [`probityai/585/`](probityai/585/).

## Replay

Each directory's README carries the exact command. Replaying a record is a single local command — no account, no network, no trust required; the digest gate fails closed if anything has drifted.

## Sealing and addresses

Stabilized records are sealed per the IQA release discipline and appended to the release-attestations bundles ([rttp.com/attestations/](https://rttp.com/attestations/) · [iqa.org/attestations/](https://iqa.org/attestations/)). Sealed records carry dual addresses and resolve through the public resolvers: `rttp://…` → [rttp.com/open/](https://rttp.com/open/) · `iqa://…` → [iqa.org/open/](https://iqa.org/open/).

## Citation norm

Run reports ship with a citation block naming the runner, its repository, and its operator. Any public reference to an independent run is asked to carry the same three facts.

## Related

- [`rttp`](https://github.com/Aicent-Stack/rttp) — the addressing scheme, Rust implementation
- [`iqa-org`](https://github.com/Aicent-Stack/iqa-org) — attestation standing and envelopes, Rust implementation
- [`iqa-mcp`](https://github.com/Aicent-Stack/iqa-mcp) — the primitives as MCP tools
- [`interchange`](https://github.com/Aicent-Stack/interchange) — multi-party interchange work
- [`azuli.com`](https://azuli.com/) — Azuli, the public brand of this verification venue, operated by the RTTP & IQA Organization
- [`agent-evidence-vectors`](https://github.com/probityai/agent-evidence-vectors) — the Probity AI audit-record contract; venue of the #453–#494 thread (see [`probityai/`](probityai/))
- Organization profile — [github.com/Aicent-Stack](https://github.com/Aicent-Stack)

## License

Apache-2.0. Vendored upstream inputs remain the work of their authors, credited per record in each directory's PROVENANCE.
